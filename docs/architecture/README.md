# アーキテクチャ学習リソース

Keycloak のアーキテクチャに関する知識を蓄積する場所です。網羅的な既存ガイド [../../CONTRIBUTING_GUIDE_JA.md](../../CONTRIBUTING_GUIDE_JA.md) を一次資料としつつ、トピック別に掘り下げたノートをここに置きます。

## このフォルダのノート

- [module-map.md](module-map.md) … トップレベル モジュール構成マップ（どのディレクトリが何を担うか）
- [identity-first-login-flow.md](identity-first-login-flow.md) … Identity-first ログインフローの Admin Console 設定手順

## 既存ガイドの関連章（CONTRIBUTING_GUIDE_JA.md）

体系的な解説は既存ガイドに既にあります。重複を避け、まずはそちらを参照してください。

| トピック | 参照先 |
|----------|--------|
| Keycloak の全体像・設計思想（80/20、opinionated） | [CONTRIBUTING_GUIDE_JA.md「1. Keycloak の全体像」](../../CONTRIBUTING_GUIDE_JA.md) |
| リポジトリ構造マップ | [CONTRIBUTING_GUIDE_JA.md「2. リポジトリ構造マップ」](../../CONTRIBUTING_GUIDE_JA.md) |
| Quarkus パッケージング | [CONTRIBUTING_GUIDE_JA.md「2.2 Quarkus パッケージング」](../../CONTRIBUTING_GUIDE_JA.md) |
| 主要機能と実装ファイルの対応表 | [CONTRIBUTING_GUIDE_JA.md「3. 主要機能と実装ファイルの対応表」](../../CONTRIBUTING_GUIDE_JA.md) |
| SPI / Provider アーキテクチャ | [CONTRIBUTING_GUIDE_JA.md「4. SPI / Provider アーキテクチャ」](../../CONTRIBUTING_GUIDE_JA.md) |

## 今後の掘り下げ候補（メモ）

ソースを読みながら、以下のようなトピックを別ノートに切り出していく:

- 認証フロー（Authentication Flow）の実行モデルと `services/` の該当コード
- トークン発行（OIDC / OAuth）の流れと `core/` のドメインモデル
- ストレージ層（`model/jpa`, Infinispan）とセッションのライフサイクル
- SPI ごとの拡張ポイントと典型的な Provider 実装

切り出したノートは本 README の一覧と [../README.md](../README.md) に追記する。

## 関連

- 用語集: [../glossary.md](../glossary.md)
- 一次ソース: [../../external/keycloak](../../external/keycloak)
