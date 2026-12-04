---
name: codex-cloud
description: Codex Cloud での Rust と npm のセットアップ、WebXR デモの記録再生による確認
type: reference
---

Codex Cloud で作業するときに参照する。

## Rust、npm、WebXR デモ

- Rust が未導入なら、書き込み可能な場所に `CARGO_HOME` と `RUSTUP_HOME` を置き、rustup を `--no-modify-path` で導入できる。たとえば `/workspace` 配下のプロジェクト専用ディレクトリを使い、次のシェルでも同じ環境変数と `$CARGO_HOME/bin` を設定する。Rust のバージョンとターゲットはプロジェクトの `rust-toolchain.toml` に合わせる。
- 同じチェックアウトで `npm ci` とビルド・テストを並行させない。`npm ci` は `node_modules` を入れ直すため、実行中のビルドで `ERR_MODULE_NOT_FOUND` が出ることがある。`npm ci` の完了後にテストを起動すると解消した。
- WebXR の記録再生を備えたデモなら、XR 実機がなくてもブラウザ側のファイル入力から Worker と Wasm の動作まで検証できる。`Cj-bc/xr-gestures` では `dist/` を HTTP で配信し、ヘッドレス Chromium で `tests/recordings/pinch.json` を選んで `Replay complete` と開始・終了イベントを確認した。ライブの手指トラッキングは実機で別途確認する。
