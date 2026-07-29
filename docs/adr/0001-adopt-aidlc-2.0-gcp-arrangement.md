# ADR 0001: AI-DLC 2.0 の GCP データ基盤アレンジ採用

## Status

Accepted（2026-07-28）

## Context

AI-DLC 2.0 の既定は AWS 前提のセキュリティ/レジリエンシー拡張と、アプリ開発（API・Web）寄りの段階構成になっている。インフラに GCP を利用し、データ基盤のバッチ処理構築とアウトプット確認が主となるケースでは、この既定からズレる。

既定をそのまま使うと、AWS 語彙のインフラ設計・Web 前提のセキュリティルールが噛み合わず、アウトプット確認も人間の目視に依存したままになる。

## Decision

AI-DLC 2.0 をベースに据え、以下のアレンジを加える。ベースの public contract（`aws-aidlc-rules/` / `aws-aidlc-rule-details/` の名前・構造）は不変とし、すべて非破壊の追加で対応する。

1. **データ品質拡張の追加**（最優先）: アウトプット確認を Compartment 2（機械的に検証できる事後条件）として拡張化する。`extensions/data-quality/baseline/` に DQ-01〜06 を追加。
2. **GCP セキュリティ baseline の並置**: AWS 版 `extensions/security/baseline/` は温存し、`extensions/security/gcp-baseline/` を並置する。rule ID は AWS 版 `SECURITY-*` との衝突を避けるため、別プレフィックス `GCPSEC-*` を使う。
3. **GCP 版インフラ設計段階**: `construction/infrastructure-design.md`（AWS/汎用）は温存し、`construction/infrastructure-design-gcp.md` を別ファイルで追加する（Cloud Composer / BigQuery / dbt / GCS / Pub/Sub 語彙）。core-workflow.md からの参照切替はしない。
4. **skill の自己完結**: ワークフローに必要な skill は、この repo の `.claude/skills/` に自己完結で置く。外部のグローバル設定の存在を前提にしない。

## Consequences

- ベースを壊さないため、AWS 前提のプロジェクトは従来どおり動く。GCP プロジェクトは opt-in で拡張を有効化する。
- rule ID を別プレフィックスにしたため、audit ログ上で AWS 版と GCP 版が混ざらない。反面、AWS 版と GCP 版のセキュリティ baseline は択一運用が前提になる（両方 opt-in した場合の優先は Extension Configuration に委ねる）。
- 貫く軸は「アウトプット確認を機械検証可能な事後条件（dbt test / SQL アサーション）に落とし、それが担保する範囲でだけ AI を自律させ、人間は戻せない判断だけをゲートする」こと。
- 詳細な整備計画は [`../aidlc-2.0-gcp-setup-plan.md`](../aidlc-2.0-gcp-setup-plan.md) に置く。
