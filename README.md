# 継歌 公式サイト

シンガーソングライター継歌（けいか）の公式サイト。GitHub Pages で無料公開しています。

- 公開URL: https://kankankanka0107-cyber.github.io/keita-music/
- 構成: `index.html` 1枚（CSSはファイル内に直書き、外部CDN・外部フォントなし）
- 表記: サイト内はすべて日本語（英語表記は使わない）

## ライブ情報の更新

`index.html` の `<ul class="shows">` の中にある `<li class="show">` を編集します。

```html
<li class="show">
  <div class="date">2027.03.14<span class="dow">（日）</span></div>
  <div class="where">
    <p class="venue">会場名</p>
    <p class="city">横浜</p>
  </div>
</li>
```

- 日付: `YYYY.MM.DD` と曜日（`（土）` `（日）` など）
- 会場名・街
- 開場・開演・料金などが決まったら、`<p>` を1行追加して書く（例: `<p class="city">開場 17:30 / 開演 18:00</p>`）
- 追加は `<li class="show">` を1ブロックまるごとコピーして増やす
- 終わった公演はブロックごと削除

保存して `git push` すると、1分ほどで公開ページに反映されます。
