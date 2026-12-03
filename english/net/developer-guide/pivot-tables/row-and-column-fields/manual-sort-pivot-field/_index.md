---
title: Manual Sort Pivot Field
linktitle: Manual Sort Pivot Field
description: Manually sort PivotTable field items in Aspose.Cells for .NET using relative moves, absolute positions, item swaps, and parent-node moves.
keywords: Aspose.Cells, .NET, pivot table, pivot field, manual sort, pivot items, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel allows users to drag the items of a PivotTable field to any position. The resulting custom order can differ from both the source-data order and an alphabetical order.
Aspose.Cells for .NET 26.11 provides several current APIs for establishing a manual item order:
- `PivotItem.Move(int offset)` moves an item up or down by a relative number of positions.
- `PivotItem.Position` gets or sets the zero-based position of an item within its field.
- `PivotItemCollection.SwapItem(int index1, int index2)` exchanges two items at their current positions.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` moves an item within its parent node when multiple fields are nested in the row or column area.
Field items are accessed through the field's `PivotItems` collection. For example, `productField.PivotItems["cherry"]` returns the `cherry` item of the `product` field.
A manual order is honored while the field is not automatically sorted. Changing the item order updates the PivotTable's item collection. The rendered PivotTable rows display the new order after `PivotTable.CalculateData()` is called.

{{% alert color="primary" %}}
The following members are obsolete and must not be used for new code:
- `PivotItem.PositionInSameParentNode` is obsolete. Use `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` to move an item within its parent node.
- `PivotItem.Move(int offset, bool isSameParent)` is obsolete. Use the current one-argument `PivotItem.Move(int)` for all other moves and `PivotTable.MoveItem(...)` for moves within a parent node.
- `PivotItem.Index` is obsolete. Use `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` is obsolete. Use `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Possible Usage Scenarios**
- A status or priority field reads best in a business order such as **High, Medium, Low**, which is neither alphabetical nor the source-data order.
- A report must follow a fixed company sequence, such as sales territories or months in fiscal-year order.
- Only one item is misplaced, such as a new item that belongs at the top or end, and moving that item is more efficient than sorting the whole field.
- Two fields are nested in the row area, and the items of the inner field need a different order within one of the outer groups.

## **Move an Item by a Relative Offset**
`PivotItem.Move(int offset)` changes an item's position relative to its current position:
- A negative offset moves the item up.
- A positive offset moves the item down.
- An offset of `0` leaves the item in its current position.
- If an offset would move the item beyond the first or last position, the item stops at that boundary instead of throwing an exception.
All examples use the following source data. Each example is a standalone complete program that uses the `System`, `Aspose.Cells`, and `Aspose.Cells.Pivot` namespaces, recreates the source data, creates its own workbook and PivotTable, and does not depend on another example.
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
2. Create a PivotTable directly by assigning the result of `worksheet.PivotTables.Add("=A1:C6", 1, 4)` to a `PivotTable` variable.
3. Use `AddFieldToArea` to add `product` to the row area and `amount` to the data area, and then call `PivotTable.CalculateData()`.
4. Obtain the product field through `pivotTable.RowFields[0]`.
5. Move `cherry` to the top with `productField.PivotItems["cherry"].Move(-4)`.
6. Move `banana` down by two positions with `productField.PivotItems["banana"].Move(2)`.
7. Call `PivotTable.CalculateData()` again and read the rendered row labels from the PivotTable range.
8. Print the rendered labels and `productField.PivotItems["banana"].Position`.
9. Save the workbook as `outputManualSortByMove.xlsx`.
The rendered item order is `cherry apple carrot potato banana`. The zero-based position of `banana` is `4`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Set the Absolute Position of an Item**
`PivotItem.Position` is a zero-based, get/set integer property that represents an item's position among all items of its field. Assigning a position moves the item to that position, and the items between its old and new positions shift by one.
A value below `0` is treated as the first position. A value beyond the last valid position is treated as the last position.
`PivotField.Items` lists item captions in their current order. `PivotField.OriginalItems` preserves the source-data order, allowing the current and original sequences to be compared.
Use the following steps to set absolute item positions:
1. Create the workbook, populate the common sample data, and create the PivotTable.
2. Use `AddFieldToArea` to add `product` to the row area and `amount` to the data area, and then calculate the PivotTable.
3. Get the product field and its `cherry` item.
4. Read and print the initial position of `cherry`, which is `4`.
5. Assign `cherry.Position = 0`.
6. Assign `productField.PivotItems["apple"].Position = 4`.
7. Call `PivotTable.CalculateData()`.
8. Print the current item order and the original source order.
9. Print the final position of `cherry`.
10. Save the workbook as `outputManualSortByPosition.xlsx`.
The current item order is `cherry banana carrot potato apple`. The original source order remains `apple banana carrot potato cherry`, and the final position of `cherry` is `0`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **Swap Two Items**
`PivotItemCollection.SwapItem(int index1, int index2)` exchanges two items in one call. It is the only overload of `SwapItem`.
Both arguments are zero-based positions in the field's current order. They do not refer to indexes in the original source data. An index outside the collection causes an `ArgumentOutOfRangeException`. Supplying the same index twice leaves the order unchanged.
Use the following steps to swap PivotTable items:
1. Create the workbook, populate the common sample data, and create the PivotTable with `product` in the row area and `amount` in the data area.
2. Calculate the PivotTable and obtain `productField.PivotItems` as a `PivotItemCollection`.
3. Swap positions `0` and `4`.
4. Swap positions `1` and `3`.
5. Call `PivotTable.CalculateData()` and read the rendered row labels.
6. Print the rendered labels.
7. Save the workbook as `outputManualSortBySwap.xlsx`.
The final rendered order is `cherry potato carrot banana apple`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Move an Item Inside Its Parent Node**
When multiple fields are nested in the row or column area, each item of an inner field belongs to the parent item displayed above it. `PivotItem.Move` and `PivotItem.Position` count positions across all items of the field, regardless of parent node. Consequently, a relative offset of `1` can skip items belonging to another node.
Use `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` to order items within a parent node:
- `region` identifies the field area and is either `PivotFieldType.Row` or `PivotFieldType.Column`.
- `nodes` is the path of item captions from the outer item down to the item being moved.
- A path such as `fruit`, `cherry` identifies `cherry` within the `fruit` node.
- A path containing one caption addresses an item of the outer field.
- When `absolute` is `true`, `offset` is the target position within the node: `0` is the first position, a negative value is the last position, and a value beyond the last sibling stops at the last position.
- When `absolute` is `false`, `offset` is a relative number of positions. A negative value moves the item up.
- The item never leaves its parent node.
- An offset or target position beyond the first or last sibling stops at that boundary.
- If the path does not identify an item of the specified field, the order remains unchanged.
`PivotTable.MoveItem` is the only overload of this method.
Use the following steps to reorder items within nested row-field nodes:
1. Create the workbook and populate the common sample data in `A1:C6`.
2. Create the PivotTable with `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Use `AddFieldToArea` to add `category` and then `product` to the row area, and add `amount` to the data area.
4. Call `PivotTable.CalculateData()`.
5. Move `cherry` to the first position inside the `fruit` node with `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Move `potato` up one position inside the `vegetable` node with `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Move the `vegetable` outer node itself to the top with `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Call `PivotTable.CalculateData()` and read the rendered row labels.
9. Print the rendered labels.
10. Save the workbook as `outputManualSortInNode.xlsx`.
11. Reload that workbook with `new Workbook("outputManualSortInNode.xlsx")`.
12. Obtain the reloaded PivotTable, call `CalculateData()`, read the labels again, and print them to demonstrate that the manual order survives saving and reloading.
The rendered label sequence before and after reloading is `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
A manual order applies while the field is not automatically sorted. Calling `PivotField.SortBy(SortOrder.Ascending)` or `PivotField.SortBy(SortOrder.Descending)` overrides the manual order. Calling `PivotField.SortBy(SortOrder.Natural)` switches back to the manual order.
Column fields use the same `PivotTable.MoveItem` calls as row fields. For example, `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` moves `Q2` before the item that precedes it.
{{% /alert %}}

## **Related Articles**
- [Auto Sort Pivot Field](/cells/net/auto-sort-pivot-field/)
- [Group Pivot Fields in the Pivot Table](/cells/net/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/net/discrete-group-pivot-fields/)
- [Expand and Collapse Pivot Field Items](/cells/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}