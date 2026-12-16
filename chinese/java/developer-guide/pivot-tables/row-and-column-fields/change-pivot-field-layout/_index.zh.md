---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何在 Aspose.Cells for Java 中更改嵌套的数据透视表行字段布局，包括大纲形式、紧凑形式、表格形式以及可配置的数据透视表小计。
keywords: Aspose.Cells, Aspose.Cells for Java, 数据透视表, 数据透视字段, showInOutlineForm, showInCompactForm, showSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当两个或多个字段放在数据透视表的行区域中时，例如将 `region` 放在 `quarter` 上方，内层字段的项目会嵌套在外层字段的项目之下。本页显示的默认值和呈现结果均已使用 Aspose.Cells for Java 26.11 进行核对。
Aspose.Cells 通过外层 `PivotField` 的三个可读写 `boolean` 属性控制这种嵌套关系。Java 通过 getter 和 setter 方法公开这些属性。这些属性对应于 Excel“字段设置”对话框中 **布局和打印** 选项卡下的以下选项：
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`：**以大纲形式显示项目标签**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`：**在同一列中显示下一个字段的标签（紧凑形式）**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`：**在组的顶部显示小计**
- **`PivotField.getShowInOutlineForm()` 和 `PivotField.setShowInOutlineForm(boolean)`**
  - 这是一个可读写的 `boolean` 属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 将其设为 `false` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项目与外层标签共用一行，该组后续明细行中不会重复显示外层标签，并且每个组均以单独的小计行结束，例如 `West Total`。
- **`PivotField.getShowInCompactForm()` 和 `PivotField.setShowInCompactForm(boolean)`**
  - 这是一个可读写的 `boolean` 属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该属性为 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列中。
  - 将其设为 `false` 会使嵌套字段独占一列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的子模式。因此，只有在 `getShowInOutlineForm()` 返回 `true` 时，`getShowInCompactForm()` 才会影响呈现效果。
- **`PivotField.getShowSubtotalAtTop()` 和 `PivotField.setShowSubtotalAtTop(boolean)`**
  - 这是一个可读写的 `boolean` 属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该属性为 `true` 时，外层项目的小计会显示在该项目自身所在的行，即该组的顶部。
  - 将其设为 `false` 会把小计放在组明细行之后的单独一行中，该行的标签由项目名称后接 `Total` 组成，例如 `West Total`。

{{% alert color="primary" %}}
这三个属性会相互影响。`getShowInCompactForm()` 仅在 `getShowInOutlineForm()` 返回 `true` 时影响呈现效果；由 `setShowInOutlineForm(false)` 生成的表格布局，无论 `getShowSubtotalAtTop()` 返回的值为何，都会在各组下方显示小计行。
{{% /alert %}}

应对外层行字段（即其项目包含嵌套字段的字段）应用这些属性。修改属性后，调用 `PivotTable.calculateData()`，使呈现的数据透视表区域反映新布局。这些属性值存储在数据透视表定义中，保存并重新加载工作簿后仍会保留。
Aspose.Cells 还提供以下用于整个数据透视表的无参数快捷方法：
- `PivotTable.showInCompactForm()` 为每个行字段同时启用大纲形式和紧凑形式。
- `PivotTable.showInOutlineForm()` 为每个行字段启用大纲形式并禁用紧凑形式。
- `PivotTable.showInTabularForm()` 为每个行字段同时禁用这两种形式。
`showInTabularForm()` 是 `PivotTable` 方法。对于单个字段，在该字段上调用 `setShowInOutlineForm(false)` 即可切换到表格布局。

## **可能的使用场景**
- **减少横向宽度：** 在大纲形式下，每个字段占用一列，因此包含多个嵌套行字段的报表会因字段较多而变宽。紧凑形式将行标签保留在同一列中，从而节省横向空间。
- **生成表格形式的列表：** 某些读者更喜欢以下列表形式：每个组以并排显示的外层标签和第一个内层项目开始，然后列出其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成此结果。
- **创建会计样式报表：** 会计报表可能要求每个小计都位于其组的明细行之后。调用 `setShowSubtotalAtTop(false)` 可将每个小计移至组底部。

## **在单独的列中显示嵌套标签**
`PivotField.getShowInCompactForm()` 和 `PivotField.setShowInCompactForm(boolean)` 用于控制嵌套字段的标签是否与外层字段共用同一列。通过 Aspose.Cells 创建的数据透视表默认采用紧凑形式。
1. 创建示例工作簿和数据透视表。
2. 将 `region` 和 `quarter` 依次添加到行区域，将 `sales` 添加到数据区域，然后调用 `calculateData()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 对 `pivotTable.getRowFields().get(0)` 调用 `setShowInCompactForm(false)`，然后再次调用 `calculateData()`。
5. 读取大纲布局，并将工作簿另存为 `outputPivotFieldOutlineForm.xlsx`。
更改前，布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- 季度标签与区域标签共用 E 列，值则位于 F 列。
- 呈现的数据透视表区域占用 `E2:F12`。
应用 `setShowInCompactForm(false)` 后，嵌套标签会移至独立列，同时大纲布局仍保持启用。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现位于 F 列，值位于 G 列。
- 呈现的数据透视表区域扩展为 `E2:G12`。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **关闭大纲布局**
`PivotField.getShowInOutlineForm()` 和 `PivotField.setShowInOutlineForm(boolean)` 用于控制字段是否采用大纲布局。将其设为 `false` 会关闭该布局并生成表格布局：
- 第一个嵌套项目与外层标签共用一行。
- 该组后续明细行中不会重复显示外层标签。
- 每个组均以单独的小计行结束。
- 当 `getShowInOutlineForm()` 返回 `false` 时，`getShowInCompactForm()` 不起作用，因此示例中保留其默认值。
1. 从头创建相同的示例数据透视表。
2. 对 `pivotTable.getRowFields().get(0)` 调用 `setShowInOutlineForm(false)`，然后调用 `calculateData()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿另存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占用 `E2:G12`。表头分别为 `E2` 中的 `Row Labels`、`F2` 中的 `quarter` 和 `G2` 中的 `Sum of sales`。
West 组占用第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行中没有区域标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
East 组占用第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
North 组占用第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `getShowSubtotalAtTop()` 返回的值为何，各组下方均会显示单独的小计行。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **在明细行下方显示小计**
`PivotField.getShowSubtotalAtTop()` 和 `PivotField.setShowSubtotalAtTop(boolean)` 用于控制外层项目小计的位置。在默认紧凑布局中，该属性为 `true`，某区域的小计会显示在该区域自身所在的行，也就是该组的顶部。当该属性为 `false` 时，区域行会保留标签但不包含值，明细行紧随其后，并由单独的一行（如 `West Total`）结束该组。
1. 从头创建示例数据透视表，然后调用 `calculateData()`。
2. 输出 `regionField.getShowSubtotalAtTop()` 返回的值，并读取 `F3`，以显示默认的顶部小计布局。
3. 对 `regionField` 调用 `setShowSubtotalAtTop(false)`，然后再次调用 `calculateData()`。
4. 读取新布局，并将工作簿另存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载保存的工作簿，再次获取 `pivotTable.getRowFields().get(0)`，并调用 `getShowSubtotalAtTop()`，以表明该设置存储在数据透视表中。
更改前，数据透视表区域占用 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `East`。
更改后，数据透视表区域占用 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，且 `F4` 的值为 `40`。
- `E5` 为 `Q2`，且 `F5` 的值为 `20`。
- `E6` 为 `West Total`，且 `F6` 的值为 `60`。
- East 组占用第 7–10 行，并以第 10 行的 `East Total` 和 `70` 结束。
- North 组占用第 11–14 行，并以第 14 行的 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
每个组的底部都有单独的小计行。由于三个区域组各增加了一行单独的小计，数据透视表区域增加了三行高度。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **相关文章**
- [自动排序数据透视字段](/cells/zh/java/auto-sort-pivot-field/)
- [手动排序数据透视字段](/cells/zh/java/manual-sort-pivot-field/)
- [展开和折叠数据透视字段项目](/cells/zh/java/expand-and-collapse-pivot-field-items/)
- [在数据透视表中对数据透视字段进行分组](/cells/zh/java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项目的离散分组](/cells/zh/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}