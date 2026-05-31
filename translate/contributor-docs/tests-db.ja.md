---
source: external/keycloak/docs/tests-db.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# 各種データベースでのテスト（日本語要約）

> 原文: [../../external/keycloak/docs/tests-db.md](../../external/keycloak/docs/tests-db.md)
> 正確なコマンドは原文を参照してください。

デフォルトのテストは組み込み H2 を使うが、本番に近い DB で検証したい場合に使う手順です。公式 Docker イメージを使うのが最も簡単です。

## DB ごとの基本パターン（Docker）

いずれも「起動 → `mvn install` に `-Dkeycloak.connectionsJpa.*` を渡してテスト → コンテナ削除」という流れ。接続情報（url / driver / user / password）を DB に合わせて指定する。

| DB | driver | 備考 |
|----|--------|------|
| MySQL | `com.mysql.jdbc.Driver` | 公式 `mysql` イメージ |
| PostgreSQL | `org.postgresql.Driver` | 公式 `postgres` イメージ、ポート 5432 |
| MariaDB | `org.mariadb.jdbc.Driver` | 公式 `mariadb` イメージ |
| TiDB | `com.mysql.jdbc.Driver` | `pingcap/tidb` イメージ、ポート 4000、MySQL 互換 |

例（MySQL）:

```
docker run --name mysql -e MYSQL_DATABASE=keycloak -e MYSQL_USER=keycloak -e MYSQL_PASSWORD=keycloak -e MYSQL_ROOT_PASSWORD=keycloak -d mysql
mvn install -Dkeycloak.connectionsJpa.url=jdbc:mysql://<container-ip>/keycloak -Dkeycloak.connectionsJpa.driver=com.mysql.jdbc.Driver -Dkeycloak.connectionsJpa.user=keycloak -Dkeycloak.connectionsJpa.password=keycloak
docker rm -f mysql
```

## SSL（TLS）接続を有効にする

1. 証明書と秘密鍵を生成（`openssl req -x509 ...` で `database-key.pem` / `database-cert.pem`）。
2. 秘密鍵の権限を絞る。コンテナ内で動くユーザ（PostgreSQL/MariaDB/MySQL はいずれも uid 999）だけがアクセスできるよう `chmod 0600` と `chown 999:999`。
3. `certs` ディレクトリをマウントして DB を SSL 有効で起動。
   - PostgreSQL: `-c ssl=on -c ssl_cert_file=... -c ssl_key_file=...`
   - MariaDB / MySQL: `--ssl-cert=... --ssl-key=... --require-secure-transport`（`--require-secure-transport` は TLS 接続のみ受け付ける）
4. `database-cert.pem` を Keycloak の truststore に追加するとホスト名検証ができる（JDBC ドライバはデフォルトでホスト名検証をしない）。

## 組み込みプロファイルでコンテナ実行

- プロジェクトには DB テスト用プロファイルがある。一覧は `mvn help:all-profiles -pl testsuite/integration-arquillian | grep -- db-` で確認。例: `db-mysql` / `db-postgres`。
- 例: `mvn -f testsuite/integration-arquillian clean verify -Pdb-mysql`
- Undertow ではなく事前構成の Keycloak ディストリビューションを使う場合: `-Pdb-mysql,jpa,auth-server-quarkus`（`auth-server-quarkus` 使用時は必ず `jpa` プロファイルも有効化する）。
- mvn コマンドが失敗するとコンテナが残ることがあるので手動削除する。
- **Oracle** はライセンス上イメージが公開されていないため、自前でビルドし `docker.database.image` プロパティを更新する。
- DB コンテナは終了後も容量を消費する（特に DB は数 GB になりがち）。ときどき `docker system prune` で回収するとよい。

## 関連メモ

- テストの実行: [tests.ja.md](tests.ja.md)
- DB スキーマ更新: [updating-database-schema.ja.md](updating-database-schema.ja.md)
