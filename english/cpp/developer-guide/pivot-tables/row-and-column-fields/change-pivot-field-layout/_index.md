---
title: Change Pivot Field Layout
linktitle: Change Layout
description: Learn how to change nested PivotTable row field layouts in Aspose.Cells for C++ using outline form, compact form, tabular form, and configurable pivot table subtotals.
keywords: Aspose.Cells, C++, pivot table, pivot field, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, outline form, compact form, tabular form, subtotals
type: docs
weight: 130
url: /cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
When two or more fields are placed in the row area of a PivotTable, such as `region` over `quarter`, the items of the inner field are nested under the items of the outer field. The defaults and rendered results shown on this page were checked against Aspose.Cells for C++ 26.11.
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

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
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

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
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

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Related Articles**
- [Auto Sort Pivot Field](/cells/cpp/auto-sort-pivot-field/)
- [Manual Sort Pivot Field](/cells/cpp/manual-sort-pivot-field/)
- [Expand and Collapse Pivot Field Items](/cells/cpp/expand-and-collapse-pivot-field-items/)
- [Group Pivot Fields in the Pivot Table](/cells/cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}