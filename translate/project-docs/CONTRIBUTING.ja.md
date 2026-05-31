---
source: external/keycloak/CONTRIBUTING.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# Keycloak へのコントリビュート（日本語要約）

> 原文: [../../external/keycloak/CONTRIBUTING.md](../../external/keycloak/CONTRIBUTING.md)
> 要約・解説スタイルの日本語ノートです。正確な規約は必ず原文を参照してください。

## 概要

Keycloak はモダンなアプリ／サービス向けの OSS な IAM（Identity and Access Management）ソリューションであり、コミュニティ主導で開発されています。フィードバックやコントリビュートを歓迎していますが、貢献を成功させるためのいくつかのガイドラインがあります。

- **大きな変更を入れたいときは、まず Discussion を開く**ことが求められます。小さな変更ならスキップして直接コントリビュートして構いません。事前に Discussion を開くと「その変更が受け入れられそうか」を早期に確認でき、フィードバックも得られます。
- **どんなに小さい PR でも、必ず対応する GitHub Issue を紐づける**こと。Issue は changelog 生成やバックポート対応などの運用上重要です。

## 良い PR のチェックリスト

1. 変更に関する Discussion を行う（[ideas カテゴリ](https://github.com/keycloak/keycloak/discussions/categories/ideas)）
2. 良い説明を備えた GitHub Issue を PR に紐づける
3. 1 PR につき 1 機能／1 変更
4. 1 PR につき 1 コミット（squash する）
5. main に rebase 済みであること（`git pull` ではなく `git rebase` を使う）
6. Issue へのリンクを含む、説明的なコミットメッセージ
7. PR に直接関係しないコードは変更しない
8. 機能テスト／統合テストを含む
9. ドキュメントを含む

PR を出した後はコメント／フィードバックを継続的に確認すること。**2 週間反応がない PR は閉じられることがあります**（閉じられても新しい PR を開けば問題ありません）。メンテナも多数の PR を抱えつつ自身のコードも書いているため、即座に反応できない場合がある点に留意します。

## 取り組むテーマの見つけ方

何に取り組むか決まっていない場合は、[issues](https://github.com/keycloak/keycloak/issues) からコントリビュート待ちの Issue を探せます。**新規コントリビュータは同時に最大 2 件まで**しか PR をオープンできません（レビュー対応に集中しやすくし、レビュアーの負荷も抑えるため）。

## 変更提案の Discussion を開く

コミュニティ主導プロジェクトであるため、コントリビュータには「何を貢献しようとしているか」の Discussion が求められます。

- まずは [GitHub Discussions](https://github.com/keycloak/keycloak/discussions/categories/ideas) で行う。
- [Keycloak Dev メーリングリスト](https://groups.google.com/forum/#!forum/keycloak-dev) で新しい Discussion をコミュニティに通知したり、より低レベルな実装議論に使える。
- 非常に大規模な提案は、GitHub Discussion だけでは情報を捉えきれないことがある。その場合は [keycloak-community リポジトリ](https://github.com/keycloak/keycloak-community/tree/main/design) に別途デザイン提案を送り、Discussion からリンクする。

## Issue の作成

時間をかけて、良いサマリと説明を備えた Issue を書くこと。Issue は PR レビュアーが最初に見るものであり、将来コミュニティが「新リリースにどんな機能・改善が含まれるか」を調べる手がかりにもなります。

## 実装

- ソースからのビルド方法・コードベースの扱いは [building.ja.md](../contributor-docs/building.ja.md)（原文 `docs/building.md`）を参照。
- **自分のコントリビュートに直接関係しないコードのフォーマット変更・リファクタはしない**。レビュー負荷が大きく増えるため。どうしてもリファクタしたい場合は別 PR にする。

## テスト

- テスト実装の詳細は writing tests ガイド（原文 `docs/tests-development.md`、要約は [tests-development.ja.md](../contributor-docs/tests-development.ja.md)）を参照。
- **テストスイートに未導入のモックフレームワークや別のテストフレームワークを追加しない**。既存のテストと同じ書き方に従う。

## ドキュメント

コントリビュートには関連ドキュメントの更新を含めることが必須です。コード変更を送る前に documentation ガイド（`docs/documentation/README.md`）を確認し、必要なドキュメント変更を PR に含めます。

## PR の提出

- PR は**単一コミットに squash** し、ブランチを main に rebase した状態にする。
  - main の変更を取り込む際は `git pull` ではなく `git rebase` を使う（[Git: Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)）。
  - squash には `git rebase -i HEAD~X`（X は squash したいコミット数）を使う（[Git: Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)）。
  - これはレビュー・リポジトリ維持を容易にし、自動マージプロセスにも必要。
- コミットメッセージには Issue へのリンクを含めること（後述）。

## DCO（Developer's Certificate of Origin）

Keycloak へのコントリビュートは、合法的に貢献でき、かつ Keycloak がそのライセンスで配布できるコードのみを含む必要があります。

事前に [Developer's Certificate of Origin](https://developercertificate.org/) を読み、**すべてのコミットを `--signoff` で署名**します。

```
git commit --signoff --message "This is the commit message"
```

これによりコミットログの末尾に `Signed-off-by` トレーラが追加されます。

## 生成 AI の利用

生成 AI ツールはコード・テスト・ドキュメントの作成補助に使えますが、**提出するすべての変更を完全に理解していること**が前提です。利用する場合は以下すべてが必須:

1. **変更を理解している**: コードが何をなぜ行うか説明できること。理解していない AI 生成コードの提出は不可。
2. **レビューに対応する**: レビュアーの質問・コメントに応答する。AI で返信案を作る場合も、正確さとレビュアーの論点に答えているかを自分で編集・校正する。
3. **自分でコードを修正できる**: 変更要求に対し、AI が適切な修正を出せなくても自分で対応する責任がある。
4. **AI エージェントの利用を開示する**: プロンプトから完全な解決策を生成した場合は PR 説明にその旨を記載する（単なる AI オートコンプリートは記載不要）。レビュアーがレビューの度合いを調整できるようにするため。
5. **ライセンス遵守を保証する**: 生成コードはすべて Keycloak と同じ [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) で公開されること。追加のライセンス制限が混入しないことを確認する責任がある。

## Spotless（コードフォーマット）

Spotless でフォーマットのチェック・適用を行います。PR を送る前にローカルで確認:

```
./mvnw spotless:check
```

IDE で直すか、Spotless に自動修正させることもできます:

```
./mvnw spotless:apply
```

おすすめの手順: 先に変更をコミットしておき、`spotless:apply` 実行後に diff で適用内容を確認、問題なければ amend する。

```
git add -a
git commit --amend
```

注意: `Could not find goal 'verify' in plugin com.diffplug.spotless:spotless-maven-plugin` というエラーが出る場合、`./mvnw` ではなく `mvn spotless:check` を実行している可能性が高い（Maven または Spotless プラグインのバグと思われる）。**必ず `./mvnw`（Maven Wrapper）を使う**。

## コミットメッセージと Issue リンク

コミットメッセージの形式:

```
A brief descriptive summary

Optionally, more details around how it was implemented

Closes #1234
```

末尾に GitHub Issue へのリンクを置くと、GitHub が自動的に Issue と PR をリンクします。GitHub が用意するキーワードは 3 種類:

- **Closes**: 同一リポジトリの Issue（基本これを使う）
- **Fixes**: 別リポジトリの Issue（使わない。Issue は正しいリポジトリに作るべき）
- **Resolves**: 複数 Issue を解決する場合（避ける）

GitHub は `close, closed, fix, fixed` などの別形も許容しますが、**上記の形式のみ**使うこと。

複数行コミットメッセージの作り方:

```
git commit -m "Summary" -m "Optional description" -m "Closes #1234"
```

または `shift + enter` で改行を入れる方法もあります。詳細は [GitHub Docs: linking a pull request to an issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/linking-a-pull-request-to-an-issue)。

## 翻訳のコントリビュート

Keycloak の翻訳（i18n）を提供する場合は Translation Docs（原文 `docs/translation.md`、要約は [translation.ja.md](../contributor-docs/translation.ja.md)）の手順に従います。

## 関連メモ

- マージ側のチェックリスト: [PR-CHECKLIST.ja.md](PR-CHECKLIST.ja.md)
- 用語の確認: [../../docs/glossary.md](../../docs/glossary.md)
