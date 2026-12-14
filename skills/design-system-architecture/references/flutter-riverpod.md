# Flutter + Riverpod での画面の構成（表示のクラスとつなぎのクラス）

対象: Flutter のアプリで、状態管理に Riverpod を使うときの画面の組み方。
一次情報: https://docs.flutter.dev/app-architecture/guide ・ https://docs.flutter.dev/app-architecture/case-study/ui-layer
目的・決まり（1〜5）・段階（0〜3）は `SKILL.md` の「画面の構成」が正。本ファイルは Flutter + Riverpod での表し方を書く。

## 1. クラスの対応

| SKILL.md の役割 | Flutter + Riverpod | 名前の例 |
|---|---|---|
| 表示の単位 | `StatelessWidget`（部品内状態が要るときは `StatefulWidget`）。Riverpod を import しない | `ItemListView` |
| つなぎの単位 | `ConsumerWidget`。`ref` を使うのはこのクラスだけ | `ItemListPage` |
| 画面の状態 | `Notifier`（非同期なら `AsyncNotifier`）とその provider | `ItemListNotifier`・`itemListProvider` |
| 表示が受け取る状態の型 | イミュータブルなクラス | `ItemListState` |
| アプリ全体の状態 | 画面横断の `Notifier` とその provider | `sessionProvider` |
| データを取るクラス・業務の決まり | ユースケース・リポジトリのクラス | `ItemRepository` |

- Flutter 公式の MVVM の View 1 クラス（`…Screen`）を、Riverpod では「つなぎ（`…Page`）＋表示（`…View`）」の 2 クラスで表す。

## 2. なぜ 2 つのクラスに割るのか

Riverpod は `ref.watch` でウィジェットの中から状態を取りに行くため、`ProviderScope` と Notifier がない場所（カタログ・単体テスト）でそのまま表示できない。
カタログ側で provider を差し替える案は、Notifier の型が先に無いと段階 0 から始められないため採らない。レイアウトを `ref` を呼ばない表示のクラスに切り出し、残った取得部分をつなぎのクラスにする。

## 3. 決まりの表し方

| SKILL.md の決まり | Flutter + Riverpod での表し方 |
|---|---|
| 1 表示は状態管理を読み込まない | 表示のクラスとその部品ファイルで Riverpod を import しない。遷移・ダイアログ・通知は `VoidCallback`・`ValueChanged<T>` で返し、つなぎのクラス（および `ref.listen`）で実行する |
| 2 つなぎが読む画面状態は 1 つ | つなぎの `ref.watch` はその画面の provider 1 つだけ。操作は `ref.read(provider.notifier)` のメソッドを callback に渡す |
| 3 状態は画面状態の中でまとめる | アプリ全体の状態が要るときは Notifier の `build` 内で `ref.watch(sessionProvider)` を読んで画面状態に入れる。開閉・フォーカス等の部品内状態は `StatefulWidget`（または hooks）に置く |
| 4 状態の型をそのまま使う | `Notifier<ItemListState>` のように表示が受け取る型をそのまま型引数にする |
| 5 描き直しは任せる | 下記「6. 描き直し」を参照 |

## 4. 段階ごとのコード

### 段階 0: カタログで作る（Riverpod 未登場）
```dart
class ItemListState {
  const ItemListState({required this.items, this.selectedId});
  final List<Item> items;
  final String? selectedId;
}

class ItemListView extends StatelessWidget {
  const ItemListView({super.key, required this.state, required this.onSelect});
  final ItemListState state;
  final ValueChanged<String> onSelect;

  @override
  Widget build(BuildContext context) {
    // state の値を並べるだけ
  }
}
```

### 段階 1: つなぎのクラスを置く
```dart
class ItemListPage extends StatelessWidget {
  const ItemListPage({super.key});

  @override
  Widget build(BuildContext context) {
    return ItemListView(
      state: const ItemListState(items: []),
      onSelect: (_) {},
    );
  }
}
```

### 段階 2: 画面の状態とデータをつなぐ
```dart
class ItemListNotifier extends Notifier<ItemListState> {
  @override
  ItemListState build() {
    // Repository から読んで ItemListState を作る
  }
  void select(String id) { ... }
}

final itemListProvider =
    NotifierProvider<ItemListNotifier, ItemListState>(ItemListNotifier.new);

class ItemListPage extends ConsumerWidget {
  const ItemListPage({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final state = ref.watch(itemListProvider);
    final notifier = ref.read(itemListProvider.notifier);
    return ItemListView(state: state, onSelect: notifier.select);
  }
}
```

### 段階 3: アプリ全体の状態も読む（要る画面だけ）
- 変わるのは `ItemListNotifier.build()` の中だけ（`final session = ref.watch(sessionProvider);`）。`ItemListView` と `ItemListPage` は段階 2 のまま。

## 5. カタログとテストでの使い方
- Widgetbook でも `testWidgets` でも、`ItemListView` に固定の `ItemListState` を渡すだけ（`ProviderScope` 不要）。
- `Notifier` のテストは `ProviderContainer` で別に書く。つなぎのクラスは配線だけなので厚いテストは不要。

## 6. 描き直し
- 状態更新でつなぎの `build` が呼ばれても、Flutter が差分更新するため、描き直し単位で Notifier を分割しない。
- 実際に遅い箇所が見つかったときだけ、`const` 化、`ref.watch(provider.select(...))`、重い部分のウィジェット分離で手当てする。
