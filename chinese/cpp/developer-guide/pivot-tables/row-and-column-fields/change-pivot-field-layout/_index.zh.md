---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何使用大纲形式、紧凑形式、表格形式和可配置的数据透视表小计，在 Aspose.Cells for C++ 中更改嵌套 PivotTable 的行字段布局。
keywords: Aspose.Cells, C++, 数据透视表, 数据透视表字段, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当两个或多个字段放在 PivotTable 的行区域中时，例如将 `region` 置于 `quarter` 之上，内层字段的项目会嵌套在外层字段的项目之下。本页显示的默认值和呈现结果已针对 Aspose.Cells for C++ 26.11 进行核对。
Aspose.Cells 通过外层 `PivotField` 的三个可读写的 `bool` 设置控制这种嵌套关系。这些设置对应 Excel“字段设置”对话框 **布局和打印** 选项卡中的以下选项：
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`：**以大纲形式显示项目标签**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`：**在同一列中显示下一字段的标签（紧凑形式）**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`：**在组的顶部显示小计**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - getter 返回当前的 `bool` 值。
  - 在新建的 PivotTable 中，其默认值为 `true`。
  - 调用 `SetShowInOutlineForm(false)` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项目与外层标签共用一行，后续明细行不会重复显示外层标签，并且每个组均以单独的小计行结束，例如 `West Total`。
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - getter 返回当前的 `bool` 值。
  - 在新建的 PivotTable 中，其默认值为 `true`。
  - 当 `GetShowInCompactForm()` 返回 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列中。
  - 调用 `SetShowInCompactForm(false)` 后，嵌套字段将拥有独立的列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的一种子模式。因此，只有当 `GetShowInOutlineForm()` 返回 `true` 时，`GetShowInCompactForm()` 才会影响呈现效果。
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - getter 返回当前的 `bool` 值。
  - 在新建的 PivotTable 中，其默认值为 `true`。
  - 当 `GetShowSubtotalAtTop()` 返回 `true` 时，外层项目的小计会显示在该组顶部，即显示在该外层项目所在的行上。
  - 调用 `SetShowSubtotalAtTop(false)` 会将小计置于该组明细行之后的单独一行中；该行的标签由项目名称后接 `Total` 构成，例如 `West Total`。

{{% alert color="primary" %}}
这三个设置会相互影响。`GetShowInCompactForm()` 仅在 `GetShowInOutlineForm()` 返回 `true` 时影响呈现效果；由 `SetShowInOutlineForm(false)` 生成的表格布局无论 `GetShowSubtotalAtTop()` 返回何值，均会在各组下方显示小计行。
{{% /alert %}}

将这些设置应用于外层行字段，即其项目包含嵌套字段的字段。更改设置后，调用 `PivotTable.CalculateData()`，以使呈现的 PivotTable 区域反映新布局。这些设置值存储在 PivotTable 定义中，并在保存和重新加载工作簿后得以保留。
Aspose.Cells 还提供以下无需参数的整表快捷方法：
- `PivotTable.ShowInCompactForm()` 会对每个行字段调用 `SetShowInOutlineForm(true)` 和 `SetShowInCompactForm(true)`。
- `PivotTable.ShowInOutlineForm()` 会对每个行字段调用 `SetShowInOutlineForm(true)` 和 `SetShowInCompactForm(false)`。
- `PivotTable.ShowInTabularForm()` 会对每个行字段调用两个设置方法，并向二者传入 `false`。
`ShowInTabularForm()` 是 `PivotTable` 的方法。若仅针对单个字段，请在该字段上调用 `SetShowInOutlineForm(false)` 以使用表格布局。

## **可能的用法场景**
- **减少水平宽度：** 在大纲形式下，包含多个嵌套行字段的报表会横向变宽，因为每个字段各占一列。紧凑形式使行标签保留在同一列中，从而节省水平空间。
- **生成表格列表：** 有些读者更倾向于以下形式的列表：每个组以并排显示的外层标签和第一个内层项目开始，随后列出其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成此结果。
- **创建会计风格报表：** 会计报表可能要求每个小计都紧随其所在组的明细行之后。调用 `SetShowSubtotalAtTop(false)` 会将每个小计移至组底部。

## **在单独的列中显示嵌套标签**
`PivotField.GetShowInCompactForm()` 控制嵌套字段的标签是否与外层字段的标签共用同一列。使用 Aspose.Cells 创建的 PivotTable 默认采用紧凑形式。
1. 创建示例工作簿和 PivotTable。
2. 将 `region` 和 `quarter` 依次添加到行区域中，将 `sales` 添加到数据区域，然后调用 `CalculateData()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 对 `pivotTable.GetRowFields().Get(0)` 调用 `SetShowInCompactForm(false)`，然后再次调用 `CalculateData()`。
5. 读取大纲布局，并将工作簿保存为 `outputPivotFieldOutlineForm.xlsx`。
更改前的布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- 季度标签与区域标签共用 E 列，而值位于 F 列。
- 呈现的数据透视表区域占用 `E2:F12`。
调用 `SetShowInCompactForm(false)` 后，嵌套标签将移至独立的列，同时仍启用大纲布局。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现位于 F 列，而值位于 G 列。
- 呈现的数据透视表区域扩展至 `E2:G12`。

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

## **关闭大纲布局**
`PivotField.GetShowInOutlineForm()` 控制字段是否使用大纲布局。调用 `SetShowInOutlineForm(false)` 会关闭该布局并生成表格布局：
- 第一个嵌套项目与外层标签共用一行。
- 该组后续明细行不重复显示外层标签。
- 每个组均以单独的小计行结束。
- 当 `GetShowInOutlineForm()` 返回 `false` 时，`GetShowInCompactForm()` 不起作用，因此示例保留其默认值。
1. 从头创建同一示例 PivotTable。
2. 对 `pivotTable.GetRowFields().Get(0)` 调用 `SetShowInOutlineForm(false)`，然后调用 `CalculateData()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿保存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占用 `E2:G12`。其表头分别为 `E2` 中的 `Row Labels`、`F2` 中的 `quarter` 以及 `G2` 中的 `Sum of sales`。
`West` 组占用第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行不含区域标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
`East` 组占用第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
`North` 组占用第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `GetShowSubtotalAtTop()` 返回何值，各组下方均会显示单独的小计行。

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

## **在明细行下方显示小计**
`PivotField.GetShowSubtotalAtTop()` 控制外层项目小计的位置。在默认紧凑布局中，`GetShowSubtotalAtTop()` 返回 `true`，区域的小计会显示在该组顶部，即显示在区域自身所在的行上。调用 `SetShowSubtotalAtTop(false)` 后，区域行保留标签但不包含值，随后是明细行，最后由单独一行（例如 `West Total`）结束该组。
1. 从头创建示例 PivotTable 并调用 `CalculateData()`。
2. 输出 `regionField.GetShowSubtotalAtTop()` 并读取 `F3`，以显示默认的顶部小计布局。
3. 调用 `regionField.SetShowSubtotalAtTop(false)`，然后再次调用 `CalculateData()`。
4. 读取新布局，并将工作簿保存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载已保存的工作簿，再次获取 `pivotTable.GetRowFields().Get(0)`，并调用 `GetShowSubtotalAtTop()`，以说明该设置存储在 PivotTable 中。
更改前，数据透视表区域占用 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `East`。
更改后，数据透视表区域占用 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `West Total`，`F6` 为 `60`。
- `East` 组占用第 7–10 行，并在第 10 行以 `East Total` 和 `70` 结束。
- `North` 组占用第 11–14 行，并在第 14 行以 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
每个组的底部都有单独的小计行。由于三个区域组各新增一行单独的小计行，数据透视表区域的高度增加了三行。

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

## **相关文章**
- [自动排序数据透视表字段](/cells/zh/cpp/auto-sort-pivot-field/)
- [手动排序数据透视表字段](/cells/zh/cpp/manual-sort-pivot-field/)
- [展开和折叠数据透视表字段项](/cells/zh/cpp/expand-and-collapse-pivot-field-items/)
- [在数据透视表中对字段进行分组](/cells/zh/cpp/group-pivot-fields-in-the-pivot-table/)
- [对数据透视表字段项进行离散分组](/cells/zh/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}