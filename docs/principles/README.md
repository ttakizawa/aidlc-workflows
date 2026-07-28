# principles

拡張ルール（`aidlc-rules/aws-aidlc-rule-details/extensions/`）の人間可読サマリとリンク集。ルールの正本は各拡張の `.md` ファイルであり、ここはその索引。

## 拡張一覧

| 拡張 | ルール ID | 場所 | 状態 |
|------|----------|------|------|
| データ品質 baseline | `DQ-01`〜`DQ-06` | [`extensions/data-quality/baseline/`](../../aidlc-rules/aws-aidlc-rule-details/extensions/data-quality/baseline/data-quality-baseline.md) | 導入済 |
| GCP セキュリティ baseline | `GCPSEC-NN` | `extensions/security/gcp-baseline/`（予定） | 未着手 |
| バッチ運用 baseline | `BATCH-NN` | `extensions/batch-ops/baseline/`（予定） | 未着手 |

## データ品質 baseline（DQ）の要旨

アウトプット確認を人間の目視から、機械的に検証できる事後条件（Compartment 2）に落とす。すべての Verification は実行可能物（dbt test / SQL アサーション / スクリプト）で表現する。

| Rule | 内容 |
|------|------|
| DQ-01 | 行数・鮮度 |
| DQ-02 | スキーマ整合 |
| DQ-03 | 主キー一意性・重複ゼロ |
| DQ-04 | リファレンス整合 |
| DQ-05 | コスト・スキャン量上限 |
| DQ-06 | パーティション整合 |
