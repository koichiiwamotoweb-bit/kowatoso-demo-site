# 有限会社弘和塗装 デモサイト

営業DMで提示するための、1ページ完結型の静的デモサイトです。公式サイトではありません。`index.html` は `noindex,nofollow,noarchive` を設定しています。

## 確認済み情報

- 事業者名: 有限会社弘和塗装
- 業種: 建築塗装・防水
- 所在地: 和歌山県田辺市上の山2丁目11-47
- 電話: 0739-24-6959
- Instagram: `@kowatoso`
- Googleマップ: 事業者検索リンクを使用

施工写真は使用していません。`assets/images/` の4点は、このデモ専用に生成した参考イメージです。

## 編集箇所

- 文言・会社情報: `index.html`
- 色・レイアウト・スマホ表示: `styles.css`
- メニューとスクロール表示: `script.js`
- 画像: `assets/images/`

公開前に、対応エリア、具体的な工事項目、営業時間、施工事例、保証内容は事業者確認のうえ差し替えてください。

## ローカル確認

静的HTMLのため、任意のローカルサーバーで確認できます。

```bash
python3 -m http.server 4173
```

`http://localhost:4173` を開きます。

## Cloudflare Pages

1. GitHubリポジトリをCloudflare Pagesに接続します。
2. Framework preset は `None` を選択します。
3. Build command は空欄にします。
4. Build output directory は `.`（リポジトリ直下）を指定します。
5. Deploy を実行します。

静的ファイルのみで動作し、ビルドは不要です。
