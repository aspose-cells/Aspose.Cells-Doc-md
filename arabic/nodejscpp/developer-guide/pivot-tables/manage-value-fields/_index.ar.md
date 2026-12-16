---
title: إدارة حقول قيم الجدول المحوري في Aspose.Cells for Node.js via C++
description: تعرّف على كيفية إضافة الحقول الأساسية إلى منطقة البيانات في جدول محوري، وتغيير دالة التلخيص باستخدام PivotField.Function، ورسم حقل القيمة على محور الصف أو العمود في Aspose.Cells for Node.js عبر C++.
linktitle: حقول القيمة
keywords: Aspose.Cells, Node.js عبر C++, جدول محوري, حقل القيمة, PivotField, PivotField.Function, حقل البيانات, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /ar/nodejs-cpp/manage-value-fields/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## إضافة حقل إلى منطقة البيانات
تُعد إضافة حقل أساسي إلى منطقة البيانات (القيم) الخطوة الأولى في تحديد كيفية تجميع الجدول المحوري لبيانات المصدر. يوفّر Aspose.Cells الأسلوب `PivotTable.addFieldToArea(PivotFieldType, string)`، وهو أسلوب ذو تحميل زائد يقبل الثابت `PivotFieldType.Data` واسم عمود المصدر. وبعد إضافة الحقل إلى منطقة البيانات، تتيح API الوصول إليه من خلال مجموعة `PivotTable.getDataFields()`، وفق ترتيب إضافة الحقول. وافتراضيًا، يتم تلخيص عمود المصدر الرقمي باستخدام `ConsolidationFunction.Sum`، بينما تكون دالة التلخيص الافتراضية للعمود غير الرقمي هي `Count`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## تغيير دالة التلخيص
بعد إضافة الحقل إلى منطقة البيانات، يتيح Aspose.Cells الوصول إليه من خلال كائن `PivotField` الموجود في `PivotTable.getDataFields()`. يحتوي كل `PivotField` على خاصية `Function` من النوع `ConsolidationFunction`؛ تُقرأ القيمة باستخدام `getFunction()` وتُكتب باستخدام `setFunction(...)`، وتتحكم هذه الخاصية في التجميع المطبق على القيم المصدرية للحقل. `ConsolidationFunction` هو تعداد يتضمن الأعضاء `Sum` و`Count` و`Average` و`Max` و`Min` و`Product` و`StdDev` و`StdDevp` و`Var` و`Varp`. وتغطي الأعضاء الستة الأولى الغالبية العظمى من حالات الاستخدام في العالم الفعلي، بينما تمثل الأعضاء الأربعة الأخيرة تجميعات إحصائية مفيدة في تحليل التباين.

{{% alert color="primary" %}}
لا يؤثر تغيير `Function` على أي شيء سوى التجميع؛ إذ لا يُعدَّل عمود المصدر أو بنية الصفوف والأعمدة في الجدول المحوري. لتغيير التجميع لحقل بيانات موجود، استدعِ `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` ثم استدعِ `pivotTable.calculateData()` لإعادة عرض الجدول المحوري.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.Count);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## رسم حقول القيم على محور الصف أو العمود
عندما يحتوي الجدول المحوري على حقلين أو أكثر من حقول البيانات، يوفّر Aspose.Cells حقلًا افتراضيًا إضافيًا يمكن الوصول إليه عبر `PivotTable.getValuesField()`. ويمثل هذا الحقل الافتراضي تجميع كل حقل بيانات موجود في منطقة البيانات. ويمكنك سحبه إلى منطقة الصف أو العمود بوصفه حقلًا محوريًا أساسيًا، وهو أمر مفيد لعرض مقاييس متعددة جنبًا إلى جنب.

{{% alert color="primary" %}}
لا تعمل `PivotTable.getValuesField()` عند عدم وجود أي حقل قيمة أو عند وجود حقل قيمة واحد فقط.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.Count);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="nodejs-cpp" >}}