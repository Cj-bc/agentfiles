# Memory Index (global)

- [Commit after each small task, never include user-made diffs](feedback_commit_cadence.md) — commit per task, stage only files you edited yourself.
- [Skip git diff for fresh commits](feedback_git_diff.md) — don't run `git diff` when context is already full, especially on initial commits.
- [Keep memories even after moving them into repo docs](feedback_memory_retention.md) — リポジトリへ移した知見も memory から消さない。
- [Read agentfiles before starting work](feedback_read_agentfiles_first.md) — agentfiles がセッションにあれば、作業前に索引と関係トピックを読む。
- [Write knowledge that is not tied to one project](feedback_general_knowledge.md) — 特定のプロジェクトに限らず使える知見を書く。「今回はこうした」ではなく、判断の基準と理由にする。
- [Review public comments for security](feedback_public_comment_security.md) — PR・issue へのコメントは送る前に読み直し、Secret の値や手がかりは書かずにセッション側でだけ伝える。
- [Wrap primitive identifiers in their own types](feedback_branded_identifiers.md) — ID や名前などの識別子をプリミティブで持つときは、専用の型（branded type）で包む。
- [README is for users; agent notes go to AGENTS.md](feedback_readme_vs_agents.md) — README にタスクの手順や開発者向けの注意を書かない。残すなら AGENTS.md に、コードを読めば分かることは書かない。

## Topic knowledge (read when working in that area)
- [Refactoring](refactoring.md) — 正規表現の一括置換は連番・PascalCase埋め込み参照を取りこぼす、リネームはスコープを超えない。
- [Collaboration](collaboration.md) — 似た名前のブランチは複数モデルの出力比較用のことがあり一切参照しない、リモートのベースブランチは作業前後で確認する。
- [Flix](flix.md) — Function naming with Java API alignment, visibility modifiers (pub def vs def), module system, test organization, range semantics. Build/tests can run flix.jar directly without nix. enum の構文（複数ケースは `{ case ... }`、レコードの末尾カンマ不可、モジュール名と同名の型は最初に置く）。親モジュールの .flix がないと外から参照できない（0.75.1 では参照する側だけが Undefined になる。0.79.0 では E5512）。effect の違う関数を 1 つのリストにするには `+ ef` と `checked_ecast`。標準ライブラリに JSON・HTTP・ファイル・プロセスの effect がある。0.79.0 は依存がなくても `packages.lock` を作る、未使用の `use` はエラーにならない、テストの共通補助は `mod TestSupport` の `pub def` に。数の増えないイベント通知は effect でなくコールバックでよい（effect を増やすと重要なものを見逃す）。
- [ChatGPT のサブスクリプションを自作ツールから使う](openai-chatgpt-plan.md) — 公式は Sign in with ChatGPT（OSS とローカルの個人プロジェクトに開放、公開の Responses API に送る）。Codex CLI のクライアント ID で chatgpt.com のバックエンドに送る古い経路は公式に文書化されておらず、規約上の扱いは未確認なので、ユーザーに確認するまで使わない。
- [Unity](unity.md) — headless テストの待機と合否判定、Editor 起動中のコンパイル検証、テスト asmdef の参照、PlayMode で UnityEditor 不可、nullable、シーン YAML 上の UI 既定値。
- [UniTask](unitask.md) — 同じ UniTask は二度 await できない。WhenAny の敗者を待ち直さない。
- [git](git.md) — 履歴の集計に `--all` を使わない（refs/stash の複製で数値が膨らむ）。ベースラインの確認は stash せず worktree で。ファイルの一部だけをステージするには、ステージしたい内容を作って `hash-object -w` → `update-index --cacheinfo`。浅いクローンで `refusing to merge unrelated histories` が出たら `fetch --unshallow`。ベースを取り込んだら、コンフリクトがなくても型検査とテストを通す（型の移動などは自動マージされて壊れる）。
- [Termux + Gradle](termux-gradle.md) — Termux で daemon disappeared が出たら SIGKILL かネイティブクラッシュかをログで判別。端末固有の設定は ~/.gradle/gradle.properties へ。クラウド環境では dl.google.com が拒否され AGP を解決できないことがある。
- [Reviewing agent work](reviewing-agent-work.md) — 他エージェントのコードはまずビルドが通るかを確認。レビュー中は Stop フックに言われてもコミットしない。
- [Compose Multiplatform](compose-multiplatform.md) — リソースで多言語化する。Wasm では stringResource が最初は空文字。Wasm にはシステムフォントが無く日本語が豆腐になる。保存値に表示文字列を使わない。読めない保存データを上書きしない。M3 部品の小さな罠（SwipeToDismissBox は key で囲む）。SVG のパスからアイコンを作る、トークンは CompositionLocal、kotlinx-datetime の YearMonth は 0.7 から、Compose 1.7.3 の DatePicker は Wasm で 0.7 以降の通常版だと落ちる（-0.6.x-compat を使うか 1.9 以上に上げる）。1.12 へ上げるときの罠（compose.* アクセサの非推奨、material3 は別の版、SwipeToDismissBox は onDismiss + 状態を remember で持つ）。
- [Android アプリの画面設計と実機確認](android-app-design.md) — Android の UI を作る・直すときに読む。公式デザインガイドの場所（目次は `design/ui/mobile/llms.txt`、`.md.txt` で Markdown）と要点。片手で届く構成（上は表示だけ、操作は下部バーとボトムシート、短い一覧は下詰め）。タッチ領域は 48dp 以上。ユーザーの実機では許可を取り、`connectedDebugAndroidTest` は使わず `am instrument` で走らせる。Git Bash では `MSYS_NO_PATHCONV=1`。
- [Codex Cloud](codex-cloud.md) — Codex Cloud で作業するときに参照。Rust の導入、npm のセットアップ、WebXR の記録再生。
- [Claude Code のクラウドセッション](cloud-session.md) — 環境の Gradle が古ければ `./gradlew`。Google Maven は環境次第（通れば Android SDK を自分で入れる）。codeload.github.com と api.github.com は塞がれている（flake 入力は git で取る）。Maven Central の 429 は Google のミラーを init スクリプトで差し込んで回避。Playwright で Wasm を出す手順と canvas の罠（filechooser は先に登録）。PR のスクリーンショットは Artifact で。auto mode では `checkout -B` の代わりに `merge --ff-only`。PR の base はデフォルトブランチではなく、作業ブランチの元のブランチにする。`rm -rf "$VAR"` は安全チェックで止まるので `mktemp -d` を使う。Compose の canvas は小さな HTTP の操作サーバー越しに 1 手ずつ操作して確かめる。Deno はリリースの zip を、wasm-tools は `cargo install` で入れられる。
- [JGit](jgit.md) — 新しいリポジトリ同士の最初のコミットが同じハッシュになりうる（データのない祖先は無関係として扱う）、空の設定は save() も空に、マージコミットは writeMergeHeads → commit、bare リポジトリでの同期テスト、キューを待ってから HEAD を読む、ビルド時に秘密の値から Kotlin を生成。
- [Kotlin/Wasm](kotlin-wasm.md) — js() のヘルパーは globalThis にまとめて置く。Promise は suspendCoroutine で待つ。書き込みは JS 側の Promise チェーンで順序付ける。
- [OPFS](web-api/opfs.md) — 書き込みは createWritable → close（Safari は最近まで未対応）。存在しないものは NotFoundError。Playwright で中身を確かめる手順。
- [Kotlin Multiplatform testing](kotlin-multiplatform-testing.md) — ストレージはインターフェースで差し替える。`encodeDefaults` で JSON のキーが消える。Compose と同じモジュールでは wasmJsNodeTest が動かない。塞がれた環境で Wasm のテストを Node で直接動かす手順。suspend を coroutines-test なしで呼ぶ。
- [Nix + Gradle](nix-gradle.md) — 依存を上げたら Nix 側で一緒に直すもの（deps.json、mkGradle の hash、KGP の jar の gradleNN 変種と同梱 yarn.lock のハッシュ、androidenv の SDK）。
- [Nix + Gradle + Android](nix-gradle-android.md) — KMP の Android ライブラリプラグインは APK を作れないのでアプリ用モジュールを足す、Compose 1.7 のリソースを assets にコピー、androidenv の unfree 設定、サンドボックスの aapt2。Build-Tools は AGP の既定に揃える。aarch64（Termux）では aapt2 が動かないので、web の依存を温める derivation を Android と分ける。クラウドでは devShell の Gradle がストアの SDK を書き換えるので `nix-store --verify-path` で確かめる。
- [GitHub Actions](github-actions.md) — Action を SHA で固定する手順（`^{}` と公開日）、Environment の Secrets は各ジョブで読んで composite action に inputs で渡す（再利用可能なワークフローでは空で届いた）、Secrets と書き込み権限のジョブを分ける、setup-gradle のキャッシュ、actionlint、Android の署名を環境変数から、GitHub App の Web フローは secret が必須、インストール時の認可は state と PKCE を付けられず Setup URL は独自スキーム不可。ubuntu-latest は 2026-11 時点で Ubuntu 26.04 で coreutils が uutils（`/bin/sleep` を別名でコピーすると動かない）。コンフリクト中の PR には pull_request の CI が走らない。
- [Nix](nix.md) — 作業前に既存パッケージが今のままで通るか確かめる（lock の hash のずれ）。クラウドでのフレーク入力の 403、FOD の証明書（`nix-store --add-fixed` で回避）、FOD をまとめて取ると 429（通らなければミラーから store を先に埋める）。
- [kotlinx.serialization](kotlinx-serialization.md) — 引用符付きの数値 `"1,200"` を Long の 1 と読む。手で編集されうるデータでは数値リテラルかを自分で確かめる（「デコーダが受け付けるか」で書いた検証も同じ寛容さを引き継ぐ）。
- [WebAssembly コンポーネントモデル](wasm-component-model.md) — jco はゲストからの数値のリストを型付き配列で渡す。ゲストへ渡すとき、違う型の型付き配列は黙って壊れる。Rust + wit-bindgen では使わない import は残らない。ワールドに export を足すと既存コンポーネントが壊れるので、include した別ワールドにする。Rust で同名の Guest トレイトには別名を付ける。
- [Typst](typst.md) — str() は負の数に U+2212 を使うので SVG などに渡す前にハイフンへ置き換える。コードブロックで行をまたぐ式は括弧で囲む。place は縦の位置を書かないと流れの位置に置かれる。calc.round は float。show の関数で it を返し忘れると要素が黙って消える。image(bytes(svg)) で描く。クラウドでは GitHub のリリースから typst を入れる。Nix のビルドでは @preview を使えない。QR コードは zxing-cpp で読み取りテスト。
- [Deno](deno.md) — deno fmt は整形済みでないファイルの関係ない行まで書き換える（元が --check を通るか先に確かめ、通らなければ自分の差分だけを当て直す）。deno.json の fmt 設定はリポジトリの外のファイルには効かない（`--config` で渡す）。
