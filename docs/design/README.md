# design

データモデル設計の置き場（スキーマの正）。テーブル/ビューのスキーマ定義、パーティション/クラスタ設計、リレーションを記述する。

DDL の実体（Terraform / SQL）とは別に、意図と設計判断をここに残す。DDL とここが乖離しないよう、コードと同じ PR で更新する（[ADR 0002](../adr/0002-consolidate-design-docs-in-git.md)）。

## 規約

- 1 データモデル（テーブル/データセット単位）= 1 ファイル。ファイル名は `<dataset-or-table-name>.md`
- [`_template.md`](_template.md) をコピーして起こす
