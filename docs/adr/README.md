# Architecture Decision Records (ADR)

設計・運用上の意思決定を連番で記録する。1 決定 = 1 ファイル。

## 規約

- ファイル名: `NNNN-<kebab-case-title>.md`（連番は 4 桁ゼロ埋め、欠番不可）
- **不変**: 一度マージした ADR の決定内容は書き換えない。決定が覆ったら、新しい ADR を起こして旧 ADR に `Superseded by ADR-NNNN` と追記する
- 各 ADR は以下の節を持つ: `Status` / `Context` / `Decision` / `Consequences`
- `Status` は `Proposed` / `Accepted` / `Superseded` / `Deprecated` のいずれか

## 一覧

| ADR | タイトル | Status |
|-----|---------|--------|
| [0001](0001-adopt-aidlc-2.0-gcp-arrangement.md) | AI-DLC 2.0 の GCP データ基盤アレンジ採用 | Accepted |
| [0002](0002-consolidate-design-docs-in-git.md) | 設計ドキュメントの Git 一本化 | Accepted |
| [0003](0003-team-approval-gates.md) | チーム承認ゲート（3 層） | Accepted |
