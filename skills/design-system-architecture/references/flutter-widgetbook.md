# Widgetbook（Flutter）の使い方と Use Case の基準

対象: Flutter のアプリで、UI コンポーネントや画面の状態を画面に到達せずに単体で表示・確認する。
一次情報: https://docs.widgetbook.io/quick-start
原則（P1〜P7）とユースケース基準（①②③）は `SKILL.md` が正。本ファイルはそれを Widgetbook で表す手段を書く。

## 1. 構成

### 置き場所
- カタログはアプリとは別の Flutter アプリとして `apps/` の下に置く（例: `apps/ui_book`）。
- 複数アプリ（利用者向け・管理者向け等）の部品を 1 つのカタログに載せるときは、カタログアプリが各アプリのパッケージに依存する（pub workspace なら `resolution: workspace` と `<アプリ名>: any`）。
- Use Case のファイルは `lib/<アプリの区分>/<部品の置き場所>/<部品のファイル名>.dart` に **1 部品 1 ファイル**で置く。アプリ区分はフォルダで分ける。

### 構造（SKILL.md P4）を Widgetbook で表す

| 構造 | Widgetbook のクラス | アノテーションの決定箇所 | 例 |
|---|---|---|---|
| プロダクト・アプリ | `WidgetbookCategory` | `path` の角括弧の部分 | `'[アプリA]/...'` |
| 種別と機能単位 | `WidgetbookFolder` | `path` の残り（`/` 区切り）。種別（`pages`・`widgets`）の下にコードの機能フォルダ名 | `'[アプリA]/pages/login'` |
| 画面 | `WidgetbookComponent` | `type` に渡した画面クラス（小窓・ダイアログを重ねた状態も `type` は画面クラス） | `type: LoginView` |
| デザイン 1 枚 | `WidgetbookUseCase` | `name`（SKILL.md P5 の API 名） | `name: 'login__LoginScreen-loading'` |
| UI コンポーネント（Atoms・Molecules） | `WidgetbookFolder`・`WidgetbookComponent` | `path` の階層（例: `'[アプリA]/widgets/atoms'`）と `type` に部品クラス | `type: PrimaryButton` |
| スタイル | 未決 | 実行環境ではスタイル拡張クラス（カタログ表示方法は PJ で検討） | — |
| デザイントークン | テーマ | `MaterialThemeAddon` に渡す `ThemeData` とその拡張クラス | — |

```dart
// デザイン: ResetSheet (node 12:34)
@widgetbook.UseCase(
  name: 'login__ResetSheet-default',
  type: LoginView,
  path: '[アプリA]/pages/login',
)
Widget buildLoginResetSheetDefaultUseCase(BuildContext context) { ... }
```

- **並び順は生成ツールが決める**: `widgetbook_generator` は全段を名前の a-z 順で並べる。ファイル内の記述順は効かない。
- 既存配置が P4（例: Atoms/Molecules 階層なし）と違うときは、動かすか新しく作るものから当てるかを人に確認する。

### 依存（pubspec.yaml）と main.dart
```yaml
dependencies:
  flutter: { sdk: flutter }
  widgetbook: ^<最新>
  widgetbook_annotation: ^<最新>
  app_a: any
dev_dependencies:
  build_runner:
  widgetbook_generator: ^<最新>
```
- Web（Chrome）で動かすなら `flutter create . --platforms=web` でよい。`analysis_options.yaml` は他アプリとそろえる。
- `ViewportAddon` の**先頭が初期値**になるため、デザイン基準幅と同じ端末幅を先頭に置く。
- テーマは部品が属するアプリのテーマを入れる（別アプリのテーマを選ぶとトークンが見つからず表示できない）。

### 起動
```bash
flutter pub get                  # リポジトリ直下（workspace の場合。fvm 利用時は fvm を付与）
cd apps/<カタログのアプリ>
dart run build_runner build -d   # main.directories.g.dart を生成
flutter run -d chrome
```
- Use Case を追加・変更したら `build_runner` を再実行し、生成物も管理方針に従いコミットする。

### 画面サイズの拡縮（ScreenUtil 等）を使うアプリ
- 部品が `.w`・`.h` 等を使うならカタログでも初期化が必要（未初期化だと実行時エラー）。
- テーマ生成が拡縮を使うなら、**初期化より後にテーマを作る**。
- `main()` 先頭でデザインサイズ固定初期化するとエラーなく表示できる。端末幅ごとの拡縮も確認したい場合は Viewport の内側で画面サイズから設定し直し、テーマも作り直す。

## 2. Use Case の基準

### 2-1. 基本セットとアノテーション
- ① の名前は `デフォルト`。② は縦または横に並べる。②③ は引数の種類に合わせて複数に分けてよい（例: `色・縁取りを指定`、`影の比較`）。
- 関数名は `build<部品名>UseCase`、`build<部品名><内容>UseCase`。

### 2-2. ノブの基準

| 引数の型 | ノブ | 範囲・選択肢 |
|---|---|---|
| 文字列 | `knobs.string` | 実際に使われそうな短い文言 |
| 真偽 | `knobs.boolean` | 既定値と同じ |
| 数値（寸法・角丸・余白） | `knobs.double.slider` | 実使用値〜約 2 倍まで。初期値は既定値 |
| 列挙・選択肢 | `knobs.object.dropdown` | すべての値 |
| 色 | `knobs.object.dropdown` | 下記「色の選択肢」 |
| 任意の引数（null あり） | あり/なしノブ + 値ノブ | null 時の見え方も確認 |
| コールバック | ノブにしない | 空の関数 `() {}` |

- 初期値は指定しなかったときの既定値と同じにし、見た目が変わる引数はすべてノブにする。

### 2-3. 色の選択肢・状態・ラベル・一覧
- **色**: トークン名で表示（例: `'gray300（既定）'`）。既定色・使用実績色・状態色を含め、`Theme.of(context)` から取得（直書きしない）。ラベルと値の対応は `Map<String, Color>` を使う。
- **状態**: 無効（`onPressed: null` 等）はノブで切り替えられるようにし、色指定と無効の併用も同一 Use Case で確認できるようにする。アニメーションは動いている状態を確認する。
- **非依存**: ダミー値のみ。余白は `Padding(padding: EdgeInsets.all(16))` に統一。
- **ラベル（P3）**: **「言葉（引数名）」**（全角括弧）。括弧前は見え方の言葉（例: `onPressed` → `'押せる（onPressed）'`）、括弧内は引数名と一字一句一致。一覧画面上の説明文字は引数名不要で結果を書く（例: `'影の指定なし → level2'`）。
- **一覧の作法**: 並べる枚数は多くても 6 件程度。代表値（1・2・4 等）に抑え、極端な個数での溢れは作らない。間隔は縦 16〜20、横 8〜12。

### 2-4. 背景・テーマ・入れ物を合わせる
- 確認項目（移行元がある場合は実装前に表にする）: 画面背景色（`MaterialApp.builder` / `scaffoldBackgroundColor`）、`colorScheme`、Material 部品のテーマ（`inputDecorationTheme` 等）、`splashFactory`・`pageTransitionsTheme`、`textTheme`・ロケール・フォント。
- 部品がテーマに頼る場合は、部品側で明示するかテーマへ入れるかを論点に出し、テーマ変更はアプリ全体に効くため人間が決める。
- 背景に直接置くと見えにくい部品は、実際に置かれる入れ物（カードの中等）に入れた Use Case を足す。背景統一は `BuilderAddon` で `ColoredBox` を敷く方法がある。

| 部品の性質 | 起きること | Use Case での置き方 |
|---|---|---|
| `Column`（`mainAxisSize` 未指定）が縦いっぱいに広がる | カードが画面高さいっぱいに伸びる | `SingleChildScrollView` の中に置く。並べるだけの `Column` は `MainAxisSize.min` |
| ルートが `ListView` | 複数並べると高さ不定でエラー | 高さを決めた `SizedBox` に入れて並べる |
| 幅を親から受け取る（中央寄せ等） | 幅が縮み左に寄る | `SizedBox(width: double.infinity)` で包む |
| 背景と同色で塗る | 塗りが見えない | 実際の置き方（カード内等）にそろえる |
| 横並びで 375 幅に収まらない | `RIGHT OVERFLOWED` が出る | 実際の置き方が横スクロールなら `SingleChildScrollView(scrollDirection: Axis.horizontal)` で包む |
| ジェネリック型（`Picker<T>` 等） | 型決定が必要 | `String` 等で作り、選択が動く部品は `StatefulWidget` 入れ物で切替を試せるようにする |
| `TextEditingController` 等を外から受ける | Use Case 関数で controller を持てない | `StatefulWidget` の入れ物（`class const _Host` 等）で保持・`dispose` する |

- ノブ値変更時に入れ物の状態をリセットしたいときは `key: ValueKey('...')` にノブ値を入れる。

## 3. 確認の手順とブラウザのコツ
1. `build_runner` を実行し、静的解析とテストを通す。
2. `flutter run -d chrome` で起動し、全 Use Case を該当アプリのテーマで開き、ノブを切り替えて確認する。
3. 確認した Use Case と状態を記録に残す。
- 直接開く URL: `http://localhost:<ポート>/#/?path=<URLエンコードしたパス>`（部品名は小文字）。
- ノブ指定: `&knobs={<ラベル>:<値>,<ラベル>:<値>}`（`,` 区切り）。テーマ指定: `&theme={name:<テーマ名>}`。
- 古いキャッシュが残るときは `?v=<適当な数>` を付ける。

## 4. つまずき集

| 症状 | 原因と対処 |
|---|---|
| `LateInitializationError: _splitScreenMode` | ScreenUtil 初期化より前に `.h` を使うテーマを作った。初期化を先にする |
| 別アプリのテーマで `Unexpected null value`（赤い画面） | 部品が自アプリのトークンを探す。URL の `&theme={name:<テーマ名>}` 等で対象アプリのテーマを選ぶ |
| `avoid_redundant_argument_values` | 既定値と同じ引数は外す。既定値と同じことを示す Use Case では理由コメント付きで `// ignore:` する |
| アニメーションテストで `pumpAndSettle` が終わらない | 無限ループアニメーション。`pump(Duration(...))` で時間を進めて確認 |
| Use Case を足したのに一覧に出ない | `build_runner` 未再実行 |
| 画面幅が違うのに拡縮が変わらない | ScreenUtil を固定サイズで初期化している |
| 拡縮テストでボタン高さが 2 倍にならない / 1 ずれる | Material ボタンの 200ms 遷移待ち（`pumpAndSettle`）または行高の小数誤差（`closeTo(期待値, 1)`） |
| `TextField` の `keyboardType` が null にならない | 1 行用の `TextInputType.text` が既定で入る |
| `AnimatedContainer` の途中値が取れない | `find.descendant(of: find.byType(AnimatedContainer), matching: find.byType(DecoratedBox))` の `decoration` を `pump` 途中で見る |
| 同梱フォント（例: Noto Sans JP）が効かない | カタログからは `packages/<アプリ名>/<FontName>` で参照される。`main.dart` でテーマの `fontFamily` を差し替える（部品は変えない） |
| 一覧で説明文字が長く `Row` が溢れる | `Column` で上下に置くか、`Flexible(child: Text(...))` にする |
| fvm + melos の worktree で SDK path エラー | `.fvm` は git 管理外。worktree で `fvm use <版> --skip-pub-get --force` を実行 |

## 5. Use Case の完成チェック
- [ ] `component-driven-ui` の対応表の全引数がどれかの Use Case で確認できる
- [ ] 基本セット ①② があり、該当引数には ③ がある
- [ ] 見た目が変わる引数はすべてノブで変えられ、初期値が既定値と同じ
- [ ] 無効（null）の見え方をノブで確認できる
- [ ] 色の選択肢がトークン名で表示され、既定色と使用実績色を含む
- [ ] ダミー値のみで動き、画面・状態管理・業務に依存していない
- [ ] `path` が `'[アプリ名]/<種別>'` で 1 部品 1 ファイル
- [ ] `build_runner`・静的解析・テストが通り、ブラウザで全 Use Case を確認した
