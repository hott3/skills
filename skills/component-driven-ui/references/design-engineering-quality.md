# デザインエンジニアリング品質基準（Proactive モード用）

読む条件: `design-system-architecture` で **Proactive モード** を選択しているときに、コンポーネントの設計・実装・レビューで必ず適用する。
Web（React / CSS / Tailwind）と Flutter の両方で対等に品質を担保する。

## 1. アクセシビリティ（a11y）

| 観点 | Web（React / CSS） | Flutter |
|---|---|---|
| セマンティクス | 役割に合ったネイティブ要素（`<button>`, `<a>`, `<label>`, `<nav>` 等）を使う。`<div>` に `onClick` を付けない。必要時のみ ARIA（`aria-label`, `aria-expanded`, `aria-live`）を補う | `Semantics` / `MergeSemantics` / `ExcludeSemantics` で意味・ラベル・ボタン/見出しロール・無効状態を適切に伝える |
| コントラスト比 | 通常テキスト 4.5:1 以上、大テキスト・UI 部品境界 3:1 以上（WCAG AA 基準） | 同左（トークン設計時点で検証） |
| キーボード・フォーカス | `Tab` / `Shift+Tab` / `Enter` / `Space` / `Esc` で操作可能。`:focus-visible` で明確なフォーカスリングを出す（`outline: none` のみで消さない） | `FocusNode`・`FocusTraversalOrder`・キーボードショートカット対応、フォーカス時の視覚フィードバック |
| タップ・クリック領域 | 最小 44×44px 目安（見た目が小さくても擬似要素や padding でヒット領域を確保） | 最小 48×48dp 目安（`MaterialTapTargetSize` / `ConstrainedBox` 等） |
| フォーム・エラー通知 | `<label htmlFor>` 紐づけ、`aria-invalid`・`aria-describedby` でエラー文言を関連付け、`autocomplete` / `inputMode` を設定 | `AutofillGroup`・`autofillHints`・`textInputAction`・`keyboardType`、エラー文の読み上げ配慮 |

## 2. レスポンシブ・エッジケース耐性

- **長文耐性**: 1 行想定のラベル・ボタン・タイトルに長い文言（日本語 30 文字や折り返せない英数連続文字列）が入ったとき、省略（`truncate` / `TextOverflow.ellipsis`）か折り返しかを設計し、横溢れ（`RIGHT OVERFLOWED` / 横スクロール発生）を防ぐ。
- **0 件・極端なデータ**: リスト 0 件、画像欠損（fallback 表示）、数値 0・負数・桁数大（例: 999+）でも崩れない。
- **画面幅の揺れ**: 狭いモバイル幅（320〜375px）からデスクトップ幅まで、親コンテナの幅が変わっても部品単体が破綻しない。
- **文字サイズ拡大**: OS / ブラウザの文字サイズ拡大（Web の `rem` 基準、Flutter の `MediaQuery.textScaler`）で文字が切れたり重なったりしないか確認する。

## 3. インタラクション・マイクロインタラクション・モーション

- **全状態の視覚フィードバック**: インタラクティブ部品は `default` だけでなく、`hover`・`focus-visible`・`active`（押下中）・`disabled`・`loading` の見え方を一貫して定義する。
- **自然なトランジション**: 状態変化はスタイル層の Animation トークン（時間・イージング）を使い、唐突な切り替わりや過剰な演出を避ける。
- **Reduced Motion 配慮**:
  - Web: `@media (prefers-reduced-motion: reduce)`（Tailwind なら `motion-reduce:`）で大きな移動・ループアニメーションを抑制・即時切替にする。
  - Flutter: `MediaQuery.disableAnimationsOf(context)` を確認し、アニメーションを短縮・省略する。

## カタログでの検証項目（Proactive モード追加分）
- Storybook（`@storybook/addon-a11y` 等）や Widgetbook で、長文・狭い幅・無効・フォーカス状態・reduced-motion の各ケースを確認してから完了とする。
