---
source: external/keycloak/docs/updating-server-config.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# デフォルト keycloak-subsystem 設定の変更（日本語要約）

> 原文: [../../external/keycloak/docs/updating-server-config.md](../../external/keycloak/docs/updating-server-config.md)
> 補足: これは旧 WildFly ベースの `keycloak-subsystem` 設定に関するドキュメント。現在のサーバは Quarkus ベースであり、この内容は主にレガシー／配布物パッケージングの理解のために残されている。

## デフォルト設定の変更

- ディストリビューションに同梱されるデフォルトの keycloak-subsystem 設定を変更するには、`wildfly/server-subsystem/src/main/config/default-server-subsys-config.properties` を編集する。
  - このファイルは subsystem の XML 宣言を含む単一の複数行プロパティ。Maven filtering で読み取られ、必要な箇所すべてに注入される。編集すると server-dist / demo-dist などへの伝播も行われる。
- さらに、各変更に対応する CLI コマンドを `wildfly/server-subsystem/src/main/resources/cli/default-keycloak-subsys-config.cli` に作成する。この CLI スニペットはオーバーレイ配布のスクリプトで使われる。

## SPI の更新

新しい SPI の追加、既存 SPI の変更、SPI 内の provider 追加・変更が主な変更点。SPI 宣言の全要素は任意だが、完全な宣言の例:

```xml
<spi name="example">
     <default-provider>myprovider</default-provider>
     <provider name="myprovider" enabled="true">
         <properties>
             <property name="key" value="value"/>
         </properties>
     </provider>
     <provider name="myotherprovider" enabled="true">
         <properties>
             <property name="key" value="value2"/>
         </properties>
     </provider>
</spi>
```

- `default-provider` は SPI のデフォルト provider を示すが、これをどう扱うかは SPI 次第（複数 provider を許す SPI もあれば、許さない SPI もある）。
- 各 provider は独自の設定プロパティ群を持つ。

## List 型の値

各プロパティ値の型は provider が解釈するが、1 つ例外がある。`eventsStore` API の `jpa` provider の例:

```xml
<spi name="eventsStore">
     <provider name="jpa" enabled="true">
         <properties>
             <property name="exclude-events" value="[&quot;EVENT1&quot;,&quot;EVENT2&quot;]"/>
         </properties>
     </provider>
</spi>
```

- 値が角括弧 `[...]` で始まり・終わると、**リストとして** provider に渡される。上例では `EVENT1` と `EVENT2` の 2 要素リストが渡される。
- 要素はカンマ区切りで追加する。各要素を囲むクオートは `&quot;` でエスケープする必要がある。

## 関連メモ

- SPI / Provider アーキテクチャ: [../../docs/architecture/README.md](../../docs/architecture/README.md)
