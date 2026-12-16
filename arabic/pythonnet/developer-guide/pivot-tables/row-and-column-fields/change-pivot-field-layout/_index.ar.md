---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلّم كيفية تغيير تخطيطات حقول الصفوف المتداخلة في الجدول المحوري باستخدام Aspose.Cells for Python via .NET، بما في ذلك النماذج الهرمي والمضغوط والجدولي، ومجاميع الجدول المحوري الفرعية القابلة للتهيئة.
keywords: Aspose.Cells, Python via .NET, جدول محوري, حقل الجدول المحوري, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, النموذج الهرمي, النموذج المضغوط, النموذج الجدولي, المجاميع الفرعية
type: docs
weight: 130
url: /ar/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عند وضع حقلين أو أكثر في منطقة الصفوف في الجدول المحوري، مثل `region` فوق `quarter`، تظهر عناصر الحقل الداخلي متداخلة تحت عناصر الحقل الخارجي. جرى التحقق من القيم الافتراضية والنتائج المعروضة في هذه الصفحة باستخدام Aspose.Cells for Python via .NET 26.11.
تتحكم Aspose.Cells في هذا التداخل من خلال ثلاث خصائص `bool` قابلة للقراءة والكتابة في `PivotField` الخارجي. تقابل هذه الخصائص الخيارات التالية ضمن علامة التبويب **التخطيط والطباعة** في مربع حوار إعدادات الحقل في Excel:
- `show_in_outline_form`: **إظهار تسميات العناصر في النموذج الهرمي**
- `show_in_compact_form`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `show_subtotal_at_top`: **إظهار المجاميع الفرعية في أعلى المجموعة**
- **`PivotField.show_in_outline_form`**
  - هذه خاصية `bool` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في الجدول المحوري الذي تم إنشاؤه حديثًا.
  - يؤدي تعيينها إلى `false` إلى إيقاف التخطيط الهرمي وإنتاج التخطيط الجدولي.
  - في التخطيط الجدولي، يشارك أول عنصر متداخل الصف نفسه مع التسمية الخارجية، ولا تتكرر التسمية الخارجية في صفوف التفاصيل التالية، وتنتهي كل مجموعة بصف مجموع فرعي منفصل مثل `West Total`.
- **`PivotField.show_in_compact_form`**
  - هذه خاصية `bool` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في الجدول المحوري الذي تم إنشاؤه حديثًا.
  - ما دامت الخاصية `true`، تظهر تسميات الحقل المتداخل في العمود نفسه المستخدم لتسميات الحقل الخارجي.
  - يؤدي تعيينها إلى `false` إلى تخصيص عمود للحقل المتداخل، ما ينتج النموذج الهرمي غير المضغوط.
  - النموذج المضغوط هو وضع فرعي للتخطيط الهرمي. لذلك، يؤثر `show_in_compact_form` على العرض فقط ما دامت `show_in_outline_form` بقيمة `true`.
- **`PivotField.show_subtotal_at_top`**
  - هذه خاصية `bool` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في الجدول المحوري الذي تم إنشاؤه حديثًا.
  - عندما تكون بقيمة `true`، يظهر المجموع الفرعي للعنصر الخارجي في صف العنصر نفسه أعلى مجموعته.
  - يؤدي تعيينها إلى `false` إلى وضع المجموع الفرعي بعد صفوف تفاصيل المجموعة في صف منفصل، ويُسمّى هذا الصف باسم العنصر متبوعًا بكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الخصائص الثلاث. يؤثر `show_in_compact_form` على العرض فقط عندما تكون `show_in_outline_form` بقيمة `true`، ويعرض التخطيط الجدولي الناتج عن `show_in_outline_form = false` صفوف المجاميع الفرعية أسفل مجموعاتها، أيًا كانت قيمة `show_subtotal_at_top`.
{{% /alert %}}

طبّق هذه الخصائص على حقل الصف الخارجي، أي الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير أي خاصية، استدعِ `pivot_table.calculate_data()` ليُعكس التخطيط الجديد في نطاق الجدول المحوري المعروض. تُخزَّن قيم الخصائص في تعريف PivotTable وتظل كما هي بعد حفظ المصنف وإعادة تحميله.
توفر Aspose.Cells أيضًا الاختصارات التالية، دون معاملات، لتطبيق الإعدادات على الجدول المحوري بأكمله:
- `pivot_table.show_in_compact_form()` تضبط `show_in_outline_form` و`show_in_compact_form` على `true` في كل حقل صف.
- `pivot_table.show_in_outline_form()` تضبط `show_in_outline_form` على `true` و`show_in_compact_form` على `false` في كل حقل صف.
- `pivot_table.show_in_tabular_form()` تضبط الخاصيتين على `false` في كل حقل صف.
`show_in_tabular_form()` هي طريقة في `PivotTable`. للوصول إلى التخطيط الجدولي لحقل واحد، اضبط خاصية `show_in_outline_form` الخاصة به على `false`.

## **سيناريوهات الاستخدام المحتملة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يحتوي على عدة حقول صفوف متداخلة عريضًا في النموذج الهرمي لأن كل حقل يشغل عمودًا. يحافظ النموذج المضغوط على تسميات الصفوف في عمود واحد ويوفّر المساحة الأفقية.
- **إنتاج قائمة جدولية:** تفضّل بعض القرّاء قائمة يبدأ فيها كل مجموعة بالتسمية الخارجية وأول عنصر داخلي جنبًا إلى جنب، ثم تتابع صفوف التفاصيل المتبقية، وتنتهي بصف مجموع فرعي منفصل. ينتج تعطيل التخطيط الهرمي هذه النتيجة.
- **إنشاء تقارير بأسلوب المحاسبة:** قد تحتاج التقارير المحاسبية إلى أن يأتي كل مجموع فرعي بعد صفوف التفاصيل الخاصة بمجموعته. يؤدي تعيين `show_subtotal_at_top` على `false` إلى نقل كل مجموع فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
يتحكم `PivotField.show_in_compact_form` في ما إذا كانت تسميات الحقل المتداخل تستخدم عمود الحقل الخارجي نفسه. يبدأ الجدول المحوري الذي تم إنشاؤه بواسطة Aspose.Cells في النموذج المضغوط.
1. أنشئ مصنف العينة والجدول المحوري.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، و`sales` إلى منطقة البيانات، ثم استدعِ `pivot_table.calculate_data()`.
3. اقرأ التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. اضبط `show_in_compact_form` على `false` في `pivot_table.row_fields[0]`، ثم استدعِ `pivot_table.calculate_data()` مرة أخرى.
5. اقرأ التخطيط الهرمي واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- يحتوي `E2` على `Row Labels`.
- يحتوي `E4` على `Q1`.
- يحتوي `F3` على `60`.
- تقع تسمية الربع في العمود E مع تسميات المناطق، بينما تشغل القيم العمود F.
- يبلغ نطاق الجدول المحوري المعروض `E2:F12`.
بعد ضبط `show_in_compact_form` على `false`، تنتقل التسميات المتداخلة إلى عمود خاص بها، مع بقاء التخطيط الهرمي مفعّلًا. يصبح التخطيط كما يلي:
- يحتوي `F2` على `quarter`.
- يحتوي `F4` على `Q1`.
- يحتوي `G3` على `60`.
- تقع التسميات المتداخلة الآن في العمود F، بينما تقع القيم في العمود G.
- يتسع نطاق الجدول المحوري المعروض إلى `E2:G12`.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **تعطيل التخطيط الهرمي**
يتحكم `PivotField.show_in_outline_form` في ما إذا كان الحقل يستخدم التخطيط الهرمي. يؤدي ضبطه على `false` إلى إيقاف هذا التخطيط وإنتاج ترتيب جدولي:
- يشارك أول عنصر متداخل الصف نفسه مع التسمية الخارجية.
- لا تتكرر التسمية الخارجية في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف مجموع فرعي منفصل.
- لا يؤثر `show_in_compact_form` في العرض عندما تكون `show_in_outline_form` بقيمة `false`، لذلك يترك المثال قيمتها الافتراضية.
1. أعد إنشاء الجدول المحوري للعينة من الصفر.
2. اضبط `show_in_outline_form` على `false` في `pivot_table.row_fields[0]` واستدعِ `pivot_table.calculate_data()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يبلغ نطاق التخطيط الجدولي `E2:G12`، وتظهر رؤوسه على النحو التالي: `Row Labels` في `E2`، و`quarter` في `F2`، و`Sum of sales` في `G2`.
تقع مجموعة `West` في الصفوف 3–5:
- قيمة `E3` هي `West`، وقيمة `F3` هي `Q1`، وقيمة `G3` هي `40`.
- قيمة `F4` هي `Q2` وقيمة `G4` هي `20`. ولا تظهر تسمية المنطقة في الصف 4.
- قيمة `E5` هي `West Total` وقيمة `G5` هي `60`.
تقع مجموعة `East` في الصفوف 6–8:
- قيمة `E6` هي `East`، وقيمة `F6` هي `Q1`، وقيمة `G6` هي `10`.
- قيمة `F7` هي `Q2` وقيمة `G7` هي `60`.
- قيمة `E8` هي `East Total` وقيمة `G8` هي `70`.
تقع مجموعة `North` في الصفوف 9–11:
- قيمة `E9` هي `North`، وقيمة `F9` هي `Q1`، وقيمة `G9` هي `30`.
- قيمة `F10` هي `Q2` وقيمة `G10` هي `50`.
- قيمة `E11` هي `North Total` وقيمة `G11` هي `80`.
قيمة `E12` هي `Grand Total` وقيمة `G12` هي `210`. تظهر صفوف المجاميع الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط، أيًا كانت قيمة `show_subtotal_at_top`.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **إظهار المجاميع الفرعية أسفل صفوف التفاصيل**
يتحكم `PivotField.show_subtotal_at_top` في موضع المجموع الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي تكون الخاصية `true`، ويظهر المجموع الفرعي للمنطقة في صف المنطقة نفسه أعلى مجموعتها. عندما تكون الخاصية `false`، يحتفظ صف المنطقة بتسميته ومن دون قيمة، تليه صفوف التفاصيل، وتنتهي المجموعة بصف منفصل مثل `West Total`.
1. أنشئ الجدول المحوري للعينة من الصفر واستدعِ `pivot_table.calculate_data()`.
2. اطبع `region_field.show_subtotal_at_top` واقرأ `F3` لعرض تخطيط المجموع الفرعي العلوي الافتراضي.
3. اضبط `region_field.show_subtotal_at_top` على `false` واستدعِ `pivot_table.calculate_data()` مرة أخرى.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `pivot_table.row_fields[0]` مرة أخرى، واقرأ `show_subtotal_at_top` لبيان أن الإعداد مخزن في PivotTable.
قبل التغيير، يبلغ نطاق الجدول المحوري `E2:F12`:
- قيمة `E3` هي `West` وقيمة `F3` هي `60`.
- قيمة `E4` هي `Q1` وقيمة `F4` هي `40`.
- قيمة `E5` هي `Q2` وقيمة `F5` هي `20`.
- قيمة `E6` هي `East`.
بعد التغيير، يبلغ نطاق الجدول المحوري `E2:F15`:
- تظل `E3` على القيمة `West`، لكن الخلية `F3` فارغة.
- قيمة `E4` هي `Q1` والقيمة `F4` هي `40`.
- قيمة `E5` هي `Q2` والقيمة `F5` هي `20`.
- قيمة `E6` هي `West Total` والقيمة `F6` هي `60`.
- تقع مجموعة `East` في الصفوف 7–10، ويظهر `East Total` بالقيمة `70` في الصف 10.
- تقع مجموعة `North` في الصفوف 11–14، ويظهر `North Total` بالقيمة `80` في الصف 14.
- قيمة `E15` هي `Grand Total` وقيمة `F15` هي `210`.
تقع صفوف المجاميع الفرعية المنفصلة أسفل كل مجموعة. يصبح نطاق الجدول المحوري أطول بثلاثة صفوف لأن كل مجموعة من مجموعات المناطق الثلاث تكتسب صف مجموع فرعي منفصل.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/python-net/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/python-net/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيها](/cells/ar/python-net/expand-and-collapse-pivot-field-items/)
- [تجميع الحقول في الجدول المحوري](/cells/ar/python-net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقل الجدول المحوري](/cells/ar/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}