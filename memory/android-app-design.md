---
name: android-app-design
description: Android アプリの画面を設計・変更するときに読む — 公式デザインガイド（developer.android.com/design/ui/mobile）の場所と要点、片手で届く UI の構成（下部バー・ボトムシート・下詰めの一覧）、Compose での実装の要点、ユーザーの実機で確認するときの注意（データを消さない、許可の範囲、Git Bash のパス変換、日本語 IME）
type: reference
---

2026-12-24 にまとめた。Jetpack Compose と Material 3 のアプリで試した内容を元にしている。

## ドキュメントの場所
入口は https://developer.android.com/design/ui/mobile （`?hl=ja` を付けると HTML のページは日本語になる）。
- 目次: https://developer.android.com/design/ui/mobile/llms.txt — 全ガイドの URL と 1 行の説明がある。最初にここを見る。
- 各ページの URL の末尾に `.md.txt` を付けると Markdown で取れる。こちらは `?hl=ja` を付けても英語のまま。

| 知りたいこと | `https://developer.android.com/design/ui/mobile/guides/` 以下 |
|---|---|
| 届く範囲、FAB、キーボード | `layout-and-content/layout-basics` |
| 下部バー、タブ、ドロワー、操作の置き場所 | `layout-and-content/layout-and-nav-patterns` |
| 一覧と詳細、シート | `layout-and-content/common-layouts`（ほかに `canonical-layouts` がある。未読） |
| 画面端までの描画、スクロールで畳むバー | `layout-and-content/edge-to-edge` |
| ジェスチャー領域、ナビゲーションバー | `foundations/system-bars` |
| タッチ領域、文字サイズ | `foundations/accessibility` |
| 予測型「戻る」 | `patterns/predictive-back` |

## ガイドに書いてあること
- 主要なナビゲーションなど欠かせない操作は、手の届く範囲に置く（layout-basics）。「親指の届く範囲」の具体的な寸法は、読んだページには無かった。
- ナビゲーションバーは、同じ階層の行き先を 3〜5 個。ドロワーは、小さい画面では上のバーまで手を伸ばすことになるので劣る（layout-and-nav-patterns）。
- FAB で出す操作は 1 つだけ。副次的な操作は上のバーか、関係する内容の近くに置き、あまり使わないものはオーバーフローメニューへ（同）。
- タッチ領域は、見た目より広げてでも 48dp 以上。本文の文字は 12sp 以上。ジェスチャーだけに頼らず、代わりの操作を用意する（accessibility）。
- システムのジェスチャー領域に、タップやドラッグの対象を置かない（edge-to-edge、system-bars、predictive-back）。
- 上のアプリバーと `BottomAppBar` はスクロールで畳む。`NavigationBar` は `scrollBehavior` が無いので出したままにする（edge-to-edge）。
- キーボードが出たら、入力欄を上へ動かすか、キーボードに付ける。入力欄を隠さない（layout-basics）。

## 片手で使えるようにする構成（ガイドを元にした判断）
ボタンの行を画面の上に積むと、届かないうえに内容の表示領域も減る。
- **上は表示だけ**: 現在地や処理中の状態を出し、よく使う操作は置かない。
- **下部バー**: 最もよく使う操作を 3〜5 個、等間隔に並べる（左右どちらの手でも同じように届く）。行き先を並べるなら `NavigationBar`、操作を並べるなら `BottomAppBar` か自作の `Row`。
- **ボトムシート**: 切り替え・検索・結果・使用頻度の低い操作を入れる。操作の一覧では、よく使うものほど下に置く。
- **項目の少ない一覧は下詰め**: `LazyColumn(verticalArrangement = Arrangement.Bottom)`。
- **バーの位置を動かさない**: 進捗は内容に重ねて描き、エラーや通知はバーより上に足す。現れたときにバーの位置がずれると押し間違える。ただし下詰めの一覧は、通知が出ると上にずれる。
- バーをスクロールで畳むかは用途で決める。表示領域を優先するなら畳み（ガイドの推奨）、スクロール中もすぐ押せることを優先するなら出したままにする。
- 弱点: 長い一覧の先頭は上に来るので届きにくい。常に見えていたものをシートに移すと 1 タップ増える。変えるときはユーザーに伝える。

## Compose での実装
- `Scaffold` の `topBar` / `bottomBar` を自作するときは、それぞれの中で `windowInsetsPadding(WindowInsets.safeDrawing.only(...))` を付け、背景は `Surface` で画面の端まで塗る。
- `ModalBottomSheet` は `skipPartiallyExpanded = true` にし、中身に `imePadding()` を付けた。入力欄とボタンがキーボードのすぐ上に出ることを実機で見た。
- シートの項目を押したら `sheet.hide()` を待ってから閉じて処理を呼ぶ。閉じるアニメーション中の二度押しで処理が 2 回走らないよう、フラグで 1 回に限る。
- 中身が長くなりうるシートは、一覧に `Modifier.weight(1f, fill = false)` とスクロールを付け、下のボタンが画面外に押し出されないようにする。
- アイコンのライブラリを足さなくても、数個なら `res/drawable` のベクターで足りる。
- 部品のテストでは `assertHeightIsAtLeast(48.dp)` で部品の大きさが 48dp 以上かを確かめられる（見た目より広げたタッチ領域は `assertTouchHeightIsEqualTo` で見る。こちらは試していない）。

## ユーザーの実機で確認する
`adb devices` に出る端末は、ユーザーが普段使っているものかもしれない。
- インストール・画面操作・スクリーンショットの前に許可を取る。テスト用 APK の追加など、許可の範囲を超えることは改めて聞く。
- 入っているアプリは `adb install -r` で上書きする（データが残ることを確かめた）。
- `connectedDebugAndroidTest`（それを呼ぶスクリプトも）は使わない。終わったあとにアプリ本体をデータごと消すことがある（一般的な知識。試していない）。
  代わりに、テスト APK だけを `adb install -r -t` で入れ、`adb shell am instrument -w -e class <クラス> <パッケージ>.test/androidx.test.runner.AndroidJUnitRunner` で必要なクラスだけ走らせ、`adb uninstall <パッケージ>.test` で外す。本体は残った。
- 撮影やタップの前に毎回 `adb shell dumpsys window | grep mCurrentFocus` で対象のアプリが前面か確かめる。違えばそこで止める（ユーザーが通知などを見ていることがある）。
- タップの座標は `uiautomator dump` の `bounds` から求める。Compose の `Text` の文字列と `contentDescription` で探せる。
- Windows の Git Bash は `/sdcard/...` を Windows のパスに書き換える。`MSYS_NO_PATHCONV=1` を同じコマンドかスクリプトの中で設定する（Claude Code の Bash ツールでは、`export` は次の呼び出しに残らない）。
  設定している間は PC 側のパスも変換されないので、`C:/...` か相対パスで書く。
- `adb shell input text` は日本語 IME に変換される（`def` が `でｆ` になり、検索が 0 件になった）。結果がおかしければ、まず入力欄の中身を確かめる。
- `KeyboardType.Uri` を指定しても、使っている日本語キーボードはかな入力のまま開いた。IME への希望にすぎない。
