# Identity-first ログインフローの設定手順

Identity-first ログインとは、ユーザー名（またはメールアドレス）を先に特定してから、パスワードなどの認証情報を入力させる方式です。Keycloak のデフォルト Browser フローは **Username Password Form**（1画面でユーザー名とパスワードを同時入力）ですが、**Forms** サブフローを編集することで identity-first に変更できます。

本ドキュメントは Admin Console での設定手順と、ソースコード上の根拠をまとめたものです。

## 関連する一次ソース

| 種別 | パス |
|------|------|
| テスト（Username Form + Password Form） | `external/keycloak/testsuite/.../ReAuthenticationTest.java` |
| テスト（Username Form + Username Password Form） | `external/keycloak/tests/base/.../LoginErrorMessageTest.java` |
| 公式ドキュメント（Passkeys / Passwordless） | `external/keycloak/docs/documentation/server_admin/topics/authentication/flows.adoc` |
| ログイン画面テンプレート | `external/keycloak/themes/.../login/login-username.ftl`, `login-password.ftl`, `login.ftl` |
| Authenticator 実装 | `external/keycloak/services/.../UsernameForm.java`, `PasswordForm.java`, `UsernamePasswordForm.java` |

## 前提

- Keycloak Admin Console にアクセスできること
- 対象 Realm の **Authentication** メニューを編集できる権限があること
- ビルトインの `browser` フローは直接編集できないため、**複製してから変更**する

## 手順概要

```mermaid
flowchart LR
    A[browser フローを複製] --> B[Forms サブフローを編集]
    B --> C[Username Password Form を削除]
    C --> D[Username Form を追加]
    D --> E[Password 用ステップを追加]
    E --> F[Browser Flow にバインド]
```

---

## 1. Browser フローを複製する

1. Admin Console で対象 Realm を開く
2. 左メニュー **Authentication** をクリック
3. **Flows** タブで **browser** 行の **⋮**（Action）→ **Duplicate**
4. 名前を入力する（例: `browser - identity first`）
5. **Duplicate** をクリック

---

## 2. Forms サブフローを編集する

複製したフローを開き、**Forms** サブフローに入ります。

### 2.1 既存ステップの削除

1. **Username Password Form** 行の **Delete**（ゴミ箱アイコン）をクリック
2. 確認ダイアログで削除を確定

### 2.2 ユーザー名ステップの追加

1. **Forms** 行の **+** メニュー → **Add step**
2. **Username Form** を選択 → **Add**
3. Requirement を **Required** に設定

Provider ID: `auth-username-form`

### 2.3 パスワードステップの追加

**+** メニュー → **Add step** で、次のいずれかを追加します（後述の「構成パターン」を参照）。

---

## 3. 構成パターン

Identity-first には主に 2 つの構成があります。

### パターン A（推奨）: Username Form + Password Form

Keycloak のテストコードおよび Passkeys ドキュメントで使われている標準構成です。

| 順序 | Authenticator | Requirement | 表示テンプレート |
|------|---------------|-------------|------------------|
| 1 | **Username Form** | Required | `login-username.ftl` |
| 2 | **Password Form** | Required | `login-password.ftl` |

**Add step** で **Password Form**（Provider ID: `auth-password-form`）を追加し、Requirement を **Required** にします。

**ログインの流れ:**

1. ユーザー名のみ入力する画面が表示される
2. ユーザー名送信後、パスワードのみ入力する画面に遷移する
3. ヘッダーに確定したユーザー名が表示され、ユーザー名入力欄は表示されない

テストでの構成例:

```java
// ReAuthenticationTest.setupIdentityFirstFlow()
.inForms(forms -> forms
    .clear()
    .addAuthenticatorExecution(REQUIRED, "auth-username-form")
    .addAuthenticatorExecution(REQUIRED, "auth-password-form")
)
```

### パターン B: Username Form + Username Password Form

2 段階目も `login.ftl` を使う構成です。ユーザー名入力欄だけ非表示になり、パスワード欄は残ります。

| 順序 | Authenticator | Requirement | 表示テンプレート |
|------|---------------|-------------|------------------|
| 1 | **Username Form** | Required | `login-username.ftl` |
| 2 | **Username Password Form** | Required | `login.ftl`（`usernameHidden=true`） |

**Add step** で **Username Password Form**（Provider ID: `auth-username-password-form`）を追加し、Requirement を **Required** にします。

`UsernamePasswordForm` は `context.getUser() != null` のとき `usernameHidden` をセットし、ヘッダーに `auth.attemptedUsername` を表示します。

テストでの構成例:

```java
// LoginErrorMessageTest.configureIdentityFirstFlow()
.inForms(forms -> forms
    .clear()
    .addAuthenticatorExecution(REQUIRED, "auth-username-form")
    .addAuthenticatorExecution(REQUIRED, "auth-username-password-form")
)
```

### パターンの選び方

| 目的 | 推奨パターン |
|------|-------------|
| 一般的な identity-first、Passkeys 連携 | **パターン A** |
| `login.ftl` の `usernameHidden` 挙動を確認・カスタマイズしたい | **パターン B** |

---

## 4. フロー全体の構成（参考）

2FA を含む典型的な構成は次のとおりです。既存の **Browser - Conditional 2FA** サブフローはそのまま残して問題ありません。

```
browser - identity first
├── Cookie                              (Alternative)
├── Kerberos                            (Disabled)
├── Identity Provider Redirector        (Alternative)
└── Forms                               (Alternative)
    ├── Username Form                   (Required)   ← 追加
    ├── Password Form                   (Required)   ← 追加（パターン A）
    │   または Username Password Form   (Required)   ← 追加（パターン B）
    └── Browser - Conditional 2FA       (Conditional)
        ├── Condition - User Configured
        ├── Condition - credential
        ├── OTP Form                    (Alternative)
        └── ...
```

**Requirement の意味（抜粋）:**

| 値 | 動作 |
|----|------|
| **Required** | 成功するまで順に実行される。失敗するとフロー終了 |
| **Alternative** | 同階層で 1 つでも成功すれば親フローは成功（Cookie 認証成功時は Forms をスキップ） |
| **Conditional** | 条件が true のときのみ Required 相当で実行 |

---

## 5. Browser Flow として有効化する

1. 複製したフロー画面の右上 **Action** → **Bind flow**
2. **Browser Flow** のドロップダウンで複製フロー（例: `browser - identity first`）を選択
3. **Save**

これで対象 Realm のブラウザログインに identity-first が適用されます。

---

## 6. 動作確認

1. ログイン URL を開く（例: OIDC クライアントの認可エンドポイント経由）
2. **1 画面目:** ユーザー名のみの入力フォーム（`login-username.ftl`）が表示される
3. 有効なユーザー名を送信
4. **2 画面目:** パスワードのみの入力フォームが表示される
5. ヘッダーに `#kc-attempted-username` でユーザー名が表示される
6. ユーザー名入力欄は表示されない
7. ヘッダー横のリセットアイコン（`#reset-login`）でフローを最初からやり直せる

### 確認時のチェックポイント

- **Remember me** はパターン A/B とも、ユーザー名確定後の画面では非表示になる（`login.ftl` / `login-password.ftl` の条件分岐）
- パスワード誤り時、ユーザーが既に確定している場合はユーザー名欄は再表示されない（`USER_SET_BEFORE_USERNAME_PASSWORD_AUTH` ノートが維持される）

---

## 7. 注意点・関連設定

### パスワードリセット（Reset Credentials）フロー

Identity-first ではログイン時点でユーザー名が確定しているため、**Reset Credentials** フローで再度ユーザー名を尋ねるのは UX 上よくありません。

公式ドキュメント（Passwordless browser login セクション）では、次の対応が案内されています。

1. **Reset Credentials** フローを複製する（例: `Reset Credentials for password-less`）
2. **Choose User** ステップを削除する
3. **Action** → **Bind flow** で **Reset credentials flow** としてバインドする

参照: `external/keycloak/docs/documentation/server_admin/topics/authentication/flows.adoc`

### Organizations 機能

Realm で **Organizations** を有効にすると、**browser** フローが自動的に identity-first 向けに更新される場合があります。手動設定と競合しないか、Authentication 設定を確認してください。

参照: `external/keycloak/docs/documentation/server_admin/topics/organizations/authenticating-members.adoc`

### Passkeys / WebAuthn

Passkeys 有効時は **Username Form → Password Form**（パターン A）が想定されています。

- **Username Form** で Passkey 認証に成功すると、次の **Password Form** はスキップされる
- ユーザー名確定後の画面では、Passkey 用のモーダル UI ボタンが表示される

参照: `external/keycloak/docs/documentation/server_admin/topics/authentication/passkeys.adoc`

---

## 8. ソースコード上の挙動（参考）

Identity-first で「ユーザー名入力欄が隠れ、ヘッダーにユーザー名が表示される」条件は、テンプレートと Authenticator の組み合わせで制御されます。

### ユーザー名入力欄の表示制御（`login.ftl`）

```ftl
<#if !usernameHidden??>
    <!-- ユーザー名 input を表示 -->
</#if>
```

`usernameHidden` は `UsernamePasswordForm.authenticate()` が `context.getUser() != null` のときにセットされます。

### ヘッダーのユーザー名表示（`template.ftl`）

`auth.showUsername()` が `true` のとき、`auth.attemptedUsername` がヘッダーに表示されます。

`attemptedUsername` の優先順位:

1. 認証セッションの `ATTEMPTED_USERNAME`（ユーザーが入力した値。メールアドレスの場合あり）
2. フォールバック: `context.getUser().getUsername()`

詳細な条件分岐は別途、ログイン画面テンプレートの調査ノートとして追記可能です。

---

## 9. 元に戻す方法

1. **Authentication** → **Flows**
2. 元の **browser** フローの **Action** → **Bind flow**
3. **Browser Flow** で **browser**（ビルトイン）を選択 → **Save**

複製したフローは不要であれば削除できます（バインドを外してから）。

---

## 関連ドキュメント

- [docs/architecture/README.md](README.md) … アーキテクチャ学習リソース一覧
- [docs/glossary.md](../glossary.md) … IAM / Keycloak 用語集
- Keycloak 公式: [Authentication flows](https://www.keycloak.org/docs/latest/server_admin/#_authentication-flows)（英語）
