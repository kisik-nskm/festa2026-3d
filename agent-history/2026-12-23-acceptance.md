# 2026-12-23 受け入れ

Issue「festa2026 の受け入れと GitHub Pages での公開」の作業記録。

## 利用者が決めたこと

- 写し元のリポジトリはそのまま残し、写しをこのリポジトリに入れて GitHub Pages で公開する。以後は別々に管理し、明示の作業をしない限り互いの変更を入れない。
- リポジトリ名は `festa2026-3d`。
- 写し元の公開ページは、フォルダの URL を開くと意図して 404 にしてある。このリポジトリの公開ページは、フォルダの URL だけで会場が開くようにする。
- 写した後の開発は Claude で行う。

## 入れたもの

写し元のコミット `ff05347` の 13 ファイル。写した直後に、13 ファイルすべての git のハッシュが写し元と一致した。中身は 1 つも変えていない。

履歴は引き継いでいない。写し元の古いコミットに、今の版では使っていない画像が埋め込まれているため。

## 加えたもの

- `.github/workflows/pages.yml`：`js/festa.bundle.js` が元の JavaScript と一致するかを調べて公開する。公開するときに `festa2026_3d.html` を `index.html` の名前でも出す。リポジトリには `index.html` を入れない。同じ中身のファイルを 2 つ持つと、片方だけ直す誤りが起きるため。
- `README.md`、`CLAUDE.md`、`ASSET_SOURCES.md`、`AGENT_HISTORY.md`、`.gitignore`。`ASSET_SOURCES.md` は、写し元の手元の資料から、公開してよい内容だけを書いた。

## push の前に確かめたこと（この PC）

- `js/main.js` から esbuild 0.25.12 で作ったものが、`js/festa.bundle.js` と一致した。
- `vendor/three/` の 3 ファイルが、Three.js 0.186.1 の公式配布と一致した。
- 公開と同じ形のフォルダを `http://127.0.0.1:5188/festa2026-3d/` で開いて確かめたこと：
  - フォルダの URL だけで会場が開き、`festa2026_3d.html` まで付けた URL でも開いた。
  - 「校庭から歩きはじめる」、ブース検索、オウカ珈琲の詳細と URL、会場マップとブース番号入り配置図、自動ツアーの開始が動いた。
  - コンソールにエラーなし。
- GitHub Actions と同じ手順を一時領域の写しで実行し、`js/festa.bundle.js` の検査が通ることと、`js/tour.js` だけを変えると止まることを確かめた。

## 公開と確認（2026-12-23）

- Issue は `#1`。リポジトリの `delete_branch_on_merge` を `true` にし、GitHub Pages の公開方法を GitHub Actions にした。
- 最初のコミット `ac9a979007cc26197e905df71f2e7727c9046441` を `main` へ push した。GitHub Actions の実行 `51258908107` で、`js/festa.bundle.js` の検査と公開が成功した。
- 公開された 13 ファイルとフォルダの URL の中身が、コミットしたファイルと SHA-256 で一致した。`README.md`、`CLAUDE.md`、`agent-history/` は公開ページに出ていない（404）。
- 公開ページをパソコンのブラウザーで開いて確かめたこと：
  - https://kisik-nskm.github.io/festa2026-3d/ と https://kisik-nskm.github.io/festa2026-3d/festa2026_3d.html の両方で会場が開いた。
  - `W` キーでの移動、「歩いて案内」、「コーヒー」でのブース検索、オウカ珈琲の詳細と URL、会場マップ、ブース番号入り配置図が動いた。
  - 自動ツアーが、12 の区間を順に進んで最初の区間に戻った。途中のトゥクトゥクから後は、画面が毎回の描画で呼ぶ処理を続けて呼び、早送りで確かめた。
  - コンソールにエラーなし。

- スマートフォンの実機で、利用者が公開ページを確かめた。
- 同じ PC で、ほかの Claude のアカウントから確かめたこと：`CLAUDE.md` と作業記録の内容を説明できた。`js/main.js` から作ったものが `js/festa.bundle.js` と一致した。`kisik-nskm` の認証で、Issue `#1` とリポジトリへの権限を読み取り、`git fetch` ができた。ブランチの push と pull request の作成ができた。
