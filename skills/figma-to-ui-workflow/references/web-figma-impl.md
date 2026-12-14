# Web（React / CSS Variables・Tailwind / Storybook / Playwright）での Figma 実装ルール

読む条件: Web フロントエンドで Figma フレームから画面を実装し、Playwright / Storybook で見た目検証するとき。
共通の 9 手順・差異 4 段階・差分表の型は `SKILL.md` が正。

## 1. アセット書き出しと参照
- **アイコン・ベクター**: SVG として書き出し、React コンポーネント化または静的 import で使う。単色アイコンは `currentColor` を活かしてセマンティックカラーを継承させる。
- **写真・ラスター画像**: Retina 対応のため PNG / WebP の `@2x`（必要に応じてレスポンシブ srcset）で書き出す。書き出し後に解像度が論理サイズの 2 倍になっているか確認する。
- **パス直書き禁止**: `public/` の生パス文字列をコンポーネントへ散らさず、型付き import または生成済みアセットマップ経由で参照する。

## 2. トークン数値照合（Figma ↔ CSS Variables / Tailwind）
- Figma の塗りの HEX / RGBA・角丸・フォントサイズ・行高・字間を、CSS Variables（例: `--color-surface-primary`, `--radius-md`）や Tailwind `@theme` 定義と**数値で照合**する。
- 一致するセマンティックトークンがあれば必ずそれを使う。一致するトークンが無い場合は、コメントに Figma のノード ID と値の根拠を残す。

## 3. フォーム・入力欄の種別表現
- メール・パスワード・電話・数値などの入力欄は、ブラウザ標準の `type`・`inputMode`・`autoComplete`・`enterKeyHint` を積極的に与える。
- 部品が公開する props は `kind`（例: `'text' | 'email' | 'phone' | 'number' | 'password' | 'new-password'`）の 1 つに集約し、複数 boolean の組み合わせで出し分けない。パスワード表示切替は部品内 state とする。

## 4. Playwright による Storybook 画面キャプチャと Figma 見比べ
1. **Figma 画像の用意**: 対象フレームを `get_screenshot` で作業用フォルダへ書き出す（リポジトリには置かない）。
2. **Storybook 側の撮影条件をそろえる**:
   - Storybook を静的ビルド（またはローカル起動）し、対象 Story の `iframe.html?id=<story-id>&viewMode=story` を Playwright で開く。
   - `page.setViewportSize({ width: <フレーム幅>, height: <フレーム高さ> })` で Figma フレームと幅・高さを一致させる（縦に長いフレームは `fullPage: true` またはフレーム高さ指定）。
   - Web フォントと画像の読み込み完了（`await page.evaluate(() => document.fonts.ready)` 等）を待つ。
   - アニメーションは完了状態または Playwright の `animations: 'disabled'` で固定し、カルーセル等は 1 枚目にする。
3. **2 枚のそろえ方**:
   - Figma 画像と実装画像の幅・高さを同じにそろえ（大きい方を縮める）、`NN-figma.png`・`NN-storybook.png` として作業用フォルダに保存する。
   - 左に Figma・右に実装を並べた印なしの並置画像と、`SKILL.md` の差分表をチャットで提示する。
4. **「数えないもの」の事前宣言例（Web）**:
   - OS / ブラウザ間のアンチエイリアスやサブピクセル描画による微小な字形差
   - Figma の `backdrop-filter` / `box-shadow` とブラウザ描画エンジンの軽微なぼかし差（数値一致を確認したうえで除外）

## 5. 回帰用 VRT
- 共通部品を変更したときは、Playwright の `toHaveScreenshot()` 等の既存回帰 VRT を回し、意図しない差分が出ないことを確認する。意図して見た目を変えたときのみスナップショットを更新し、理由をコミットと記録に残す。
