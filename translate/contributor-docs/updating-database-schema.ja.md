---
source: external/keycloak/docs/updating-database-schema.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# データベーススキーマの更新（日本語要約）

> 原文: [../../external/keycloak/docs/updating-database-schema.md](../../external/keycloak/docs/updating-database-schema.md)

## 概要

Keycloak は DB を新バージョンへ**自動マイグレーション**する仕組みを持つ。既存 DB に 1 つ以上の change-set を適用することで実現される。つまり DB スキーマを変更する場合は、スキーマと既存データを変換できる change-set を作成する必要がある。

対象となる変更:

- Realm エンティティ
- User エンティティ
- User session エンティティ
- Event エンティティ

## change-set の作成

- DB 更新には **Liquibase** を使う。change-set は [`model/jpa/src/main/resources/META-INF`](../../external/keycloak/model/jpa/src/main/resources/META-INF) にあり、DB 変更が必要なリリースごとに別ファイルがある。
- 手動作成手順:
  1. 上記の場所に `jpa-changelog-<version>.xml` を追加する。
  2. ファイルには単一の `change-set` を含め、`id` を次のリリースバージョン、`author` を `keycloak` にする。
  3. 書き方は Liquibase のドキュメント、または既存 change-set を参考にする。
  4. [`jpa-changelog-master.xml`](../../external/keycloak/model/jpa/src/main/resources/META-INF/jpa-changelog-master.xml) にこのファイルへの参照を追加する。

## マイグレーションのテスト

1. まず Keycloak を再ビルドし、**空の DB に対してサーバが完全に起動するか**を確認する（変更が反映されて起動できること）。組み込み Undertow ベースのテストサーバ、または完全なディストリビューションのどちらでも可。詳細は [building.ja.md](building.ja.md) と [tests.ja.md](tests.ja.md)。本番に近い非 H2 DB での検証は [tests-db.ja.md](tests-db.ja.md)。
2. その後 DB マイグレーションを実行するとよい。詳細は [`testsuite/integration-arquillian/HOW-TO-RUN.md`](../../external/keycloak/testsuite/integration-arquillian/HOW-TO-RUN.md) の db-migration-test の節を参照。

## 関連メモ

- ビルド: [building.ja.md](building.ja.md)
- 各種 DB でのテスト: [tests-db.ja.md](tests-db.ja.md)
