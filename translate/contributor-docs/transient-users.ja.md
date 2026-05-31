---
source: external/keycloak/docs/transient-users.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# Transient users（一時ユーザ）によるブローカリング対応 [experimental]（日本語要約）

> 原文: [../../external/keycloak/docs/transient-users.md](../../external/keycloak/docs/transient-users.md)
> 原文は guide テンプレート（FreeMarker）で書かれた AsciiDoc です。

## 概要

Keycloak を identity broker として使う場合、外部 IdP で認証したユーザを**ローカル DB に保存しない**ように設定できる。このユーザを **transient user（一時ユーザ）** と呼ぶ。transient user は特定の user session 内にのみ存在し、そのセッションが消えると同時に存在しなくなる。

## 設定方法

1. サーバで `transient-users` フィーチャーを有効化する。

```
kc.sh start --features=transient-users
```

2. 対象の identity provider 設定で `Do Not Store Users` オプションを有効にする。

## 考慮事項

- **Admin Console での扱い**: transient user は対応する client session からしか追跡できない。DB に保存されないため Users 検索では見つからず、追加の認証要素も付けられない。
- **ロール／グループ**: その IdP の identity provider mapper でのみ割り当て可能。特に通常ユーザに自動付与される `default-roles-{realm-name}` realm role も、mapper（例: `Hardcoded Role` mapper）経由で割り当てる必要がある。
  - 代替策として、より柔軟なグループ利用が可能。`transient-users` グループを作り `default-roles-{realm-name}` を割り当て、IdP に `Hardcoded Group` mapper を追加してそのグループを選ぶと、グループに紐づくロールが自動付与される。
- **sync mode**: 毎回新規に作られるため、mapper は常に `Import` モードで動く。
- **オフラインセッション**: transient user でも利用可能（IdP に `offline_access` role を割り当てる mapper を追加）。ただしセッション期限切れ／トークン失効まで transient user が DB に保存され得る点に注意。オフラインセッションが必要なら、Account Console で管理しやすい**永続ユーザの利用を常に検討**する。transient users は「個人特定情報を DB に保存しない」目的に資するが、セッションは DB に永続化されるため transient user データもそこに保存される。許容可否は管理者判断。
- **セッションサイズ**: 技術的には transient user データは user session の一部として保存されるため、セッションサイズが増える。
- **認証フロー**: transient user ログインは毎回 `first broker login` フローを使うため、認証のたびにプロフィールレビューが発生する。これを防ぐには `first broker login` フローを複製して `Review Profile` ステップを無効化し、IdP 設定の `First login flow` に新フローを割り当てる。

## 関連メモ

- Identity Brokering の概念は [../../docs/glossary.md](../../docs/glossary.md) を参照。
