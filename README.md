# めぐ / MEGUDOG

TypeScript と React を使って、技術書の蔵書管理アプリや、単一HTMLで配布できる小さな業務ツールを作っています。

## 技術スタック

**フロントエンド**

![TypeScript](https://img.shields.io/badge/TypeScript-235A97?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-23516A?style=flat-square&logo=react&logoColor=white) ![Next.js App Router](https://img.shields.io/badge/Next.js%20App%20Router-222222?style=flat-square&logo=nextdotjs&logoColor=white) ![CSS Modules](https://img.shields.io/badge/CSS%20Modules-514597?style=flat-square&logo=cssmodules&logoColor=white)

**UI開発・ビルド**

![Storybook](https://img.shields.io/badge/Storybook-A82455?style=flat-square&logo=storybook&logoColor=white) ![Vite+](https://img.shields.io/badge/Vite%2B-5849A6?style=flat-square&logo=vite&logoColor=white) ![Panda CSS](https://img.shields.io/badge/Panda%20CSS-80540C?style=flat-square&logo=pandacss&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-236582?style=flat-square&logo=tailwindcss&logoColor=white)

**データ・認証・デプロイ**

![microCMS](https://img.shields.io/badge/microCMS-3E5096?style=flat-square) ![Auth.js（GitHub OAuth）](https://img.shields.io/badge/Auth.js%EF%BC%88GitHub%20OAuth%EF%BC%89-42464F?style=flat-square&logo=github&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-222222?style=flat-square&logo=vercel&logoColor=white)

## プロジェクト

### [Stack Library](https://github.com/MEGUDOG1110/stack-library)

技術書を買う前に、同じ本を持っているか確認できる個人用の蔵書管理アプリです。書名・著者での検索、分野・タグでの絞り込み、ISBNからの書誌情報の補完を実装しています。

- Next.js App Router と microCMS で本棚・検索・書籍詳細を構成し、書籍の登録は GitHub ログインで所有者に限定
- Storybook でモバイル・デスクトップ表示や、検索結果が空の場合、書影を取得できなかった場合の表示を確認
- Vercel にデプロイし、スマートフォンのホーム画面からも起動できるよう PWA に対応

[アプリを開く](https://stack-library.vercel.app/) · [構成図と実装の詳細](https://github.com/MEGUDOG1110/stack-library#システム構成)

### [casual_apps](https://github.com/MEGUDOG1110/casual_apps)

ExcelからJSONへの変換ツールなど、小規模なWebアプリをまとめたリポジトリです。開発時はソースを分けて管理し、Vite+ でアプリごとに配布用の単一HTMLへまとめています。

[Excel → JSON 変換ツールのコード](https://github.com/MEGUDOG1110/casual_apps/tree/master/app/excelToJson)
