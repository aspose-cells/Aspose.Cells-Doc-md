---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعرّف على كيفية فرز حقل جدول محوري في Excel تلقائيًا حسب التسميات أو الإجماليات الكلية لحقل بيانات أو قيم صف أو عمود محدد، وكيفية قراءة إعدادات الفرز التلقائي باستخدام Aspose.Cells for Python عبر .NET.
keywords: Aspose.Cells, Python عبر .NET, جدول محوري, الفرز التلقائي, PivotField, sort_by, SortOrder, sort_setting, الإجمالي الكلي, Python, جدول Excel المحوري
type: docs
weight: 110
url: /ar/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحتفظ حقل الجدول المحوري بعناصره بترتيب المصدر. يمكن لـ Aspose.Cells فرز عناصر حقل الجدول المحوري تلقائيًا عبر طرائق `PivotField.sort_by`، التي تقابل خيارات **AutoSort** في الجداول المحورية بإصدارات Excel:
- `PivotField.sort_by(SortOrder)` يرتّب العناصر حسب تسمياتها التوضيحية، وهو الفرز حسب التسمية.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` يرتّب العناصر حسب قيم حقل بيانات. مرّر قيمة `None` في معامل `cell_name` لترتيب العناصر حسب الإجماليات الكلية، أو مرّر اسم خلية موجودة داخل عمود قيم أو صف قيم لترتيبها وفق ذلك العمود أو الصف المحدد فقط.
- `PivotField.sort_setting` يتيح الوصول إلى إعداد الفرز التلقائي المطبق في هيئة كائن `PivotFieldSortSetting`.
المعامل `field_sorted_by` هو فهرس يبدأ من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر؛ لذا يشير `0` إلى الحقل الأول في منطقة البيانات، ويشير `1` إلى الحقل الثاني. توفر `SortOrder` القيم `ASCENDING` و`DESCENDING` و`NATURAL`، حيث تحافظ `NATURAL` على ترتيب المصدر للعناصر.
بعد تطبيق الفرز، استدعِ `pivot_table.calculate_data()` حتى تعكس منطقة الجدول المحوري المعروضة ترتيب العناصر الجديد. تحتفظ مجموعة `pivot_field.pivot_items` الخاصة بالحقل نفسه بترتيب المصدر؛ إذ يُعاد ترتيب الصفوف والأعمدة المعروضة فقط. ولذلك تقرأ الأمثلة أدناه الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
أُهملت `PivotField.is_auto_sort` و`PivotField.is_ascend_sort` و`PivotField.auto_sort_field` و`PivotField.non_auto_sort_default`. كما أُهمل الحِمل الزائد `sort_by(SortOrder, int)` ذو معاملين والحِمل الزائد `sort_by(SortOrder, int, PivotLineType, str)` ذو أربعة معاملات. استخدم بدلًا منهما طريقة `sort_by` ذات المعامل الواحد أو ذات المعاملات الثلاثة، إلى جانب `PivotField.sort_setting`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يكون الجدول المحوري الذي يسرد المناطق بترتيب المصدر صعب الاستعراض. يؤدي الفرز الأبجدي لحقل الصف حسب تسمياته إلى إنشاء ترتيب ثابت يمكن التنبؤ به.
- تكون تقارير المبيعات أكثر سهولة في القراءة عندما تتصدر العناصر الأعلى أداءً. يؤدي فرز حقل الصف حسب الإجماليات الكلية لحقل بيانات بترتيب تنازلي إلى نقل أكبر إجمالي إلى المقدمة.
- عندما يضع الجدول المحوري حقلًا في منطقة الأعمدة، يقتصر الترتيب المهم في كثير من الأحيان على صف واحد، مثل أرقام ربع أو منطقة محددة. يؤدي الفرز حسب صف أو عمود محدد إلى ترتيب العناصر حسب قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات الكلية.
- يمكن لسير عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي موجود عبر `PivotField.sort_setting` دون إعادة تطبيق أي فرز.

## **الفرز حسب التسمية**
يرتّب `PivotField.sort_by(SortOrder)` عناصر حقل الجدول المحوري حسب تسمياتها التوضيحية. عند تطبيقه على حقل الصف، تظهر تسميات الصفوف وفق ترتيب أبجدي تصاعدي بعد استدعاء `pivot_table.calculate_data()`.
تحتوي بيانات العينة على ثلاث مناطق بترتيب غير أبجدي في المصدر: `West` و`East` و`North`. ويُعد عمود `sales` حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل الصف حسب التسمية:
1. أنشئ الجدول المحوري للعينة باستخدام `worksheet.pivot_tables.add("=A1:C7", 1, 4)`، واستخدم كائن PivotTable الذي يُعيده الاستدعاء مباشرةً.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivot_table.calculate_data()` مرة واحدة حتى يتم إنشاء جسم الجدول المحوري.
4. استدعِ `region_field.sort_by(SortOrder.ASCENDING)` على حقل الصف.
5. استدعِ `pivot_table.calculate_data()` مرة أخرى، ثم اقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
تتغير الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن الاستدعاء `sort_by(SortOrder)` ذو المعامل الواحد يغيّر اتجاه ذلك الإعداد فقط، ولا يعيد الحقل إلى الفرز حسب التسمية. تحقق من `PivotField.sort_setting.is_sort_by_labels` لتأكيد الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` عناصر حقل الجدول المحوري حسب قيم حقل بيانات بدلًا من تسمياتها التوضيحية. عندما تكون قيمة `cell_name` هي `None`، تُرتَّب العناصر حسب الإجماليات الكلية لحقل البيانات الذي يحدده `field_sorted_by`.
تنتج بيانات العينة الإجماليات التالية للمناطق: `West` بقيمة `60` و`East` بقيمة `70` و`North` بقيمة `80`. لذلك، ينقل الفرز التنازلي حسب الإجماليات الكلية `North` إلى المقدمة.
استخدم التسلسل التالي لفرز حقل الصف حسب الإجماليات الكلية:
1. أنشئ الجدول المحوري للعينة نفسه، مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivot_table.calculate_data()` مرة واحدة حتى يتم إنشاء جسم الجدول المحوري.
3. استدعِ `region_field.sort_by(SortOrder.DESCENDING, 0, None)` حتى يرتّب حقل البيانات الموجود عند الفهرس `0` المناطق حسب إجمالياتها الكلية.
4. استدعِ `pivot_table.calculate_data()` مرة أخرى، ثم اقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
تتغير الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب التالي.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **الفرز حسب صف أو عمود محدد**
طريقة `sort_by` ذات المعاملات الثلاثة ترتّب العناصر حسب قيم عمود أو صف محدد عندما يشير `cell_name` إلى خلية داخل ذلك العمود أو الصف. تناسب أي خلية في عمود القيم حقل الصف، سواء كانت خلية داخل جسم الجدول المحوري أو خلية الإجمالي الكلي أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية. وينطبق الأمر نفسه على صف قيم عند التعامل مع حقل العمود. تستخدم الأمثلة خلية الإجمالي الكلي. أما الخلية الموجودة خارج أعمدة القيم، مثل خلية تسمية صف أو خلية خارج منطقة الجدول المحوري، فتثير `ArgumentOutOfRangeException`.
يضع نموذج العينة الآن `quarter` في منطقة الأعمدة. يبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع رؤوس الأرباع في الصف `3`، وتمتد صفوف المناطق من الصف `4` إلى الصف `6`، ويقع صف الإجمالي الكلي في الصف `7`. يحتوي العمود `G` على قيم `Q2`، مما يجعل `G7` خلية الإجمالي الكلي في عمود `Q2`.
استخدم التسلسل التالي لفرز حقل الصف حسب عمود محدد:
1. أنشئ الجدول المحوري للعينة مع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivot_table.calculate_data()` مرة واحدة حتى يتم إنشاء جسم الجدول المحوري.
3. استدعِ `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` لترتيب المناطق حسب قيم عمود `Q2`.
4. استدعِ `pivot_table.calculate_data()` مرة أخرى، ثم اقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60` و`North` بقيمة `50` و`West` بقيمة `20`، لذا ينتج الفرز التنازلي الترتيب التالي.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

يُفرز حقل العمود بالطريقة نفسها، لكن الخلية المحددة تحدد صفًا في هذه الحالة. يقع عمود الإجمالي الكلي في العمود `H`، ويقع صف `West` في الصف `4`، لذا تكون `H4` خلية الإجمالي الكلي في صف `West`. يحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذا يضع الفرز التنازلي حسب ذلك الصف `Q1` قبل `Q2`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **الحصول على إعدادات الفرز التلقائي**
يعيد `PivotField.sort_setting` إعداد الفرز التلقائي المطبق حاليًا على الحقل في هيئة كائن `PivotFieldSortSetting`. وتوضح أعضاؤه طريقة فرز الحقل:
- يعيد `sort_type` اتجاه الفرز الذي تحدده `SortOrder`، مثل `SortOrder.ASCENDING` أو `SortOrder.DESCENDING`. ويبلغ الحقل الجديد `SortOrder.NATURAL`، وهي قيمة تحافظ على ترتيب المصدر للعناصر.
- يعيد `is_sort_by_labels` القيمة `True` عندما تُرتَّب العناصر حسب تسمياتها التوضيحية.
- يعيد `sort_by` الفهرس الذي يبدأ من الصفر لحقل البيانات الذي تُستخدم قيمه لترتيب العناصر، أو `-1` عندما يُفرز الحقل حسب التسميات.
- يعيد `cell` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو `None` في عمليات الفرز حسب التسمية والإجماليات الكلية.
- يعيد `line_type_sorted_by` القيمة `PivotLineType.GRAND_TOTAL` عندما تُرتَّب العناصر حسب الإجماليات الكلية، والقيمة `PivotLineType.REGULAR` عندما تُرتَّب حسب صف أو عمود محدد. ويعرض الفرز حسب التسمية القيمة `PivotLineType.GRAND_TOTAL` أيضًا، لذا يكون `is_sort_by_labels` هو العضو الذي يميّز بين الأوضاع.
- يعيد `is_simple_sort` القيمة `True` للحقل الجديد، ويظل `True` بعد تطبيق طرائق `sort_by`.
عند طباعتها، تعيد الأعضاء ذات قيم التعداد قيمها الصحيحة: قيمة `SortOrder.ASCENDING` هي `0`، وقيمة `SortOrder.DESCENDING` هي `1`، وقيمة `SortOrder.NATURAL` هي `2`، وقيمة `PivotLineType.REGULAR` هي `0`، وقيمة `PivotLineType.SUBTOTAL` هي `1`، وقيمة `PivotLineType.GRAND_TOTAL` هي `2`. تقابل الأرقام المطبوعة في المثال أدناه هذه الثوابت.
يُخزن الإعداد مع الجدول المحوري ويبقى ساريًا بعد حفظ المصنف وإعادة تحميله.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/python-net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/python-net/discrete-group-pivot-fields/)
- [إظهار أفضل 10 أو تصفيتها في الجدول المحوري](/cells/ar/python-net/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}