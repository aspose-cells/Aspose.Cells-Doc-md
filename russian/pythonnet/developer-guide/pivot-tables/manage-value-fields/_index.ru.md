---
title: Управление полями значений сводной таблицы в Aspose.Cells for Python via .NET
description: Узнайте, как добавить базовые поля в область данных сводной таблицы, изменить сводную функцию с помощью PivotField.function и разместить поле значений на оси Row или Column в Aspose.Cells for Python via .NET.
linktitle: Поля значений
keywords: Aspose.Cells, Python via .NET, сводная таблица, поле значения, PivotField, PivotField.function, поле данных, PivotTable.values_field, Sum, Average
type: docs
weight: 230
url: /ru/python-net/manage-value-fields/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Добавление поля в область данных
Добавление базового поля в область данных (значений) — первый шаг к определению способа агрегации исходных данных в сводной таблице. Aspose.Cells предоставляет перегрузку `PivotTable.add_field_to_area(PivotFieldType, str)`, которая принимает константу `PivotFieldType.DATA` и имя исходного столбца. После добавления поля в область данных API предоставляет доступ к нему через коллекцию `PivotTable.data_fields` в порядке добавления полей. По умолчанию для числового исходного столбца применяется `ConsolidationFunction.SUM`, а для нечислового — `ConsolidationFunction.COUNT`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "Data"
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.cells.get(0, j).put_value(h)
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
        worksheet.cells.get(i + 1, j).put_value(val)
pivot_table = worksheet.pivot_tables.add("A1:D9", 2, 5)
pivot_table.add_field_to_area(PivotFieldType.ROW, "Category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "Item")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "Year")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.calculate_data()
workbook.save("output_drag.xlsx")
```

## Изменение сводной функции
После добавления поля в область данных Aspose.Cells предоставляет доступ к нему через объект `PivotField` в коллекции `PivotTable.data_fields`. У каждого объекта `PivotField` есть изменяемое свойство `function` типа `ConsolidationFunction`, которое определяет агрегат, применяемый к исходным значениям поля. Перечисление `ConsolidationFunction` содержит элементы `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` и `VARP` — первые шесть охватывают подавляющее большинство реальных сценариев использования, а последние четыре представляют собой статистические агрегаты, полезные для анализа дисперсии.

{{% alert color="primary" %}}
Изменение `function` влияет только на результат агрегации; исходный столбец и структура строк и столбцов сводной таблицы не изменяются. Чтобы изменить сводную функцию для существующего поля данных, установите `pivot_table.data_fields[i].function = ConsolidationFunction.<X>`, а затем вызовите `pivot_table.calculate_data()` для пересчета сводной таблицы.
{{% /alert %}}

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
from aspose.cells import ConsolidationFunction
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "Data"
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.cells.get(0, j).put_value(h)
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
        worksheet.cells.get(i + 1, j).put_value(val)
pivot_table = worksheet.pivot_tables.add("A1:D9", 2, 5)
pivot_table.add_field_to_area(PivotFieldType.ROW, "Category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "Item")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "Year")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.data_fields[1].function = ConsolidationFunction.COUNT
pivot_table.calculate_data()
workbook.save("output_function.xlsx")
```

## Размещение полей значений на оси Row или Column
Если сводная таблица содержит два или более полей данных, Aspose.Cells предоставляет дополнительное виртуальное поле с именем `PivotTable.values_field`. Это виртуальное поле представляет агрегат всех полей данных, находящихся в области данных. Его можно перетащить в область Row или Column в качестве базового поля сводной таблицы, что позволяет расположить несколько мер рядом друг с другом.

{{% alert color="primary" %}}
`PivotTable.values_field` не работает, если полей значений нет или имеется только одно поле значений.
{{% /alert %}}

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
from aspose.cells import ConsolidationFunction
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "Data"
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.cells.get(0, j).put_value(h)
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
        worksheet.cells.get(i + 1, j).put_value(val)
pivot_table = worksheet.pivot_tables.add("A1:D9", 2, 5)
pivot_table.add_field_to_area(PivotFieldType.ROW, "Category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "Item")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "Year")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.data_fields[1].function = ConsolidationFunction.COUNT
pivot_table.add_field_to_area(PivotFieldType.COLUMN, pivot_table.values_field)
pivot_table.calculate_data()
workbook.save("output_plot.xlsx")
```

{{< app/cells/assistant language="python-net" >}}