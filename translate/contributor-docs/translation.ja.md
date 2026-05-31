---
source: external/keycloak/docs/translation.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# 翻訳（i18n）ガイドライン（日本語要約）

> 原文: [../../external/keycloak/docs/translation.md](../../external/keycloak/docs/translation.md)
> これは Keycloak 製品自体の UI / エラーメッセージの翻訳（i18n）に関するガイドです。本リポジトリの「ドキュメント日本語訳」とは別物である点に注意。

## なぜ翻訳が重要か

翻訳により、英語が得意でないユーザにも Keycloak が使えるようになり、アクセシビリティとユーザビリティが向上する。

## 何を翻訳するか

UI とエラーメッセージの翻訳を、次の 2 つの方法で受け付けている。

- `messages_*.properties` ファイルへの **GitHub プルリクエスト**、または
- Web ベースの翻訳プラットフォーム **[Weblate](https://hosted.weblate.org/projects/keycloak/)**。

> 補足: ドキュメントの一部を日本語化する別プロジェクト [openstandia/keycloak-documentation-i18n](https://github.com/openstandia/keycloak-documentation-i18n) も存在する。

## 規約

- 文脈に応じて敬体／常体を適切に使う。
- 既存の翻訳と一貫性を保つ。
- 意味を保ったまま正確に訳す。

### シングルクオート（`'`）の扱い

- バックエンドで整形されるメッセージは Java の `MessageFormat` を使い、`'` をエスケープ機構として扱う。可能な限り `‘` `’` のような typographic quote を使う。
- 自動チェックの規則:
  - **base テーマ**（バックエンド評価）: 単独の `'` は使えない（MessageFormat で出力されない）。レガシーメッセージでは `''` で `'` を出力できる。
  - **UI テーマ**（フロントエンド評価）: `'` は単独でのみ使い、`''` は使わない。

### スペイン語

- 砕けた "vos / tu"（tuteo）ではなく、フォーマルな "usted" を使う。

## GitHub PR で翻訳を更新する

全言語で可能（Weblate 対象言語は Weblate が推奨だが GitHub でも可）。

- **翻訳者**: （任意で Issue/Discussion 作成）→ `messages_*.properties` を更新 → sign-off 付きでコミット → PR 作成 → その言語のネイティブスピーカーのレビュアーを探す。
- **レビュアー**: ネイティブとして変更をレビューし、問題なければ承認コメントを残す。
- **メンテナ**: ネイティブのレビュー後、構文の正しさを確認。Weblate 由来の翻訳 PR があれば先にマージ（コンフリクト回避）。問題なければ承認・マージ。

## Weblate で翻訳を更新する

- Weblate は原文変更時の通知、未翻訳の追跡、Git 不要での貢献を可能にする。翻訳状況は [translations 一覧](https://www.keycloak.org/translations) を参照。
- **翻訳者**: サインアップ → 設定（committer email に注意）→ 貢献同意 → 未翻訳/未承認キーは直接追加・更新、承認済みキーには代替案を提案。
- **メンテナ**: Weblate は 24 時間以内に自動 PR を作成。2〜3 営業日内のマージを目標。構文チェックに加え、Google 翻訳や Claude で大きく逸脱した翻訳がないかスポットチェック（悪意ある翻訳の防止）。マージ後は各言語メンテナへ通知。
- **言語メンテナ**: 3 か月ごとのリリース前に、全翻訳を approved、全提案をレビュー済みにするのが目標。達成できない言語は Weblate から外され、以降は GitHub PR のみで翻訳可能になる。

## 新しい言語を Weblate に追加する手順

- [localization platform discussion (#9270)](https://github.com/keycloak/keycloak/discussions/9270) で、対象言語が既出か確認。
- **各言語に 2 名のボランティア**が必要。スレッドにコメントして参加を表明する。
- Keycloak チームが Weblate で言語を有効化しボランティアを招待、GitHub 側で `.github/language-maintainers.yml` を更新（通知用）。新規言語なら `theme.properties` も更新。
- Weblate は日次同期のため、有効化後 24 時間ほどで翻訳を開始できる。

## 関連メモ

- 貢献ワークフロー: [../project-docs/CONTRIBUTING.ja.md](../project-docs/CONTRIBUTING.ja.md)
