---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何使用大纲形式、紧凑形式、表格形式和可配置的数据透视表小计，在 Aspose.Cells for Node.js via C++ 中更改嵌套数据透视表行字段的布局。
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, 数据透视表, 数据透视字段, showInOutlineForm, showInCompactForm, showSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当将两个或多个字段放入数据透视表的行区域时（例如在 `quarter` 之上放置 `region`），内层字段的项目会嵌套在外层字段的项目下。本页所示的默认值和呈现结果均已针对 Aspose.Cells for Node.js via C++ 26.11 进行核对。
Aspose.Cells 通过外层 `PivotField` 的三个可读写的 `Boolean` 属性控制这种嵌套。这些属性对应于 Excel“字段设置”对话框中 **布局和打印** 选项卡下的以下选项：
- `showInOutlineForm`: **以大纲形式显示项目标签**
- `showInCompactForm`: **在同一列中显示下一个字段的标签（紧凑形式）**
- `showSubtotalAtTop`: **在组的顶部显示小计**
- **`PivotField.showInOutlineForm`**
  - 这是一个可读写的 `Boolean` 属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 将其设置为 `false` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项目与外层标签共用同一行，外层标签不会在后续明细行中重复显示，并且每个组都以单独的小计行结束，例如 `West Total`。
- **`PivotField.showInCompactForm`**
  - 这是一个可读写的 `Boolean` 属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该属性为 `true` 时，嵌套字段的标签会与外层字段的标签显示在同一列中。
  - 将其设置为 `false` 会为嵌套字段分配独立的列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的一种子模式。因此，只有在 `showInOutlineForm` 保持为 `true` 时，`showInCompactForm` 才会影响呈现效果。
- **`PivotField.showSubtotalAtTop`**
  - 这是一个可读写的 `Boolean` 属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该属性为 `true` 时，外层项目的小计会显示在该项目自身所在的行上，即该组的顶部。
  - 将其设置为 `false` 会将小计放在组明细行之后的单独一行中，该行标签由项目名称后跟 `Total` 组成，例如 `West Total`。

{{% alert color="primary" %}}
这三个属性会相互影响。只有当 `showInOutlineForm` 为 `true` 时，`showInCompactForm` 才会影响呈现效果；无论 `showSubtotalAtTop` 的值如何，由 `showInOutlineForm = false` 生成的表格布局始终在各组下方显示小计行。
{{% /alert %}}

将这些属性应用于外层行字段，即其项目包含嵌套字段的字段。更改属性后，请调用 `pivotTable.calculateData()`，使呈现的数据透视表区域反映新的布局。这些属性值保存在数据透视表定义中，保存并重新加载工作簿后仍然有效。
Aspose.Cells 还提供以下无需参数的整个数据透视表快捷方法：
- `pivotTable.showInCompactForm()` 会将每个行字段的 `showInOutlineForm` 和 `showInCompactForm` 设置为 `true`。
- `pivotTable.showInOutlineForm()` 会将每个行字段的 `showInOutlineForm` 设置为 `true`，并将 `showInCompactForm` 设置为 `false`。
- `pivotTable.showInTabularForm()` 会将每个行字段的两个属性都设置为 `false`。
`showInTabularForm()` 是 `PivotTable` 的方法。对于单个字段，将该字段的 `showInOutlineForm` 属性设置为 `false` 即可切换到表格布局。

## **可能的使用场景**
- **减小水平宽度：** 在大纲形式下，包含多个嵌套行字段的报表会变得很宽，因为每个字段都占用一列。紧凑形式将行标签保留在同一列中，从而节省水平空间。
- **生成表格形式的列表：** 某些读者更倾向于这样的列表：每个组以并排显示的外层标签和第一个内层项目开始，随后是其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成此结果。
- **创建会计风格的报表：** 会计报表可能要求每个小计都位于其组的明细行之后。将 `showSubtotalAtTop` 设置为 `false` 可将每个小计移至组底部。

## **在单独的列中显示嵌套标签**
`PivotField.showInCompactForm` 控制嵌套字段的标签是否与外层字段的标签共用同一列。使用 Aspose.Cells 创建的数据透视表初始采用紧凑形式。
1. 创建示例工作簿和数据透视表。
2. 将 `region` 和 `quarter` 依次添加到行区域，将 `sales` 添加到数据区域，然后调用 `calculateData()`。
3. 根据呈现的单元格读取默认紧凑布局。
4. 将 `pivotTable.rowFields.get(0)` 的 `showInCompactForm` 设置为 `false`，然后再次调用 `calculateData()`。
5. 读取大纲布局，并将工作簿另存为 `outputPivotFieldOutlineForm.xlsx`。
更改前，布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- `quarter` 标签与 `region` 标签共用 E 列，而数值位于 F 列。
- 呈现的数据透视表区域占据 `E2:F12`。
将 `showInCompactForm` 设置为 `false` 后，嵌套标签会移至独立的列，同时大纲布局仍保持启用。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现在位于 F 列，而数值位于 G 列。
- 呈现的数据透视表区域扩展至 `E2:G12`。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **关闭大纲布局**
`PivotField.showInOutlineForm` 控制该字段是否采用大纲布局。将其设置为 `false` 会关闭该布局，并生成表格布局：
- 第一个嵌套项目与外层标签共用一行。
- 外层标签不会在该组后续的明细行中重复显示。
- 每个组都以单独的小计行结束。
- 当 `showInOutlineForm` 为 `false` 时，`showInCompactForm` 不起作用，因此示例中保持其默认值不变。
1. 从头重新创建相同的示例数据透视表。
2. 将 `pivotTable.rowFields.get(0)` 的 `showInOutlineForm` 设置为 `false`，然后调用 `calculateData()`。
3. 根据呈现的单元格读取表格布局。
4. 将工作簿另存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占据 `E2:G12`。其表头分别为 `E2` 中的 `Row Labels`、`F2` 中的 `quarter` 以及 `G2` 中的 `Sum of sales`。
`West` 组占据第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行中没有区域标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
`East` 组占据第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
`North` 组占据第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `showSubtotalAtTop` 的值如何，各组下方都会显示单独的小计行。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **在明细行下方显示小计**
`PivotField.showSubtotalAtTop` 控制外层项目小计的位置。在默认紧凑布局中，该属性为 `true`，某个区域的小计会显示在该区域自身所在的行上，即该组的顶部。当该属性为 `false` 时，区域行仍会保留标签但不包含数值，随后是明细行，最后由单独的行（例如 `West Total`）结束该组。
1. 从头创建示例数据透视表，并调用 `calculateData()`。
2. 输出 `regionField.showSubtotalAtTop` 并读取 `F3`，以显示默认的顶部小计布局。
3. 将 `regionField.showSubtotalAtTop` 设置为 `false`，然后再次调用 `calculateData()`。
4. 读取新布局，并将工作簿另存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载已保存的工作簿，再次获取 `rowFields.get(0)`，并读取 `showSubtotalAtTop`，以验证该设置已存储在数据透视表中。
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
- `East` 组占据第 7–10 行，并在第 10 行以 `East Total` 和 `70` 结束。
- `North` 组占据第 11–14 行，并在第 14 行以 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
每个组的底部都有单独的小计行。由于三个区域组各增加了一行独立的小计，数据透视表区域的高度增加了三行。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **相关文章**
- [自动排序数据透视字段](/cells/zh/nodejs-cpp/auto-sort-pivot-field/)
- [手动排序数据透视字段](/cells/zh/nodejs-cpp/manual-sort-pivot-field/)
- [展开和折叠数据透视字段项目](/cells/zh/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [在数据透视表中对数据透视字段进行分组](/cells/zh/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项目的离散分组](/cells/zh/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}