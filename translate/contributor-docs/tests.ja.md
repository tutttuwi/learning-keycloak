---
source: external/keycloak/docs/tests.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# テストの実行（日本語要約）

> 原文: [../../external/keycloak/docs/tests.md](../../external/keycloak/docs/tests.md)
> 要約・解説スタイルの日本語ノートです。正確なコマンド・設定値は原文を参照してください。

このドキュメントは主に**従来の Arquillian ベースのテストスイート（`testsuite/`）**とそのテストユーティリティの使い方を説明しています。最初に [`testsuite/integration-arquillian/HOW-TO-RUN.md`](../../external/keycloak/testsuite/integration-arquillian/HOW-TO-RUN.md) を見ることが推奨されています。

> 補足: 新しいテストフレームワーク（`test-framework/` と `tests/`）が現在の標準です。本ドキュメントが扱うのは主にレガシー側のユーティリティですが、ローカルで各種サーバ（メール / LDAP / Kerberos など）を立てて手動検証する用途では今も有用です。

## テストの実行

### ブラウザ

- テストスイートは Selenium を使用。デフォルトは HtmlUnit WebDriver。
- Firefox: `-Dbrowser=firefox` / Chrome: `-Dbrowser=chrome` を付ける。

### データベース

- デフォルトは組み込み H2。他の DB でテストする方法は Database Testing（要約は [tests-db.ja.md](tests-db.ja.md)）を参照。

## テストユーティリティ（`testsuite/utils`）

各ユーティリティは `testsuite/utils` ディレクトリから実行する。

```
cd testsuite/utils
```

### Keycloak サーバ

テスト用の基本的な Keycloak サーバ起動:

```
mvn exec:java -Pkeycloak-server
```

（または IDE から `org.keycloak.testsuite.KeycloakServer` を実行）

- 起動時に JSON から realm をインポート: `-Dimport=testrealm.json`
- HTTPS を有効化する場合は keystore（サーバ証明書）と HTTPS ポートを指定（任意で truststore も）。

#### 設定

`KeycloakServer` はシステムプロパティ、または `~/.keycloak-server.properties` ファイルで設定できる。ファイルにすると設定を永続化でき、IDE 実行時に便利。主なオプション:

| キー | 説明 |
|------|------|
| `keycloak.port` | HTTP ポート |
| `keycloak.port.https` | HTTPS ポート |
| `keycloak.bind.address` | バインドアドレス |
| `resources` | テーマリソースをワークスペースから直接読み込み、キャッシュ無効化 |
| `keycloak.theme.dir` | カスタムテーマの読み込み元 |
| `keycloak.theme.cacheTemplates` | テーマテンプレートのキャッシュ無効化 |
| `keycloak.theme.cacheThemes` | テーマのキャッシュ無効化 |
| `keycloak.theme.staticMaxAge` | テーマリソースのクライアントキャッシュ max-age |
| `import` | 起動時に realm を JSON からインポート |

#### デフォルト管理者アカウント

- master realm の管理者は `admin` / `admin` で作成される。
- 条件: `keycloak.createAdminUser=true`（未指定時のデフォルト true）かつ master realm にユーザが未存在のとき自動作成される。

#### HTML / スタイルのライブ編集

`-Dresources` を付けるとクラスパスではなくファイルシステムからリソースを読み込み、HTML・スタイル・画像の編集をサーバ再起動なしで反映できる。`-Dkeycloak.theme.dir=<テーマディレクトリ>` でテーマ位置を指定可能（指定時、デフォルトテーマ base/rcue/keycloak はクラスパスから読まれる）。

### TOTP コード生成

Google Authenticator なしで TOTP コードを生成:

```
mvn exec:java -Ptotp
```

（または IDE から `org.keycloak.testsuite.TotpGenerator`）。TOTP シークレットを貼り付けて Enter するとコードが得られる。

### メールサーバ（モック）

メール検証・パスワードリセット等のメール機能をテストするためのスタンドアロンなモックメールサーバが含まれる。前提として Keycloak サーバが起動していること。

```
./mvnw -f testsuite/utils/pom.xml exec:java -Pmail-server
```

- `localhost:3025` で起動し、受信メールをコンソールに表示する。
- Admin Console の **Realm settings → Email** で SMTP 設定（From: `auto@keycloak.org` / Host: `localhost` / Port: `3025`、StartTLS・認証・SSL は基本オフ）を入れて保存。
- これにより Email Verification / Password Reset / Update Email / Event Notifications などのメール系機能を、実メールサーバなしでローカル検証できる。

### LDAP サーバ（組み込み ApacheDS）

LDAP Federation provider と認証機能をテストするための組み込み LDAP サーバ。外部 LDAP なしで開発・テストできる。前提として Keycloak サーバが起動していること。

```
./mvnw -f testsuite/utils/pom.xml exec:java -Pldap
```

Admin Console の **User Federation → Add LDAP provider** で設定する。主な設定値:

| 項目 | 値 |
|------|----|
| Vendor | `Other` |
| Connection URL | `ldap://localhost:10389` |
| Bind Type | `simple` |
| Bind DN | `uid=admin,ou=system` |
| Bind credential | `secret` |
| Edit mode | `WRITABLE` |
| Users DN | `ou=People,dc=keycloak,dc=org` |

- デフォルトユーザは [`util/embedded-ldap/.../default-users.ldif`](../../external/keycloak/util/embedded-ldap/src/main/resources/ldap/default-users.ldif) に定義（`jbrown` / `bwilson`、いずれもパスワード `password`）。
- 初回ログインで LDAP からフェデレーションされ、Admin Console の Users に `LDAP_ID` 属性付きで現れる。
- ディレクトリの中身は [Apache Directory Studio](https://directory.apache.org/studio/) で閲覧できる（接続先 `localhost:10389`、Bind DN `uid=admin,ou=system` / パスワード `secret`）。

### Kerberos サーバ（ApacheDS ベース）

Kerberos + LDAP の検証用:

```
mvn exec:java -Pkerberos
```

- デフォルトで LDAP は `localhost:10389`、Kerberos KDC は `localhost:6088`。
- 別 realm `KC2.COM` で起動する場合は `-Dkeycloak.kerberos.realm=KC2.COM`（全ポートが +1000 されるため、クロスレルム信頼の検証などで 2 つの Kerberos を並行起動できる）。
- LDAP provider で Kerberos 認証を有効化（Kerberos realm `KEYCLOAK.ORG`、Server Principal `HTTP/localhost@KEYCLOAK.ORG`、KeyTab はテストリソース配下の `http.keytab`）。
- クライアント側の `krb5.conf` 設定、ブラウザの SPNEGO/Kerberos 許可設定（Firefox の `network.negotiate-auth.trusted-uris`、Chrome の `--auth-server-whitelist="localhost"`）が必要。
- `kinit hnelson@KEYCLOAK.ORG`（パスワード `secret`）でチケットを取得すると、account 画面アクセス時に自動ログインされる。

### シンプルロードバランサ

IDE から `SimpleUndertowLoadBalancer` を実行すると、`http://localhost:8180` で組み込み Undertow ロードバランサが動き、2 つのバックエンド Keycloak ノード（`8181` / `8182`）と通信する。

### 大量のユーザ／オフラインセッション作成

```
mvn exec:java -Pkeycloak-server -DstartTestsuiteCLI
```

- MySQL を使う場合は `-Dkeycloak.connectionsJpa.*` で接続情報を指定。
- CLI 起動後 `help` で全コマンドを確認できる。
  - ユーザ大量作成: `createUsers test test demo 0 500 100 user,admin`（realm `demo` に `test0..test499` を 100 件ずつトランザクション分割で作成、realm role `user`/`admin` を付与）
  - 件数確認: `getUsersCount demo` / 個別確認: `getUser demo test499`
  - オフラインセッション大量作成: `persistSessions 50000 500`
  - 再起動後の `size` で Infinispan 上の総セッション数を確認できる（user session ごとに client session も作られるため 2 倍になる）。

## 関連メモ

- 別 DB でのテスト: [tests-db.ja.md](tests-db.ja.md)
- テストの書き方（コントリビュート時）: [tests-development.ja.md](tests-development.ja.md)
- ビルド: [building.ja.md](building.ja.md)
