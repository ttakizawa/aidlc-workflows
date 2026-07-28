# docs

GCP データ基盤向けにアレンジした AI-DLC 2.0 の設計ドキュメント集約層。設計・仕様・意思決定の source-of-truth はここ（Git）に置く。

## Notion との分担境界

判断軸は「その文書は**コードと同じ PR で diff レビューすべきか**」。

| 種別 | 置き場所 | 具体例 |
|------|---------|--------|
| 仕様・設計・原則（コードと共進化） | **repo docs（ここ）** | パイプライン仕様、データモデル/スキーマ定義、ADR、拡張ルールの人間可読版、整備計画 |
| チケット（動的な状態） | **Notion** | Intent（何をなぜ）、Unit（機能ブロック進捗）、Bolt（PR 対応の作業状態）、担当・ステータス・レビュー状態 |

- Notion チケットには **結論・レビュー導線・repo docs へのリンク**だけを書く。設計本文は repo docs に置く。
- リンクの向きは **Notion → repo** の一方向。repo docs を Notion にコピーしない（複製は乖離の元）。
- 移行は漸進。既存 Notion 設計文書の一括移管はしない（触れる時に repo へ移す）。

決定の背景は [`adr/0002-consolidate-design-docs-in-git.md`](adr/0002-consolidate-design-docs-in-git.md) を参照。

## 構成

| ディレクトリ | 役割 |
|-------------|------|
| [`principles/`](principles/) | 拡張ルールの人間可読サマリ（拡張 md へのリンク集） |
| [`adr/`](adr/) | 意思決定の記録（連番・不変） |
| [`specs/`](specs/) | パイプライン仕様（生きた文書） |
| [`design/`](design/) | データモデル設計（スキーマの正） |
| [`aidlc-2.0-gcp-setup-plan.md`](aidlc-2.0-gcp-setup-plan.md) | 本アレンジの整備計画（生きた計画文書） |
