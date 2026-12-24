---
name: emacs-lisp
description: Emacs Lisp パッケージをクラウド環境で検証する — Emacs と evil は apt で入れる（MELPA / ELPA は塞がれていることがある）、apt の elpa-* は `emacs -Q` では見つからないので `-q -f package-activate-all`、evil のテキストオブジェクトを batch で実行して確かめる方法、evil を使うファイルは `(require 'evil)` しないとバイトコンパイルに失敗する
type: reference
---

## Emacs とパッケージは apt で入れる（2026-12-24）
`melpa.org`、`elpa.gnu.org`、`elpa.nongnu.org` は環境のネットワーク設定で塞がれていることがある。
Ubuntu 24.04 の apt なら、ホストを追加しなくても入る（Emacs 29.3 と evil 1.14.2、約 13 秒）:
`apt-get update -qq && apt-get install -y -qq --no-install-recommends emacs-nox elpa-evil`
他のパッケージも `elpa-<名前>` であることが多い。apt の版は MELPA より古いことがある。

## apt の `elpa-*` は `emacs -Q` では見つからない
`emacs --batch -Q -f package-activate-all` では `Cannot open load file: ... evil` になった
（`-Q` は `--no-site-lisp` を含むので site-lisp が load-path から外れ、`package-directory-list` も空になる。`-q --no-site-lisp` だけでも再現した）。`-Q` の代わりに `-q` を使うと通った:
`emacs --batch -q -f package-activate-all -f batch-byte-compile <file>.el`
`.elc` がリポジトリに残らないよう、scratchpad にコピーしてからコンパイルする。

## evil のテキストオブジェクトを batch で確かめる
テストのないパッケージでも、`emacs --batch -q -l t.el` でキー操作の結果を確かめられた:
```elisp
(package-activate-all)
(require 'evil)
(load "/path/to/package.el")
(define-key evil-inner-text-objects-map "," 'my-inner-textobj) ; 試したいテキストオブジェクトを割り当てる
(evil-mode 1)
(with-temp-buffer
  (switch-to-buffer (current-buffer)) ; ないと `No surrounding delimiters found` で落ちた
  (python-mode)
  (evil-normal-state)
  (insert "def foo(bar: int, baz: str):")
  (goto-char (point-min)) (search-forward "bar") (backward-char)
  (execute-kbd-macro "di,")
  (message "%s" (buffer-string))) ; 引数のテキストオブジェクトなら "def foo(, baz: str):"
```

## evil を使うファイルは `(require 'evil)` する
`evil-macros` と `evil-common` だけを require したファイルで `evil-define-text-object` を使うと、バイトコンパイルが
``Unknown interactive code: `<c><v>'`` で失敗した。evil を先に読み込んだ環境では通るので気づきにくい。`(require 'evil)` を足すと直った。
