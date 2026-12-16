---
title: إدارة حقول قيم الجدول المحوري في Aspose.Cells for Java
description: تعلّم كيفية إضافة الحقول الأساسية إلى منطقة البيانات في جدول محوري، وتغيير دالة التلخيص باستخدام PivotField.Function، ورسم حقل القيمة على محور الصفوف أو الأعمدة في Aspose.Cells for Java.
linktitle: حقول القيمة
keywords: Aspose.Cells, Java, جدول محوري, حقل قيمة, PivotField, PivotField.Function, حقل بيانات, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /ar/java/manage-value-fields/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## إضافة حقل إلى منطقة البيانات
تُعد إضافة حقل أساسي إلى منطقة البيانات (القيم) الخطوة الأولى في تحديد طريقة تجميع بيانات المصدر في الجدول المحوري. يوفر Aspose.Cells الحِمل الزائد `PivotTable.addFieldToArea(PivotFieldType, String)`، الذي يقبل الثابت `PivotFieldType.DATA` واسم عمود المصدر. بمجرد إضافة حقل إلى منطقة البيانات، تتيح واجهة API الوصول إليه عبر مجموعة `PivotTable.getDataFields()`، وفق الترتيب الذي أُضيفت به الحقول. افتراضيًا، يُلخّص عمود المصدر الرقمي باستخدام `ConsolidationFunction.SUM`، بينما يُلخّص عمود المصدر غير الرقمي باستخدام `ConsolidationFunction.COUNT`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
// Headers in A1:D1
worksheet.getCells().get(0, 0).putValue("Category");
worksheet.getCells().get(0, 1).putValue("Item");
worksheet.getCells().get(0, 2).putValue("Year");
worksheet.getCells().get(0, 3).putValue("Amount");
// Data rows A2:D9 using nested loops branching on j
for (int i = 1; i <= 8; i++)
{
 for (int j = 0; j < 4; j++)
 {
 switch (j)
 {
 case 0:
 worksheet.getCells().get(i, j).putValue(i <= 4 ? "Fruit" : "Vegetable");
 break;
 case 1:
 if (i == 1 || i == 2) worksheet.getCells().get(i, j).putValue("Apple");
 else if (i == 3 || i == 4) worksheet.getCells().get(i, j).putValue("Banana");
 else if (i == 5 || i == 6) worksheet.getCells().get(i, j).putValue("Carrot");
 else worksheet.getCells().get(i, j).putValue("Daikon");
 break;
 case 2:
 worksheet.getCells().get(i, j).putValue(2020 + ((i - 1) % 2));
 break;
 case 3:
 if (i == 1) worksheet.getCells().get(i, j).putValue(100);
 else if (i == 2) worksheet.getCells().get(i, j).putValue(150);
 else if (i == 3) worksheet.getCells().get(i, j).putValue(80);
 else if (i == 4) worksheet.getCells().get(i, j).putValue(90);
 else if (i == 5) worksheet.getCells().get(i, j).putValue(50);
 else if (i == 6) worksheet.getCells().get(i, j).putValue(60);
 else if (i == 7) worksheet.getCells().get(i, j).putValue(40);
 else worksheet.getCells().get(i, j).putValue(45);
 break;
 }
 }
}
// Add pivot table at F3 with name PivotTable1
PivotTable pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
// Pivot layout: Category and Item on Row, Year on Column, Amount as data field
pivotTable.addFieldToArea(PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## تغيير دالة التلخيص
بعد إضافة حقل إلى منطقة البيانات، يتيح Aspose.Cells الوصول إليه عبر كائن `PivotField` الموجود في `PivotTable.getDataFields()`. لكل `PivotField` إعداد باسم `Function` من نوع `ConsolidationFunction` — يُقرأ بواسطة `getFunction()` وتُكتب بواسطة `setFunction(...)` — يتحكم في التجميع المطبق على القيم التي يستند إليها الحقل. `ConsolidationFunction` هو نوع تعداد يتضمن العناصر `SUM` و`COUNT` و`AVERAGE` و`MAX` و`MIN` و`PRODUCT` و`STD_DEV` و`STD_DEVP` و`VAR` و`VARP`. وتغطي العناصر الستة الأولى الغالبية العظمى من حالات الاستخدام في العالم الحقيقي، بينما تمثل العناصر الأربعة الأخيرة تجميعات إحصائية مفيدة لتحليل التباين.

{{% alert color="primary" %}}
يؤثر تغيير `Function` على التجميع فقط؛ ولا يُعدَّل عمود المصدر أو بنية الصفوف والأعمدة في الجدول المحوري. لتغيير التجميع المطبَّق على حقل بيانات موجود، استدعِ `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`، ثم استدعِ `pivotTable.calculateData()` لإعادة عرض الجدول المحوري.
{{% /alert %}}

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
String[] headers = { "Category", "Item", "Year", "Amount" };
for (int j = 0; j < headers.length; j++) {
 worksheet.getCells().get(0, j).putValue(headers[j]);
}
Object[][] data = {
 { "Fruit", "Apple", 2020, 100 },
 { "Fruit", "Apple", 2021, 150 },
 { "Fruit", "Banana", 2020, 80 },
 { "Fruit", "Banana", 2021, 90 },
 { "Vegetable", "Carrot", 2020, 50 },
 { "Vegetable", "Carrot", 2021, 60 },
 { "Vegetable", "Daikon", 2020, 40 },
 { "Vegetable", "Daikon", 2021, 45 }
};
for (int i = 0; i < data.length; i++) {
 for (int j = 0; j < data[i].length; j++) {
 worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
 }
}
PivotTable pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
PivotField countField = pivotTable.getDataFields().get(1);
countField.setFunction(ConsolidationFunction.COUNT);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## رسم حقول القيم على محور الصفوف أو الأعمدة
عندما يحتوي الجدول المحوري على حقلي بيانات أو أكثر، يتيح Aspose.Cells الوصول إلى حقل ظاهري إضافي يُسمى `PivotTable.getValuesField()`. يمثل هذا الحقل الظاهري تجميعًا لكل حقل بيانات موجود في منطقة البيانات. يمكنك سحبه إلى منطقة الصفوف أو الأعمدة بوصفه حقلًا أساسيًا للجدول المحوري، وهو أمر مفيد لتنظيم مقاييس متعددة جنبًا إلى جنب.

{{% alert color="primary" %}}
لا تعمل `PivotTable.getValuesField()` إذا لم يوجد حقل قيمة أو إذا كان هناك حقل قيمة واحد فقط.
{{% /alert %}}

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
String[] headers = { "Category", "Item", "Year", "Amount" };
for (int j = 0; j < headers.length; j++) {
 worksheet.getCells().get(0, j).putValue(headers[j]);
}
Object[][] data = {
 { "Fruit", "Apple", 2020, 100 },
 { "Fruit", "Apple", 2021, 150 },
 { "Fruit", "Banana", 2020, 80 },
 { "Fruit", "Banana", 2021, 90 },
 { "Vegetable", "Carrot", 2020, 50 },
 { "Vegetable", "Carrot", 2021, 60 },
 { "Vegetable", "Daikon", 2020, 40 },
 { "Vegetable", "Daikon", 2021, 45 }
};
for (int i = 0; i < data.length; i++) {
 for (int j = 0; j < data[i].length; j++) {
 worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
 }
}
PivotTable pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT);
pivotTable.addFieldToArea(PivotFieldType.COLUMN, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="java" >}}