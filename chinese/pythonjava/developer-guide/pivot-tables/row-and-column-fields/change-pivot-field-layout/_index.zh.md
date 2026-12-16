---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何通过 Aspose.Cells for Python via Java 使用大纲形式、紧凑形式、表格形式和可配置的数据透视表小计，更改嵌套的数据透视表行字段布局。
keywords: Aspose.Cells, Python via Java, 数据透视表, 数据透视字段, showInOutlineForm, showInCompactForm, showSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当两个或多个字段放在数据透视表的行区域中时，例如将 `region` 放在 `quarter` 上方，内层字段的项目会嵌套在外层字段的项目之下。本页显示的默认值和呈现结果均已使用 Aspose.Cells for Python via Java 26.11 进行核对。
Aspose.Cells 通过外层 `PivotField` 的三个可读写 `boolean` 属性控制这种嵌套方式。这些属性对应于 Excel“字段设置”对话框中 **布局和打印** 选项卡下的以下选项：
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`：**以大纲形式显示项目标签**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`：**在同一列中显示下一个字段的标签（紧凑形式）**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`：**在组顶部显示小计**
- **`PivotField.getShowInOutlineForm()` 和 `PivotField.setShowInOutlineForm(...)`**
  - 这些成员用于获取和设置 `boolean` 值。
  - 在新创建的数据透视表中，`getShowInOutlineForm()` 的默认值为 `true`。
  - 调用 `setShowInOutlineForm(false)` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项目与外层标签共用一行，后续明细行不会重复显示外层标签，并且每个组均以单独的小计行结束，例如 `West Total`。
- **`PivotField.getShowInCompactForm()` 和 `PivotField.setShowInCompactForm(...)`**
  - 这些成员用于获取和设置 `boolean` 值。
  - 在新创建的数据透视表中，`getShowInCompactForm()` 的默认值为 `true`。
  - 当该属性为 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列。
  - 调用 `setShowInCompactForm(false)` 会为嵌套字段分配单独的一列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的子模式。因此，仅当 `getShowInOutlineForm()` 保持为 `true` 时，`getShowInCompactForm()` 才会影响呈现效果。
- **`PivotField.getShowSubtotalAtTop()` 和 `PivotField.setShowSubtotalAtTop(...)`**
  - 这些成员用于获取和设置 `boolean` 值。
  - 在新创建的数据透视表中，`getShowSubtotalAtTop()` 的默认值为 `true`。
  - 当该属性为 `true` 时，外层项目的小计会显示在组顶部，即该项目自身所在的行上。
  - 调用 `setShowSubtotalAtTop(false)` 会将小计放在该组明细行之后的单独一行中；该行的标签格式为项目名称后接单词 `Total`，例如 `West Total`。

{{% alert color="primary" %}}
这三个属性会相互影响。仅当 `getShowInOutlineForm()` 为 `true` 时，`getShowInCompactForm()` 才会影响呈现效果；而 `setShowInOutlineForm(false)` 生成的表格布局无论 `getShowSubtotalAtTop()` 的值如何，都会在各组下方显示小计行。
{{% /alert %}}

将这些属性应用于外层行字段，即项目中包含嵌套字段的字段。更改属性后，调用 `PivotTable.calculateData()`，以使呈现的数据透视表区域反映新布局。这些属性值存储在数据透视表定义中，保存并重新加载工作簿后仍会保留。
Aspose.Cells 还提供以下适用于整个数据透视表的无参数快捷方法：
- `PivotTable.showInCompactForm()` 为所有行字段启用大纲形式和紧凑形式。
- `PivotTable.showInOutlineForm()` 为所有行字段启用大纲形式并关闭紧凑形式。
- `PivotTable.showInTabularForm()` 为所有行字段同时关闭这两种形式。
`showInTabularForm()` 是 `PivotTable` 方法。若要设置单个字段的表格布局，请在该字段上调用 `setShowInOutlineForm(false)`。

## **可能的用法**
- **减少水平占用空间：** 在大纲形式下，包含多个嵌套行字段的报表会因每个字段各占一列而变宽。紧凑形式将行标签保留在同一列中，从而节省水平空间。
- **生成表格式列表：** 某些读者偏好这样的列表：每个组开始时，外层标签与第一个内层项目并排显示，随后列出其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成此结果。
- **创建会计样式报表：** 会计报表可能要求每个小计都位于其所在组的明细行之后。调用 `setShowSubtotalAtTop(false)` 可将每个小计移至组底部。

## **在单独一列中显示嵌套标签**
`PivotField.getShowInCompactForm()` 控制嵌套字段的标签是否与外层字段共用同一列。使用 Aspose.Cells 创建的数据透视表初始采用紧凑形式。
1. 创建示例工作簿和数据透视表。
2. 将 `region` 和 `quarter` 依次添加到行区域，将 `sales` 添加到数据区域，并调用 `calculateData()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 在 `pivotTable.getRowFields().get(0)` 上调用 `setShowInCompactForm(false)`，然后再次调用 `calculateData()`。
5. 读取大纲布局，并将工作簿另存为 `outputPivotFieldOutlineForm.xlsx`。
更改前，布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- 季度标签与地区标签共用 E 列，而值位于 F 列。
- 呈现的数据透视表区域占据 `E2:F12`。
调用 `setShowInCompactForm(false)` 后，嵌套标签会移至单独的一列，同时仍启用大纲布局。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现在位于 F 列，而值位于 G 列。
- 呈现的数据透视表区域扩展至 `E2:G12`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **关闭大纲布局**
`PivotField.getShowInOutlineForm()` 控制字段是否使用大纲布局。调用 `setShowInOutlineForm(false)` 会关闭该布局并生成表格布局：
- 第一个嵌套项目与外层标签共用一行。
- 外层标签不会在组中后续明细行里重复显示。
- 每个组都以单独的小计行结束。
- 当 `getShowInOutlineForm()` 为 `false` 时，`getShowInCompactForm()` 不起作用，因此示例保留其默认值。
1. 从头创建相同的示例数据透视表。
2. 在 `pivotTable.getRowFields().get(0)` 上调用 `setShowInOutlineForm(false)`，并调用 `calculateData()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿另存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占据 `E2:G12`。表头分别为 `E2` 中的 `Row Labels`、`F2` 中的 `quarter` 和 `G2` 中的 `Sum of sales`。
West 组占据第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行中没有地区标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
East 组占据第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
North 组占据第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `getShowSubtotalAtTop()` 的值如何，单独的小计行均显示在各组下方。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **在明细行下方显示小计**
`PivotField.getShowSubtotalAtTop()` 控制外层项目小计的位置。在默认紧凑布局中，该属性为 `true`，地区的小计显示在组顶部，即地区自身所在的行上。当该属性为 `false` 时，地区行仍保留标签，但不显示值；其后是明细行，最后由单独的行（如 `West Total`）结束该组。
1. 从头创建示例数据透视表并调用 `calculateData()`。
2. 打印 `regionField.getShowSubtotalAtTop()` 并读取 `F3`，以显示默认的顶部小计布局。
3. 在 `regionField` 上调用 `setShowSubtotalAtTop(false)`，并再次调用 `calculateData()`。
4. 读取新布局，并将工作簿另存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载已保存的工作簿，再次获取 `getRowFields().get(0)`，并读取 `getShowSubtotalAtTop()`，以表明该设置存储在数据透视表中。
更改前，呈现的数据透视表区域占据 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `East`。
更改后，呈现的数据透视表区域占据 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `West Total`，`F6` 为 `60`。
- East 组占据第 7–10 行，并以第 10 行的 `East Total` 和 `70` 结束。
- North 组占据第 11–14 行，并以第 14 行的 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
每个组的底部都有单独的小计行。由于三个地区组各增加了一行独立的小计行，呈现的数据透视表区域高度增加三行。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **相关文章**
- [自动排序数据透视字段](/cells/zh/python-java/auto-sort-pivot-field/)
- [手动排序数据透视字段](/cells/zh/python-java/manual-sort-pivot-field/)
- [展开和折叠数据透视字段项目](/cells/zh/python-java/expand-and-collapse-pivot-field-items/)
- [对数据透视表中的数据透视字段进行分组](/cells/zh/python-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项目的离散分组](/cells/zh/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}