---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلّم كيفية تغيير تخطيطات حقول الصف المتداخلة في PivotTable باستخدام Aspose.Cells for Python via Java، مع دعم النموذج التفصيلي والنموذج المضغوط والنموذج الجدولي وإجماليات فرعية قابلة للتهيئة في الجدول المحوري.
keywords: Aspose.Cells, Python via Java, جدول محوري, حقل محوري, showInOutlineForm, showInCompactForm, showSubtotalAtTop, نموذج تفصيلي, نموذج مضغوط, نموذج جدولي, إجماليات فرعية
type: docs
weight: 130
url: /ar/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عند وضع حقلين أو أكثر في منطقة الصفوف في PivotTable، مثل `region` فوق `quarter`، تتداخل عناصر الحقل الداخلي تحت عناصر الحقل الخارجي. جرى التحقق من القيم الافتراضية والنتائج المعروضة في هذه الصفحة باستخدام Aspose.Cells for Python via Java 26.11.
تتحكم Aspose.Cells في هذا التداخل من خلال ثلاث خصائص `boolean` قابلة للقراءة والكتابة في `PivotField` الخارجي. تقابل هذه الخصائص الخيارات التالية ضمن علامة التبويب **التخطيط والطباعة** في مربع حوار إعدادات الحقل في Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **إظهار تسميات العناصر في النموذج التفصيلي**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **إظهار الإجماليات الفرعية أعلى المجموعة**
- **`PivotField.getShowInOutlineForm()` و`PivotField.setShowInOutlineForm(...)`**
  - هذه هي أعضاء `boolean` الخاصة بالقراءة والكتابة.
  - القيمة الافتراضية لـ `getShowInOutlineForm()` هي `true` في PivotTable الذي أُنشئ حديثًا.
  - يؤدي استدعاء `setShowInOutlineForm(false)` إلى تعطيل التخطيط التفصيلي وإنتاج التخطيط الجدولي.
  - في التخطيط الجدولي، يتشارك أول عنصر متداخل صفه مع التسمية الخاصة بالحقل الخارجي، ولا تتكرر هذه التسمية في صفوف التفاصيل التالية، وتنتهي كل مجموعة بصف إجمالي فرعي منفصل مثل `West Total`.
- **`PivotField.getShowInCompactForm()` و`PivotField.setShowInCompactForm(...)`**
  - هذه هي أعضاء `boolean` الخاصة بالقراءة والكتابة.
  - القيمة الافتراضية لـ `getShowInCompactForm()` هي `true` في PivotTable الذي أُنشئ حديثًا.
  - أثناء كون الخاصية `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تظهر فيه تسميات الحقل الخارجي.
  - يؤدي استدعاء `setShowInCompactForm(false)` إلى منح الحقل المتداخل عمودًا خاصًا به، مما ينتج النموذج التفصيلي غير المضغوط.
  - النموذج المضغوط وضع فرعي من التخطيط التفصيلي. لذلك، يؤثر `getShowInCompactForm()` في العرض فقط ما دام `getShowInOutlineForm()` يظل `true`.
- **`PivotField.getShowSubtotalAtTop()` و`PivotField.setShowSubtotalAtTop(...)`**
  - هذه هي أعضاء `boolean` الخاصة بالقراءة والكتابة.
  - القيمة الافتراضية لـ `getShowSubtotalAtTop()` هي `true` في PivotTable الذي أُنشئ حديثًا.
  - عندما تكون `true`، يظهر الإجمالي الفرعي للعنصر الخارجي في صف العنصر نفسه أعلى مجموعته.
  - يؤدي استدعاء `setShowSubtotalAtTop(false)` إلى وضع الإجمالي الفرعي بعد صفوف تفاصيل المجموعة في صف منفصل يحمل اسم العنصر متبوعًا بالكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الخصائص الثلاث. يؤثر `getShowInCompactForm()` في العرض فقط ما دام `getShowInOutlineForm()` يساوي `true`، ويعرض التخطيط الجدولي الذي ينتجه `setShowInOutlineForm(false)` صفوف الإجماليات الفرعية أسفل مجموعاتها بغض النظر عن قيمة `getShowSubtotalAtTop()`.
{{% /alert %}}

طبّق هذه الخصائص على حقل الصف الخارجي، أي الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير خاصية، استدعِ `PivotTable.calculateData()` بحيث يعكس نطاق PivotTable المعروض التخطيط الجديد. تُخزن قيم الخصائص في تعريف PivotTable وتظل كما هي بعد حفظ المصنف وإعادة تحميله.
توفر Aspose.Cells أيضًا اختصارات التالية للجدول بالكامل دون معاملات:
- `PivotTable.showInCompactForm()` يفعّل النموذج التفصيلي والنموذج المضغوط لكل حقل صف.
- `PivotTable.showInOutlineForm()` يفعّل النموذج التفصيلي ويعطل النموذج المضغوط لكل حقل صف.
- `PivotTable.showInTabularForm()` يعطل كليهما لكل حقل صف.
`showInTabularForm()` هي طريقة في `PivotTable`. أما الحقل المفرد، فيُستخدم له التخطيط الجدولي من خلال استدعاء `setShowInOutlineForm(false)` على ذلك الحقل.

## **سيناريوهات الاستخدام المحتملة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يحتوي على عدة حقول صفوف متداخلة واسعًا في النموذج التفصيلي لأن كل حقل يشغل عمودًا. يحافظ النموذج المضغوط على تسميات الصفوف في عمود واحد ويوفر مساحة أفقية.
- **إنتاج قائمة جدولية:** يفضل بعض القراء القوائم التي تبدأ فيها كل مجموعة بالتسمية الخارجية وأول عنصر داخلي جنبًا إلى جنب، ثم تستمر بصفوف التفاصيل المتبقية، وتنتهي بصف إجمالي فرعي منفصل. ينتج تعطيل التخطيط التفصيلي هذه النتيجة.
- **إنشاء تقارير بنمط المحاسبة:** قد يحتاج تقرير المحاسبة إلى أن يتبع كل إجمالي فرعي صفوف التفاصيل الخاصة بمجموعته. ينقل استدعاء `setShowSubtotalAtTop(false)` كل إجمالي فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
يتحكم `PivotField.getShowInCompactForm()` في ما إذا كانت تسميات الحقل المتداخل تتشارك عمود الحقل الخارجي. يبدأ PivotTable الذي أُنشئ بواسطة Aspose.Cells في النموذج المضغوط.
1. أنشئ مصنف العينة وPivotTable.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، وأضف `sales` إلى منطقة البيانات، واستدعِ `calculateData()`.
3. اقرأ التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. استدعِ `setShowInCompactForm(false)` على `pivotTable.getRowFields().get(0)`، ثم استدعِ `calculateData()` مجددًا.
5. اقرأ التخطيط التفصيلي واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- يحتوي `E2` على `Row Labels`.
- يحتوي `E4` على `Q1`.
- يحتوي `F3` على `60`.
- تتشارك تسمية الربع العمود E مع تسميات المناطق، بينما تشغل القيم العمود F.
- تشغل منطقة الجدول المحوري المعروضة `E2:F12`.
بعد استدعاء `setShowInCompactForm(false)`، تنتقل التسميات المتداخلة إلى عمود خاص بها، مع بقاء التخطيط التفصيلي مفعّلًا. يصبح التخطيط كما يلي:
- يحتوي `F2` على `quarter`.
- يحتوي `F4` على `Q1`.
- يحتوي `G3` على `60`.
- تشغل التسميات المتداخلة الآن العمود F، بينما تشغل القيم العمود G.
- تتوسع منطقة الجدول المحوري المعروضة إلى `E2:G12`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **تعطيل التخطيط التفصيلي**
يتحكم `PivotField.getShowInOutlineForm()` في ما إذا كان الحقل يستخدم التخطيط التفصيلي. يؤدي استدعاء `setShowInOutlineForm(false)` إلى تعطيل هذا التخطيط وإنتاج ترتيب جدولي:
- يتشارك أول عنصر متداخل صفه مع التسمية الخارجية.
- لا تتكرر التسمية الخارجية في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف إجمالي فرعي منفصل.
- لا يكون لـ `getShowInCompactForm()` أي تأثير ما دام `getShowInOutlineForm()` يساوي `false`، لذلك يترك المثال القيمة الافتراضية له.
1. أنشئ PivotTable النموذجي نفسه من البداية.
2. استدعِ `setShowInOutlineForm(false)` على `pivotTable.getRowFields().get(0)` واستدعِ `calculateData()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يشغل التخطيط الجدولي `E2:G12`. وتتمثل رؤوسه في `Row Labels` في `E2` و`quarter` في `F2` و`Sum of sales` في `G2`.
تشغل مجموعة `West` الصفوف 3–5:
- تقع `West` في `E3`، و`Q1` في `F3`، و`40` في `G3`.
- تقع `Q2` في `F4` و`20` في `G4`. تسمية المنطقة غائبة عن الصف 4.
- تقع `West Total` في `E5` و`60` في `G5`.
تشغل مجموعة `East` الصفوف 6–8:
- تقع `East` في `E6`، و`Q1` في `F6`، و`10` في `G6`.
- تقع `Q2` في `F7` و`60` في `G7`.
- تقع `East Total` في `E8` و`70` في `G8`.
تشغل مجموعة `North` الصفوف 9–11:
- تقع `North` في `E9`، و`Q1` في `F9`، و`30` في `G9`.
- تقع `Q2` في `F10` و`50` في `G10`.
- تقع `North Total` في `E11` و`80` في `G11`.
تقع `Grand Total` في `E12` و`210` في `G12`. تظهر صفوف الإجماليات الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط بغض النظر عن قيمة `getShowSubtotalAtTop()`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **إظهار الإجماليات الفرعية أسفل صفوف التفاصيل**
يتحكم `PivotField.getShowSubtotalAtTop()` في موضع الإجمالي الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي تكون الخاصية `true`، ويظهر الإجمالي الفرعي للمنطقة في صف المنطقة نفسه أعلى مجموعتها. عندما تكون الخاصية `false`، يحتفظ صف المنطقة بتسميته لكنه لا يحمل أي قيمة، تلي ذلك صفوف التفاصيل، وينهي صف منفصل مثل `West Total` المجموعة.
1. أنشئ PivotTable النموذجي من البداية واستدعِ `calculateData()`.
2. اطبع `regionField.getShowSubtotalAtTop()` واقرأ `F3` لعرض التخطيط الافتراضي الذي تظهر فيه الإجماليات الفرعية أعلى المجموعة.
3. استدعِ `setShowSubtotalAtTop(false)` على `regionField` واستدعِ `calculateData()` مجددًا.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `getRowFields().get(0)` مجددًا، واقرأ `getShowSubtotalAtTop()` لعرض أن الإعداد مخزن في PivotTable.
قبل التغيير، تشغل منطقة الجدول المحوري `E2:F12`:
- تحتوي `E3` على `West` وتحتوي `F3` على `60`.
- تحتوي `E4` على `Q1` وتحتوي `F4` على `40`.
- تحتوي `E5` على `Q2` وتحتوي `F5` على `20`.
- تحتوي `E6` على `East`.
بعد التغيير، تشغل منطقة الجدول المحوري `E2:F15`:
- يظل `E3` يحتوي على `West`، لكن `F3` فارغ.
- تحتوي `E4` على `Q1` وتحتوي `F4` على `40`.
- تحتوي `E5` على `Q2` وتحتوي `F5` على `20`.
- تحتوي `E6` على `West Total` وتحتوي `F6` على `60`.
- تشغل مجموعة `East` الصفوف 7–10 وتنتهي بـ `East Total` و`70` في الصف 10.
- تشغل مجموعة `North` الصفوف 11–14 وتنتهي بـ `North Total` و`80` في الصف 14.
- تحتوي `E15` على `Grand Total` وتحتوي `F15` على `210`.
تقع صفوف الإجماليات الفرعية المنفصلة في أسفل كل مجموعة. تصبح منطقة الجدول المحوري أطول بثلاثة صفوف لأن كل مجموعة من المجموعات الإقليمية الثلاث تكتسب صف إجمالي فرعي منفصل.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/python-java/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/python-java/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيّها](/cells/ar/python-java/expand-and-collapse-pivot-field-items/)
- [تجميع حقول الجدول المحوري في الجدول المحوري](/cells/ar/python-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المتقطع لعناصر حقل الجدول المحوري](/cells/ar/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}