# つながりフェスタ＠にしかま 2026　3D会場さんぽ

2026 年 11 月 23 日の「つながりフェスタ＠にしかま 2026」の会場を、ブラウザーの中で歩いて見られるサイトです。

**公開ページ：** https://kisik-nskm.github.io/festa2026-3d/

11 月 20 日の Ver.12 案をもとにした 3D イメージです。建物、人物、商品の見た目は再現上の演出で、実測したものではありません。

## 会場の見方

- 「校庭から歩きはじめる」「正門から入る」「西ヶ谷門から入る」のどれかを押すと、会場に入ります。
- パソコンでは `W` `A` `S` `D` か矢印キーで移動し、画面をドラッグして見回します。スマートフォンでは、左下の丸いパッドで移動します。
- 「ブース」で、団体名、食べもの、体験から探せます。選ぶと内容が出て、「歩いて案内」か「この場所へ移動」でそのブースへ行けます。
- 「ツアー」を押すと、会場を自動で回ります。「全体」を押すと、上空から見られます。
- 「会場マップ」を拡大し、「ブース番号入り配置図を見る」を押すと、配置図が出ます。

## パソコンで開く

[Python](https://www.python.org/) が入っていれば、このリポジトリのフォルダで次を実行し、http://127.0.0.1:8766/festa2026_3d.html を開きます。

```powershell
python -m http.server 8766 --bind 127.0.0.1
```

## 変更するとき

画面が読み込むプログラムは `js/festa.bundle.js` です。`js/` のほかのファイルを変えたら、[Node.js](https://nodejs.org/) の入ったパソコンで次を実行し、`js/festa.bundle.js` を作り直します。

```powershell
npm exec --yes --package=esbuild@0.25.12 -- esbuild js/main.js --bundle --format=iife --platform=browser --target=es2020 --minify --charset=utf8 --outfile=js/festa.bundle.js
```

`js/festa.bundle.js` を変えたら `festa2026_3d.html` の `festa.bundle.js?v=` の値を、`assets/venue-map.svg` を変えたら `js/app.js` の `venue-map.svg?v=` の値を変えます。閲覧者のブラウザーに残った前のファイルが使われないようにするためです。

提供を受けた写真、PDF、会場の原図は、このリポジトリに入れないでください。

## 公開の仕組み

`main` に push すると、GitHub Actions（`.github/workflows/pages.yml`）が、`js/festa.bundle.js` が `js/` のほかのファイルから作ったものと一致するかを調べて、GitHub Pages に公開します。結果は [Actions](https://github.com/kisik-nskm/festa2026-3d/actions) で確かめられます。一致しないときは公開されず、公開ページは前のままです。

公開するときに `festa2026_3d.html` を `index.html` の名前でも出すので、次のどちらの URL でも同じ画面が開きます。

- https://kisik-nskm.github.io/festa2026-3d/
- https://kisik-nskm.github.io/festa2026-3d/festa2026_3d.html

## ファイル

| 場所 | 内容 |
|---|---|
| `festa2026_3d.html` | 画面、出展者の名前・紹介文・URL、埋め込みの画像 |
| `js/world.js` | 会場、ブース、人物 |
| `js/scenery.js` | 会場のまわりの地形、樹木、建物 |
| `js/app.js` | ブース検索、詳細、会場マップ、設定などの画面の動き |
| `js/navigation.js` | 「歩いて案内」の経路の計算 |
| `js/tour.js` | 自動ツアーの順路 |
| `js/renderer.js` | 3D の表示 |
| `js/main.js` | `js/` のほかのファイルの読み込み |
| `js/festa.bundle.js` | `js/` のほかのファイルと Three.js を 1 つにまとめたもの |
| `assets/venue-map.svg` | ブース番号入り配置図 |
| `vendor/three/` | Three.js |
| `ASSET_SOURCES.md` | 素材の出典 |
| `agent-history/`、`AGENT_HISTORY.md` | 変更の理由と決定の記録 |

## 元のリポジトリとの関係

このリポジトリは、別のリポジトリで作ったものを 2026-12-23 に写して始めたものです。以後は別々に管理し、互いの変更を自動で取り込むことはありません。
