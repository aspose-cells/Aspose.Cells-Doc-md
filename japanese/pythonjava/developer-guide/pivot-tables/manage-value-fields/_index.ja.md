---
title: Aspose.Cells for Python via Java でピボットテーブルの値フィールドを管理する
description: Aspose.Cells for Python via Java を使って、ピボットテーブルのデータ領域に基本フィールドを追加する、`PivotField.Function` で集計関数を変更する、値フィールドを行軸または列軸に配置する方法を学びます。
linktitle: 値フィールド
keywords: Aspose.Cells, Python via Java, ピボットテーブル, 値フィールド, PivotField, PivotField.Function, データフィールド, PivotTable.ValuesField, 合計, 平均
type: docs
weight: 230
url: /ja/python-java/manage-value-fields/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## データ領域にフィールドを追加する

データ（値）領域に基本フィールドを追加することは、ピボットテーブルがソースデータを集計する方法を設定する最初の手順です。`Aspose.Cells` では、`PivotFieldType.DATA` とソース列名を受け取るオーバーロード `PivotTable.addFieldToArea(PivotFieldType, str)` を利用できます。データ領域にフィールドを追加すると、そのフィールドは追加した順序で `PivotTable.getDataFields()` コレクションから取得できます。既定では、数値型のソース列は `ConsolidationFunction.SUM` で集計され、数値型でない列は `COUNT` で集計されます。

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

## 集計関数を変更する

フィールドがデータ領域にある場合、`Aspose.Cells` は `PivotTable.getDataFields()` 内の `PivotField` オブジェクトとしてそのフィールドを公開します。各 `PivotField` には `ConsolidationFunction` 型の `Function` 設定があり、`getFunction()` で読み取り、`setFunction(...)` で設定できます。この設定は、そのフィールドの基礎となる値に適用される集計関数を制御します。`ConsolidationFunction` は、`SUM`、`COUNT`、`AVERAGE`、`MAX`、`MIN`、`PRODUCT`、`STD_DEV`、`STD_DEVP`、`VAR`、`VARP` をメンバーとする列挙型です。最初の 6 つは現実的な使用事例のほとんどをカバーし、残りの 4 つは分散分析に有用な統計集計値です。

{{% alert color="primary" %}}
`Function` を変更しても影響するのは集計結果のみです。ソース列およびピボットテーブルの行/列構造は変更されません。既存のデータフィールドの集計方法を切り替えるには、`pivot_table.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` を呼び出し、その後 `pivot_table.calculateData()` を呼び出してピボットテーブルを再描画します。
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

## 値フィールドを行または列の軸に配置する

ピボットテーブルに 2 つ以上のデータフィールドが含まれる場合、`Aspose.Cells` は `PivotTable.getValuesField()` という追加の仮想フィールドを公開します。この仮想フィールドは、データ領域にあるすべてのデータフィールドを集計した値を表します。複数の指標を横に並べて配置したい場合、このフィールドを基本ピボットフィールドとして行領域または列領域にドラッグできます。

{{% alert color="primary" %}}
値フィールドがない場合、または値フィールドが 1 つだけの場合は、`PivotTable.getValuesField()` は機能しません。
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