---
title: Change Pivot Field Layout
linktitle: Change Layout
description: Learn how to change nested PivotTable row field layouts in Aspose.Cells for Go via C++ using outline form, compact form, tabular form, and configurable pivot table subtotals.
keywords: Aspose.Cells, Go via C++, pivot table, pivot field, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, outline form, compact form, tabular form, subtotals
type: docs
weight: 130
url: /go-cpp/change-pivot-field-layout/
---

## **Introduction**
When two or more fields are placed in the row area of a PivotTable, such as `region` over `quarter`, the items of the inner field are nested under the items of the outer field. The defaults and rendered results shown on this page were checked against Aspose.Cells for Go via C++ 26.11.
Aspose.Cells controls this nesting through three readable and writable `bool` settings of the outer `PivotField`. These settings correspond to the following options under the **Layout & Print** tab in Excel's Field Settings dialog:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Show item labels in outline form**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Display labels from the next field in the same column (compact form)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Show subtotals at top of group**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - The getter returns the current `bool` value.
  - Its default value is `true` on a newly created PivotTable.
  - Calling `SetShowInOutlineForm(false)` turns off the outline layout and produces the tabular layout.
  - In the tabular layout, the first nested item shares its row with the outer label, the outer label is not repeated on subsequent detail rows, and each group ends with a separate subtotal row such as `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - The getter returns the current `bool` value.
  - Its default value is `true` on a newly created PivotTable.
  - While `GetShowInCompactForm()` returns `true`, labels from the nested field appear in the same column as the outer field's labels.
  - Calling `SetShowInCompactForm(false)` gives the nested field a column of its own, producing the non-compact outline form.
  - Compact form is a sub-mode of the outline layout. Therefore, `GetShowInCompactForm()` affects rendering only while `GetShowInOutlineForm()` returns `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - The getter returns the current `bool` value.
  - Its default value is `true` on a newly created PivotTable.
  - When `GetShowSubtotalAtTop()` returns `true`, an outer item's subtotal appears on that item's own row at the top of its group.
  - Calling `SetShowSubtotalAtTop(false)` places the subtotal after the group's detail rows in a separate row labeled with the item name followed by the word `Total`, such as `West Total`.

{{% alert color="primary" %}}
The three settings interact. `GetShowInCompactForm()` affects the rendering only while `GetShowInOutlineForm()` returns `true`, and the tabular layout produced by `SetShowInOutlineForm(false)` shows the subtotal rows below their groups whatever the value returned by `GetShowSubtotalAtTop()`.
{{% /alert %}}

Apply these settings to the outer row field, which is the field whose items contain the nested field. After changing a setting, call `PivotTable.CalculateData()` so that the rendered PivotTable range reflects the new layout. The setting values are stored in the PivotTable definition and survive saving and reloading the workbook.
Aspose.Cells also provides the following parameterless whole-table shortcuts:
- `PivotTable.ShowInCompactForm()` calls `SetShowInOutlineForm(true)` and `SetShowInCompactForm(true)` on every row field.
- `PivotTable.ShowInOutlineForm()` calls `SetShowInOutlineForm(true)` and `SetShowInCompactForm(false)` on every row field.
- `PivotTable.ShowInTabularForm()` calls both setters with `false` on every row field.
`ShowInTabularForm()` is a `PivotTable` method. For a single field, call `SetShowInOutlineForm(false)` on that field to use the tabular layout.

## **Possible Usage Scenarios**
- **Reducing horizontal width:** A report with several nested row fields becomes wide in outline form because each field occupies a column. Compact form keeps the row labels in one column and saves horizontal space.
- **Producing a tabular listing:** Some readers prefer a listing in which each group begins with the outer label and first inner item side by side, continues with the remaining detail rows, and ends with a separate subtotal row. Turning off the outline layout produces this result.
- **Creating accounting-style reports:** An accounting report may need each subtotal to follow the detail rows of its group. Calling `SetShowSubtotalAtTop(false)` moves each subtotal to the bottom of the group.

## **Display the Nested Labels in a Separate Column**
`PivotField.GetShowInCompactForm()` controls whether the nested field's labels share the outer field's column. A PivotTable created with Aspose.Cells starts in compact form.
1. Create the sample workbook and PivotTable.
2. Add `region` and then `quarter` to the row area, add `sales` to the data area, and call `CalculateData()`.
3. Read the default compact layout from the rendered cells.
4. Call `SetShowInCompactForm(false)` on `pivotTable.GetRowFields().Get(0)`, then call `CalculateData()` again.
5. Read the outline layout and save the workbook as `outputPivotFieldOutlineForm.xlsx`.
Before the change, the layout is as follows:
- `E2` contains `Row Labels`.
- `E4` contains `Q1`.
- `F3` contains `60`.
- The quarter label shares column E with the region labels, while the values occupy column F.
- The rendered pivot area occupies `E2:F12`.
After `SetShowInCompactForm(false)` is called, the nested labels move to their own column while the outline layout remains enabled. The layout is then as follows:
- `F2` contains `quarter`.
- `F4` contains `Q1`.
- `G3` contains `60`.
- The nested labels now occupy column F, and the values occupy column G.
- The rendered pivot area grows to `E2:G12`.

```go
package main

import (
	"fmt"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell2, _ := cells.Get_String("B1")
	cell2.PutValue_String("quarter")
	cell3, _ := cells.Get_String("C1")
	cell3.PutValue_String("sales")
	cell4, _ := cells.Get_String("A2")
	cell4.PutValue_String("West")
	cell5, _ := cells.Get_String("B2")
	cell5.PutValue_String("Q1")
	cell6, _ := cells.Get_String("C2")
	cell6.PutValue_Int(40)
	cell7, _ := cells.Get_String("A3")
	cell7.PutValue_String("East")
	cell8, _ := cells.Get_String("B3")
	cell8.PutValue_String("Q1")
	cell9, _ := cells.Get_String("C3")
	cell9.PutValue_Int(10)
	cell10, _ := cells.Get_String("A4")
	cell10.PutValue_String("West")
	cell11, _ := cells.Get_String("B4")
	cell11.PutValue_String("Q2")
	cell12, _ := cells.Get_String("C4")
	cell12.PutValue_Int(20)
	cell13, _ := cells.Get_String("A5")
	cell13.PutValue_String("East")
	cell14, _ := cells.Get_String("B5")
	cell14.PutValue_String("Q2")
	cell15, _ := cells.Get_String("C5")
	cell15.PutValue_Int(60)
	cell16, _ := cells.Get_String("A6")
	cell16.PutValue_String("North")
	cell17, _ := cells.Get_String("B6")
	cell17.PutValue_String("Q1")
	cell18, _ := cells.Get_String("C6")
	cell18.PutValue_Int(30)
	cell19, _ := cells.Get_String("A7")
	cell19.PutValue_String("North")
	cell20, _ := cells.Get_String("B7")
	cell20.PutValue_String("Q2")
	cell21, _ := cells.Get_String("C7")
	cell21.PutValue_Int(50)
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	regionField, _ := pivotFieldCollection.Get_Int(0)
	cells2, _ := worksheet.GetCells()
	cell22, _ := cells2.Get_String("E2")
	cell22stringValue, _ := cell22.GetStringValue()
	fmt.Println("E2:", cell22stringValue)
	// This prints: E2: Row Labels
	cells3, _ := worksheet.GetCells()
	cell23, _ := cells3.Get_String("E4")
	cell23stringValue, _ := cell23.GetStringValue()
	fmt.Println("E4:", cell23stringValue)
	// This prints: E4: Q1
	cells4, _ := worksheet.GetCells()
	cell24, _ := cells4.Get_String("F3")
	cell24stringValue, _ := cell24.GetStringValue()
	fmt.Println("F3:", cell24stringValue)
	// This prints: F3: 60
	regionField.SetShowInCompactForm(false)
	pivotTable.CalculateData()
	cells5, _ := worksheet.GetCells()
	cell25, _ := cells5.Get_String("F2")
	cell25stringValue, _ := cell25.GetStringValue()
	fmt.Println("F2:", cell25stringValue)
	// This prints: F2: quarter
	cells6, _ := worksheet.GetCells()
	cell26, _ := cells6.Get_String("F4")
	cell26stringValue, _ := cell26.GetStringValue()
	fmt.Println("F4:", cell26stringValue)
	// This prints: F4: Q1
	cells7, _ := worksheet.GetCells()
	cell27, _ := cells7.Get_String("G3")
	cell27stringValue, _ := cell27.GetStringValue()
	fmt.Println("G3:", cell27stringValue)
	// This prints: G3: 60
	workbook.Save_String("outputPivotFieldOutlineForm.xlsx")
}
```

## **Turn Off the Outline Layout**
`PivotField.GetShowInOutlineForm()` controls whether the field uses the outline layout. Calling `SetShowInOutlineForm(false)` turns that layout off and produces a tabular arrangement:
- The first nested item shares a row with the outer label.
- The outer label is not repeated on the group's following detail rows.
- Each group ends with a separate subtotal row.
- `GetShowInCompactForm()` has no effect while `GetShowInOutlineForm()` returns `false`, so the example leaves it at its default value.
1. Create the same sample PivotTable from scratch.
2. Call `SetShowInOutlineForm(false)` on `pivotTable.GetRowFields().Get(0)` and call `CalculateData()`.
3. Read the tabular layout from the rendered cells.
4. Save the workbook as `outputPivotFieldTabularLayout.xlsx`.
The tabular layout occupies `E2:G12`. Its headers are `Row Labels` in `E2`, `quarter` in `F2`, and `Sum of sales` in `G2`.
The West group occupies rows 3–5:
- `E3` is `West`, `F3` is `Q1`, and `G3` is `40`.
- `F4` is `Q2` and `G4` is `20`. The region label is absent from row 4.
- `E5` is `West Total` and `G5` is `60`.
The East group occupies rows 6–8:
- `E6` is `East`, `F6` is `Q1`, and `G6` is `10`.
- `F7` is `Q2` and `G7` is `60`.
- `E8` is `East Total` and `G8` is `70`.
The North group occupies rows 9–11:
- `E9` is `North`, `F9` is `Q1`, and `G9` is `30`.
- `F10` is `Q2` and `G10` is `50`.
- `E11` is `North Total` and `G11` is `80`.
`E12` is `Grand Total` and `G12` is `210`. Separate subtotal rows appear below their groups in this layout whatever the value returned by `GetShowSubtotalAtTop()`.

```go
package main

import (
	"fmt"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell2, _ := cells.Get_String("B1")
	cell2.PutValue_String("quarter")
	cell3, _ := cells.Get_String("C1")
	cell3.PutValue_String("sales")
	cell4, _ := cells.Get_String("A2")
	cell4.PutValue_String("West")
	cell5, _ := cells.Get_String("B2")
	cell5.PutValue_String("Q1")
	cell6, _ := cells.Get_String("C2")
	cell6.PutValue_Int(40)
	cell7, _ := cells.Get_String("A3")
	cell7.PutValue_String("East")
	cell8, _ := cells.Get_String("B3")
	cell8.PutValue_String("Q1")
	cell9, _ := cells.Get_String("C3")
	cell9.PutValue_Int(10)
	cell10, _ := cells.Get_String("A4")
	cell10.PutValue_String("West")
	cell11, _ := cells.Get_String("B4")
	cell11.PutValue_String("Q2")
	cell12, _ := cells.Get_String("C4")
	cell12.PutValue_Int(20)
	cell13, _ := cells.Get_String("A5")
	cell13.PutValue_String("East")
	cell14, _ := cells.Get_String("B5")
	cell14.PutValue_String("Q2")
	cell15, _ := cells.Get_String("C5")
	cell15.PutValue_Int(60)
	cell16, _ := cells.Get_String("A6")
	cell16.PutValue_String("North")
	cell17, _ := cells.Get_String("B6")
	cell17.PutValue_String("Q1")
	cell18, _ := cells.Get_String("C6")
	cell18.PutValue_Int(30)
	cell19, _ := cells.Get_String("A7")
	cell19.PutValue_String("North")
	cell20, _ := cells.Get_String("B7")
	cell20.PutValue_String("Q2")
	cell21, _ := cells.Get_String("C7")
	cell21.PutValue_Int(50)
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	regionField, _ := pivotFieldCollection.Get_Int(0)
	regionField.SetShowInOutlineForm(false)
	pivotTable.CalculateData()
	cell22, _ := cells.Get_String("E2")
	cell22stringValue, _ := cell22.GetStringValue()
	fmt.Println("E2:", cell22stringValue)
	// This prints: E2: Row Labels
	cell23, _ := cells.Get_String("F2")
	cell23stringValue, _ := cell23.GetStringValue()
	fmt.Println("F2:", cell23stringValue)
	// This prints: F2: quarter
	cell24, _ := cells.Get_String("G2")
	cell24stringValue, _ := cell24.GetStringValue()
	fmt.Println("G2:", cell24stringValue)
	// This prints: G2: Sum of sales
	cell25, _ := cells.Get_String("E3")
	cell25stringValue, _ := cell25.GetStringValue()
	fmt.Println("E3:", cell25stringValue)
	// This prints: E3: West
	cell26, _ := cells.Get_String("F3")
	cell26stringValue, _ := cell26.GetStringValue()
	fmt.Println("F3:", cell26stringValue)
	// This prints: F3: Q1
	cell27, _ := cells.Get_String("G3")
	cell27stringValue, _ := cell27.GetStringValue()
	fmt.Println("G3:", cell27stringValue)
	// This prints: G3: 40
	cell28, _ := cells.Get_String("F4")
	cell28stringValue, _ := cell28.GetStringValue()
	fmt.Println("F4:", cell28stringValue)
	// This prints: F4: Q2
	cell29, _ := cells.Get_String("G4")
	cell29stringValue, _ := cell29.GetStringValue()
	fmt.Println("G4:", cell29stringValue)
	// This prints: G4: 20
	cell30, _ := cells.Get_String("E5")
	cell30stringValue, _ := cell30.GetStringValue()
	fmt.Println("E5:", cell30stringValue)
	// This prints: E5: West Total
	cell31, _ := cells.Get_String("G5")
	cell31stringValue, _ := cell31.GetStringValue()
	fmt.Println("G5:", cell31stringValue)
	// This prints: G5: 60
	cell32, _ := cells.Get_String("E6")
	cell32stringValue, _ := cell32.GetStringValue()
	fmt.Println("E6:", cell32stringValue)
	// This prints: E6: East
	cell33, _ := cells.Get_String("F6")
	cell33stringValue, _ := cell33.GetStringValue()
	fmt.Println("F6:", cell33stringValue)
	// This prints: F6: Q1
	cell34, _ := cells.Get_String("G6")
	cell34stringValue, _ := cell34.GetStringValue()
	fmt.Println("G6:", cell34stringValue)
	// This prints: G6: 10
	cell35, _ := cells.Get_String("F7")
	cell35stringValue, _ := cell35.GetStringValue()
	fmt.Println("F7:", cell35stringValue)
	// This prints: F7: Q2
	cell36, _ := cells.Get_String("G7")
	cell36stringValue, _ := cell36.GetStringValue()
	fmt.Println("G7:", cell36stringValue)
	// This prints: G7: 60
	cell37, _ := cells.Get_String("E8")
	cell37stringValue, _ := cell37.GetStringValue()
	fmt.Println("E8:", cell37stringValue)
	// This prints: E8: East Total
	cell38, _ := cells.Get_String("G8")
	cell38stringValue, _ := cell38.GetStringValue()
	fmt.Println("G8:", cell38stringValue)
	// This prints: G8: 70
	cell39, _ := cells.Get_String("E9")
	cell39stringValue, _ := cell39.GetStringValue()
	fmt.Println("E9:", cell39stringValue)
	// This prints: E9: North
	cell40, _ := cells.Get_String("F9")
	cell40stringValue, _ := cell40.GetStringValue()
	fmt.Println("F9:", cell40stringValue)
	// This prints: F9: Q1
	cell41, _ := cells.Get_String("G9")
	cell41stringValue, _ := cell41.GetStringValue()
	fmt.Println("G9:", cell41stringValue)
	// This prints: G9: 30
	cell42, _ := cells.Get_String("F10")
	cell42stringValue, _ := cell42.GetStringValue()
	fmt.Println("F10:", cell42stringValue)
	// This prints: F10: Q2
	cell43, _ := cells.Get_String("G10")
	cell43stringValue, _ := cell43.GetStringValue()
	fmt.Println("G10:", cell43stringValue)
	// This prints: G10: 50
	cell44, _ := cells.Get_String("E11")
	cell44stringValue, _ := cell44.GetStringValue()
	fmt.Println("E11:", cell44stringValue)
	// This prints: E11: North Total
	cell45, _ := cells.Get_String("G11")
	cell45stringValue, _ := cell45.GetStringValue()
	fmt.Println("G11:", cell45stringValue)
	// This prints: G11: 80
	cell46, _ := cells.Get_String("E12")
	cell46stringValue, _ := cell46.GetStringValue()
	fmt.Println("E12:", cell46stringValue)
	// This prints: E12: Grand Total
	cell47, _ := cells.Get_String("G12")
	cell47stringValue, _ := cell47.GetStringValue()
	fmt.Println("G12:", cell47stringValue)
	// This prints: G12: 210
	workbook.Save_String("outputPivotFieldTabularLayout.xlsx")
}
```

## **Show the Subtotals Below the Detail Rows**
`PivotField.GetShowSubtotalAtTop()` controls the position of an outer item's subtotal. In the default compact layout `GetShowSubtotalAtTop()` returns `true`, and the subtotal of a region appears on the region's own row at the top of its group. When `SetShowSubtotalAtTop(false)` is called, the region row keeps its label but carries no value, the detail rows follow, and a separate row such as `West Total` closes the group.
1. Create the sample PivotTable from scratch and call `CalculateData()`.
2. Print `regionField.GetShowSubtotalAtTop()` and read `F3` to show the default top-subtotal layout.
3. Call `regionField.SetShowSubtotalAtTop(false)` and call `CalculateData()` again.
4. Read the new layout and save the workbook as `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Reload the saved workbook, obtain `pivotTable.GetRowFields().Get(0)` again, and call `GetShowSubtotalAtTop()` to show that the setting is stored in the PivotTable.
Before the change, the pivot area occupies `E2:F12`:
- `E3` is `West` and `F3` is `60`.
- `E4` is `Q1` and `F4` is `40`.
- `E5` is `Q2` and `F5` is `20`.
- `E6` is `East`.
After the change, the pivot area occupies `E2:F15`:
- `E3` remains `West`, but `F3` is empty.
- `E4` is `Q1` with `40` in `F4`.
- `E5` is `Q2` with `20` in `F5`.
- `E6` is `West Total` with `60` in `F6`.
- The East group occupies rows 7–10 and ends with `East Total` and `70` in row 10.
- The North group occupies rows 11–14 and ends with `North Total` and `80` in row 14.
- `E15` is `Grand Total` and `F15` is `210`.
The separate subtotal rows are at the bottom of every group. The pivot area becomes three rows taller because each of the three regional groups gains a separate subtotal row.

```go
package main

import (
	"fmt"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	workbook, _ := NewWorkbook()
	worksheetCollection, _ := workbook.GetWorksheets()
	worksheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell2, _ := cells.Get_String("B1")
	cell2.PutValue_String("quarter")
	cell3, _ := cells.Get_String("C1")
	cell3.PutValue_String("sales")
	cell4, _ := cells.Get_String("A2")
	cell4.PutValue_String("West")
	cell5, _ := cells.Get_String("B2")
	cell5.PutValue_String("Q1")
	cell6, _ := cells.Get_String("C2")
	cell6.PutValue_Int(40)
	cell7, _ := cells.Get_String("A3")
	cell7.PutValue_String("East")
	cell8, _ := cells.Get_String("B3")
	cell8.PutValue_String("Q1")
	cell9, _ := cells.Get_String("C3")
	cell9.PutValue_Int(10)
	cell10, _ := cells.Get_String("A4")
	cell10.PutValue_String("West")
	cell11, _ := cells.Get_String("B4")
	cell11.PutValue_String("Q2")
	cell12, _ := cells.Get_String("C4")
	cell12.PutValue_Int(20)
	cell13, _ := cells.Get_String("A5")
	cell13.PutValue_String("East")
	cell14, _ := cells.Get_String("B5")
	cell14.PutValue_String("Q2")
	cell15, _ := cells.Get_String("C5")
	cell15.PutValue_Int(60)
	cell16, _ := cells.Get_String("A6")
	cell16.PutValue_String("North")
	cell17, _ := cells.Get_String("B6")
	cell17.PutValue_String("Q1")
	cell18, _ := cells.Get_String("C6")
	cell18.PutValue_Int(30)
	cell19, _ := cells.Get_String("A7")
	cell19.PutValue_String("North")
	cell20, _ := cells.Get_String("B7")
	cell20.PutValue_String("Q2")
	cell21, _ := cells.Get_String("C7")
	cell21.PutValue_Int(50)
	pivotTableCollection, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	regionField, _ := pivotFieldCollection.Get_Int(0)
	regionFieldshowSubtotalAtTop, _ := regionField.GetShowSubtotalAtTop()
	value := "False"
	if regionFieldshowSubtotalAtTop {
		value = "True"
	}
	fmt.Println("ShowSubtotalAtTop:", value)
	// This prints: ShowSubtotalAtTop: True
	cells2, _ := worksheet.GetCells()
	cell22, _ := cells2.Get_String("E3")
	cell22stringValue, _ := cell22.GetStringValue()
	fmt.Println("E3:", cell22stringValue)
	// This prints: E3: West
	cells3, _ := worksheet.GetCells()
	cell23, _ := cells3.Get_String("F3")
	cell23stringValue, _ := cell23.GetStringValue()
	fmt.Println("F3:", cell23stringValue)
	// This prints: F3: 60
	cells4, _ := worksheet.GetCells()
	cell24, _ := cells4.Get_String("E4")
	cell24stringValue, _ := cell24.GetStringValue()
	fmt.Println("E4:", cell24stringValue)
	// This prints: E4: Q1
	cells5, _ := worksheet.GetCells()
	cell25, _ := cells5.Get_String("F4")
	cell25stringValue, _ := cell25.GetStringValue()
	fmt.Println("F4:", cell25stringValue)
	// This prints: F4: 40
	cells6, _ := worksheet.GetCells()
	cell26, _ := cells6.Get_String("E5")
	cell26stringValue, _ := cell26.GetStringValue()
	fmt.Println("E5:", cell26stringValue)
	// This prints: E5: Q2
	cells7, _ := worksheet.GetCells()
	cell27, _ := cells7.Get_String("F5")
	cell27stringValue, _ := cell27.GetStringValue()
	fmt.Println("F5:", cell27stringValue)
	// This prints: F5: 20
	cells8, _ := worksheet.GetCells()
	cell28, _ := cells8.Get_String("E6")
	cell28stringValue, _ := cell28.GetStringValue()
	fmt.Println("E6:", cell28stringValue)
	// This prints: E6: East
	regionField.SetShowSubtotalAtTop(false)
	pivotTable.CalculateData()
	regionFieldshowSubtotalAtTop2, _ := regionField.GetShowSubtotalAtTop()
	value2 := "False"
	if regionFieldshowSubtotalAtTop2 {
		value2 = "True"
	}
	fmt.Println("ShowSubtotalAtTop:", value2)
	// This prints: ShowSubtotalAtTop: False
	cells9, _ := worksheet.GetCells()
	cell29, _ := cells9.Get_String("E3")
	cell29stringValue, _ := cell29.GetStringValue()
	fmt.Println("E3:", cell29stringValue)
	// This prints: E3: West
	cells10, _ := worksheet.GetCells()
	cell30, _ := cells10.Get_String("F3")
	f3, _ := cell30.GetStringValue()
	value3 := "False"
	if f3 == "" {
		value3 = "True"
	}
	fmt.Println("F3 is empty:", value3)
	// This prints: F3 is empty: True
	cells11, _ := worksheet.GetCells()
	cell31, _ := cells11.Get_String("E4")
	cell31stringValue, _ := cell31.GetStringValue()
	fmt.Println("E4:", cell31stringValue)
	// This prints: E4: Q1
	cells12, _ := worksheet.GetCells()
	cell32, _ := cells12.Get_String("F4")
	cell32stringValue, _ := cell32.GetStringValue()
	fmt.Println("F4:", cell32stringValue)
	// This prints: F4: 40
	cells13, _ := worksheet.GetCells()
	cell33, _ := cells13.Get_String("E5")
	cell33stringValue, _ := cell33.GetStringValue()
	fmt.Println("E5:", cell33stringValue)
	// This prints: E5: Q2
	cells14, _ := worksheet.GetCells()
	cell34, _ := cells14.Get_String("F5")
	cell34stringValue, _ := cell34.GetStringValue()
	fmt.Println("F5:", cell34stringValue)
	// This prints: F5: 20
	cells15, _ := worksheet.GetCells()
	cell35, _ := cells15.Get_String("E6")
	cell35stringValue, _ := cell35.GetStringValue()
	fmt.Println("E6:", cell35stringValue)
	// This prints: E6: West Total
	cells16, _ := worksheet.GetCells()
	cell36, _ := cells16.Get_String("F6")
	cell36stringValue, _ := cell36.GetStringValue()
	fmt.Println("F6:", cell36stringValue)
	// This prints: F6: 60
	cells17, _ := worksheet.GetCells()
	cell37, _ := cells17.Get_String("E7")
	cell37stringValue, _ := cell37.GetStringValue()
	fmt.Println("E7:", cell37stringValue)
	// This prints: E7: East
	cells18, _ := worksheet.GetCells()
	cell38, _ := cells18.Get_String("F7")
	f7, _ := cell38.GetStringValue()
	value4 := "False"
	if f7 == "" {
		value4 = "True"
	}
	fmt.Println("F7 is empty:", value4)
	// This prints: F7 is empty: True
	cells19, _ := worksheet.GetCells()
	cell39, _ := cells19.Get_String("E8")
	cell39stringValue, _ := cell39.GetStringValue()
	fmt.Println("E8:", cell39stringValue)
	// This prints: E8: Q1
	cells20, _ := worksheet.GetCells()
	cell40, _ := cells20.Get_String("F8")
	cell40stringValue, _ := cell40.GetStringValue()
	fmt.Println("F8:", cell40stringValue)
	// This prints: F8: 10
	cells21, _ := worksheet.GetCells()
	cell41, _ := cells21.Get_String("E9")
	cell41stringValue, _ := cell41.GetStringValue()
	fmt.Println("E9:", cell41stringValue)
	// This prints: E9: Q2
	cells22, _ := worksheet.GetCells()
	cell42, _ := cells22.Get_String("F9")
	cell42stringValue, _ := cell42.GetStringValue()
	fmt.Println("F9:", cell42stringValue)
	// This prints: F9: 60
	cells23, _ := worksheet.GetCells()
	cell43, _ := cells23.Get_String("E10")
	cell43stringValue, _ := cell43.GetStringValue()
	fmt.Println("E10:", cell43stringValue)
	// This prints: E10: East Total
	cells24, _ := worksheet.GetCells()
	cell44, _ := cells24.Get_String("F10")
	cell44stringValue, _ := cell44.GetStringValue()
	fmt.Println("F10:", cell44stringValue)
	// This prints: F10: 70
	cells25, _ := worksheet.GetCells()
	cell45, _ := cells25.Get_String("E11")
	cell45stringValue, _ := cell45.GetStringValue()
	fmt.Println("E11:", cell45stringValue)
	// This prints: E11: North
	cells26, _ := worksheet.GetCells()
	cell46, _ := cells26.Get_String("F11")
	f11, _ := cell46.GetStringValue()
	value5 := "False"
	if f11 == "" {
		value5 = "True"
	}
	fmt.Println("F11 is empty:", value5)
	// This prints: F11 is empty: True
	cells27, _ := worksheet.GetCells()
	cell47, _ := cells27.Get_String("E12")
	cell47stringValue, _ := cell47.GetStringValue()
	fmt.Println("E12:", cell47stringValue)
	// This prints: E12: Q1
	cells28, _ := worksheet.GetCells()
	cell48, _ := cells28.Get_String("F12")
	cell48stringValue, _ := cell48.GetStringValue()
	fmt.Println("F12:", cell48stringValue)
	// This prints: F12: 30
	cells29, _ := worksheet.GetCells()
	cell49, _ := cells29.Get_String("E13")
	cell49stringValue, _ := cell49.GetStringValue()
	fmt.Println("E13:", cell49stringValue)
	// This prints: E13: Q2
	cells30, _ := worksheet.GetCells()
	cell50, _ := cells30.Get_String("F13")
	cell50stringValue, _ := cell50.GetStringValue()
	fmt.Println("F13:", cell50stringValue)
	// This prints: F13: 50
	cells31, _ := worksheet.GetCells()
	cell51, _ := cells31.Get_String("E14")
	cell51stringValue, _ := cell51.GetStringValue()
	fmt.Println("E14:", cell51stringValue)
	// This prints: E14: North Total
	cells32, _ := worksheet.GetCells()
	cell52, _ := cells32.Get_String("F14")
	cell52stringValue, _ := cell52.GetStringValue()
	fmt.Println("F14:", cell52stringValue)
	// This prints: F14: 80
	cells33, _ := worksheet.GetCells()
	cell53, _ := cells33.Get_String("E15")
	cell53stringValue, _ := cell53.GetStringValue()
	fmt.Println("E15:", cell53stringValue)
	// This prints: E15: Grand Total
	cells34, _ := worksheet.GetCells()
	cell54, _ := cells34.Get_String("F15")
	cell54stringValue, _ := cell54.GetStringValue()
	fmt.Println("F15:", cell54stringValue)
	// This prints: F15: 210
	workbook.Save_String("outputPivotFieldSubtotalsAtBottom.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputPivotFieldSubtotalsAtBottom.xlsx")
	worksheetCollection2, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := worksheetCollection2.Get_Int(0)
	pivotTableCollection2, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := pivotTableCollection2.Get_Int(0)
	pivotFieldCollection2, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := pivotFieldCollection2.Get_Int(0)
	reloadedRegionFieldshowSubtotalAtTop, _ := reloadedRegionField.GetShowSubtotalAtTop()
	value6 := "False"
	if reloadedRegionFieldshowSubtotalAtTop {
		value6 = "True"
	}
	fmt.Println("ShowSubtotalAtTop after reload:", value6)
	// This prints: ShowSubtotalAtTop after reload: False
}
```

## **Related Articles**
- [Auto Sort Pivot Field](/cells/go-cpp/auto-sort-pivot-field/)
- [Manual Sort Pivot Field](/cells/go-cpp/manual-sort-pivot-field/)
- [Expand and Collapse Pivot Field Items](/cells/go-cpp/expand-and-collapse-pivot-field-items/)
- [Group Pivot Fields in the Pivot Table](/cells/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/go-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="go" >}}