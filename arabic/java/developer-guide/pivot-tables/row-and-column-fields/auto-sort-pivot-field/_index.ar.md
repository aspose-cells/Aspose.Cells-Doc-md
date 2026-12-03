---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلّم كيفية الفرز التلقائي لحقل محوري في جدول محوري في Excel حسب التسميات أو الإجماليات العامة لحقل بيانات أو قيم صف أو عمود محدد، وكيفية قراءة إعدادات الفرز التلقائي المطبقة باستخدام Aspose.Cells for Java.
keywords: Aspose.Cells, Java, جدول محوري, الفرز التلقائي, PivotField, sortBy, SortOrder, SortSetting, الإجمالي العام, جدول محوري في Excel
type: docs
weight: 110
url: /ar/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحتفظ الحقل المحوري بعناصره بترتيب المصدر. يمكن لـ Aspose.Cells فرز عناصر الحقل المحوري تلقائيًا من خلال دوال `PivotField.sortBy`، التي تقابل خيارات **AutoSort** في الجدول المحوري في Excel:
- يرتّب `PivotField.sortBy(SortOrder)` العناصر حسب تسمياتها التوضيحية، أي الفرز حسب التسمية.
- يرتّب `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` العناصر حسب قيم حقل البيانات. مرّر `null` كمعامل `cellName` لترتيب العناصر حسب الإجماليات العامة، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيب العناصر حسب ذلك العمود أو الصف المحدد فقط.
- يقرأ `PivotField.getSortSetting()` إعداد الفرز التلقائي المطبّق ويعيده في صورة كائن `PivotFieldSortSetting`.
المعامل `fieldSortedBy` هو الفهرس بدءًا من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، لذا يشير `0` إلى الحقل الأول في منطقة البيانات ويشير `1` إلى الحقل الثاني. تتيح `SortOrder` الثوابت `ASCENDING` و`DESCENDING` و`NATURAL`، حيث تحافظ `NATURAL` على العناصر في ترتيب المصدر.
بعد تطبيق الفرز، استدعِ `PivotTable.calculateData()` بحيث ينعكس ترتيب العناصر الجديد في منطقة الجدول المحوري المعروضة. تحتفظ مجموعة `PivotField.getPivotItems()` الخاصة بالحقل نفسه بترتيب المصدر؛ إذ يُعاد ترتيب الصفوف والأعمدة المعروضة فقط، ولهذا تقرأ الأمثلة أدناه الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
`PivotField.isAutoSort()` و`PivotField.isAscendSort()` و`PivotField.getAutoSortField()` و`PivotField.getNonAutoSortDefault()` مهملة. كما أن صيغة `sortBy(SortOrder, int)` ذات المعاملَين وصيغة `sortBy(SortOrder, int, PivotLineType, String)` ذات المعاملات الأربعة مهملتان. استخدم بدلًا منهما صيغة `sortBy` ذات المعامل الواحد وصيغة `sortBy` ذات المعاملات الثلاثة، مع `PivotField.getSortSetting()`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب فحص الجدول المحوري الذي يسرد المناطق بترتيب المصدر. يؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى ترتيب ثابت يمكن التنبؤ به.
- تكون تقارير المبيعات أوضح عندما تظهر أفضل النتائج في المقدمة. يؤدي الفرز التنازلي لحقل الصف حسب الإجماليات العامة لحقل البيانات إلى نقل أعلى إجمالي إلى المقدمة.
- عندما يضع الجدول المحوري حقلًا في منطقة الأعمدة، غالبًا ما يكون الترتيب المطلوب مرتّبطًا بصف واحد فقط، مثل قيم ربع أو منطقة واحدة. يؤدي الفرز حسب صف أو عمود محدد إلى ترتيب العناصر حسب قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات العامة.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد الفرز التلقائي الحالي عبر `PivotField.getSortSetting()` دون تطبيق أي فرز من جديد.

## **الفرز حسب التسمية**
يرتّب `PivotField.sortBy(SortOrder)` عناصر الحقل المحوري حسب تسمياتها التوضيحية. وإذا طُبِّق على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `PivotTable.calculateData()`.
تحتوي بيانات العينة على ثلاث مناطق وفق ترتيب مصدر غير أبجدي: `West` و`East` و`North`. عمود `sales` هو حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري للعينة باستخدام `worksheet.getPivotTables().add("=A1:C7", 1, 4)` واستخدم الجدول المحوري الذي تم إرجاعه مباشرة.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.calculateData()` مرة واحدة حتى يتم إنشاء جسم الجدول المحوري.
4. استدعِ `regionField.sortBy(SortOrder.ASCENDING)` على حقل الصف.
5. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تتغير الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن الاستدعاء `PivotField.sortBy(SortOrder)` يغيّر اتجاه هذا الإعداد فقط ولا يحوّل الحقل مجددًا إلى وضع الفرز حسب التسمية. تحقق من `PivotField.getSortSetting().getIsSortByLabels()` لتأكيد الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` عناصر الحقل المحوري حسب قيم حقل البيانات بدلًا من تسمياتها التوضيحية. عندما تكون قيمة `cellName` هي `null`، تُرتّب العناصر حسب الإجماليات العامة لحقل البيانات الذي يحدده `fieldSortedBy`.
تُنتج بيانات العينة الإجماليات العامة للمناطق: `West` بقيمة `60`، و`East` بقيمة `70`، و`North` بقيمة `80`. لذلك ينقل الفرز التنازلي حسب الإجماليات العامة `North` إلى المقدمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات العامة:
1. أنشئ الجدول المحوري للعينة مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.calculateData()` مرة واحدة حتى يتم إنشاء جسم الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrder.DESCENDING, 0, null)` بحيث يرتّب حقل البيانات الموجود عند الفهرس `0` المناطق حسب الإجمالي العام لكل منها.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تتغير الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب التالي.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **الفرز حسب صف أو عمود محدد**
الصيغة ذات المعاملات الثلاثة نفسها ترتّب العناصر حسب قيم عمود أو صف محدد عندما تشير `cellName` إلى خلية داخل ذلك العمود أو الصف. تناسب أي خلية في عمود القيم حقل الصف، سواء كانت خلية ضمن جسم الجدول أو خلية الإجمالي العام أو خلية رأس العمود، لأن Aspose.Cells يربط الخلية بعمودها؛ وينطبق الأمر نفسه على صف القيم عند فرز حقل عمود. تستخدم الأمثلة خلية الإجمالي العام. ويؤدي تحديد خلية خارج أعمدة القيم، مثل خلية تسمية صف أو خلية خارج منطقة الجدول المحوري، إلى طرح الاستثناء `IllegalArgumentException`.
يضع الجدول المحوري النموذجي الآن `quarter` في منطقة الأعمدة. يبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتقع صفوف المناطق في الصفوف من `4` إلى `6`، ويقع صف الإجمالي العام في الصف `7`. يحتوي العمود `G` على قيم `Q2`، ما يجعل `G7` خلية الإجمالي العام لعمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ الجدول المحوري للعينة مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.calculateData()` مرة واحدة حتى يتم إنشاء جسم الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60`، و`North` بقيمة `50`، و`West` بقيمة `20`، لذا ينتج الفرز التنازلي الترتيب التالي.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

يُفرز حقل العمود بالطريقة نفسها، إلا أن الخلية المحددة تحدد صفًا. عمود الإجمالي العام هو العمود `H`، وصف `West` هو الصف `4`، لذا تكون `H4` خلية الإجمالي العام لصف `West`. يحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذا يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **الحصول على إعدادات الفرز التلقائي**
يعيد `PivotField.getSortSetting()` إعداد الفرز التلقائي المطبّق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتبيّن أعضاؤه طريقة فرز الحقل:
- يعيد `getSortType()` اتجاه `SortOrder`، مثل `ASCENDING` أو `DESCENDING`. وتبلغ القيمة المعادة للحقل الجديد `NATURAL`، مما يحافظ على العناصر في ترتيب المصدر.
- يعيد `isSortByLabels()` القيمة `true` عندما تُفرز العناصر حسب تسمياتها التوضيحية.
- يعيد `getSortBy()` الفهرس بدءًا من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، أو `-1` عندما يُفرز الحقل حسب التسميات.
- يعيد `getCell()` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو `null` في عمليات الفرز حسب التسمية والإجماليات العامة.
- يعيد `getLineTypeSortedBy()` القيمة `GRAND_TOTAL` عندما تُرتب العناصر حسب الإجماليات العامة والقيمة `REGULAR` عندما تُرتب حسب صف أو عمود محدد. كما يبلغ الفرز حسب التسمية `GRAND_TOTAL`، لذا يكون `getIsSortByLabels()` هو العضو الذي يميّز بين الأوضاع.
- يعيد `isSimpleSort()` القيمة `true` للحقل الجديد ويظل `true` بعد تطبيق دوال `sortBy`.
في Java، تعيد دوال الوصول ذات قيم التعداد الثوابت الصحيحة الأساسية: تكون `SortOrder.ASCENDING` بقيمة `0`، و`DESCENDING` بقيمة `1`، و`NATURAL` بقيمة `2`، ويكون `PivotLineType.REGULAR` بقيمة `0`، و`SUBTOTAL` بقيمة `1`، و`GRAND_TOTAL` بقيمة `2`. وتطابق الأرقام المطبوعة في المثال أدناه تلك الثوابت.
يُخزن الإعداد مع الجدول المحوري ويبقى محفوظًا بعد حفظ المصنف وإعادة تحميله.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/java/discrete-group-pivot-fields/)
- [عرض أفضل 10 أو تصفية النتائج في الجدول المحوري](/cells/ar/java/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}