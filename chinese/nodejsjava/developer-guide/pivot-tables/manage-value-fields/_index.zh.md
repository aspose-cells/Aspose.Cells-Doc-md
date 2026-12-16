---
title: 在 Aspose.Cells for Node.js via Java 中管理数据透视表的值字段
description: 了解如何通过 Java 使用 Aspose.Cells for Node.js，将基础字段添加到数据透视表的数据区域、使用 PivotField.Function 更改汇总函数，以及将值字段绘制到行轴或列轴上。
linktitle: 值字段
keywords: Aspose.Cells, 通过 Java 使用 Node.js, 数据透视表, 值字段, PivotField, PivotField.Function, 数据字段, PivotTable.ValuesField, 求和, 平均值
type: docs
weight: 230
url: /zh/nodejs-java/manage-value-fields/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## 将字段添加到数据区域
将基础字段添加到数据（值）区域，是配置数据透视表如何聚合源数据的第一步。Aspose.Cells 提供了 `PivotTable.addFieldToArea(PivotFieldType, string)` 重载，该重载接受常量 `PivotFieldType.DATA` 和源列名称。字段添加到数据区域后，API 会通过 `PivotTable.getDataFields()` 集合按添加顺序公开这些字段。默认情况下，数值类型的源列使用 `ConsolidationFunction.SUM` 进行汇总，而非数值类型的列默认使用 `COUNT`。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## 更改汇总函数
字段位于数据区域后，可通过 `PivotTable.getDataFields()` 集合中的 `PivotField` 对象访问该字段。每个 `PivotField` 都有一个类型为 `ConsolidationFunction` 的 `Function` 设置，分别通过 `getFunction()` 读取和 `setFunction(...)` 写入，用于控制对该字段所基于的值执行的聚合运算。`ConsolidationFunction` 是一个枚举，包含 `SUM`、`COUNT`、`AVERAGE`、`MAX`、`MIN`、`PRODUCT`、`STD_DEV`、`STD_DEVP`、`VAR` 和 `VARP` 等成员。前六个成员涵盖绝大多数实际使用场景，后四个成员则是适用于方差分析的统计聚合函数。

{{% alert color="primary" %}}
更改 `Function` 只会影响聚合运算；源列和数据透视表的行/列结构不会发生变化。要切换现有数据字段的聚合方式，请调用 `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`，然后调用 `pivotTable.calculateData()` 重新计算数据透视表。
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.COUNT);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## 将值字段绘制到行轴或列轴
当数据透视表包含两个或多个数据字段时，Aspose.Cells 会公开一个名为 `PivotTable.getValuesField()` 的附加虚拟字段。该虚拟字段表示数据区域中每个数据字段的聚合结果。可以将其作为基础数据透视字段拖入行区域或列区域，以便并列排列多个度量值。

{{% alert color="primary" %}}
`PivotTable.getValuesField()` 在没有值字段或只有一个值字段时无法正常工作。
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.COUNT);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="nodejs-java" >}}