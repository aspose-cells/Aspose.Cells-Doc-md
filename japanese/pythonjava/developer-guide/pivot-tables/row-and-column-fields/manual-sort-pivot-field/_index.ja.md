---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for Python via Java でピボットテーブルフィールド項目を手動でソートし、相対的な移動、絶対位置、項目の交換、親ノードの移動を使用します。
keywords: Aspose.Cells, Python via Java, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /ja/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel では、ピボットテーブルフィールドの項目を任意の位置にドラッグして並べ替えることができます。結果として得られるカスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for Python via Java 26.11 は、手動で項目順序を設定するための最新の API をいくつか提供します。
- `PivotItem.move(int offset)` は、項目を相対的な位置数だけ上または下に移動します。
- `PivotItem.getPosition()` は、項目がフィールド内で占めるゼロベースの位置を取得します。`PivotItem.setPosition(int)` は位置を設定します。
- `PivotItemCollection.swapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を交換します。
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` は、行または列エリアに複数のフィールドが入れ子になっている場合に、親ノード内で項目を移動します。
フィールド項目はフィールドの `getPivotItems()` コレクションから取得します。たとえば、`product_field.getPivotItems().get("cherry")` は **product** フィールドの **cherry** 項目を返します。
手動で設定した順序は、フィールドが自動的にソートされていない限り保持されます。項目順序を変更すると PivotTable の項目コレクションが更新され、`pivot_table.calculateData()` を呼び出した後に表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止予定であり、新しいコードでは使用しないでください。
- `PivotItem.getPositionInSameParentNode()` は廃止予定です。親ノード内で項目を移動するには `pivot_table.moveItem(PivotFieldType, list, boolean, int)` を使用してください。
- `PivotItem.move(int offset, boolean isSameParent)` は廃止予定です。その他の移動には 1 引数の `PivotItem.move(int)` を、親ノード内の移動には `pivot_table.moveItem(...)` を使用してください。
- `PivotItem.getIndex()` は廃止予定です。`PivotItem.getPosition()` / `PivotItem.setPosition(int)` を使用してください。
- `PivotItemCollection.changeitemsOrder(int, int)` は廃止予定です。`PivotItemCollection.swapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度のフィールドは、**高、中、低** のようなビジネス順序で表示したい場合があります。これはアルファベット順でもソース順でもありません。
- レポートは、販売地域や会計年度の月順など、固定された社内順序に従う必要があります。
- 1 つだけ項目が誤って配置されている場合（たとえば、先頭または末尾に置くべき新規項目）、フィールド全体をソートするよりもその項目だけを移動した方が効率的です。
- 行エリアに 2 つのフィールドが入れ子になっている場合、内部フィールドの項目は外部フィールドの特定のグループ内で別の順序が必要になることがあります。

## **相対オフセットで項目を移動する**
`PivotItem.move(int offset)` は、現在の位置から相対的に項目の位置を変更します。
- マイナスのオフセットは項目を上に移動します。
- プラスのオフセットは項目を下に移動します。
- `0` のオフセットは項目を現在位置のままにします。
- オフセットが最初または最後の位置を超える場合、例外はスローされずに境界で停止します。
すべての例は以下のサンプルデータを使用します。各例は `jpype` と `asposecells` をインポートし、`asposecells.api` から API クラスを取得し、サンプルデータを再作成して独自のワークブックと PivotTable を作成する、独立した完全なプログラムです。他の例に依存しません。
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
相対オフセットで項目を移動する手順は次のとおりです。
1. ワークブックを作成し、セル `A1:C6` に上記の共通サンプルデータを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` の結果を `PivotTable` 変数に代入して PivotTable を直接作成します。
3. `addFieldToArea` を使用して `product` を行領域に、`amount` をデータ領域に追加し、`pivot_table.calculateData()` を呼び出します。
4. `pivot_table.getRowFields().get(0)` で `product` フィールドを取得します。
5. `product_field.getPivotItems().get("cherry").move(-4)` で **cherry** をトップに移動します。
6. `product_field.getPivotItems().get("banana").move(2)` で **banana** を下に 2 つ移動します。
7. 再度 `pivot_table.calculateData()` を呼び出し、PivotTable 範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `product_field.getPivotItems().get("banana").getPosition()` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。**banana** のゼロベース位置は `4` です。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **項目の絶対位置を設定する**
`PivotItem.getPosition()` で項目のゼロベース位置を取得し、`PivotItem.setPosition(int)` で位置を書き換えます。位置を設定すると項目はその位置に移動し、元の位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置とみなされ、最後の有効位置を超える値は最後の位置とみなされます。
`PivotField.getItems()` は現在の順序で項目のキャプションを列挙し、`PivotField.getOriginalItems()` はソース順序を保持するため、現在の順序と元の順序を比較できます。
絶対位置を設定する手順は次のとおりです。
1. ワークブックを作成し、共通サンプルデータを入力し、PivotTable を作成します。
2. `addFieldToArea` を使用して `product` を行領域に、`amount` をデータ領域に追加し、PivotTable を計算します。
3. `product` フィールドとその **cherry** 項目を取得します。
4. **cherry** の初期位置（`4`）を読み取り、出力します。
5. `cherry.setPosition(0)` で **cherry** を最初の位置に設定します。
6. `product_field.getPivotItems().get("apple").setPosition(4)` で **apple** を最後の位置に設定します。
7. `pivot_table.calculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. **cherry** の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、**cherry** の最終位置は `0` です。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **2 つの項目を入れ替える**
`PivotItemCollection.swapItem(int index1, int index2)` は 1 回の呼び出しで 2 つの項目を交換します。これは `swapItem` の唯一のオーバーロードです。
両引数はフィールドの現在の順序におけるゼロベース位置であり、元のソースデータのインデックスではありません。コレクション外のインデックスを指定すると `java.lang.IndexOutOfBoundsException` がスローされます。同じインデックスを 2 回指定すると順序は変わりません。
項目を交換する手順は次のとおりです。
1. ワークブックを作成し、共通サンプルデータを入力し、`product` を行領域、`amount` をデータ領域に配置した PivotTable を作成します。
2. PivotTable を計算し、`product_field.getPivotItems()` を `PivotItemCollection` として取得します。
3. `product_field.getPivotItems().swapItem(0, 4)` で位置 `0` と `4` を交換します。
4. `product_field.getPivotItems().swapItem(1, 3)` で位置 `1` と `3` を交換します。
5. `pivot_table.calculateData()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **親ノード内で項目を移動する**
行または列エリアに複数のフィールドが入れ子になっている場合、内部フィールドの各項目は上位に表示される親項目に属します。`PivotItem.move` と `PivotItem.setPosition` は親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えるため、相対オフセット `1` は別ノードに属する項目をスキップすることがあります。
`pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` を使用して、親ノード内で項目の順序を変更します。
- `region` はフィールド領域を識別し、`PivotFieldType.ROW` または `PivotFieldType.COLUMN` のいずれかです。
- `nodes` は外側の項目から移動対象項目までのキャプションのパスです。
- `fruit`, `cherry` のようなパスは **fruit** ノード内の **cherry** を指します。
- 1 つのキャプションだけのパスは外側フィールドの項目を指します。
- `absolute` が `true` の場合、`offset` はノード内の目標位置です：`0` が最初、負の値が最後、最後の位置を超えると最後で止まります。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動させます。
- 項目は決して親ノードから離れません。
- オフセットまたは目標位置が最初または最後の兄弟を超えると、その境界で止まります。
- 指定されたフィールドの項目がパスで特定できない場合、順序は変更されません。
`pivot_table.moveItem` はこのメソッド唯一のオーバーロードです。
入れ子になった行フィールドノード内で項目を再順序付けする手順は次のとおりです。
1. ワークブックを作成し、`A1:C6` に共通サンプルデータを入力します。
2. `worksheet.getPivotTables().add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `addFieldToArea` を使用して `category` と `product` を行領域に、`amount` をデータ領域に追加します。
4. `pivot_table.calculateData()` を呼び出します。
5. `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)` で **cherry** を **fruit** ノード内の最初の位置に移動します。
6. `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)` で **potato** を **vegetable** ノード内で 1 つ上に移動します。
7. `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)` で外側の **vegetable** ノード自体をトップに移動します。
8. `pivot_table.calculateData()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `Workbook("outputManualSortInNode.xlsx")` でそのワークブックを再度ロードします。
12. 再ロードした PivotTable を取得し、`calculateData()` を呼び出してラベルを再度読み取り、手動順序が保存と再ロード後も保持されていることを確認するために出力します。
再ロード前後の表示ラベルシーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
手動で設定した順序は、フィールドが自動的にソートされていない間に適用されます。`PivotField.sortBy(SortOrder.ASCENDING)` または `PivotField.sortBy(SortOrder.DESCENDING)` を呼び出すと手動順序が上書きされます。`PivotField.sortBy(SortOrder.NATURAL)` を呼び出すと手動順序に戻ります。
列フィールドでも行フィールドと同様に `pivot_table.moveItem` を使用します。例として、`pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` は **Q2** を直前の項目の前へ移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/python-java/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/python-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-java/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}