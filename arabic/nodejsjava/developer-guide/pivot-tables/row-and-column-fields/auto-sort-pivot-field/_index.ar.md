---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعرّف على كيفية الفرز التلقائي لحقل محوري في جدول محوري في Excel حسب التسميات أو حسب الإجماليات العامة لحقل بيانات أو حسب قيم صف أو عمود محدد، وعلى كيفية قراءة إعدادات الفرز التلقائي باستخدام Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, جدول محوري, الفرز التلقائي, PivotField, sortBy, SortOrder, getSortSetting, الإجماليات العامة, JavaScript, جدول محوري في Excel
type: docs
weight: 110
url: /ar/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحتفظ الحقل المحوري بعناصره بترتيب المصدر. يمكن لـ Aspose.Cells فرز عناصر الحقل المحوري تلقائيًا باستخدام طرائق `PivotField.sortBy`، وهي تقابل خيارات **AutoSort** في الجدول المحوري في Excel:
- `PivotField.sortBy(SortOrder)` يفرز العناصر حسب تسمياتها، أي الفرز حسب التسمية.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` يفرز العناصر حسب قيم حقل بيانات. مرّر `null` كمعامل `cellName` لترتيب العناصر حسب الإجماليات العامة، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيبها حسب ذلك العمود أو الصف المحدد فقط.
- `PivotField.getSortSetting()` يقرأ إعداد الفرز التلقائي المطبق في صورة كائن `PivotFieldSortSetting`.
المعامل `fieldSortedBy` هو الفهرس الذي يبدأ من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، لذا يشير `0` إلى الحقل الأول في منطقة البيانات ويشير `1` إلى الثاني. يوفر `SortOrder` القيم `ASCENDING` و`DESCENDING` و`NATURAL`، حيث تحافظ `NATURAL` على العناصر في ترتيب المصدر.
بعد تطبيق الفرز، استدعِ `pivotTable.calculateData()` حتى تعكس منطقة PivotTable المعروضة ترتيب العناصر الجديد. تحتفظ مجموعة `getPivotItems()` الخاصة بالحقل نفسه بترتيب المصدر؛ إذ يُعاد ترتيب الصفوف والأعمدة المعروضة فقط، ولهذا تقرأ الأمثلة التالية الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
تُعدّ `PivotField.isAutoSort()` و`PivotField.isAscendSort()` و`PivotField.getAutoSortField()` و`PivotField.getNonAutoSortDefault()` طرائق مهجورة. كما أن الحملتين الزائدتين `sortBy(SortOrder, int)` و`sortBy(SortOrder, int, PivotLineType, String)` مهجورتان. استخدم طرائق `sortBy` ذات المعامل الواحد والثلاثة مع `PivotField.getSortSetting()`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب استكشاف الجدول المحوري الذي يسرد المناطق بترتيب المصدر. يؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى إنتاج ترتيب مستقر ومتوقع.
- تكون تقارير المبيعات أكثر وضوحًا عندما تتصدر العناصر الأفضل أداءً. يؤدي الفرز التنازلي لحقل صف حسب الإجماليات العامة لحقل بيانات إلى نقل الإجمالي الأعلى إلى أعلى القائمة.
- عندما يضع PivotTable حقلًا في منطقة الأعمدة، يكون الترتيب المطلوب غالبًا متعلقًا بصف واحد فقط، مثل القيم الخاصة بربع أو منطقة واحدة. يرتّب الفرز حسب صف أو عمود محدد العناصر حسب قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات العامة.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي موجود عبر `PivotField.getSortSetting()` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يفرز `PivotField.sortBy(SortOrder)` عناصر الحقل المحوري حسب تسمياتها. وعند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `pivotTable.calculateData()`.
تتضمن بيانات العينة ثلاث مناطق غير مرتّبة أبجديًا في المصدر: `West` و`East` و`North`. ويُعد عمود `sales` حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري للعينة باستخدام `worksheet.getPivotTables().add("=A1:C7", 1, 4)` واستخدم كائن `PivotTable` الذي تم إرجاعه مباشرة.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.calculateData()` مرة واحدة حتى تتوفر منطقة PivotTable.
4. استدعِ `regionField.sortBy(SortOrder.ASCENDING)` على حقل الصف.
5. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تغير الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن الاستدعاء `sortBy(SortOrder)` ذو المعامل الواحد يغيّر اتجاه ذلك الإعداد فقط، ولا يعيد الحقل إلى الفرز حسب التسمية. تحقق من `PivotField.getSortSetting().getIsSortByLabels()` لتأكيد الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` عناصر الحقل المحوري حسب قيم حقل بيانات بدلًا من حسب تسمياتها. عندما تكون `cellName` بقيمة `null`، تُرتَّب العناصر حسب الإجماليات العامة لحقل البيانات الذي يحدده `fieldSortedBy`.
تنتج بيانات العينة الإجماليات العامة للمناطق: `West` بقيمة `60` و`East` بقيمة `70` و`North` بقيمة `80`. لذلك ينقل الفرز التنازلي حسب الإجماليات العامة `North` إلى المقدمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات العامة:
1. أنشئ الجدول المحوري للعينة نفسها مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.calculateData()` مرة واحدة حتى تتوفر منطقة PivotTable.
3. استدعِ `regionField.sortBy(SortOrder.DESCENDING, 0, null)` بحيث تُرتَّب المناطق بواسطة حقل البيانات الموجود عند الفهرس `0` بحسب إجمالياتها العامة.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تغير الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب التالي.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **الفرز حسب صف أو عمود محدد**
الحمل الزائد ذو المعاملات الثلاثة يرتّب العناصر بحسب قيم عمود واحد أو صف واحد محدد عندما يشير `cellName` إلى خلية داخل ذلك العمود أو الصف. تنطبق أي خلية في عمود القيم على حقل الصف، سواء كانت خلية ضمن جسم الجدول المحوري أو خلية الإجمالي العام أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية؛ وينطبق الأمر نفسه على صف القيم في حالة حقل العمود. تستخدم الأمثلة خلية الإجمالي العام. يؤدي تحديد خلية خارج أعمدة القيم، مثل خلية تسمية صف أو خلية خارج منطقة الجدول المحوري، إلى طرح الاستثناء `IllegalArgumentException`.
تضع بيانات العينة الآن `quarter` في منطقة الأعمدة. يبدأ الجدول المحوري المعروض عند الخلية `E2`، ولذلك تقع رؤوس الأرباع في الصف `3`، وتقع صفوف المناطق في الصفوف من `4` إلى `6`، ويقع صف الإجمالي العام في الصف `7`. ويحتوي العمود `G` على قيم `Q2`، ما يجعل `G7` خلية الإجمالي العام في عمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ الجدول المحوري للعينة مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.calculateData()` مرة واحدة حتى تتوفر منطقة PivotTable.
3. استدعِ `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60` و`North` بقيمة `50` و`West` بقيمة `20`، لذا ينتج الفرز التنازلي الترتيب التالي.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

يُفرز حقل العمود بالطريقة نفسها، باستثناء أن الخلية المحددة تحدد صفًا. عمود الإجمالي العام هو العمود `H`، وصف `West` هو الصف `4`، لذا تكون `H4` خلية الإجمالي العام في صف `West`. يحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذا يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **الحصول على إعدادات الفرز التلقائي**
يعيد `PivotField.getSortSetting()` إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتوضح طرائقه كيفية فرز الحقل:
- تُعيد الطريقة `getSortType()` اتجاه الفرز: `0` من أجل `SortOrder.ASCENDING` و`1` من أجل `SortOrder.DESCENDING` و`2` من أجل `SortOrder.NATURAL`، التي تحافظ على العناصر في ترتيب المصدر. وتكون القيمة لدى الحقل الجديد هي `2`.
- تُعيد الطريقة `isSortByLabels()` القيمة `true` عندما تُفرز العناصر حسب تسمياتها.
- تُعيد الطريقة `getSortBy()` الفهرس الذي يبدأ من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، أو `-1` عندما يُفرز الحقل حسب التسميات.
- تُعيد الطريقة `getCell()` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو `null` في عمليات الفرز حسب التسمية والإجماليات العامة.
- تُعيد الطريقة `getLineTypeSortedBy()` القيمة `2` (`PivotLineType.GRAND_TOTAL`) عندما تُرتَّب العناصر حسب الإجماليات العامة، والقيمة `0` (`PivotLineType.REGULAR`) عندما تُرتَّب حسب صف أو عمود محدد. وتكون القيمة `2` في حالة الفرز حسب التسمية أيضًا، لذا فإن `isSortByLabels()` هي الطريقة التي تميز بين الأوضاع.
- تُعيد الطريقة `isSimpleSort()` القيمة `true` للحقل الجديد، وتبقى هذه القيمة `true` بعد تطبيق طرائق `sortBy`.
يُخزن الإعداد مع PivotTable ويبقى محفوظًا عند حفظ المصنف وإعادة تحميله.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/nodejs-java/discrete-group-pivot-fields/)
- [إظهار أفضل 10 أو تصفية في الجدول المحوري](/cells/ar/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}