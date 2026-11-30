# Fruit Fusion 3D 紹介ページ

Roblox ゲーム「Fruit Fusion 3D」の紹介ページ（GitHub Pages）です。

- 公開URL: https://kazumasaiwazaki.github.io/fruit-fusion-3d/
- ゲーム: https://www.roblox.com/games/120549661967902

## 構成

```
index.html
assets/css/style.css
assets/images/   hero.png, ss1〜3.png, ogp.png (1200x630), icon.png
```

## イベントの告知

ページ上部の告知は、`index.html` の末尾の `<script>` にある `EVENTS` から、見ている時刻に合わせて出し分けています。

- 開催中のイベントがあればそれを「開催中」で、無ければ次に始まるイベントを「まもなく開催」で出す
- 終わったイベントは表示されない（配列に残しておいてよい）。先のイベントも無ければ、告知のセクションごと出さない
- 日程・限定アイテム・報酬は、ゲーム本体（`roblox-fruit-fusion-3d`）の `src/shared/Config/SeasonConfig.luau` と `ShopConfig.luau` の表示名を写したもの。ゲーム側を変えたらここも直す

## 公開

`main` ブランチの `/ (root)` を GitHub Pages で公開しています。`main` に push すると 1〜2 分で反映されます。
