# ADR 0003: チーム承認ゲート（3 層）

## Status

Accepted（2026-07-29）

## Context

v2 のワークフロー（`/aidlc`）は各ステージ後に「Approve / Request Changes」で停止し、承認を `aidlc-state.md` と `audit/` に記録する。しかしこの承認は **`/aidlc` を実行しているローカルの 1 人**に対する対話ゲートであり、承認者＝オペレータ本人になる。別のレビュアーが成果物を確認して承認する「チーム承認」は組み込まれていない。

一方でチームには、生成物をそのまま本番に流す前に、(1) 何をどう作るかの設計判断、(2) 何をもって正しいとするかの検証方法、(3) 生成物が実際にその基準を満たすか、をそれぞれ確認したいという要求がある。特に (2) が重要で、機械検証（DQ ルール）は「基準を満たすか」を自動判定できても「その基準自体が妥当か」は判定できない。基準（適用ルール・閾値・受入条件）は人間が承認すべき設計判断である。

## Decision

承認ゲートを 3 層に分け、**v2 のローカルステージ停止を GitHub PR の承認に橋渡しする**。v2 内部は改造せず、チーム承認は GitHub の branch protection と CI で外付けする。

| 層 | 何を承認するか | 承認者 | 承認の場 |
|----|--------------|--------|---------|
| A. 判断ゲート | 何をなぜ作るか（Intent）／どう作るか（Design・スキーマ） | 人間（リード/レビュアー） | GitHub PR |
| A'. 検証方法ゲート | **何をもって正しいとするか**＝適用する DQ ルール・閾値・受入基準そのもの | 人間（リード/レビュアー） | GitHub PR |
| B. 検証実行ゲート | 生成物が A' で決めた基準を満たすか | 機械（CI が DQ-01〜06 を実行） | GitHub PR の status check |

**分業の原則（human-on-the-loop）**

- 人間が承認するのは **A'（検証方法の定義）**。どの DQ ルールを適用し、閾値をいくつにし、何を受入条件にするか。一度決めれば安定する。
- 機械が実行するのは **B（定義に照らした判定）**。毎回の生成物が定義を満たすか。ここを自律化する。
- 「機械検証が充実した範囲から自律を広げる」とは、正確には「**A' を人間が承認して固めた範囲**で B の自律を広げる」ことを指す。

**v2 フローへの接続**

- **設計 PR（A + A'）**: Inception の Design / Architecture ステージ成果物（`aidlc/spaces/.../inception/`）と、検証方法を記した `docs/specs/<pipeline>.md` の事後条件表を PR に出す。レビュアーが approve するまで Construction に進まない。v2 のステージ停止をこの PR 承認待ちに紐づける。
- **実装 PR（B + 人間）**: Construction は `gate every Bolt` で実行（`continue autonomously` にしない）。生成コード + dbt test / SQL アサーションを `bolt/… → unit/…` の PR に出し、CI が DQ-01〜06 を blocking で実行、加えてレビュアーが approve。
- **リリース PR**: `→ main` に 2 approve + CODEOWNERS + PROD 疎通確認。

**強制手段**

1. **A' の仕組み化**: Design ステージの完了条件に「適用する DQ ルール・閾値・受入基準を `docs/specs/<pipeline>.md` の事後条件表に明記する」を入れる。設計 PR のレビュアーはこの表を承認する。
2. **人間ゲートの強制**: GitHub branch protection（`main`/`develop` 直 push 禁止、Required reviewers、CODEOWNERS でスキーマ定義・拡張ルール変更に必須レビュアー）。
3. **機械ゲートの強制**: Required status checks。CI が `dq-verify` skill のロジック（dbt test / SQL アサーション）をジョブ化して実行し、1 つでも fail なら merge をブロック。

## Consequences

- チーム承認は GitHub 側（branch protection + CI）で担保され、v2 の機能に依存しない。v2 のバージョンが上がっても壊れにくい。
- 「検証方法の承認」を独立した層（A'）として明示したことで、機械検証の緑が「正しさ」を意味する前提（基準が妥当であること）を人間が保証する構造になる。
- Construction を `gate every Bolt` に固定する間は、Bolt がまとめて自律生成されないため PR 粒度のレビューが効く。自律を広げるのは A' が固まった範囲に限る。
- 運用上の要は「v2 の出力ディレクトリ（`aidlc/spaces/.../`）を PR の diff に含める導線」を作ること。これがないと設計・コード・検証方法が PR で見えない。
- 本 ADR は [ADR 0001](0001-adopt-aidlc-2.0-gcp-arrangement.md)（アレンジ採用）と [ADR 0002](0002-consolidate-design-docs-in-git.md)（ドキュメント Git 一本化）の上に立つ。検証方法の置き場は 0002 で定めた `docs/specs/` を使う。
