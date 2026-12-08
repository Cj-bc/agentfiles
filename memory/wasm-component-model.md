---
name: wasm-component-model
description: WebAssembly コンポーネントモデル（WIT、wit-bindgen、jco transpile）の罠 — jco はゲストからの list<f32>/list<u32>/list<u8> を型付き配列で渡し、ゲストへは Array か同じ型の型付き配列を受け取る（違う型の型付き配列は黙って壊れる）、Rust + wit-bindgen では使わない import は消える、ワールドに export を足すと既存コンポーネントが壊れるので include した別ワールドにする、Rust で同名の Guest トレイトは別名で
type: reference
---

## jco は数値のリストを型付き配列で渡す（jco-transpile 0.25.0、2026-12）
ゲストからホストへの `list<f32>` / `list<u32>` / `list<u8>` は、`new Float32Array(memory.buffer, ptr, len).slice()` のように
**型付き配列のコピー**で届く（`Array` ではない）。ホスト側の検証は `instanceof Float32Array` などで書いてよい。
確かめるには、生成された JS を `grep -n "new Float32Array("` で探す。

ホストからゲストへ渡すときは、生成コードが 2 通りに分かれる（`realloc` の直後にある）:
- `Array.isArray(val)` なら、要素を 1 つずつ検証して `DataView` で書き込む。普通の配列でも正しく渡る。
- それ以外は `new Uint8Array(val.buffer || val, val.byteOffset, len * 要素のバイト数)` で、**バイト列をそのままコピーする**。
  そのため、要素の型が違う型付き配列（`list<f32>` に `Float64Array` など）を渡すと、エラーにならずに壊れた値が入る。
  ホストで値を作るときは、WIT と同じ型の型付き配列にするか、普通の配列にする。

## Rust + wit-bindgen では、使わない import はコンポーネントに残らない
Rust + wit-bindgen のゲストを `wasm-tools component new` した場合、ワールドが `include app` などで宣言している import でも、一度も呼ばなければ結果に入らなかった（2026-12。未使用の `surfaces` が消え、`volumes` だけが残った）。
リンカーが使われない import を落とすため。ほかのツールチェーン（componentize-js など）では、宣言した import がすべて残るかもしれない。
ホストが import を許可リストで検査するなら、WIT の宣言ではなく、`wasm-tools component wit <file>` で実際の import を見て判定する。

## ワールドへの export の追加は既存コンポーネントを壊す
wit-bindgen はワールドのすべての export の実装を要求する。既存のワールドに export を足すと、そのワールドの全コンポーネントがビルドできなくなる。
新しい機能は、`world volume-app { include app; import volumes; export volume-application; }` のように**元のワールドを include した別ワールド**にする。
ホスト側では、新しい export を省略可能（`volumeApplication?: {...}`）として扱う。

## Rust：同名の Guest トレイトは別名で
export する interface が 2 つ以上あると、どちらにも `Guest` トレイトがある。
`use exports::pkg::ns::application::Guest as Application;` のように別名を付けて、同じ構造体に両方を実装する。
