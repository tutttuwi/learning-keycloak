---
source: external/keycloak/docs/fips.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# FIPS 140-2 統合（日本語要約）

> 原文: [../../external/keycloak/docs/fips.md](../../external/keycloak/docs/fips.md)

## 注意

このドキュメントは**古く、将来削除される予定**。FIPS 統合については以下を参照する。

- 公式 Keycloak ドキュメント（FIPS 統合）
- ファイル [`docs/guides/src/main/server/fips.adoc`](../../external/keycloak/docs/guides/server/fips.adoc)

## FIPS 環境でのテスト実行

ユニット／統合テストを FIPS 環境で実行する方法は、[`testsuite/integration-arquillian/HOW-TO-RUN.md`](../../external/keycloak/testsuite/integration-arquillian/HOW-TO-RUN.md) の FIPS セクションを参照。

## 関連メモ

- 暗号モジュール（`crypto/`）の概要は [../../docs/architecture/module-map.md](../../docs/architecture/module-map.md) を参照。
