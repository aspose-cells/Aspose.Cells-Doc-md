---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for Node.js via Java で相対的な移動、絶対位置、項目の入れ替え、親ノード内の移動を使用して PivotTable フィールド項目を手動で並べ替える方法を説明します。
keywords: Aspose.Cells, Node.js via Java, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ja/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel では、ユーザーはピボットテーブル フィールドの項目を任意の位置にドラッグして並べ替えることができます。作成されたカスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for Node.js via Java 26.11 は、手動で項目順序を設定するための複数の最新 API を提供します。
- `PivotItem.move(int offset)` は、項目を相対的な位置数だけ上または下に移動します。
- `PivotItem.getPosition` と `PivotItem.setPosition(int)` は、項目のゼロベース位置を取得および設定します。
- `PivotItemCollection.swapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を入れ替えます。
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` は、行領域または列領域に複数のフィールドが入れ子になっている場合に、親ノード内で項目を移動します。
フィールド項目はフィールドの `getPivotItems()` コレクションを介してアクセスします。たとえば、`productField.getPivotItems().get("cherry")` は `product` フィールドの `cherry` 項目を返します。
手動順序は、フィールドが自動的にソートされていない間は保持されます。項目順序を変更すると PivotTable の項目コレクションが更新され、`pivotTable.calculateData()` を呼び出した後に表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止予定であり、新しいコードでは使用しないでください。
- `PivotItem.getPositionInSameParentNode` は廃止予定です。親ノード内で項目を移動するには `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` を使用してください。
- `PivotItem.move(int offset, boolean isSameParent)` は廃止予定です。その他の移動には現在の 1 引数バージョン `PivotItem.move(int)` を、親ノード内の移動には `pivotTable.moveItem(...)` を使用してください。
- `PivotItem.getIndex` は廃止予定です。`PivotItem.getPosition` を使用してください。
- `PivotItemCollection.changeitemsOrder(int, int)` は廃止予定です。`PivotItemCollection.swapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度のフィールドは、**高、中、低** のようにビジネス順序で表示したい場合があります。これはアルファベット順でもソース順でもありません。
- レポートは、営業エリアや会計年度順のように固定された企業順序に従う必要があります。
- 1 つだけ項目が誤った位置にある場合（例: 先頭または末尾に追加された新項目）には、フィールド全体をソートするよりもその項目だけを移動した方が効率的です。
- 行領域に 2 つのフィールドが入れ子になっており、内部フィールドの項目が外側グループ内で別の順序になる必要がある場合。

## **相対オフセットで項目を移動する**
`PivotItem.move(int offset)` は、現在の位置から相対的に項目の位置を変更します。
- 負のオフセットは項目を上に移動します。
- 正のオフセットは項目を下に移動します。
- `0` のオフセットは項目を現在の位置に留めます。
- オフセットが先頭または末尾を超える場合、例外はスローされずにその境界で止まります。
以下のサンプル データを使用します。各例は単独で実行可能な完全なプログラムで、`aspose.cells` パッケージを `require("aspose.cells")` で読み込み、サンプル データを再作成し、独自のワークブックと PivotTable を作成します。他の例に依存しません。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
項目を相対オフセットで移動する手順:
1. ワークブックを作成し、セル `A1:C6` に上記サンプル データを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` の戻り値を `PivotTable` 変数に代入して PivotTable を直接作成します。
3. `addFieldToArea` を使用して `product` を行領域に、`amount` をデータ領域に追加し、`pivotTable.calculateData()` を呼び出します。
4. `pivotTable.getRowFields().get(0)` を介して `product` フィールドを取得します。
5. `productField.getPivotItems().get("cherry").move(-4)` で `cherry` を先頭に移動します。
6. `productField.getPivotItems().get("banana").move(2)` で `banana` を下に 2 つ移動します。
7. 再度 `pivotTable.calculateData()` を呼び出し、PivotTable 範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `productField.getPivotItems().get("banana").getPosition()` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。`banana` のゼロベース位置は `4` です。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **項目の絶対位置を設定する**
`PivotItem.getPosition` と `PivotItem.setPosition(int)` は、項目がフィールド内のすべての項目の中で占めるゼロベース位置プロパティを読み書きします。位置を設定するとその位置に項目が移動し、古い位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われ、最後の有効位置を超える値は最後の位置として扱われます。
`PivotField.getItems()` は現在の順序で項目キャプションを列挙し、`PivotField.getOriginalItems()` はソース順序を保持するため、現在の順序と元の順序を比較できます。
絶対位置を設定する手順:
1. ワークブックを作成し、共通サンプル データを入力して PivotTable を作成します。
2. `addFieldToArea` で `product` を行領域に、`amount` をデータ領域に追加し、PivotTable を計算します。
3. `product` フィールドとその `cherry` 項目を取得します。
4. `cherry` の初期位置を読み取り、出力します（この位置は `4` です）。
5. `cherry.setPosition(0)` で `cherry` を最初の位置に設定します。
6. `productField.getPivotItems().get("apple").setPosition(4)` で `apple` を最後の位置に設定します。
7. `pivotTable.calculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. `cherry` の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、`cherry` の最終位置は `0` です。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **2 つの項目を入れ替える**
`PivotItemCollection.swapItem(int index1, int index2)` は、1 回の呼び出しで 2 つの項目を交換します。これは `SwapItem` の唯一のオーバーロードです。
両方の引数はフィールドの現在の順序におけるゼロベース位置であり、元のソースデータのインデックスを指すものではありません。コレクション外のインデックスは `java.lang.IndexOutOfBoundsException` をスローします。同じインデックスを 2 回指定すると順序は変更されません。
項目を入れ替える手順:
1. ワークブックを作成し、共通サンプル データを入力して `product` を行領域、`amount` をデータ領域に設定した PivotTable を作成します。
2. PivotTable を計算し、`productField.getPivotItems()` を `PivotItemCollection` として取得します。
3. 位置 `0` と `4` を入れ替えます。
4. 位置 `1` と `3` を入れ替えます。
5. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的に表示された順序は `cherry potato carrot banana apple` です。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **親ノード内で項目を移動する**
行領域または列領域に複数のフィールドが入れ子になっている場合、内側フィールドの各項目は上位に表示されている親項目に属します。`PivotItem.move` と `PivotItem.getPosition` は親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えるため、相対オフセット `1` は別のノードに属する項目をスキップする可能性があります。
`pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` を使用して、親ノード内で項目を順序付けします。
- `region` はフィールド領域を識別し、`AsposeCells.PivotFieldType.ROW` または `AsposeCells.PivotFieldType.COLUMN` のいずれかです。
- `nodes` は外側項目から対象項目までのキャプション パスを表す文字列配列です。
- `["fruit", "cherry"]` のようなパスは `fruit` ノード内の `cherry` を指します。
- 1 つだけのキャプションを含むパスは外側フィールドの項目を表します。
- `absolute` が `true` の場合、`offset` はノード内での目標位置を示します。`0` が最初の位置、負の値は最後の位置、最終位置を超える値は最後に止まります。
- `absolute` が `false` の場合、`offset` は相対的な移動数です。負の値は項目を上に移動させます。
- 項目は決して親ノードを離れません。
- 位置または目標位置が最初または最後の兄弟を超えると、その境界で止まります。
- 指定されたフィールドに項目が存在しないパスが与えられた場合、順序は変更されません。
`pivotTable.moveItem` はこのメソッド唯一のオーバーロードです。
入れ子になった行フィールド ノード内で項目を再配置する手順:
1. ワークブックを作成し、`A1:C6` に共通サンプル データを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `addFieldToArea` を使用してまず `category`、次に `product` を行領域に、`amount` をデータ領域に追加します。
4. `pivotTable.calculateData()` を呼び出します。
5. `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)` で `fruit` ノード内の `cherry` を最初の位置に移動します。
6. `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)` で `vegetable` ノード内の `potato` を 1 つ上に移動します。
7. `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)` で外側の `vegetable` ノード自体を先頭に移動します。
8. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `new AsposeCells.Workbook("outputManualSortInNode.xlsx")` でそのワークブックを再読み込みします。
12. 再読み込みした PivotTable を取得し、`calculateData()` を呼び出してラベルを再度取得し、手動順序が保存と再読み込みを経ても維持されていることを示すために出力します。
再読み込み前後の表示されたラベル シーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手動順序はフィールドが自動的にソートされていない間に適用されます。`PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` または `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` を呼び出すと手動順序は上書きされます。`PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` を呼び出すと手動順序に戻ります。
列フィールドも行フィールドと同様に `pivotTable.moveItem` を使用します。例として、`pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` は `Q2` を直前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/nodejs-java/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-java/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}