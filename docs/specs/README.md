# specs

パイプライン仕様の置き場（生きた文書）。データ取得・変換・出力の各パイプラインについて、入力・処理・出力・事後条件を記述する。

Notion チケット（Bolt/Unit）からここへリンクする。設計本文はチケットではなくここに置く（[ADR 0002](../adr/0002-consolidate-design-docs-in-git.md)）。

## 規約

- 1 パイプライン = 1 ファイル。ファイル名は `<pipeline-name>.md`
- [`_template.md`](_template.md) をコピーして起こす
- コードと同じ PR で更新し、乖離させない
