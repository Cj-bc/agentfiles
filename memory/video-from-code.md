---
name: video-from-code
description: HTML と Playwright でコマ送りに描いて ffmpeg で動画にする手順と罠 — 時刻だけから描く render(t)、日本語の fontsource は使う文字を先に読み込む、数字で始まる語を含むフォント名は SVG の属性でも引用符が要る、visibility:visible は隠した親の中でも見える、bt709 の指定、音と絵の時刻は 1 つの JSON で共有して完成したファイルで測る。ロゴを SVG の塗りパスで作るときの確かめ方、残った常駐プロセスがポートをふさぐ罠
type: reference
---

2026-12-24 に、クラウドセッションで 48 秒の紹介動画（1080p60、音あり）を作って確かめた（Chromium 159、Playwright 1.63、ffmpeg 6.1.1、4 コア）。
ffmpeg、ImageMagick の `montage`、numpy、Playwright は環境に入っていて、`@fontsource/*` は npm から取れた。Playwright の読み込み方は [cloud-session.md](cloud-session.md) を参照（`import` では見つからず、`createRequire` を使う）。

## 絵：時刻だけから描く
- ページに `render(t)` を置き、`t` だけから全要素の状態を決める。前のコマの状態を持たなければ、並列に描けて、直した区間だけ描き直せる。
- Playwright でコマごとに `page.evaluate` → `page.screenshot` して PNG にする。1 つのブラウザに 4 ページを並べて毎秒 25 コマほど（平らな絵の場合。1 ページだけだと 13 コマほど）。
  ブラウザを 4 つに分けると 2 割弱速い（30 コマほど）。2880 コマで約 2 分なので、背景で走らせる。
- 全コマを描く前に、場面ごとの静止画を数枚ずつ ImageMagick の `montage` で 1 枚に並べて見る。動きは、切り替わりの前後を 3〜5 コマおきに並べると分かる。
  字幕の入れ替わりの重なり、途中で一瞬止まる動き、行き過ぎるばねは、これで見つかった。
- ページのエラーで即座に終わるようにする（`page.on("pageerror", ...)` で `process.exit(1)`）。しないと、構文エラーでも `waitForFunction` の時間切れまで待つ。
  スクリプトのファイルがない（404）ときは `pageerror` が出ないので、`page.on("response", ...)` で 400 以上も見る。

## フォントと CSS の罠
- `@fontsource/*` の日本語は多数のファイルに分かれ、使われた文字の分だけ読み込まれる。幅や位置を測る前に、出てくる文字を全部渡して `document.fonts.load('700 20px "IBM Plex Sans JP"', 文字)` を太さごとに待つ。
  `page.screenshot` は自分でフォントを待つが、`offsetWidth` などは読み込み前の別のフォントの値を返す。
  名前を間違えてもエラーにならず空の配列が返るので、結果の長さを確かめる。
- `M PLUS Rounded 1c` のように数字で始まる語を含む名前は、SVG の `font-family` 属性でも引用符が要る（`font-family="'M PLUS Rounded 1c'"`）。ないと黙って別のフォントになる。
- `visibility: visible` の子は、`hidden` の親の中でも見える。出し入れは `"visible"` でなく `""`（継承）に戻す。
- `inset: auto` を `left` / `top` より後に書くと、それらが消える。

## 音
- numpy だけで合成して `wave` で書ける。日本語の読み上げの手段は見当たらなかった（espeak、open_jtalk はなく、ffmpeg の `flite` フィルターは英語なら話すが、日本語を渡すとエラーも出さず空の音になる）ので、字幕で伝える作りにした。
- 時刻は 1 つの JSON に置き、絵の JS と音の Python の両方で読む。
- 自分の耳では確かめられないので、測る。完成した mp4 から音を取り出し、合図の時刻の前後で音量の立ち上がりを調べる。
  音量は `ffmpeg -hide_banner -nostats -i out.mp4 -vn -af ebur128=peak=true:framelog=quiet -f null -` で出る（`framelog=quiet` がないと 0.1 秒ごとに 1 行、`-v error` を付けると何も出ない）。

## ffmpeg
RGB の PNG から H.264 にするときは、変換とタグの両方で bt709 を指定する。タグだけだとデータそのものが違う色になり、変換だけだと色が再生するアプリの推測しだいになる：
`-vf "scale=out_color_matrix=bt709:out_range=tv,format=yuv420p" -colorspace bt709 -color_primaries bt709 -color_trc bt709 -color_range tv -movflags +faststart`
できたら 1 コマ抜いて（`-vf "scale=in_color_matrix=bt709:in_range=tv,format=rgb24"`）、元の PNG と画素を比べる。
比べるのは、彩度のある平らな面にする。灰色に近い色では誤りが出ず、輪郭は正しくても大きくずれる。
面の中央値で比べる（1 画素だけだと、正しくても 10 以上ずれることがある）。正しければ各色の差は 3 以下だった（タグだけだと、緑の面で R が 4、G が 7 ずれた）。

## ロゴ
- 案は、いくつも並べて 16px まで縮めた一覧で比べる。角丸と円で切り抜いた形、1 色、暗い地も同じ一覧に入れる。
- 線（stroke）やマスクでなく塗りのパスで書き出すと、ほかの道具に渡しやすい。形はコードの 1 か所に置き、動画からも同じものを読む。

## 常駐プロセスを持つ CLI の出力を採る
画面に載せる端末の表示は、想像で書かず、CLI をビルドして実際に出力させたものに合わせる。
採取のスクリプトを `timeout` などで途中で止めると、CLI が起動した常駐プロセスが残ってポートをふさぎ、次の実行が「起動できない」と出たあと止まったままになった。
やり直す前に、自分が起動したものを止めたか確かめ、出力はファイルに書いて、止まっても途中まで読めるようにする。
