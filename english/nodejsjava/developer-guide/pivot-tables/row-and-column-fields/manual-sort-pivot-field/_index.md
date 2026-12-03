---
title: Manual Sort Pivot Field
linktitle: Manual Sort Pivot Field
description: Manually sort PivotTable field items in Aspose.Cells for Node.js via Java using relative moves, absolute positions, item swaps, and parent-node moves.
keywords: Aspose.Cells, Node.js via Java, pivot table, pivot field, manual sort, pivot items, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel allows users to drag the items of a PivotTable field to any position. The resulting custom order can differ from both the source-data order and an alphabetical order.
Aspose.Cells for Node.js via Java 26.11 provides several current APIs for establishing a manual item order:
- `PivotItem.move(int offset)` moves an item up or down by a relative number of positions.
- `PivotItem.getPosition` and `PivotItem.setPosition(int)` get and set the zero-based position of an item within its field.
- `PivotItemCollection.swapItem(int index1, int index2)` exchanges two items at their current positions.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` moves an item within its parent node when multiple fields are nested in the row or column area.
Field items are accessed through the field's `getPivotItems()` collection. For example, `productField.getPivotItems().get("cherry")` returns the `cherry` item of the `product` field.
A manual order is honored while the field is not automatically sorted. Changing the item order updates the PivotTable's item collection. The rendered PivotTable rows display the new order after `pivotTable.calculateData()` is called.

{{% alert color="primary" %}}
The following members are obsolete and must not be used for new code:
- `PivotItem.getPositionInSameParentNode` is obsolete. Use `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` to move an item within its parent node.
- `PivotItem.move(int offset, boolean isSameParent)` is obsolete. Use the current one-argument `PivotItem.move(int)` for all other moves and `pivotTable.moveItem(...)` for moves within a parent node.
- `PivotItem.getIndex` is obsolete. Use `PivotItem.getPosition`.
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
All examples use the following source data. Each example is a standalone complete program that uses the `aspose.cells` package, loaded with `require("aspose.cells")`, which exposes the Aspose.Cells API classes at the package root, recreates the source data, creates its own workbook and PivotTable, and does not depend on another example.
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
3. Use `addFieldToArea` to add `product` to the row area and `amount` to the data area, and then call `pivotTable.calculateData()`.
4. Obtain the product field through `pivotTable.getRowFields().get(0)`.
5. Move `cherry` to the top with `productField.getPivotItems().get("cherry").move(-4)`.
6. Move `banana` down by two positions with `productField.getPivotItems().get("banana").move(2)`.
7. Call `pivotTable.calculateData()` again and read the rendered row labels from the PivotTable range.
8. Print the rendered labels and `productField.getPivotItems().get("banana").getPosition()`.
9. Save the workbook as `outputManualSortByMove.xlsx`.
The rendered item order is `cherry apple carrot potato banana`. The zero-based position of `banana` is `4`.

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

## **Set the Absolute Position of an Item**
`PivotItem.getPosition` and `PivotItem.setPosition(int)` read and write a zero-based position property that represents an item's position among all items of its field. Setting a position moves the item to that position, and the items between its old and new positions shift by one.
A value below `0` is treated as the first position. A value beyond the last valid position is treated as the last position.
`PivotField.getItems()` lists item captions in their current order. `PivotField.getOriginalItems()` preserves the source-data order, allowing the current and original sequences to be compared.
Use the following steps to set absolute item positions:
1. Create the workbook, populate the common sample data, and create the PivotTable.
2. Use `addFieldToArea` to add `product` to the row area and `amount` to the data area, and then calculate the PivotTable.
3. Get the product field and its `cherry` item.
4. Read and print the initial position of `cherry`, which is `4`.
5. Set `cherry` to the first position with `cherry.setPosition(0)`.
6. Set `apple` to the last position with `productField.getPivotItems().get("apple").setPosition(4)`.
7. Call `pivotTable.calculateData()`.
8. Print the current item order and the original source order.
9. Print the final position of `cherry`.
10. Save the workbook as `outputManualSortByPosition.xlsx`.
The current item order is `cherry banana carrot potato apple`. The original source order remains `apple banana carrot potato cherry`, and the final position of `cherry` is `0`.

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

## **Swap Two Items**
`PivotItemCollection.swapItem(int index1, int index2)` exchanges two items in one call. It is the only overload of `SwapItem`.
Both arguments are zero-based positions in the field's current order. They do not refer to indexes in the original source data. An index outside the collection causes a `java.lang.IndexOutOfBoundsException`. Supplying the same index twice leaves the order unchanged.
Use the following steps to swap PivotTable items:
1. Create the workbook, populate the common sample data, and create the PivotTable with `product` in the row area and `amount` in the data area.
2. Calculate the PivotTable and obtain `productField.getPivotItems()` as a `PivotItemCollection`.
3. Swap positions `0` and `4`.
4. Swap positions `1` and `3`.
5. Call `pivotTable.calculateData()` and read the rendered row labels.
6. Print the rendered labels.
7. Save the workbook as `outputManualSortBySwap.xlsx`.
The final rendered order is `cherry potato carrot banana apple`.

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

## **Move an Item Inside Its Parent Node**
When multiple fields are nested in the row or column area, each item of an inner field belongs to the parent item displayed above it. `PivotItem.move` and `PivotItem.getPosition` count positions across all items of the field, regardless of parent node. Consequently, a relative offset of `1` can skip items belonging to another node.
Use `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` to order items within a parent node:
- `region` identifies the field area and is either `AsposeCells.PivotFieldType.ROW` or `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` is the path of item captions from the outer item down to the item being moved.
- A path such as `fruit`, `cherry` identifies `cherry` within the `fruit` node.
- A path containing one caption addresses an item of the outer field.
- When `absolute` is `true`, `offset` is the target position within the node: `0` is the first position, a negative value is the last position, and a value beyond the last sibling stops at the last position.
- When `absolute` is `false`, `offset` is a relative number of positions. A negative value moves the item up.
- The item never leaves its parent node.
- An offset or target position beyond the first or last sibling stops at that boundary.
- If the path does not identify an item of the specified field, the order remains unchanged.
`pivotTable.moveItem` is the only overload of this method.
Use the following steps to reorder items within nested row-field nodes:
1. Create the workbook and populate the common sample data in `A1:C6`.
2. Create the PivotTable with `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Use `addFieldToArea` to add `category` and then `product` to the row area, and add `amount` to the data area.
4. Call `pivotTable.calculateData()`.
5. Move `cherry` to the first position inside the `fruit` node with `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Move `potato` up one position inside the `vegetable` node with `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Move the `vegetable` outer node itself to the top with `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Call `pivotTable.calculateData()` and read the rendered row labels.
9. Print the rendered labels.
10. Save the workbook as `outputManualSortInNode.xlsx`.
11. Reload that workbook with `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Obtain the reloaded PivotTable, call `calculateData()`, read the labels again, and print them to demonstrate that the manual order survives saving and reloading.
The rendered label sequence before and after reloading is `vegetable potato carrot fruit cherry apple banana`.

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
A manual order applies while the field is not automatically sorted. Calling `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` or `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` overrides the manual order. Calling `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` switches back to the manual order.
Column fields use the same `pivotTable.moveItem` calls as row fields. For example, `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` moves `Q2` before the item that precedes it.
{{% /alert %}}

## **Related Articles**
- [Auto Sort Pivot Field](/cells/nodejs-java/auto-sort-pivot-field/)
- [Group Pivot Fields in the Pivot Table](/cells/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/nodejs-java/discrete-group-pivot-fields/)
- [Expand and Collapse Pivot Field Items](/cells/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}