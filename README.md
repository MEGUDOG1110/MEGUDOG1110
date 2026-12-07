# めぐ / MEGUDOG

本や映画で見つけたことばを残すアプリや、技術書の二重買いを防ぐ蔵書管理アプリを作っています。

<a href="https://phrase-library-vert.vercel.app/"><img src="https://phrase-library-vert.vercel.app/kotoba-mono-apple.png" width="28" height="28" alt="" align="absmiddle"> ことばメモを開く</a>　·　<a href="https://stack-library.vercel.app/"><img src="https://stack-library.vercel.app/icons/apple-touch-icon.png" width="28" height="28" alt="" align="absmiddle"> Stack Libraryを開く</a>

## 🚀 技術スタック

![TypeScript、React、Next.js、CSS、Tailwind CSS、Vite、Node.js、pnpm、Figma、Vercel](https://skillicons.dev/icons?i=ts,react,nextjs,css,tailwind,vite,nodejs,pnpm,figma,vercel)

## プロジェクト

### [ことばメモ](https://phrase-library-vert.vercel.app/)

本や映画などで見つけたフレーズを保存し、原文や翻訳を添えて読み返せるWebアプリです。日本語は縦書き、英語は横書きのカードで表示します。ログインなしで使え、ログインすると端末間で同期できます。

[ことばメモを開く](https://phrase-library-vert.vercel.app/)

### [Stack Library](https://github.com/MEGUDOG1110/stack-library)

技術書を買う前に、同じ本を持っているか確認できる個人用の蔵書管理アプリです。書名・著者での検索、分野・タグでの絞り込み、ISBNからの書誌情報の補完を実装しています。

- Next.js App Router と microCMS で本棚・検索・書籍詳細を構成し、書籍の登録は GitHub ログインで所有者に限定
- Storybook でモバイル・デスクトップ表示や、検索結果が空の場合、書影を取得できなかった場合の表示を確認
- Vercel にデプロイし、スマートフォンのホーム画面からも起動できるよう PWA に対応

[アプリを開く](https://stack-library.vercel.app/) · [構成図と実装の詳細](https://github.com/MEGUDOG1110/stack-library#システム構成)

### [casual_apps](https://github.com/MEGUDOG1110/casual_apps)

ExcelからJSONへの変換ツールなど、小規模なWebアプリをまとめたリポジトリです。開発時はソースを分けて管理し、Vite+ でアプリごとに配布用の単一HTMLへまとめています。

[Excel → JSON 変換ツールのコード](https://github.com/MEGUDOG1110/casual_apps/tree/master/app/excelToJson)
