---
source: external/keycloak/docs/bug-triage.md
source_commit: 66d4bd72b3
synced_at: 2026-05-31
status: draft
---

# バグ triage（分類）プロセス（日本語要約）

> 原文: [../../external/keycloak/docs/bug-triage.md](../../external/keycloak/docs/bug-triage.md)
> 図（`bug-triage-verify.svg` / `bug-triage-prioritize.svg`）は原文ディレクトリを参照してください。

## アクションの実行方法

バグを triage する際、多くは単一のアクションを実行します。GitHub Issue へのアクションは次の 2 通りで実行できます。

- ラベル `action-<アクション名>` を付ける。
- コメントの**最終行**に `~<アクション名>` を書く。

例: 情報不足の Issue にコメントする場合:

```
There is not enough information here, and I'm not following the steps-to-reproduce.

~missing-info
```

説明が不要なほど明らかなケース（例: 説明が "It doesn't work" だけ）では、コメントせず `action/<アクション名>` ラベルを付けるだけでもよい。

## バグの triage

### 1. Issue の検証（Verify）

まず Issue が妥当かを検証する（原文の `bug-triage-verify.svg` のフローに従う）。妥当でなければ説明コメントを付け、最終行に `~<アクション名>` を書いて対応アクションをトリガーする。

#### 第三者ライブラリの CVE レポート

- 既知の CVE は自動的に GitHub Issue 化され、`kind/cve`・`kind/bug`・`status/triage` ラベルが付く。triager は責任チームを特定して `team/...` ラベルを割り当てる。
- 評価では「**vulnerable（脆弱）**= CVE で報告されたコードを実際に使っている」か「**affected（影響あり）**= 依存に CVE はあるが該当コードを使っておらず悪用不能」かを見極める。
- "not planned" として閉じる場合は、将来の参照用に適切な説明と理由を残す。

### 2. 優先度付け（Prioritize）

ユースケースの一般性、リグレッションか否か、ブロッカーでないか（例: タイポ）などに応じて優先度を付ける（原文の `bug-triage-prioritize.svg` のフローに従う）。優先度を選んだら `action-<アクション名>` ラベルを付ける。

## 情報不足（Missing information）

- 情報不足の Issue には `status/missing-info` と `status/auto-expire` が付与され、`status/triage` は外される。
- 報告者が追加情報を出すと、`status/triage` が再付与され自動的に triage に戻る。逆に **14 日以内**に追加情報がなければ自動クローズされる。
- これによりチームは情報不足 Issue を能動的に見続ける必要がない（情報が来れば triage バックログに戻る）。
- 自動クローズを防ぐには `status/auto-expire` ラベルを外す。

## 低・通常優先度の Issue

- 多くは「自分たちでは直さない」もので、`help wanted` ラベルを付けてコントリビュートを募る。チームは能動的に監視しない。
- bot が Issue 説明への**リアクション数**に応じて優先度を自動昇格する:
  - low → normal: 10 リアクション以上
  - normal → important: 20 リアクション以上
  - 自動昇格を防ぐには `status/auto-bump` を外す。
- 更新がない場合の自動クローズ:
  - low: 90 日後 / normal: 180 日後
  - 自動クローズを防ぐには `status/auto-expire` を外す。

## 優先度の変更

- triage 済み Issue の優先度は、新しい優先度ラベルを付けるだけでよい（bot が既存ラベルを外す）。
- 優先度が important または blocker になると、自動昇格・自動失効も外れる。
- `team/rh-iam` ラベルが付くと優先度は important に引き上げられる。

## バックポート

- triage / 修正時にバックポートすべきか検討し、必要なら `backport/<release branch>` ラベルを付ける。
- 便宜のため `.github/scripts/pr-backport.sh` でバックポート PR を作成できる。
- `backport/<release branch>` を付けると自動的にパッチリリースプロジェクトに追加され、PR マージ時に `release/x.y.z` ラベルへ自動置換される。**`release/x.y.z` は手動で付けない**こと。

## 関連メモ

- マージ前チェックリスト: [../project-docs/PR-CHECKLIST.ja.md](../project-docs/PR-CHECKLIST.ja.md)
- 貢献ワークフロー: [../project-docs/CONTRIBUTING.ja.md](../project-docs/CONTRIBUTING.ja.md)
