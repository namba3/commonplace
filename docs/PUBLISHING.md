# 執筆と公開の手順

## 記事の追加

1. 記事を公開してよい内容か確認し、[編集・公開ポリシー](EDITORIAL_POLICY.md)に従って深掘り記事か技術ニュースに分類します。英数字とハイフンによる安定したslugを使います。
2. 深掘り記事には [`../templates/article.md`](../templates/article.md)、技術ニュースには [`../templates/news-article.md`](../templates/news-article.md) を必要に応じて使います。
3. `src/SUMMARY.md` に記事を登録します。深掘り記事は分野別索引、技術ニュースは下記の日付別索引を更新し、関連記事との相互リンクを確認します。
4. 相対リンク、画像、コード例、出典を確認し、mdBook 0.5.4で `mdbook build` を実行します。
5. 公開前に人が内容と出典をレビュー・校正します。ビルド成功は公開承認を意味しません。
6. Pull Requestで変更を確認し、`main` に取り込むとPagesへデプロイされます。

## 技術ニュースの日付別アーカイブ

```text
src/
├── ai/                         # 深掘り記事（既存パス）
├── software-engineering/
├── programming/
├── computer-science-theory/
└── news/
    ├── README.md               # 新着・年別索引
    └── YYYY/
        ├── README.md           # 年別・月への索引
        └── MM/
            ├── README.md       # 月別、記事を発表日降順で掲載
            └── DD/
                └── <slug>/
                    ├── README.md
                    └── assets/ # 記事固有の図がある場合
```

- 日付は記事作成日ではなく、編集ポリシーで定めた発表日を使います。年は4桁、月・日は2桁、slugは安定した英数字とハイフンです。日付を後日訂正する必要がある場合も、既存URLを保持して記事と索引で訂正を示します。
- 初めて記事が入る年・月にだけ対応する索引ページを作成します。日ディレクトリは記事をまとめるためのパスであり、日別READMEは必須ではありません。すべての公開索引にも通常の日付行を記載します。
- ニューストップは直近の記事（最大10件程度）と年別リンク、年別は月を降順、月別は発表日を降順に並べます。記事題名・発表日を掲載し、必要なら短い解説を添えます。既存の索引と `SUMMARY.md` は手動で同時更新します。
- `SUMMARY.md` の「技術ニュース（Tech News）」内では、トップ → 年 → 月 → 各記事の順にネストし、同じ月の記事の表示名には発表日を含めます。ソースファイルとして `README.md` を指定します。記事本文・索引からREADMEへのリンクはディレクトリURLを使います。
- 例として `src/news/2027/01/01/example/README.md` から既存の連載へは `../../../../../ai/recurrent-depth-transformers/`、連載の `README.md` からニュースへは `../../news/2027/01/01/example/` と相互リンクできます。記事固有のSVGは同じ記事ディレクトリの `assets/` に置きます（例示パスであり、実際の記事ではありません）。
- 公開前レビューでは日付の根拠、新着・年別・月別・ナビゲーションの整合、相互リンクと既存URLの維持を確認します。続報は元記事へリンクし、元記事からも続報に移動できるようにします。

## 図表の配置と公開前確認

編集原則は[編集・公開ポリシー](EDITORIAL_POLICY.md)のVisual Explanation by Designを参照します。図表の必要性と形式を記事の構成段階で検討します。

### 画像資産の配置

記事・連載固有の画像は記事のそば、独立した記事・連載間で共有する画像やサイト共通の画像は共通資産領域に置くハイブリッド方式を採用します。

| 利用範囲 | 原本の配置 | Markdownからの参照例 |
|---|---|---|
| 1つの連載・複数章の記事 | `src/<category>/<article-slug>/assets/<figure-slug>.svg` | 同じ階層の章から `assets/model-architecture.svg` |
| カテゴリ直下の単一Markdown記事 | `src/<category>/assets/<article-slug>/<figure-slug>.svg` | `assets/example/model-architecture.svg` |
| 独立した記事・連載間で再利用する画像・サイト共通画像 | `src/assets/images/<figure-slug>.svg`（必要なら用途別サブディレクトリ） | `src/ai/example/01-architecture.md` から `../../assets/images/<figure-slug>.svg` |

例えば、連載のMarkdownと図は次のように配置します。

```text
src/
├── ai/
│   └── example/
│       ├── 01-architecture.md
│       ├── 02-inference.md
│       └── assets/
│           └── model-architecture.svg
└── assets/
    └── images/
        └── site-common-figure.svg
```

- 編集可能なSVG原本はGit管理し、ビルド生成物を原本にしません。PNGなどの記事固有画像も同じ所有境界を用います。
- 独立した記事・連載をまたいで再利用する必要が生じた場合は、共有意図に合わせて共通領域へ移し、すべての参照を更新します。同一画像を複製して同期する運用は避けます。
- 記事や画像の移動・削除では参照元と参照先を照合し、共用画像を誤って削除しないようにします。Markdownと画像は相対パスで記述し、ソースとmdBook出力後の参照先を検証します。公開済み画像URLの変更は他の記事や外部参照への影響を検討します。

### 図表の確認
- Mermaidは記事内のコードブロックとしてソースを維持します。Markdown表の列、単位、値と本文との整合も確認します。重要な情報は本文・代替テキストからも取得できるようにします。
- SVGは `viewBox`、文字サイズ、余白、コントラスト、外部リソースや実行コードがないことを確認し、プレビューで狭幅・ライト／ダーク両テーマを確認します。図表の意味・出典・比較条件・実測／模式図の区別をレビューし、外部資料の権利も確認します。
- mdBookビルド後には、画像の参照先が正しい公開パスに出力され、ブラウザーで実際に表示できることを確認します。未実施の確認はPRで明示し、記事本文に作業ログを残しません。

## Mermaid図

Mermaidを使う開発環境では、mdBook 0.5.4と `mdbook-mermaid` 0.17.1を固定して使います。

```bash
cargo install mdbook-mermaid --version 0.17.1 --locked
python3 scripts/prepare-mermaid-assets.py
npm ci
npm run serve
```

準備スクリプトは `mdbook-mermaid install .` で初期化ファイルを用意し、Mermaid.js 11.16.1のnpm配布アーカイブをSHA-512検証して `mermaid.min.js` に配置します。アセットはルートに生成されますが、`.gitignore` 対象のためコミットしません。実行時に外部CDNへ接続せず、Node.jsも使いません。ローカルとCIは同じスクリプト・同じ固定バージョンを使用します。

Mermaidコードフェンスはローカルプレビューで描画を確認し、構文エラーはブラウザーの表示と開発者コンソールで調べます。mdBookのビルドが成功しても、ブラウザーでの図の描画確認にはなりません。Mermaidの出所、バージョン、ライセンスと脆弱性の判断は[第三者ライセンス一覧](../src/legal/third-party.md)に記録します。

## プレビューとビルド

リポジトリルートで次を実行します。

```bash
mdbook build
python3 scripts/prepare-pagefind.py --site book
npm exec -- pagefind --site book
python3 scripts/verify-pagefind.py --site book
node scripts/smoke-pagefind.mjs book
```

GitHub ActionsはNode.js 22.22.1と `package-lock.json` の固定依存を使い、同じ順序で検索インデックスを作成します。Pagefindは記事の `<main>` のみを索引化します。`print.html`、`404.html`、`toc.html` は公開成果物に残し、検索対象から除外します。検索UIは `pagefind-init.js` がPagefindのコンポーネントを読み込み、初期化スクリプトの配信パスから基準URLを決めます。そのため、ローカルの `/` とGitHub Pagesの `/commonplace/` の両方で結果リンクが正しく解決されます。スモークテストは日本語・英語・混合クエリ、両方の基準URL、抜粋のハイライト、検索結果と見出しURL、重複ページ、大小文字の違いを確認します。

`mdbook serve` はビルド後のPagefind生成処理を実行せず、再ビルド時に既存のPagefind出力も消去します。ライブプレビューでは `npm run serve` を使ってください。このラッパーはmdBookの初回ビルドと各再ビルド後に、記事マーク付け、Pagefind生成、出力検証を実行します。mdBookの引数は `npm run serve -- --port 3001` のように渡せます。

Pagefindは日本語の単語分割に対応しますが、語幹処理は行いません。活用形や表記揺れは一致しない場合があります。

ブラウザーでmdBookのローカルURLを開き、検索結果の移動先がサイトルート配下になることを確認します。UIのCSS・JavaScriptと検索データはローカルサーバーから配信され、外部の検索サーバーは使いません。

生成物は `book/` に置かれ、Git管理しません。Pull RequestではGitHub Actionsがビルド検証し、公開処理は行いません。

## GitHub Pagesの初回設定

リポジトリ設定の **Settings → Pages → Build and deployment → Source** を **GitHub Actions** にします。ワークフローは `main` へのpush、または `main` を対象にした手動実行でPages artifactをデプロイします。手動実行時は対象ブランチに `main` を選んでください。他のブランチから実行した場合はビルドのみ行い、Pagesへはデプロイしません。必要なPagesとOIDC権限はdeployジョブに限定し、個人アクセストークンは使いません。

GitHubリポジトリ `namba3/commonplace` は、`owner.github.io`形式のユーザーサイトではなく通常のプロジェクトサイトです。カスタムドメイン用の`CNAME`ファイルは置かず、`book.toml` の `site-url` を `/commonplace/` に設定しています。リポジトリ名やPages構成を変更するときは、`book.toml` とこの説明を合わせて更新します。

`git-repository-url` はGitHubリポジトリへのリンクに使います。印刷ボタンと編集提案ボタンは `book.toml` で無効にしています。

## 著作権・ライセンス

記事、画像、ソースコードのライセンスは一括指定していません。Publicリポジトリであることだけで自由な再利用が許諾されるわけではありません。引用や画像には個別の出典・権利表示を付け、第三者の利用条件を確認してください。現在LICENSEファイルはありません。ライセンスを決める場合は別途明示的に選定します。

ビルドツールとサイトで配信する第三者資産の個別ライセンスは、[サイトのライセンスページ](../src/legal/third-party.md)に掲載します。資産の追加・更新時は[サードパーティライセンス管理手順](THIRD_PARTY_LICENSES.md)に従って一覧と原文を確認します。

## 今後の拡張候補

記事数が増え、運用上の必要が生じた場合に、Front Matter、目次・タグ索引・新着記事の自動生成、RSS/Atom、独自Sitemap、関連記事推薦、転載、CMS、独自テーマを検討します。現時点では実装していません。
