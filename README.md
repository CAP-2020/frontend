# frontend

webpack の使い方を練習するためのリポジトリです。

## フォルダ構成

| パス | 内容 |
|---|---|
| `src/index.js` | webpack に渡す元の JavaScript |
| `src/style.scss` | 元のスタイル（Sass） |
| `dist/` | webpack でまとめた（ビルドした）結果 |
| `index.html` | ビルド結果を読み込むページ |
| `webpack.config.js` | webpack の設定 |
| `.babelrc` | Babel の設定 |

## 使っているもの

- webpack / webpack-cli
- Babel（新しい JavaScript を古いブラウザ向けに変換）
- css-loader / style-loader / sass-loader（CSS・Sass の読み込み）
- mini-css-extract-plugin / css-minimizer-webpack-plugin（CSS を別ファイルに出して圧縮）

## 使い方

```bash
npm install      # ライブラリをインストール（node_modules が作られる）
npm run dev      # 開発用にビルド
npm run build    # 本番用にビルド
npm run watch    # ファイルを保存するたびに自動でビルド
```

## メモ

- 最初の練習テーマ：`npm run watch` で「オブジェクトの構成が無効」エラーが出た件の調査
