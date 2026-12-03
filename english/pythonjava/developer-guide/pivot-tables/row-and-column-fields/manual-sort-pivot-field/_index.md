---
title: Manual Sort Pivot Field
linktitle: Manual Sort Pivot Field
description: Manually sort PivotTable field items in Aspose.Cells for Python via Java using relative moves, absolute positions, item swaps, and parent-node moves.
keywords: Aspose.Cells, Python via Java, pivot table, pivot field, manual sort, pivot items, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel allows users to drag the items of a PivotTable field to any position. The resulting custom order can differ from both the source-data order and an alphabetical order.
Aspose.Cells for Python via Java 26.11 provides several current APIs for establishing a manual item order:
- `PivotItem.move(int offset)` moves an item up or down by a relative number of positions.
- `PivotItem.getPosition()` gets the zero-based position of an item within its field; `PivotItem.setPosition(int)` sets the position.
- `PivotItemCollection.swapItem(int index1, int index2)` exchanges two items at their current positions.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` moves an item within its parent node when multiple fields are nested in the row or column area.
Field items are accessed through the field's `getPivotItems()` collection. For example, `product_field.getPivotItems().get("cherry")` returns the **cherry** item of the **product** field.
A manual order is honored while the field is not automatically sorted. Changing the item order updates the PivotTable's item collection. The rendered PivotTable rows display the new order after `pivot_table.calculateData()` is called.

{{% alert color="primary" %}}
The following members are obsolete and must not be used for new code:
- `PivotItem.getPositionInSameParentNode()` is obsolete. Use `pivot_table.moveItem(PivotFieldType, list, boolean, int)` to move an item within its parent node.
- `PivotItem.move(int offset, boolean isSameParent)` is obsolete. Use the current one-argument `PivotItem.move(int)` for all other moves and `pivot_table.moveItem(...)` for moves within a parent node.
- `PivotItem.getIndex()` is obsolete. Use `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` is obsolete. Use `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Possible Usage Scenarios**
- A status or priority field reads best in a business order such as **High, Medium, Low**, which is neither alphabetical nor the source-data order.
- A report must follow a fixed company sequence, such as sales territories or months in fiscal-year order.
- Only one item is misplaced, such as a new item that belongs at the top or end, and moving that item is more efficient than sorting the whole field.
- Two fields are nested in the row area, and the items of the inner field need a different order within one of the outer groups.

## **Move an Item by a Relative Offset**
`PivotItem.move(int offset)` changes an item's position relative to its current position:
- A negative offset moves the item up.
- A positive offset moves the item down.
- An offset of `0` leaves the item in its current position.
- If an offset would move the item beyond the first or last position, the item stops at that boundary instead of throwing an exception.
All examples use the following source data. Each example is a standalone complete program that imports `jpype` and `asposecells` and pulls the API classes from `asposecells.api`, recreates the source data, creates its own workbook and PivotTable, and does not depend on another example.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Use the following steps to move items by a relative offset:
1. Create a workbook and populate cells `A1:C6` with the common sample data.
2. Create a PivotTable directly by assigning the result of `worksheet.getPivotTables().add("=A1:C6", 1, 4)` to a `PivotTable` variable.
3. Use `addFieldToArea` to add `product` to the row area and `amount` to the data area, and then call `pivot_table.calculateData()`.
4. Obtain the product field through `pivot_table.getRowFields().get(0)`.
5. Move **cherry** to the top with `product_field.getPivotItems().get("cherry").move(-4)`.
6. Move **banana** down by two positions with `product_field.getPivotItems().get("banana").move(2)`.
7. Call `pivot_table.calculateData()` again and read the rendered row labels from the PivotTable range.
8. Print the rendered labels and `product_field.getPivotItems().get("banana").getPosition()`.
9. Save the workbook as `outputManualSortByMove.xlsx`.
The rendered item order is `cherry apple carrot potato banana`. The zero-based position of **banana** is `4`.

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

## **Set the Absolute Position of an Item**
`PivotItem.getPosition()` reads and `PivotItem.setPosition(int)` writes an item's zero-based position among all items of its field. Setting a position moves the item to that position, and the items between its old and new positions shift by one.
A value below `0` is treated as the first position. A value beyond the last valid position is treated as the last position.
`PivotField.getItems()` lists item captions in their current order. `PivotField.getOriginalItems()` preserves the source-data order, allowing the current and original sequences to be compared.
Use the following steps to set absolute item positions:
1. Create the workbook, populate the common sample data, and create the PivotTable.
2. Use `addFieldToArea` to add `product` to the row area and `amount` to the data area, and then calculate the PivotTable.
3. Get the product field and its **cherry** item.
4. Read and print the initial position of **cherry**, which is `4`.
5. Set `cherry` to the first position with `cherry.setPosition(0)`.
6. Set `apple` to the last position with `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Call `pivot_table.calculateData()`.
8. Print the current item order and the original source order.
9. Print the final position of **cherry**.
10. Save the workbook as `outputManualSortByPosition.xlsx`.
The current item order is `cherry banana carrot potato apple`. The original source order remains `apple banana carrot potato cherry`, and the final position of **cherry** is `0`.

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

## **Swap Two Items**
`PivotItemCollection.swapItem(int index1, int index2)` exchanges two items in one call. It is the only overload of `swapItem`.
Both arguments are zero-based positions in the field's current order. They do not refer to indexes in the original source data. An index outside the collection causes a `java.lang.IndexOutOfBoundsException`. Supplying the same index twice leaves the order unchanged.
Use the following steps to swap PivotTable items:
1. Create the workbook, populate the common sample data, and create the PivotTable with `product` in the row area and `amount` in the data area.
2. Calculate the PivotTable and obtain `product_field.getPivotItems()` as a `PivotItemCollection`.
3. Swap positions `0` and `4` with `product_field.getPivotItems().swapItem(0, 4)`.
4. Swap positions `1` and `3` with `product_field.getPivotItems().swapItem(1, 3)`.
5. Call `pivot_table.calculateData()` and read the rendered row labels.
6. Print the rendered labels.
7. Save the workbook as `outputManualSortBySwap.xlsx`.
The final rendered order is `cherry potato carrot banana apple`.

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

## **Move an Item Inside Its Parent Node**
When multiple fields are nested in the row or column area, each item of an inner field belongs to the parent item displayed above it. `PivotItem.move` and `PivotItem.setPosition` count positions across all items of the field, regardless of parent node. Consequently, a relative offset of `1` can skip items belonging to another node.
Use `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` to order items within a parent node:
- `region` identifies the field area and is either `PivotFieldType.ROW` or `PivotFieldType.COLUMN`.
- `nodes` is the path of item captions from the outer item down to the item being moved.
- A path such as `fruit`, `cherry` identifies **cherry** within the **fruit** node.
- A path containing one caption addresses an item of the outer field.
- When `absolute` is `true`, `offset` is the target position within the node: `0` is the first position, a negative value is the last position, and a value beyond the last sibling stops at the last position.
- When `absolute` is `false`, `offset` is a relative number of positions. A negative value moves the item up.
- The item never leaves its parent node.
- An offset or target position beyond the first or last sibling stops at that boundary.
- If the path does not identify an item of the specified field, the order remains unchanged.
`pivot_table.moveItem` is the only overload of this method.
Use the following steps to reorder items within nested row-field nodes:
1. Create the workbook and populate the common sample data in `A1:C6`.
2. Create the PivotTable with `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Use `addFieldToArea` to add `category` and then `product` to the row area, and add `amount` to the data area.
4. Call `pivot_table.calculateData()`.
5. Move **cherry** to the first position inside the **fruit** node with `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Move **potato** up one position inside the **vegetable** node with `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Move the **vegetable** outer node itself to the top with `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Call `pivot_table.calculateData()` and read the rendered row labels.
9. Print the rendered labels.
10. Save the workbook as `outputManualSortInNode.xlsx`.
11. Reload that workbook with `Workbook("outputManualSortInNode.xlsx")`.
12. Obtain the reloaded PivotTable, call `calculateData()`, read the labels again, and print them to demonstrate that the manual order survives saving and reloading.
The rendered label sequence before and after reloading is `vegetable potato carrot fruit cherry apple banana`.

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
A manual order applies while the field is not automatically sorted. Calling `PivotField.sortBy(SortOrder.ASCENDING)` or `PivotField.sortBy(SortOrder.DESCENDING)` overrides the manual order. Calling `PivotField.sortBy(SortOrder.NATURAL)` switches back to the manual order.
Column fields use the same `pivot_table.moveItem` calls as row fields. For example, `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` moves **Q2** before the item that precedes it.
{{% /alert %}}

## **Related Articles**
- [Auto Sort Pivot Field](/cells/python-java/auto-sort-pivot-field/)
- [Group Pivot Fields in the Pivot Table](/cells/python-java/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/python-java/discrete-group-pivot-fields/)
- [Expand and Collapse Pivot Field Items](/cells/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}