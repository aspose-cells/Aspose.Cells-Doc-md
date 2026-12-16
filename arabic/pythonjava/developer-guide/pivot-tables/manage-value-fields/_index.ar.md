---
title: إدارة حقول قيم الجدول المحوري في Aspose.Cells for Python via Java
description: تعرّف على كيفية إضافة حقول أساسية إلى منطقة البيانات في جدول محوري، وتغيير دالة التلخيص باستخدام PivotField.Function، وتعيين حقل القيمة على محور الصف أو العمود في Aspose.Cells for Python via Java.
linktitle: حقول القيمة
keywords: Aspose.Cells, Python via Java, جدول محوري, حقل قيمة, PivotField, PivotField.Function, حقل بيانات, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /ar/python-java/manage-value-fields/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## إضافة حقل إلى منطقة البيانات
تُعد إضافة حقل أساسي إلى منطقة البيانات (القيم) الخطوة الأولى في تحديد طريقة تجميع الجدول المحوري لبيانات المصدر. يوفر Aspose.Cells الحِمل الزائد للأسلوب `PivotTable.addFieldToArea(PivotFieldType, str)`، الذي يقبل الثابت `PivotFieldType.DATA` واسم عمود المصدر. بمجرد إضافة حقل إلى منطقة البيانات، يتيح API الوصول إليه من خلال مجموعة `PivotTable.getDataFields()`، وفق الترتيب الذي أُضيفت به الحقول. افتراضيًا، يُلخَّص عمود المصدر الرقمي باستخدام `ConsolidationFunction.SUM`، بينما تكون دالة التلخيص الافتراضية للعمود غير الرقمي هي `COUNT`.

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

## تغيير دالة التلخيص
بعد إضافة حقل إلى منطقة البيانات، يتيح Aspose.Cells الوصول إليه عبر كائن `PivotField` ضمن `PivotTable.getDataFields()`. يحتوي كل كائن `PivotField` على إعداد `Function` من النوع `ConsolidationFunction` — يُقرأ عبر `getFunction()` ويُضبط عبر `setFunction(...)` — ويتحكم في دالة التجميع المطبقة على القيم التي يستند إليها الحقل. `ConsolidationFunction` هو تعداد يحتوي على الأعضاء `SUM` و`COUNT` و`AVERAGE` و`MAX` و`MIN` و`PRODUCT` و`STD_DEV` و`STD_DEVP` و`VAR` و`VARP`؛ وتغطي أول ستة أعضاء الغالبية العظمى من حالات الاستخدام الواقعية، بينما تمثل الأعضاء الأربعة الأخيرة دوال تجميع إحصائية مفيدة في تحليل التباين.

{{% alert color="primary" %}}
لا يؤثر تغيير `Function` إلا في دالة التجميع؛ ولا يُعدّل عمود المصدر أو بنية الصفوف والأعمدة في الجدول المحوري. لتغيير دالة التجميع لحقل بيانات موجود، استدعِ `pivot_table.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` ثم استدعِ `pivot_table.calculateData()` لإعادة حساب بيانات الجدول المحوري.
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

## تعيين حقول القيم على محور الصف أو العمود
عندما يحتوي الجدول المحوري على حقلي بيانات أو أكثر، يتيح Aspose.Cells الوصول إلى حقل افتراضي إضافي باسم `PivotTable.getValuesField()`. يمثل هذا الحقل الافتراضي تجميع كل حقل بيانات موجود في منطقة البيانات. يمكنك سحبه إلى منطقة الصف أو العمود بوصفه حقلًا أساسيًا في الجدول المحوري، وهو أمر مفيد لتخطيط مقاييس متعددة جنبًا إلى جنب.

{{% alert color="primary" %}}
لا تعمل `PivotTable.getValuesField()` في حالة عدم وجود حقول قيم أو وجود حقل قيم واحد فقط.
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