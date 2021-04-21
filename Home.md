Next.js を利用したアプリケーション開発を行う際の個人的なボイラープレートです。

## 基本的な構成
- Next.js
- TypeScript
- CSS Modules
- Jest / Testing Library React on TS Node
- Storybook

## ディレクトリ構成
基本的に Next.js の構成を踏襲します。

## React エコシステム
特に状態管理のライブラリの指定をしていません。  
開発するアプリケーションに適しているものを導入してください。

### ステートマネジメント
- ContextAPI
- Redux + α
- MobX
- Recoil
- ...and more

### APIレスポンスのキャッシュ
- swr
- react-query

## CI / CD
CI / CD に同様に開発体制に適したものを導入してください。