---
source: external/keycloak/docs/building.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# ソースからのビルドとコードベースの扱い（日本語要約）

> 原文: [../../external/keycloak/docs/building.md](../../external/keycloak/docs/building.md)
> 要約・解説スタイルの日本語ノートです。正確なコマンドは原文を参照してください。

## ソースからのビルド

### 前提条件

- **JDK 17 / 21 / 25** のいずれかと Git が必要（それより新しい JDK は非対応）。

```
java -version
git --version
```

- 複数の JDK がある場合は `JAVA_HOME` でビルドに使う JDK を指定する（`/bin/` や `/jre/` を含むディレクトリを指す）。

```
JAVA_HOME=/path/to/jdk-25/ ./mvnw clean install
```

- ローカルの Maven ではなく、プロジェクト直下の **Maven Wrapper（`./mvnw`）** を使う。これによりプロジェクトがサポートする Maven バージョンが使われる。

### クローンとビルド

```
git clone https://github.com/keycloak/keycloak.git
cd keycloak
```

| 目的 | コマンド |
|------|----------|
| テストを実行せずビルド | `./mvnw clean install -DskipTests` |
| テストも実行（数時間かかることがある） | `./mvnw clean install` |
| アダプタ込みでビルド | `./mvnw clean install -DskipTests -Pdistribution` |
| サーバのみビルド | `./mvnw -pl quarkus/deployment,quarkus/dist -am -DskipTests clean install` |

- サーバのみビルドした場合、ZIP 配布物は `quarkus/dist/target` に生成される。
- **注意**: `org.keycloak.testsuite.*` パッケージのクラスは本番利用に適さない。

### 任意: 高速化・回避オプション

- **インクリメンタルビルド（[Maven Build Cache Extension](https://github.com/apache/maven-build-cache-extension)）** はデフォルト無効。オプトインで有効化できる。
  - 単発: `./mvnw -Dmaven.build.cache.enabled=true ...`
  - 常時: `export MAVEN_OPTS="-Dmaven.build.cache.enabled=true"`
- **proto スキーマ互換チェック**（`proto-schema-compatibility-maven-plugin`）は、リリース互換性を守るために走るが、プロキシ環境ではビルドを失敗させることがある。回避するには `-DskipProtoLock=true` を付ける。

### Keycloak の起動

開発環境での起動方法は quarkus モジュールのドキュメント（[../../external/keycloak/quarkus/README.md](../../external/keycloak/quarkus/README.md) の "running in keycloak development mode"）を参照。

## コードベースの扱い

- 現状 Keycloak は**コードスタイルを強制していない**が、WildFly のコードスタイルが良い参考になる（[WildFly ide-configs](https://github.com/wildfly/wildfly-core/tree/main/ide-configs)、[フォーマットルールのインポート手順](http://community.jboss.org/wiki/ImportFormattingRules)）。
- **DB に変更が必要な場合**は updating-database-schema（要約は [updating-database-schema.ja.md](updating-database-schema.ja.md)）を参照。
- **新しい依存追加・依存バージョン更新が必要な場合**は、まず dev メーリングリストで議論する。依存の追加は安易に受け入れられないため、既存のもので済ませる努力をする。

### IDE からのビルド

一部のモジュールは Maven プラグインによる**生成コード**に依存している。IDE だけでビルドするとこの生成ステップが飛ばされ、コンパイルエラーになることがある。

- まず **Maven で一度ビルド**してから IDE でビルドする（IDE は Maven が生成したクラスを利用できる）。
- IDE でプロジェクト全体を**リビルドしない**こと（生成クラスが消える）。IntelliJ IDEA なら `Build → Rebuild Project` ではなく `Build → Build Project` を使う。
- **Operator を IDE からビルドする場合**は、`operator` プロファイルを有効にする（デフォルトでは除外されている）:

```
./mvnw clean install -Poperator -DskipTests
```

## 関連メモ

- テスト実行: [tests.ja.md](tests.ja.md)
- DB スキーマ更新: [updating-database-schema.ja.md](updating-database-schema.ja.md)
- モジュール構成の全体像: [../../docs/architecture/module-map.md](../../docs/architecture/module-map.md)
