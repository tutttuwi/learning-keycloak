# learning-keycloak

[Keycloak](https://www.keycloak.org/)（CNCF の OSS な Identity and Access Management ソリューション）を**より深く理解し、OSS にコントリビュートするために必要な知識を蓄積する**ための学習リポジトリです。

Keycloak 本体のソースコードを一次ソースとして、ドキュメントの日本語訳と学習リソースを少しずつ積み上げていきます。

## 目的

- Keycloak のソースコードとドキュメントを読み、アーキテクチャと貢献プロセスを体系的に理解する。
- コントリビュータ向けドキュメントを日本語で整理し、貢献のハードルを下げる。
- 学んだ知識（モジュール構成、SPI、用語、調査ログ）を再利用可能な形で蓄積する。

## リポジトリ構成

| パス | 役割 |
|------|------|
| [external/keycloak](external/keycloak) | Keycloak 本体（git サブモジュール、一次ソース）。直接編集しない。 |
| [translate/](translate/) | Keycloak ドキュメントの日本語版（要約・解説スタイル）。原文の構造をミラーする。 |
| [docs/](docs/) | 学習リソース（知識の蓄積）。翻訳ではなく、ソースコードを読んで得た理解・図・用語集・調査ログ。 |
| [CONTRIBUTING_GUIDE_JA.md](CONTRIBUTING_GUIDE_JA.md) | 既存の総合的な日本語学習ガイド（コントリビュート ロードマップ）。 |

### translate/ の内訳

| パス | 内容 | 状態 |
|------|------|------|
| [translate/contributor-docs/](translate/contributor-docs/) | `external/keycloak/docs/*.md` 由来（ビルド・テスト等のコントリビュータ向け） | 着手中（最優先） |
| [translate/project-docs/](translate/project-docs/) | リポジトリ root の `CONTRIBUTING.md` / `GOVERNANCE.md` / `MAINTAINERS.md` / `PR-CHECKLIST.md` 由来 | 着手中（最優先） |
| [translate/guides/](translate/guides/) | `external/keycloak/docs/guides`（keycloak.org/guides） | 予約（未着手） |
| [translate/documentation/](translate/documentation/) | `external/keycloak/docs/documentation`（公式リファレンス） | 予約（未着手） |

### docs/ の内訳

| パス | 内容 |
|------|------|
| [docs/architecture/](docs/architecture/) | モジュールマップ・SPI/Provider・データフローなどのアーキテクチャ知識 |
| [docs/contribution/](docs/contribution/) | 貢献ワークフローの実践ノート（自分でやってみた手順・つまずき） |
| [docs/glossary.md](docs/glossary.md) | IAM / Keycloak 用語集（日英対応） |
| [docs/study-log/](docs/study-log/) | 日付つきの学習ログ |

進捗の一覧は [translate/README.md](translate/README.md) と [docs/README.md](docs/README.md) を参照してください。

## サブモジュール（external/keycloak）の扱い

一次ソースの Keycloak 本体は git サブモジュールとして固定コミットで管理しています。

```
# 初回クローン時（または未取得の場合）
git submodule update --init --recursive

# 追従しているブランチ（release/26.6）の最新へ更新したい場合
git submodule update --remote external/keycloak
```

- 現在のピン: `release/26.6` ブランチ、commit `66d4bd72b3`（`.gitmodules` 参照）。
- サブモジュールを更新したら、各翻訳・学習ノートのメタデータ（後述の `source_commit` / `synced_at`）を見直し、原文との差分を反映する。
- `external/keycloak` 配下は**直接編集しない**（上流のソースをそのまま保つ）。

## 翻訳・学習ノートの規約

### 命名規則

- 翻訳ファイルは「原文ファイル名 + `.ja.md`」とする（例: `building.md` → `building.ja.md`）。
- `translate/` 配下は原文の出所が分かるようにサブフォルダで分類する。

### 出所メタデータ（トレーサビリティ）

各翻訳・学習ノートの先頭に、原文の出所を示すメタデータを YAML フロントマターで付ける。

```markdown
---
source: external/keycloak/docs/building.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft   # draft（下書き） | reviewed（確認済み）
---
```

- `source` … 対応する原文のリポジトリ内パス。
- `source_commit` … 翻訳時点のサブモジュール commit。
- `synced_at` … 原文と同期した日付。
- `status` … 翻訳の状態（`draft` または `reviewed`）。
- 本文冒頭には、対応する原文ファイルへの相対リンクも置く。

### 翻訳スタイル

完全な逐語訳ではなく、**要約・解説中心**で「理解すること」を優先する。必要に応じて Keycloak のソースコード（`external/keycloak/...`）へのリンクや補足を加える。
