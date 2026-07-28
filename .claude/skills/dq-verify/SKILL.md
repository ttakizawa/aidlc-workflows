---
name: dq-verify
description: Use when verifying a data pipeline's output against the AI-DLC data-quality baseline (DQ-01〜06) — freshness/row-count, schema conformance, primary-key uniqueness, referential integrity, cost/scan bound, partition integrity. Generates and runs dbt tests / SQL assertions and returns a pass/fail verdict with the violated rule IDs. Invoke when the user says "データ品質チェック" / "DQ verify" / "出力テーブルを検証" / after a pipeline produces or modifies a table, view, or extract.
tags: [data-quality, bigquery, dbt, verification, aidlc]
license: MIT
---

# dq-verify

AI-DLC の data-quality baseline（`extensions/data-quality/baseline/data-quality-baseline.md`、DQ-01〜06）の Verification を、実行可能物として回す skill。アウトプット確認を人間の目視から機械検証可能な事後条件（Compartment 2）に落とし、pass/fail と違反 rule ID を返す。

この skill は**自己完結**する。外部のグローバル skill の存在を前提にせず、検証手順をここに持つ。

## 前提入力

呼び出し時に以下を確定する（不足していればユーザーに確認する）。

| 項目 | 例 |
|------|-----|
| 対象出力 | `project.dataset.table`（BigQuery）または dbt model 名 |
| 日付列 / パーティション列 | `date` |
| 主キー（業務キー） | `account_id, date, campaign_id` |
| 期待日付 | 実行対象日（例: 昨日） |
| 行数許容レンジ | 前日比 ±N%、または絶対下限 |
| リファレンス元 | source テーブルとキー |
| コスト上限 | dry-run のスキャンバイト数上限 |
| 検証環境 | dbt 運用があれば dbt test、なければ SQL アサーション |

## 手順

### 1. 適用ルールの決定

対象出力の性質から DQ-01〜06 の適用/N-A を決める。パーティションが無ければ DQ-06 は N/A、リファレンス元が無ければ DQ-04 は N/A、のように明示的に判定する（黙ってスキップしない）。

### 2. 検証物の生成

dbt 運用がある場合は `schema.yml` のテストとカスタムテストを優先。無い場合は SQL アサーション（`WHERE` 条件が返す行数で pass/fail を判定）を生成する。

| Rule | dbt test | SQL アサーション（0 行なら pass） |
|------|----------|-------------------------------|
| DQ-01 鮮度 | `dbt_utils.recency` | `SELECT 1 WHERE (SELECT max(<date>) FROM <t>) <> DATE '<expected>'` |
| DQ-01 行数 | カスタム（前日比） | `SELECT 1 WHERE (SELECT count(*) FROM <t>) NOT BETWEEN <lo> AND <hi>` |
| DQ-02 スキーマ | model contract | `INFORMATION_SCHEMA.COLUMNS` を期待スキーマと突合、差分行 |
| DQ-02 NULL | `not_null` | `SELECT count(*) FROM <t> WHERE <not_null_col> IS NULL` が > 0 |
| DQ-03 一意性 | `unique` | `SELECT <key> FROM <t> GROUP BY <key> HAVING count(*) > 1` |
| DQ-04 参照整合 | `relationships` | anti-join: dest にあって source に無いキー |
| DQ-05 コスト | — | `bq query --dry_run` の `totalBytesProcessed` を上限と比較 |
| DQ-06 パーティション | — | 期待パーティション集合との差分（欠落・重複） |

### 3. 実行

- **dbt**: `dbt test --select <model>` を実行。DQ-05 は dbt では測れないので dry-run を別途回す。
- **SQL アサーション**: 各アサーションを実行し、返り行数が 0 なら pass、> 0 なら fail。
- **DQ-05**: 産出クエリを `--dry_run` で実行し `totalBytesProcessed` を取得、上限と比較。パーティションフィルタの有無も確認。

GCP 認証・project 指定は、その環境のポリシー（readonly SA impersonate 等）に従う。この skill は検証クエリの生成・実行と判定に責務を限定し、認証方式は環境側に委ねる。

### 4. 判定と報告

- すべての適用ルールが pass → **PASS**。
- 1 つでも fail → **FAIL**。違反 rule ID と、fail した具体値（期待 vs 実測）を列挙する。
- 出力は data-quality baseline の「Blocking Data Quality Finding」形式に合わせ、stage 完了メッセージにそのまま載せられる粒度で返す:

```
## Data Quality Compliance
- DQ-01 行数・鮮度: PASS
- DQ-02 スキーマ整合: FAIL — 列 `spend` の型が期待 NUMERIC、実測 STRING
- DQ-03 主キー一意性: PASS
- DQ-04 リファレンス整合: N/A（source 参照なし）
- DQ-05 コスト上限: PASS（scan 1.2GB / 上限 5GB）
- DQ-06 パーティション整合: FAIL — 2026-07-25 のパーティション欠落
判定: FAIL（DQ-02, DQ-06）
```

## 注意

- **決定論的検証のみ**。LLM 判定でお茶を濁さない。閾値・期待値は入力として明示的に受け取る。
- fail を握りつぶさない。1 つでも fail なら FAIL を返し、次段階へ進める判断は人間 or 上位ワークフローに委ねる。
- 検証クエリは read-only。この skill は出力データを書き換えない。
