---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلّم كيفية تغيير تخطيطات حقول الصف المتداخلة في PivotTable باستخدام Aspose.Cells for Java، من خلال النموذج التفصيلي والنموذج المضغوط والنموذج الجدولي والمجاميع الفرعية القابلة للتهيئة للجداول المحورية.
keywords: Aspose.Cells, Aspose.Cells for Java, جدول محوري, حقل محوري, showInOutlineForm, showInCompactForm, showSubtotalAtTop, نموذج تفصيلي, نموذج مضغوط, نموذج جدولي, مجاميع فرعية
type: docs
weight: 130
url: /ar/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عندما يوضع حقلان أو أكثر في منطقة الصفوف في PivotTable، مثل وضع `region` فوق `quarter`، تظهر عناصر الحقل الداخلي متداخلة ضمن عناصر الحقل الخارجي. جرى التحقق من القيم الافتراضية والنتائج المعروضة في هذه الصفحة في Aspose.Cells for Java 26.11.
تتيح Aspose.Cells التحكم في هذا التداخل من خلال ثلاث خصائص `boolean` قابلة للقراءة والكتابة في `PivotField` الخارجي. تتيح Java الوصول إلى هذه الخصائص من خلال طرائق القراءة والكتابة. تتوافق هذه الخصائص مع الخيارات التالية في علامة التبويب **التخطيط والطباعة** داخل مربع حوار إعدادات الحقل في Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **إظهار تسميات العناصر في النموذج التفصيلي**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **إظهار المجاميع الفرعية في أعلى المجموعة**
- **`PivotField.getShowInOutlineForm()` و `PivotField.setShowInOutlineForm(boolean)`**
  - هذه خاصية `boolean` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في PivotTable الذي أُنشئ حديثًا.
  - عند ضبطها على `false`، يُعطَّل التخطيط التفصيلي وينتج التخطيط الجدولي.
  - في التخطيط الجدولي، يشارك أول عنصر متداخل صفه مع التسمية الخارجية، ولا تتكرر التسمية الخارجية في صفوف التفاصيل التالية، وتنتهي كل مجموعة بصف مجموع فرعي منفصل مثل `West Total`.
- **`PivotField.getShowInCompactForm()` و `PivotField.setShowInCompactForm(boolean)`**
  - هذه خاصية `boolean` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في PivotTable الذي أُنشئ حديثًا.
  - عندما تكون الخاصية `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تظهر فيه تسميات الحقل الخارجي.
  - عند ضبطها على `false`، يُخصص عمود للحقل المتداخل، مما ينتج نموذجًا تفصيليًا غير مضغوط.
  - النموذج المضغوط هو وضع فرعي من التخطيط التفصيلي. لذلك، يؤثر `getShowInCompactForm()` في العرض فقط عندما تُرجع `getShowInOutlineForm()` القيمة `true`.
- **`PivotField.getShowSubtotalAtTop()` و `PivotField.setShowSubtotalAtTop(boolean)`**
  - هذه خاصية `boolean` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` في PivotTable الذي أُنشئ حديثًا.
  - عندما تكون `true`، يظهر المجموع الفرعي للعنصر الخارجي في صف العنصر نفسه أعلى مجموعته.
  - عند ضبطها على `false`، يوضع المجموع الفرعي بعد صفوف تفاصيل المجموعة في صف منفصل يحمل اسم العنصر متبوعًا بالكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الخصائص الثلاث. يؤثر `getShowInCompactForm()` في العرض فقط عندما تُرجع `getShowInOutlineForm()` القيمة `true`، ويعرض التخطيط الجدولي الناتج عن `setShowInOutlineForm(false)` صفوف المجاميع الفرعية أسفل مجموعاتها، بغض النظر عن القيمة التي تُرجعها `getShowSubtotalAtTop()`.
{{% /alert %}}

تُطبَّق هذه الخصائص على حقل الصف الخارجي، أي الحقل الذي تضم عناصره الحقل المتداخل. بعد تغيير أي من هذه الخصائص، استدعِ `PivotTable.calculateData()` كي ينعكس التخطيط الجديد على نطاق PivotTable المعروض. تُحفظ قيم الخصائص في تعريف PivotTable وتظل كما هي بعد حفظ المصنف وإعادة تحميله.
كما توفر Aspose.Cells الاختصارات التالية لتطبيق الإعداد على الجدول بأكمله:
- `PivotTable.showInCompactForm()` يفعّل النموذج التفصيلي والنموذج المضغوط لكل حقل صف.
- `PivotTable.showInOutlineForm()` يفعّل النموذج التفصيلي ويعطل النموذج المضغوط لكل حقل صف.
- `PivotTable.showInTabularForm()` يعطل النموذجين لكل حقل صف.
`showInTabularForm()` هي طريقة `PivotTable`. للوصول إلى التخطيط الجدولي لحقل واحد، استدعِ `setShowInOutlineForm(false)` على ذلك الحقل.

## **سيناريوهات الاستخدام الممكنة**
- **تقليل العرض الأفقي:** يزداد عرض التقرير الذي يتضمن حقول صفوف متداخلة عدة في النموذج التفصيلي، لأن كل حقل يشغل عمودًا. يبقي النموذج المضغوط تسميات الصفوف في عمود واحد ويوفر مساحة أفقية.
- **إنتاج قائمة جدولية:** يفضل بعض القرّاء قائمة تُدرج فيها كل مجموعة التسمية الخارجية وأول عنصر داخلي جنبًا إلى جنب في بدايتها، ثم تتابع صفوف التفاصيل المتبقية، وتُختم بصف مجموع فرعي منفصل. يؤدي تعطيل التخطيط التفصيلي إلى إنتاج هذه النتيجة.
- **إنشاء تقارير بأسلوب المحاسبة:** قد يحتاج التقرير المحاسبي إلى أن يأتي كل مجموع فرعي بعد صفوف التفاصيل الخاصة بمجموعته. يؤدي استدعاء `setShowSubtotalAtTop(false)` إلى نقل كل مجموع فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
تتحكم `PivotField.getShowInCompactForm()` و `PivotField.setShowInCompactForm(boolean)` في ما إذا كانت تسميات الحقل المتداخل تتشارك عمود الحقل الخارجي. يبدأ PivotTable الذي يتم إنشاؤه بواسطة Aspose.Cells في النموذج المضغوط.
1. أنشئ المصنف النموذجي وPivotTable.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، و`sales` إلى منطقة البيانات، ثم استدعِ `calculateData()`.
3. اقرأ التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. استدعِ `setShowInCompactForm(false)` على `pivotTable.getRowFields().get(0)`، ثم استدعِ `calculateData()` مرة أخرى.
5. اقرأ التخطيط التفصيلي واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- يحتوي `E2` على `Row Labels`.
- يحتوي `E4` على `Q1`.
- يحتوي `F3` على `60`.
- تتشارك تسمية الربع في العمود E مع تسميات المناطق، بينما تشغل القيم العمود F.
- تحتل منطقة الجدول المحوري المعروضة `E2:F12`.
بعد تطبيق `setShowInCompactForm(false)`، تنتقل التسميات المتداخلة إلى عمود خاص بها مع استمرار التخطيط التفصيلي. يصبح التخطيط كما يلي:
- يحتوي `F2` على `quarter`.
- يحتوي `F4` على `Q1`.
- يحتوي `G3` على `60`.
- تشغل التسميات المتداخلة الآن العمود F، بينما تشغل القيم العمود G.
- تتوسع منطقة الجدول المحوري المعروضة إلى `E2:G12`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **إيقاف تشغيل التخطيط التفصيلي**
تتحكم `PivotField.getShowInOutlineForm()` و `PivotField.setShowInOutlineForm(boolean)` في ما إذا كان الحقل يستخدم التخطيط التفصيلي. عند ضبطها على `false`، يُعطَّل هذا التخطيط وينتج ترتيب جدولي:
- يشارك أول عنصر متداخل صفه مع التسمية الخارجية.
- لا تتكرر التسمية الخارجية في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف مجموع فرعي منفصل.
- لا يؤثر `getShowInCompactForm()` عندما تُرجع `getShowInOutlineForm()` القيمة `false`، لذا يترك المثال قيمته الافتراضية.
1. أنشئ PivotTable النموذجي نفسه من جديد.
2. استدعِ `setShowInOutlineForm(false)` على `pivotTable.getRowFields().get(0)`، ثم استدعِ `calculateData()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يحتل التخطيط الجدولي `E2:G12`، وتكون رؤوسه `Row Labels` في `E2` و`quarter` في `F2` و`Sum of sales` في `G2`.
تحتل مجموعة West الصفوف 3–5:
- يحتوي `E3` على `West`، ويحتوي `F3` على `Q1`، ويحتوي `G3` على `40`.
- يحتوي `F4` على `Q2`، ويحتوي `G4` على `20`. تختفي تسمية المنطقة من الصف 4.
- يحتوي `E5` على `West Total`، ويحتوي `G5` على `60`.
تحتل مجموعة East الصفوف 6–8:
- يحتوي `E6` على `East`، ويحتوي `F6` على `Q1`، ويحتوي `G6` على `10`.
- يحتوي `F7` على `Q2`، ويحتوي `G7` على `60`.
- يحتوي `E8` على `East Total`، ويحتوي `G8` على `70`.
تحتل مجموعة North الصفوف 9–11:
- يحتوي `E9` على `North`، ويحتوي `F9` على `Q1`، ويحتوي `G9` على `30`.
- يحتوي `F10` على `Q2`، ويحتوي `G10` على `50`.
- يحتوي `E11` على `North Total`، ويحتوي `G11` على `80`.
يحتوي `E12` على `Grand Total`، ويحتوي `G12` على `210`. تظهر صفوف المجاميع الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط، بغض النظر عن القيمة التي تُرجعها `getShowSubtotalAtTop()`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **إظهار المجاميع الفرعية أسفل صفوف التفاصيل**
تتحكم `PivotField.getShowSubtotalAtTop()` و `PivotField.setShowSubtotalAtTop(boolean)` في موضع المجموع الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي، تكون الخاصية `true`، ويظهر المجموع الفرعي للمنطقة في صف المنطقة نفسه أعلى مجموعتها. عند ضبطها على `false`، يحتفظ صف المنطقة بتسميته لكنه لا يحتوي على قيمة، ثم تأتي صفوف التفاصيل، وتُختم المجموعة بصف منفصل مثل `West Total`.
1. أنشئ PivotTable النموذجي من الصفر واستدعِ `calculateData()`.
2. اعرض القيمة التي تُرجعها `regionField.getShowSubtotalAtTop()` واقرأ `F3` لإظهار التخطيط الافتراضي ذي المجاميع الفرعية في الأعلى.
3. استدعِ `setShowSubtotalAtTop(false)` على `regionField`، ثم استدعِ `calculateData()` مرة أخرى.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `pivotTable.getRowFields().get(0)` مرة أخرى، واستدعِ `getShowSubtotalAtTop()` لإظهار أن الإعداد مخزن في PivotTable.
قبل التغيير، تحتل منطقة الجدول المحوري `E2:F12`:
- يحتوي `E3` على `West`، ويحتوي `F3` على `60`.
- يحتوي `E4` على `Q1`، ويحتوي `F4` على `40`.
- يحتوي `E5` على `Q2`، ويحتوي `F5` على `20`.
- يحتوي `E6` على `East`.
بعد التغيير، تحتل منطقة الجدول المحوري `E2:F15`:
- يظل `E3` يحتوي على `West`، لكن `F3` فارغ.
- يحتوي `E4` على `Q1`، وتحتوي `F4` على `40`.
- يحتوي `E5` على `Q2`، وتحتوي `F5` على `20`.
- يحتوي `E6` على `West Total`، وتحتوي `F6` على `60`.
- تحتل مجموعة East الصفوف 7–10، وتنتهي بالعنصر `East Total` والقيمة `70` في الصف 10.
- تحتل مجموعة North الصفوف 11–14، وتنتهي بالعنصر `North Total` والقيمة `80` في الصف 14.
- يحتوي `E15` على `Grand Total`، ويحتوي `F15` على `210`.
تقع صفوف المجاميع الفرعية المنفصلة أسفل كل مجموعة. تصبح منطقة الجدول المحوري أطول بثلاثة صفوف، لأن كل واحدة من المجموعات الإقليمية الثلاث تكتسب صف مجموع فرعي منفصل.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/java/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/java/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيّها](/cells/ar/java/expand-and-collapse-pivot-field-items/)
- [تجميع حقول الجدول المحوري في الجدول المحوري](/cells/ar/java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقل الجدول المحوري](/cells/ar/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}