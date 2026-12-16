---
title: إدارة حقول قيم الجدول المحوري في Aspose.Cells for Node.js via Java
description: تعلّم كيفية إضافة حقول أساسية إلى منطقة البيانات في الجدول المحوري، وتغيير دالة التلخيص باستخدام PivotField.Function، ووضع حقل القيمة على محور الصفوف أو الأعمدة في Aspose.Cells for Node.js عبر Java.
linktitle: حقول القيمة
keywords: Aspose.Cells, Node.js عبر Java, جدول محوري, حقل قيمة, PivotField, PivotField.Function, حقل بيانات, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /ar/nodejs-java/manage-value-fields/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## إضافة حقل إلى منطقة البيانات
تعد إضافة حقل أساسي إلى منطقة البيانات (منطقة القيم) الخطوة الأولى في تحديد طريقة تجميع بيانات المصدر في الجدول المحوري. يوفّر Aspose.Cells الدالة `PivotTable.addFieldToArea(PivotFieldType, string)`، وهي دالة محمّلة تقبل الثابت `PivotFieldType.DATA` واسم عمود المصدر. بعد إضافة حقل إلى منطقة البيانات، تتيح واجهة API الوصول إليه عبر مجموعة `PivotTable.getDataFields()`، وفق الترتيب الذي أُضيفت به الحقول. افتراضيًا، يُلخَّص عمود المصدر الرقمي باستخدام `ConsolidationFunction.SUM`، بينما يُطبَّق `COUNT` افتراضيًا على الأعمدة غير الرقمية.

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

## تغيير دالة التلخيص
بمجرد وجود حقل في منطقة البيانات، يتيح Aspose.Cells الوصول إليه عبر كائن `PivotField` في `PivotTable.getDataFields()`. يحتوي كل `PivotField` على إعداد `Function` من نوع `ConsolidationFunction` — يُقرأ باستخدام `getFunction()` ويُكتب باستخدام `setFunction(...)` — يتحكم في التجميع المطبق على القيم الأساسية للحقل. `ConsolidationFunction` هو تعداد يتضمن الأعضاء `SUM` و`COUNT` و`AVERAGE` و`MAX` و`MIN` و`PRODUCT` و`STD_DEV` و`STD_DEVP` و`VAR` و`VARP`؛ وتغطي الأعضاء الستة الأولى معظم حالات الاستخدام الواقعية، بينما تمثل آخر أربعة دوال تجميع إحصائية مفيدة لتحليل التباين.

{{% alert color="primary" %}}
يؤثر تغيير `Function` على التجميع فقط؛ ولا يُعدَّل عمود المصدر ولا هيكل الصفوف والأعمدة في الجدول المحوري. لتغيير التجميع المطبق على حقل بيانات موجود، استدعِ `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`، ثم استدعِ `pivotTable.calculateData()` لإعادة عرض الجدول المحوري.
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

## وضع حقول القيم على محور الصفوف أو الأعمدة
عند احتواء الجدول المحوري على حقلي بيانات أو أكثر، يتيح Aspose.Cells الوصول إلى حقل افتراضي إضافي يُسمى `PivotTable.getValuesField()`. يمثل هذا الحقل الافتراضي تجميع كل حقل بيانات موجود في منطقة البيانات. ويمكن سحبه إلى منطقة الصفوف أو الأعمدة كحقل أساسي للجدول المحوري، وهو ما يفيد في تخطيط مقاييس متعددة جنبًا إلى جنب.

{{% alert color="primary" %}}
لا يعمل `PivotTable.getValuesField()` إذا لم يوجد حقل قيمة أو كان موجودًا حقل قيمة واحد فقط.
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