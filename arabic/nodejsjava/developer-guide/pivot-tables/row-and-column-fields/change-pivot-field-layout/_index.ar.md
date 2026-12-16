---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلم كيفية تغيير تخطيط حقول الصف المتداخلة في الجدول المحوري باستخدام Aspose.Cells for Node.js via Java من خلال نموذج المخطط التفصيلي والنموذج المدمج والنموذج الجدولي، مع التحكم في المجاميع الفرعية للجدول المحوري.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, جدول محوري, حقل جدول محوري, showInOutlineForm, showInCompactForm, showSubtotalAtTop, نموذج مخطط تفصيلي, نموذج مدمج, نموذج جدولي, مجاميع فرعية
type: docs
weight: 130
url: /ar/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عندما يوضع حقلان أو أكثر في منطقة الصفوف في جدول محوري، مثل `region` فوق `quarter`، تتداخل عناصر الحقل الداخلي ضمن عناصر الحقل الخارجي. جرى التحقق من الإعدادات الافتراضية والنتائج المعروضة في هذه الصفحة باستخدام Aspose.Cells for Node.js via Java 26.11.
تتحكم Aspose.Cells في هذا التداخل من خلال ثلاثة إعدادات `Boolean` قابلة للقراءة والكتابة على `PivotField` الخارجي، ويمكن الوصول إليها عبر آليات وصول JavaBean. تتطابق هذه الإعدادات مع الخيارات التالية في علامة التبويب **التخطيط والطباعة** في مربع حوار إعدادات الحقل في Excel:
- تخطيط المخطط التفصيلي (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **إظهار تسميات العناصر في نموذج المخطط التفصيلي**
- التخطيط المدمج (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **عرض تسميات الحقل التالي في العمود نفسه (النموذج المدمج)**
- موضع المجموع الفرعي (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **إظهار المجاميع الفرعية أعلى المجموعة**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - هذا إعداد `Boolean` قابل للقراءة والكتابة.
  - قيمته الافتراضية هي `true` في الجدول المحوري الذي أُنشئ حديثًا.
  - عند تعيينه على `false`، يُعطّل تخطيط المخطط التفصيلي وينتج التخطيط الجدولي.
  - في التخطيط الجدولي، يتشارك العنصر المتداخل الأول صفه مع التسمية الخارجية، ولا تتكرر التسمية الخارجية في صفوف التفاصيل اللاحقة، وتنتهي كل مجموعة بصف مجموع فرعي منفصل مثل `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - هذا إعداد `Boolean` قابل للقراءة والكتابة.
  - قيمته الافتراضية هي `true` في الجدول المحوري الذي أُنشئ حديثًا.
  - ما دام الإعداد `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تعرض تسميات الحقل الخارجي.
  - عند تعيينه على `false`، يُخصص عمود منفصل للحقل المتداخل، ما ينتج نموذج المخطط التفصيلي غير المدمج.
  - النموذج المدمج هو وضع فرعي من تخطيط المخطط التفصيلي. لذلك، يؤثر `setShowInCompactForm(Boolean)` في العرض فقط عندما تُرجع `getShowInOutlineForm()` القيمة `true`.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - هذا إعداد `Boolean` قابل للقراءة والكتابة.
  - قيمته الافتراضية هي `true` في الجدول المحوري الذي أُنشئ حديثًا.
  - عندما تكون القيمة `true`، يظهر المجموع الفرعي للعنصر الخارجي في صف العنصر نفسه، في أعلى مجموعته.
  - عند تعيينه على `false`، يُوضع المجموع الفرعي بعد صفوف التفاصيل في المجموعة، في صف منفصل يحمل اسم العنصر متبوعًا بكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الإعدادات الثلاثة معًا. يؤثر `setShowInCompactForm(Boolean)` في العرض فقط عندما تُرجع `getShowInOutlineForm()` القيمة `true`، ويعرض التخطيط الجدولي الناتج عن `setShowInOutlineForm(false)` صفوف المجاميع الفرعية أسفل مجموعاتها، بغض النظر عن القيمة التي تُرجعها `getShowSubtotalAtTop()`.
{{% /alert %}}

طبّق هذه الإعدادات على حقل الصف الخارجي، أي الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير أي إعداد، استدعِ `pivotTable.calculateData()` بحيث يعكس نطاق الجدول المحوري المعروض التخطيط الجديد. تُحفظ قيم الإعدادات في تعريف الجدول المحوري، وتظل قائمة بعد حفظ المصنف وإعادة تحميله.
يوفر Aspose.Cells أيضًا اختصارات خاصة بالجدول بالكامل ولا تتطلب أي معاملات:
- `PivotTable.showInCompactForm()` يفعّل النموذج التفصيلي والنموذج المدمج لكل حقل صف.
- `PivotTable.showInOutlineForm()` يفعّل النموذج التفصيلي ويعطل النموذج المدمج لكل حقل صف.
- `PivotTable.showInTabularForm()` يعطل التخطيط التفصيلي والمدمج لكل حقل صف.
`showInTabularForm()` هي طريقة في `PivotTable`. أما لتطبيق التخطيط الجدولي على حقل واحد، فيُستدعى `setShowInOutlineForm(false)` على ذلك الحقل.

## **سيناريوهات الاستخدام المحتملة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يحتوي على عدة حقول صفوف متداخلة عريضًا في تخطيط المخطط التفصيلي لأن كل حقل يشغل عمودًا. يبقي النموذج المدمج تسميات الصفوف في عمود واحد ويوفر مساحة أفقية.
- **إنشاء قائمة جدولية:** يفضل بعض القراء قائمة تبدأ فيها كل مجموعة بالتسمية الخارجية والعنصر الداخلي الأول جنبًا إلى جنب، ثم تستمر بصفوف التفاصيل المتبقية، وتنتهي بصف مجموع فرعي منفصل. يؤدي تعطيل تخطيط المخطط التفصيلي إلى إنتاج هذه النتيجة.
- **إنشاء تقارير بأسلوب المحاسبة:** قد يتطلب تقرير محاسبي أن يأتي كل مجموع فرعي بعد صفوف التفاصيل الخاصة بمجموعته. يؤدي استدعاء `setShowSubtotalAtTop(false)` إلى نقل كل مجموع فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
تتحكم `PivotField.getShowInCompactForm()` و`PivotField.setShowInCompactForm(Boolean)` في ما إذا كانت تسميات الحقل المتداخل تشارك عمود الحقل الخارجي. يبدأ الجدول المحوري الذي تم إنشاؤه بواسطة Aspose.Cells في النموذج المدمج.
1. أنشئ مصنف العينة، ثم أنشئ الجدول المحوري.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، وأضف `sales` إلى منطقة البيانات، واستدعِ `pivotTable.calculateData()`.
3. اقرأ التخطيط المدمج الافتراضي من الخلايا المعروضة.
4. استدعِ `setShowInCompactForm(false)` على `pivotTable.getRowFields().get(0)`، ثم استدعِ `pivotTable.calculateData()` مرة أخرى.
5. اقرأ تخطيط المخطط التفصيلي واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- يحتوي `E2` على `Row Labels`.
- يحتوي `E4` على `Q1`.
- يحتوي `F3` على `60`.
- تشارك تسمية الربع العمود E مع تسميات المناطق، بينما تشغل القيم العمود F.
- يغطي نطاق الجدول المحوري المعروض `E2:F12`.
بعد استدعاء `setShowInCompactForm(false)`، تنتقل التسميات المتداخلة إلى عمود خاص بها، مع بقاء تخطيط المخطط التفصيلي مفعّلًا. وعندئذٍ يكون التخطيط كما يلي:
- يحتوي `F2` على `quarter`.
- يحتوي `F4` على `Q1`.
- يحتوي `G3` على `60`.
- تحتل التسميات المتداخلة الآن العمود F، بينما تشغل القيم العمود G.
- اتسع نطاق الجدول المحوري المعروض إلى `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **تعطيل تخطيط المخطط التفصيلي**
تتحكم `PivotField.getShowInOutlineForm()` و`PivotField.setShowInOutlineForm(Boolean)` في ما إذا كان الحقل يستخدم تخطيط المخطط التفصيلي. يؤدي تعيينه على `false` إلى تعطيل هذا التخطيط وإنتاج ترتيب جدولي:
- يتشارك العنصر المتداخل الأول صفه مع التسمية الخارجية.
- لا تتكرر التسمية الخارجية في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف مجموع فرعي منفصل.
- لا يؤثر `getShowInCompactForm()` ما دامت `getShowInOutlineForm()` تُرجع `false`، ولذلك يترك المثال القيمة الافتراضية.
1. أنشئ الجدول المحوري التجريبي نفسه من جديد.
2. استدعِ `setShowInOutlineForm(false)` على `pivotTable.getRowFields().get(0)` واستدعِ `pivotTable.calculateData()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يقع التخطيط الجدولي في النطاق `E2:G12`، وتكون رؤوسه `Row Labels` في `E2` و`quarter` في `F2` و`Sum of sales` في `G2`.
تقع مجموعة `West` في الصفوف 3–5:
- المحتوى هو `West` في `E3`، و`Q1` في `F3`، و`40` في `G3`.
- المحتوى هو `Q2` في `F4` و`20` في `G4`، ولا تظهر تسمية المنطقة في الصف 4.
- المحتوى هو `West Total` في `E5` و`60` في `G5`.
تقع مجموعة `East` في الصفوف 6–8:
- المحتوى هو `East` في `E6`، و`Q1` في `F6`، و`10` في `G6`.
- المحتوى هو `Q2` في `F7` و`60` في `G7`.
- المحتوى هو `East Total` في `E8` و`70` في `G8`.
تقع مجموعة `North` في الصفوف 9–11:
- المحتوى هو `North` في `E9`، و`Q1` في `F9`، و`30` في `G9`.
- المحتوى هو `Q2` في `F10` و`50` في `G10`.
- المحتوى هو `North Total` في `E11` و`80` في `G11`.
المحتوى هو `Grand Total` في `E12` و`210` في `G12`. تظهر صفوف المجاميع الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط، بغض النظر عن القيمة التي تُرجعها `getShowSubtotalAtTop()`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **عرض المجاميع الفرعية أسفل صفوف التفاصيل**
تتحكم `PivotField.getShowSubtotalAtTop()` و`PivotField.setShowSubtotalAtTop(Boolean)` في موضع المجموع الفرعي للعنصر الخارجي. في التخطيط المدمج الافتراضي، تُرجع `getShowSubtotalAtTop()` القيمة `true`، ويظهر المجموع الفرعي للمنطقة في صف المنطقة نفسه، في أعلى مجموعته. عند استدعاء `setShowSubtotalAtTop(false)`، يحتفظ صف المنطقة بتسميته لكن دون قيمة، وتليه صفوف التفاصيل، وتُختم المجموعة بصف منفصل مثل `West Total`.
1. أنشئ الجدول المحوري التجريبي من جديد واستدعِ `pivotTable.calculateData()`.
2. اطبع `regionField.getShowSubtotalAtTop()` واقرأ `F3` لعرض التخطيط الافتراضي الذي تظهر فيه المجاميع الفرعية أعلى المجموعات.
3. استدعِ `regionField.setShowSubtotalAtTop(false)` واستدعِ `pivotTable.calculateData()` مرة أخرى.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `pivotTable.getRowFields().get(0)` مرة أخرى، واستدعِ `getShowSubtotalAtTop()` لإظهار أن الإعداد مخزن في تعريف الجدول المحوري.
قبل التغيير، يقع نطاق الجدول المحوري ضمن `E2:F12`:
- المحتوى هو `West` في `E3` و`60` في `F3`.
- المحتوى هو `Q1` في `E4` و`40` في `F4`.
- المحتوى هو `Q2` في `E5` و`20` في `F5`.
- المحتوى هو `East` في `E6`.
بعد التغيير، يقع نطاق الجدول المحوري ضمن `E2:F15`:
- يبقى المحتوى في `E3` هو `West`، لكن `F3` فارغ.
- المحتوى هو `Q1` في `E4` و`40` في `F4`.
- المحتوى هو `Q2` في `E5` و`20` في `F5`.
- المحتوى هو `West Total` في `E6` و`60` في `F6`.
- تقع مجموعة `East` في الصفوف 7–10، وتنتهي بالعنصر `East Total` والقيمة `70` في الصف 10.
- تقع مجموعة `North` في الصفوف 11–14، وتنتهي بالعنصر `North Total` والقيمة `80` في الصف 14.
- المحتوى هو `Grand Total` في `E15` و`210` في `F15`.
تقع صفوف المجاميع الفرعية المنفصلة في أسفل كل مجموعة. ويصبح نطاق الجدول المحوري أطول بثلاثة صفوف لأن يُضاف إلى كل مجموعة إقليمية من المجموعات الثلاث صف مجموع فرعي منفصل.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/nodejs-java/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/nodejs-java/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيها](/cells/ar/nodejs-java/expand-and-collapse-pivot-field-items/)
- [تجميع الحقول داخل الجدول المحوري](/cells/ar/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المتقطع لعناصر حقل الجدول المحوري](/cells/ar/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}