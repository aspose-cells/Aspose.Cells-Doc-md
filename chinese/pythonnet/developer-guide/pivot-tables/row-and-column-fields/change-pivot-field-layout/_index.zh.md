---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何在 Aspose.Cells for Python via .NET 中使用大纲形式、紧凑形式、表格形式以及可配置的数据透视表小计来更改嵌套 PivotTable 行字段的布局。
keywords: Aspose.Cells, Python via .NET, 数据透视表, 数据透视字段, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
将两个或多个字段放入 PivotTable 的行区域时，例如将 `region` 放在 `quarter` 上方，内层字段的项目会嵌套在外层字段的项目之下。本页所示的默认值和呈现结果均已针对 Aspose.Cells for Python via .NET 26.11 进行核对。
Aspose.Cells 通过外层 `PivotField` 的三个支持读取和写入的 `bool` 属性来控制这种嵌套结构。这些属性对应于 Excel 的“字段设置”对话框中 **布局和打印** 选项卡上的以下选项：
- `show_in_outline_form`：**以大纲形式显示项目标签**
- `show_in_compact_form`：**在同一列中显示下一个字段的标签（紧凑形式）**
- `show_subtotal_at_top`：**在组顶部显示小计**
- **`PivotField.show_in_outline_form`**
  - 这是一个支持读取和写入的 `bool` 属性。
  - 在新创建的 PivotTable 中，其默认值为 `true`。
  - 将其设置为 `false` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项目与外层标签共用一行，外层标签不会在后续明细行中重复，并且每个组都以单独的小计行结束，例如 `West Total`。
- **`PivotField.show_in_compact_form`**
  - 这是一个支持读取和写入的 `bool` 属性。
  - 在新创建的 PivotTable 中，其默认值为 `true`。
  - 当该属性为 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列中。
  - 将其设置为 `false` 会为嵌套字段分配单独的列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的子模式。因此，只有在 `show_in_outline_form` 保持为 `true` 时，`show_in_compact_form` 才会影响呈现效果。
- **`PivotField.show_subtotal_at_top`**
  - 这是一个支持读取和写入的 `bool` 属性。
  - 在新创建的 PivotTable 中，其默认值为 `true`。
  - 当该属性为 `true` 时，外层项目的小计显示在该项目自身所在行中，即其组的顶部。
  - 将其设置为 `false` 会将小计置于组的明细行之后，并放在单独的一行中；该行的标签格式为项目名称后接单词 `Total`，例如 `West Total`。

{{% alert color="primary" %}}
这三个属性会相互影响。仅当 `show_in_outline_form` 为 `true` 时，`show_in_compact_form` 才会影响呈现效果；由 `show_in_outline_form = false` 生成的表格布局无论 `show_subtotal_at_top` 取何值，都会在各组下方显示小计行。
{{% /alert %}}

将这些属性应用于外层行字段，即项目下包含嵌套字段的字段。更改属性后，调用 `pivot_table.calculate_data()`，以便呈现的 PivotTable 区域反映新布局。属性值存储在 PivotTable 定义中，保存并重新加载工作簿后仍会保留。
Aspose.Cells 还提供以下无参数的整表快捷方法：
- `pivot_table.show_in_compact_form()` 将每个行字段的 `show_in_outline_form` 和 `show_in_compact_form` 设置为 `true`。
- `pivot_table.show_in_outline_form()` 将每个行字段的 `show_in_outline_form` 设置为 `true`，并将 `show_in_compact_form` 设置为 `false`。
- `pivot_table.show_in_tabular_form()` 将每个行字段的两个属性均设置为 `false`。
`show_in_tabular_form()` 是一个 `PivotTable` 方法。对于单个字段，将该字段的 `show_in_outline_form` 属性设置为 `false` 即可切换到表格布局。

## **可能的用法场景**
- **缩小横向宽度：** 由于每个字段都占用一列，包含多个嵌套行字段的报告在大纲形式下会变得很宽。紧凑形式将行标签集中在一列中，从而节省横向空间。
- **生成表格形式的列表：** 某些读者更喜欢这样的列表：每个组以并排显示的外层标签和第一个内层项目开始，随后是其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成此结果。
- **创建会计风格报告：** 会计报告可能需要每个小计位于其组的明细行之后。将 `show_subtotal_at_top` 设置为 `false` 会将每个小计移至组的底部。

## **在单独的列中显示嵌套标签**
`PivotField.show_in_compact_form` 控制嵌套字段的标签是否与外层字段共用同一列。使用 Aspose.Cells 创建的 PivotTable 初始状态为紧凑形式。
1. 创建示例工作簿和 PivotTable。
2. 将 `region` 和 `quarter` 依次添加到行区域，将 `sales` 添加到数据区域，然后调用 `pivot_table.calculate_data()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 将 `pivot_table.row_fields[0]` 的 `show_in_compact_form` 设置为 `false`，然后再次调用 `pivot_table.calculate_data()`。
5. 读取大纲布局，并将工作簿另存为 `outputPivotFieldOutlineForm.xlsx`。
更改前的布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- `quarter` 标签与 `region` 标签共用 E 列，而数值位于 F 列。
- 呈现的 PivotTable 区域占用 `E2:F12`。
将 `show_in_compact_form` 设置为 `false` 后，嵌套标签会移至单独的列，同时仍启用大纲布局。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现在位于 F 列，而数值位于 G 列。
- 呈现的 PivotTable 区域扩展为 `E2:G12`。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **关闭大纲布局**
`PivotField.show_in_outline_form` 控制字段是否使用大纲布局。将其设置为 `false` 会关闭该布局并生成表格形式的布局：
- 第一个嵌套项目与外层标签共用一行。
- 外层标签不会在组的后续明细行中重复。
- 每个组都以单独的小计行结束。
- 当 `show_in_outline_form` 为 `false` 时，`show_in_compact_form` 不起作用，因此示例将其保留为默认值。
1. 从头创建相同的示例 PivotTable。
2. 将 `pivot_table.row_fields[0]` 的 `show_in_outline_form` 设置为 `false`，然后调用 `pivot_table.calculate_data()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿另存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占用 `E2:G12`。其标头分别为 `E2` 中的 `Row Labels`、`F2` 中的 `quarter` 以及 `G2` 中的 `Sum of sales`。
`West` 组占用第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行中没有区域标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
`East` 组占用第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
`North` 组占用第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。无论 `show_subtotal_at_top` 的值如何，此布局中的单独小计行都会显示在各自组的下方。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **在明细行下方显示小计**
`PivotField.show_subtotal_at_top` 控制外层项目小计的位置。在默认紧凑布局中，该属性为 `true`，区域的小计显示在该区域自身所在行中，即组的顶部。当该属性为 `false` 时，区域行会保留标签但不包含值，随后显示明细行，并由单独的一行（例如 `West Total`）结束该组。
1. 从头创建示例 PivotTable，并调用 `pivot_table.calculate_data()`。
2. 打印 `region_field.show_subtotal_at_top` 并读取 `F3`，以显示默认的顶部小计布局。
3. 将 `region_field.show_subtotal_at_top` 设置为 `false`，然后再次调用 `pivot_table.calculate_data()`。
4. 读取新布局，并将工作簿另存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载保存的工作簿，重新获取 `pivot_table.row_fields[0]`，并读取 `show_subtotal_at_top`，以表明该设置存储在 PivotTable 中。
更改前，数据透视区域占用 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 的值为 `40`。
- `E5` 为 `Q2`，`F5` 的值为 `20`。
- `E6` 为 `East`。
更改后，数据透视区域占用 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，`F4` 的值为 `40`。
- `E5` 为 `Q2`，`F5` 的值为 `20`。
- `E6` 为 `West Total`，`F6` 的值为 `60`。
- `East` 组占用第 7–10 行，并以第 10 行中的 `East Total` 和 `70` 结束。
- `North` 组占用第 11–14 行，并以第 14 行中的 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
单独的小计行位于每个组的底部。由于三个区域组各自增加了一个单独的小计行，数据透视区域的高度增加了三行。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **相关文章**
- [自动排序数据透视字段](/cells/zh/python-net/auto-sort-pivot-field/)
- [手动排序数据透视字段](/cells/zh/python-net/manual-sort-pivot-field/)
- [展开和折叠数据透视字段项目](/cells/zh/python-net/expand-and-collapse-pivot-field-items/)
- [对数据透视表中的数据透视字段进行分组](/cells/zh/python-net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项目的离散分组](/cells/zh/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}