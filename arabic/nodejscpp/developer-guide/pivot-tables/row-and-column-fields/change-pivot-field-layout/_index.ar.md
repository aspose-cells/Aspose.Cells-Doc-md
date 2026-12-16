---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلّم كيفية تغيير تخطيط حقول الصف المتداخلة في PivotTable باستخدام Aspose.Cells for Node.js via C++، من خلال استخدام النموذج التفصيلي والنموذج المضغوط والنموذج الجدولي ومجاميع فرعية قابلة للتهيئة في الجدول المحوري.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, جدول محوري, حقل جدول محوري, showInOutlineForm, showInCompactForm, showSubtotalAtTop, نموذج تفصيلي, نموذج مضغوط, نموذج جدولي, مجاميع فرعية
type: docs
weight: 130
url: /ar/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عند وضع حقلين أو أكثر في منطقة الصفوف في PivotTable، مثل `region` فوق `quarter`، تتداخل عناصر الحقل الداخلي ضمن عناصر الحقل الخارجي. جرى التحقق من الإعدادات الافتراضية والنتائج المعروضة في هذه الصفحة باستخدام Aspose.Cells for Node.js via C++ 26.11.
تتحكم Aspose.Cells في هذا التداخل من خلال ثلاث خصائص `Boolean` قابلة للقراءة والكتابة في الحقل الخارجي `PivotField`. تتوافق هذه الخصائص مع الخيارات التالية في علامة التبويب **تخطيط وطباعة** ضمن مربع حوار إعدادات الحقل في Excel:
- `showInOutlineForm`: **إظهار تسميات العناصر في النموذج التفصيلي**
- `showInCompactForm`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `showSubtotalAtTop`: **إظهار المجاميع الفرعية أعلى المجموعة**
- **`PivotField.showInOutlineForm`**
  - هذه خاصية `Boolean` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية في PivotTable جديد هي `true`.
  - عند تعيينها على `false`، يُعطَّل التخطيط التفصيلي وينتج التخطيط الجدولي.
  - في التخطيط الجدولي، يشارك العنصر المتداخل الأول صفه مع التسمية الخارجية، ولا تتكرر التسمية الخارجية في صفوف التفاصيل اللاحقة، وتنتهي كل مجموعة بصف مجاميع فرعية منفصل مثل `West Total`.
- **`PivotField.showInCompactForm`**
  - هذه خاصية `Boolean` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية في PivotTable جديد هي `true`.
  - ما دامت الخاصية `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تظهر فيه تسميات الحقل الخارجي.
  - عند تعيينها على `false`، يحصل الحقل المتداخل على عمود خاص به، فتنتج صيغة تفصيلية غير مضغوطة.
  - النموذج المضغوط وضع فرعي من التخطيط التفصيلي. لذلك، يؤثر `showInCompactForm` في العرض فقط طالما بقي `showInOutlineForm` على `true`.
- **`PivotField.showSubtotalAtTop`**
  - هذه خاصية `Boolean` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية في PivotTable جديد هي `true`.
  - عندما تكون `true`، يظهر المجموع الفرعي للعنصر الخارجي في صف العنصر نفسه عند أعلى مجموعته.
  - عند تعيينها على `false`، يُوضع المجموع الفرعي بعد صفوف تفاصيل المجموعة في صف منفصل يحمل اسم العنصر متبوعًا بالكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الخصائص الثلاث. يؤثر `showInCompactForm` في العرض فقط ما دام `showInOutlineForm` مضبوطًا على `true`، ويعرض التخطيط الجدولي الناتج عن `showInOutlineForm = false` صفوف المجاميع الفرعية أسفل مجموعاتها بغض النظر عن قيمة `showSubtotalAtTop`.
{{% /alert %}}

طبّق هذه الخصائص على حقل الصف الخارجي، وهو الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير أي خاصية، استدعِ `pivotTable.calculateData()` حتى ينعكس التخطيط الجديد على نطاق PivotTable المعروض. تُخزَّن قيم الخصائص في تعريف PivotTable وتبقى كما هي بعد حفظ المصنف وإعادة تحميله.
يوفر Aspose.Cells أيضًا اختصارات لكامل الجدول لا تتطلب وسائط:
- `pivotTable.showInCompactForm()` يعيّن `showInOutlineForm` و`showInCompactForm` إلى `true` في كل حقل من حقول الصف.
- `pivotTable.showInOutlineForm()` يعيّن `showInOutlineForm` إلى `true` و`showInCompactForm` إلى `false` في كل حقل من حقول الصف.
- `pivotTable.showInTabularForm()` يعيّن كلتا الخاصيتين إلى `false` في كل حقل من حقول الصف.
تُعد `showInTabularForm()` طريقة من `PivotTable`. وبالنسبة إلى حقل واحد، يتحقق التخطيط الجدولي بتعيين خاصية `showInOutlineForm` الخاصة به على `false`.

## **سيناريوهات الاستخدام المحتملة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يحتوي على عدة حقول صفوف متداخلة عريضًا في التخطيط التفصيلي لأن كل حقل يشغل عمودًا. يحافظ النموذج المضغوط على تسميات الصفوف في عمود واحد ويوفر مساحة أفقية.
- **إنتاج قائمة جدولية:** يفضل بعض القرّاء قائمة تبدأ فيها كل مجموعة بالتسمية الخارجية والعنصر الداخلي الأول جنبًا إلى جنب، ثم تتابع صفوف التفاصيل المتبقية، وتنتهي بصف مجاميع فرعية منفصل. يؤدي إيقاف التخطيط التفصيلي إلى إنتاج هذه النتيجة.
- **إنشاء تقارير بأسلوب المحاسبة:** قد يتطلب التقرير المحاسبي أن يأتي كل مجموع فرعي بعد صفوف التفاصيل الخاصة بمجموعته. يعيّن `showSubtotalAtTop` على `false`، فينقل كل مجموع فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
`PivotField.showInCompactForm` يحدد ما إذا كانت تسميات الحقل المتداخل تظهر في عمود الحقل الخارجي. يبدأ PivotTable الذي أُنشئ بواسطة Aspose.Cells في النموذج المضغوط.
1. أنشئ مصنف العينة وPivotTable.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، و`sales` إلى منطقة البيانات، واستدعِ `calculateData()`.
3. اقرأ التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. عيّن `showInCompactForm` على `false` في `pivotTable.rowFields.get(0)`، ثم استدعِ `calculateData()` مرة أخرى.
5. اقرأ التخطيط التفصيلي واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- تحتوي `E2` على `Row Labels`.
- تحتوي `E4` على `Q1`.
- تحتوي `F3` على `60`.
- تقع تسمية الربع في العمود E مع تسميات المنطقة، بينما تشغل القيم العمود F.
- تمتد منطقة الجدول المحوري المعروضة عبر النطاق `E2:F12`.
بعد تعيين `showInCompactForm` على `false`، تنتقل التسميات المتداخلة إلى عمود خاص بها، مع بقاء التخطيط التفصيلي مفعّلًا. يصبح التخطيط كما يلي:
- تحتوي `F2` على `quarter`.
- تحتوي `F4` على `Q1`.
- تحتوي `G3` على `60`.
- تحتل التسميات المتداخلة الآن العمود F، وتحتل القيم العمود G.
- تمتد منطقة الجدول المحوري المعروضة عبر النطاق `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **إيقاف التخطيط التفصيلي**
`PivotField.showInOutlineForm` يتحكم في ما إذا كان الحقل يستخدم التخطيط التفصيلي. يعطل تعيينه على `false` هذا التخطيط وينتج ترتيبًا جدوليًا:
- يشارك العنصر المتداخل الأول صفه مع التسمية الخارجية.
- لا تتكرر التسمية الخارجية في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف مجاميع فرعية منفصل.
- لا يكون لـ `showInCompactForm` أي تأثير ما دام `showInOutlineForm` يساوي `false`، ولذلك يتركه المثال على قيمته الافتراضية.
1. أنشئ PivotTable العينة نفسه من الصفر.
2. عيّن `showInOutlineForm` على `false` في `pivotTable.rowFields.get(0)`، واستدعِ `calculateData()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
تمتد منطقة التخطيط الجدولي عبر النطاق `E2:G12`. وتكون رؤوسه `Row Labels` في `E2` و`quarter` في `F2` و`Sum of sales` في `G2`.
تحتل مجموعة `West` الصفوف 3–5:
- تحتوي `E3` على `West`، وتحتوي `F3` على `Q1`، وتحتوي `G3` على `40`.
- تحتوي `F4` على `Q2`، وتحتوي `G4` على `20`. لا تظهر تسمية المنطقة في الصف 4.
- تحتوي `E5` على `West Total`، وتحتوي `G5` على `60`.
تحتل مجموعة `East` الصفوف 6–8:
- تحتوي `E6` على `East`، وتحتوي `F6` على `Q1`، وتحتوي `G6` على `10`.
- تحتوي `F7` على `Q2`، وتحتوي `G7` على `60`.
- تحتوي `E8` على `East Total`، وتحتوي `G8` على `70`.
تحتل مجموعة `North` الصفوف 9–11:
- تحتوي `E9` على `North`، وتحتوي `F9` على `Q1`، وتحتوي `G9` على `30`.
- تحتوي `F10` على `Q2`، وتحتوي `G10` على `50`.
- تحتوي `E11` على `North Total`، وتحتوي `G11` على `80`.
تحتوي `E12` على `Grand Total`، وتحتوي `G12` على `210`. في هذا التخطيط، تظهر صفوف المجاميع الفرعية المنفصلة أسفل مجموعاتها بغض النظر عن قيمة `showSubtotalAtTop`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **إظهار المجاميع الفرعية أسفل صفوف التفاصيل**
`PivotField.showSubtotalAtTop` يتحكم في موضع المجموع الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي تكون الخاصية `true`، ويظهر المجموع الفرعي للمنطقة في صف المنطقة نفسه عند أعلى مجموعته. عندما تكون الخاصية `false`، يحتفظ صف المنطقة بتسميته لكنه لا يحمل أي قيمة، ثم تأتي صفوف التفاصيل، وتنتهي المجموعة بصف منفصل مثل `West Total`.
1. أنشئ PivotTable العينة من الصفر واستدعِ `calculateData()`.
2. اطبع `regionField.showSubtotalAtTop` واقرأ `F3` لعرض التخطيط الافتراضي مع المجاميع الفرعية في الأعلى.
3. عيّن `regionField.showSubtotalAtTop` على `false` واستدعِ `calculateData()` مرة أخرى.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `rowFields.get(0)` مجددًا، واقرأ `showSubtotalAtTop` لإظهار أن الإعداد مخزن في PivotTable.
قبل التغيير، تمتد منطقة الجدول المحوري عبر النطاق `E2:F12`:
- تحتوي `E3` على `West`، وتحتوي `F3` على `60`.
- تحتوي `E4` على `Q1`، وتحتوي `F4` على `40`.
- تحتوي `E5` على `Q2`، وتحتوي `F5` على `20`.
- تحتوي `E6` على `East`.
بعد التغيير، تمتد منطقة الجدول المحوري عبر النطاق `E2:F15`:
- تظل الخلية `E3` تحتوي على `West`، لكن الخلية `F3` فارغة.
- تحتوي `E4` على `Q1`، وتظهر القيمة `40` في `F4`.
- تحتوي `E5` على `Q2`، وتظهر القيمة `20` في `F5`.
- تحتوي `E6` على `West Total`، وتظهر القيمة `60` في `F6`.
- تحتل مجموعة `East` الصفوف 7–10، وتنتهي بالعنصر `East Total`، وتظهر القيمة `70` في الصف 10.
- تحتل مجموعة `North` الصفوف 11–14، وتنتهي بالعنصر `North Total`، وتظهر القيمة `80` في الصف 14.
- تحتوي `E15` على `Grand Total`، وتظهر القيمة `210` في `F15`.
تقع صفوف المجاميع الفرعية المنفصلة في أسفل كل مجموعة. يزداد ارتفاع منطقة الجدول المحوري بثلاثة صفوف لأن كل واحدة من المجموعات الإقليمية الثلاث تكتسب صف مجاميع فرعية منفصل.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/nodejs-cpp/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/nodejs-cpp/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيها](/cells/ar/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [تجميع حقول الجدول المحوري في الجدول المحوري](/cells/ar/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقل الجدول المحوري](/cells/ar/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}