# AI-DLC 2.0 GCP データ基盤アレンジ 整備手順書

対象 repo: `aidlc-workflows`（この repo、ブランチ `feature/aidlc-gcp-data-quality-extensions`）。前セッションで整理した [ワークフローの検討](https://app.notion.com/p/3aadb36cc60180b48f20d35a422bca7f) を、具体的なディレクトリ構成と作成手順に落とす。方針は「AWS 版と並ぶ汎用 GCP baseline を追加し、アウトプット確認を機械検証可能な事後条件（Compartment 2）に落とす」こと。

## 確定した設計判断

| 論点 | 決定 |
|------|------|
| docs 分担 | **案 A の徹底＝設計ドキュメントは Git に一本化**（下記「ドキュメント管理方針」）。Notion はチケット（進捗・企画・レビュー状態）のみ維持 |
| SKILL | ワークフローに必要な skill を **この repo に自己完結で一式作成**（グローバル設定の存在を前提にしない） |
| gcp-security の rule ID | **別プレフィックス `GCPSEC-NN`**（AWS 版 SECURITY-* と一意に分離、audit ログで混ざらない） |
| DQ ルール粒度 | **DQ-01〜06**（04 までの文書分に、DQ-05 コスト上限・DQ-06 パーティション整合を追加） |
| 今回の実作成スコープ | **Phase 1（data-quality）+ Phase 6（docs+ADR）を先行**。gcp-security / infra-gcp / batch-ops / 他 skill は後続 PR |

## ドキュメント管理方針（Git 一本化）

**設計ドキュメントを Notion に置くのをやめ、repo docs に一本化する。** Notion 自体は残すが、その役割はチケット（動的な状態）に限定する。

判断軸は「その文書は**コードと同じ PR で diff レビューすべきか**」。

| 種別 | 置き場所 | 具体例 |
|------|---------|--------|
| 仕様・設計・原則（コードと共進化） | **repo docs（Git 一本化）** | パイプライン仕様、データモデル/スキーマ定義、ADR、拡張ルールの人間可読版、本整備計画 |
| チケット（動的な状態） | **Notion 維持** | Intent（何をなぜ）、Unit（機能ブロック進捗）、Bolt（PR 対応の作業状態）、担当・ステータス・レビュー状態 |

**運用ルール**
- Notion チケットには **結論・レビュー導線・repo docs へのリンク**だけを書く。設計本文（`# システム要件` `# 実装内容` の詳細）は repo docs に移し、チケットからリンクする。
- リンクの向きは **Notion → repo** の一方向。repo docs を Notion にコピーしない（複製＝乖離の元）。
- **移行対象は「これから作る/更新する」設計文書から**。既存 Notion 設計文書の一括移管はしない（触れる時に repo へ移す漸進移行）。

**グローバルルールとの衝突（保留）**
- あなたのグローバル `notion-writing-guide.md` は「設計・意思決定はすべて Notion を source-of-truth」と定めており、本方針と衝突する。
- 今回は **ADR 0001 に「グローバルルールと差分あり、チーム合意待ち」と記録するのみ**。グローバルルール本体は変更しない。チーム合意後に改訂を判断する。

---

## 0. 全体像（何をどこに作るか）

既存の public contract（`aws-aidlc-rules/` / `aws-aidlc-rule-details/` の名前は不変）を壊さずに追加する。

| # | 成果物 | 置き場所 | 今回スコープ |
|---|--------|---------|:---:|
| A-1 | data-quality 拡張 | `aidlc-rule-details/extensions/data-quality/baseline/` | ✅ 先行 |
| A-2 | gcp-security 拡張 | `aidlc-rule-details/extensions/security/gcp-baseline/` | 後続 |
| A-3 | batch-ops 拡張 | `aidlc-rule-details/extensions/batch-ops/baseline/` | 後続 |
| B | GCP 版インフラ設計段階 | `aidlc-rule-details/construction/infrastructure-design-gcp.md` | 後続 |
| C | SKILL 群 | `.claude/skills/` | dq-verify のみ先行、他は後続 |
| D | docs 集約層 + ADR 0001 | `docs/` | ✅ 先行 |

既存への非破壊が原則。`construction/infrastructure-design.md`（AWS/汎用）は残し GCP 版を別ファイルで足す。`extensions/security/baseline/`（AWS）は残し `extensions/security/gcp-baseline/` を並置する。

---

## 1. ディレクトリ構成（完成形）

```plain text
aidlc-workflows/
├─ aidlc-rules/
│  ├─ aws-aidlc-rules/
│  │  └─ core-workflow.md                       # [変更なし] extensions/ 自動 scan がそのまま効く
│  └─ aws-aidlc-rule-details/
│     ├─ construction/
│     │  ├─ infrastructure-design.md            # [温存] AWS/汎用
│     │  └─ infrastructure-design-gcp.md        # [B 後続] GCP 語彙版
│     └─ extensions/
│        ├─ security/
│        │  ├─ baseline/                        # [温存] AWS 版 SECURITY-*
│        │  └─ gcp-baseline/                    # [A-2 後続] GCPSEC-*
│        │     ├─ gcp-security-baseline.md
│        │     └─ gcp-security-baseline.opt-in.md
│        ├─ data-quality/
│        │  └─ baseline/                        # [A-1 ✅先行・最優先]
│        │     ├─ data-quality-baseline.md
│        │     └─ data-quality-baseline.opt-in.md
│        └─ batch-ops/
│           └─ baseline/                        # [A-3 後続・任意]
│              ├─ batch-baseline.md
│              └─ batch-baseline.opt-in.md
├─ .claude/
│  └─ skills/                                   # [C] この repo スコープの skill（自己完結）
│     ├─ dq-verify/                             # ✅先行
│     │  └─ SKILL.md
│     ├─ gcp-security-audit/                    # 後続
│     │  └─ SKILL.md
│     └─ batch-idempotency-check/               # 後続
│        └─ SKILL.md
└─ docs/                                        # [D ✅先行] docs 集約層（設計ドキュメントの source-of-truth）
   ├─ README.md                                 # docs 全体の入口 + Notion との分担境界の明記
   ├─ aidlc-2.0-gcp-setup-plan.md               # 本手順書（生きた計画文書）
   ├─ principles/
   │  └─ README.md                              # 拡張ルールの人間可読サマリ（拡張 md へのリンク集）
   ├─ adr/
   │  ├─ README.md                              # ADR 連番・不変・フォーマット規約
   │  ├─ 0001-adopt-aidlc-2.0-gcp-arrangement.md
   │  └─ 0002-consolidate-design-docs-in-git.md # ドキュメント Git 一本化の決定 + ルール衝突の保留記録
   ├─ specs/
   │  ├─ README.md                              # パイプライン仕様の置き場（生きた文書。Notion からここへ移す）
   │  └─ _template.md                           # 仕様テンプレート（Notion チケットからリンクされる単位）
   └─ design/
      ├─ README.md                              # データモデル設計（スキーマの正）
      └─ _template.md                           # データモデル設計テンプレート
```

各拡張は必ず 2 ファイル 1 セット（`<name>.md` + `<name>.opt-in.md`）。`.opt-in.md` を置けば要件分析時に選択式で提示され、opt-in した時だけ本体 md が読み込まれる。省くと「常時強制」になる。

---

## 2. 作成手順（フェーズ順）

各フェーズは独立 PR にできる粒度。今回は Phase 1 と Phase 6 を先行実装する。

### Phase 0: ブランチ準備（完了済み）

`feature/aidlc-gcp-data-quality-extensions`（`main` 起点）で作業する。この repo は CONTRIBUTING で `feature/*` を規定。

### Phase 1: data-quality 拡張（✅ 今回先行・最優先）

文書の「①最重要」。アウトプット確認を Compartment 2 に落とす肝。

**作成ファイル**
- `extensions/data-quality/baseline/data-quality-baseline.md`
- `extensions/data-quality/baseline/data-quality-baseline.opt-in.md`

**md に書くルール（`## Rule DQ-NN:` 形式、各 Rule + Verification）**

| Rule | 内容 | Verification（実行可能物） |
|------|------|--------------------------|
| DQ-01 | 行数・鮮度 | 出力テーブルの `max(date)` が想定日付／行数が前日比の許容レンジ内。dbt test（`dbt_utils.recency`）or SQL アサーション |
| DQ-02 | スキーマ整合 | 出力スキーマが定義と一致（列数・型・NULL 制約）。`INFORMATION_SCHEMA.COLUMNS` 突合 |
| DQ-03 | 主キー一意性・重複ゼロ | dbt `unique`/`not_null` test、または `GROUP BY key HAVING count(*)>1` が 0 行 |
| DQ-04 | リファレンス整合 | source と destination の件数・キー集合の整合。`relationships` test or 集合差分 SQL |
| DQ-05 | コスト・スキャン量上限 | クエリのスキャンバイト数／推定コストが上限内。`--dry_run` の `totalBytesProcessed` 検証、パーティション/クラスタ利用の確認 |
| DQ-06 | パーティション整合 | date パーティション列に欠落・重複がない。想定パーティション集合との差分 SQL が 0 行 |

**設計上の要点（md 冒頭の Overview に明記）**
- これらは **決定論的に検証できる**（LLM 判定でない）。ゆえに原則 3 の「自己停止できる段階」になり、人間確認を減らせる。
- Verification は「実行可能物（dbt test / SQL アサーション / スクリプト）で表現すること」を必須とし、自然言語だけの検証項目を禁止する。
- blocking 挙動は AWS security-baseline.md の「Blocking Security Finding Behavior」節を踏襲（stage 完了メッセージに DQ 違反を列挙、解決まで次段階に進めない、`aidlc-docs/audit.md` に記録）。
- Verification 内で `dq-verify` skill（Phase 5）を実行手段として名指しする。

**opt-in.md**
- security/resiliency の `.opt-in.md` と同じ骨格（`## Opt-In Prompt` → コードブロック内に `## Question:` + A/B/X 選択肢 + `[Answer]:`、選択肢は空行区切り）。

### Phase 6: docs 集約層の雛形 + ADR 0001（✅ 今回先行・案 A）

案 A を物理的に受け止める器。コードを触らず docs だけ足す（文書の移行パス「docs 集約を先に効かせる」）。

**作成ファイル**
- `docs/README.md` — docs 全体の入口 + Notion との分担境界（判断軸・リンクの向き）を明記
- `docs/aidlc-2.0-gcp-setup-plan.md` — 本手順書（生きた計画文書としてここに置く）
- `docs/principles/README.md` — 拡張 md の人間可読サマリとリンク集
- `docs/adr/README.md` — ADR 連番・不変・フォーマット規約
- `docs/adr/0001-adopt-aidlc-2.0-gcp-arrangement.md` — 本アレンジ採用の意思決定記録
- `docs/adr/0002-consolidate-design-docs-in-git.md` — ドキュメント Git 一本化の決定 + グローバルルール衝突の保留記録
- `docs/specs/README.md` + `docs/specs/_template.md` — パイプライン仕様の置き場とテンプレート
- `docs/design/README.md` + `docs/design/_template.md` — データモデル設計とテンプレート

**ADR 0001 に書く決定事項**
- AWS 拡張を消さず GCP baseline を並置する（後方互換・public contract 維持）
- gcp-security は別プレフィックス GCPSEC-* で rule ID 衝突を回避
- infrastructure-design は GCP 版を別ファイルで追加し、core-workflow からの参照切替はしない
- skill はこの repo に自己完結で置く（グローバル設定の存在を前提にしない）

**ADR 0002 に書く決定事項**
- 設計ドキュメント（仕様・ADR・スキーマ・原則）は repo docs を source-of-truth に一本化する
- Notion はチケット（Intent/Unit/Bolt の進捗・企画・レビュー状態）に役割を限定する
- チケットには結論・レビュー導線・repo docs へのリンクのみ書く。リンクは Notion → repo の一方向
- 移行は漸進（既存 Notion 設計文書の一括移管はしない。触れる時に repo へ移す）
- **保留**: グローバル `notion-writing-guide.md`「設計はすべて Notion」と差分あり。チーム合意待ち。ルール本体は未改訂

### Phase 5（部分・✅ 今回先行）: dq-verify skill

data-quality 拡張の Verification を実行可能物として回す skill。この repo に自己完結で作る。

**作成ファイル**
- `.claude/skills/dq-verify/SKILL.md`

**役割**
- 出力テーブルに対し DQ-01〜06 の検証 SQL / dbt test を生成・実行し、結果を Compartment 2 の判定（pass/fail + 違反 rule ID）として返す。
- グローバル skill に依存しない自己完結の手順（BigQuery クエリの組み立て・dry_run コスト確認・dbt test 実行）を SKILL.md 内に持つ。

---

## 3. 後続フェーズ（今回スコープ外・PR 分割）

| 順 | フェーズ | PR コミット例 | 内容 |
|----|---------|--------------|------|
| 3 | Phase 2 gcp-security | feat(security): add gcp baseline (GCPSEC-*) | CMEK・SA 最小権限・Secret Manager。GCPSEC-01/06/12。SECURITY-04/08 の Web 部分は N/A 明記 |
| 4 | Phase 4 infra-design-gcp | feat(construction): add gcp infrastructure design | Cloud Composer / BigQuery / dbt / GCS / Pub/Sub 語彙。既存参照は切替えない |
| 5 | Phase 5 残 skill | feat(skills): add gcp-security-audit / batch-idempotency-check | 各拡張の Verification 実行手段 |
| 6 | Phase 3 batch-ops | feat(batch-ops): add baseline (BATCH-*) | 冪等性・リトライ・部分失敗ハンドリング |

---

## 4. 実行フローへの接続（作成後の運用）

拡張とファイルが揃ったら、文書後半の 3 段 PR フローに乗る。

| 段 | 遷移 | ゲート（Compartment 2 の実行） |
|----|------|------------------------------|
| Feature PR | `bolt/…` → `unit/…` | format・lint・型・dbt test（ユニット相当）・terraform plan・AI レビュー |
| Epic PR | `unit/…` → `develop`/staging | 全 CI・DEV データで dbt run + **DQ-01〜06 テスト**・人手 QA×エンジニア承認 |
| Release | staging → `main` | リリース PR・2 承認＋コードオーナー・PROD デプロイ後の疎通確認（既存 `/x1:*-prod-release` と接続） |

### チーム承認ゲート（3 層）

v2 の `/aidlc` は各ステージ後に「Approve / Request Changes」で停止するが、これは**ローカルの 1 人**に対する対話ゲートで、承認者＝オペレータ本人になる。チーム承認は、**v2 のステージ停止を GitHub PR の承認に橋渡しし、branch protection と CI で外付けする**（v2 内部は改造しない）。詳細は [ADR 0003](adr/0003-team-approval-gates.md)。

| 層 | 何を承認するか | 承認者 | 承認の場 |
|----|--------------|--------|---------|
| A. 判断ゲート | 何をなぜ作るか（Intent）／どう作るか（Design・スキーマ） | 人間 | 設計 PR |
| A'. 検証方法ゲート | **何をもって正しいとするか**＝適用 DQ ルール・閾値・受入基準 | 人間 | 設計 PR |
| B. 検証実行ゲート | 生成物が A' の基準を満たすか | 機械（CI が DQ-01〜06 実行） | 実装 PR の status check |

**v2 フローへの接続**

- **設計 PR（A + A'）**: Inception の Design / Architecture 成果物（`aidlc/spaces/.../inception/`）と、検証方法を記した `docs/specs/<pipeline>.md` の事後条件表を PR に出す。approve されるまで Construction に進まない。
- **実装 PR（B + 人間）**: Construction は **`gate every Bolt`** で実行（`continue autonomously` にしない）。生成コード + dbt test / SQL アサーションを `bolt/… → unit/…` PR に出し、CI が DQ-01〜06 を blocking 実行 + レビュアー approve。
- **リリース PR**: `→ main` に 2 approve + CODEOWNERS + PROD 疎通確認。

**強制手段**

1. **A' の仕組み化**: Design ステージの完了条件に「適用 DQ ルール・閾値・受入基準を `docs/specs/<pipeline>.md` の事後条件表に明記」を入れる。
2. **人間ゲート**: GitHub branch protection（`main`/`develop` 直 push 禁止、Required reviewers、CODEOWNERS でスキーマ定義・拡張ルール変更に必須レビュアー）。
3. **機械ゲート**: Required status checks。`dq-verify` skill のロジック（dbt test / SQL アサーション）を CI ジョブ化し、1 つでも fail なら merge ブロック。

**分業（human-on-the-loop）**: 人間は A'（検証方法の定義）を承認し、機械は B（その定義に照らした判定）を実行する。原則 7 に従い、**A' を人間が承認して固めた範囲**で B の自律を漸進的に広げる。初期は Intent 確定・スキーマ変更承認・PROD リリース・SA 権限を人間ゲートに残す。

---

## 5. 各フェーズの検証（この repo の CI に合わせる）

作成物はこの repo の CI（markdownlint・opt-in の空行区切り・セキュリティスキャナ）を通す必要がある。

- 各 `.md` 作成後: `markdownlint-cli2 "aidlc-rules/**/*.md" "docs/**/*.md"` を通す
- 各 `.opt-in.md`: A/B/X 選択肢が空行区切りであること（`.github/workflows/ci.yml` の検証に準拠）
- rule ID の一意性: DQ-* / GCPSEC-* / BATCH-* は新規プレフィックスで衝突なし
- 拡張が要件分析時に opt-in として現れることを、Claude Code で実際に workflow を回して確認（CONTRIBUTING の要件）

**docs サイトビルドとの整合（現時点は対象外）**
- `.github/workflows/docs.yml` は `v2` ブランチ trigger だが、**`v2` ブランチは現状 origin に存在せず**、このブランチ/`main` に Zensical/MkDocs の設定（`pyproject.toml` の docs グループ等）も無い。つまり現時点で docs サイトビルドは発火しない。
- よって `docs/` は**素の markdown 群**として追加すればよく、nav 登録などのビルド整合作業は不要。
- 将来 `v2` ベースの docs サイトが有効化された時に、新規 `docs/adr/` 等を nav へ登録する。ADR 0002 に「公開サイト有効化時に nav 登録が必要」とだけ note を残す。
