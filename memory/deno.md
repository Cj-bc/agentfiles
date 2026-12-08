---
name: deno
description: Deno の罠 — deno fmt は整形済みでないファイルの関係ない行まで書き換える（実行前に元のファイルが --check を通るか worktree で確かめる）、リポジトリ外のファイルには deno.json の fmt 設定が効かない（--config で渡す）
type: reference
---

## deno fmt は関係ない行まで書き換える
リポジトリが整形済みとは限らない。ファイルを丸ごと `deno fmt` すると、自分の変更と関係ない行まで差分に入る。
- 実行する前に、元のファイルが整形済みかを確かめる。今のファイルを stash せず、worktree で確かめる（[git.md](git.md) を参照）:
  `W=$(mktemp -d) && git worktree add -q "$W" HEAD && (cd "$W" && deno fmt --check <file>); git worktree remove --force "$W"`
- 整形済みでなかったファイルは整形しない。整形してしまったら、`fmt(元のファイル)` と今のファイルの diff を取り、それを元のファイルに `patch` で当て直すと、自分の変更だけが残る。
  元の整形が崩れていた行と自分の変更が重なると、その hunk は当たらない（2026-12 は 10 hunk 中 1 つ）。そのときは `git diff` を見て、関係ない書き換えがないかを手で確かめる。

## 設定はリポジトリの中でしか効かない
`deno.json` の `fmt`（`lineWidth` など）は、そのディレクトリの下のファイルにしか効かない。
scratchpad などリポジトリの外にあるファイルを `deno fmt` すると既定の行幅 80 で整形され、上の diff がまったく合わなくなる。
`deno fmt --config <repo>/deno.json <file>` で設定を渡せば、リポジトリの外のファイルにも効く（Deno 2.9.8 で確認）。
