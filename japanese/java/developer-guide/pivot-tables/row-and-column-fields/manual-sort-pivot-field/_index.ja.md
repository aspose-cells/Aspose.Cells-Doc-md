---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for Java を使用して、相対オフセット、絶対位置、項目の交換、親ノード内の移動により、PivotTable フィールド項目を手動でソートします。
keywords: Aspose.Cells, Java, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /ja/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel では、ユーザーが PivotTable フィールドの項目を任意の位置にドラッグできます。その結果得られるカスタム順序は、ソース順やアルファベット順のどちらとも異なる場合があります。
Aspose.Cells for Java 26.11 は、手動項目順序を設定するための最新の API をいくつか提供しています：
- `PivotItem.move(int offset)` は、項目を相対的な位置数だけ上または下に移動します。
- `PivotItem.getPosition()` は取得し、`PivotItem.setPosition(int)` はフィールド内の項目の 0 ベース位置を設定します。
- `PivotItemCollection.swapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を交換します。
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` は、行または列領域に複数のフィールドが入れ子になっている場合に、項目を親ノード内で移動します。
フィールド項目は、そのフィールドの `PivotItems` コレクションを介してアクセスします。たとえば、`productField.getPivotItems().get("cherry")` は `product` フィールドの `cherry` 項目を返します。
手動順序は、フィールドが自動的にソートされていない間は尊重されます。項目順序を変更すると PivotTable の項目コレクションが更新されます。`pivotTable.calculateData()` を呼び出すと、表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止されており、新しいコードでは使用しないでください：
- `PivotItem.getPositionInSameParentNode()` は廃止されました。親ノード内で項目を移動するには `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` を使用してください。
- `PivotItem.move(int offset, boolean isSameParent)` は廃止されました。その他のすべての移動には現在の 1 引数 `PivotItem.move(int)` を使用し、親ノード内の移動には `PivotTable.moveItem(...)` を使用してください。
- `PivotItem.getIndex()` は廃止されました。`PivotItem.getPosition()` を使用してください。
- `PivotItemCollection.changeitemsOrder(int, int)` は廃止されました。`PivotItemCollection.swapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスまたは優先度フィールドは、**高、中、低** のようなビジネス順序で表示するのが最適で、これはアルファベット順でもソース順でもありません。
- レポートは、営業エリアや会計年度順の月など、固定された社内順序に従う必要があります。
- 1 つの項目だけが位置ずれしている場合（例: 先頭または末尾に配置すべき新しい項目）、その項目だけを移動する方がフィールド全体をソートするより効率的です。
- 行領域に 2 つのフィールドが入れ子になっており、内部フィールドの項目は外側グループの中で別の順序が必要です。

## **相対オフセットで項目を移動する**
`PivotItem.move(int offset)` は、項目の位置を現在の位置から相対的に変更します。
- 負のオフセットは項目を上に移動させます。
- 正のオフセットは項目を下に移動させます。
- `0` のオフセットは項目を現在位置のままにします。
- オフセットが最初または最後の位置を超える場合、例外をスローせずに項目はその境界で停止します。
すべての例は以下のサンプルデータを使用します。各例は `com.aspose.cells.*` をインポートし、サンプルデータを再作成し、独自のワークブックと PivotTable を作成する単独の完全なプログラムであり、他の例に依存しません。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
項目を相対オフセットで移動する手順は次のとおりです：
1. ワークブックを作成し、セル `A1:C6` に共通のサンプルデータを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` の結果を `PivotTable` 変数に割り当てて、PivotTable を直接作成します。
3. `addFieldToArea` を使用して `product` を行領域に、`amount` をデータ領域に追加し、`pivotTable.calculateData()` を呼び出します。
4. `pivotTable.getRowFields().get(0)` で `product` フィールドを取得します。
5. `productField.getPivotItems().get("cherry").move(-4)` を使用して `cherry` を先頭に移動します。
6. `productField.getPivotItems().get("banana").move(2)` で `banana` を下へ 2 つの位置に移動します。
7. 再度 `pivotTable.calculateData()` を呼び出し、PivotTable の範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `productField.getPivotItems().get("banana").getPosition()` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。`banana` の 0 ベース位置は `4` です。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **項目の絶対位置を設定する**
`PivotItem.getPosition()` と `PivotItem.setPosition(int)` は、フィールド内のすべての項目の中で項目の 0 ベース位置を読み書きします。位置を設定すると項目はその位置に移動し、元の位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われます。最後の有効位置を超える値は最後の位置として扱われます。
`PivotField.getItems()` は現在の順序で項目のキャプションを一覧表示します。`PivotField.getOriginalItems()` はソース順を保持し、現在のシーケンスと元のシーケンスを比較できるようにします。
絶対的な項目位置を設定する手順は次のとおりです：
1. ワークブックを作成し、共通サンプルデータを入力し、PivotTable を作成します。
2. `addFieldToArea` を使用して `product` を行領域に、`amount` をデータ領域に追加し、PivotTable を計算します。
3. `product` フィールドとその `cherry` 項目を取得します。
4. `cherry` の初期位置（`4`）を読み取り、出力します。
5. `cherry.setPosition(0)` を使用して `cherry` を最初の位置に移動します。
6. `productField.getPivotItems().get("apple").setPosition(4)` で `apple` を最後の位置に移動します。
7. `pivotTable.calculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. `cherry` の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、`cherry` の最終位置は `0` です。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **2 つの項目を入れ替える**
`PivotItemCollection.swapItem(int index1, int index2)` は、1 回の呼び出しで 2 つの項目を交換します。`swapItem` の唯一のオーバーロードです。
両方の引数はフィールドの現在の順序における 0 ベースの位置です。元のソースデータのインデックスを指すものではありません。コレクション外のインデックスは `java.lang.IndexOutOfBoundsException` をスローします。同じインデックスを 2 回指定すると順序は変更されません。
PivotTable の項目を交換する手順は次のとおりです：
1. ワークブックを作成し、共通サンプルデータを入力し、行領域に `product`、データ領域に `amount` を配置した PivotTable を作成します。
2. PivotTable を計算し、`productField.getPivotItems()` を `PivotItemCollection` として取得します。
3. 位置 `0` と `4` を交換します。
4. 位置 `1` と `3` を交換します。
5. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **親ノード内で項目を移動する**
行または列領域に複数のフィールドが入れ子になっている場合、内部フィールドの各項目は上に表示されている親項目に属します。`PivotItem.move` と `PivotItem.getPosition()` は、親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えます。その結果、`1` の相対オフセットは別のノードに属する項目をスキップすることがあります。
`pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` を使用して、親ノード内で項目の順序を設定します：
- `region` はフィールド領域を識別し、`PivotFieldType.ROW` または `PivotFieldType.COLUMN` のいずれかです。
- `nodes` は外側の項目から移動対象項目までの項目キャプションのパスです。
- `fruit`, `cherry` のようなパスは、`fruit` ノード内の `cherry` を識別します。
- 1 つのキャプションだけのパスは、外側フィールドの項目を指します。
- `absolute` が `true` の場合、`offset` はノード内の目標位置を示します：`0` は最初の位置、負の値は最後の位置、最後の兄弟項目を超える値は最後の位置で止まります。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動させます。
- 項目は決して親ノードを離れません。
- 最初または最後の兄弟項目を超えるオフセットまたは目標位置は、その境界で停止します。
- パスが指定したフィールドの項目を識別しない場合、順序は変更されません。
`pivotTable.moveItem` はこのメソッドの唯一のオーバーロードです。
親ノード内で項目を並べ替える手順は次のとおりです：
1. ワークブックを作成し、`A1:C6` に共通サンプルデータを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `addFieldToArea` を使用して `category` と `product` を行領域に追加し、`amount` をデータ領域に追加します。
4. `pivotTable.calculateData()` を呼び出します。
5. `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)` を使用して `fruit` ノード内の `cherry` を最初の位置に移動します。
6. `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)` を使用して `vegetable` ノード内の `potato` を 1 つ上に移動します。
7. `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)` を使用して外側ノード `vegetable` 自体を最上位に移動します。
8. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `new Workbook("outputManualSortInNode.xlsx")` でそのワークブックを再読込します。
12. 再読込した PivotTable を取得し、`calculateData()` を呼び出し、ラベルを再度取得して出力し、手動順序が保存・再読込後も保持されることを示します。
再読込前後の表示されたラベルシーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手動順序は、フィールドが自動的にソートされていない間に適用されます。`PivotField.sortBy(SortOrder.ASCENDING)` または `PivotField.sortBy(SortOrder.DESCENDING)` を呼び出すと手動順序が上書きされます。`PivotField.sortBy(SortOrder.NATURAL)` を呼び出すと手動順序に戻ります。
列フィールドも行フィールドと同様に `pivotTable.moveItem` を使用します。たとえば、`pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` は `Q2` を直前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/java/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/java/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}