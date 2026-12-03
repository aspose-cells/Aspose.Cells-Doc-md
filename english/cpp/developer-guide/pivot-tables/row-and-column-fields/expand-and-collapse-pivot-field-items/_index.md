---
title: Expand and Collapse Pivot Field Items
linktitle: Expand and Collapse
description: Learn how to expand or collapse pivot field items in an Excel pivot table, manage details for an entire pivot field, and control the expand/collapse drill buttons with Aspose.Cells for C++.
keywords: Aspose.Cells, C++, pivot table, expand, collapse, PivotItem, PivotField, ShowDrill, IsDetailHidden, Excel pivot table
type: docs
weight: 100
url: /cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
A PivotTable with multiple fields in the row area displays an outline. In an outline that contains an outer `category` field and an inner `product` field, each category item contains the corresponding product items beneath it.
Aspose.Cells provides three separate controls for managing this outline:
- `PivotItem.GetIsDetailHidden()` and `PivotItem.SetIsDetailHidden(bool)` control the expanded or collapsed state of an individual pivot item.
- `PivotField.ShowAllDetails()` and `PivotField.HideAllDetails()` control the details of every item in a field.
- `PivotTable.GetShowDrill()` and `PivotTable.SetShowDrill(bool)` control whether the expand and collapse `+` and `-` buttons appear in the row-label area.
Item state and button visibility are separate concerns. Calling `SetShowDrill(false)` hides the drill buttons but does not expand or collapse any pivot items.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` and `PivotField.HideAllDetails()` are parameterless methods and must be called on the intended `PivotField` instance.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that contains two or more fields in the row area, such as `category` and `product`, displays each outer category item with its inner product items underneath it.
- Large outlines can become difficult to scan. Collapsing selected items produces a summary-first report while allowing users to expand the relevant items when needed.
- Aspose.Cells supports item-level control through `PivotItem.SetIsDetailHidden(bool)`, field-wide control through `PivotField.ShowAllDetails()` and `PivotField.HideAllDetails()`, and drill-button visibility through `PivotTable.SetShowDrill(bool)`.

## **Expand or Collapse a Single Pivot Item**
`PivotItem.GetIsDetailHidden()` returns the expanded or collapsed state of an item, and `PivotItem.SetIsDetailHidden(bool)` changes it. Set the value to `true` to collapse an item and hide the rows contributed by the inner row field. Set it to `false` to expand the item and show those rows again.
The sample outline uses `category` as the outer row field and `product` as the inner row field. Retrieve the `fruit` item through the `PivotItemCollection` returned by `PivotField.GetPivotItems()`, for example `field.GetPivotItems().Get("fruit")`.
Use the following sequence to control an individual item:
1. Create the sample PivotTable with `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` and use the returned `PivotTable` directly.
2. Add `category` to the row area first and `product` to the row area second. Add `amount` to the data area.
3. Obtain the `category` `PivotField` from the PivotTable’s row-field collection with `pivotTable.GetRowFields().Get("category")`.
4. Call `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` to collapse only the `fruit` item.
5. Call `pivotTable.CalculateData()` to refresh the rendered PivotTable layout.
6. Read `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` again and verify that its value is `true`.
7. Save the workbook as `outputExpandCollapsePivotItem.xlsx`.
To expand the same item later, call `SetIsDetailHidden(false)` and call `pivotTable.CalculateData()` again.
The expected layout before collapsing `fruit` is:
- `fruit` has a subtotal of `105` and displays `apple` with `50`, `banana` with `30`, and `cherry` with `25`.
- `vegetable` has a subtotal of `60` and displays `carrot` with `20` and `potato` with `40`.
- `Grand Total` is `165`.
After collapsing only `fruit`:
- The `fruit` child rows are hidden, and the `fruit` row shows `105`.
- `vegetable` remains expanded and shows `60`, with `carrot` showing `20` and `potato` showing `40`.
- `Grand Total` remains `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Expand or Collapse an Entire Pivot Field**
`PivotField.HideAllDetails()` collapses all items in the selected field, while `PivotField.ShowAllDetails()` expands all previously collapsed items in that field. Both methods take no arguments.
Apply the operation to the outer `category` field so that the inner `product` details beneath each category are affected. Call `pivotTable.CalculateData()` after each operation to refresh the rendered layout.
Use the following sequence to control an entire field:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Obtain the `category` `PivotField` from the row-field collection with `pivotTable.GetRowFields().Get("category")`.
3. Call `categoryField.HideAllDetails()` with no arguments.
4. Call `pivotTable.CalculateData()`.
5. Confirm that only `fruit` with `105`, `vegetable` with `60`, and `Grand Total` with `165` remain.
6. Call `categoryField.ShowAllDetails()` with no arguments.
7. Call `pivotTable.CalculateData()` again.
8. Confirm that the complete outline is restored.
9. Save the workbook as `outputExpandCollapsePivotField.xlsx`.
The restored outline contains `fruit` with `105`, `apple` with `50`, `banana` with `30`, `cherry` with `25`, `vegetable` with `60`, `carrot` with `20`, `potato` with `40`, and `Grand Total` with `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Show or Hide the Expand/Collapse Buttons**
`PivotTable.GetShowDrill()` and `PivotTable.SetShowDrill(bool)` provide access to a `bool` property with a default value of `true`. It corresponds to Excel’s **Show expand/collapse buttons** option in PivotTable Options.
Call `SetShowDrill(false)` to hide the `+` and `-` drill buttons next to row labels. The property is stored in the PivotTable definition as the `showDrill` attribute and survives saving and reloading the workbook.
`ShowDrill` only controls button visibility. It does not change which pivot items are expanded or collapsed. Do not confuse it with `EnableDrilldown`, which is accessed through `PivotTable.GetEnableDrilldown()` and `PivotTable.SetEnableDrilldown(bool)` and controls double-click drill-through to the source rows rather than the display of outline expansion controls.
Use the following sequence to hide the buttons and verify that the setting is persisted:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Confirm that the new PivotTable’s `GetShowDrill()` value is `true`.
3. Call `pivotTable.SetShowDrill(false)` without changing `EnableDrilldown`.
4. Call `pivotTable.CalculateData()` to refresh the PivotTable layout.
5. Save the workbook as `outputShowDrillButtons.xlsx`.
6. Reopen the saved workbook, inspect the first PivotTable on its first worksheet, and verify that `GetShowDrill()` remains `false`.
The `+` and `-` buttons no longer appear next to the row labels. The pivot items retain their existing expansion state. Because the sample does not explicitly collapse any items, its default expanded outline remains expanded.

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
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/cpp/discrete-group-pivot-fields/)
- [Top 10 Show or Filter in Pivot Table](/cells/cpp/top-10-show-or-filter-in-pivot-table/)
- [Refresh Pivot Table](/cells/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}