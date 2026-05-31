---
source: external/keycloak/docs/tests-development.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# テストの書き方（日本語要約）

> 原文: [../../external/keycloak/docs/tests-development.md](../../external/keycloak/docs/tests-development.md)

## 方針

- **統合／機能レベルのテストを主軸**とする。ユニットテストは避け、小さな util など独立したクラスにのみ推奨。
- **モックフレームワークは使わない**。モックフレームワークを追加するコントリビュートは受け入れない。
- 既存テストと**同じやり方**で書くこと。テストの書き方は多数あるが、Keycloak は流儀を選んでいるのでそれを尊重する。

## どこに書くか

- 主要なテストは `testsuite/integration-arquillian/tests/base` にある。サーバテストの大半はここ。
- 統合テストはユニットテストと同様に IDE から実行でき、IDE 内実行時は組み込み Keycloak サーバが自動起動する。
- 最初に読むと良いテスト: `org.keycloak.testsuite.forms.LoginTest`（比較的理解しやすい）。
- 新規にテストを書く場合は、目的に近い既存テストを探して土台にすることを推奨。

## サーバ内でコードを実行する仕組み

- すべてのテストが完全なブラックボックスである必要はない。テストスイートは Keycloak サーバに**サーバ内でコードを実行できる特別な機能**をデプロイする。
- これにより、API として公開されていない関数の実行や、公開されていないデータへのアクセスができる。
- 例: `org.keycloak.testsuite.runonserver.RunOnServerTest`。

## アサーション

- できる限り `org.hamcrest.MatcherAssert.assertThat` と `org.hamcrest.Matchers.*` の適切な matcher を使う（テスト失敗メッセージの可読性が大きく向上する）。
- `org.junit.Assert.*` のアサーションはできるだけ避ける。

## 関連メモ

- テストの実行・ユーティリティ: [tests.ja.md](tests.ja.md)
- 各種 DB でのテスト: [tests-db.ja.md](tests-db.ja.md)
- 貢献ワークフロー: [../project-docs/CONTRIBUTING.ja.md](../project-docs/CONTRIBUTING.ja.md)
