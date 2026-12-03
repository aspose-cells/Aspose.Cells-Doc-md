---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for Node.js via C++ 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视表字段的明细，以及控制展开/折叠按钮。
keywords: Aspose.Cells, Node.js via C++, 数据透视表, 展开, 折叠, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel 数据透视表
type: docs
weight: 100
url: /zh/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
行区域中包含多个字段的数据透视表会显示大纲结构。在包含外层 `category` 字段和内层 `product` 字段的大纲中，每个类别项下方都会显示相应的产品项。
Aspose.Cells 提供了三组彼此独立的接口，用于管理此大纲：
- `PivotItem.isDetailHidden` 和 `PivotItem.setIsDetailHidden(value)` 控制单个数据透视表项的展开或折叠状态。
- `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 控制字段中所有项的明细显示状态。
- `PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill(value)` 控制行标签区域中是否显示用于展开和折叠的 `+` 和 `-` 按钮。
项状态和按钮可见性是相互独立的。调用 `pivotTable.setShowDrill(false)` 会隐藏展开和折叠按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 均为无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 行区域中包含两个或多个字段（例如 `category` 和 `product`）的数据透视表，会在每个外层类别项下方显示对应的内层产品项。
- 大型大纲可能难以快速浏览。折叠选定的项可生成以汇总信息为先的报告，同时允许用户按需展开相关项。
- Aspose.Cells 支持通过 `PivotItem.isDetailHidden` 和 `PivotItem.setIsDetailHidden(value)` 按项控制，通过 `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 按字段控制，并通过 `PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill(value)` 控制展开和折叠按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.isDetailHidden` 和 `PivotItem.setIsDetailHidden(value)` 用于获取或设置单个数据透视表项的展开或折叠状态。将值设置为 `true` 会折叠该项，并隐藏内层行字段所贡献的行；将其设置为 `false` 会展开该项并重新显示这些行。
示例大纲使用 `category` 作为外层行字段，使用 `product` 作为内层行字段。通过 `PivotItemCollection` 的字符串访问器获取 `fruit` 项，例如 `field.getPivotItems().get("fruit")`。
使用以下步骤控制单个项：
1. 使用 `sheet.getPivotTables().add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable` 实例。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域；将 `amount` 添加到数据区域。
3. 从 `pivotTable.getRowFields()` 获取 `category` 对应的 `PivotField`。
4. 调用 `field.getPivotItems().get("fruit").setIsDetailHidden(true)`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.calculateData()`，刷新数据透视表的呈现布局。
6. 再次读取 `field.getPivotItems().get("fruit").isDetailHidden`，并确认其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
若要稍后展开同一项，请调用 `field.getPivotItems().get("fruit").setIsDetailHidden(false)`，并再次调用 `pivotTable.calculateData()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（`50`）、`banana`（`30`）和 `cherry`（`25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（`20`）和 `potato`（`40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 仍保持展开状态并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 仍为 `165`。

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **展开或折叠整个数据透视表字段**
`PivotField.hideAllDetails()` 会折叠所选字段中的所有项，而 `PivotField.showAllDetails()` 会展开该字段中先前已折叠的所有项。这两个方法均不接收参数。
将此操作应用于外层 `category` 字段，使每个类别下方的内层 `product` 明细随之折叠或展开。每次操作后调用 `pivotTable.calculateData()`，以刷新呈现后的布局。
使用以下步骤控制整个字段：
1. 创建与前述相同的示例数据透视表，在行区域中依次放置 `category` 和 `product`，并将 `amount` 放入数据区域。
2. 从 `pivotTable.getRowFields()` 获取 `category` 对应的 `PivotField`。
3. 调用 `categoryField.hideAllDetails()`，不传入任何参数。
4. 调用 `pivotTable.calculateData()`。
5. 确认仅保留 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用 `categoryField.showAllDetails()`，不传入任何参数。
7. 再次调用 `pivotTable.calculateData()`。
8. 确认完整的大纲已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲包含 `fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）和 `Grand Total`（`165`）。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **显示或隐藏展开/折叠按钮**
`PivotTable.getShowDrill()` 返回布尔值，默认值为 `true`；`PivotTable.setShowDrill(value)` 用于更改该值。此设置对应 Excel 数据透视表选项中的 **显示展开/折叠按钮** 选项。
调用 `pivotTable.setShowDrill(false)` 可隐藏行标签旁的 `+` 和 `-` 展开/折叠按钮。该设置作为 `showDrill` 属性存储在数据透视表定义中，并且在保存并重新加载工作簿后仍然有效。
展开/折叠按钮的显示设置仅控制按钮的可见性，不会改变哪些数据透视表项处于展开或折叠状态。请勿将其与 `PivotTable.getEnableDrilldown()` 和 `PivotTable.setEnableDrilldown(value)` 混淆；后两者控制的是双击下钻到源行，而不是大纲展开控件的显示。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建与前述相同的示例数据透视表，在行区域中依次放置 `category` 和 `product`，并将 `amount` 放入数据区域。
2. 确认新数据透视表的 `pivotTable.getShowDrill()` 值为 `true`。
3. 调用 `pivotTable.setShowDrill(false)`，不更改 `pivotTable.getEnableDrilldown()` 返回的值。
4. 调用 `pivotTable.calculateData()`，刷新数据透视表布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开保存的工作簿，检查第一个工作表中的第一个数据透视表，并确认 `pivotTable.getShowDrill()` 仍为 `false`。
`+` 和 `-` 按钮不再显示在行标签旁。数据透视表项会保持其现有的展开状态。由于示例未显式折叠任何项，因此其默认展开的大纲仍保持展开。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **相关文章**
- [在数据透视表中对数据透视表字段进行分组](/cells/zh/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/nodejs-cpp/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}