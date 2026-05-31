# トップレベル モジュール構成マップ

Keycloak リポジトリ（[../../external/keycloak](../../external/keycloak)、`release/26.6`、commit `66d4bd72b3`）のトップレベル ディレクトリと役割の一覧です。コードを読み始めるときの地図として使います。

> より詳しい解説（重要度の根拠や周辺知識）は [../../CONTRIBUTING_GUIDE_JA.md](../../CONTRIBUTING_GUIDE_JA.md)「2. リポジトリ構造マップ」を参照してください。

## ディレクトリ一覧

| ディレクトリ | 役割 | 重要度 |
|-------------|------|--------|
| [server-spi/](../../external/keycloak/server-spi/) | 公開 SPI（外部プロバイダ開発者向け） | ★★★ |
| [server-spi-private/](../../external/keycloak/server-spi-private/) | 内部 SPI（Keycloak コア用） | ★★★ |
| [services/](../../external/keycloak/services/) | サーバの中核ロジック（REST endpoint, 認証, 認可, ブローカ等） | ★★★ |
| [model/](../../external/keycloak/model/) | ストレージ層（JPA, Infinispan, storage） | ★★★ |
| [core/](../../external/keycloak/core/) | 共通のドメインモデル・JSON 表現 | ★★ |
| [common/](../../external/keycloak/common/) | ユーティリティ・共通ライブラリ | ★ |
| [crypto/](../../external/keycloak/crypto/) | 暗号化（FIPS 含む） | ★★ |
| [authz/](../../external/keycloak/authz/) | 認可エンジン（UMA, ABAC, RBAC）のコア | ★★★ |
| [authzen/](../../external/keycloak/authzen/) | AuthZEN（新しい認可仕様） | ★ |
| [federation/](../../external/keycloak/federation/) | LDAP / Kerberos / SSSD / ipa-tuura | ★★ |
| [saml-core/](../../external/keycloak/saml-core/) / [saml-core-api/](../../external/keycloak/saml-core-api/) | SAML プロトコル実装 | ★★ |
| [scim/](../../external/keycloak/scim/) | SCIM 2.0 サポート | ★ |
| [ssf/](../../external/keycloak/ssf/) | Shared Signals Framework | ★ |
| [adapters/](../../external/keycloak/adapters/) | 旧 SAML アダプタ等 | ★ |
| [rest/](../../external/keycloak/rest/) | REST 関連（admin-rest 等） | ★★ |
| [integration/](../../external/keycloak/integration/) | 統合用ライブラリ（client-cli, admin-client 等） | ★ |
| [themes/](../../external/keycloak/themes/) | デフォルトテーマ（login, account, admin） | ★★ |
| [quarkus/](../../external/keycloak/quarkus/) | Quarkus 上で動作するサーバ本体パッケージ | ★★★ |
| [operator/](../../external/keycloak/operator/) | Kubernetes Operator | ★★ |
| [js/](../../external/keycloak/js/) | フロントエンド（admin-ui, account-ui, admin-client） | ★★ |
| [test-framework/](../../external/keycloak/test-framework/) | 新テストフレームワーク（現在の標準） | ★★★ |
| [tests/](../../external/keycloak/tests/) | 新フレームワークで書かれたテスト | ★★★ |
| [testsuite/](../../external/keycloak/testsuite/) | deprecated な Arquillian ベースのテストスイート | ★ |
| [docs/](../../external/keycloak/docs/) | ビルド・テスト・寄稿用ドキュメント、guides（asciidoc） | ★★★ |
| [distribution/](../../external/keycloak/distribution/) | 配布物（zip / docker など）のパッケージ | ★ |

## 読む順番のヒント

1. コントリビュートの前提を掴む: [../../translate/project-docs/CONTRIBUTING.ja.md](../../translate/project-docs/CONTRIBUTING.ja.md)・[../../translate/contributor-docs/building.ja.md](../../translate/contributor-docs/building.ja.md)
2. 拡張モデルを理解する: `server-spi/` → `server-spi-private/` → 具体的な Provider 実装
3. 機能の流れを追う: `services/`（エンドポイント）→ `core/`（モデル）→ `model/`（永続化）
4. テストで挙動を確認する: [../../translate/contributor-docs/tests.ja.md](../../translate/contributor-docs/tests.ja.md)・[../../translate/contributor-docs/tests-development.ja.md](../../translate/contributor-docs/tests-development.ja.md)

## 関連

- 用語集: [../glossary.md](../glossary.md)
- アーキテクチャ インデックス: [README.md](README.md)
