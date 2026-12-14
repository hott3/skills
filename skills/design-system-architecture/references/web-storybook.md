# Storybook（Web: React + CSS Variables / Tailwind）の使い方と Story 基準

対象: React ベースの Web アプリで、UI コンポーネントや画面の状態を画面遷移・API 通信なしに単体表示・確認する。
原則（P1〜P7）とユースケース基準（①②③）は `SKILL.md` が正。本ファイルはそれを Storybook + CSS Variables / Tailwind で表す手段を書く。

## 1. 構成

### 置き場所
- モノレポでは UI パッケージ（例: `packages/ui`）またはアプリ配下（例: `apps/web`）に `.storybook/` を置き、複数アプリを 1 カタログで扱うときは専用カタログアプリ（例: `apps/ui-book`）から各パッケージを参照する。
- Story ファイルはコンポーネントと同じ場所（コロケーション: `PrimaryButton.stories.tsx`）か、カタログ専用フォルダに **1 部品 1 ファイル**で置く。PJ 既存の配置に従う。

### 構造（SKILL.md P4）を Storybook（CSF3）で表す

| 構造 | Storybook の表現 | 例 |
|---|---|---|
| プロダクト・アプリ | `meta.title` の第 1 セグメント | `'AppA/...'` |
| 種別と機能単位 | `meta.title` の `/` 区切り階層 | `'AppA/pages/login'`・`'AppA/widgets/atoms'` |
| 画面・部品 | `meta.title` の末尾 + `meta.component` | `title: 'AppA/pages/login/LoginView'`, `component: LoginView` |
| デザイン 1 枚（画面） | Story の export 名または `name` | `name: 'login__LoginScreen-loading'`（P5 の API 名） |
| 部品ユースケース | Story の export 名・`name` | `Default`（`name: 'デフォルト'`）等 |
| スタイル・トークン | CSS Variables（`:root` / `[data-theme]`）・Tailwind `@theme` + Storybook decorator | `ThemeDecorator` / `withThemeByDataAttribute` |

```tsx
// デザイン: ResetSheet (node 12:34)
const meta = {
  title: 'AppA/pages/login/LoginView',
  component: LoginView,
  parameters: { layout: 'fullscreen' },
} satisfies Meta<typeof LoginView>;
export default meta;

export const ResetSheetDefault: StoryObj<typeof meta> = {
  name: 'login__ResetSheet-default',
  args: { state: resetSheetFixture, onClose: fn() },
};
```

### preview.ts の基本形
- グローバル CSS（reset・Tailwind・CSS Variables 定義・Web フォント）を `.storybook/preview.ts` で必ず読み込む。
- テーマ切替（ライト/ダーク、アプリ A/B）は `globalTypes` または `@storybook/addon-themes` で `data-theme` / class を切り替える。
- `viewport` パラメータの先頭・既定値を Figma の基準画面幅（例: 390px / 1440px）に合わせる。
- Proactive モードでは `@storybook/addon-a11y` を組み込み、Story 単位で axe-core の違反を常時可視化する。

### 起動とビルド
```bash
pnpm storybook        # 開発サーバー起動
pnpm build-storybook  # 静的ビルド（Playwright VRT や配信用）
```

## 2. Story の基準

### 2-1. 基本セット
- `SKILL.md` の ①②③ を CSF3 の Story として作成する。
  - ① `Default`（`name: 'デフォルト'`）: 見た目が変わる全 props を `argTypes` で操作可能にする。初期値は既定値と同じ。
  - ② `Variants`（`name: '見え方の一覧'`）: 状態・サイズ・色バリアントを並べて比較。各要素に何の違いかを示すラベル文字を添える。
  - ③ `EdgeAndDefaults`（`name: '引数の挙動確認'`）: 未指定 vs 明示、null/undefined/空文字、`disabled` と色指定の併用など。

### 2-2. Controls（argTypes）の基準

| props の型 | control | 範囲・選択肢 |
|---|---|---|
| 文字列 | `'text'` | 実際に使われそうな短い文言 |
| 真偽 | `'boolean'` | 既定値と同じ |
| 数値（寸法・余白等） | `{ type: 'range', min, max, step }` | 実使用値〜約 2 倍まで |
| Union / 列挙 | `'select'` または `'radio'` | すべての値 |
| トークン色（例外時） | `'select'`（`options` + `mapping`） | CSS 変数名 / セマンティックトークン名で表示（カラーピッカーで任意 HEX を直入れさせない） |
| コールバック | `fn()`（Controls 非表示） | `action` で発火確認のみ |

### 2-3. ラベル（P3 の表現）
- `argTypes.<prop>.name` を **「言葉（propName）」** の形にする（例: `'読み込み中（isLoading）'`、`'押せる（disabled）'`）。
- 言葉は見え方の意味（直訳しない）、全角括弧内はソースの prop 名と一字一句同じにする。

### 2-4. 状態の見せ方
- 無効状態（`disabled`）やフォーカス・ホバー状態を確認できるようにする。
- Proactive モードでは、長文折り返し・0 件・画像読み込み失敗・`prefers-reduced-motion` の確認 Story（または Controls）も用意する。

### 2-5. 背景・テーマ・入れ物（コンテナ制約）を合わせる

| 部品の性質 | 起きること | Story での置き方 |
|---|---|---|
| 親幅 100% 依存（`w-full`・フォーム・カード内要素） | `centered` 配置だと幅が縮んで崩れる | 実際の幅を再現するラッパー（例: `max-w-[390px] w-full`）で包む |
| 背景と同系色の部品（入力欄・区切り帯等） | 白背景に直接置くと境界が見えない | 実際の配置先の背景（`bg-[var(--surface-base)]` やカード内）の decorator で包む |
| 画面全体レイアウト（`min-h-screen`・sticky ヘッダー） | デフォルトの余白（`padded`）で位置がずれる | `parameters: { layout: 'fullscreen' }` を指定 |
| 制御コンポーネント（`value` + `onChange`） | Controls のみだと入力や切替が動かない | `render` 内で `useState` の薄いラッパーを置き、操作して確認できるようにする |

## 3. 確認の手順
1. 型チェック・lint・単体テストを通す。
2. Storybook を起動し、全 Story を開いて目視確認する（テーマ切替・Viewport 切替・Controls 操作・Proactive 時は a11y パネルも確認）。
3. 確認した Story と状態を記録に残す。

### ブラウザ確認のコツ
- 特定 Story を直接開く URL: `http://localhost:<ポート>/iframe.html?id=<story-id>&viewMode=story`（VRT や Playwright 撮影でもこの `iframe.html` を使う）。
- URL パラメータ `&args=isLoading:true;size:lg` で Controls の値を直接指定できる。

## 4. つまずき集

| 症状 | 原因と対処 |
|---|---|
| Tailwind のクラスが Storybook だけ効かない | `.storybook/preview.ts` でグローバル CSS を import していない、または Tailwind の content スキャン対象に `*.stories.tsx` が含まれていない |
| CSS Variables が `undefined` になり色が透明になる | テーマを付与するクラス・`data-theme` 属性が Storybook の `preview-body` / decorator に当たっていない |
| Web フォントがシステムフォントにフォールバックする | `.storybook/preview-head.html` または `staticDirs` でフォントファイル・`@font-face` を読み込めていない |
| Next.js の `next/image` や `next/navigation` で Story が落ちる | 表示コンポーネントがフレームワーク固有機能に直接依存している（`web-react-architecture.md` に従い切り離すか、Storybook の framework 統合・mock を設定する） |
| 固定幅・`position: fixed` のモーダルが Docs タブで画面を覆う | `parameters: { docs: { story: { inline: false, iframeHeight: 500 } } }` を指定する |

## 5. Story の完成チェック
- [ ] `component-driven-ui` の対応表の全 props がいずれかの Story で確認できる
- [ ] 基本セット ①② があり、該当 props には ③ がある
- [ ] 見た目が変わる props はすべて Controls で変えられ、初期値が既定値と同じ
- [ ] ラベルが「言葉（propName）」の形になっている
- [ ] ダミー値のみで動き、ストア・API・ルーターに依存していない
- [ ] 背景・テーマ・コンテナ幅が実際の置き方と合っている
- [ ] 型チェック・テストが通り、ブラウザで全 Story を開いて確認した
