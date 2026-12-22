# make15（計算カードゲーム）

## 公開
- 公開URL: https://make15.jp/ （`CNAME` = make15.jp、HTTPS強制）
- 公開方法: GitHub Pages（ブランチ配信、`main` ブランチのルート `/`）。GitHub Actions は未使用
- 作業ブランチ（既定）: `claude/build-make15-game-7XiO7`
- 反映手順: 作業ブランチにコミット・push → 同じコミットを `main` に cherry-pick して push（`main` に入って初めて本番反映）
- `CLAUDE.md` は `main` に入れない（公開サイトで読めてしまうため）。CLAUDE.md の変更は別コミットにする

## 構成（静的サイト・ビルド不要）
- `index.html`: ゲーム本体（LP兼用）
- `tips/index.html`: 15の作り方・コツ（例題・練習問題）
- `about/index.html`: 説明ページ
- `js/`: `main.js` / `game.js` / `deck.js` / `ui.js`
- `css/style.css`
- `sw.js` + `manifest.json`: PWA（オフライン対応）
- `robots.txt` / `sitemap.xml`

## 注意点
- CSS/JS は `?v=` 付きで読み込み。変更したら `index.html` 等の `?v=` を上げる
- `sw.js` の `CACHE` 名（例 `make15-v2`）は、キャッシュ対象を変えたら上げる
- モード: 通常 / タイムアタック（3分）/ かんたんモード（1〜9のカード、九九の範囲）
