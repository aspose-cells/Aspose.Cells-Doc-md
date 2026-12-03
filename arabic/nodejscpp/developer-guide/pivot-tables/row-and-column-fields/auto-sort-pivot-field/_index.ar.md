---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلّم كيف يمكنك الفرز التلقائي لحقل في جدول محوري في Excel حسب التسميات، أو حسب الإجماليات الكلية لحقل بيانات، أو حسب قيم صف أو عمود محدد، وكيفية استرجاع إعدادات الفرز التلقائي باستخدام Aspose.Cells for Node.js عبر C++.
keywords: Aspose.Cells, Node.js عبر C++, جدول محوري, فرز تلقائي, PivotField, sortBy, SortOrder, PivotFieldSortSetting, الإجمالي الكلي, JavaScript, جدول محوري في Excel
type: docs
weight: 110
url: /ar/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحتفظ حقل الجدول المحوري بعناصره بترتيب المصدر. يتيح Aspose.Cells فرز عناصر حقل الجدول المحوري تلقائيًا عبر طرائق `PivotField.sortBy`، التي تقابل خيارات **AutoSort** في `PivotTable` الخاص بـ Excel:
- يرتّب `PivotField.sortBy(SortOrder)` العناصر حسب تسمياتها، وهو الفرز حسب التسمية.
- يرتّب `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` العناصر حسب قيم حقل بيانات. مرّر `null` في معامل `cellName` لترتيب العناصر حسب الإجماليات الكلية، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيب العناصر حسب ذلك العمود أو الصف المحدد فقط.
- يسترد `PivotField.getSortSetting()` إعداد الفرز التلقائي المطبق ككائن `PivotFieldSortSetting`.
يمثل `fieldSortedBy` فهرس حقل البيانات بدءًا من الصفر، وتُستخدم قيم الحقل لترتيب العناصر؛ لذا يشير `0` إلى الحقل الأول في منطقة البيانات ويشير `1` إلى الحقل الثاني. توفر `SortOrder` القيم `Ascending` و`Descending` و`Natural`، حيث يحافظ `Natural` على ترتيب المصدر.
بعد تطبيق الفرز، استدعِ `pivotTable.calculateData()` بحيث ينعكس الترتيب الجديد للعناصر في منطقة `PivotTable` المعروضة. تحتفظ مجموعة `pivotField.getPivotItems()` الخاصة بالحقل نفسه بترتيب المصدر؛ إذ تُعاد ترتيب الصفوف والأعمدة المعروضة فقط، ولهذا تقرأ الأمثلة أدناه الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
تُعد العناصر التالية في `PivotField` مهملة: `PivotField.isAutoSort` و`PivotField.isAscendSort` و`PivotField.autoSortField` و`PivotField.nonAutoSortDefault`. كما أن التحميلين الزائدين `sortBy(SortOrder, number)` و`sortBy(SortOrder, number, PivotLineType, string)` مهملان. استخدم طرائق `sortBy` ذات معامل واحد وثلاثة معاملات مع `PivotField.getSortSetting()` بدلًا منهما.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب استعراض جدول محوري يسرد المناطق بترتيب المصدر. يؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى ترتيب ثابت يمكن التنبؤ به.
- تكون قراءة تقرير المبيعات أفضل عندما تظهر أفضل النتائج أولًا. ينقل الفرز التنازلي لحقل الصف حسب الإجماليات الكلية لحقل بيانات الإجمالي الأعلى إلى المقدمة.
- عندما يضع `PivotTable` حقلًا في منطقة الأعمدة، يرتّبط الترتيب المطلوب غالبًا بصف واحد فقط، مثل أرقام ربع واحد أو منطقة واحدة. يرتّب الفرز حسب صف أو عمود محدد العناصر حسب قيم ذلك الصف أو العمود بدلًا من الإجماليات الكلية.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي موجود عبر `PivotField.getSortSetting()` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يرتّب `PivotField.sortBy(SortOrder)` عناصر حقل الجدول المحوري حسب تسمياتها. وعند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `pivotTable.calculateData()`.
تضم بيانات العينة ثلاث مناطق بترتيب مصدر غير أبجدي: `West` و`East` و`North`. ويُعد عمود `sales` حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري النموذجي باستخدام `worksheet.getPivotTables().add("=A1:C7", 1, 4)` واستخدم كائن `PivotTable` الذي أُعيد إرجاعه مباشرةً.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.calculateData()` مرة واحدة لضمان وجود جسم الجدول المحوري.
4. استدعِ `regionField.sortBy(SortOrder.Ascending)` على حقل الصف.
5. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تتغير الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل أصلًا إعداد فرز تلقائي قائمًا على القيم، فإن الاستدعاء `PivotField.sortBy(SortOrder)` يغيّر اتجاه هذا الإعداد فقط، ولا يعيد الحقل إلى الفرز حسب التسمية. تحقق من `PivotField.getSortSetting().getIsSortByLabels()` للتأكد من الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` عناصر حقل الجدول المحوري حسب قيم حقل بيانات بدلًا من تسمياتها. عندما تكون `cellName` بقيمة `null`، تُرتب العناصر حسب الإجماليات الكلية لحقل البيانات الذي يحدده `fieldSortedBy`.
تُظهر بيانات العينة الإجماليات الإقليمية: `West` بقيمة `60` و`East` بقيمة `70` و`North` بقيمة `80`. لذلك، ينقل الفرز التنازلي حسب الإجماليات الكلية `North` إلى أعلى القائمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات الكلية:
1. أنشئ الجدول المحوري النموذجي نفسه مع وضع `region` في منطقة الصفوف و`sales` بوصفه حقل البيانات الوحيد.
2. استدعِ `pivotTable.calculateData()` مرة واحدة لضمان وجود جسم الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrder.Descending, 0, null)` لترتيب المناطق حسب إجمالياتها الكلية باستخدام حقل البيانات عند الفهرس `0`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تتغير الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب الموضح أدناه.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **الفرز حسب صف أو عمود محدد**
عند إشارة `cellName` إلى خلية داخل عمود أو صف محدد، الحمل الزائد ذو المعاملات الثلاثة يرتّب العناصر حسب قيم ذلك العمود أو الصف. تعمل أي خلية في عمود القيم مع حقل الصف، سواء كانت خلية في جسم الجدول المحوري أو خلية الإجمالي الكلي أو خلية رأس العمود، لأن Aspose.Cells يستنتج العمود الذي تنتمي إليه الخلية. وينطبق الأمر نفسه على صف القيم عند التعامل مع حقل العمود. تستخدم الأمثلة خلية الإجمالي الكلي. ويؤدي استخدام أي خلية خارج أعمدة القيم، مثل خلية تسمية صف أو خلية خارج منطقة الجدول المحوري، إلى خطأ خارج النطاق.
تضع بيانات العينة الآن `quarter` في منطقة الأعمدة. يبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتحتل صفوف المناطق الصفوف من `4` إلى `6`، ويقع صف الإجمالي الكلي في الصف `7`. ويحتوي العمود `G` على قيم `Q2`، ما يجعل `G7` خلية الإجمالي الكلي لعمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ الجدول المحوري النموذجي مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.calculateData()` مرة واحدة لضمان وجود جسم الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrder.Descending, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
تبلغ قيمة `Q2` في `East` و`North` و`West` 60 و50 و20، على الترتيب. لذلك، ينتج الفرز التنازلي الترتيب الموضح أدناه.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

يُفرز حقل العمود بالطريقة نفسها، إلا أن الخلية المحددة تحدد صفًا. عمود الإجمالي الكلي هو العمود `H`، وصف `West` هو الصف `4`، لذا تكون `H4` خلية الإجمالي الكلي لصف `West`. وتوجد في صف `West` قيم `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذلك يرتّب الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **الحصول على إعدادات الفرز التلقائي**
تعيد الخاصية `sortSetting` الخاصة بحقل الجدول المحوري، والتي تتاح أيضًا عبر الطريقة `getSortSetting()`، إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتوضح أعضاؤه كيف يُفرز الحقل:
- تعيد `sortType` اتجاه الفرز: `0` لـ`Ascending` و`1` لـ`Descending` و`2` لـ`Natural`، حيث يحافظ `Natural` على ترتيب المصدر. وتبلغ قيمة `sortType` للحقل الجديد `2`.
- تعيد `isSortByLabels` القيمة `true` عندما تُرتب العناصر حسب تسمياتها.
- تعيد `sortBy` الفهرس بدءًا من الصفر لحقل البيانات الذي تحدد قيمه ترتيب العناصر، أو `-1` عندما يرتّب الحقل حسب التسميات.
- تعيد `cell` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو سلسلة فارغة (`""`) في حالة الفرز حسب التسمية أو الإجماليات الكلية، ولذلك يطبع الفحص `cell == null` أدناه القيمة `false`.
- تعيد `lineTypeSortedBy` القيمة `2` (`GrandTotal`) عندما تُرتب العناصر حسب الإجماليات الكلية، والقيمة `0` (`Regular`) عندما تُرتب حسب صف أو عمود محدد. ويسجل الفرز حسب التسمية القيمة `2` أيضًا، لذلك تتيح الخاصية `isSortByLabels` التمييز بين الأوضاع.
- تعيد `isSimpleSort` القيمة `true` لحقل جديد، وتظل القيمة `true` بعد تطبيق طرائق `sortBy`.
يُخزن الإعداد مع `PivotTable` ولا يتأثر بحفظ المصنف وإعادة تحميله.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/nodejs-cpp/discrete-group-pivot-fields/)
- [عرض أفضل 10 أو التصفية في الجدول المحوري](/cells/ar/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}