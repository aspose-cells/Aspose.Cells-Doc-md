---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلّم كيفية الفرز التلقائي لحقل محوري في جدول محوري في Excel حسب التسميات، أو حسب الإجماليات الكلية لحقل بيانات، أو حسب قيم صف أو عمود محدد، وكيفية قراءة إعدادات الفرز التلقائي باستخدام Aspose.Cells for Python عبر Java.
keywords: Aspose.Cells, Python عبر Java, جدول محوري, الفرز التلقائي, PivotField, sortBy, SortOrderType, getSortSetting, الإجمالي الكلي, Python, جدول محوري في Excel
type: docs
weight: 110
url: /ar/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحافظ الحقل المحوري على عناصره وفق ترتيب المصدر. يمكن لـ Aspose.Cells فرز عناصر الحقل المحوري تلقائيًا عبر طرائق `PivotField.sortBy`، التي تقابل خيارات **AutoSort** في `PivotTable` بملفات Excel:
- `PivotField.sortBy(SortOrderType)` يرتّب العناصر حسب تسمياتها، وهو الفرز حسب التسمية.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` يرتّب العناصر حسب قيم حقل بيانات. مرّر `None` كقيمة للمعامل `cellName` لترتيب العناصر حسب الإجماليات الكلية، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيب العناصر حسب ذلك العمود أو ذلك الصف فقط.
- `PivotField.getSortSetting()` يقرأ إعداد الفرز التلقائي المطبق في صورة كائن `PivotFieldSortSetting`.
يمثل `fieldSortedBy` الفهرس بدءًا من الصفر لحقل البيانات الذي تُرتَّب العناصر وفق قيمه، لذا يشير `0` إلى الحقل الأول في منطقة البيانات ويشير `1` إلى الثاني. توفر `SortOrderType` القيم `ASCENDING` و`DESCENDING` و`NATURAL`، حيث يحافظ `NATURAL` على ترتيب المصدر.
بعد تطبيق الفرز، استدعِ `PivotTable.calculateData()` حتى تعكس منطقة `PivotTable` المعروضة ترتيب العناصر الجديد. تحتفظ مجموعة `PivotField.getPivotItems()` الخاصة بالحقل نفسه بترتيب المصدر؛ إذ يُعاد ترتيب الصفوف والأعمدة المعروضة فقط، ولهذا تقرأ الأمثلة أدناه الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
`PivotField.isAutoSort()` و`PivotField.isAscendSort()` و`PivotField.getAutoSortField()` و`PivotField.getNonAutoSortDefault()` مهجورة. كما أن الحمل الزائد `sortBy(SortOrderType, int)` ذي المعاملين والحمل الزائد `sortBy(SortOrderType, int, PivotLineType, String)` ذي المعاملات الأربعة مهجوران. استخدم طريقة `sortBy` ذات المعامل الواحد وطريقة `sortBy` ذات المعاملات الثلاثة مع `PivotField.getSortSetting()`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب فحص جدول محوري يسرد المناطق وفق ترتيب المصدر. ويؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى ترتيب ثابت يمكن التنبؤ به.
- تكون تقارير المبيعات أكثر وضوحًا عندما تظهر أفضل الجهات أداءً في المقدمة. ويؤدي الفرز التنازلي لحقل الصف حسب الإجماليات الكلية لحقل بيانات إلى نقل الإجمالي الأكبر إلى المقدمة.
- عندما يضع الجدول المحوري حقلًا في منطقة الأعمدة، يقتصر الترتيب المهم في كثير من الأحيان على صف واحد، مثل أرقام ربع واحد أو منطقة واحدة. ويرتب الفرز حسب صف أو عمود محدد العناصر وفق قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات الكلية.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي موجود عبر `PivotField.getSortSetting()` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يرتّب `PivotField.sortBy(SortOrderType)` عناصر الحقل المحوري حسب تسمياتها. وعند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `PivotTable.calculateData()`.
تتضمن بيانات العينة ثلاث مناطق لا يتبع ترتيب مصدرها الترتيب الأبجدي: `West` و`East` و`North`. وعمود `sales` هو حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ الجدول المحوري النموذجي باستخدام `worksheet.getPivotTables().add("=A1:C7", 1, 4)` واستخدم كائن `PivotTable` الذي تم إرجاعه مباشرة.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.calculateData()` مرة واحدة لإنشاء متن الجدول المحوري.
4. استدعِ `regionField.sortBy(SortOrderType.ASCENDING)` على حقل الصف.
5. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تغيّرت الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن الاستدعاء `sortBy(SortOrderType)` ذي المعامل الواحد يغيّر اتجاه هذا الإعداد فقط؛ ولا يعيد الحقل إلى الفرز حسب التسمية. تحقق من `PivotField.getSortSetting().isSortByLabels()` للتأكد من الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` عناصر الحقل المحوري حسب قيم حقل بيانات بدلًا من تسمياتها. عندما تكون `cellName` بقيمة `None`، تُرتَّب العناصر حسب الإجماليات الكلية لحقل البيانات الذي يحدده `fieldSortedBy`.
تنتج بيانات العينة إجماليات المناطق `West` بقيمة `60` و`East` بقيمة `70` و`North` بقيمة `80`. لذلك، ينقل الفرز التنازلي حسب الإجماليات الكلية `North` إلى المقدمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات الكلية:
1. أنشئ الجدول المحوري النموذجي نفسه مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.calculateData()` مرة واحدة لإنشاء متن الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` ليرتّب المناطق حسب إجمالياتها الكلية باستخدام حقل البيانات الموجود عند الفهرس `0`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تغيّرت الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب التالي.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **الفرز حسب صف أو عمود محدد**
الحمل الزائد ذو المعاملات الثلاثة يرتّب العناصر حسب قيم عمود محدد أو صف واحد عندما يشير `cellName` إلى خلية داخل ذلك العمود أو الصف. ويمكن استخدام أي خلية من عمود القيم مع حقل الصف، سواء كانت خلية في المتن أو خلية الإجمالي الكلي أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية؛ وينطبق الأمر نفسه على صف القيم مع حقل العمود. تستخدم الأمثلة خلية الإجمالي الكلي. أما الخلية الواقعة خارج أعمدة القيم، مثل خلية تسمية صف أو خلية خارج منطقة الجدول المحوري، فتُطلق استثناء `IllegalArgumentException`.
يضع الجدول المحوري النموذجي الآن `quarter` في منطقة الأعمدة. ويبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتشغل صفوف المناطق الصفوف `4` إلى `6`، ويكون صف الإجمالي الكلي هو الصف `7`. ويحتوي العمود `G` على قيم `Q2`، ما يجعل `G7` خلية الإجمالي الكلي لعمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ الجدول المحوري النموذجي مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.calculateData()` مرة واحدة لإنشاء متن الجدول المحوري.
3. استدعِ `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60` و`North` بقيمة `50` و`West` بقيمة `20`، لذلك ينتج الفرز التنازلي الترتيب التالي.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

يُفرز حقل العمود بالطريقة نفسها، باستثناء أن الخلية المحددة تحدد صفًا. وعمود الإجمالي الكلي هو العمود `H`، وصف `West` هو الصف `4`، لذا تكون `H4` خلية الإجمالي الكلي لصف `West`. ويحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذلك يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **الحصول على إعدادات الفرز التلقائي**
يُعيد `PivotField.getSortSetting()` إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتُظهر خصائص الكائن كيفية فرز الحقل:
- يعيد `getSortType()` اتجاه `SortOrderType`، مثل `ASCENDING` أو `DESCENDING`. ويُبلّغ الحقل الجديد عن `NATURAL`، وهو خيار يحافظ على ترتيب المصدر.
- يعيد `isSortByLabels()` القيمة `True` عندما تُفرز العناصر حسب تسمياتها.
- يعيد `getSortBy()` الفهرس بدءًا من الصفر لحقل البيانات الذي تُرتَّب العناصر وفق قيمه، أو `-1` عندما يُفرز الحقل حسب التسميات.
- يعيد `getCell()` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو `None` في عمليات الفرز حسب التسمية والإجماليات الكلية.
- يعيد `getLineTypeSortedBy()` القيمة `PivotLineType.GRAND_TOTAL` عندما تُرتب العناصر حسب الإجماليات الكلية والقيمة `PivotLineType.REGULAR` عندما تُرتب حسب صف أو عمود محدد. كما تُبلّغ عملية الفرز حسب التسمية عن `PivotLineType.GRAND_TOTAL` أيضًا، لذا يكون `isSortByLabels()` هو العضو الذي يميز بين الأوضاع.
- يعيد `isSimpleSort()` القيمة `True` للحقل الجديد وتظل القيمة `True` بعد تطبيق طرائق `sortBy`.
يُحفظ الإعداد مع الجدول المحوري ويبقى ساريًا بعد حفظ المصنف وإعادة تحميله.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/python-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/python-java/discrete-group-pivot-fields/)
- [عرض أفضل 10 أو تصفية النتائج في الجدول المحوري](/cells/ar/python-java/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}