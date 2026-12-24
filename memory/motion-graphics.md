---
name: motion-graphics
description: コードで動画（モーショングラフィックス）を作る手順と罠 — 時刻だけから 1 フレームを描く関数にして Playwright で撮り、ffmpeg で並列にエンコードする。日本語の @fontsource は撮影前に全場面を描いて読み込ませる。音は numpy で合成できる。静止画の一覧だけでなく、値が切り替わる前後のコマを細かく並べて確かめる
type: reference
---

## 作り方（2026-12-24、tripwire の宣伝動画）
- 画面は「時刻 t（秒）→ SVG の文字列」という状態のない関数にする。どのフレームからでも描けるので、確認も並列化もしやすい。
- `page.evaluate(t => draw(t), t)` → `page.screenshot({ type: 'jpeg' })` を ffmpeg の `image2pipe` に流す。
  フレームを 4 分割し、4 ページで並列に書き出して `concat` でつなぐ。1920x1080・60fps・84 秒（5,040 フレーム）が 4 コアで約 2 分半だった。
- jpeg を渡すときは `scale=out_color_matrix=bt709:out_range=tv,format=yuv420p` と `-colorspace bt709` などのタグを付け、色の扱いを明示する。
- 日本語フォントは `@fontsource/<名前>` を npm で入れる。文字ごとの小分けファイルなので、使う文字を描くまで読み込まれない。
  撮影の前に全編を 0.5 秒刻みで描き、そのたびに `document.body.offsetHeight` を読んでレイアウトを確定させてから `document.fonts.ready` を待つ（ページごとに必要）。
- BGM と効果音は numpy だけで合成できる（scipy は環境に無かった）。弦の音は Karplus-Strong 法。

## 確かめ方
- 書き出した mp4 から `ffmpeg -vf "fps=1/2,scale=380:-1,tile=5x9"` で一覧を作って見る。
- 一覧だけでは一瞬のずれを見落とす。動きの山場は `-ss <秒>` と `fps=10` で細かく並べる
  （値が切り替わる直前の 0.1 秒だけ、古い数字が表示されていたのをこれで見つけた）。

## 内容
- 製品の動画に出すコードやログは、リポジトリの実装（`ToString()` の書式など）に合わせる。まだ実装されていない機能を、あるように見せない。
