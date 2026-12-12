# 継歌 / KEIKA — official site

シンガーソングライター「継歌（けいか）」の公式サイト。GitHub Pages で無料公開しています。

- 公開URL: https://kankankanka0107-cyber.github.io/keita-music/
- 構成: `index.html` 1枚（CSSはファイル内に直書き、外部CDN・外部フォントなし）

## ライブ情報の更新

`index.html` の `<ul class="shows">` の中にある `<li class="show">` を編集します。

```html
<li class="show">
  <div class="date">2027.03.14<span class="dow">SUN</span></div>
  <div class="where">
    <p class="venue">会場名</p>
    <p class="city">横浜</p>
    <p class="status">OPEN 17:30 / START 18:00</p>
  </div>
</li>
```

- 日付: `YYYY.MM.DD` と曜日（`SAT` / `SUN` など）
- 会場名・街
- `status` には開場・開演・料金など、決まった情報を入れる（未定なら「詳細未定」）
- 追加は `<li class="show">` を1ブロックまるごとコピーして増やす
- 終わった公演はブロックごと削除

保存して `git push` すると、1分ほどで公開ページに反映されます。
