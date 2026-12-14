# Flutter（Widgetbook / flutter_gen / GoldenTest）での Figma 実装ルール

読む条件: Flutter で Figma フレームから画面を実装し、Widgetbook / GoldenTest で見た目検証するとき。
共通の 9 手順・差異 4 段階・差分表の型は `SKILL.md` が正。

## 1. アセット書き出し（@2x）と配置
- Retina ディスプレイでぼやけないよう、`download_assets` に `defaultFormat: png`、`defaultScale: 2` を渡して **2 倍（`@2x`）** で書き出す（1 倍・3 倍にしない）。
- 置き場所は画面ファイルの階層と同じ命名順で切る（例: `lib/presentation/pages/login` に対して `assets/presentation/pages/login` または `apps/<アプリ>/assets/images/<画面名>/`）。`pubspec.yaml` に追加してコード生成を再実行する。
- 書き出した PNG の幅が論理サイズ（Figma フレーム幅）のちょうど 2 倍か確認する。
- 別パッケージのカタログ（Widgetbook）から画像を読む場合は、カタログ起動時の `packages/<アプリ名>/assets/` パス変換を確認する。

## 2. アセット参照はコード生成に統一（直書き禁止）
- アセットとフォントは `flutter_gen` 等のコード生成参照を使う（例: `Assets.images.login.logo.image(...)`、`FontFamily.notoSansJP`）。
- 機械で弾く: アーキテクチャテスト（例: `test/architecture/direct_asset_path_test.dart`）で生成物（`lib/gen/`）を除き `Image.asset`・`AssetImage`・`SvgPicture.asset`・`rootBundle`・`'assets/'`・`fontFamily` 直書きを検知して弾く。複数アプリがある場合はすべてに置く。

## 3. 入力欄の種別表現と OS 連携
- メールやパスワード等には Flutter 標準の `autofillHints`・`textInputAction`・`keyboardType`・伏せ字（`obscureText`）を積極的に与える。
- 部品が公開する引数は入力種別を表す 1 つだけ（enum または sealed class）に集約する（例: `LabeledField(kind: LabeledFieldKind.password)`）。複数の真偽値の組み合わせで出し分けない。表示・非表示切替は部品内状態とし、画面の入力欄は `AutofillGroup` で包む。

## 4. GoldenTest 撮影と Figma 見比べ
1. **Figma 画像**: `get_screenshot` でフレームを書き出す（画面書き出しは等倍が上限。アセットの `@2x` ルールは当てない）。作業用フォルダに置き、リポジトリには保存しない。
2. **実装画像の撮影**:
   - Widgetbook の Use Case（または表示クラス）を、**幅・高さとも Figma フレームと同じサイズ**で描く（例: 390×844。Widgetbook 初期の 375×812 とずれないよう注意）。
   - 一時的なテストで実際のフォント（本文書体・アイコン書体）と画像を読み込み、`RepaintBoundary` から PNG にする。動きは完了状態、カルーセルは 1 枚目にする。撮影終了後、一時テストは必ず削除する。
   - **影の再現**: Flutter テストは既定で影のぼかしを無効化（`debugDisableShadows = true`）するため、影のある部品（カード等）を撮るときは描画前に `debugDisableShadows = false` にし、**終了時に必ず `true` へ戻す**（戻さないとテストが失敗する）。
3. **2 枚のそろえ方**:
   - 幅と高さを一致させ（大きい方を縮める）、`NN-figma.png`・`NN-widgetbook.png` として作業用フォルダに置く。
   - 印なしの並置画像と `SKILL.md` の差分表をチャットで提示する。
4. **「数えないもの」の事前宣言例（Flutter の影）**:
   - 値（色・ぼかし・ずれ）が Figma と一致していることを確認したうえで、以下の 2 つは「数えないもの」に入れる:
     - Flutter は同じぼかし値でも Figma より 2 割ほど広く薄くぼける（ぼかし計算式の違い）。
     - Figma の親フレームが中身を切り抜いているとカードの左右の影が Figma 側だけ消えるが、Flutter は切り抜かないため左右にも影が広がる。

## 5. 回帰用 GoldenTest
- 共通部品を変えたときは、その部品を使っている既存画面の回帰用ゴールデンで差分が出ないことを完了条件にする。差分が出たら既定値変更（`component-driven-ui` 原則 4）を疑う。
- 意図して見た目を変えたときのみ基準画像を更新し、理由をコミットと作業記録に残す。
