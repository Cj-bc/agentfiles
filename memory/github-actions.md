---
name: github-actions
description: GitHub Actions で Secrets を使うワークフローを書くときの知見 — Action を SHA で固定する手順（git ls-remote と ^{}、公開日の確認）、Environment の Secrets は composite action に inputs で渡す（再利用可能なワークフローでは空だった）、ログのマスクから短い Secret の値が分かる、Secrets のジョブと書き込み権限のジョブを分ける、setup-gradle のキャッシュの既定、actionlint をクラウドで動かす、Android の署名を環境変数から作る、GitHub App の Web フローは PKCE でも client_secret が必須。ubuntu-latest は 2026-11 時点で Ubuntu 26.04 になり、coreutils が uutils のマルチコールバイナリ（`/bin/sleep` を別名でコピーすると動かない）。コンフリクト中の PR には pull_request の CI が走らない。release の公開時に成果物を添付するときの注意（同名ファイル、immutable releases、actions.lock、ワークフローを足す前のタグでは動かない、クラウドからは添付できない）
type: reference
---

## Action をコミット SHA で固定する（2026-10-22、tmp-budget-book）
- `git ls-remote https://github.com/<owner>/<repo>.git refs/tags/<tag> 'refs/tags/<tag>^{}'` で SHA を取る。
  注釈付きタグ（gradle/actions など）は `^{}` の行がコミットで、`^{}` のない行はタグオブジェクトなので使わない。
- コミット日は `git init x && git -C x fetch --depth 1 <url> <sha> && git -C x log -1 --format=%cI FETCH_HEAD` で分かる。
  これはタグを付けた日（リリース日）ではない。タグは後から付けられるので、厳密には Release の `published_at` を見る。
  2 週間たっていない版は避け、一つ前の版にした（setup-java 6.1.0 → 6.0.1）。
- 入力の名前は、同じ方法で `action.yml` を `git show FETCH_HEAD:action.yml` して確かめる（メジャー版で変わる）。
- `uses: owner/repo@<sha> # vX.Y.Z` とコメントで版を残す。

## Environment の Secrets と再利用可能なワークフロー（2026-10-22、tmp-budget-book）
- **private リポジトリでは、無料プランだと Environment（とその Secrets）を使えない**（オーナーが docs.github.com の
  Managing environments で確認）。それでもジョブの `environment:` はエラーにならず、Secrets が空のまま動いた。
  Secrets が全部空で届いたら、まずリポジトリが private でないか、プランを確かめる。このリポジトリは公開して解決した。
- **Secret の値が短い・ありふれていると、マスクの位置から値が分かる**。ありふれた単語の Secret があったせいで、ログ中の無関係な文字列がその単語の部分だけ `***` になり、
  公開ログから値が読めた（2026-10-22）。キーストアのパスワードは長くランダムにするよう伝える。ただし、**推測した値そのものは公開の場に書かない**（[feedback](feedback_public_comment_security.md)）。
- 公開すると、Release の添付と Actions の artifact（ログインしていれば誰でも）が公開になる。APK に埋め込む値（OAuth の Client secret など）は公開扱いになる、とレビューで指摘する。
- 呼び出し側の `uses:` のジョブには `environment:` を書けない。ドキュメント上は、再利用可能なワークフローのジョブに
  `environment: ${{ inputs.environment }}` を書けば Environment の Secrets を読めることになっている。
  **しかし実際には、ジョブは「deploying to debug」と記録されたのに、Secrets が全部空で届いた**（2026-10-22、tmp-budget-book。
  Secrets は登録済み、リポジトリは公開済み。試したのが private の間に始まった run の再実行だけだったので、原因は切り分けられていない）。
  **各ワークフローのジョブに `environment:` を書き、Secrets を composite action に inputs で明示的に渡す**形に変えたら、新しい run で届いた。
  最初からこの形にする。composite action では `secrets` コンテキストを使えないので、inputs で渡すしかない。
- PR のジョブが Environment で動いたかは、公開 PR のページの「had a problem deploying to debug」で分かる（API の environments はプロキシで拒否された）。
- `uses:` のジョブにも `if:` と `permissions:` は書ける。呼ばれる側の権限は呼び出し側以下になる。
- Release への添付など `contents: write` が要る処理は、Secrets を持たない別のジョブにし、APK は artifact で渡した。
- ワークフローのトップに `permissions: {}` を置き、ジョブごとに必要な権限だけを付ける。
- `github.run_number` はドキュメント上は文字列なので、`type: string` の入力にそのまま渡してよいはず（`format('{0}', ...)` で包んだが、おそらく不要）。
- タグ名や入力値は `run:` に `${{ }}` で埋め込まず、`env:` 経由で渡す。タグから作る値は正規表現で検証する。

## gradle/actions/setup-gradle のキャッシュ（2026-10-22、v6.4.0）
- 既定ではデフォルトブランチでだけキャッシュを書き、他（PR など）では読むだけ。
- release のビルドは `cache-disabled: true` にした（他のビルドが書いたキャッシュが release に入らないように）。
- wrapper の検証（`validate-wrappers`）は v4 以降で既定で有効。
- v6 の既定の `cache-provider: enhanced` は、プロプライエタリな商用サービス（gradle-actions-caching）。ログに "Enhanced Caching" と出る。
  Secrets を扱うジョブでは、オープンソースの `cache-provider: basic`（GitHub Actions のキャッシュ）にした。

## actionlint をクラウドで動かす（2026-10-22）
`proxy.golang.org` は通るので `GOBIN=<dir> go install github.com/rhysd/actionlint/cmd/actionlint@v1.7.7` で入る。shellcheck は入っていなかった（2026-10 時点）ので、
`run:` のシェルは変数を設定してローカルで実際に動かして確かめた。

## Android の署名を環境変数から作る（2026-10-22、tmp-budget-book、AGP 9.4）
- `providers.environmentVariable("KAKEIBO_KEYSTORE_FILE").isPresent` のときだけ `signingConfigs.create(...)` し、build type の `signingConfig` に入れる。
  無ければ debug は既定のデバッグ鍵、release は未署名（`<module>-release-unsigned.apk`）になる。
- debug のアプリ名は `src/debug/res/values*/strings.xml` で `app_name` を上書きすれば変えられる（`resValue` は AGP 9 では buildFeatures が要る）。
- 確認は `build-tools/<ver>/aapt2 dump badging <apk> | grep -E "^package|application-label:"` と `apksigner verify --print-certs <apk>`。
- テスト用の鍵は `keytool -genkeypair -keystore t.jks -alias a -keyalg RSA -keysize 2048 -validity 1000 -storepass ... -keypass ... -dname CN=test`。

## GitHub App のユーザートークン（Web フロー、2026-10-22 に docs.github.com で確認）
PKCE（S256 のみ）に対応しているが、トークンの交換とリフレッシュには GitHub App でも `client_secret` が必須（Device Flow を除く）。
ネイティブアプリでは secret を同梱するしかない。GitHub のドキュメント（Best practices for creating a GitHub App / OAuth app）は、secret を秘密にできないアプリでは同梱したうえで PKCE を使うよう勧めている。ビルド時に Secrets から注入しても APK からは取り出せる、とレビューで指摘する。

## GitHub App のインストールと認可を 1 回の操作にする（2026-10-23、tmp-budget-book）
- 「Request user authorization (OAuth) during installation」を有効にすると、インストール後に GitHub 自身が `/login/oauth/authorize?client_id=...` へ送る。
  アプリは `state` も PKCE の `code_challenge` も付けられず、戻り先も登録した最初の Callback URL になる（docs.github.com の Generating a user access token の該当節）。ネイティブアプリでは使わない。
- **Setup URL には独自スキーム（`jp.example://...`）を登録できない**（「Setup URL must be a valid URL」）。Callback URL には登録できた。
- 採った形: サインインでまず `https://github.com/apps/<slug>/installations/new` を開き、ユーザーがアプリに戻った（`onRestart`）ときに、通常の認可（`state` + PKCE）を始める。
  インストール先は `installation_id` ではなく、ユーザーのトークンで `GET /user/installations` → `/user/installations/{id}/repositories` から読む。
- スラッグは秘密ではないので、Environments の Variables（`vars.X`）でワークフローから渡す。
- スラッグは App の名前そのものではない。`.` などは `-` に置き換わる（`tmp-budget-book.debug` → `tmp-budget-book-debug`）。設定画面の「Public link」の値を使う。違うと `/apps/<slug>/installations/new` が 404 になる（private の App で未ログインのときも 404 になるはずなので紛らわしい）。
- インストール済みで一度認可した後は、認可画面は同意を省いてすぐ戻る。ただし Callback が独自スキームだと、アカウント選択は毎回出る（ドキュメントの `prompt` パラメータの説明）。

## ubuntu-latest は Ubuntu 26.04 で、coreutils が uutils（2026-11-24、flix-agent#16）
2026-11 時点の `ubuntu-latest` は `ubuntu-26.04`（ジョブのログの「Runner Image」の `Image:` で分かる）。
26.04 の coreutils は uutils で、`/usr/bin/sleep` などはひとつのマルチコールバイナリへのシンボリックリンク。
起動されたときのファイル名（argv[0] の basename）を見て、どのコマンドとして動くかを決める。
- テストで `/bin/sleep` を `running` という名前にコピーして実行したら（`cp` はシンボリックリンクをたどるので、中身はマルチコールバイナリ）、`function/utility not found` を出してすぐ終了し、
  「実行中のファイルを上書きできる」テストが落ちた。手元（Ubuntu 24.04、GNU coreutils）では通っていた。
- コピーするなら元と同じ名前（`sleep`）にする。GNU でも uutils でも動く。
- 手元で再現するには `apt-get install -y rust-coreutils` で `/usr/bin/coreutils` を入れ、`cp /usr/bin/coreutils <dir>/running && <dir>/running 1`。
  テスト全体を uutils で走らせるなら、使い捨ての環境で `/usr/bin/sleep` を `ln -sf /usr/bin/coreutils` に一時的に差し替え、終わったら戻す。

## コンフリクト中の PR では pull_request の CI が走らない（2026-11-24、flix-agent#16）
`on: pull_request` のワークフローは、PR がベースとマージできない間は実行されない（GitHub が merge ref を作れないため）。
そのためコンフリクトしていた期間に足したテストは、一度も CI を通っていないことがある。
flix-agent#16 では、最後の CI が 11/18、テストの追加が 11/22 で、コンフリクトを解消して初めて CI が走り、上の uutils の失敗が見つかった。
コンフリクトを解消した後に CI が落ちたら、マージのせいと決めつけず、ブランチで最後に CI が走った日時（GitHub MCP の `actions_list` で `list_workflow_runs` をブランチで絞る）と、
落ちたテストが足された日時（`git log -S <テスト名>`）を比べる。

## release の公開時にビルドした成果物を添付する（2026-12-28、miatto-log#58・#59）
v0.1.1 の release で動作を確認した（2 つのワークフローが 1 つの release に別々に添付しても問題なかった）。
- `on: release: types: [published]` を使う。プレリリースの公開でも動き、下書きの保存では動かない。ワークフローはタグの時点のファイルで動くので、追加したコミットより前のタグでは動かない（エラーも run も出ない。v0.1.0 で実際に起きた）。release を作る前に、タグが指すコミットを確かめるよう伝える。
- 別のワークフローが `GITHUB_TOKEN` で作った release では動かない（`GITHUB_TOKEN` によるイベントは、`workflow_dispatch` などを除き新しい run を起こさない）。
- 添付のジョブは `gh run download "$GITHUB_RUN_ID" --name <artifact>`（`actions: read`）と `gh release upload "$TAG" ... --clobber`（`contents: write`）で書ける。checkout しないので `GH_REPO` を渡す。
- release の添付ファイルはフォルダを持てず、同じ名前は共存できない。フォルダで分けた同名のファイルは、名前を変えてから添付する。
- immutable releases が有効なリポジトリでは、公開後に添付できない。下書きの release に添付してから公開する形にする。
- `.github/workflows/actions.lock` は `gh actions-lock` が生成するもので、手で編集しない。クラウドではこの拡張を入れられなかった（リポジトリへのアクセスが 403）。既存のワークフローなら、新しい Action を足さずに `gh` で済ませれば lock を変えなくてよい。
  ワークフローのファイルを増やしたら、同じ Action しか使わなくても lock の更新が要る。ソースを clone して `go build` すれば `--verify-local`（オフラインの登録漏れの検査）は動くが、lock の生成は他リポジトリの API が 403 で失敗するので、オーナーに `gh actions-lock` の実行を頼む。
- クラウドセッションからは release に添付できない（`gh release upload` は GraphQL、アップロードの API は JSON 以外の本文がプロキシで拒否される）。artifact のダウンロードも `*.blob.core.windows.net` が塞がれていてできなかった（2026-12 時点）。添付はワークフローに任せるか、オーナーに頼む。
- artifact の zip をブラウザがマルウェアと誤検知したことがある（release の添付では出なかった）。Upload artifact のログか API の `digest` の SHA256 と、手元の zip のハッシュを比べれば、同じファイルか確かめられる（改変がないことの確認で、無害の証明ではない。Windows Defender のスキャンも併せて頼んだ）。
