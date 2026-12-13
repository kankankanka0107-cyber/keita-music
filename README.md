# 継歌 公式サイト

シンガーソングライター継歌（けいか）の公式サイト。GitHub Pages で無料公開しています。

- 公開URL: https://kankankanka0107-cyber.github.io/keita-music/
- 構成: `index.html` 1枚（CSS・JavaScriptはファイル内に直書き、外部CDN・外部フォントなし）
- 画像: `profile.jpg`（最上部のメインビジュアル＝「教科書ロックンロール」手書き歌詞ノート）
- 表記: 見出し「New Release」とリンク名（TuneCore、LINEオープンチャット「継歌がいるとこ」）以外の画面の文言は日本語

## レイアウト

- PC: 左サイドメニュー（トップ／ライブ情報／New Release／リンク）＋右メインの2カラム
- スマートフォン: 上部にメニュー、その下にメインが縦に並ぶ
- 見出しはすべて枠線で囲んだ中央揃え

## ライブ情報の更新

`index.html` の `<section id="live">` の中を編集します。

```html
<button class="live-btn" type="button" aria-expanded="false" aria-controls="show-20270314">
  <span class="live-date">2027.03.14<span class="dow">（日）</span></span>
  <span class="live-venue">会場名</span>
  <span class="cue"><span class="cue-label">詳細</span><span class="cue-mark" aria-hidden="true"></span></span>
</button>

<div class="detail" id="show-20270314" hidden>
  <div class="detail-inner">
    <p class="d-title">2027年3/14（日）「公演名」</p>
    <p class="d-note">補足の一文</p>
    <ul class="d-specs">
      <li>・会場：会場名</li>
      <li>・OP/ST 17:10/17:30</li>
      <li>・入場料：¥1.600＋1dr¥600</li>
    </ul>
    <p class="d-label">（出演順）</p>
    <ol class="acts">
      <li><span class="act-name">継歌（けいた）</span><span class="act-time">（17:30-18:00）</span></li>
    </ol>
  </div>
</div>
```

- 日付: `YYYY.MM.DD` と曜日（`（土）` `（日）` など）
- `aria-controls` と `id` は同じ公演でそろえる（開閉の対象を結びつけるため）
- 詳細が不要な公演は `<button>` と `<span class="cue">` を外し、`<div class="live-card">` の枠だけ残す
- 増やすときは `<button>`＋`<div class="detail">` を1組まるごとコピー
- 終わった公演は1組まるごと削除

## New Release の更新

`<section id="release">` の `.release-date` と `.release-title` を書き換えます。

## リンク欄の更新

`<section id="links">` の `.links` の中に `<a>` を足します。外部サイトは `target="_blank"` と `rel="noopener noreferrer"` を付け、続けて足すときは前の行との境目が自動で線になるため `.links a + a` の指定に任せます。

```html
<a href="https://example.com/" target="_blank" rel="noopener noreferrer">
  <span>表示名</span><span class="link-mark" aria-hidden="true">↗</span>
</a>
```

保存して `git push` すると、1分ほどで公開ページに反映されます。
