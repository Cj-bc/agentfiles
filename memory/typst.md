---
name: typst
description: Typst の罠 — str() は負の数に U+2212 を使う（SVG などに渡すと壊れる）、コードブロックで行をまたぐ式は括弧で囲む、place は縦の位置を指定しないと流れの位置に置かれる、calc.round は float を返す、show の関数で it を返し忘れると要素が黙って消える。image(bytes(svg)) で描画、Nix のビルドでは @preview を使えない、クラウドでは GitHub のリリースから typst を入れる、QR コードは zxing-cpp で読み取りテスト、入稿用のアウトライン化は Ghostscript の -dNoOutputFonts
type: reference
---

言語の挙動は Typst 0.15.1 で確認した（2026-12）。

## str() は負の数に U+2212（−）を使う
`str(-0.5)` は `"−0.5"`（ハイフンではなくマイナス記号）になる。整数も同じ（`str(-3)` は `"−3"`）。SVG の path や viewBox に入れると、usvg がそこから先を読めず、黙って一部だけが描かれる（エラーにはならない）。
数値を文字列にして外部の書式に渡すときは `.replace("\u{2212}", "-")` を通す。

## コードブロックの中で行をまたぐ式
`{ ... }` の中では改行が文の区切りになる。行頭に `+` を置くと「単項の + を文字列に使えない」、行末に `+` を置くと「expected expression」になる。
長い式は `( ... )` で囲めば、行頭・行末どちらに演算子を置いても続けて読まれる。

## place の位置
`place(dx: .., dy: .., body)` は縦の位置合わせを書かないと、直前の要素の下（流れの今の位置）が基準になる。
`box` の中で画像の上に重ねたいときは `place(top + left, dx: .., dy: .., body)` と書く。

## show の関数が何も返さないと要素ごと消える
`show heading: it => { show "語": ... }` のように、中に `show` や `set` だけを書いて `it` を返し忘れると、その要素が丸ごと出力から消える。エラーも警告も出ない。最後に `it` を置く。
テーマの show を変えたら、コンパイルが通ることだけでなく、画像にして見出しなどが残っているか見る。

## 数値
- `calc.round(x)` は float を返す。`calc.even` などの int を取る関数に渡すときは `int(...)` で変換する。
- 割り算の商は `calc.quo(a, b)`、ビット演算は `a.bit-and(b)` / `bit-or` / `bit-xor` / `bit-lshift` / `bit-rshift`。
- クロージャは外の変数を書き換えられない。配列を何度も更新する処理は、配列を引数で受けて新しい配列を返す関数にする。

## SVG を描く
SVG の文字列を作って `image(bytes(svg), format: "svg", width: .., height: ..)` で置ける。PDF でもベクターのまま。
細かい四角をたくさん並べる図は、1 つの `<path>` にまとめると継ぎ目に隙間が出ず、要素数も少なくて速い。
色は `color.to-hex()` で `#rrggbb` にできる（`luma` でも使える）。

## クラウドセッションで typst を使う
環境に typst がなくても、GitHub のリリースから入れられる:
`curl -sSLf -o t.tar.xz https://github.com/typst/typst/releases/latest/download/typst-x86_64-unknown-linux-musl.tar.xz && tar xf t.tar.xz && cp */typst /usr/local/bin/`
`typst compile` に渡すファイルは `--root` の下に置く（scratchpad のファイルを `--root <repo>` で渡すと「source file must be contained in project root」）。
`--ppi 200` を付けて出力名に `{p}` を入れると、ページごとの PNG になる。`--pages 13-14` で一部のページだけ出せる。

## Nix でビルドするリポジトリでは @preview を使えない
Nix のサンドボックスからはパッケージを取得できない。QR コードなどは自前で書く（miatto-log の `packages/qrcode` は Typst だけのエンコーダ）。

## QR コードの読み取りテスト
`pip install zxing-cpp pillow` で入る。描いた PNG を `zxingcpp.read_barcodes(Image.open(png))` で読み、`.text` を元のデータと比べる。
誤り訂正の全レベル・マスク 0〜7・型番 10 以上（文字数のビット数が変わる）・40・マルチバイト文字を入れておくと、エンコーダの誤りが出る。
モジュールが 2px を切ると、正しい QR コードでも読み取れなくなる（本の 48pt の QR コードは 150ppi なら読めて 100ppi では読めなかった）。

## 入稿用に文字をアウトライン化する
Typst 0.15.1 の `typst compile` で作った PDF は、Ghostscript（10.08.0 で確認）で後から変換できる:
`gs -q -dSAFER -dBATCH -dNOPAUSE -sDEVICE=pdfwrite -dNoOutputFonts -dCompatibilityLevel=1.7 -dAutoRotatePages=/None -sColorConversionStrategy=LeaveColorUnchanged -sOutputFile=out.pdf in.pdf`
画像があるときは、縮小と再圧縮を止める `-dDownsample{Color,Gray,Mono}Images=false`、`-dAutoFilter{Color,Gray}Images=false`、`-d{Color,Gray}ImageFilter=/FlateEncode` も付ける（波括弧は略記。実際は1つずつ書く）。
TrimBox・BleedBox は残る。32 ページの本で 2.4MB が 10MB になった。
確認は `pdffonts out.pdf` が見出しの2行だけになることと、変換前後を `pdftocairo -png` で画像にして比べること。
文字の縁のにじみは変わるので画素は完全には一致しない。文字の欠けや位置のずれがないかを見る。
検索やコピーはできなくなるので、入稿専用にして、閲覧用には元の PDF を残す。
gs がなければ `nix build nixpkgs#ghostscript` で入る。
