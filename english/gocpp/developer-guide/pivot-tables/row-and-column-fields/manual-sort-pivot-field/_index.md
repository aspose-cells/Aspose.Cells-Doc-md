---
title: Manual Sort Pivot Field
linktitle: Manual Sort Pivot Field
description: Manually sort PivotTable field items in Aspose.Cells for Go via C++ using relative moves, absolute positions, item swaps, and parent-node moves.
keywords: Aspose.Cells, Go via C++, pivot table, pivot field, manual sort, pivot items, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /go-cpp/manual-sort-pivot-field/
---

## **Introduction**
Microsoft Excel allows users to drag the items of a PivotTable field to any position. The resulting custom order can differ from both the source-data order and an alphabetical order.
Aspose.Cells for Go via C++ 26.11 provides several current APIs for establishing a manual item order:
- `PivotItem.Move(offset int32)` moves an item up or down by a relative number of positions.
- `PivotItem.GetPosition()` and `PivotItem.SetPosition(value int32)` read and write the zero-based position of an item within its field.
- `PivotItemCollection.SwapItem(index1 int32, index2 int32)` exchanges two items at their current positions.
- `PivotTable.MoveItem(region PivotFieldType, nodes []string, absolute bool, offset int32)` moves an item within its parent node when multiple fields are nested in the row or column area.
Field items are accessed through the field's `PivotItems` collection. For example, `productField.GetPivotItems().Get_String("cherry")` returns the `cherry` item of the `product` field.
A manual order is honored while the field is not automatically sorted. Changing the item order updates the PivotTable's item collection. The rendered PivotTable rows display the new order after `PivotTable.CalculateData()` is called.

{{% alert color="primary" %}}
The following members are obsolete and must not be used for new code:
- `PivotItem.GetPositionInSameParentNode()` is obsolete. Use `PivotTable.MoveItem(region PivotFieldType, nodes []string, absolute bool, offset int32)` to move an item within its parent node.
- `PivotItem.Move(offset int32, isSameParent bool)` is obsolete. Use the current one-argument `PivotItem.Move(offset int32)` for all other moves and `PivotTable.MoveItem(...)` for moves within a parent node.
- `PivotItem.GetIndex()` is obsolete. Use `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(index1 int32, index2 int32)` is obsolete. Use `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Possible Usage Scenarios**
- A status or priority field reads best in a business order such as **High, Medium, Low**, which is neither alphabetical nor the source-data order.
- A report must follow a fixed company sequence, such as sales territories or months in fiscal-year order.
- Only one item is misplaced, such as a new item that belongs at the top or end, and moving that item is more efficient than sorting the whole field.
- Two fields are nested in the row area, and the items of the inner field need a different order within one of the outer groups.

## **Move an Item by a Relative Offset**
`PivotItem.Move(offset int32)` changes an item's position relative to its current position:
- A negative offset moves the item up.
- A positive offset moves the item down.
- An offset of `0` leaves the item in its current position.
- If an offset would move the item beyond the first or last position, the item stops at that boundary instead of throwing an exception.
All examples use the following source data. Each example is a standalone complete Go program that imports the `github.com/aspose-cells/aspose-cells-go-cpp/v26` binding, recreates the source data, creates its own workbook and PivotTable, and does not depend on another example.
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
4. Obtain the product field through `pivotTable.GetRowFields().Get(0)`.
5. Move `cherry` to the top with `productField.GetPivotItems().Get_String("cherry").Move(-4)`.
6. Move `banana` down by two positions with `productField.GetPivotItems().Get_String("banana").Move(2)`.
7. Call `PivotTable.CalculateData()` again and read the rendered row labels from the PivotTable range.
8. Print the rendered labels and `productField.GetPivotItems().Get_String("banana").GetPosition()`.
9. Save the workbook as `outputManualSortByMove.xlsx`.
The rendered item order is `cherry apple carrot potato banana`. The zero-based position of `banana` is `4`.

```go
package main

import (
	"fmt"
	"strings"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell2, _ := cells.Get_String("A1")
	cell2.PutValue_String("category")
	cell3, _ := cells.Get_String("B1")
	cell3.PutValue_String("product")
	cell4, _ := cells.Get_String("C1")
	cell4.PutValue_String("amount")
	cell5, _ := cells.Get_String("A2")
	cell5.PutValue_String("fruit")
	cell6, _ := cells.Get_String("B2")
	cell6.PutValue_String("apple")
	cell7, _ := cells.Get_String("C2")
	cell7.PutValue_Int(50)
	cell8, _ := cells.Get_String("A3")
	cell8.PutValue_String("fruit")
	cell9, _ := cells.Get_String("B3")
	cell9.PutValue_String("banana")
	cell10, _ := cells.Get_String("C3")
	cell10.PutValue_Int(30)
	cell11, _ := cells.Get_String("A4")
	cell11.PutValue_String("vegetable")
	cell12, _ := cells.Get_String("B4")
	cell12.PutValue_String("carrot")
	cell13, _ := cells.Get_String("C4")
	cell13.PutValue_Int(20)
	cell14, _ := cells.Get_String("A5")
	cell14.PutValue_String("vegetable")
	cell15, _ := cells.Get_String("B5")
	cell15.PutValue_String("potato")
	cell16, _ := cells.Get_String("C5")
	cell16.PutValue_Int(40)
	cell17, _ := cells.Get_String("A6")
	cell17.PutValue_String("fruit")
	cell18, _ := cells.Get_String("B6")
	cell18.PutValue_String("cherry")
	cell19, _ := cells.Get_String("C6")
	cell19.PutValue_Int(25)
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	productField, _ := pivotFieldCollection.Get_Int(0)
	pivotItemCollection, _ := productField.GetPivotItems()
	pivotItem, _ := pivotItemCollection.Get_String("cherry")
	pivotItem.Move(-4)
	pivotItemCollection2, _ := productField.GetPivotItems()
	pivotItem2, _ := pivotItemCollection2.Get_String("banana")
	pivotItem2.Move(2)
	pivotTable.CalculateData()
	tableArea, _ := pivotTable.GetTableRange1()
	startRow, _ := tableArea.Get_StartRow()
	endRow, _ := tableArea.Get_EndRow()
	startColumn, _ := tableArea.Get_StartColumn()
	var labels string
	for row := startRow + 1; row < endRow; row++ {
		cell, _ := cells.Get_Int_Int(row, startColumn)
		cellValue, _ := cell.GetStringValue()
		labels += cellValue + " "
	}
	labels = strings.TrimSpace(labels)
	fmt.Println(labels)
	// This prints: cherry apple carrot potato banana
	pivotItemCollection3, _ := productField.GetPivotItems()
	pivotItem3, _ := pivotItemCollection3.Get_String("banana")
	bananaPos, _ := pivotItem3.GetPosition()
	fmt.Println(bananaPos)
	// This prints: 4
	workbook.Save_String("outputManualSortByMove.xlsx")
}
```

## **Set the Absolute Position of an Item**
`PivotItem.GetPosition()` and `PivotItem.SetPosition(value int32)` read and write an item's zero-based position among all items of its field. Setting a position moves the item to that position, and the items between its old and new positions shift by one.
A value below `0` is treated as the first position. A value beyond the last valid position is treated as the last position.
`PivotField.GetItems()` lists item captions in their current order. `PivotField.GetOriginalItems()` preserves the source-data order, allowing the current and original sequences to be compared.
Use the following steps to set absolute item positions:
1. Create the workbook, populate the common sample data, and create the PivotTable.
2. Use `AddFieldToArea` to add `product` to the row area and `amount` to the data area, and then calculate the PivotTable.
3. Get the product field and its `cherry` item.
4. Read and print the initial position of `cherry`, which is `4`.
5. Move `cherry` to the first position with `cherry.SetPosition(0)`.
6. Move `apple` to the last position with `productField.GetPivotItems().Get_String("apple").SetPosition(4)`.
7. Call `PivotTable.CalculateData()`.
8. Print the current item order and the original source order.
9. Print the final position of `cherry`.
10. Save the workbook as `outputManualSortByPosition.xlsx`.
The current item order is `cherry banana carrot potato apple`. The original source order remains `apple banana carrot potato cherry`, and the final position of `cherry` is `0`.

{{% alert color="primary" %}}
**Go binding note (v26.12.0)**: `PivotField.GetItems()` and `PivotField.GetOriginalItems()` can return malformed item captions in this release, so the absolute-position example reads the captions through `GetPivotItems()` and records the original order before moving the items.
{{% /alert %}}

```go
package main

import (
	"fmt"
	"strings"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func itemNames(field *PivotField) string {
	items, _ := field.GetPivotItems()
	count, _ := items.GetCount()
	names := make([]string, 0, count)
	for i := 0; i < int(count); i++ {
		item, _ := items.Get_Int(int32(i))
		name, _ := item.GetName()
		names = append(names, name)
	}
	return strings.Join(names, " ")
}

func main() {
	// Create workbook and worksheet
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	// Populate data
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell2, _ := cells.Get_String("B1")
	cell2.PutValue_String("product")
	cell3, _ := cells.Get_String("C1")
	cell3.PutValue_String("amount")
	cell4, _ := cells.Get_String("A2")
	cell4.PutValue_String("fruit")
	cell5, _ := cells.Get_String("B2")
	cell5.PutValue_String("apple")
	cell6, _ := cells.Get_String("C2")
	cell6.PutValue_Int(50)
	cell7, _ := cells.Get_String("A3")
	cell7.PutValue_String("fruit")
	cell8, _ := cells.Get_String("B3")
	cell8.PutValue_String("banana")
	cell9, _ := cells.Get_String("C3")
	cell9.PutValue_Int(30)
	cell10, _ := cells.Get_String("A4")
	cell10.PutValue_String("vegetable")
	cell11, _ := cells.Get_String("B4")
	cell11.PutValue_String("carrot")
	cell12, _ := cells.Get_String("C4")
	cell12.PutValue_Int(20)
	cell13, _ := cells.Get_String("A5")
	cell13.PutValue_String("vegetable")
	cell14, _ := cells.Get_String("B5")
	cell14.PutValue_String("potato")
	cell15, _ := cells.Get_String("C5")
	cell15.PutValue_Int(40)
	cell16, _ := cells.Get_String("A6")
	cell16.PutValue_String("fruit")
	cell17, _ := cells.Get_String("B6")
	cell17.PutValue_String("cherry")
	cell18, _ := cells.Get_String("C6")
	cell18.PutValue_Int(25)
	// Create pivot table
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	// Access product field and cherry item
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	productField, _ := pivotFieldCollection.Get_Int(0)
	pivotItemCollection, _ := productField.GetPivotItems()
	cherry, _ := pivotItemCollection.Get_String("cherry")
	// Capture the original source order and print the initial position
	originalOrder := itemNames(productField)
	cherryposition, _ := cherry.GetPosition()
	fmt.Println(cherryposition)
	// This prints: 4
	// Manual sort by position
	cherry.SetPosition(0)
	pivotItemCollection2, _ := productField.GetPivotItems()
	pivotItem, _ := pivotItemCollection2.Get_String("apple")
	pivotItem.SetPosition(4)
	pivotTable.CalculateData()
	// Print items after manual sort
	fmt.Println(itemNames(productField))
	// This prints: cherry banana carrot potato apple
	fmt.Println(originalOrder)
	// This prints: apple banana carrot potato cherry
	// Print final position of cherry
	cherryposition2, _ := cherry.GetPosition()
	fmt.Println(cherryposition2)
	// This prints: 0
	// Save workbook
	workbook.Save_String("outputManualSortByPosition.xlsx")
}
```

## **Swap Two Items**
`PivotItemCollection.SwapItem(index1 int32, index2 int32)` exchanges two items in one call. It is the only overload of `SwapItem`.
Both arguments are zero-based positions in the field's current order. They do not refer to indexes in the original source data. An index outside the collection causes a general Aspose exception. Supplying the same index twice leaves the order unchanged.
Use the following steps to swap PivotTable items:
1. Create the workbook, populate the common sample data, and create the PivotTable with `product` in the row area and `amount` in the data area.
2. Calculate the PivotTable and obtain `productField.GetPivotItems()` as a `PivotItemCollection`.
3. Swap positions `0` and `4`.
4. Swap positions `1` and `3`.
5. Call `PivotTable.CalculateData()` and read the rendered row labels.
6. Print the rendered labels.
7. Save the workbook as `outputManualSortBySwap.xlsx`.
The final rendered order is `cherry potato carrot banana apple`.

```go
package main

import (
	"fmt"
	"strings"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	// Fill data
	cell2, _ := cells.Get_String("A1")
	cell2.PutValue_String("category")
	cell3, _ := cells.Get_String("B1")
	cell3.PutValue_String("product")
	cell4, _ := cells.Get_String("C1")
	cell4.PutValue_String("amount")
	cell5, _ := cells.Get_String("A2")
	cell5.PutValue_String("fruit")
	cell6, _ := cells.Get_String("B2")
	cell6.PutValue_String("apple")
	cell7, _ := cells.Get_String("C2")
	cell7.PutValue_Int(50)
	cell8, _ := cells.Get_String("A3")
	cell8.PutValue_String("fruit")
	cell9, _ := cells.Get_String("B3")
	cell9.PutValue_String("banana")
	cell10, _ := cells.Get_String("C3")
	cell10.PutValue_Int(30)
	cell11, _ := cells.Get_String("A4")
	cell11.PutValue_String("vegetable")
	cell12, _ := cells.Get_String("B4")
	cell12.PutValue_String("carrot")
	cell13, _ := cells.Get_String("C4")
	cell13.PutValue_Int(20)
	cell14, _ := cells.Get_String("A5")
	cell14.PutValue_String("vegetable")
	cell15, _ := cells.Get_String("B5")
	cell15.PutValue_String("potato")
	cell16, _ := cells.Get_String("C5")
	cell16.PutValue_Int(40)
	cell17, _ := cells.Get_String("A6")
	cell17.PutValue_String("fruit")
	cell18, _ := cells.Get_String("B6")
	cell18.PutValue_String("cherry")
	cell19, _ := cells.Get_String("C6")
	cell19.PutValue_Int(25)
	// Add a pivot table
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	// Manual sort by swapping items
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	productField, _ := pivotFieldCollection.Get_Int(0)
	items, _ := productField.GetPivotItems()
	items.SwapItem(0, 4)
	items.SwapItem(1, 3)
	pivotTable.CalculateData()
	// Collect labels from the rendered pivot table
	tableArea, _ := pivotTable.GetTableRange1()
	startRow, _ := tableArea.Get_StartRow()
	endRow, _ := tableArea.Get_EndRow()
	startColumn, _ := tableArea.Get_StartColumn()
	var labels string
	for row := startRow + 1; row < endRow; row++ {
		cell, _ := cells.Get_Int_Int(row, startColumn)
		cellValue, _ := cell.GetStringValue()
		labels += cellValue + " "
	}
	labels = strings.TrimSpace(labels)
	fmt.Println(labels)
	// This prints: cherry potato carrot banana apple
	// Save workbook
	workbook.Save_String("outputManualSortBySwap.xlsx")
}
```

## **Move an Item Inside Its Parent Node**
When multiple fields are nested in the row or column area, each item of an inner field belongs to the parent item displayed above it. `PivotItem.Move(offset int32)` and `PivotItem.GetPosition()` count positions across all items of the field, regardless of parent node. Consequently, a relative offset of `1` can skip items belonging to another node.
Use `PivotTable.MoveItem(PivotFieldType_Row, []string{"fruit", "cherry"}, true, 0)` to order items within a parent node:
- `region` identifies the field area and is either `PivotFieldType_Row` or `PivotFieldType_Column`.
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
5. Move `cherry` to the first position inside the `fruit` node with `PivotTable.MoveItem(PivotFieldType_Row, []string{"fruit", "cherry"}, true, 0)`.
6. Move `potato` up one position inside the `vegetable` node with `PivotTable.MoveItem(PivotFieldType_Row, []string{"vegetable", "potato"}, false, -1)`.
7. Move the `vegetable` outer node itself to the top with `PivotTable.MoveItem(PivotFieldType_Row, []string{"vegetable"}, true, 0)`.
8. Call `PivotTable.CalculateData()` and read the rendered row labels.
9. Print the rendered labels.
10. Save the workbook as `outputManualSortInNode.xlsx`.
11. Reload that workbook with `NewWorkbook_String("outputManualSortInNode.xlsx")`.
12. Obtain the reloaded PivotTable, call `CalculateData()`, read the labels again, and print them to demonstrate that the manual order survives saving and reloading.
The rendered label sequence before and after reloading is `vegetable potato carrot fruit cherry apple banana`.

```go
package main

import (
	"fmt"
	"strings"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell2, _ := cells.Get_String("B1")
	cell2.PutValue_String("product")
	cell3, _ := cells.Get_String("C1")
	cell3.PutValue_String("amount")
	cell4, _ := cells.Get_String("A2")
	cell4.PutValue_String("fruit")
	cell5, _ := cells.Get_String("B2")
	cell5.PutValue_String("apple")
	cell6, _ := cells.Get_String("C2")
	cell6.PutValue_Int(50)
	cell7, _ := cells.Get_String("A3")
	cell7.PutValue_String("fruit")
	cell8, _ := cells.Get_String("B3")
	cell8.PutValue_String("banana")
	cell9, _ := cells.Get_String("C3")
	cell9.PutValue_Int(30)
	cell10, _ := cells.Get_String("A4")
	cell10.PutValue_String("vegetable")
	cell11, _ := cells.Get_String("B4")
	cell11.PutValue_String("carrot")
	cell12, _ := cells.Get_String("C4")
	cell12.PutValue_Int(20)
	cell13, _ := cells.Get_String("A5")
	cell13.PutValue_String("vegetable")
	cell14, _ := cells.Get_String("B5")
	cell14.PutValue_String("potato")
	cell15, _ := cells.Get_String("C5")
	cell15.PutValue_Int(40)
	cell16, _ := cells.Get_String("A6")
	cell16.PutValue_String("fruit")
	cell17, _ := cells.Get_String("B6")
	cell17.PutValue_String("cherry")
	cell18, _ := cells.Get_String("C6")
	cell18.PutValue_Int(25)
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	// cherry moves to the first position of the fruit node.
	pivotTable.MoveItem(PivotFieldType_Row, []string{"fruit", "cherry"}, true, 0)
	// potato moves one position up inside the vegetable node.
	pivotTable.MoveItem(PivotFieldType_Row, []string{"vegetable", "potato"}, false, -1)
	// the vegetable node itself moves to the top.
	pivotTable.MoveItem(PivotFieldType_Row, []string{"vegetable"}, true, 0)
	pivotTable.CalculateData()
	// Call CalculateData a second time so the rendered captions are refreshed
	// after the moves before they are read back.
	pivotTable.CalculateData()
	tableArea, _ := pivotTable.GetTableRange1()
	startRow, _ := tableArea.Get_StartRow()
	endRow, _ := tableArea.Get_EndRow()
	startColumn, _ := tableArea.Get_StartColumn()
	var labels string
	for row := startRow + 1; row < endRow; row++ {
		cell, _ := cells.Get_Int_Int(row, startColumn)
		cellStr, _ := cell.GetStringValue()
		labels += cellStr + " "
	}
	labels = strings.TrimSpace(labels)
	fmt.Println(labels)
	// This prints: vegetable potato carrot fruit cherry apple banana
	workbook.Save_String("outputManualSortInNode.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputManualSortInNode.xlsx")
	worksheetCollection2, _ := reloadedWorkbook.GetWorksheets()
	worksheet2, _ := worksheetCollection2.Get_Int(0)
	reloadedCells, _ := worksheet2.GetCells()
	pivotTableCollection2, _ := worksheet2.GetPivotTables()
	reloadedPivot, _ := pivotTableCollection2.Get_Int(0)
	reloadedPivot.CalculateData()
	reloadArea, _ := reloadedPivot.GetTableRange1()
	reloadStartRow, _ := reloadArea.Get_StartRow()
	reloadEndRow, _ := reloadArea.Get_EndRow()
	reloadStartColumn, _ := reloadArea.Get_StartColumn()
	var reloadedLabels string
	for row := reloadStartRow + 1; row < reloadEndRow; row++ {
		cell, _ := reloadedCells.Get_Int_Int(row, reloadStartColumn)
		cellStr, _ := cell.GetStringValue()
		reloadedLabels += cellStr + " "
	}
	reloadedLabels = strings.TrimSpace(reloadedLabels)
	fmt.Println(reloadedLabels)
	// This prints: vegetable potato carrot fruit cherry apple banana
}
```

{{% alert color="primary" %}}
A manual order applies while the field is not automatically sorted. Calling `PivotField.SortBy_SortOrder(SortOrder_Ascending)` or `PivotField.SortBy_SortOrder(SortOrder_Descending)` overrides the manual order. Calling `PivotField.SortBy_SortOrder(SortOrder_Natural)` switches back to the manual order.
Column fields use the same `PivotTable.MoveItem` calls as row fields. For example, `PivotTable.MoveItem(PivotFieldType_Column, []string{"Q2"}, false, -1)` moves `Q2` before the item that precedes it.
{{% /alert %}}

## **Related Articles**
- [Auto Sort Pivot Field](/cells/go-cpp/auto-sort-pivot-field/)
- [Group Pivot Fields in the Pivot Table](/cells/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/go-cpp/discrete-group-pivot-fields/)
- [Expand and Collapse Pivot Field Items](/cells/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}