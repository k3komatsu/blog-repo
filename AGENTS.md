# AGENTS.md

このリポジトリ（`k3komatsu/blog-repo`）は，Jekyll（GitHub Pages）で運用されている技術ブログ **GoToTheFuture**（`http://blog.toyohashi.nagoya`）のソースコードです．

AIエージェントがこのリポジトリで記事の執筆・編集・構成変更を行う際は，以下のルールに従ってください．

---

## 1. 最初に確認するドキュメント

- 記事の執筆・下書き・推敲を行う場合は，必ず **[`docs/STYLE_GUIDE.md`](docs/STYLE_GUIDE.md)** を読んでから作業してください．
- 文体の一次リファレンスは 2018〜2026年6月の本人執筆記事です．`_posts/2026-08-10-openai_api_platform.md` は AI（Codex）による文体模倣実験記事のため，文体基準には使わないでください．

---

## 2. リポジトリ構成

- `_posts/`: 公開記事（Markdown，ファイル名は `YYYY-MM-DD-<slug>.md`）
- `_posts/data/`: 記事付随データ
- `img/<YYYY-MM-DD>/`: 記事内で使う画像ファイル
- `_config.yml`: Jekyll設定（`kramdown` / GFM / `rouge` / `timezone: Asia/Tokyo` / `excerpt_separator: "<!--more-->"`）
- `_layouts/`, `_includes/`, `_sass/`, `css/`, `js/`: テーマ・テンプレート
- `page/`: 固定ページ（Archives, Category, Tags, Lab, About）
- `lab/`: 実験コンテンツ
- `docs/STYLE_GUIDE.md`: AI向け執筆スタイルガイド（`_config.yml` の `exclude` によりサイト公開対象外）

---

## 3. 記事作成の規約

### ファイル名
- `_posts/YYYY-MM-DD-<slug>.md`
- `<slug>` は簡潔な小文字英数字（ハイフン `-` 区切り推奨）．
- 公開日は日本時間（`Asia/Tokyo`）を基準にする．

### フロントマター雛形
```yaml
---
layout: post
title:  "記事タイトル"
categories: blog
tags:  blog
author: けーさん/こまたん
---
```
- 数式（MathJax v3）を使う記事には `mathjax: true` を追加する（`_includes/head.html` で `$...$`, `$$...$$`, `\(...\)`, `\[...\]` が有効化される）．
- ユーザーから特別な指定がない限り，`categories: blog` / `tags:  blog` / `author: けーさん/こまたん` をそのまま使う．

### 抜粋区切り（`<!--more-->`）
- 導入文（2〜4文）の直後に必ず `<!--more-->` を入れる．

### 画像と内部リンク
- 画像は `img/YYYY-MM-DD/<filename>` に配置し，次のように参照する．
  ```markdown
  ![画像の説明]({{site.baseurl}}/img/YYYY-MM-DD/example.png)
  ```
- 他の記事への内部リンクは Jekyll の `post_url` タグを使う．
  ```markdown
  [過去記事のタイトル]({{ site.baseurl }}{% post_url 2018-12-18-dlang-advcal %})
  ```

### 数式を書くときの注意（Kramdown + MathJax）
- Kramdown はインライン数式内の複数の `_` を斜体（`<em>`）として誤解釈することがあるため，必要に応じて `\_` でエスケープするかディスプレイ数式（`$$ ... $$`）を使う．
- 独自の `\newcommand` マクロを使う場合は，`<div hidden>` 内の `$$ ... $$` ブロックにまとめる（例: `_posts/2024-12-12-vector-grad-pack-unpack.md`）．

---

## 4. 作業上のルール・禁止事項

- **事実・数値・実行結果を捏造しない**:
  - 実際に確認していないコマンド出力，ベンチマーク数値，URL，仕様を創作しない．不足している情報はユーザーに確認するか，下書き段階で明示的なプレースホルダ（例: `TODO:`）を残す．
- **既存記事を無断で書き換えない**:
  - ユーザーから明示的に依頼されていない既存記事の文体修正・リフォーマットは行わない．
- **公開範囲に注意する**:
  - Jekyll はルートや通常ディレクトリ配下のファイルをそのまま `_site/` に公開するため，管理用・AI用ドキュメントを追加する場合は `_config.yml` の `exclude` に含める．
- **Git操作**:
  - ユーザーの指示なく `git push` や破壊的な履歴操作を行わない．コミットメッセージは日本語の簡潔な説明（既存履歴に準拠）にする．

---

## 5. 記事公開前のチェックリスト

記事を作成・編集したら，以下を確認すること．

- [ ] ファイル名が `_posts/YYYY-MM-DD-<slug>.md` 形式になっているか
- [ ] フロントマター（`layout`, `title`, `categories`, `tags`, `author`，必要なら `mathjax: true`）が揃っているか
- [ ] 導入直後に `<!--more-->` があるか
- [ ] 句読点が全角 `，` `．` で統一されているか（`、` `。` が混入していないか）
- [ ] 和文と英数字・インラインコードの間に不要な半角スペースが入っていないか
- [ ] 三点リーダー `…` ではなく `．．．`（または `...`）を使っているか
- [ ] 過剰なAI調（`いかがでしょうか`，長大な `## おわりに`，`例えば` の多用など）になっていないか
- [ ] シェルコマンドブロックに `$ ` が付いており，コード・数式・リンクの記法が壊れていないか
