Next.js を利用したアプリケーション開発を行う際の個人的なボイラープレートです。

## 基本的な構成
- [Next.js](https://nextjs.org/)
- [TypeScript](https://www.typescriptlang.org/)
- [CSS Modules](https://github.com/css-modules/css-modules)
- [Jest](https://jestjs.io/) on TS Node
  - [Testing Library React](https://testing-library.com/docs/react-testing-library/intro/)
- [Storybook](https://storybook.js.org/)

## ディレクトリ構成
基本的に Next.js の構成を踏襲します。

## コンポーネント構成
Atomic Design に影響を受けていますが、一部（Organismsは省いています。）

### Atoms / Molecules
ステートを持たない Functional なコンポーネント。  
Molecules は複数の Atoms を内包するコンポーネントになります。
複数の画面で利用される想定のため、基本的にメモ化する。

### Templates
ステートを持っても良いコンポーネント。  

### Layouts
レイアウトの責務のみを担っているコンポーネント。

## テスト指針
- Atoms / Molecules の UIテスト
- Atoms / Molecules のスナップショットテスト

## React エコシステム
特に状態管理のライブラリの指定をしていません。  
開発するアプリケーションに適しているものを導入してください。

### ステートマネジメント
- [ContextAPI](https://reactjs.org/docs/context.html)
- [Redux](https://redux.js.org/) + α
- [Recoil](https://recoiljs.org/)
- ...and more

### APIレスポンスのキャッシュ
- [swr](https://github.com/vercel/swr)
- [react-query](https://github.com/tannerlinsley/react-query)
- [use-http](https://github.com/ava/use-http)

### APIクライアント生成、型定義
- [openapi-generator](https://github.com/OpenAPITools/openapi-generator)
- [aspida](https://github.com/aspida/aspida)
- [typed-rest-client](https://github.com/Microsoft/typed-rest-client)
- [tRPC](https://trpc.io/)

### API モック
- [prism](https://github.com/stoplightio/prism)
- [Mock Service Worker](https://mswjs.io/)

## CI / CD
CI / CD に同様に開発体制に適したものを導入してください。