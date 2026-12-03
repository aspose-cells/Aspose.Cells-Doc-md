---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for Node.js via Java 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视字段的明细，以及控制展开/折叠按钮的显示。
keywords: Aspose.Cells, Node.js via Java, 数据透视表, 展开, 折叠, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel 数据透视表
type: docs
weight: 100
url: /zh/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
行区域中包含多个字段的数据透视表会显示大纲。在包含外层 `category` 字段和内层 `product` 字段的大纲中，每个类别项下方都包含相应的产品项。
Aspose.Cells 提供三个独立的控件来管理此大纲：
- `PivotItem.setDetailHidden(Boolean)` 控制单个数据透视项的展开或折叠状态。
- `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 控制字段中所有项的明细。
- `PivotTable.setShowDrill(Boolean)` 控制行标签区域中是否显示展开/折叠 `+` 和 `-` 按钮。
项状态和按钮可见性是相互独立的两个方面。调用 `pivotTable.setShowDrill(false)` 会隐藏这些按钮，但不会展开或折叠任何数据透视项。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 行区域中包含两个或更多字段的数据透视表，例如 `category` 和 `product`，会在每个外层类别项下方显示相应的内层产品项。
- 当大纲包含大量项时，可能难以快速浏览。折叠选定项可生成以汇总信息为主的报表，同时允许用户按需展开相关项。
- Aspose.Cells 通过 `PivotItem.setDetailHidden(Boolean)` 支持项级控制，通过 `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 支持字段级控制，并通过 `PivotTable.setShowDrill(Boolean)` 控制展开/折叠按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.setDetailHidden(Boolean)` 控制单个数据透视项的明细隐藏状态。传入 `true` 可折叠该项，并隐藏内层行字段贡献的行。传入 `false` 可展开该项，并再次显示这些行。
示例大纲以 `category` 为外层行字段，以 `product` 为内层行字段。通过 `PivotItemCollection` 的字符串访问器获取 `fruit` 项，例如 `field.getPivotItems().get("fruit")`。
使用以下序列控制单个项：
1. 使用 `sheet.getPivotTables().add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 从数据透视表的行字段集合中获取 `category` 对应的 `PivotField`。
4. 调用 `field.getPivotItems().get("fruit").setDetailHidden(true)`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.calculateData()`，刷新数据透视表的显示布局。
6. 再次调用 `field.getPivotItems().get("fruit").isDetailHidden()`，并验证其值为 `true`。
7. 使用 `workbook.save("outputExpandCollapsePivotItem.xlsx")` 保存工作簿。
稍后要展开同一项，请在该项上调用 `setDetailHidden(false)`，并再次调用 `pivotTable.calculateData()`。
折叠 `fruit` 前的预期布局为：
- `fruit` 的小计为 `105`，并显示 `apple`（`50`）、`banana`（`30`）和 `cherry`（`25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（`20`）和 `potato`（`40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 保持为 `165`。

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **展开或折叠整个数据透视表字段**
`PivotField.hideAllDetails()` 折叠所选字段中的所有项，而 `PivotField.showAllDetails()` 展开该字段中先前折叠的所有项。这两个方法均不接受参数。
将此操作应用于外层 `category` 字段，以使每个类别下方的内层 `product` 明细都受到影响。每次操作后都要调用 `pivotTable.calculateData()`，以刷新显示布局。
使用以下序列控制整个字段：
1. 创建相同的示例数据透视表，将 `category` 和 `product` 按顺序添加到行区域，并将 `amount` 放入数据区域。
2. 从行字段集合中获取 `category` 对应的 `PivotField`。
3. 调用 `categoryField.hideAllDetails()`，不传入任何参数。
4. 调用 `pivotTable.calculateData()`。
5. 确认仅显示 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用 `categoryField.showAllDetails()`，不传入任何参数。
7. 再次调用 `pivotTable.calculateData()`。
8. 确认已恢复完整的大纲。
9. 使用 `workbook.save("outputExpandCollapsePivotField.xlsx")` 保存工作簿。
恢复后的大纲包含 `fruit` 的 `105`、`apple` 的 `50`、`banana` 的 `30`、`cherry` 的 `25`、`vegetable` 的 `60`、`carrot` 的 `20`、`potato` 的 `40` 以及 `Grand Total` 的 `165`。

```javascript
const AsposeCells = require("aspose.cells");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **显示或隐藏展开/折叠按钮**
`PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill(Boolean)` 用于访问一个默认值为 `true` 的普通布尔属性。它对应 Excel 数据透视表选项中的 **显示展开/折叠按钮**。
调用 `pivotTable.setShowDrill(false)` 可隐藏行标签旁的 `+` 和 `-` 展开/折叠按钮。该属性在数据透视表定义中存储为 `showDrill` 属性，保存并重新加载工作簿后仍会保留。
`getShowDrill()` 仅控制按钮可见性，不会改变哪些数据透视项处于展开或折叠状态。不要将其与 `getEnableDrilldown()` 和 `setEnableDrilldown(Boolean)` 混淆；后者控制双击后钻取到源行，而不是大纲展开控件的显示。
使用以下序列隐藏按钮并验证设置已持久化：
1. 创建相同的示例数据透视表，将 `category` 和 `product` 按顺序添加到行区域，并将 `amount` 放入数据区域。
2. 确认新数据透视表的 `pivotTable.getShowDrill()` 返回 `true`。
3. 调用 `pivotTable.setShowDrill(false)`，且不更改 `EnableDrilldown` 设置。
4. 调用 `pivotTable.calculateData()`，以刷新数据透视表的显示布局。
5. 使用 `workbook.save("outputShowDrillButtons.xlsx")` 保存工作簿。
6. 重新打开已保存的工作簿，检查其第一个工作表上的第一个数据透视表，并验证 `getShowDrill()` 返回 `false`。
`+` 和 `-` 按钮不再显示在行标签旁。数据透视项保留其现有的展开状态。由于示例未显式折叠任何项，因此默认展开的大纲仍保持展开。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **相关文章**
- [对数据透视表中的字段进行分组](/cells/zh/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/nodejs-java/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}