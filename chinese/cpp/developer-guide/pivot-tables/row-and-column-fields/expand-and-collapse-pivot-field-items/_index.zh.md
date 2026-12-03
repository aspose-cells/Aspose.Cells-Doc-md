---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for C++ 展开或折叠 Excel 数据透视表中的数据透视字段项、如何管理整个数据透视表字段的明细，以及如何控制展开/折叠按钮。
keywords: Aspose.Cells, C++, 数据透视表, 展开, 折叠, PivotItem, PivotField, ShowDrill, IsDetailHidden, Excel 数据透视表
type: docs
weight: 100
url: /zh/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
行区域中包含多个字段的数据透视表会显示大纲。在包含外层 `category` 字段和内层 `product` 字段的大纲中，每个类别项下方都包含相应的产品项。
Aspose.Cells 提供了三个独立的控件来管理此大纲：
- `PivotItem.GetIsDetailHidden()` 和 `PivotItem.SetIsDetailHidden(bool)` 控制单个数据透视表项的展开或折叠状态。
- `PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 控制字段中所有项的明细。
- `PivotTable.GetShowDrill()` 和 `PivotTable.SetShowDrill(bool)` 控制行标签区域中是否显示展开和折叠 `+` 与 `-` 按钮。
项状态和按钮可见性彼此独立。调用 `SetShowDrill(false)` 会隐藏展开/折叠按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 都是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 行区域中包含两个或更多字段的数据透视表（例如 `category` 和 `product`）会显示每个外层类别项，并在其下方显示相应的内层产品项。
- 大型大纲可能难以浏览。折叠选定的项可生成以汇总信息为主的报告，同时允许用户按需展开相关项。
- Aspose.Cells 支持通过 `PivotItem.SetIsDetailHidden(bool)` 进行项级控制，通过 `PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 进行字段级控制，以及通过 `PivotTable.SetShowDrill(bool)` 控制展开/折叠按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.GetIsDetailHidden()` 返回项的展开或折叠状态，`PivotItem.SetIsDetailHidden(bool)` 用于更改该状态。将值设置为 `true` 可折叠某个项，并隐藏由内层行字段生成的行。设置为 `false` 可展开该项，并再次显示这些行。
示例大纲使用 `category` 作为外层行字段，使用 `product` 作为内层行字段。通过 `PivotField.GetPivotItems()` 返回的 `PivotItemCollection` 获取 `fruit` 项，例如 `field.GetPivotItems().Get("fruit")`。
使用以下步骤控制单个项：
1. 使用 `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable` 对象。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 通过 `pivotTable.GetRowFields().Get("category")` 从数据透视表的行字段集合中获取 `category` `PivotField`。
4. 调用 `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.CalculateData()`，以刷新呈现的数据透视表布局。
6. 再次读取 `field.GetPivotItems().Get("fruit").GetIsDetailHidden()`，并确认其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
若要稍后展开同一项，请调用 `SetIsDetailHidden(false)`，然后再次调用 `pivotTable.CalculateData()`。
折叠 `fruit` 之前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple` 的 `50`、`banana` 的 `30` 和 `cherry` 的 `25`。
- `vegetable` 的小计为 `60`，并显示 `carrot` 的 `20` 和 `potato` 的 `40`。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开状态并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 仍为 `165`。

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

## **展开或折叠整个数据透视表字段**
`PivotField.HideAllDetails()` 折叠所选字段中的所有项，而 `PivotField.ShowAllDetails()` 展开该字段中先前已折叠的所有项。这两个方法均无参数。
将此操作应用于外层 `category` 字段，从而影响每个类别下的内层 `product` 明细。每次操作后调用 `pivotTable.CalculateData()`，以刷新呈现的数据透视表布局。
使用以下步骤控制整个字段：
1. 创建同一个示例数据透视表，按顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 通过 `pivotTable.GetRowFields().Get("category")` 从行字段集合中获取 `category` `PivotField`。
3. 调用 `categoryField.HideAllDetails()`，且不传入任何参数。
4. 调用 `pivotTable.CalculateData()`。
5. 确认仅保留 `fruit` 的 `105`、`vegetable` 的 `60` 和 `Grand Total` 的 `165`。
6. 调用 `categoryField.ShowAllDetails()`，且不传入任何参数。
7. 再次调用 `pivotTable.CalculateData()`。
8. 确认完整的大纲已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲包含 `fruit` 的 `105`、`apple` 的 `50`、`banana` 的 `30`、`cherry` 的 `25`、`vegetable` 的 `60`、`carrot` 的 `20`、`potato` 的 `40` 和 `Grand Total` 的 `165`。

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

## **显示或隐藏展开/折叠按钮**
`PivotTable.GetShowDrill()` 和 `PivotTable.SetShowDrill(bool)` 用于获取和设置一个默认值为 `true` 的 `bool` 属性。它对应于 Excel 数据透视表选项中的 **“显示展开/折叠按钮”** 选项。
调用 `SetShowDrill(false)` 可隐藏行标签旁的 `+` 和 `-` 展开/折叠按钮。该设置作为 `showDrill` 属性存储在数据透视表定义中，并且在保存并重新加载工作簿后仍会保留。
`ShowDrill` 仅控制按钮的可见性。它不会更改哪些数据透视表项处于展开或折叠状态。不要将其与 `EnableDrilldown` 混淆；后者通过 `PivotTable.GetEnableDrilldown()` 和 `PivotTable.SetEnableDrilldown(bool)` 访问，用于控制双击后钻取到源行的行为，而非大纲展开控件的显示。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建同一个示例数据透视表，按顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 确认新数据透视表的 `GetShowDrill()` 值为 `true`。
3. 调用 `pivotTable.SetShowDrill(false)`，不更改 `EnableDrilldown`。
4. 调用 `pivotTable.CalculateData()`，以刷新数据透视表布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开已保存的工作簿，检查第一个工作表中的第一个数据透视表，并确认 `GetShowDrill()` 仍为 `false`。
`+` 和 `-` 按钮不再显示在行标签旁。数据透视表项保持现有的展开或折叠状态。由于示例未显式折叠任何项，因此其默认展开的大纲会保持展开状态。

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

## **相关文章**
- [对数据透视表字段进行分组](/cells/zh/cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/cpp/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/cpp/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}