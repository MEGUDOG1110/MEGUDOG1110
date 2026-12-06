# めぐ / MEGODOG1110

TypeScript と React を使って、技術書の蔵書管理アプリや、単一HTMLで配布できる小さな業務ツールを作っています。

## プロジェクト

### [Stack Library](https://github.com/MEGODOG1110/stack-library)

技術書を買う前に、同じ本を持っているか確認できる個人用の蔵書管理アプリです。書名・著者での検索、分野・タグでの絞り込み、ISBNからの書誌情報の補完を実装しています。

- Next.js App Router と microCMS で本棚・検索・書籍詳細を構成し、書籍の登録は GitHub ログインで所有者に限定
- Storybook でモバイル・デスクトップ表示や、検索結果が空の場合、書影を取得できなかった場合の表示を確認
- Vercel にデプロイし、スマートフォンのホーム画面からも起動できるよう PWA に対応

[アプリを開く](https://stack-library.vercel.app/) · [構成図と実装の詳細](https://github.com/MEGODOG1110/stack-library#システム構成)

### [casual_apps](https://github.com/MEGODOG1110/casual_apps)

ExcelからJSONへの変換ツールなど、小規模なWebアプリをまとめたリポジトリです。開発時はソースを分けて管理し、Vite+ でアプリごとに配布用の単一HTMLへまとめています。

[Excel → JSON 変換ツールのコード](https://github.com/MEGODOG1110/casual_apps/tree/master/app/excelToJson)

## 使用技術

| 分野 | 公開リポジトリで使用している技術 |
| --- | --- |
| フロントエンド | TypeScript、React、Next.js App Router、CSS Modules |
| UI開発・ビルド | Storybook、Vite+、Panda CSS、Tailwind CSS |
| データ・認証・デプロイ | microCMS、Auth.js（GitHub OAuth）、Vercel |
