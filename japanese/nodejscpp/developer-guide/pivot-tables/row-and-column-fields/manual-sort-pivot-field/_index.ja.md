---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for Node.js via C++ を使用して、相対的な移動、絶対位置、項目の交換、親ノード内の移動により、PivotTable のフィールド項目を手動で並べ替えます。
keywords: Aspose.Cells, Node.js via C++, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ja/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel では、ユーザーが PivotTable フィールドの項目をドラッグして任意の位置に配置できます。カスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for Node.js via C++ 26.11 では、手動で項目順序を設定するための現在の API がいくつか提供されています。
- `PivotItem.move(int offset)` は、相対的な位置数だけ項目を上下に移動します。
- `PivotItem.position` は、項目の 0 基準の位置を取得または設定します。
- `PivotItemCollection.swapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を入れ替えます。
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` は、行または列領域に複数のフィールドが入れ子になっている場合に、親ノード内で項目を移動します。
フィールド項目は、そのフィールドの `getPivotItems()` コレクションを通じて取得します。たとえば、`productField.getPivotItems().get("cherry")` は `product` フィールドの `cherry` 項目を返します。
手動順序は、フィールドが自動的にソートされていない限り保持されます。項目順序を変更すると、PivotTable の項目コレクションが更新されます。`pivotTable.calculateData()` を呼び出すと、表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
次のメンバーは廃止予定であり、新規コードで使用すべきではありません。
- `PivotItem.positionInSameParentNode` は廃止予定です。親ノード内で項目を移動するには `pivotTable.moveItem(PivotFieldType, string[], bool, int)` を使用してください。
- `PivotItem.move(int offset, bool isSameParent)` は廃止予定です。その他の移動には現在の 1 引数版 `PivotItem.move(int)` を、親ノード内の移動には `pivotTable.moveItem(...)` を使用してください。
- `PivotItem.index` は廃止予定です。`PivotItem.position` を使用してください。
- `PivotItemCollection.changeitemsOrder(int, int)` は廃止予定です。`PivotItemCollection.swapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度フィールドは、**高、中、低** のようなビジネス順序で表示したい場合があります。これはアルファベット順でもソース順でもありません。
- レポートが会社固有の順序（販売地域や会計年度の月順など）に従う必要がある場合。
- 1 つだけ項目が誤って配置されている場合（たとえば、先頭または末尾に配置すべき新規項目）、その項目だけを移動する方がフィールド全体をソートするより効率的です。
- 行領域に 2 つのフィールドが入れ子になっており、内側フィールドの項目が外側グループの一部として別の順序を必要とする場合。

## **相対オフセットで項目を移動する**
`PivotItem.move(int offset)` は、現在の位置から相対的に項目の位置を変更します。
- 負のオフセットは項目を上に移動します。
- 正のオフセットは項目を下に移動します。
- `0` のオフセットは項目をそのままにします。
- オフセットが最初または最後の位置を超える場合、例外はスローされず、項目は境界で止まります。
以下のサンプルデータを使用した例です。各例は単独で完結するプログラムで、サンプルデータを再作成し、独自のワークブックと PivotTable を作成します。他の例に依存しません。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
相対オフセットで項目を移動する手順:
1. ワークブックを作成し、`A1:C6` に上記サンプルデータを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` の結果を `PivotTable` 変数に代入して、PivotTable を直接作成します。
3. `addFieldToArea` を使用して `product` を行領域に、`amount` をデータ領域に追加し、`pivotTable.calculateData()` を呼び出します。
4. `pivotTable.getRowFields().get(0)` で `product` フィールドを取得します。
5. `productField.getPivotItems().get("cherry").move(-4)` で `cherry` を最上位に移動します。
6. `productField.getPivotItems().get("banana").move(2)` で `banana` を下方向に 2 つ移動します。
7. 再度 `pivotTable.calculateData()` を呼び出し、PivotTable 範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `productField.getPivotItems().get("banana").position` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。`banana` の 0 基準の位置は `4` です。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **項目の絶対位置を設定する**
`PivotItem.position` は、フィールド内すべての項目の中での位置を表す 0 基準の整数プロパティです。位置を代入すると項目はその位置に移動し、元と新の位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われます。最後の有効位置を超える値は最後の位置として扱われます。
`PivotField.getItems()` は現在の順序で項目のキャプションを列挙します。`PivotField.getOriginalItems()` はソース順序を保持し、現在の順序と元の順序を比較できます。
絶対位置を設定する手順:
1. ワークブックを作成し、共通サンプルデータを入力して PivotTable を作成します。
2. `addFieldToArea` で `product` を行領域に、`amount` をデータ領域に追加し、PivotTable を計算します。
3. `product` フィールドとその `cherry` 項目を取得します。
4. `cherry` の初期位置（`4`）を読み取り、出力します。
5. `cherry.setPosition(0)` を実行します。
6. `productField.getPivotItems().get("apple").position = 4` を実行します。
7. `pivotTable.calculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. `cherry` の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、`cherry` の最終位置は `0` です。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **2 つの項目を入れ替える**
`PivotItemCollection.swapItem(int index1, int index2)` は、1 回の呼び出しで 2 つの項目を交換します。これは `swapItem` の唯一のオーバーロードです。
両引数はフィールドの現在の順序における 0 基準の位置です。元のソースデータのインデックスではありません。コレクション外のインデックスは普通の `Error` をスローします。同じインデックスを 2 回指定した場合、順序は変更されません。
項目を交換する手順:
1. ワークブックを作成し、共通サンプルデータを入力し、`product` を行領域、`amount` をデータ領域に配置した PivotTable を作成します。
2. PivotTable を計算し、`productField.getPivotItems()` を `PivotItemCollection` として取得します。
3. `productField.getPivotItems().swapItem(0, 4)` で位置 `0` と `4` を交換します。
4. `productField.getPivotItems().swapItem(1, 3)` で位置 `1` と `3` を交換します。
5. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **親ノード内で項目を移動する**
行または列領域に複数のフィールドが入れ子になっている場合、内側フィールドの各項目は上位に表示される親項目に属します。`PivotItem.move` と `PivotItem.position` は親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えるため、親ノードを跨いだ相対オフセット `1` は別ノードの項目をスキップする可能性があります。
`pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` を使用して、親ノード内で項目の順序を変更します。
- `region` はフィールド領域を示し、`AsposeCells.PivotFieldType.Row` または `AsposeCells.PivotFieldType.Column` のいずれかです。
- `nodes` は外側項目から移動対象項目までのキャプションのパスです。
- `fruit`, `cherry` のようなパスは `fruit` ノード内の `cherry` を指します。
- 1 つのキャプションだけのパスは外側フィールドの項目を指します。
- `absolute` が `true` の場合、`offset` はノード内の対象位置を示します：`0` が最初、負の値が最後、最大位置を超えると最後に止まります。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動させます。
- 項目は決して親ノードを離れません。
- オフセットまたは対象位置が最初・最後の兄弟を超える場合、その境界で止まります。
- 指定されたフィールドの項目をパスが特定できない場合、順序は変更されません。
`pivotTable.moveItem` はこのメソッド唯一のオーバーロードです。
入れ子になった行フィールドノード内で項目を並べ替える手順:
1. ワークブックを作成し、`A1:C6` に共通サンプルデータを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `addFieldToArea` を使用して `category` を先に、続いて `product` を行領域に追加し、`amount` をデータ領域に追加します。
4. `pivotTable.calculateData()` を呼び出します。
5. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)` で `fruit` ノード内の `cherry` を最初の位置へ移動します。
6. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)` で `vegetable` ノード内の `potato` を 1 つ上に移動します。
7. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)` で外側の `vegetable` ノード自体を最上位に移動します。
8. 再度 `pivotTable.calculateData()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `new AsposeCells.Workbook("outputManualSortInNode.xlsx")` でそのワークブックを再読み込みします。
12. 再読み込みした PivotTable を取得し、`calculateData()` を呼び出してラベルを再度取得し、保存と再読み込み後も手動順序が維持されていることを示すために出力します。
再読み込み前後の表示ラベルシーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手動順序は、フィールドが自動ソートされていない間に適用されます。`PivotField.sortBy(SortOrder.Ascending)` または `PivotField.sortBy(SortOrder.Descending)` を呼び出すと手動順序は上書きされます。`PivotField.sortBy(SortOrder.Natural)` を呼び出すと手動順序に戻ります。
列フィールドでも行フィールドと同様に `pivotTable.moveItem` を使用します。例として、`pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` は `Q2` を直前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/nodejs-cpp/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-cpp/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}