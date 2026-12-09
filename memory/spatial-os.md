---
name: spatial-os
description: spatial-os（WebAssembly のアプリとコンポジタを WebGL2 / WebXR で動かす PoC）で作業するときの知見 — コンテナなしでのツールの入れ方、crate 名のハイフンと wasm のファイル名、コンポジタに画面と時刻を渡す frame-context、レイヤーを目からの距離で並べる方法、Playwright でスマホのタッチを再現する方法、状態表示を自動化が読んでいること、横スワイプで切り替えるときのアプリの並び、既存の失敗と整形のずれ
type: reference
---

## コンテナなしでビルドする（2026-12-08）
README はツールを `Containerfile` のコンテナで動かす前提だが、クラウドのセッションでは docker のデーモンが動いていない（`docker info` がクライアントしか出さない）。
ホストに直接入れれば `deno task build` / `check` / `test` と `cargo test --workspace` がすべて通った。
- Rust はリポジトリの `rust-toolchain.toml`（1.100.1、wasm32-unknown-unknown 付き）を rustup が最初の `cargo` で自動で入れる。
- Deno: `https://dl.deno.land/release/v2.9.8/deno-x86_64-unknown-linux-gnu.zip` を取って展開し、`~/.local/bin` に置く（`unzip` が無ければ Python の `zipfile`）。dl.deno.land からは直接取れた。
- wasm-tools: `cargo install --locked --root ~/.local wasm-tools@1.264.0`。数分かかるので、バックグラウンドで走らせて設計を進める。
- 以降のコマンドは `export PATH=$HOME/.local/bin:$PATH` を付けて動かす。

## 構成の要点
- コンポジタは `compositor-component` world で、`frame` を 1 フレームに 1 回呼ばれるだけ。入力は光線（ray）だけなので、平らな画面のピクセルや時刻は自分では分からない。
  2026-12-08 に spatial-os#7 で `frame-context`（単調増加の時刻 ms と、デスクトップのときの `screen`）を足した（2026-12-09 に main へマージ済み）。XR では `screen` は無い。
- アプリを閉じるのはホスト（`terminate`）。コンポジタからは spatial-os#7 以降、`frame-result.dismissals` で頼む（ホストが ID を検証し、持ち主を次のフレームの頭で止める）。
- 新しいコンポジタは別 crate にして `scripts/build.ts` の `COMPONENTS` と `web/main.ts` の `COMPOSITORS` に足す。`?compositor=<名前>` は `compositor-<名前>` を選ぶ。
- **crate 名にハイフンがあると、wasm のファイル名はアンダースコアになる**（`compositor-mobile` → `compositor_mobile.wasm`。`build.ts` は対応済み）。

## 平らな画面のレイヤーを、目からの距離で前後に並べる
レンダラは四角形を深度テスト付きで描き、デコレーション（単色の板）は常に四角形のあとに描く。同じ平面に重ねると Z ファイティングになるし、描く順番では前後を決められない。
画面のピクセル矩形 `r` を、目 `E` から画面上の点 `P` への線上の `E + k(P - E)` に置き、大きさも `k` 倍にすると、目から見て覆うピクセルは `k` によらず同じになる。
だから `k` を前面ほど小さくすれば、深度テストがそのまま重なり順になる（デスクトップでは前面 0.4 から 1.01 倍ずつ）。体積のあるもの（ボリューム）は、見かけの大きさから `k` が決まるので、その前後の厚みぶんを空けて他のレイヤーを並べる。
ただし XR のように目が動く場合は層が分かれて見えるので、`k` の幅を小さく（0.97 から 1.002 倍ずつ）する。

## Playwright でスマホのタッチを再現する
- `devices['iPhone 13']` で開くと `matchMedia("(pointer: coarse)")` が true になり、`screen.width` も 390 になる。ページの見える範囲は 390×664 だった（ブラウザの UI のぶん縦が短い）。
- タップは `page.touchscreen.tap` でもよいが、スワイプは CDP の `Input.dispatchTouchEvent`（`touchStart` → `touchMove` を数十回 → `touchEnd`、`touchEnd` の `touchPoints` は空配列）で送る。間に `waitForTimeout` を挟むと速度も再現できる（弾く・ゆっくり持ち上げる、を区別するジェスチャの確認に要る）。
- canvas に `touch-action: none` があれば、ブラウザのスクロールやズームに取られない。
- WebGL のスクリーンショットでは `GPU stall due to ReadPixels` の警告がコンソールに出るが、無害。

## ページの状態表示（`#status`）は自動化が読んでいる
`.claude/skills/verify-spatial-os/scripts/drive.ts`（`doctor.ps1` もこれ経由）は、`#status` の文字が `ready` になるのを読み込み完了の合図にしている。
表示を消したいときは文字を変えずに `hidden` で隠す（spatial-os#7 では "ready" だけを隠し、一時的なメッセージは数秒で "ready" に戻した）。

## 横スワイプでのアプリ切り替えは、続けて切り替える間は並びを固定する
「最近使った順」の一覧で隣のアプリへ切り替えるとき、切り替えるたびに開いたアプリを先頭へ移すと、次のスワイプで直前のアプリへ戻り、2 つの間を行き来するだけになる（オーナーから指摘された）。
続けて切り替えている間は並びを変えず、その位置から 1 つずつ進む。並びの更新は、そのアプリに触れたとき・数秒止まったとき・スイッチャーやホームへ出たときにだけ行う。

## 既存の失敗と整形のずれ（2026-12-08 時点の main）
- `cargo test -p compositor --features vertical` は main でも 2 件失敗する（`capture_routes_move_and_up_outside_bounds` と volume のテスト）。CI は features なしで回すので出ない。自分の変更のせいと誤解しない。
- `deno fmt --check` は main でも `host/runtime/host.ts`・`tests/host.test.ts`・`host/hardware/math.ts`・`tests/math.test.ts` で失敗する。ファイル全体に `deno fmt` をかけると無関係な差分が混ざるので、自分の変更行だけを直す。
- `host/hardware/desktop.ts` は DOM の型を使うので、`deno test` のテストから import すると型検査で落ちる。テストで使いたい純粋な関数は `math.ts` に置く。
