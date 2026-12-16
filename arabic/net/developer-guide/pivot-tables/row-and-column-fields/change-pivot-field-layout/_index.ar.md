---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعرّف على كيفية تغيير تخطيطات حقول الصف المتداخلة في PivotTable في Aspose.Cells for .NET باستخدام النموذج التفصيلي والنموذج المضغوط والنموذج الجدولي، مع إمكانية تهيئة المجاميع الفرعية للجدول المحوري.
keywords: Aspose.Cells, .NET, جدول محوري, حقل محوري, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, نموذج تفصيلي, نموذج مضغوط, نموذج جدولي, مجاميع فرعية
type: docs
weight: 130
url: /ar/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عند وضع حقلين أو أكثر في منطقة الصفوف في `PivotTable`، مثل وضع `region` فوق `quarter`، تظهر عناصر الحقل الداخلي متداخلة ضمن عناصر الحقل الخارجي. تم التحقق من الإعدادات الافتراضية والنتائج المعروضة في هذه الصفحة باستخدام Aspose.Cells for .NET 26.11.
تتحكم Aspose.Cells في هذا التداخل من خلال ثلاث خصائص `bool` قابلة للقراءة والكتابة في `PivotField` الخارجي. تقابل هذه الخصائص الخيارات التالية في علامة التبويب **التخطيط والطباعة** في مربع حوار إعدادات الحقل في Excel:
- `ShowInOutlineForm`: **إظهار تسميات العناصر في النموذج التفصيلي**
- `ShowInCompactForm`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `ShowSubtotalAtTop`: **إظهار المجاميع الفرعية أعلى المجموعة**
- **`PivotField.ShowInOutlineForm`**
  - هذه خاصية `bool` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` عند إنشاء `PivotTable` حديثًا.
  - عند تعيينها على `false`، يُعطَّل التخطيط التفصيلي ويُنتج التخطيط الجدولي.
  - في التخطيط الجدولي، يتشارك أول عنصر متداخل صفه مع تسمية العنصر الخارجي، ولا تتكرر تسمية العنصر الخارجي في صفوف التفاصيل التالية، وتنتهي كل مجموعة بصف مجموع فرعي منفصل مثل `West Total`.
- **`PivotField.ShowInCompactForm`**
  - هذه خاصية `bool` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` عند إنشاء `PivotTable` حديثًا.
  - ما دامت قيمتها `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تظهر فيه تسميات الحقل الخارجي.
  - يؤدي تعيينها على `false` إلى تخصيص عمود للحقل المتداخل، ما ينتج نموذجًا تفصيليًا غير مضغوط.
  - النموذج المضغوط هو نمط فرعي من التخطيط التفصيلي. لذلك، يؤثر `ShowInCompactForm` في العرض فقط عندما تكون `ShowInOutlineForm` مساوية لـ `true`.
- **`PivotField.ShowSubtotalAtTop`**
  - هذه خاصية `bool` قابلة للقراءة والكتابة.
  - قيمتها الافتراضية هي `true` عند إنشاء `PivotTable` حديثًا.
  - عندما تكون قيمتها `true`، يظهر المجموع الفرعي للعنصر الخارجي في صف العنصر نفسه أعلى مجموعته.
  - عند تعيينها على `false`، يُوضع المجموع الفرعي بعد صفوف تفاصيل المجموعة في صف منفصل تحمل تسميته اسم العنصر متبوعًا بالكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الخصائص الثلاث. يؤثر `ShowInCompactForm` في العرض فقط عندما تكون `ShowInOutlineForm` مساوية لـ `true`، ويعرض التخطيط الجدولي الناتج عن `ShowInOutlineForm = false` صفوف المجاميع الفرعية أسفل مجموعاتها، بغض النظر عن قيمة `ShowSubtotalAtTop`.
{{% /alert %}}

طبّق هذه الخصائص على حقل الصف الخارجي، وهو الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير أي خاصية، استدعِ `PivotTable.CalculateData()` بحيث ينعكس التخطيط الجديد في النطاق المعروض للجدول المحوري. تُخزَّن قيم الخصائص في تعريف `PivotTable` وتبقى بعد حفظ المصنف وإعادة تحميله.
توفر Aspose.Cells أيضًا اختصارات للجدول بأكمله لا تقبل أي معاملات:
- `PivotTable.ShowInCompactForm()` يعين `ShowInOutlineForm` و`ShowInCompactForm` إلى `true` في كل حقل من حقول الصفوف.
- `PivotTable.ShowInOutlineForm()` يعين `ShowInOutlineForm` إلى `true` و`ShowInCompactForm` إلى `false` في كل حقل من حقول الصفوف.
- `PivotTable.ShowInTabularForm()` يعين الخاصيتين إلى `false` في كل حقل من حقول الصفوف.
تمثل `ShowInTabularForm()` طريقة في `PivotTable`. بالنسبة إلى حقل واحد، يتحقق التخطيط الجدولي بتعيين خاصية `ShowInOutlineForm` الخاصة به على `false`.

## **سيناريوهات الاستخدام المحتملة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يتضمن عدة حقول صفوف متداخلة عريضًا في التخطيط التفصيلي لأن كل حقل يشغل عمودًا. يبقي النموذج المضغوط تسميات الصفوف في عمود واحد ويوفر مساحة عرض أفقية.
- **إنشاء قائمة جدولية:** قد يفضل بعض القرّاء قائمة تبدأ فيها كل مجموعة بتسمية الحقل الخارجي موضوعة إلى جانب العنصر الداخلي الأول، ثم تتابع صفوف التفاصيل المتبقية، وتنتهي بصف مجموع فرعي منفصل. يؤدي إيقاف التخطيط التفصيلي إلى إنتاج هذه البنية.
- **إنشاء تقارير بأسلوب المحاسبة:** قد يتطلب التقرير المحاسبي أن يأتي كل مجموع فرعي بعد صفوف التفاصيل الخاصة بمجموعته. يؤدي تعيين `ShowSubtotalAtTop` على `false` إلى نقل كل مجموع فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
يتحكم `PivotField.ShowInCompactForm` في ما إذا كانت تسميات الحقل المتداخل تشترك مع الحقل الخارجي في العمود نفسه. يبدأ الجدول المحوري الذي أنشأته Aspose.Cells في النموذج المضغوط.
1. إنشاء مصنف العينة وإضافة `PivotTable` إليه.
2. إضافة `region` ثم `quarter` إلى منطقة الصفوف، و`sales` إلى منطقة البيانات، ثم استدعاء `CalculateData()`.
3. قراءة التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. تعيين `ShowInCompactForm` على `false` في `pivotTable.RowFields[0]`، ثم استدعاء `CalculateData()` مرة أخرى.
5. قراءة التخطيط التفصيلي وحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- يحتوي `E2` على `Row Labels`.
- يحتوي `E4` على `Q1`.
- يحتوي `F3` على `60`.
- تشترك تسمية `quarter` في العمود `E` مع تسميات المناطق، بينما تشغل القيم العمود `F`.
- يبلغ نطاق الجدول المحوري المعروض `E2:F12`.
بعد تعيين `ShowInCompactForm` على `false`، تنتقل التسميات المتداخلة إلى عمود خاص بها، مع بقاء التخطيط التفصيلي مفعّلًا. يصبح التخطيط كما يلي:
- يحتوي `F2` على `quarter`.
- يحتوي `F4` على `Q1`.
- يحتوي `G3` على `60`.
- تشغل التسميات المتداخلة الآن العمود `F`، بينما تشغل القيم العمود `G`.
- يبلغ نطاق الجدول المحوري المعروض `E2:G12`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **إيقاف التخطيط التفصيلي**
يتحكم `PivotField.ShowInOutlineForm` في ما إذا كان الحقل يستخدم التخطيط التفصيلي. يؤدي تعيين الخاصية على `false` إلى إيقاف هذا التخطيط وإنتاج تخطيط جدولي:
- يتشارك أول عنصر متداخل صفه مع تسمية العنصر الخارجي.
- لا تتكرر تسمية العنصر الخارجي في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف مجموع فرعي منفصل.
- لا يؤثر `ShowInCompactForm` ما دامت `ShowInOutlineForm` مساوية لـ `false`، لذلك يترك المثال القيمة على حالها الافتراضية.
1. إنشاء `PivotTable` من الصفر باستخدام بيانات العينة نفسها.
2. تعيين `ShowInOutlineForm` على `false` في `pivotTable.RowFields[0]`، ثم استدعاء `CalculateData()`.
3. قراءة التخطيط الجدولي من الخلايا المعروضة.
4. حفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يشغل التخطيط الجدولي النطاق `E2:G12`. رؤوسه هي `Row Labels` في `E2`، و`quarter` في `F2`، و`Sum of sales` في `G2`.
تحتل مجموعة `West` الصفوف 3–5:
- يحتوي `E3` على `West`، ويحتوي `F3` على `Q1`، ويحتوي `G3` على `40`.
- يحتوي `F4` على `Q2`، ويحتوي `G4` على `20`. لا تظهر تسمية المنطقة في الصف 4.
- يحتوي `E5` على `West Total`، ويحتوي `G5` على `60`.
تحتل مجموعة `East` الصفوف 6–8:
- يحتوي `E6` على `East`، ويحتوي `F6` على `Q1`، ويحتوي `G6` على `10`.
- يحتوي `F7` على `Q2`، ويحتوي `G7` على `60`.
- يحتوي `E8` على `East Total`، ويحتوي `G8` على `70`.
تحتل مجموعة `North` الصفوف 9–11:
- يحتوي `E9` على `North`، ويحتوي `F9` على `Q1`، ويحتوي `G9` على `30`.
- يحتوي `F10` على `Q2`، ويحتوي `G10` على `50`.
- يحتوي `E11` على `North Total`، ويحتوي `G11` على `80`.
يحتوي `E12` على `Grand Total`، ويحتوي `G12` على `210`. تظهر صفوف المجاميع الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط، بغض النظر عن قيمة `ShowSubtotalAtTop`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **عرض المجاميع الفرعية أسفل صفوف التفاصيل**
يتحكم `PivotField.ShowSubtotalAtTop` في موضع المجموع الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي تكون الخاصية `true`، ويظهر المجموع الفرعي للمنطقة في صف المنطقة نفسه أعلى مجموعتها. عند تعيين الخاصية على `false`، يحتفظ صف المنطقة بتسميته لكنه لا يحمل قيمة، وتليه صفوف التفاصيل، وتُختم المجموعة بصف منفصل مثل `West Total`.
1. إنشاء `PivotTable` من الصفر باستخدام بيانات العينة نفسها، ثم استدعاء `CalculateData()`.
2. طباعة `regionField.ShowSubtotalAtTop` وقراءة `F3` لعرض التخطيط الافتراضي الذي تظهر فيه المجاميع الفرعية في أعلى المجموعات.
3. تعيين `regionField.ShowSubtotalAtTop` على `false`، ثم استدعاء `CalculateData()` مرة أخرى.
4. قراءة التخطيط الجديد وحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. إعادة تحميل المصنف المحفوظ، والحصول على `RowFields[0]` مجددًا، وقراءة `ShowSubtotalAtTop` لإظهار أن الإعداد مخزن في الجدول المحوري.
قبل التغيير، يبلغ نطاق الجدول المحوري `E2:F12`:
- يحتوي `E3` على `West`، ويحتوي `F3` على `60`.
- يحتوي `E4` على `Q1`، ويحتوي `F4` على `40`.
- يحتوي `E5` على `Q2`، ويحتوي `F5` على `20`.
- يحتوي `E6` على `East`.
بعد التغيير، يبلغ نطاق الجدول المحوري `E2:F15`:
- يظل `E3` يحتوي على `West`، لكن الخلية `F3` فارغة.
- يحتوي `E4` على `Q1`، وتوجد `40` في `F4`.
- يحتوي `E5` على `Q2`، وتوجد `20` في `F5`.
- يحتوي `E6` على `West Total`، وتوجد `60` في `F6`.
- تحتل مجموعة `East` الصفوف 7–10، وتنتهي بقيمة `East Total` وقيمة `70` في الصف 10.
- تحتل مجموعة `North` الصفوف 11–14، وتنتهي بقيمة `North Total` وقيمة `80` في الصف 14.
- يحتوي `E15` على `Grand Total`، وتوجد `210` في `F15`.
تقع صفوف المجاميع الفرعية المنفصلة أسفل كل مجموعة. يصبح نطاق الجدول المحوري أطول بثلاثة صفوف لأن كل واحدة من المجموعات الإقليمية الثلاث تكتسب صف مجموع فرعي منفصل.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/net/auto-sort-pivot-field/)
- [الفرز اليدوي لحقل الجدول المحوري](/cells/ar/net/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيها](/cells/ar/net/expand-and-collapse-pivot-field-items/)
- [تجميع حقول الجدول المحوري في الجدول المحوري](/cells/ar/net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المتقطع لعناصر حقل الجدول المحوري](/cells/ar/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}