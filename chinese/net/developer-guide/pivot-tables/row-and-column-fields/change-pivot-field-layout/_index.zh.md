---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何使用大纲形式、紧凑形式、表格形式和可配置的数据透视表小计，在 Aspose.Cells for .NET 中更改嵌套的 PivotTable 行字段布局。
keywords: Aspose.Cells, .NET, 数据透视表, 数据透视字段, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当两个或多个字段放在 PivotTable 的行区域中时，例如将 `region` 放在 `quarter` 上方，内层字段的项目会嵌套在外层字段的项目之下。本页所示的默认值和呈现结果均已在 Aspose.Cells for .NET 26.11 中进行了核对。
Aspose.Cells 通过外层 `PivotField` 的三个可读写 `bool` 属性控制这种嵌套关系。这些属性对应于 Excel“字段设置”对话框中的 **布局和打印** 选项卡下的以下选项：
- `ShowInOutlineForm`: **以大纲形式显示项目标签**
- `ShowInCompactForm`: **在同一列中显示下一字段的标签（紧凑形式）**
- `ShowSubtotalAtTop`: **在组顶部显示小计**
- **`PivotField.ShowInOutlineForm`**
  - 这是一个可读写的 `bool` 属性。
  - 在新建的 PivotTable 中，其默认值为 `true`。
  - 将其设置为 `false` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项目与外层标签共用一行，后续明细行不再重复显示外层标签，每个组均以单独的小计行结束，例如 `West Total`。
- **`PivotField.ShowInCompactForm`**
  - 这是一个可读写的 `bool` 属性。
  - 在新建的 PivotTable 中，其默认值为 `true`。
  - 当该属性为 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列。
  - 将其设置为 `false` 会为嵌套字段分配单独的列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的一种子模式。因此，只有在 `ShowInOutlineForm` 保持为 `true` 时，`ShowInCompactForm` 才会影响呈现效果。
- **`PivotField.ShowSubtotalAtTop`**
  - 这是一个可读写的 `bool` 属性。
  - 在新建的 PivotTable 中，其默认值为 `true`。
  - 当该属性为 `true` 时，外层项目的小计显示在该项目自身所在的行，即该组顶部。
  - 将其设置为 `false` 会将小计置于组的明细行之后的单独一行中，该行的标签为项目名称加上单词 `Total`，例如 `West Total`。

{{% alert color="primary" %}}
这三个属性会相互影响。仅当 `ShowInOutlineForm` 为 `true` 时，`ShowInCompactForm` 才会影响呈现效果；无论 `ShowSubtotalAtTop` 取何值，由 `ShowInOutlineForm = false` 生成的表格布局都会将小计行显示在各组下方。
{{% /alert %}}

将这些属性应用于外层行字段，即项目下包含嵌套字段的那个字段。更改属性后，调用 `PivotTable.CalculateData()`，使呈现的 PivotTable 区域反映新的布局。属性值存储在 PivotTable 定义中，保存并重新加载工作簿后仍会保留。
Aspose.Cells 还提供以下无参数的、作用于整个数据透视表的快捷方法：
- `PivotTable.ShowInCompactForm()` 将每个行字段的 `ShowInOutlineForm` 和 `ShowInCompactForm` 都设置为 `true`。
- `PivotTable.ShowInOutlineForm()` 将每个行字段的 `ShowInOutlineForm` 设置为 `true`，并将 `ShowInCompactForm` 设置为 `false`。
- `PivotTable.ShowInTabularForm()` 将每个行字段的 `ShowInOutlineForm` 和 `ShowInCompactForm` 都设置为 `false`。
`ShowInTabularForm()` 是 `PivotTable` 的方法。对于单个字段，将该字段的 `ShowInOutlineForm` 属性设置为 `false` 即可切换到表格布局。

## **可能的使用场景**
- **减少水平宽度：** 在大纲形式下，包含多个嵌套行字段的报表会变宽，因为每个字段占用一列。紧凑形式将行标签保留在同一列中，从而节省水平空间。
- **生成表格形式的列表：** 某些读者更喜欢以下形式的列表：每个组以并排显示的外层标签和第一个内层项目开始，随后列出其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成这种列表。
- **创建会计样式报表：** 会计报表可能要求每个小计位于其组的明细行之后。将 `ShowSubtotalAtTop` 设置为 `false` 会将每个小计移至组底部。

## **在单独的列中显示嵌套标签**
`PivotField.ShowInCompactForm` 控制嵌套字段的标签是否与外层字段共用同一列。使用 Aspose.Cells 创建的 PivotTable 初始处于紧凑形式。
1. 创建示例工作簿和 PivotTable。
2. 将 `region` 和 `quarter` 依次添加到行区域，将 `sales` 添加到数据区域，然后调用 `CalculateData()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 将 `pivotTable.RowFields[0]` 的 `ShowInCompactForm` 设置为 `false`，然后再次调用 `CalculateData()`。
5. 读取大纲布局，并将工作簿保存为 `outputPivotFieldOutlineForm.xlsx`。
更改前，布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- quarter 标签与 region 标签共用 E 列，而值位于 F 列。
- 呈现的数据透视区域占用 `E2:F12`。
将 `ShowInCompactForm` 设置为 `false` 后，嵌套标签会移至单独的列，同时仍保持启用大纲布局。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现在位于 F 列，而值位于 G 列。
- 呈现的数据透视区域扩展为 `E2:G12`。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **关闭大纲布局**
`PivotField.ShowInOutlineForm` 控制字段是否采用大纲布局。将其设置为 `false` 会关闭该布局并生成表格形式的布局：
- 第一个嵌套项目与外层标签共用一行。
- 外层标签不会在该组后续的明细行中重复显示。
- 每个组均以单独的小计行结束。
- 当 `ShowInOutlineForm` 为 `false` 时，`ShowInCompactForm` 不起作用，因此示例保留其默认值。
1. 从头创建相同的示例 PivotTable。
2. 将 `pivotTable.RowFields[0]` 的 `ShowInOutlineForm` 设置为 `false`，然后调用 `CalculateData()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿保存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占用 `E2:G12`。表头分别为 `E2` 中的 `Row Labels`、`F2` 中的 `quarter` 和 `G2` 中的 `Sum of sales`。
West 组占据第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行中没有 region 标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
East 组占据第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
North 组占据第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `ShowSubtotalAtTop` 的值如何，各组下方都会显示单独的小计行。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **在明细行下方显示小计**
`PivotField.ShowSubtotalAtTop` 控制外层项目小计的位置。在默认紧凑布局中，该属性为 `true`，region 项目的小计显示在 region 自身所在的行，即组的顶部。当该属性为 `false` 时，region 所在行仍保留标签但不包含值，随后是明细行，最后由单独的一行（如 `West Total`）结束该组。
1. 从头创建示例 PivotTable 并调用 `CalculateData()`。
2. 输出 `regionField.ShowSubtotalAtTop` 并读取 `F3`，以显示默认的顶部小计布局。
3. 将 `regionField.ShowSubtotalAtTop` 设置为 `false`，然后再次调用 `CalculateData()`。
4. 读取新布局，并将工作簿保存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载已保存的工作簿，再次获取 `RowFields[0]`，并读取 `ShowSubtotalAtTop`，以显示该设置存储在 PivotTable 中。
更改前，数据透视区域占用 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `East`。
更改后，数据透视区域占用 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，`F4` 中为 `40`。
- `E5` 为 `Q2`，`F5` 中为 `20`。
- `E6` 为 `West Total`，`F6` 中为 `60`。
- East 组占据第 7–10 行，并以第 10 行中的 `East Total` 和 `70` 结束。
- North 组占据第 11–14 行，并以第 14 行中的 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
单独的小计行位于每个组的底部。由于三个 region 分组各自增加了一行单独的小计行，数据透视区域的高度增加三行。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **相关文章**
- [自动排序数据透视字段](/cells/zh/net/auto-sort-pivot-field/)
- [手动排序数据透视字段](/cells/zh/net/manual-sort-pivot-field/)
- [展开和折叠数据透视字段项目](/cells/zh/net/expand-and-collapse-pivot-field-items/)
- [在数据透视表中对数据透视字段进行分组](/cells/zh/net/group-pivot-fields-in-the-pivot-table/)
- [对数据透视字段项目进行离散分组](/cells/zh/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}