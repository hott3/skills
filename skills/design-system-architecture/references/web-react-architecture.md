# React での画面構成（Presentational と Container の分離）

対象: React（Next.js / Vite 等）の Web アプリで、画面レイアウトを状態管理・データ取得・ルーティングから切り離して組む。
目的・決まり（1〜5）・段階（0〜3）は `SKILL.md` の「画面の構成」が正。本ファイルは React での表し方を書く。

## 1. 単位の対応

| SKILL.md の役割 | React での実装 | 名前の例 |
|---|---|---|
| 表示の単位 | Presentational Component（props と callback のみ。ストア・ルーター・fetch を import しない） | `ItemListView.tsx` |
| つなぎの単位 | Container Component / Page Component（Custom Hook や Store・Router と接続する） | `ItemListPage.tsx` |
| 画面の状態 | Custom Hook（TanStack Query / Zustand / Context 等を束ねて状態と操作を返す） | `useItemList.ts` |
| 表示が受け取る状態の型 | TypeScript の Discriminated Union / Interface | `ItemListState` |
| アプリ全体の状態 | セッション・認証等のグローバル Store / Context | `useSession` |
| データを取る層 | API Client / Repository / Query 定義 | `itemRepository.ts` |

## 2. なぜ 2 つに割るのか

React で画面コンポーネントの中から直接 `useQuery`・`useRouter`・グローバル Store を呼ぶと、Storybook や単体テストのたびに Provider・Router Mock・MSW を毎回組み立てる必要が生じ、段階 0（カタログ先行）で見た目を固められなくなる。

表示の単位（`…View`）を「`state` と `callback` を受け取る純粋なコンポーネント」に切り出せば、Storybook でも Vitest/RTL でも固定オブジェクトを渡すだけで全状態（`default` / `loading` / `empty` / `error`）を即座に再現できる。

## 3. 決まりの表し方

| SKILL.md の決まり | React での表し方 |
|---|---|
| 1 表示は状態管理を読み込まない | `ItemListView.tsx` で Store・Query・Router・`window.location` を import しない。遷移やトースト・モーダル制御も callback（`onSelect`, `onRetry` 等）でつなぎへ返す |
| 2 つなぎが読む画面状態は 1 つ | `ItemListPage` が呼ぶ画面用 Hook は `useItemList()` の 1 つに集約する |
| 3 状態は画面状態の中でまとめる | 認証情報などアプリ全体の状態が要るときは `useItemList` 内で `useSession` を読み、`ItemListState` に合成して返す。アコーディオン開閉や入力フォーカスなど部品内完結の状態は部品内の `useState` に置く |
| 4 状態の型をそのまま使う | `useItemList` の戻り値の `state` 型を `ItemListView` の props の `state` 型と完全一致させる（変換アダプタを画面ごとに量産しない） |
| 5 再描画は任せる | 最初から細かい `useMemo` / `React.memo` や Store 分割をしない。計測して遅い所だけ手当てする |

## 4. 段階ごとのコード

### 段階 0: カタログで作る（状態管理・通信はまだ登場しない）
```tsx
// ItemListState.ts
export type ItemListState =
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'empty' }
  | { status: 'ready'; items: ReadonlyArray<{ id: string; name: string }>; selectedId: string | null };

// ItemListView.tsx（Store / Router / fetch を import しない）
export interface ItemListViewProps {
  state: ItemListState;
  onSelect: (id: string) => void;
  onRetry: () => void;
}

export function ItemListView({ state, onSelect, onRetry }: ItemListViewProps) {
  // state.status に応じてレイアウトを組み立てるだけ
}
```

### 段階 1: つなぎを置く
```tsx
// ItemListPage.tsx（まだ固定値。ルーティングに載せて画面として開ける状態にする）
export function ItemListPage() {
  return (
    <ItemListView
      state={{ status: 'empty' }}
      onSelect={() => {}}
      onRetry={() => {}}
    />
  );
}
```

### 段階 2: 画面の状態とデータをつなぐ
```tsx
// useItemList.ts
export function useItemList() {
  // Query / Repository を読んで ItemListState を組み立て、操作関数と一緒に返す
  return { state, select, retry };
}

// ItemListPage.tsx（ItemListView は段階 0 のまま無変更）
export function ItemListPage() {
  const { state, select, retry } = useItemList();
  return <ItemListView state={state} onSelect={select} onRetry={retry} />;
}
```

### 段階 3: アプリ全体の状態も読む（要る画面だけ）
- 変更するのは `useItemList.ts` の中だけ（内部で `useSession()` 等を読んで `ItemListState` に含める）。`ItemListView` も `ItemListPage` も変更しない。

## 5. カタログとテストでの使い方
- Storybook では `ItemListView` に各 `status` のフィクスチャを渡すだけで全状態を表示できる（Provider も MSW も不要）。
- 単体テスト（Vitest + React Testing Library）では `ItemListView` を直接 `render` し、クリック時の `onSelect` 発火や状態ごとの表示・アクセシビリティロールを検証する。
- `useItemList` のロジックテストは `renderHook` で独立して書く。

## 6. つまずき集
- **Next.js App Router の Server Components との併用**: Server Component（`page.tsx`）で初期データを取得し、Client Component のつなぎ（`ItemListPage`）または直接 `ItemListView` へ渡す構造にすると、同様にカタログとテストの分離を保てる。
- **`<Link>` の扱い**: ルーター専用 `Link` が Storybook で動く環境ならそのまま使ってよいが、モックが重い場合は `onNavigate` callback または注入可能な Link コンポーネントで切り離す。
