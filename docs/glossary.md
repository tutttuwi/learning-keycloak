# IAM / Keycloak 用語集（日英対応）

Keycloak のソースコード・ドキュメントを読む際に頻出する用語をまとめます。翻訳ノート（[../translate/](../translate/)）と相互に参照してください。

## 認証・認可の基礎

| 用語 | 英語 | 説明 |
|------|------|------|
| IAM | Identity and Access Management | ID とアクセス権限の管理。Keycloak が提供する領域全体。 |
| 認証 | Authentication (AuthN) | 「誰であるか」を確認するプロセス。 |
| 認可 | Authorization (AuthZ) | 「何ができるか」を決定するプロセス。 |
| SSO | Single Sign-On | 1 度のログインで複数アプリにアクセスできる仕組み。 |
| MFA / 2FA | Multi-Factor / Two-Factor Authentication | 複数要素による認証（例: パスワード + TOTP）。 |
| OTP / TOTP | (Time-based) One-Time Password | ワンタイムパスワード。TOTP は時刻ベース。 |

## プロトコル・標準

| 用語 | 英語 | 説明 |
|------|------|------|
| OIDC | OpenID Connect | OAuth 2.0 上の認証レイヤ。ID トークンを発行する。 |
| OAuth 2.0 | OAuth 2.0 | 認可のためのフレームワーク。アクセストークンを発行する。 |
| SAML | Security Assertion Markup Language | XML ベースの SSO / フェデレーションプロトコル（SAML 2.0）。 |
| UMA | User-Managed Access | OAuth 2.0 拡張。きめ細かいリソース共有・認可（UMA 2.0）。 |
| SCIM | System for Cross-domain Identity Management | ユーザ／グループのプロビジョニング用標準（SCIM 2.0）。 |
| SPNEGO | Simple and Protected GSSAPI Negotiation Mechanism | ブラウザ経由の Kerberos 認証で使われる仕組み。 |
| SSF | Shared Signals Framework | セキュリティイベント共有のためのフレームワーク。 |
| AuthZEN | AuthZEN | 新しい認可仕様。`authzen/` モジュールで扱う。 |

## Keycloak のドメインモデル

| 用語 | 英語 | 説明 |
|------|------|------|
| レルム | Realm | ユーザ・クライアント・ロールなどを分離する最上位の単位。`master` realm が管理用。 |
| クライアント | Client | Keycloak に認証/認可を委ねるアプリやサービス。 |
| ロール | Role | 権限の集合。realm role と client role がある。 |
| グループ | Group | ユーザの集合。ロールをまとめて割り当てられる。 |
| ユーザ | User | 認証される主体。 |
| User Federation | User Federation | LDAP / Kerberos など外部ユーザストアと連携する仕組み。 |
| Identity Brokering | Identity Brokering | 外部 IdP（Google, GitHub 等）を介して認証する仕組み。 |
| IdP | Identity Provider | ID を提供する側。Keycloak は IdP にも RP にもなれる。 |
| Mapper | Mapper | 属性・ロールをトークンやユーザにマッピングする設定。 |
| transient user | Transient User | DB に保存されない一時ユーザ。詳細は [../translate/contributor-docs/transient-users.ja.md](../translate/contributor-docs/transient-users.ja.md)。 |
| 認証フロー | Authentication Flow | ログイン時に実行されるステップの連なり（例: `first broker login`）。 |
| セッション | Session | user session と client session がある。offline session は長期保持用。 |

## アーキテクチャ・拡張

| 用語 | 英語 | 説明 |
|------|------|------|
| SPI | Service Provider Interface | Keycloak の拡張ポイント。public SPI と private SPI がある。 |
| Provider | Provider | SPI に対する具体的な実装。 |
| Quarkus | Quarkus | Keycloak サーバ本体が乗る Java フレームワーク。ビルド時最適化が特徴。 |
| Infinispan | Infinispan | 分散キャッシュ／データグリッド。セッション等のキャッシュに利用。 |
| Liquibase | Liquibase | DB スキーマのマイグレーションツール。change-set で管理。詳細は [../translate/contributor-docs/updating-database-schema.ja.md](../translate/contributor-docs/updating-database-schema.ja.md)。 |
| JPA | Jakarta Persistence API | DB アクセスの標準 API。`model/jpa` で利用。 |
| テーマ | Theme | login / account / admin の UI 外観。`themes/` に格納。 |
| アダプタ | Adapter | アプリ側に組み込む Keycloak 連携ライブラリ（旧 SAML アダプタ等）。 |
| Operator | Operator | Kubernetes 上で Keycloak を運用するためのコントローラ。 |

## 開発・コントリビュート

| 用語 | 英語 | 説明 |
|------|------|------|
| triage | Triage | Issue の妥当性確認と優先度付け。詳細は [../translate/contributor-docs/bug-triage.ja.md](../translate/contributor-docs/bug-triage.ja.md)。 |
| バックポート | Backport | 修正を過去のリリースブランチへ取り込むこと。 |
| リグレッション | Regression | 以前は動いていた機能が壊れること。 |
| rebase / squash | Rebase / Squash | コミット履歴の整理。PR は単一コミットに squash する。 |
| sign-off | Sign-off | DCO 準拠のためのコミット署名（`git commit --signoff`）。 |
| Spotless | Spotless | コードフォーマットのチェック／適用ツール。 |
| Weblate | Weblate | UI 翻訳（i18n）の Web プラットフォーム。詳細は [../translate/contributor-docs/translation.ja.md](../translate/contributor-docs/translation.ja.md)。 |
| CNCF | Cloud Native Computing Foundation | Keycloak が所属する財団（incubating プロジェクト）。 |

## 関連

- 総合ガイド: [../CONTRIBUTING_GUIDE_JA.md](../CONTRIBUTING_GUIDE_JA.md)
- モジュール構成: [architecture/module-map.md](architecture/module-map.md)
