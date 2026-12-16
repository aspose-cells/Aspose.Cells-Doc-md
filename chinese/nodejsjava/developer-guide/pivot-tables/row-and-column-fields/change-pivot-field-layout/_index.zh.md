---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何通过 Aspose.Cells for Node.js via Java 使用大纲形式、紧凑形式、表格形式和可配置的数据透视表小计，更改嵌套数据透视表行字段的布局。
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, 数据透视表, 数据透视表字段, showInOutlineForm, showInCompactForm, showSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当两个或多个字段放在数据透视表的行区域中时，例如将 `region` 放在 `quarter` 之上，内层字段的项目会嵌套在外层字段的项目下。本页所示的默认设置和呈现结果已使用 Aspose.Cells for Node.js via Java 26.11 验证。
Aspose.Cells 通过外层 `PivotField` 上的三个可读写 `Boolean` 设置控制这种嵌套关系，这些设置通过 JavaBean 访问器公开。这些设置对应于 Excel 的“字段设置”对话框中 **布局和打印** 选项卡下的以下选项：
- 大纲布局 (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`)：**以大纲形式显示项目标签**
- 紧凑布局 (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`)：**在同一列中显示下一个字段的标签（紧凑形式）**
- 小计位置 (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`)：**在组顶部显示小计**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - 这是一个可读写的 `Boolean` 设置。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 将其设置为 `false` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项与外层标签共用同一行，外层标签不会在后续明细行中重复显示，并且每个组均以单独的小计行结束，例如 `West Total`。
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - 这是一个可读写的 `Boolean` 设置。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该设置为 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列。
  - 将其设置为 `false` 会为嵌套字段分配独立的列，从而生成非紧凑形式的大纲布局。
  - 紧凑形式是大纲布局的子模式。因此，只有在 `getShowInOutlineForm()` 返回 `true` 时，`setShowInCompactForm(Boolean)` 才会影响呈现效果。
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - 这是一个可读写的 `Boolean` 设置。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该值为 `true` 时，外层项目的小计显示在该组顶部的该项目所在行。
  - 将其设置为 `false` 会将小计置于该组明细行之后的单独一行中，该行标签由项目名称后接单词 `Total` 组成，例如 `West Total`。

{{% alert color="primary" %}}
这三个设置会相互影响。只有在 `getShowInOutlineForm()` 返回 `true` 时，`setShowInCompactForm(Boolean)` 才会影响呈现效果；由 `setShowInOutlineForm(false)` 生成的表格布局无论 `getShowSubtotalAtTop()` 返回何值，均在各组下方显示小计行。
{{% /alert %}}

请将这些设置应用到外层行字段，即其项目下嵌套了其他字段的字段。更改设置后，调用 `pivotTable.calculateData()`，使呈现的数据透视表区域反映新布局。这些设置值存储在数据透视表定义中，保存并重新加载工作簿后仍然保留。
Aspose.Cells 还提供以下无参数的整表快捷方法：
- `PivotTable.showInCompactForm()` 为每个行字段同时启用大纲形式和紧凑形式。
- `PivotTable.showInOutlineForm()` 为每个行字段启用大纲形式并禁用紧凑形式。
- `PivotTable.showInTabularForm()` 为每个行字段同时禁用大纲形式和紧凑形式。
`showInTabularForm()` 是 `PivotTable` 方法。对于单个字段，可在该字段上调用 `setShowInOutlineForm(false)` 切换到表格布局。

## **可能的使用场景**
- **减少横向宽度：** 在大纲形式下，包含多个嵌套行字段的报表会变宽，因为每个字段各占一列。紧凑形式将行标签保留在同一列中，从而节省水平空间。
- **生成表格式列表：** 某些读者更喜欢以下形式的列表：每个组以并排显示的外层标签和第一个内层项开始，随后列出其余明细行，最后以单独的小计行结束。关闭大纲布局后即可生成这种列表。
- **创建会计样式报表：** 会计报表可能要求每个小计紧跟在其所属组的明细行之后。调用 `setShowSubtotalAtTop(false)` 可将每个小计移至组底部。

## **在独立列中显示嵌套标签**
`PivotField.getShowInCompactForm()` 和 `PivotField.setShowInCompactForm(Boolean)` 控制嵌套字段的标签是否与外层字段的标签共用同一列。使用 Aspose.Cells 创建的数据透视表初始采用紧凑形式。
1. 创建示例工作簿和数据透视表。
2. 依次将 `region` 和 `quarter` 添加到行区域，将 `sales` 添加到数据区域，然后调用 `pivotTable.calculateData()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 在 `pivotTable.getRowFields().get(0)` 上调用 `setShowInCompactForm(false)`，然后再次调用 `pivotTable.calculateData()`。
5. 读取大纲布局，并将工作簿另存为 `outputPivotFieldOutlineForm.xlsx`。
更改前的布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- 季度标签与区域标签共用 E 列，而值位于 F 列。
- 呈现的数据透视表区域占据 `E2:F12`。
调用 `setShowInCompactForm(false)` 后，嵌套标签会移至独立列，同时大纲布局仍保持启用。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现在位于 F 列，而值位于 G 列。
- 呈现的数据透视表区域扩展至 `E2:G12`。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **关闭大纲布局**
`PivotField.getShowInOutlineForm()` 和 `PivotField.setShowInOutlineForm(Boolean)` 控制字段是否使用大纲布局。将其设置为 `false` 会关闭该布局并生成表格布局：
- 第一个嵌套项与外层标签共用一行。
- 外层标签不会在该组后续的明细行中重复显示。
- 每个组均以单独的小计行结束。
- 当 `getShowInOutlineForm()` 返回 `false` 时，`getShowInCompactForm()` 不起作用，因此示例保留其默认值。
1. 从头创建与前述相同的示例数据透视表。
2. 在 `pivotTable.getRowFields().get(0)` 上调用 `setShowInOutlineForm(false)`，并调用 `pivotTable.calculateData()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿另存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占据 `E2:G12`。其表头分别为：`E2` 中的 `Row Labels`、`F2` 中的 `quarter` 和 `G2` 中的 `Sum of sales`。
West 组占据第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行没有区域标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
East 组占据第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
North 组占据第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `getShowSubtotalAtTop()` 返回何值，各组下方都会出现单独的小计行。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **在明细行下方显示小计**
`PivotField.getShowSubtotalAtTop()` 和 `PivotField.setShowSubtotalAtTop(Boolean)` 控制外层项目的小计位置。在默认紧凑布局中，`getShowSubtotalAtTop()` 返回 `true`，区域的小计显示在该组顶部的区域所在行。调用 `setShowSubtotalAtTop(false)` 后，区域行保留标签但不显示值，随后显示明细行，最后由单独的一行（如 `West Total`）结束该组。
1. 从头创建示例数据透视表并调用 `pivotTable.calculateData()`。
2. 打印 `regionField.getShowSubtotalAtTop()` 并读取 `F3`，以显示默认的顶部小计布局。
3. 调用 `regionField.setShowSubtotalAtTop(false)`，然后再次调用 `pivotTable.calculateData()`。
4. 读取新布局，并将工作簿另存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载已保存的工作簿，再次获取 `pivotTable.getRowFields().get(0)`，并调用 `getShowSubtotalAtTop()`，以说明该设置存储在数据透视表中。
更改前，数据透视表区域占据 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `East`。
更改后，数据透视表区域占据 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，`F4` 中为 `40`。
- `E5` 为 `Q2`，`F5` 中为 `20`。
- `E6` 为 `West Total`，`F6` 中为 `60`。
- East 组占据第 7–10 行，并在第 10 行以 `East Total` 和 `70` 结束。
- North 组占据第 11–14 行，并在第 14 行以 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
单独的小计行位于每个组的底部。由于三个区域组各增加了一行独立的小计，数据透视表区域的高度增加了三行。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **相关文章**
- [自动排序数据透视表字段](/cells/zh/nodejs-java/auto-sort-pivot-field/)
- [手动排序数据透视表字段](/cells/zh/nodejs-java/manual-sort-pivot-field/)
- [展开和折叠数据透视表字段项目](/cells/zh/nodejs-java/expand-and-collapse-pivot-field-items/)
- [在数据透视表中对字段进行分组](/cells/zh/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [对数据透视表字段项目进行离散分组](/cells/zh/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}