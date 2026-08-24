# Keycloak コントリビュート学習ロードマップ（日本語版）

> 本ドキュメントは Keycloak へコントリビュートするにあたって押さえておくべき項目を網羅した非公式の日本語学習ガイドです。
> 公式情報は常に [keycloak.org/documentation](https://www.keycloak.org/documentation) を一次ソースとしてください。
> 本ドキュメントの最終更新時の git ブランチは `main` (commit f9e275318c) です。

---

## 目次

1. [Keycloak の全体像](#1-keycloak-の全体像)
2. [リポジトリ構造マップ](#2-リポジトリ構造マップ)
3. [主要機能と実装ファイルの対応表](#3-主要機能と実装ファイルの対応表)
4. [SPI / Provider アーキテクチャ](#4-spi--provider-アーキテクチャ)
5. [開発環境セットアップ](#5-開発環境セットアップ)
6. [テスト戦略](#6-テスト戦略)
7. [コントリビュート ワークフロー](#7-コントリビュート-ワークフロー)
8. [学習ロードマップ](#8-学習ロードマップ)
9. [気をつけるべきこと（落とし穴集）](#9-気をつけるべきこと落とし穴集)
10. [公式ドキュメント リファレンス](#10-公式ドキュメント-リファレンス)
11. [追加リソース](#11-追加リソース)

---

## 1. Keycloak の全体像

### 1.1 プロジェクトの位置づけ

- **Keycloak は CNCF Incubating プロジェクト**で、IAM (Identity and Access Management) を提供する OSS。
- 公式ガバナンスは [GOVERNANCE.md](external/keycloak/GOVERNANCE.md) と [MAINTAINERS.md](external/keycloak/MAINTAINERS.md) を参照。
- CNCF プロジェクトとしての情報: [docs/cncf.md](external/keycloak/docs/cncf.md)。

### 1.2 提供する主要機能

| カテゴリ           | 機能                                         | 公式ガイド                                                                                                                       |
| ------------------ | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| 認証               | OIDC, OAuth 2.0, SAML 2.0                    | [securing-apps](https://www.keycloak.org/guides#securing-apps)                                                                   |
| 認可               | Fine-grained Authorization (UMA 2.0)         | [Authorization Services Guide](https://www.keycloak.org/docs/latest/authorization_services/)                                     |
| User Federation    | LDAP, Kerberos, SSSD, ipa-tuura              | [Server Admin: User Federation](https://www.keycloak.org/docs/latest/server_admin/#_user-storage-federation)                     |
| Identity Brokering | Social IdP (Google, GitHub等), OIDC/SAML IdP | [Server Admin: Identity Brokering](https://www.keycloak.org/docs/latest/server_admin/#_identity_broker)                          |
| アカウント管理     | Account Console, セルフサービス              | [Account Console](https://www.keycloak.org/docs/latest/server_admin/#assembly-managing-user-account_server_administration_guide) |
| 管理               | Admin Console, Admin REST API                | [Server Admin Guide](https://www.keycloak.org/docs/latest/server_admin/)                                                         |
| イベント / 監査    | Event Listener, Admin Events                 | [Events Guide](https://www.keycloak.org/docs/latest/server_admin/#configuring-auditing-to-track-events)                          |
| 拡張               | SPI による Provider 実装                     | [Server Developer Guide](https://www.keycloak.org/docs/latest/server_development/)                                               |

### 1.3 設計思想（Vision）

[GOVERNANCE.md#vision](external/keycloak/GOVERNANCE.md#vision) より:

- **80/20 ルール**: 80% のユースケースは標準機能でカバー、残り 20% は custom extension で対応。
- 軽量・使いやすさ・"opinionated" であることを重視。
  - **"opinionated" とは**: ソフトウェア設計の用語で「明確な思想・推奨パターンを持ち、ユーザーに『正しいやり方』を提示する」スタイルを指す（反対語は "unopinionated" = 何でもできるが何が正解か曖昧）。例: Rails や Next.js は opinionated、Express は unopinionated。
  - **Keycloak における意味**: 「あらゆる設定を全部組み込んで自由度を最大化する」のではなく、**よくあるユースケースに最適化された推奨フローを用意し、それ以外は SPI による拡張で対応させる**という方針。たとえば認証フローや UI のカスタマイズは、ビルトインで全パターン用意するのではなく「デフォルト + 拡張ポイント」で提供される。
  - **コントリビュート上の影響**: 「○○な設定オプションを追加したい」「△△なフラグを増やしたい」という PR は、**「それは本当に標準機能であるべきか？SPI で済まないか？」という観点でレビューされる**。標準機能化を主張する場合は、その必要性を Discussion で示すことが求められる。
- **巨大化を避ける**。標準機能化の提案には Discussion → デザインドキュメント → PR の手続きが必要。

---

## 2. リポジトリ構造マップ

### 2.1 トップレベル ディレクトリ

| ディレクトリ                                                                                    | 役割                                                         | 重要度 |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------ | ------ |
| [server-spi/](external/keycloak/server-spi/)                                                    | 公開 SPI (外部プロバイダ開発者向け)                          | ★★★    |
| [server-spi-private/](external/keycloak/server-spi-private/)                                    | 内部 SPI (Keycloak コア用)                                   | ★★★    |
| [services/](external/keycloak/services/)                                                        | サーバの中核ロジック (REST endpoint, 認証, 認可, ブローカ等) | ★★★    |
| [model/](external/keycloak/model/)                                                              | ストレージ層 (JPA, Infinispan, storage)                      | ★★★    |
| [core/](external/keycloak/core/)                                                                | 共通のドメインモデル・JSON 表現                              | ★★     |
| [common/](external/keycloak/common/)                                                            | ユーティリティ・共通ライブラリ                               | ★      |
| [crypto/](external/keycloak/crypto/)                                                            | 暗号化（FIPS含む）                                           | ★★     |
| [authz/](external/keycloak/authz/)                                                              | 認可エンジン (UMA, ABAC, RBAC) のコア                        | ★★★    |
| [authzen/](external/keycloak/authzen/)                                                          | AuthZEN (新しい認可仕様)                                     | ★      |
| [federation/](external/keycloak/federation/)                                                    | LDAP / Kerberos / SSSD / ipa-tuura                           | ★★     |
| [saml-core/](external/keycloak/saml-core/) / [saml-core-api/](external/keycloak/saml-core-api/) | SAML プロトコル実装                                          | ★★     |
| [scim/](external/keycloak/scim/)                                                                | SCIM 2.0 サポート                                            | ★      |
| [ssf/](external/keycloak/ssf/)                                                                  | Shared Signals Framework                                     | ★      |
| [adapters/](external/keycloak/adapters/)                                                        | 旧 SAML アダプタ等                                           | ★      |
| [rest/](external/keycloak/rest/)                                                                | REST 関連 (admin-rest 等)                                    | ★★     |
| [integration/](external/keycloak/integration/)                                                  | 統合用ライブラリ (client-cli, admin-client 等)               | ★      |
| [themes/](external/keycloak/themes/)                                                            | デフォルトテーマ (login, account, admin)                     | ★★     |
| [quarkus/](external/keycloak/quarkus/)                                                          | Quarkus 上で動作するサーバ本体パッケージ                     | ★★★    |
| [operator/](external/keycloak/operator/)                                                        | Kubernetes Operator                                          | ★★     |
| [js/](external/keycloak/js/)                                                                    | フロントエンド (admin-ui, account-ui, admin-client)          | ★★     |
| [test-framework/](external/keycloak/test-framework/)                                            | 新テストフレームワーク (現在の標準)                          | ★★★    |
| [tests/](external/keycloak/tests/)                                                              | 新フレームワークで書かれたテスト                             | ★★★    |
| [testsuite/](external/keycloak/testsuite/)                                                      | **deprecated** な Arquillian ベースのテストスイート          | ★      |
| [docs/](external/keycloak/docs/)                                                                | ビルド・テスト・寄稿用ドキュメント、guides (asciidoc)        | ★★★    |
| [distribution/](external/keycloak/distribution/)                                                | 配布物 (zip / docker など) のパッケージ                      | ★      |

### 2.2 Quarkus パッケージング (重要)

KeycloakはQuarkusエクステンションとして提供されます。詳細は [quarkus/README.md](external/keycloak/quarkus/README.md)。

#### 2.2.1 そもそも Quarkus とは

- **Quarkus** は Red Hat が中心となって開発しているJava フレームワーク (公式: [quarkus.io](https://quarkus.io/))。
- 特徴:
  - **ビルド時最適化 (Build-time Boot)**: 通常 Spring 等は起動時にクラスパスを走査・DI コンテナを構築するが、Quarkus は**ビルド時に処理を完了**させて起動時の処理を最小化する。これにより起動が数秒→ミリ秒オーダー、メモリ使用量も大幅減。
  - **GraalVM ネイティブイメージ対応**: Java バイトコードを AOT (Ahead-of-Time) コンパイルしてネイティブバイナリ化可能。コンテナ環境/クラウド向けに最適化されている。
  - **MicroProfile / Jakarta EE 準拠**: REST (Jakarta REST), CDI, JPA, JSON-B 等の標準仕様を使える。
  - **Live Reload**: 開発モード (`quarkus:dev`) でコードを変更すると即座に反映。

#### 2.2.2 Quarkus エクステンション (Extension) とは

- Quarkus 上で**機能を追加するためのモジュール仕組み**。Spring Boot で言う Starter に近い概念だが、より深く Quarkus と統合されている。
- **2 つのモジュールから構成される**（Quarkus の規約）:
  - `deployment` … **ビルド時に実行される**コード。Jandex (Java インデックス) を使ってクラスを解析し、設定や初期化処理を「凍結」する。
  - `runtime` … **実行時に動く**コード。実際のロジック本体。
- ビルド時にできることの例: SPI Provider の有効化判定、Hibernate メタデータの生成、Liquibase 初期化、設定値のバインディングなど。**「起動時にやっていた処理」を「ビルド時」に移すことで起動が高速化される**。
- 公式ガイド: [Writing Your Own Extension](https://quarkus.io/guides/writing-extensions)。

#### 2.2.3 Keycloak が Quarkus エクステンションになっているメリット

1. **起動の高速化**（数秒〜10秒オーダー、以前の WildFly 版から大幅改善）。
2. **メモリ効率の向上**（クラウド/コンテナ環境で重要）。
3. **設定の一元化**: `kc.sh` から見える設定オプション (`--features=…`, `--db=…` 等) は Quarkus の設定システム (`@ConfigMapping`, `application.properties`) を通じて統一的に扱える。
4. **ビルド時最適化 (`kc.sh build`)**: 本番起動前に `kc.sh build` で構成を確定させて最適化された artifact を生成する設計。これは Quarkus の "augmentation" の仕組みそのもの。

```
external/keycloak/quarkus/
├── config-api/    # 設定APIの抽象化 (REST services 等が直接 Quarkus に依存しないようにするレイヤ)
├── container/     # Dockerファイル
├── deployment/    # ビルド時処理 (SPI lookup, Hibernate設定, Liquibase初期化等)
├── runtime/       # 実行時コード (実際のサーバロジック)
├── server/        # サーバアーティファクト生成
├── dist/          # 配布物パッケージング (zip/tar.gz)
└── tests/         # Quarkus配布物の統合テスト
```

#### 2.2.4 コントリビュート時の重要ポイント

- **SPI の登録・Provider の有効/無効判定は `external/keycloak/quarkus/deployment` のビルドステップ (`@BuildStep` 付きメソッド) 内で行われます**。新しい SPI を追加する場合、deployment 側のロジックも理解が必要です。
- **`@Recorder` パターン**: ビルド時に「実行時に呼ぶ処理」を予約する仕組み。runtime 側に `@Recorder` クラス、deployment 側からそれを呼ぶ流れを覚えておくと読みやすくなる。
- **設定オプションの追加**: `kc.sh` のフラグを増やす場合は `external/keycloak/quarkus/runtime` 側に `@ConfigMapping` インターフェイス追加 + [docs/updating-server-config.md](external/keycloak/docs/updating-server-config.md) 参照。
- **ネイティブイメージ対応**: Keycloak 自体はネイティブイメージとして配布されていないが、コード内で **リフレクション/プロキシ生成を多用する箇所は将来の互換性に注意**。
- **Quarkus バージョン更新**: `external/keycloak/quarkus/set-quarkus-version.sh` で管理。バージョン上げは互換性問題が多いのでメンテナと要相談。

### 2.3 フロントエンド ([js/](external/keycloak/js/))

#### 2.3.1 技術スタック全体像

- **言語**: TypeScript
- **UI ライブラリ**: React 18+
- **デザインシステム**: [PatternFly v5](https://www.patternfly.org/) (Red Hat 製のエンタープライズ UI コンポーネント集)
- **ビルドツール**: [Vite](https://vitejs.dev/) (開発時の HMR + 本番ビルドの両方)
- **ルーティング**: React Router
- **状態管理**: 主に React Context + React Hook Form
- **i18n**: i18next (翻訳は Weblate 経由)
- **テスト**: Vitest (unit), Playwright (E2E)
- **パッケージ管理**: pnpm + pnpm-workspace (monorepo)
- **ビルドオーケストレーション**: [wireit](https://github.com/google/wireit) (`pnpm` スクリプトの依存関係解決・キャッシュ)
- **Maven 連携**: `frontend-maven-plugin` 経由で Java/Maven のビルドプロセスに組み込まれる

#### 2.3.2 トップレベル構造

```
external/keycloak/js/                       # ← pnpm-workspace のルート
├── package.json                            # workspace 設定 (monorepo root)
├── pnpm-workspace.yaml                     # workspace に含めるパッケージ列挙
├── pnpm-lock.yaml                          # 全パッケージ統一の lock file
├── pom.xml                                 # Maven 親 (Java側ビルドから JS を呼び出すためのブリッジ)
├── eslint.config.js                        # ESLint 設定 (Flat config)
├── tsconfig.json / tsconfig.eslint.json    # TypeScript 設定
├── osv-scanner.toml                        # 依存脆弱性スキャナ設定
├── CODING_GUIDELINES.md                    # JS/TS コード規約
├── README.md
│
├── apps/                                   # アプリ (実際にユーザーが触る UI)
│   ├── admin-ui/                           # 管理コンソール
│   ├── account-ui/                         # ユーザー向けアカウント管理画面
│   ├── keycloak-server/                    # UI 開発用にローカル Keycloak を起動するラッパー
│   └── create-keycloak-theme/              # テーマ用プロジェクトを scaffold する CLI ツール
│
├── libs/                                   # 内部ライブラリ (apps から参照)
│   ├── ui-shared/                          # admin-ui と account-ui で共通利用する UI 部品
│   └── keycloak-admin-client/              # Admin REST API を叩く TypeScript クライアント (npm 公開)
│
└── themes-vendor/                          # サードパーティ製テーマ素材 (PatternFly CSS 等を取り込む)
```

#### 2.3.3 admin-ui ディレクトリ詳細 ([js/apps/admin-ui/](external/keycloak/js/apps/admin-ui/))

```
admin-ui/
├── package.json              # 依存・スクリプト定義 (build, dev, lint, test, test:integration)
├── pom.xml                   # Maven プロジェクト定義 ※下の 2.3.5 参照
├── vite.config.ts            # Vite 設定 (dev server、本番ビルド、エイリアス、プラグイン)
├── tsconfig.json             # TS 設定 (アプリ用)
├── tsconfig.node.json        # TS 設定 (vite.config.ts 等の Node 実行ファイル用)
├── playwright.config.ts      # E2E テスト設定 (Playwright)
├── README.md / CONTRIBUTING.md
│
├── public/                   # Vite が静的配信する素材 (favicon, logo 等)
│
├── src/                      # アプリのソース本体
│   ├── App.tsx               # アプリ全体のエントリ (Router + Provider のセットアップ)
│   ├── Root.tsx              # 認証コンテキスト・i18n の最上位ラッパー
│   ├── PageHeader.tsx        # ヘッダ (User dropdown, Realm switcher 等)
│   ├── PageNav.tsx           # 左サイドナビ
│   ├── Banners.tsx           # トップに出すバナー (notification 等)
│   ├── admin-client.ts       # keycloak-admin-client インスタンスを生成・共有
│   ├── environment.ts        # 実行環境設定 (server URL, realm 等の注入)
│   ├── help-urls.ts          # 各画面 → ドキュメント URL のマップ
│   │
│   ├── clients/              # クライアント管理画面
│   ├── client-scopes/        # Client Scope 管理
│   ├── realm/                # Realm 設定
│   ├── realm-settings/       # Realm の詳細設定
│   ├── realm-roles/          # Realm Role 管理
│   ├── user/                 # ユーザ管理
│   ├── user-federation/      # User Federation (LDAP 等) 設定
│   ├── groups/               # グループ管理
│   ├── sessions/             # セッション一覧
│   ├── events/               # イベント (audit log) ビュー
│   ├── authentication/       # 認証フロー編集
│   ├── identity-providers/   # IdP 設定
│   ├── organizations/        # Organizations 機能
│   ├── permissions-configuration/  # 細粒度認可設定
│   ├── workflows/            # ワークフロー機能
│   ├── dashboard/            # トップダッシュボード
│   │
│   ├── components/           # 機能横断の再利用コンポーネント
│   ├── context/              # React Context (Realm, Auth, Whoami 等)
│   ├── page/                 # ページレイアウト共通テンプレート
│   ├── root/                 # トップレベル補助 (loading 等)
│   ├── utils/                # 汎用ユーティリティ
│   └── i18n/                 # 翻訳リソース (locale ごとの .json)
│
├── test/                     # Playwright E2E テスト
│
├── maven-resources/          # ※下の 2.3.5 参照
│   └── META-INF/keycloak-themes.json   # Keycloak テーマ登録ファイル (Java側に拾わせる)
├── maven-resources-community/  # コミュニティ翻訳 (オプショナル resource)
└── target/                   # Maven のビルド出力 (vite build の成果物がここに入る)
```

**画面構造とリポジトリの対応**: 左サイドナビの各メニュー (Clients / Users / Groups / ...) と src 直下のフォルダ名がだいたい 1:1 で対応しています。Admin Console で「○○の画面を直したい」と思ったらフォルダ名で grep すれば該当ファイルに到達できる、というのが基本パターン。

#### 2.3.4 ライブラリ (libs/) の役割

**[js/libs/ui-shared/](external/keycloak/js/libs/ui-shared/)** — admin-ui と account-ui で共通利用する UI 部品集

```
ui-shared/src/
├── main.ts          # public API のエントリポイント (バレル export)
├── alerts/          # Alert / Toast コンポーネント
├── buttons/         # 各種ボタン
├── controls/        # フォームコントロール
├── select/          # Select コンポーネント
├── continue-cancel/ # 確認モーダル用ボタンペア
├── scroll-form/     # 長いフォーム向け
├── masthead/        # ヘッダ用部品
├── icons/           # SVG アイコン
├── user-profile/    # User Profile (動的属性) フォーム描画
├── context/         # 共通 Context
└── utils/           # 共通ユーティリティ
```

**[js/libs/keycloak-admin-client/](external/keycloak/js/libs/keycloak-admin-client/)** — Admin REST を呼ぶ TypeScript クライアント (`@keycloak/keycloak-admin-client` として npm 公開)

```
keycloak-admin-client/
├── package.json
├── pom.xml
├── openapi.yaml             # ★ Admin REST API の OpenAPI 仕様 (型生成の元データ)
├── src/
│   ├── client.ts            # メインの KeycloakAdminClient クラス
│   ├── resources/           # 各エンドポイント単位のラッパ (1ファイル=1リソース)
│   │   ├── users.ts         # /admin/realms/{realm}/users 系
│   │   ├── clients.ts       # /admin/realms/{realm}/clients 系
│   │   ├── realms.ts        # /admin/realms 系
│   │   ├── groups.ts
│   │   ├── roles.ts
│   │   ├── identityProviders.ts
│   │   ├── authenticationManagement.ts
│   │   ├── organizations.ts
│   │   ├── components.ts
│   │   ├── clientPolicies.ts
│   │   ├── userStorageProvider.ts
│   │   ├── attackDetection.ts
│   │   ├── cache.ts
│   │   ├── workflows.ts
│   │   ├── serverInfo.ts
│   │   ├── whoAmI.ts
│   │   ├── agent.ts         # HTTP 通信の中核 (fetch ラッパ)
│   │   └── resource.ts      # リソースの基底クラス
│   └── defs/                # OpenAPI から生成された TypeScript 型定義
└── test/                    # Mocha + chai ベースの API テスト (本物の Keycloak に接続)
```

##### `openapi.yaml` の役割

- **Admin REST API の機械可読な仕様書 (OpenAPI 3.0 形式)**。Java 側 [docs/guides/admin-api/](external/keycloak/docs/guides/admin-api/) で Maven プラグインから生成され、ここにコピーされる流れ。
- **用途 1: 型生成** — TypeScript 型定義 (`src/defs/`) を自動生成する元。サーバ側 (`@Schema` アノテーション付き Java クラス) と TypeScript 側 (UI が扱うレスポンス型) が**ズレないように一元管理**する仕組み。
- **用途 2: ドキュメント** — [Admin REST API ドキュメント](https://www.keycloak.org/docs-api/latest/rest-api/index.html) もこの YAML を元に生成。
- **コントリビュート上の重要ポイント**: Admin REST にエンドポイントを追加する場合、Java 側を変更 → `mvn install` で OpenAPI 再生成 → `openapi.yaml` 更新 → 必要なら `src/resources/` にラッパ追加 → UI 側で使う、という流れになる。

#### 2.3.5 各 `pom.xml` の役割（Maven と JS の橋渡し）

「なぜ JS プロジェクトに pom.xml が？」という疑問の答え:

- **Keycloak の正式なビルドフローは Maven (`external/keycloak` で `./mvnw clean install`)** で、JS ビルドもその一部として実行される必要がある。
- 各 `pom.xml` は **`frontend-maven-plugin`** を使って Maven の中から `pnpm install` / `pnpm build` を呼ぶ。これで「Java 開発者は `external/keycloak` で `./mvnw` だけ実行すれば UI も含めて全部ビルドされる」状態を実現している。
- ビルド成果物 (`vite build` で生成された `dist/`) は最終的に `target/classes/theme/keycloak.v2/admin/resources/` に配置される → 通常の Maven jar として packaging される → **Keycloak のテーマとしてサーバに組み込まれる**。
- `maven-resources/META-INF/keycloak-themes.json` がそのテーマを Keycloak のテーマレジストリに登録する宣言ファイル。
- **`-Dskip.npm`** フラグで JS ビルドをスキップできる (Java 側だけ触る場合の時間短縮用)。

**まとめると**: `pom.xml` は「Java のビルドシステムから JS のビルドを呼び出すアダプタ」であり、JS ビルド (Vite) の成果物を **Keycloak のテーマ JAR にパッケージング**するためのインフラ。

#### 2.3.6 UI 開発時のフロー (代表例)

1. `cd external/keycloak/js && pnpm install` — 依存インストール (workspace なので一度で全パッケージ揃う)。
2. `cd apps/keycloak-server && pnpm dev` — テスト用の Keycloak バックエンドを起動 (もしくは別途 Java サーバを `start-dev`)。※ 手順 1 のディレクトリからの相対パス。
3. `cd apps/admin-ui && pnpm dev` — Vite dev server を起動 (HMR 有効、デフォルトで `http://localhost:8080`)。※ 同上。
4. ブラウザでアクセス → 修正 → 即時反映。
5. テスト: `pnpm test` (unit), `pnpm test:integration` (Playwright)。
6. lint: `pnpm lint`。

#### 2.3.7 コーディング規約

詳細: [js/CODING_GUIDELINES.md](external/keycloak/js/CODING_GUIDELINES.md)


---

## 3. 主要機能と実装ファイルの対応表

### 3.1 認証 (Authentication)

実装ルート: [services/src/main/java/org/keycloak/authentication/](external/keycloak/services/src/main/java/org/keycloak/authentication/)

| サブパッケージ                 | 役割                                                                |
| ------------------------------ | ------------------------------------------------------------------- |
| `authenticators/browser`       | ブラウザベース認証 (ユーザー名/パスワード, Cookie, OTP, WebAuthn等) |
| `authenticators/directgrant`   | Resource Owner Password Credentials Grant                           |
| `authenticators/client`        | クライアント認証 (client_secret, JWT, mTLS)                         |
| `authenticators/broker`        | IdP ブローカリング時のフロー                                        |
| `authenticators/conditional`   | 条件付きステップ (Role, User Attribute等)                           |
| `authenticators/x509`          | クライアント証明書認証                                              |
| `authenticators/sessionlimits` | セッション数制限                                                    |
| `requiredactions`              | "Required Actions" (パスワード更新, 利用規約同意等)                 |
| `forms`                        | フォームベース認証 (Registration, Reset Password)                   |
| `actiontoken`                  | 各種 Action Token (招待, メール確認等)                              |
| `otp`                          | OTP (TOTP/HOTP) ロジック                                            |

SPI 定義側: [server-spi-private/src/main/java/org/keycloak/authentication/](external/keycloak/server-spi-private/src/main/java/org/keycloak/authentication/)

公式: [Server Developer: Authenticator SPI](https://www.keycloak.org/docs/latest/server_development/#_auth_spi)

### 3.2 認可 (Authorization)

- コアエンジン: [authz/](external/keycloak/authz/) と [authz/policy/](external/keycloak/authz/policy/) 配下
- REST/管理層: [services/src/main/java/org/keycloak/authorization/](external/keycloak/services/src/main/java/org/keycloak/authorization/)
  - `admin/` ... Resource / Scope / Policy / Permission の管理API
  - `protection/` ... Protection API (PAT, Token Introspection, Permission Ticket)
  - `policy/` ... Policy Evaluator (JS/JavaScript, Role, Time, Aggregate等)

公式: [Authorization Services Guide](https://www.keycloak.org/docs/latest/authorization_services/)

### 3.3 プロトコル実装

実装ルート: [services/src/main/java/org/keycloak/protocol/](external/keycloak/services/src/main/java/org/keycloak/protocol/)

| プロトコル                      | パッケージ                                           | 関連仕様                                                                                                               |
| ------------------------------- | ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| OIDC / OAuth 2.0                | `oidc/`, `oauth2/`                                   | [RFC 6749](https://www.rfc-editor.org/rfc/rfc6749), [OIDC Core](https://openid.net/specs/openid-connect-core-1_0.html) |
| SAML 2.0                        | `saml/` + [saml-core/](external/keycloak/saml-core/) | SAML 2.0 Profiles                                                                                                      |
| OID4VC (Verifiable Credentials) | `oid4vc/`                                            | OpenID for Verifiable Credentials                                                                                      |
| Docker Registry v2              | `docker/`                                            | Docker Registry Auth Spec                                                                                              |

OIDC 関連の重要パッケージ:
- `oidc/endpoints/` ... `TokenEndpoint`, `AuthorizationEndpoint`, `UserInfoEndpoint`, `LogoutEndpoint` 等
- `oidc/grants/` ... 各種 Grant 実装 (Authorization Code, Refresh, CIBA, Token Exchange等)
- `oidc/mappers/` ... Protocol Mapper (claim 編集)

### 3.4 Identity Brokering

実装ルート: [services/src/main/java/org/keycloak/broker/](external/keycloak/services/src/main/java/org/keycloak/broker/)

| パッケージ               | 役割                       |
| ------------------------ | -------------------------- |
| `oidc/`                  | 汎用 OIDC ブローカ         |
| `saml/`                  | 汎用 SAML ブローカ         |
| `oauth/`                 | OAuth2 (非 OIDC) ベース    |
| `kubernetes/`            | Kubernetes Service Account |
| `spiffe/`                | SPIFFE                     |
| `jwtauthorizationgrant/` | JWT Bearer 形式            |
| `provider/`              | ブローカ共通 SPI 実装      |

ソーシャル IdP は別パッケージ: [services/src/main/java/org/keycloak/social/](external/keycloak/services/src/main/java/org/keycloak/social/) (`google`, `github`, `facebook`, `microsoft`, `gitlab`, `linkedin`, `bitbucket`, `paypal`, `instagram`, `openshift`, `stackoverflow`, `twitter`)

### 3.5 User Storage / Federation

実装ルート: [federation/](external/keycloak/federation/)

| ディレクトリ           | 機能                         |
| ---------------------- | ---------------------------- |
| `federation/ldap/`     | LDAP / Active Directory 連携 |
| `federation/kerberos/` | Kerberos / SPNEGO 認証       |
| `federation/sssd/`     | SSSD (Linux PAM) 経由        |
| `federation/ipatuura/` | ipa-tuura (FreeIPA)          |

SPI: `org.keycloak.storage.UserStorageProvider` (server-spi)

公式: [Server Developer: User Storage SPI](https://www.keycloak.org/docs/latest/server_development/#_user-storage-spi)

### 3.6 ストレージ層 (Model)

実装ルート: [model/](external/keycloak/model/)

| ディレクトリ                                                          | 役割                                            |
| --------------------------------------------------------------------- | ----------------------------------------------- |
| `model/jpa/`                                                          | JPA (Hibernate) ベースの実装 (RDB 永続化)       |
| `model/infinispan/`                                                   | キャッシュ層 (Realm/User/Session/Login Failure) |
| `model/storage/`, `model/storage-private/`, `model/storage-services/` | ストレージ抽象化                                |

データベースマイグレーション: Liquibase を使用。新規スキーマ変更の手順は [docs/updating-database-schema.md](external/keycloak/docs/updating-database-schema.md)。

### 3.7 管理 REST API & Admin Console

- Admin REST: [services/src/main/java/org/keycloak/services/resources/admin/](external/keycloak/services/src/main/java/org/keycloak/services/resources/admin/)
- Account REST: [services/src/main/java/org/keycloak/services/resources/account/](external/keycloak/services/src/main/java/org/keycloak/services/resources/account/)
- OpenAPI 生成: [docs/guides/admin-api/](external/keycloak/docs/guides/admin-api/) と Maven プラグイン

公式 API リファレンス: [Admin REST API](https://www.keycloak.org/docs-api/latest/rest-api/index.html)

### 3.8 テーマ (UI)

- デフォルトテーマ: [themes/src/main/resources/theme/](external/keycloak/themes/) (base, keycloak, keycloak.v2 等)
- ログイン画面の FreeMarker ビュー: [services/src/main/java/org/keycloak/forms/login/freemarker/](external/keycloak/services/src/main/java/org/keycloak/forms/login/freemarker/)
- 公式: [Server Developer: Themes](https://www.keycloak.org/docs/latest/server_development/#_themes)

### 3.9 イベント / 監査

- SPI: [server-spi-private/src/main/java/org/keycloak/events/](external/keycloak/server-spi-private/src/main/java/org/keycloak/events/)
- 実装: [services/src/main/java/org/keycloak/events/](external/keycloak/services/src/main/java/org/keycloak/events/) (email / log)
- ストレージ: JPA Event Store

### 3.10 Operator (Kubernetes)

実装ルート: [operator/](external/keycloak/operator/)

- Quarkus + Java Operator SDK ベース。
- CRDs: `Keycloak`, `KeycloakRealmImport`。
- 公式: [Operator Guide](https://www.keycloak.org/guides#operator)

### 3.11 Account UI / Admin UI

- React + PatternFly。
- Admin UI: [js/apps/admin-ui/](external/keycloak/js/apps/admin-ui/)
- Account UI: [js/apps/account-ui/](external/keycloak/js/apps/account-ui/)
- Admin Client (TS): [js/libs/keycloak-admin-client/](external/keycloak/js/libs/keycloak-admin-client/)

---

## 4. SPI / Provider アーキテクチャ

Keycloakは **SPI (Service Provider Interface)** を中心に拡張される設計です。コントリビュートする上で**必須の理解項目**です。

### 4.1 主要 SPI 一覧

[server-spi/](external/keycloak/server-spi/) と [server-spi-private/](external/keycloak/server-spi-private/) に定義されています。代表的なもの:

| SPI                                                              | 用途                                  |
| ---------------------------------------------------------------- | ------------------------------------- |
| `UserStorageProvider`                                            | 外部ユーザーストア連携 (LDAP 等)      |
| `Authenticator` / `AuthenticatorFactory`                         | 認証ステップの実装                    |
| `RequiredActionProvider`                                         | "Required Action" の追加              |
| `IdentityProvider`                                               | 外部 IdP の追加                       |
| `ProtocolMapper`                                                 | トークン/Assertion へのクレーム追加   |
| `EventListenerProvider`                                          | イベント受信 (audit log等)            |
| `LoginFormsProvider`                                             | ログインフォーム描画 (通常FreeMarker) |
| `ThemeProvider` / `Theme`                                        | テーマ                                |
| `ClientStorageProvider`                                          | 外部クライアントストア                |
| `KeyProvider`                                                    | 署名鍵                                |
| `RealmResourceProvider`                                          | カスタム REST エンドポイント          |
| `Policy` / `PolicyProvider`                                      | 認可ポリシー                          |
| `PasswordHashProvider`                                           | パスワードハッシュアルゴリズム        |
| `UserProfileProvider`                                            | User Profile管理                      |
| `ClientPolicyConditionProvider` / `ClientPolicyExecutorProvider` | Client Policy (FAPI等)                |

### 4.2 Provider 実装の基本手順

1. SPI の Factory インターフェイスを実装。
2. `META-INF/services/<FactoryInterface>` ファイルに実装クラスを記載 (ServiceLoader 機構)。
3. `META-INF/keycloak-themes.json` などメタファイル (テーマの場合)。
4. JAR を `providers/` ディレクトリ配置、もしくは Quarkus の deployment 経由でビルド時組み込み。

公式: [Server Developer Guide](https://www.keycloak.org/docs/latest/server_development/)

### 4.3 KeycloakSession ライフサイクル

- リクエストごとに `KeycloakSession` が作成され、`KeycloakSessionFactory` から取得。
- セッション内で各 Provider の取得は `session.getProvider(XxxProvider.class)` パターン。
- DB トランザクションは `KeycloakTransactionManager` が制御。
- スレッドセーフ性: **Factory はシングルトン、Provider はリクエストスコープ**。Provider 内に状態を保持しないこと。

---

## 5. 開発環境セットアップ

### 5.1 必須ツール (公式 [docs/building.md](external/keycloak/docs/building.md))

- **JDK 17 / 21 / 25** (新しすぎる JDK はサポート外)
- Git
- Maven Wrapper (`external/keycloak` で `./mvnw`) ※ ローカル Maven を直接使わない
- Node.js (UI 開発時、`external/keycloak/js/` 配下は pnpm)

### 5.2 サーバビルド

```bash
cd external/keycloak

# 全モジュールビルド (テストスキップ)
./mvnw clean install -DskipTests

# Quarkus サーバのみ
./mvnw -pl quarkus/deployment,quarkus/dist -am -DskipTests clean install

# Operator を含めるには profile が必要
./mvnw clean install -Poperator -DskipTests
```

成果物の zip は `external/keycloak/quarkus/dist/target/` に出力。

### 5.3 サーバ起動 (開発モード)

```bash
cd external/keycloak/quarkus/server
../../mvnw quarkus:dev
```

または、ダウンロード版で:

```bash
bin/kc.sh start-dev
```

詳細: [quarkus/README.md](external/keycloak/quarkus/README.md)

### 5.4 IDE での注意 ([docs/building.md](external/keycloak/docs/building.md))

- **必ず最初に Maven でフルビルドを実行**してから IDE を開く（コード生成があるため）。
- IntelliJ IDEA では `Build → Build Project` を使用、`Rebuild Project` は使わない（生成クラスが消える）。

### 5.5 コード整形

```bash
cd external/keycloak
./mvnw spotless:check    # CIで実行される
./mvnw spotless:apply    # 自動整形
```

CONTRIBUTING.md にあるとおり、`spotless:apply` 前に一度コミットしてから差分を確認することが推奨されます。

### 5.6 関連スクリプト

- `external/keycloak/get-version.sh` ... 現在のバージョン取得
- `external/keycloak/set-version.sh` ... バージョン変更

---

## 6. テスト戦略

### 6.1 重要な前提

> **旧 testsuite (Arquillian) は deprecated**。新規テストは [test-framework/](external/keycloak/test-framework/) を使用すること。

詳細: [testsuite/DEPRECATED.md](external/keycloak/testsuite/DEPRECATED.md)

### 6.2 新テストフレームワーク

ドキュメント: [test-framework/docs/README.md](external/keycloak/test-framework/docs/README.md)

- [GETTING_STARTED.md](external/keycloak/test-framework/docs/GETTING_STARTED.md) - はじめに
- [WRITING_TESTS.md](external/keycloak/test-framework/docs/WRITING_TESTS.md) - テスト記述
- [RUNNING_TESTS.md](external/keycloak/test-framework/docs/RUNNING_TESTS.md) - 実行方法
- [CONFIG.md](external/keycloak/test-framework/docs/CONFIG.md) - 設定
- [DEBUGGING.md](external/keycloak/test-framework/docs/DEBUGGING.md) - デバッグ
- [EXTENSIONS.md](external/keycloak/test-framework/docs/EXTENSIONS.md) - 拡張機能の書き方
- [SUITES.md](external/keycloak/test-framework/docs/SUITES.md) - テストスイート
- [BEST_PRACTICES.md](external/keycloak/test-framework/docs/BEST_PRACTICES.md) - ベストプラクティス

### 6.3 テスト記述の方針 ([docs/tests-development.md](external/keycloak/docs/tests-development.md))

1. **統合/機能テスト中心**。Unit Test は util クラスなど限定的。
2. **モックフレームワーク禁止**（既存のものに従う）。
3. **ハムクレスト** (`org.hamcrest.MatcherAssert.assertThat`) を推奨。`org.junit.Assert.*` は避ける。
4. `RunOnServerTest` 経由でサーバ内部 API も使用可能（API非公開ロジックのテスト用）。

### 6.4 テストの場所

- 新規: [tests/base/](external/keycloak/tests/base/) (`org.keycloak.tests.*`)
- DBクラスタ系: [tests/clustering/](external/keycloak/tests/clustering/), [tests/webauthn/](external/keycloak/tests/webauthn/)
- 旧 (deprecated): [testsuite/integration-arquillian/tests/base/](external/keycloak/testsuite/integration-arquillian/tests/base/) (バグ修正時のみ追加可)

### 6.5 DB テスト

- デフォルトは H2 (in-memory)。
- 他DB: [docs/tests-db.md](external/keycloak/docs/tests-db.md) (PostgreSQL, MySQL, MariaDB, MSSQL, Oracle 等)
- test-framework に DB プロバイダ群が用意済み: [test-framework/db-*](external/keycloak/test-framework/)

### 6.6 OIDC コンフォーマンステスト

[docs/tests-oidc-conformance.md](external/keycloak/docs/tests-oidc-conformance.md) を参照。

### 6.7 CI

[.github/workflows/ci.yml](external/keycloak/.github/workflows/ci.yml) が主要 CI。Pull Request 時にはこれが走ります。
- `js-ci.yml` ... UI 系
- `operator-ci.yml` ... Operator
- `quarkus-next.yml` ... Quarkus 開発版互換
- `version-compatibility-matrix.yml` ... DB/JDKマトリクス

---

## 7. コントリビュート ワークフロー

### 7.1 公式 CONTRIBUTING ([CONTRIBUTING.md](external/keycloak/CONTRIBUTING.md))

PR 前のチェックリスト:

1. **変更内容について Discussion を起こす**（小さな fix のみ skip 可）。
2. **GitHub Issue が PR にリンクされている**。
3. **1 PR = 1 機能/変更**。
4. **1 commit per PR** (squash 必須)。
5. PR が **main ブランチに rebase** されている (`git pull` ではなく `git rebase`)。
6. **適切な commit メッセージ + issue リンク** (`Closes #1234`)。
7. **無関係なコードを変更しない** (リファクタは別 PR)。
8. **テストを含める** (機能/統合テスト)。
9. **ドキュメントを含める**。
10. **Signed-off-by** (`git commit --signoff`) - DCO 必須。
    - **Signed-off-by とは**: コミットメッセージの末尾に `Signed-off-by: Your Name <your@email>` という 1 行を追加するもの。`git commit --signoff` (短縮形 `git commit -s`) を付けると Git が自動で挿入してくれる。
    - **これは何の宣言か**: [DCO (Developer Certificate of Origin)](https://developercertificate.org/) という Linux Kernel 発祥のルールへの同意表明。「**このコードは自分が書いた、または適切にライセンスされた元コードを元にしたものであり、Keycloak のライセンス (Apache 2.0) で配布される権利を持っている**」と署名する意味になる。
    - **CLA との違い**: 一部の OSS プロジェクトでは CLA (Contributor License Agreement) という別途の契約書サインを要求するが、Keycloak は **DCO 方式**を採用。DCO は CLA より軽量で、コミットごとの 1 行宣言だけで完結する。
    - **抜けるとどうなる**: CI で **DCO チェックが失敗**して PR がマージできなくなる。後から付け直す場合は `git rebase HEAD~N --signoff` で過去 N 件のコミットに一括で付与可能。
    - **設定の自動化**: `git config --global format.signoff true` で `git commit` 時に自動付与されるようにしておくと忘れない。
    - **commit メッセージの最終形イメージ**:

      ```text
      Fix login form validation

      Validate email format on the client side before submission.

      Closes #1234

      Signed-off-by: Taro Tanaka <taro.tanaka@gmail.com>
      ```

### 7.2 新規コントリビュータ向け制約

- **同時オープン PR は 2 件まで**（レビュー集中のため）。

### 7.3 PR を書く際の注意

[CONTRIBUTING.md](external/keycloak/CONTRIBUTING.md) より:

- 大規模提案は [keycloak-community/design](https://github.com/keycloak/keycloak-community/tree/main/design) にデザインドキュメント。
- 新規依存追加は dev mailing list で事前議論。
- **Generative AI 利用時はPR説明に明記** + 完全に理解できるコードのみ提出。

### 7.4 コミットメッセージ形式 ([CONTRIBUTING.md](external/keycloak/CONTRIBUTING.md))

```
A brief descriptive summary

Optionally, more details around how it was implemented

Closes #1234
```

### 7.5 PR チェックリスト (マージ側) ([PR-CHECKLIST.md](external/keycloak/PR-CHECKLIST.md))

レビュアー側の判断基準。事前にこちらも目を通すとマージされやすい PR が書けます。

### 7.6 ドキュメント更新

PR にドキュメント変更を含めることが要求されます。詳細: [docs/documentation/README.md](external/keycloak/docs/documentation/README.md)。

リリースノート・アップグレードガイドの更新が必要なケースも多いので注意。

### 7.7 翻訳

- Weblate ベース。
- 詳細: [docs/translation.md](external/keycloak/docs/translation.md)。
- 日本語翻訳に貢献する場合はこちら。

### 7.8 バグトリアージ

[docs/bug-triage.md](external/keycloak/docs/bug-triage.md) にメンテナがバグを評価する流れあり。Issue を書くときの参考に。

---

## 8. 学習ロードマップ

### Phase 0: ユーザー視点で動かしてみる（1〜3日）

- [x] [Keycloak Getting Started](https://www.keycloak.org/guides#getting-started) を読み、ローカルで `bin/kc.sh start-dev` 実行。
- [ ] Admin Console から Realm / Client / User / Group / Role を作成。
- [ ] サンプルアプリ ([Keycloak QuickStarts](https://github.com/keycloak/keycloak-quickstarts)) を動かして OIDC ログインを体験。
- [ ] SAML/Authorization Service もそれぞれ最低 1 シナリオ動かす。

**読むべきドキュメント**:
- [Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [Securing Applications Guide](https://www.keycloak.org/docs/latest/securing_apps/)

#### デフォルトクライアント定義

Admin Console から Realm を新規作成すると、上記 6 件のクライアントが自動で登録される。これらはアプリケーション用のクライアントではなく、Keycloak 自身の UI や管理 API が内部で利用する **システムクライアント** である。実装は [`RealmManager.createRealm()`](external/keycloak/services/src/main/java/org/keycloak/services/managers/RealmManager.java) が `setupAccountManagement` / `setupRealmAdminManagement` / `setupBrokerService` / `setupAdminConsole` / `setupAdminCli` を順に呼び出して作成する。

| Client ID              | Name                   | Type           | Description | Home URL                                   |
| :--------------------- | :--------------------- | :------------- | :---------- | :----------------------------------------- |
| account                | Account                | OpenID Connect | —           | http://localhost:8091/realms/demo/account/ |
| account-console        | Account Console        | OpenID Connect | —           | http://localhost:8091/realms/demo/account/ |
| admin-cli              | Admin CLI              | OpenID Connect | —           | —                                          |
| broker                 | Broker                 | OpenID Connect | —           | —                                          |
| realm-management       | Realm Management       | OpenID Connect | —           | —                                          |
| security-admin-console | Security Admin Console | OpenID Connect | —           | http://localhost:8091/admin/demo/console/  |

各クライアントの役割:

| Client ID                | 主な用途                                                                       | 補足                                                                                                                                                                                                                                   |
| :----------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `account`                | アカウント管理用の **クライアントロール** を保持する                           | `manage-account` / `view-profile` / `manage-consent` など、エンドユーザーが自分のプロファイルやセッションを操作するためのロールを定義する。Public クライアントで、直接ログイン画面を提供するというより「権限の置き場」として機能する。 |
| `account-console`        | **Account Console**（エンドユーザー向けセルフサービス UI）の OIDC クライアント | `/realms/{realm}/account/` で動作する SPA がこのクライアント ID でログインする。PKCE (S256) 必須。`account` クライアントのロールをスコープマッピングで参照する。                                                                       |
| `admin-cli`              | **Admin CLI**（`kcadm.sh` など）向けクライアント                               | Standard Flow は無効、Direct Access Grants（Resource Owner Password 相当）が有効。CLI から Admin REST API を叩くときのトークン取得に使う。                                                                                             |
| `broker`                 | **Identity Brokering**（外部 IdP 連携）の内部サービス用                        | Bearer-only。ソーシャルログインや外部 OIDC/SAML IdP とのブローカリング処理で、トークン読み取りなどの内部ロールを保持する。通常は UI から直接触らない。                                                                                 |
| `realm-management`       | **Realm 管理権限**（クライアントロール）の置き場                               | Bearer-only。`realm-admin` / `manage-users` / `view-clients` など、Admin REST API の認可に使うロールを定義する。Realm 管理者ユーザーには `realm-management` の `realm-admin` ロールが付与される。                                      |
| `security-admin-console` | **Admin Console**（管理者向け UI）の OIDC クライアント                         | `/admin/{realm}/console/` で動作する SPA がこのクライアント ID でログインする。PKCE (S256) 必須。取得したアクセストークンに `realm-management` のロールが載り、管理 API 呼び出しの認可に使われる。                                     |

**学習時のポイント**:

- 自作アプリを保護するときは、これらとは別に **独自の Client**（例: `my-app`）を作成する。デフォルトクライアントをアプリの `client_id` に流用しない。
- 6 件とも削除・大幅変更は非推奨。特に `realm-management` のロール構成を壊すと Admin Console や Admin REST API が使えなくなる。
- `master` Realm では `realm-management` は作成されない（`master` 固有の管理クライアントが `master` Realm 側に別途作られる）。
- テストコード [`RealmCreateTest.createRealmEmpty`](external/keycloak/tests/base/src/test/java/org/keycloak/tests/admin/realm/RealmCreateTest.java) が、空の Realm 作成後にこの 6 クライアントが揃うことを検証している。

#### Initial Access Token

**Initial Access Token** は、Keycloak の **Client Registration Service**（クライアント動的登録 API）で新しいクライアントを作成するための、使い捨ての認証トークンである。Admin Console で管理者が手動登録する代わりに、開発者や CI/CD パイプラインが **Realm 管理者アカウントを持たずに** クライアントだけを登録できるようにする仕組み。

公式: [Using the client registration service](https://www.keycloak.org/guides#securing-apps) / [Client Registration CLI](https://www.keycloak.org/guides#securing-apps)

##### 3 種類のトークンの違い

Client Registration Service を呼ぶとき、認証には次のいずれかを使う（トークンなしの匿名登録も Client Registration Policies で可能だが、本番では非推奨）。

| トークン                      | 発行元                                                   | できること                                                                                   |
| :---------------------------- | :------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| **Bearer Token**              | 通常の OIDC トークン（ユーザー or Service Account）      | `realm-management` の `create-client` 等の権限に応じて、クライアントの作成・参照・更新・削除 |
| **Initial Access Token**      | Admin Console の **Clients → Initial access token** タブ | **クライアントの新規作成のみ**（参照・更新・削除は不可）                                     |
| **Registration Access Token** | クライアント作成時のレスポンスに含まれる                 | その **特定クライアント** の参照・更新・削除                                                 |

典型的な流れ:

```
管理者が Initial Access Token を発行
    ↓
開発者がトークンを使って POST /realms/{realm}/clients-registrations/default
    ↓
レスポンスに Registration Access Token が返る
    ↓
以降は Registration Access Token でそのクライアントを管理
```

##### 主な属性

- **有効期限** — 作成時に秒数で指定可能（0 なら無期限）。
- **作成可能クライアント数** — トークンで作成できるクライアントの上限を設定できる。
- **許可 Web Origins** — ブラウザからの動的登録（CORS）を許可するオリジンを指定可能。
- **トークン値は作成時のみ表示** — 保存後は再取得できない。紛失したら削除して再発行する。

トークン種別は JWT の `type` クレームが `InitialAccessToken` になる（実装: [`ClientRegistrationTokenUtils`](external/keycloak/services/src/main/java/org/keycloak/services/clientregistration/ClientRegistrationTokenUtils.java)）。

##### 作成手順（Admin Console）

1. Realm を選択 → **Clients** → **Initial access token** タブ
2. **Create** をクリック
3. 有効期限・作成可能クライアント数・許可 Web Origins を設定（任意）
4. **Save** 後に表示されるトークン値をコピー（この画面を閉じると二度と見られない）

Admin REST API からも発行できる: `POST /admin/realms/{realm}/clients-initial-access`

##### 利用例（curl）

```bash
curl -X POST \
  -H "Authorization: bearer <INITIAL_ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"clientId": "my-app", "name": "My App", "publicClient": true, "redirectUris": ["http://localhost:3000/*"]}' \
  "http://localhost:8091/realms/demo/clients-registrations/default"
```

レスポンスの JSON に `registrationAccessToken` が含まれるので、クライアント更新・削除時はこちらを使う。

##### `admin-cli` との関係

Client Registration CLI（`kcreg`）はデフォルトで `admin-cli` クライアントで認証する。ユーザーに `realm-management` の `create-client` 等が付いていれば Initial Access Token なしで登録できる。権限を付けない場合は **Initial Access Token が必須** で、トークンなしの操作は `403 Forbidden` になる。

##### 学習時のポイント

- Phase 0 で Admin Console から Client を手動作成するのと対になる概念。本番では動的登録を使うチーム向けの仕組み。
- Initial Access Token は「クライアント作成権限の一時的な委譲」であり、Realm 全体の管理権限ではない。
- 本番では有効期限・作成数上限を必ず設定し、不要になったトークンは Admin Console から削除する。
- 作成後に返る **Registration Access Token** と混同しないこと。後者は個別クライアント専用の管理トークンである。

#### Client Registration

**Client Registration** は、Admin Console や Admin REST API を使わずに、**Client Registration Service**（動的クライアント登録 API）経由でクライアントを作成・更新・削除する仕組み全体を指す。Admin Console では **Clients → Client registration** タブから、登録時の制約（**Client Registration Policies**）を設定する。

公式: [Using the client registration service](https://www.keycloak.org/guides#securing-apps) / [Client Policies（Server Admin）](https://www.keycloak.org/docs/latest/server_admin/#_client_policies)

前節の [Initial Access Token](#initial-access-token) はこの仕組みの認証手段のひとつ。ここではサービス全体とポリシー設定に焦点を当てる。

##### Client Registration Service の概要

アプリや CI/CD が Keycloak にクライアント定義を登録する REST API。エンドポイントのベースパスは次のとおり。

```
/realms/{realm}/clients-registrations/{provider}
```

| Provider | 形式 | 主な用途 |
| :------- | :--- | :------- |
| `default` | Keycloak Client Representation (JSON) | Admin Console と同等の詳細設定が可能。作成・参照・更新・削除すべて対応 |
| `openid-connect` | OIDC Client Metadata (JSON) | [OIDC Dynamic Client Registration](https://openid.net/specs/openid-connect-registration-1_0.html) 準拠 |
| `install` | Adapter Configuration (JSON) | Java/JavaScript アダプター用設定の取得（GET のみ） |
| `saml2-entity-descriptor` | SAML Entity Descriptor (XML) | SAML クライアントの作成のみ（GET/PUT/DELETE は `default` を使う） |

Discovery エンドポイント（`/realms/{realm}/.well-known/openid-configuration`）の `registration_endpoint` からも URL を確認できる。

##### 2 つの登録モード

| モード | 認証 | 典型ユースケース |
| :----- | :--- | :--------------- |
| **Authenticated** | Initial Access Token / Bearer Token / Registration Access Token | 管理者がトークンを発行して開発者に渡す、Service Account から CI/CD が登録する |
| **Anonymous** | トークン不要 | OIDC Dynamic Client Registration の匿名登録。ポリシーで厳しく制限しないと危険 |

匿名登録で作成したクライアントにも **Registration Access Token** が返るが、その後の更新・削除リクエストも **Anonymous Policy** の対象になる（Trusted Hosts 等の制約が引き続き適用される）。

Realm 作成時にデフォルトポリシーが自動登録される（実装: [`DefaultClientRegistrationPolicies`](external/keycloak/services/src/main/java/org/keycloak/services/clientregistration/policy/DefaultClientRegistrationPolicies.java)）。

##### Client Registration Policies（Admin Console の設定）

**Clients → Client registration → Client Registration Policies** で、**Anonymous** 用と **Authenticated** 用のポリシーをそれぞれ管理する。リクエスト種別ごとに複数ポリシーが順に評価され、違反すると登録・更新が拒否される。

**デフォルトで有効なポリシー（Anonymous）**:

| ポリシー | デフォルト動作 | 意味 |
| :------- | :------------- | :--- |
| Trusted Hosts | 信頼ホスト **未設定**（= 実質ブロック） | リクエスト送信元 IP の逆引きと、クライアントの Redirect URI 等が許可リストに一致する必要がある。未設定のため **匿名登録はデフォルトで事実上無効** |
| Consent Required | 有効 | 新規クライアントに Consent Required を強制 |
| Full Scope Disabled | 有効 | `Full Scope Allowed` を無効化 |
| Max Clients Limit | 上限 **200** | Realm 内クライアント数が上限以上なら拒否 |
| Allowed Protocol Mapper Types | ホワイトリストあり | 許可された Protocol Mapper 種別のみ登録可能 |
| Allowed Client Scopes | Realm Default Scopes のみ許可 | 任意スコープはホワイトリスト未設定のため不可 |
| Allowed Registration Web Origins | **未設定** | ブラウザからの CORS 登録を許可する Web Origin |

**デフォルトで有効なポリシー（Authenticated）**:

Anonymous 用の Trusted Hosts / Consent Required / Full Scope Disabled / Max Clients Limit は **含まれない**。Protocol Mapper・Client Scopes・Registration Web Origins の 3 ポリシーのみ。

##### 主なポリシー実装一覧

| ポリシー | 概要 |
| :------- | :--- |
| **Trusted Hosts** | 信頼ホスト・ドメインのホワイトリスト。リクエスト元とクライアント URI の両方を検証 |
| **Consent Required** | 新規クライアントに同意画面を必須化 |
| **Protocol Mappers** | 登録可能な Protocol Mapper 実装をホワイトリストで制限 |
| **Client Scopes** | 割り当て可能な Client Scope をホワイトリストで制限 |
| **Full Scope Disabled** | `Full Scope Allowed` の無効化を強制 |
| **Max Clients** | Realm 内の最大クライアント数を制限 |
| **Client Disabled** | 新規クライアントを無効状態で作成（管理者の手動有効化が必要）。デフォルトでは未使用 |
| **Allowed Registration Web Origins** | ブラウザ経由の動的登録で許可する Web Origin |

##### Client Policies との関係

Keycloak はより汎用的な **Client Policies**（Clients → Client policies）も提供しており、Dynamic Client Registration 以外（Admin Console での作成、トークンリクエスト時など）にも適用できる。現状は Client Registration Policies と **併用** され、両方の条件を満たす必要がある。

公式ドキュメントでは Client Registration Policies は将来的に Client Policies に統合・廃止予定とされている。新規設計では Client Policies を優先的に検討する。

##### 学習時のポイント

- Phase 0 で Admin Console から手動作成するクライアントと、API 経由で動的登録するクライアントは **同じ `ClientModel` になる**。違いは登録経路と適用されるポリシーだけ。
- ローカル学習では Initial Access Token + `default` provider の curl が最もわかりやすい。匿名登録を試す場合は Trusted Hosts に `localhost` を追加する必要がある。
- 本番では匿名登録は原則無効（Trusted Hosts 未設定のまま）か、Trusted Hosts / Max Clients / Client Disabled を組み合わせて厳格に制限する。
- Client Registration CLI（`kcreg.sh`）はこの API のラッパー。設定ファイル（`~/.keycloak/kcreg.config`）に Registration Access Token を保持する。
- ソースコードを読む場合は [`services/src/main/java/org/keycloak/services/clientregistration/`](external/keycloak/services/src/main/java/org/keycloak/services/clientregistration/) と [`clientregistration/policy/`](external/keycloak/services/src/main/java/org/keycloak/services/clientregistration/policy/) から入るとよい。

### Phase 1: アーキテクチャ理解（3〜7日）

- [ ] [README.md](external/keycloak/README.md), [CONTRIBUTING.md](external/keycloak/CONTRIBUTING.md), [GOVERNANCE.md](external/keycloak/GOVERNANCE.md), [MAINTAINERS.md](external/keycloak/MAINTAINERS.md) を通読。
- [ ] [docs/building.md](external/keycloak/docs/building.md) に従い、`external/keycloak` でフルビルド (`./mvnw clean install -DskipTests`)。
- [ ] [quarkus/README.md](external/keycloak/quarkus/README.md) を読み、Quarkus extension モデルを理解。
- [ ] このドキュメントの [§2 リポジトリ構造マップ](#2-リポジトリ構造マップ) を見ながら、トップレベルディレクトリを眺める。
- [ ] [Server Developer Guide](https://www.keycloak.org/docs/latest/server_development/) を通読し SPI/Provider モデルを把握。
- [ ] `KeycloakSession`, `KeycloakSessionFactory`, `RealmModel`, `UserModel`, `ClientModel` の役割を [server-spi/](external/keycloak/server-spi/) で確認。

### Phase 2: テスト基盤を理解（2〜4日）

- [ ] [test-framework/docs/GETTING_STARTED.md](external/keycloak/test-framework/docs/GETTING_STARTED.md) を読み、簡単なテストを IDE から動かす。
- [ ] [tests/base/](external/keycloak/tests/base/) 配下のテストをいくつかコードリーディング。
  - 推奨: ログイン関連、トークン関連のテスト。
- [ ] [docs/tests.md](external/keycloak/docs/tests.md) と [docs/tests-development.md](external/keycloak/docs/tests-development.md) を通読。
- [ ] テスト用 mail server / LDAP server (`external/keycloak` で `./mvnw -f testsuite/utils/pom.xml exec:java -P<profile>`) を起動して動作確認。

### Phase 3: 関心領域を深掘り（1〜4週間）

興味のある領域を選び、関連ソースを読み込み。

#### 3-A. 認証フロー
- [ ] [services/src/main/java/org/keycloak/authentication/](external/keycloak/services/src/main/java/org/keycloak/authentication/) の `AuthenticationProcessor`, `AuthenticationFlow`, `AuthenticatorFactory` 系を読む。
- [ ] [services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java](external/keycloak/services/src/main/java/org/keycloak/protocol/oidc/endpoints/AuthorizationEndpoint.java) を読む。
- [ ] 公式: [Server Admin: Authentication](https://www.keycloak.org/docs/latest/server_admin/#configuring-user-authentication)

#### 3-B. OIDC / OAuth プロトコル
- [ ] `protocol/oidc/endpoints/` 配下、`TokenEndpoint`, `LogoutEndpoint`, `UserInfoEndpoint`。
- [ ] `protocol/oidc/grants/` の各 Grant 実装。
- [ ] [securing-apps guide](https://www.keycloak.org/guides#securing-apps) と RFC を併読 (RFC 6749, 6750, 7636, 8628, 8693, 9068, 9126, OIDC Core, FAPI 1.0)。

#### 3-C. SAML
- [ ] [saml-core/](external/keycloak/saml-core/) と [services/src/main/java/org/keycloak/protocol/saml/](external/keycloak/services/src/main/java/org/keycloak/protocol/saml/)。
- [ ] [Server Admin: SAML](https://www.keycloak.org/docs/latest/server_admin/#sso-protocols)。

#### 3-D. Authorization Services
- [ ] [authz/](external/keycloak/authz/) と [services/src/main/java/org/keycloak/authorization/](external/keycloak/services/src/main/java/org/keycloak/authorization/)。
- [ ] 公式: [Authorization Services Guide](https://www.keycloak.org/docs/latest/authorization_services/)。

#### 3-E. User Federation / Storage
- [ ] [server-spi/src/main/java/org/keycloak/storage/](external/keycloak/server-spi/src/main/java/org/keycloak/storage/)。
- [ ] [federation/ldap/](external/keycloak/federation/ldap/) の `LDAPStorageProvider` を読む。
- [ ] 公式: [Server Admin: User Storage Federation](https://www.keycloak.org/docs/latest/server_admin/#_user-storage-federation)。

#### 3-F. UI (Admin / Account)
- [ ] [js/apps/admin-ui/](external/keycloak/js/apps/admin-ui/), [js/apps/account-ui/](external/keycloak/js/apps/account-ui/)。
- [ ] [js/CODING_GUIDELINES.md](external/keycloak/js/CODING_GUIDELINES.md)。
- [ ] 公式: [UI Customization](https://www.keycloak.org/guides#ui-customization)。

#### 3-G. Operator
- [ ] [operator/](external/keycloak/operator/) と [Operator Guide](https://www.keycloak.org/guides#operator)。

#### 3-H. High Availability / Caching (Infinispan)
- [ ] [model/infinispan/](external/keycloak/model/infinispan/)。
- [ ] [docs/guides/high-availability/](external/keycloak/docs/guides/high-availability/)。
- [ ] 公式: [High Availability Guide](https://www.keycloak.org/guides#high-availability)。

### Phase 4: 小さな PR を出す（1〜2週間）

- [ ] [good first issue ラベル](https://github.com/keycloak/keycloak/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) を眺めて手を出す。
- [ ] [help wanted ラベル](https://github.com/keycloak/keycloak/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22) も候補。
- [ ] [§7 ワークフロー](#7-コントリビュート-ワークフロー) に従ってPR。
- [ ] テストとドキュメントを必ず追加。

### Phase 5: より大きな変更（継続）

- [ ] [keycloak/discussions ideas](https://github.com/keycloak/keycloak/discussions/categories/ideas) で提案。
- [ ] 必要なら [keycloak-community/design](https://github.com/keycloak/keycloak-community/tree/main/design) にデザインドキュメント。
- [ ] Mailing list / Slack で関係メンテナと議論。
- [ ] [community meeting](https://www.keycloak.org/community) に参加。

---

## 9. 気をつけるべきこと（落とし穴集）

### 9.1 コード変更全般

- **不要なリファクタを含めない**。本筋に関係ない整形・改名・改造を含めると PR が拒否されやすい。
- **新しい依存を勝手に増やさない**。事前に dev mailing list で要相談。
- **モックフレームワークを追加しない**。Keycloak はテストにモックを使わない方針。
- **ドメイン規約に従う**: 命名/パッケージ構成は既存パターンに揃える。
- **Spotless** を必ず通す (`external/keycloak` で `./mvnw spotless:check`)。

### 9.2 SPI / Provider 実装

- **Provider はステートレスに**。Factory がシングルトン、Provider はリクエストスコープ。
- **`session.getProvider(...)` 経由でアクセス**。直接 new しない。
- **トランザクション境界に注意**。`KeycloakTransactionManager.enlistAfterCompletion(...)` 等で外部リソースをトランザクションに参加させる。
- **後方互換性**: 公開 SPI ([server-spi/](external/keycloak/server-spi/)) の破壊的変更はメジャー級の議論が必要。

### 9.3 DB スキーマ変更

- **必ず Liquibase changeset を追加**。詳細: [docs/updating-database-schema.md](external/keycloak/docs/updating-database-schema.md)。
- 既存 changeset を**変更しない**（過去ID は不変であるべき）。
- マイグレーションテストを追加。

### 9.4 設定オプション追加

- Quarkus 設定追加時は [docs/updating-server-config.md](external/keycloak/docs/updating-server-config.md) を参照。
- `kc.sh` から見えるオプションは `external/keycloak/quarkus/runtime` の `Options` クラスで定義。

### 9.5 セキュリティ

- 認証/認可/暗号関連のコードは特に慎重に。
- 脆弱性報告は GitHub Issue ではなく [Security Policy](https://github.com/keycloak/keycloak/security/policy) を経由。
- FIPS モード対応: 暗号系コードは [crypto/](external/keycloak/crypto/) と [docs/fips.md](external/keycloak/docs/fips.md) を確認。

### 9.6 国際化 (i18n)

- メッセージは [themes/src/main/resources/theme/base/](external/keycloak/themes/) 配下の messages_*.properties。
- 翻訳は Weblate へ ([docs/translation.md](external/keycloak/docs/translation.md))。

### 9.7 リリースノート / アップグレードガイド

- ユーザー影響のある変更は必ずリリースノートに追加。
- 破壊的変更があればアップグレードガイドにマイグレーション手順。
- 場所: [docs/guides/migration/](external/keycloak/docs/guides/migration/) や docs リポジトリ。

### 9.8 旧 testsuite に新規ファイル追加禁止

- 「Arquillian testsuite」にコードを追加するのは **バグ修正時の test 追加のみ許容**。新機能のテストは [tests/](external/keycloak/tests/) に書く ([testsuite/DEPRECATED.md](external/keycloak/testsuite/DEPRECATED.md))。

### 9.9 Generative AI 使用時

- PR description に「AI agent 使用」と明記。
- 「コード内容を完全に理解している」「レビューに自力で対応できる」が前提。

### 9.10 一般的なミス

- **`git pull` で main を取り込む**: ❌ → 必ず `git rebase origin/main`
- **複数 commit のまま PR**: ❌ → `git rebase -i HEAD~N` で squash
- **issue 紐付け無し**: ❌ → `Closes #1234` 必須
- **`--no-verify` で hook スキップ**: ❌ → CI で必ず弾かれる

---

## 10. 公式ドキュメント リファレンス

ガイド一覧: https://www.keycloak.org/documentation

### 10.1 利用者向け

| ドキュメント                 | URL                                                             |
| ---------------------------- | --------------------------------------------------------------- |
| Getting Started              | https://www.keycloak.org/guides#getting-started                 |
| Server Administration Guide  | https://www.keycloak.org/docs/latest/server_admin/              |
| Securing Applications Guide  | https://www.keycloak.org/docs/latest/securing_apps/             |
| Authorization Services Guide | https://www.keycloak.org/docs/latest/authorization_services/    |
| Upgrading Guide              | https://www.keycloak.org/docs/latest/upgrading/                 |
| Release Notes                | https://www.keycloak.org/docs/latest/release_notes/             |
| Server Configuration         | https://www.keycloak.org/guides#server                          |
| Operator Guide               | https://www.keycloak.org/guides#operator                        |
| High Availability Guide      | https://www.keycloak.org/guides#high-availability               |
| Observability Guide          | https://www.keycloak.org/guides#observability                   |
| Admin REST API               | https://www.keycloak.org/docs-api/latest/rest-api/index.html    |
| Account REST API             | https://www.keycloak.org/docs-api/latest/account-api/index.html |

### 10.2 開発者向け

| ドキュメント           | URL                                                          |
| ---------------------- | ------------------------------------------------------------ |
| Server Developer Guide | https://www.keycloak.org/docs/latest/server_development/     |
| Java SPI Javadoc       | https://www.keycloak.org/docs-api/latest/javadocs/index.html |

### 10.3 コミュニティ

| リソース            | URL                                                               |
| ------------------- | ----------------------------------------------------------------- |
| GitHub              | https://github.com/keycloak/keycloak                              |
| Discussions (ideas) | https://github.com/keycloak/keycloak/discussions/categories/ideas |
| Issues              | https://github.com/keycloak/keycloak/issues                       |
| User mailing list   | https://groups.google.com/d/forum/keycloak-user                   |
| Dev mailing list    | https://groups.google.com/d/forum/keycloak-dev                    |
| Slack #keycloak     | https://cloud-native.slack.com/archives/C056HC17KK9               |
| Slack #keycloak-dev | https://cloud-native.slack.com/archives/C056XU905S6               |
| Community Meetings  | https://www.keycloak.org/community                                |
| Design Docs         | https://github.com/keycloak/keycloak-community/tree/main/design   |

### 10.4 関連プロジェクト

| プロジェクト           | URL                                                 |
| ---------------------- | --------------------------------------------------- |
| QuickStarts (サンプル) | https://github.com/keycloak/keycloak-quickstarts    |
| Node.js Adapter        | https://github.com/keycloak/keycloak-nodejs-connect |
| Benchmark              | https://github.com/keycloak/keycloak-benchmark      |
| Community Design Docs  | https://github.com/keycloak/keycloak-community      |
| Web (keycloak.org)     | https://github.com/keycloak/keycloak-web            |

---

## 11. 追加リソース

### 11.1 重要な仕様 (Specifications)

OIDC/OAuth まわりは仕様レベルで読む必要があります:

- [RFC 6749 — OAuth 2.0](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 6750 — Bearer Token](https://datatracker.ietf.org/doc/html/rfc6750)
- [RFC 7519 — JWT](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 7636 — PKCE](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 7662 — Token Introspection](https://datatracker.ietf.org/doc/html/rfc7662)
- [RFC 8628 — Device Authorization Grant](https://datatracker.ietf.org/doc/html/rfc8628)
- [RFC 8693 — Token Exchange](https://datatracker.ietf.org/doc/html/rfc8693)
- [RFC 8705 — Mutual TLS Client Authentication](https://datatracker.ietf.org/doc/html/rfc8705)
- [RFC 9068 — JWT Profile for Access Tokens](https://datatracker.ietf.org/doc/html/rfc9068)
- [RFC 9126 — Pushed Authorization Requests (PAR)](https://datatracker.ietf.org/doc/html/rfc9126)
- [RFC 9449 — DPoP](https://datatracker.ietf.org/doc/html/rfc9449)
- [OIDC Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OIDC Discovery](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [OIDC Front-Channel Logout](https://openid.net/specs/openid-connect-frontchannel-1_0.html)
- [OIDC Back-Channel Logout](https://openid.net/specs/openid-connect-backchannel-1_0.html)
- [CIBA](https://openid.net/specs/openid-client-initiated-backchannel-authentication-core-1_0.html)
- [FAPI 1.0 Baseline / Advanced](https://openid.net/specs/openid-financial-api-part-2-1_0.html)
- [SAML 2.0 Core](https://docs.oasis-open.org/security/saml/v2.0/saml-core-2.0-os.pdf)
- [SCIM 2.0 (RFC 7643/7644)](https://datatracker.ietf.org/doc/html/rfc7643)
- [UMA 2.0](https://docs.kantarainitiative.org/uma/wg/oauth-uma-grant-2.0-09.html)

### 11.2 関連書籍 / 記事 (参考)

- 「Keycloak - Identity and Access Management for Modern Applications」 (Stian Thorgersen, Pedro Igor Silva 共著)
- 公式ブログ: https://www.keycloak.org/blog

### 11.3 内部ドキュメント (本リポジトリ内)

| ファイル                                                                                           | 内容                   |
| -------------------------------------------------------------------------------------------------- | ---------------------- |
| [README.md](external/keycloak/README.md)                                                           | プロジェクト概要       |
| [CONTRIBUTING.md](external/keycloak/CONTRIBUTING.md)                                               | コントリビュート方針   |
| [GOVERNANCE.md](external/keycloak/GOVERNANCE.md)                                                   | ガバナンス             |
| [MAINTAINERS.md](external/keycloak/MAINTAINERS.md)                                                 | メンテナ一覧           |
| [PR-CHECKLIST.md](external/keycloak/PR-CHECKLIST.md)                                               | PR マージ前チェック    |
| [SECURITY-INSIGHTS.yml](external/keycloak/SECURITY-INSIGHTS.yml)                                   | セキュリティ情報       |
| [docs/building.md](external/keycloak/docs/building.md)                                             | ビルド手順             |
| [docs/tests.md](external/keycloak/docs/tests.md)                                                   | テスト実行             |
| [docs/tests-development.md](external/keycloak/docs/tests-development.md)                           | テスト作成方針         |
| [docs/tests-db.md](external/keycloak/docs/tests-db.md)                                             | DB テスト              |
| [docs/tests-oidc-conformance.md](external/keycloak/docs/tests-oidc-conformance.md)                 | OIDCコンフォーマンス   |
| [docs/bug-triage.md](external/keycloak/docs/bug-triage.md)                                         | バグトリアージ         |
| [docs/translation.md](external/keycloak/docs/translation.md)                                       | 翻訳                   |
| [docs/updating-database-schema.md](external/keycloak/docs/updating-database-schema.md)             | DB スキーマ変更        |
| [docs/updating-server-config.md](external/keycloak/docs/updating-server-config.md)                 | サーバ設定追加         |
| [docs/transient-users.md](external/keycloak/docs/transient-users.md)                               | Transient ユーザ機能   |
| [docs/fips.md](external/keycloak/docs/fips.md)                                                     | FIPS モード            |
| [docs/cncf.md](external/keycloak/docs/cncf.md)                                                     | CNCF 情報              |
| [docs/documentation/README.md](external/keycloak/docs/documentation/README.md)                     | ドキュメント執筆       |
| [docs/dependency-license-information.md](external/keycloak/docs/dependency-license-information.md) | 依存ライセンス         |
| [quarkus/README.md](external/keycloak/quarkus/README.md)                                           | Quarkus パッケージ     |
| [operator/README.md](external/keycloak/operator/README.md)                                         | Operator               |
| [js/CODING_GUIDELINES.md](external/keycloak/js/CODING_GUIDELINES.md)                               | JS コード規約          |
| [test-framework/docs/README.md](external/keycloak/test-framework/docs/README.md)                   | 新テストフレームワーク |
| [tests/docs/README.md](external/keycloak/tests/docs/README.md)                                     | 新テストの構成         |
| [testsuite/DEPRECATED.md](external/keycloak/testsuite/DEPRECATED.md)                               | 旧 testsuite の扱い    |

---

## 付録: 用語集（簡略）

| 用語                  | 説明                                                              |
| --------------------- | ----------------------------------------------------------------- |
| Realm                 | テナント単位の管理境界 (ユーザ/クライアント/ロール/フローを保持)  |
| Client                | Realm 内のアプリ (Service Provider)                               |
| Client Scope          | クライアント間で共有する scope/mapper の集合                      |
| Role                  | RBAC のロール (Realm レベル / Client レベル)                      |
| Group                 | ユーザのグループ。属性/ロール継承可                               |
| User Federation       | 外部ユーザストア連携 (LDAP 等)                                    |
| Identity Brokering    | 外部 IdP (Google/SAML 等) からの認証受け入れ                      |
| Required Action       | ユーザ次回ログイン時に強制実行されるアクション (パスワード変更等) |
| Action Token          | URL 経由で起動する一時的なアクション (招待・メール確認等)         |
| Authentication Flow   | 認証ステップの組み合わせ                                          |
| Protocol Mapper       | トークン/Assertion に claim を付与                                |
| Authorization Service | Keycloak の細粒度認可機能 (UMA 2.0 ベース)                        |
| Resource              | 認可対象 (Authorization Service)                                  |
| Scope                 | リソースに対する操作種別                                          |
| Policy                | 認可判断ルール (Role/Time/JS/Aggregate 等)                        |
| Permission            | リソース x スコープ x ポリシー の組合せ                           |
| SPI                   | Service Provider Interface (拡張ポイント)                         |
| KeycloakSession       | リクエストスコープのコンテキスト                                  |
| Provider / Factory    | SPI 実装 (Factory はシングルトン)                                 |

---

**Happy Contributing! 🎉**

ご質問や本ドキュメントへの改善提案は気軽に Issue/PR でどうぞ。
