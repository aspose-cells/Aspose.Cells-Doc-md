---
title: 在 Aspose.Cells for Python via Java 中管理数据透视表的值字段
description: 了解如何使用 Aspose.Cells for Python via Java 将基础字段添加到数据透视表的数据区域、通过 PivotField.Function 更改汇总函数，以及将值字段置于行轴或列轴上。
linktitle: 值字段
keywords: Aspose.Cells, Python via Java, 数据透视表, 值字段, PivotField, PivotField.Function, 数据字段, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /zh/python-java/manage-value-fields/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## 将字段添加到数据区域
将基础字段添加到数据（值）区域，是设置数据透视表聚合源数据方式的第一步。Aspose.Cells 提供 `PivotTable.addFieldToArea(PivotFieldType, str)` 重载，该重载接受常量 `PivotFieldType.DATA` 和源列名称。字段添加到数据区域后，API 会通过 `PivotTable.getDataFields()` 集合公开该字段，集合中的字段顺序与添加顺序一致。默认情况下，数值型源列使用 `ConsolidationFunction.SUM` 进行汇总，而非数值型列则默认使用 `COUNT`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.calculateData()
workbook.save("output_drag.xlsx")
jpype.shutdownJVM()
```

## 更改汇总函数
字段添加到数据区域后，Aspose.Cells 会通过 `PivotTable.getDataFields()` 集合中的 `PivotField` 对象公开该字段。每个 `PivotField` 都有一个类型为 `ConsolidationFunction` 的 `Function` 设置，可使用 `getFunction()` 读取，并使用 `setFunction(...)` 写入；该设置控制应用于字段基础值的聚合运算。`ConsolidationFunction` 是一个枚举，包含 `SUM`、`COUNT`、`AVERAGE`、`MAX`、`MIN`、`PRODUCT`、`STD_DEV`、`STD_DEVP`、`VAR` 和 `VARP` 成员。前六个成员涵盖绝大多数实际使用场景，后四个成员则提供适用于方差分析的统计聚合函数。

{{% alert color="primary" %}}
更改 `Function` 只会影响聚合运算；源列和数据透视表的行/列结构不会发生变化。要更改现有数据字段的聚合函数，请调用 `pivot_table.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`，然后调用 `pivot_table.calculateData()` 重新呈现数据透视表。
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.calculateData()
workbook.save("output_function.xlsx")
jpype.shutdownJVM()
```

## 将值字段置于行轴或列轴
当数据透视表包含两个或更多数据字段时，Aspose.Cells 会公开另一个名为 `PivotTable.getValuesField()` 的虚拟字段。该虚拟字段表示数据区域中所有数据字段的聚合值。可以将其作为基础数据透视字段拖入行区域或列区域，以便并排布局多个度量值。

{{% alert color="primary" %}}
如果值字段不存在或仅有一个值字段，`PivotTable.getValuesField()` 将不起作用。
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.addFieldToArea(PivotFieldType.COLUMN, pivot_table.getValuesField())
pivot_table.calculateData()
workbook.save("output_plot.xlsx")
jpype.shutdownJVM()
```

{{< app/cells/assistant language="python" >}}