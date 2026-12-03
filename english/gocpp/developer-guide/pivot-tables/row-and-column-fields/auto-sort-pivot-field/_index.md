---
title: Auto Sort Pivot Field
linktitle: Auto Sort Pivot Field
description: Learn how to auto sort a pivot field in an Excel pivot table by labels, by the grand totals of a data field, or by the values of a selected row or column, and how to read the auto sort settings back with Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, pivot table, auto sort, PivotField, SortBy, SortOrder, SortSetting, grand total, C++, Excel pivot table
type: docs
weight: 110
url: /go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
By default, a pivot field keeps its items in source order. Aspose.Cells can sort the items of a pivot field automatically through the `PivotField.SortBy` methods, which correspond to the **AutoSort** options of an Excel PivotTable:
- `PivotField.SortBy(SortOrder)` sorts the items by their captions, which is the label sort.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` sorts the items by the values of a data field. The Go binding cannot pass a null `cellName` and rejects an empty one, so pass the name of a cell inside a value column or a value row to rank the items by that selected column or row; the grand-total example below ranks by `F6`, the grand-total cell of the data column, which produces the grand-total order.
- `PivotField.GetSortSetting()` reads the applied auto sort configuration back as a `PivotFieldSortSetting` object.
The `fieldSortedBy` argument is the zero-based index of the data field whose values rank the items, so `0` refers to the first field in the data area and `1` to the second. `SortOrder` provides `SortOrder_Ascending`, `SortOrder_Descending`, and `SortOrder_Natural`, where `SortOrder_Natural` keeps the items in their source order.
After a sort is applied, call `PivotTable.CalculateData()` so the rendered PivotTable area reflects the new item order. The `GetPivotItems()` collection of the field itself keeps the source order; only the rendered rows and columns are reordered, which is why the examples below read the rendered cells of the pivot area.

{{% alert color="primary" %}}
The deprecated classic auto-sort members (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault`, and the `SortBy` overload that takes a `PivotLineType`) are not wrapped by the Go binding at all. Use `SortBy_SortOrder`, `SortBy_SortOrder_Int_String`, and `GetSortSetting()` instead.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that lists regions in source order is hard to scan. Sorting the row field alphabetically by label produces a stable, predictable order.
- A sales report reads best when the strongest performers come first. Sorting a row field by the grand totals of a data field in descending order moves the highest total to the top.
- When a PivotTable places a field in the column area, the interesting ranking often belongs to one row only, such as the figures of a single quarter or a single region. Sorting by a selected row or column ranks the items by the values of that specific row or column instead of the grand totals.
- A workflow that reopens saved workbooks can verify an existing auto sort configuration through `PivotField.GetSortSetting()` without re-applying any sort.

## **Sort by Label**
`PivotField.SortBy(SortOrder)` sorts the items of a pivot field by their captions. Applied to a row field, the row labels appear in ascending alphabetical order after `PivotTable.CalculateData()` is called.
The sample data contains three regions in non-alphabetical source order: `West`, `East`, and `North`. The `sales` column is the only data field.
Use the following sequence to sort a row field by label:
1. Create the sample PivotTable with `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` and use the returned `PivotTable` directly.
2. Add `region` to the row area and `sales` to the data area.
3. Call `pivotTable.CalculateData()` once so the pivot body exists.
4. Call `regionField.SortBy_SortOrder(SortOrder_Ascending)` on the row field.
5. Call `pivotTable.CalculateData()` again and read the rendered row labels.
6. Save the workbook as `outputAutoSortByLabel.xlsx`.
The rendered rows change from the source order `West`, `East`, `North` to `East`, `North`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
If the field already carries a value-based auto sort configuration, the one-argument `SortBy_SortOrder` call changes only the direction of that configuration; it does not switch the field back to label sorting. Check `PivotField.GetSortSetting().IsSortByLabels()` to confirm which mode is active.
{{% /alert %}}

{{% alert color="warning" %}}
**Go binding note (v26.10)**: after any auto sort applied through `SortBy_SortOrder` or `SortBy_SortOrder_Int_String` — the label sort above and the `F6`/`G7`/`H4` examples below — the caption of the first rendered item of the sorted field intermittently reads as a malformed string instead of its label (observed in roughly half of the runs, and the malformed value can persist into the saved workbook). The item ORDER the sort produces is correct and the auto sort settings are unaffected; only that one rendered string is damaged. This is why the examples on this page describe their expected order in prose instead of a guaranteed printed output. Re-run the example and reopen the saved workbook if a rendered caption looks corrupted.
{{% /alert %}}

## **Sort by Grand Totals of a Data Field**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` ranks the items of a pivot field by the values of a data field instead of by their captions. The Go binding cannot pass a null `cellName` and rejects an empty one with an `Invalid cell name` error, so the grand-total ranking goes through `F6`, the grand-total cell of the data column: ranking the regions by the figures of the only values column produces exactly the grand-total order.
The sample data produces the region totals `West` with `60`, `East` with `70`, and `North` with `80`. A descending sort by grand totals therefore moves `North` to the top.
Use the following sequence to sort a row field by grand totals:
1. Create the same sample PivotTable with `region` in the row area and `sales` as the only data field.
2. Call `pivotTable.CalculateData()` once so the pivot body exists.
3. Call `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` to rank the regions by the grand-total figures of the `sales` column.
4. Call `pivotTable.CalculateData()` again and read the rendered row labels.
5. Save the workbook as `outputAutoSortByGrandTotal.xlsx`.
The rendered rows change from `West`, `East`, `North` to `North`, `East`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **Sort by a Selected Row or Column**
The same three-argument overload ranks the items by the values of one selected column or row when `cellName` names a cell inside that column or row. Any cell of the value column works for a row field, whether it is a body cell, the grand-total cell, or the column-header cell, because Aspose.Cells resolves the cell to its column; the same applies to a value row for a column field. The examples use the grand-total cell. A cell outside the value columns, such as a row-label cell or a cell outside the pivot area, makes the binding return an out-of-range error.
The sample now places `quarter` in the column area. The rendered pivot starts at cell `E2`, so the quarter headers sit in row `3`, the region rows occupy rows `4` to `6`, and the grand-total row is row `7`. Column `G` holds the `Q2` values, which makes `G7` the grand-total cell of the `Q2` column.
Use the following sequence to sort a row field by a selected column:
1. Create the sample PivotTable with `region` in the row area, `quarter` in the column area, and `sales` in the data area.
2. Call `pivotTable.CalculateData()` once so the pivot body exists.
3. Call `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` to rank the regions by the values of the `Q2` column.
4. Call `pivotTable.CalculateData()` again and read the rendered row labels.
5. Save the workbook as `outputAutoSortBySelectedColumn.xlsx`.
The `Q2` values are `East` with `60`, `North` with `50`, and `West` with `20`, so a descending sort produces `East`, `North`, `West` (see the Go binding note above about rendered captions).

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

A column field is sorted the same way, except that the selected cell identifies a row. The grand-total column is column `H`, and the `West` row is row `4`, so `H4` is the grand-total cell of the `West` row. The `West` row holds `Q1` with `40` and `Q2` with `20`, so a descending sort by that row places `Q1` before `Q2`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **Get the Auto Sort Settings**
`PivotField.GetSortSetting()` returns the auto sort configuration that is currently applied to the field as a `PivotFieldSortSetting` object. Its members report how the field sorts:
- `GetSortType()` returns the sort direction: `0` for `SortOrder_Ascending`, `1` for `SortOrder_Descending`, and `2` for `SortOrder_Natural`, which keeps the items in their source order. A new field reports `2`.
- `IsSortByLabels()` returns `true` when the items sort by their captions.
- `GetSortBy()` returns the zero-based index of the data field whose values rank the items, or `-1` when the field sorts by labels.
- `GetCell()` returns the name of the cell that identifies the selected value column or row. In this binding version it returns a malformed string after a cell-name sort, which is why the example below does not print it.
- `GetLineTypeSortedBy()` returns `2` (`GrandTotal`) when the items rank by grand totals and `0` (`Regular`) when they rank by a selected row or column. A label sort reports `2` as well, so `IsSortByLabels()` is the member that tells the modes apart.
- `IsSimpleSort()` returns `true` for a new field and stays `true` after the `SortBy` methods are applied.
The configuration is stored with the PivotTable and survives saving and reloading the workbook.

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
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Top 10 Show or Filter in Pivot Table](/cells/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expand and Collapse Pivot Field Items](/cells/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}