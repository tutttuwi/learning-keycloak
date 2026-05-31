---
name: Keycloak学習翻訳の進め方
overview: Keycloak の OSS 貢献に必要な知識を蓄積するため、コントリビュータ向けドキュメント（external/keycloak/docs/*.md と root の CONTRIBUTING 系）を最優先に、要約・解説中心の日本語学習ノートとして translate/ に整備し、docs/ にソースコードと紐づく学習リソースを蓄積する仕組みと初期コンテンツを作る。
todos:
  - id: structure
    content: translate/（contributor-docs, project-docs, 予約フォルダ）と docs/（architecture, contribution, study-log, glossary）のフォルダ構成と .gitkeep/README を作成
    status: completed
  - id: root-readme
    content: ルート README.md にリポジトリ目的・フォルダ役割・サブモジュール更新手順・インデックスリンク・出所メタデータ規約を記述
    status: completed
  - id: index-readme
    content: translate/README.md と docs/README.md を進捗チェックリスト兼インデックスとして作成
    status: completed
  - id: translate-contributing
    content: CONTRIBUTING.md を要約翻訳して translate/project-docs/CONTRIBUTING.ja.md を作成（メタデータ付き）
    status: completed
  - id: translate-building
    content: docs/building.md を要約翻訳して translate/contributor-docs/building.ja.md を作成
    status: completed
  - id: translate-tests
    content: docs/tests.md を要約翻訳して translate/contributor-docs/tests.ja.md を作成
    status: completed
  - id: translate-pr-bugtriage
    content: PR-CHECKLIST.md と docs/bug-triage.md を要約翻訳
    status: completed
  - id: translate-rest
    content: 残りの docs/*.md（tests-db, translation, updating-*, transient-users, fips, cncf 等）を順次要約翻訳
    status: completed
  - id: docs-glossary
    content: docs/glossary.md（IAM/Keycloak 用語集 日英対応）を作成し翻訳と相互リンク
    status: completed
  - id: docs-architecture
    content: 既存 CONTRIBUTING_GUIDE_JA.md のアーキテクチャ章を docs/architecture/ に整理・分割移植またはリンク
    status: completed
isProject: false
---

## ゴールと方針

- 目的: Keycloak をより深く理解し、OSS 貢献に必要な知識を蓄積する。
- 一次ソース: [external/keycloak](external/keycloak)（サブモジュール、`release/26.6`、commit `66d4bd72b3`）のソースコードとドキュメント。
- 最優先: コントリビュータ向けドキュメント（`docs/*.md` と root の `CONTRIBUTING.md` など）を、要約・解説中心の日本語学習ノートとして整備（完全逐語訳ではなく理解優先、ソースコードと紐づける）。

## フォルダ役割の確定

- `translate/`: Keycloak ドキュメントの日本語版（要約・解説スタイル）。原文の出所をたどれるよう構造をミラーする。
  - `translate/contributor-docs/` … `external/keycloak/docs/*.md` 由来（最優先）
  - `translate/project-docs/` … root の `CONTRIBUTING.md` / `GOVERNANCE.md` / `MAINTAINERS.md` / `PR-CHECKLIST.md` 由来
  - 将来拡張用に `translate/guides/`・`translate/documentation/` を予約（今回は着手しない）
- `docs/`: 学習リソース（知識の蓄積）。翻訳そのものではなく、ソースコードを読んで得た理解・図・用語集・調査ログを置く。
  - `docs/architecture/` … モジュールマップ・SPI/Provider・データフロー等（既存 [CONTRIBUTING_GUIDE_JA.md](CONTRIBUTING_GUIDE_JA.md) の該当章を整理・分割して移植/リンク）
  - `docs/contribution/` … 貢献ワークフローの実践ノート（ビルド・テスト・PR 手順を自分の言葉で）
  - `docs/glossary.md` … IAM/Keycloak 用語集（日英対応）
  - `docs/study-log/` … 日付つきの学習ログ（読んだソース・気づき）

## 共通ルール（トレーサビリティ）

各翻訳・学習ノートの先頭に出所メタデータを付ける。例:

```markdown
---
source: external/keycloak/docs/building.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft   # draft | reviewed
---
```

- 命名: 翻訳は原文ファイル名 + `.ja.md`（例 `building.ja.md`）。
- 原文リンク: 各ノート冒頭に対応する `external/keycloak/...` への相対リンクを置く。
- サブモジュールは固定コミット運用。更新時は `synced_at` / `source_commit` を更新し差分を反映する手順を README に明記。

## 初期コンテンツ（着手順）

最優先のコントリビュータ向けドキュメントを、貢献に効く順で要約翻訳する:

1. [external/keycloak/CONTRIBUTING.md](external/keycloak/CONTRIBUTING.md) → `translate/project-docs/CONTRIBUTING.ja.md`
2. [external/keycloak/docs/building.md](external/keycloak/docs/building.md) → `translate/contributor-docs/building.ja.md`
3. [external/keycloak/docs/tests.md](external/keycloak/docs/tests.md) → `translate/contributor-docs/tests.ja.md`
4. [external/keycloak/PR-CHECKLIST.md](external/keycloak/PR-CHECKLIST.md) → `translate/project-docs/PR-CHECKLIST.ja.md`
5. [external/keycloak/docs/bug-triage.md](external/keycloak/docs/bug-triage.md) → `translate/contributor-docs/bug-triage.ja.md`
6. 残り（`tests-db.md` / `tests-development.md` / `tests-oidc-conformance.md` / `translation.md` / `updating-database-schema.md` / `updating-server-config.md` / `transient-users.md` / `fips.md` / `cncf.md` / `dependency-license-information.md`）を順次

## ナビゲーション整備

- ルート [README.md](README.md)（現在空）に、リポジトリの目的・フォルダ構成・サブモジュール更新手順・各インデックスへのリンクを記述。
- `translate/README.md` と `docs/README.md` を進捗一覧（チェックリスト）兼インデックスとして用意。

## 全体像

```mermaid
flowchart LR
  src["external/keycloak (submodule, release/26.6)"] -->|要約翻訳| translate["translate/ 日本語ドキュメント"]
  src -->|読解・調査| docs["docs/ 学習リソース"]
  translate --> readme["README.md ナビゲーション"]
  docs --> readme
  guide["CONTRIBUTING_GUIDE_JA.md 既存"] -.整理移植.-> docs
```

## スコープ外（今回はやらない）

- `docs/documentation`（server_admin 等 400+ adoc）と `docs/guides`（約200 adoc）の本格翻訳。フォルダだけ予約し、枠組み確立後に別フェーズで着手。