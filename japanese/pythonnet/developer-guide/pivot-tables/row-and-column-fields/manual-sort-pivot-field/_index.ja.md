---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for Python via .NET を使用して、相対的な移動、絶対的な位置設定、項目の入れ替え、親ノード内の移動により、PivotTable フィールドの項目を手動で並び替えます。
keywords: Aspose.Cells, Python via .NET, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /ja/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel は、PivotTable フィールドの項目をドラッグして任意の位置に配置できる機能を提供します。作成されたカスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for Python via .NET 26.11 は、手動で項目順序を設定するための最新 API をいくつか提供します。
- `PivotItem.move(int offset)` は、相対的な位置数だけ項目を上または下に移動します。
- `PivotItem.position` は、フィールド内での項目の 0 開始位置を取得または設定します。
- `PivotItemCollection.swap_item(int index1, int index2)` は、現在の位置にある 2 つの項目を交換します。
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` は、行または列領域に複数フィールドが入れ子になっている場合に、親ノード内で項目を移動します。
フィールドの項目は、フィールドの `pivot_items` コレクションを通じてアクセスします。たとえば、`product_field.pivot_items.get("cherry")` は **product** フィールドの **cherry** 項目を返します。
手動順序はフィールドが自動的にソートされていない間は有効です。項目順序を変更すると PivotTable の項目 コレクションが更新されます。`pivot_table.calculate_data()` を呼び出すと、表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止されており、新規コードでは使用しないでください。
- `PivotItem.position_in_same_parent_node` は廃止されています。親ノード内で項目を移動するには `PivotTable.move_item(PivotFieldType, list, bool, int)` を使用してください。
- `PivotItem.move(int offset, bool is_same_parent)` は廃止されています。その他の移動には 1 引数の `PivotItem.move(int)` を、親ノード内の移動には `PivotTable.move_item(...)` を使用してください。
- `PivotItem.index` は廃止されています。`PivotItem.position` を使用してください。
- `PivotItemCollection.changeitems_order(int, int)` は廃止されています。`PivotItemCollection.swap_item` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度フィールドは **高、中、低** のようなビジネス順序で表示する方が適切であり、これはアルファベット順でもソース順でもありません。
- レポートは、販売地域や会計年度の月順など、固定された企業順序に従う必要があります。
- 1 つだけ項目が誤った位置にある場合（例えば、先頭または末尾に置くべき新しい項目）、その項目だけを移動する方がフィールド全体をソートするよりも効率的です。
- 行領域に 2 つのフィールドが入れ子になっており、内側フィールドの項目が外側グループ内で別の順序になる必要がある場合。

## **相対オフセットで項目を移動する**
`PivotItem.move(int offset)` は、現在の位置から相対的に項目の位置を変更します。
- 負のオフセットは項目を上に移動します。
- 正のオフセットは項目を下に移動します。
- `0` のオフセットは現在の位置のままです。
- オフセットが最初または最後の位置を超える場合、例外はスローされず、境界で停止します。
以下のサンプル データを使用します。各例は `aspose.cells` と `aspose.cells.pivot` をインポートし、サンプル データを再作成し、独自のワークブックと PivotTable を作成する、他の例に依存しないスタンドアロンの完全プログラムです。
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
相対オフセットで項目を移動する手順:
1. ワークブックを作成し、セル `A1:C6` に上記サンプル データを入力します。
2. `worksheet.pivot_tables.add("=A1:C6", 1, 4)` の結果を `PivotTable` 変数に代入して PivotTable を直接作成します。
3. `add_field_to_area` を使用して `product` を行領域に、`amount` をデータ領域に追加し、`pivot_table.calculate_data()` を呼び出します。
4. `pivot_table.row_fields[0]` から `product` フィールドを取得します。
5. `product_field.pivot_items.get("cherry").move(-4)` で **cherry** を先頭に移動します。
6. `product_field.pivot_items.get("banana").move(2)` で **banana** を下に 2 つ移動します。
7. 再度 `pivot_table.calculate_data()` を呼び出し、PivotTable 範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `product_field.pivot_items.get("banana").position` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。**banana** の 0 開始位置は `4` です。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **項目の絶対位置を設定する**
`PivotItem.position` は、フィールド内のすべての項目間での位置を表す 0 開始整数プロパティで、取得と設定が可能です。位置を割り当てると項目はその位置へ移動し、元の位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われ、最終有効位置を超える値は最後の位置として扱われます。
`PivotField.items` は現在の順序で項目キャプションを一覧表示し、`PivotField.original_items` はソース順序を保持し、現在の順序と比較できます。
絶対位置を設定する手順:
1. ワークブックを作成し、共通サンプル データを入力して PivotTable を作成します。
2. `add_field_to_area` で `product` を行領域に、`amount` をデータ領域に追加し、PivotTable を計算します。
3. `product` フィールドとその **cherry** 項目を取得します。
4. 初期位置 **cherry** を読み取り、`4` であることを出力します。
5. `cherry.position = 0` を割り当てます。
6. `product_field.pivot_items.get("apple").position = 4` を割り当てます。
7. `pivot_table.calculate_data()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. 最終的な **cherry** の位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、**cherry** の最終位置は `0` です。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **2 つの項目を入れ替える**
`PivotItemCollection.swap_item(int index1, int index2)` は、1 回の呼び出しで 2 つの項目を交換します。`swap_item` の唯一のオーバーロードです。
両引数はフィールドの現在の順序における 0 開始位置であり、元のソースデータのインデックスを指すものではありません。コレクション外のインデックスは `RuntimeError` を発生させます。同じインデックスを 2 回指定すると順序は変わりません。
項目を入れ替える手順:
1. ワークブックを作成し、共通サンプル データを入力して、`product` を行領域、`amount` をデータ領域に配置した PivotTable を作成します。
2. PivotTable を計算し、`product_field.pivot_items` を `PivotItemCollection` として取得します。
3. 位置 `0` と `4` を交換します。
4. 位置 `1` と `3` を交換します。
5. `pivot_table.calculate_data()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **親ノード内で項目を移動する**
行または列領域に複数フィールドが入れ子になると、内側フィールドの各項目は上位に表示されている親項目に属します。`PivotItem.move` と `PivotItem.position` は親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えるため、相対オフセット `1` は別ノードに属する項目を飛び越える可能性があります。
`pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` を使用して、親ノード内で項目を並び替えます:
- `region` はフィールド領域を識別し、`PivotFieldType.ROW` または `PivotFieldType.COLUMN` のいずれかです。
- `nodes` は外側項目から対象項目までのキャプションのパスです。
- 例として `fruit`, `cherry` のパスは **fruit** ノード内の **cherry** を指します。
- 1 つだけのキャプションを含むパスは外側フィールドの項目を指定します。
- `absolute` が `true` の場合、`offset` はノード内の目標位置を表します。`0` が最初の位置、負の値は最後の位置、最終位置を超えると最後の位置で停止します。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動します。
- 項目は決して親ノードを離れません。
- 位置またはオフセットが最初または最後の兄弟を超えると、その境界で停止します。
- 指定されたフィールドの項目がパスで特定できない場合、順序は変更されません。
`pivot_table.move_item` はこのメソッド唯一のオーバーロードです。
入れ子になった行フィールド ノード内で項目を並び替える手順:
1. ワークブックを作成し、`A1:C6` に共通サンプル データを入力します。
2. `worksheet.pivot_tables.add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `add_field_to_area` を使用して `category`、続いて `product` を行領域に追加し、`amount` をデータ領域に追加します。
4. `pivot_table.calculate_data()` を呼び出します。
5. `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)` で **fruit** ノード内の **cherry** を最初の位置に移動します。
6. `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)` で **vegetable** ノード内の **potato** を 1 つ上に移動します。
7. `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)` で外側の **vegetable** ノード自体を先頭へ移動します。
8. 再度 `pivot_table.calculate_data()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `Workbook("outputManualSortInNode.xlsx")` でそのブックを再読込します。
12. 再読込した PivotTable を取得し、`calculate_data()` を呼び出してラベルを再度取得し、手動順序が保存と再読込後も保持されていることを示すために出力します。
再読込前後の表示 ラベル シーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手動順序はフィールドが自動的にソートされていない間に適用されます。`PivotField.sort_by(SortOrder.ASCENDING)` または `PivotField.sort_by(SortOrder.DESCENDING)` を呼び出すと手動順序が上書きされます。`PivotField.sort_by(SortOrder.NATURAL)` を呼び出すと手動順序に戻ります。
列フィールドも行フィールドと同様に `pivot_table.move_item` を使用します。たとえば、`pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` は **Q2** を直前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/python-net/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/python-net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-net/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}