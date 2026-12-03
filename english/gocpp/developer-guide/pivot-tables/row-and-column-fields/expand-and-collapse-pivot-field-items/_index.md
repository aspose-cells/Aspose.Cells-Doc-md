---
title: Expand and Collapse Pivot Field Items
linktitle: Expand and Collapse
description: Learn how to expand or collapse pivot field items in an Excel pivot table, manage details for an entire pivot field, and control the expand/collapse drill buttons with Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, pivot table, expand, collapse, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, Excel pivot table
type: docs
weight: 100
url: /go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
A PivotTable with multiple fields in the row area displays an outline. In an outline that contains an outer `category` field and an inner `product` field, each category item contains the corresponding product items beneath it.
Aspose.Cells provides three separate controls for managing this outline:
- `PivotItem.IsDetailHidden` controls the expanded or collapsed state of an individual pivot item.
- `PivotField.ShowAllDetails()` and `PivotField.HideAllDetails()` control the details of every item in a field.
- `PivotTable.ShowDrill` controls whether the expand and collapse `+` and `-` buttons appear in the row-label area.
Item state and button visibility are separate concerns. Setting `ShowDrill` to `false` hides the drill buttons but does not expand or collapse any pivot items.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` and `PivotField.HideAllDetails()` are parameterless methods and must be called on the intended `PivotField` instance.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that contains two or more fields in the row area, such as `category` and `product`, displays each outer category item with its inner product items underneath it.
- Large outlines can become difficult to scan. Collapsing selected items produces a summary-first report while allowing users to expand the relevant items when needed.
- Aspose.Cells supports item-level control through `PivotItem.IsDetailHidden`, field-wide control through `PivotField.ShowAllDetails()` and `PivotField.HideAllDetails()`, and drill-button visibility through `PivotTable.ShowDrill`.

## **Expand or Collapse a Single Pivot Item**
`PivotItem.IsDetailHidden` is a settable `bool` property. Set it to `true` to collapse an item and hide the rows contributed by the inner row field. Set it to `false` to expand the item and show those rows again.
The sample outline uses `category` as the outer row field and `product` as the inner row field. Retrieve the `fruit` item through the `PivotItemCollection`, for example `field.PivotItems["fruit"]`.
Use the following sequence to control an individual item:
1. Create the sample PivotTable with `sheet.PivotTables.Add("=A1:C6", 1, 4)` and use the returned `PivotTable` directly.
2. Add `category` to the row area first and `product` to the row area second. Add `amount` to the data area.
3. Obtain the `category` `PivotField` from the PivotTable’s row-field collection.
4. Set `field.PivotItems["fruit"].IsDetailHidden` to `true` to collapse only the `fruit` item.
5. Call `pivotTable.CalculateData()` to refresh the rendered PivotTable layout.
6. Read `field.PivotItems["fruit"].IsDetailHidden` again and verify that its value is `true`.
7. Save the workbook as `outputExpandCollapsePivotItem.xlsx`.
To expand the same item later, set its `IsDetailHidden` property to `false` and call `pivotTable.CalculateData()` again.
The expected layout before collapsing `fruit` is:
- `fruit` has a subtotal of `105` and displays `apple` with `50`, `banana` with `30`, and `cherry` with `25`.
- `vegetable` has a subtotal of `60` and displays `carrot` with `20` and `potato` with `40`.
- `Grand Total` is `165`.
After collapsing only `fruit`:
- The `fruit` child rows are hidden, and the `fruit` row shows `105`.
- `vegetable` remains expanded and shows `60`, with `carrot` showing `20` and `potato` showing `40`.
- `Grand Total` remains `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **Expand or Collapse an Entire Pivot Field**
`PivotField.HideAllDetails()` collapses all items in the selected field, while `PivotField.ShowAllDetails()` expands all previously collapsed items in that field. Both methods take no arguments.
Apply the operation to the outer `category` field so that the inner `product` details beneath each category are affected. Call `pivotTable.CalculateData()` after each operation to refresh the rendered layout.
Use the following sequence to control an entire field:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Obtain the `category` `PivotField` from the row-field collection.
3. Call `categoryField.HideAllDetails()` with no arguments.
4. Call `pivotTable.CalculateData()`.
5. Confirm that only `fruit` with `105`, `vegetable` with `60`, and `Grand Total` with `165` remain.
6. Call `categoryField.ShowAllDetails()` with no arguments.
7. Call `pivotTable.CalculateData()` again.
8. Confirm that the complete outline is restored.
9. Save the workbook as `outputExpandCollapsePivotField.xlsx`.
The restored outline contains `fruit` with `105`, `apple` with `50`, `banana` with `30`, `cherry` with `25`, `vegetable` with `60`, `carrot` with `20`, `potato` with `40`, and `Grand Total` with `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **Show or Hide the Expand/Collapse Buttons**
`PivotTable.ShowDrill` is a plain `bool` property with a default value of `true`. It corresponds to Excel’s **Show expand/collapse buttons** option in PivotTable Options.
Set `ShowDrill` to `false` to hide the `+` and `-` drill buttons next to row labels. The property is stored in the PivotTable definition as the `showDrill` attribute and survives saving and reloading the workbook.
`ShowDrill` only controls button visibility. It does not change which pivot items are expanded or collapsed. Do not confuse it with `EnableDrilldown`, which controls double-click drill-through to the source rows rather than the display of outline expansion controls.
Use the following sequence to hide the buttons and verify that the setting is persisted:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Confirm that the new PivotTable’s `ShowDrill` value is `true`.
3. Set `pivotTable.ShowDrill` to `false` without changing `EnableDrilldown`.
4. Call `pivotTable.CalculateData()` to refresh the PivotTable layout.
5. Save the workbook as `outputShowDrillButtons.xlsx`.
6. Reopen the saved workbook, inspect the first PivotTable on its first worksheet, and verify that `ShowDrill` remains `false`.
The `+` and `-` buttons no longer appear next to the row labels. The pivot items retain their existing expansion state. Because the sample does not explicitly collapse any items, its default expanded outline remains expanded.

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Top 10 Show or Filter in Pivot Table](/cells/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}