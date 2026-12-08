---
name: wasm-component-model
description: WebAssembly コンポーネント（jco で JS に変換したもの）をブラウザで動かすときの知見 — jco-transpile 0.25 は Node 専用でブラウザでは変換できない、コンパイル済みの core module はページ内で使い回す（Cloudflare の文書では静的配信は毎回再検証）、エクスポートを包んで呼び出しを記録するテスト
type: reference
---

## jco-transpile 0.25.0 はブラウザでは動かない（2026-12-07）
`@bytecodealliance/jco-transpile` の `dist/` は `node:fs/promises`・`node:child_process`・`node:path` と、ネイティブの `oxc-minify` を import している。
「ブラウザから任意の .wasm を読み込んで変換する」には、中の `vendor/js-component-bindgen-component.core.wasm`（約 6.4MB）をブラウザ用の WASI shim と一緒に組み直す必要がある。
ページの読み込みは少なくとも 6.4MB（圧縮前）増える見込み。中身は `npm pack @bytecodealliance/jco-transpile@<版>` で取って確かめた。
ビルド時に変換したものを静的に import するなら、この問題はない。

## コンパイル済みの core module はページ内で使い回す（2026-12-07）
jco の `instantiation: "async"` の出力は、インスタンスを作るたびに `getCoreModule(path)` を呼ぶ。
`WebAssembly.compileStreaming(fetch(...))` をそのまま渡すと、同じアプリを起動するたびに取得とコンパイルをやり直す。
Cloudflare Workers の静的配信は既定で `max-age=0, must-revalidate`（Cloudflare の文書による。実際のヘッダーはプロキシで塞がれて確かめていない）なので、実際のネットワークでは毎回往復を待つはず。
`Map<string, Promise<WebAssembly.Module>>` に入れて使い回す（失敗した Promise は消して、次にやり直せるようにする）。
`WebAssembly.Module` は変更できないので、インスタンスごとのメモリは別のまま。分離は崩れない。
- 計測は Playwright の CDP で `Network.emulateNetworkConditions`（latency 100ms）と `Emulation.setCPUThrottlingRate`（4）を掛けて行った。追加が 80〜100ms から約 16ms（ほぼ 1 フレーム）になった。
- 使う前に全部を先読みする案は、ユーザーが「使ったものだけキャッシュ」を選んだので入れなかった（起動時の通信と処理が増え、Quest でフレームが落ちるかは未計測だった）。
- 開いている間に新しい版をデプロイしても、再読み込みまでは古い版のまま。JS のグルーは `main.js` に焼き込まれて開いたときの版に固定されているので、.wasm だけを毎回取り直すより版の食い違いが起きにくい。
- 利用者が自分で読み込む .wasm を扱うときは、名前ではなく中身のハッシュをキーにする。

## エクスポートを包んで呼び出しを記録する（テスト、2026-12-07）
画面に何も出ない呼び出し（例: 押した瞬間の pointer イベント）を確かめるには、モジュールの `instantiate` を包んで、返すエクスポートの関数を差し替える:
```ts
const spied: VolumeAppModule = {
  async instantiate(getCore, imports) {
    const exports = await real.instantiate(getCore, imports);
    const inner = exports.volumeApplication;
    return { ...exports, volumeApplication: { onVolumePointer(e) { seen.push(e.phase); inner.onVolumePointer(e); } } };
  },
};
```
本物のコンポーネントを動かしたまま、ホストが何を渡したかだけを記録できる。
