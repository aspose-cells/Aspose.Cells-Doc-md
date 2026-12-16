---
title: إدارة حقول قيم الجدول المحوري في Aspose.Cells for Python via .NET
description: تعلم كيفية إضافة حقول أساسية إلى منطقة البيانات في الجدول المحوري، وتغيير دالة التلخيص باستخدام PivotField.function، ورسم حقل القيمة على محور الصفوف أو الأعمدة في Aspose.Cells for Python via .NET.
linktitle: حقول القيمة
keywords: Aspose.Cells, Python via .NET, الجدول المحوري, حقل القيمة, PivotField, PivotField.function, حقل البيانات, PivotTable.values_field, Sum, Average
type: docs
weight: 230
url: /ar/python-net/manage-value-fields/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## إضافة حقل إلى منطقة البيانات
تعد إضافة حقل أساسي إلى منطقة البيانات (منطقة القيم) الخطوة الأولى في تحديد كيفية تجميع الجدول المحوري لبيانات المصدر. يوفر Aspose.Cells الدالة `PivotTable.add_field_to_area(PivotFieldType, str)`، وهي دالة محمّلة تقبل الثابت `PivotFieldType.DATA` واسم عمود المصدر. وبمجرد إضافة حقل إلى منطقة البيانات، تتيح واجهة API الوصول إليه عبر مجموعة `PivotTable.data_fields`، وفق الترتيب الذي أُضيفت به الحقول. افتراضيًا، يتم تلخيص عمود المصدر الرقمي باستخدام `ConsolidationFunction.SUM`، بينما تكون دالة التلخيص الافتراضية لعمود المصدر غير الرقمي هي `COUNT`.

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

## تغيير دالة التلخيص
بمجرد إضافة حقل إلى منطقة البيانات، يتيح Aspose.Cells الوصول إليه عبر كائن `PivotField` في `PivotTable.data_fields`. يتوفر لكل `PivotField` خاصية `function` قابلة للكتابة من نوع `ConsolidationFunction`، تتحكم في دالة التجميع المطبقة على القيم التي يستند إليها الحقل. `ConsolidationFunction` هو نوع تعداد يتضمن الأعضاء `SUM` و`COUNT` و`AVERAGE` و`MAX` و`MIN` و`PRODUCT` و`STD_DEV` و`STD_DEVP` و`VAR` و`VARP`؛ وتغطي هذه الأعضاء الستة الأولى غالبية حالات الاستخدام الواقعية، بينما تمثل الأعضاء الأربعة الأخيرة دوال تجميع إحصائية مفيدة في تحليل التباين.

{{% alert color="primary" %}}
لا يؤثر تغيير `function` إلا على دالة التجميع؛ إذ لا يُعدَّل عمود المصدر ولا بنية الصفوف والأعمدة في الجدول المحوري. لتغيير دالة التجميع لحقل بيانات موجود، اضبط `pivot_table.data_fields[i].function = ConsolidationFunction.<X>` ثم استدعِ `pivot_table.calculate_data()` لإعادة عرض الجدول المحوري.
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

## رسم حقول القيمة على محور الصفوف أو الأعمدة
عندما يحتوي الجدول المحوري على حقلي بيانات أو أكثر، يتيح Aspose.Cells الوصول إلى حقل افتراضي إضافي باسم `PivotTable.values_field`. يمثل هذا الحقل الافتراضي تجميع كل حقل بيانات موجود في منطقة البيانات. يمكنك سحبه إلى منطقة الصفوف أو الأعمدة بوصفه حقلًا محوريًا أساسيًا، وهو أمر مفيد لعرض مقاييس متعددة جنبًا إلى جنب.

{{% alert color="primary" %}}
لا يعمل `PivotTable.values_field` إذا لم يكن هناك أي حقل قيمة أو كان هناك حقل قيمة واحد فقط.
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