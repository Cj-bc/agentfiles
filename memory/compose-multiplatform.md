---
name: compose-multiplatform
description: Compose Multiplatform のリソースによる多言語化と Kotlin/Wasm の罠 — Wasm では stringResource が非同期で最初は空文字、Wasm にはシステムフォントが無い、保存値に表示文字列を使わない、SVG のパスからアイコンを作る、トークンは CompositionLocal で配る、kotlinx-datetime の YearMonth と保存形式、Compose 1.7.3 の DatePicker は Wasm で kotlinx-datetime 0.7 以降の通常版だと落ちる、1.12 へ上げるときの罠（依存アクセサの非推奨、SwipeToDismissBox の onDismiss と復元される状態）、月めくりのカレンダーを HorizontalPager で作る、画面の状態を Route に持たせて残す
type: reference
---

## 多言語化の基本構成
- 文字列は `src/commonMain/composeResources/values/strings.xml`（既定ロケール）と `values-ja/strings.xml` などに置く。
  `compose.components.resources` の依存だけで使える（`<string>` / `<plurals>` / `<string-array>`）。
- 生成される `Res` のパッケージは、`compose.resources { packageOfResClass = "..." }` で固定しておくと import が読みやすい。
- `enum` のラベルなどは `String` ではなく `StringResource` を持たせ、表示する時点で `stringResource(...)` を呼ぶ。
- 状態として「表示中のメッセージ」を持つときは `StringResource?` を持つ。表示文字列で比較しない（例: 成功メッセージかどうかで色を変える）。
- 書式の引数には `%1$s` / `%1$d` を使う。`%%` のエスケープは検証していないので避けた。`"$n%"` を `%1$s` に渡せば済む。
- 英語のラベルは日本語より長く、ボタンや `OutlinedTextField` のラベルが折り返す。両方の言語でスクリーンショットを撮って確認する。

## Kotlin/Wasm では `stringResource` が非同期
Wasm では `stringResource` は最初のコンポジションで `""` を返し、読み込みが終わってから再コンポーズされる
（Android やデスクトップでは同期的に返る）。そのため、次のような使い方は Wasm でだけ壊れる。
- `remember { ... }` の初期化で、文字列を使って一度きりの処理（データの書き込みなど）をする → 空文字のまま処理が走る。
  UI 以外で文字列が必要なら、`LaunchedEffect` の中で suspend の `getString(res, args)` を使う。
- 文字列を初期値にした `remember { mutableStateOf(label) }` → `""` のまま固定される。`remember(label) { ... }` のようにキーに含める。

## Kotlin/Wasm にはシステムフォントが無い
Wasm の Compose は canvas に描画する。HTML 側の `font-family` は効かず、システムフォントも使えない。
フォントを同梱しないと日本語は豆腐（☒）になる。`composeResources/font/` に TTF を置き、
`FontFamily(Font(Res.font.xxx, FontWeight.Normal), ...)` を `MaterialTheme(typography = ...)` の全スタイルに設定する。
- Noto Sans JP の静的 TTF（ウェイトごとに約 5.7MB）は、Google Fonts の CSS API を UA なしで curl すると得られる
  （`https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;700` → 中の `fonts.gstatic.com/...ttf`）。
  ライセンス（OFL）も一緒にリポジトリに入れる。
- Noto Sans JP には絵文字が入っていないので、絵文字は豆腐のまま。必要なら絵文字フォントを別に追加する。

## 保存値に表示文字列を使わない
ユーザーデータ（カテゴリ名など）に表示用の日本語文字列をそのまま保存していると、多言語化した時点で壊れる。
言語に依存しない ID（`food` など）で保存し、表示するときに翻訳する。既存データは、読み込み時とバックアップの
インポート時に旧文字列から ID へ変換する（変換は冪等にしておけば、毎回の読み込みで実行してよい）。
ただし、移行コードを書く前に、旧形式で保存されたデータが実際にあるかをユーザーに確認する。2026-10-06 には
「まだデータを保存していないので、今回に限りマイグレーションは行わず破壊的変更をしてよい」と言われ、移行コードを削除した。
自由入力欄の場合は、どちらかの言語の表示名に一致した入力だけを ID として保存し、それ以外は独自の値として残す。

## 保存データの読み込みに失敗したとき、上書きしない
「読めなければ既定値で始める」実装で、開いた直後に既定値（や移行結果）を保存すると、壊れた（あるいは新しい形式の）
保存データを黙って消してしまう。読めなかった生データは別のキー（例: `...:unreadable`）へ退避してから進める。

## Material3 の部品の小さな罠
- `LinearProgressIndicator` は値が 0 でも右端に「停止インジケーター」の点を描く。要らなければ `drawStopIndicator = {}`。
- `FilterChip` を並べて折り返すには `FlowRow`（`@OptIn(ExperimentalLayoutApi::class)`）。`compose.foundation` に入っている。
- `SwipeToDismissBox` を `forEach` で並べるときは、行を `key(id) { ... }` で囲む。囲まないと、削除した行のスワイプ済みの状態が、
  その位置に詰めてきた次の行に引き継がれ、次の行が削除の背景だけの表示になる（2026-10-16）。
  `LazyColumn` なら `items(key = ...)`。削除の背景は `state.dismissDirection` がその向きのときだけ描くと、角丸の行の角から背景の色が見えない（同日、画面で確認）。
- `material-icons-core` は `compose.material3` の推移的依存として解決されていることが多いが、宣言していないので頼らない。

## アイコンライブラリなしで SVG のアイコンを使う
デザインの SVG（`<path d=...>` の線のアイコン）は、`ImageVector.Builder` に `addPath(pathData = addPathNodes(d), stroke = SolidColor(Color.Black), strokeLineWidth = 1.8f, strokeLineCap = StrokeCap.Round, strokeLineJoin = StrokeJoin.Round)` で
そのまま描ける（`androidx.compose.ui.graphics.vector.addPathNodes`）。`<circle>` / `<rect rx>` は弧（`a`）のパスに書き直す。
`Icon(tint = ...)` で色が付く。`material-icons-extended` を足さずに済む（依存を Nix の `deps.json` でロックしているプロジェクトでは、再生成も要らない）。Compose Multiplatform 1.7.3 で確認。

## デザイントークンは CompositionLocal で配る
`@Immutable data class AppColors(...)` をライト・ダークの 2 組作り、`staticCompositionLocalOf` で配って `object AppTheme { val colors @Composable get() = Local.current }` （例: `LocalAppColors.current`）で読む。
Material の `colorScheme` も同じ値に揃えておくと、`DatePicker` や `ModalBottomSheet` などの M3 部品の色も合う。デザインにダークのトークンがなければ、役割ごとに明度を反転して自分で作り、PR にそう書く。

## kotlinx-datetime
- `YearMonth` は 0.7.0 から。
- 既定のシリアライザーは `LocalDate` → `"2026-10-14"`、`YearMonth` → `"2026-10"`（ISO）。独自の型が同じ ISO 文字列で保存していたなら、置き換えても保存形式は変わらない。テストで固定しておく。
- **Compose Multiplatform 1.7.3 の material3 と 0.7.0 以降の通常版を組み合わせると、Wasm で `DatePicker` を開いた瞬間に落ちる。**
  material3 1.7.3 が使う `kotlinx.datetime.Instant` が 0.7.0 で消え（`kotlin.time.Instant` へ移動）、Wasm のリンカが参照を `IrLinkageError` を投げるスタブに置き換えるため。
  コンパイルは通り、画面を開くまで表に出ない（2026-10-16 のセッションは開かずにマージし、オーナーが直した）。`0.8.0-0.6.x-compat` のような
  `-0.6.x-compat` 版（新しい API に古い `Instant` / `Clock` を残したもの）を使うか、Compose を 1.9 以降に上げる。
  ライブラリを更新したら（0.x のマイナー更新でも互換性が壊れる）、依存元（material3 など）が使う画面を実際に開いて確かめる。
- 入力の検証には `LocalDate.Formats.ISO.parseOrNull(text)`（`"2026-02-30"` や `"2026-1-01"` は null）。
- 0.7.0 では npm の `format-util` に依存しなくなるので、Wasm の `kotlin-js-store/wasm/yarn.lock` が変わる。`./gradlew kotlinWasmUpgradeYarnLock` で更新する（クラウド環境でも動いた）。

## Compose Multiplatform 1.7 → 1.12 に上げたときの罠（2026-10-18）
- `compose.runtime` / `compose.material3` などの依存アクセサは非推奨。バージョンカタログに `org.jetbrains.compose.runtime:runtime` などを書く。
  material3 は別の版で、CMP 1.12.2 に対応するのは `org.jetbrains.compose.material3:material3:1.9.0`（プラグイン jar の `ComposeBuildConfig.composeMaterial3Version` に入っている）。
- CMP 1.12.2 + material3 1.9.0 なら、kotlinx-datetime の通常版（0.8.0）でも DatePicker が落ちない（Wasm で開いて日付を選べることを確認）。
- `rememberSwipeToDismissBoxState(confirmValueChange = ...)` は非推奨。代わりに `SwipeToDismissBox(onDismiss = ...)` を使う。
  `onDismiss` は「`settledValue` が閉じた側にある」ときに `LaunchedEffect` から呼ばれる。
- **LazyColumn の項目の中で、スワイプで消した行を「元に戻す」と、行がスワイプ済みの状態で復元される。** LazyColumn は消えた項目の
  rememberSaveable の状態を保持し、`rememberSwipeToDismissBoxState` は saveable だから。`confirmValueChange` を使っていた頃は
  行が削除の背景のまま固まり、`onDismiss` に変えると戻した直後にもう一度削除された（スナックバーが出直すだけに見える）。
  状態を `remember` で持てば直る。`SwipeToDismissBoxDefaults.positionalThreshold` は getter が `@Composable` なので `remember {}` の中では呼べない。先に変数へ取る:
  `val t = SwipeToDismissBoxDefaults.positionalThreshold; val state = remember { SwipeToDismissBoxState(SwipeToDismissBoxValue.Settled, t) }`。
  ライブラリを上げたら、更新前のビルドでも同じ操作をして比べると、もともとの不具合か回帰かを切り分けられる。

## 月めくりのカレンダーを HorizontalPager で作る（2026-12-27、CMP 1.7.3）
- 1 ページ = 1 か月とし、ページ番号を `年 * 12 + 月 - 1` にすると、基準の月を持たずに相互に変換できる。
- 状態の流れは「pager → 画面の状態」の一方向にする。月を変える操作（スワイプ・`<` `>`・「今日」）は pager を動かし、
  `snapshotFlow { pager.currentPage }` で画面の状態に反映する。双方向に同期すると、連打で中断されたアニメーションが月を巻き戻す恐れがあると考えて避けた（実際に試したわけではない）。
- 例外は、今月の別の日を選んでいるときの「今日」。ページが変わらず `snapshotFlow` が流れないので、選択日は画面の状態を直接変えて戻す。
- `snapshotFlow` は購読した直後にも今のページを流す。月が変わったときに選択日などをリセットするなら、今の月と同じ値は無視する。
- 連打で押した回数だけ進めるには、`currentPage` ではなく `animateScrollToPage(pager.targetPage + 1)` にする。
- 上を固定して下だけスクロールさせる画面は、横向きのスマホで下の場所がなくなる。`BoxWithConstraints` で高さを見て、低ければ全体を 1 つの `LazyColumn` にする。

## 上に別の画面を開いても画面の状態を残す
`when (navigator.route)` で画面を切り替える作りでは、別の画面を開くと元の画面がコンポジションから外れ、`remember` した絞り込みや選択が消える。
画面の状態を `@Stable` なクラスにまとめて Route のインスタンスに持たせると、スタックにある間は残り、閉じれば一緒に消える（2026-12-27）。
