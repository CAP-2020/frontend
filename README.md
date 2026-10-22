# frontend

webpack の使い方を練習するためのリポジトリです。

## フォルダ構成

| パス | 内容 |
|---|---|
| `src/index.js` | webpack に渡す元の JavaScript |
| `dist/main.js` | webpack でまとめた（ビルドした）結果 |
| `index.html` | ビルド結果を読み込むページ |
| `webpack.config.js` | webpack の設定 |

## 使い方

```bash
npm install      # ライブラリをインストール（node_modules が作られる）
npm run dev      # 開発用にビルド
npm run build    # 本番用にビルド
npm run watch    # ファイルを保存するたびに自動でビルド
```

## メモ

- 練習テーマ：`npm run watch` で「オブジェクトの構成が無効」エラーが出た件の調査
