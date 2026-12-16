---
title: تغيير تخطيط حقل الجدول المحوري
linktitle: تغيير التخطيط
description: تعلّم كيفية تغيير تخطيط حقول الصف المتداخلة في الجدول المحوري في Aspose.Cells for C++ باستخدام نموذج المخطط التفصيلي والنموذج المضغوط والنموذج الجدولي، مع إمكانية تهيئة المجاميع الفرعية للجدول المحوري.
keywords: Aspose.Cells, C++, الجدول المحوري, حقل الجدول المحوري, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, نموذج المخطط التفصيلي, النموذج المضغوط, النموذج الجدولي, المجاميع الفرعية
type: docs
weight: 130
url: /ar/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
عند وضع حقلين أو أكثر في منطقة الصفوف في الجدول المحوري، مثل `region` فوق `quarter`، تتداخل عناصر الحقل الداخلي ضمن عناصر الحقل الخارجي. جرى التحقق من القيم الافتراضية والنتائج المعروضة في هذه الصفحة في Aspose.Cells for C++ 26.11.
يتحكم Aspose.Cells في هذا التداخل من خلال ثلاثة إعدادات `bool` قابلة للقراءة والكتابة في `PivotField` الخارجي. تقابل هذه الإعدادات الخيارات التالية في علامة التبويب **تخطيط وطباعة** ضمن مربع حوار إعدادات الحقل في Excel:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **إظهار تسميات العناصر في نموذج المخطط التفصيلي**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **عرض تسميات الحقل التالي في العمود نفسه (النموذج المضغوط)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **إظهار المجاميع الفرعية أعلى المجموعة**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - تُرجع الدالة التي تقرأ القيمة `bool` الحالية.
  - تكون قيمتها الافتراضية `true` في الجدول المحوري المُنشأ حديثًا.
  - يؤدي استدعاء `SetShowInOutlineForm(false)` إلى تعطيل تخطيط المخطط التفصيلي وإنتاج التخطيط الجدولي.
  - في التخطيط الجدولي، يتشارك أول عنصر متداخل صفه مع التسمية الخارجية، ولا تتكرر التسمية الخارجية في صفوف التفاصيل التالية، وتنتهي كل مجموعة بصف مجموع فرعي منفصل مثل `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - تُرجع الدالة التي تقرأ القيمة `bool` الحالية.
  - تكون قيمتها الافتراضية `true` في الجدول المحوري المُنشأ حديثًا.
  - طالما كانت `GetShowInCompactForm()` تُرجع `true`، تظهر تسميات الحقل المتداخل في العمود نفسه الذي تظهر فيه تسميات الحقل الخارجي.
  - يؤدي استدعاء `SetShowInCompactForm(false)` إلى تخصيص عمود مستقل للحقل المتداخل، ما ينتج نموذج المخطط التفصيلي غير المضغوط.
  - النموذج المضغوط وضع فرعي من تخطيط المخطط التفصيلي. لذلك، يؤثر `GetShowInCompactForm()` في العرض فقط عندما تُرجع `GetShowInOutlineForm()` القيمة `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - تُرجع الدالة التي تقرأ القيمة `bool` الحالية.
  - تكون قيمتها الافتراضية `true` في الجدول المحوري المُنشأ حديثًا.
  - عندما تُرجع `GetShowSubtotalAtTop()` القيمة `true`، يظهر المجموع الفرعي للعنصر الخارجي في صف العنصر نفسه، في أعلى المجموعة.
  - يؤدي استدعاء `SetShowSubtotalAtTop(false)` إلى وضع المجموع الفرعي بعد صفوف التفاصيل الخاصة بالمجموعة، في صف منفصل يحمل اسم العنصر متبوعًا بكلمة `Total`، مثل `West Total`.

{{% alert color="primary" %}}
تتفاعل الإعدادات الثلاثة. يؤثر `GetShowInCompactForm()` في العرض فقط عندما تُرجع `GetShowInOutlineForm()` القيمة `true`، ويعرض التخطيط الجدولي الذي ينتجه `SetShowInOutlineForm(false)` صفوف المجاميع الفرعية أسفل مجموعاتها، أيًا كانت القيمة التي تُرجعها `GetShowSubtotalAtTop()`.
{{% /alert %}}

طبّق هذه الإعدادات على حقل الصف الخارجي، أي الحقل الذي تحتوي عناصره على الحقل المتداخل. بعد تغيير أي إعداد، استدعِ `PivotTable.CalculateData()` حتى يعكس نطاق الجدول المحوري المعروض التخطيط الجديد. تُحفظ قيم الإعدادات في تعريف الجدول المحوري وتبقى سارية بعد حفظ المصنف وإعادة تحميله.
كما توفر Aspose.Cells اختصارات التالية، وهي طرق لا تتطلب معاملات وتطبَّق على الجدول بأكمله:
- `PivotTable.ShowInCompactForm()` يستدعي `SetShowInOutlineForm(true)` و`SetShowInCompactForm(true)` على كل حقل من حقول الصف.
- `PivotTable.ShowInOutlineForm()` يستدعي `SetShowInOutlineForm(true)` و`SetShowInCompactForm(false)` على كل حقل من حقول الصف.
- `PivotTable.ShowInTabularForm()` يستدعي دالتي التعيين كلتيهما بقيمة `false` على كل حقل من حقول الصف.
`ShowInTabularForm()` هي طريقة من طرق `PivotTable`. أما لحقل واحد، فاستدعِ `SetShowInOutlineForm(false)` على ذلك الحقل لاستخدام التخطيط الجدولي.

## **سيناريوهات الاستخدام الممكنة**
- **تقليل العرض الأفقي:** يصبح التقرير الذي يحتوي على عدة حقول صفوف متداخلة عريضًا في نموذج المخطط التفصيلي لأن كل حقل يشغل عمودًا. يحافظ النموذج المضغوط على تسميات الصفوف في عمود واحد، مما يوفر مساحة أفقية.
- **إنتاج قائمة جدولية:** يفضل بعض القرّاء قائمةً جدولية تبدأ فيها كل مجموعة بالتسمية الخارجية وأول عنصر داخلي متجاورين، ثم تظهر صفوف التفاصيل المتبقية، وتُختتم بصف مجموع فرعي منفصل. يؤدي إيقاف تخطيط المخطط التفصيلي إلى إنتاج هذه النتيجة.
- **إنشاء تقارير بأسلوب محاسبي:** قد يتطلب التقرير المحاسبي أن يأتي كل مجموع فرعي بعد صفوف التفاصيل الخاصة بمجموعته. ينقل استدعاء `SetShowSubtotalAtTop(false)` كل مجموع فرعي إلى أسفل المجموعة.

## **عرض التسميات المتداخلة في عمود منفصل**
يتحكم `PivotField.GetShowInCompactForm()` في ما إذا كانت تسميات الحقل المتداخل تشترك مع تسميات الحقل الخارجي في العمود نفسه. يبدأ الجدول المحوري الذي أُنشئ بواسطة Aspose.Cells في النموذج المضغوط.
1. أنشئ المصنف النموذجي والجدول المحوري.
2. أضف `region` ثم `quarter` إلى منطقة الصفوف، وأضف `sales` إلى منطقة البيانات، واستدعِ `CalculateData()`.
3. اقرأ التخطيط المضغوط الافتراضي من الخلايا المعروضة.
4. استدعِ `SetShowInCompactForm(false)` على `pivotTable.GetRowFields().Get(0)`، ثم استدعِ `CalculateData()` مرة أخرى.
5. اقرأ تخطيط المخطط التفصيلي، واحفظ المصنف باسم `outputPivotFieldOutlineForm.xlsx`.
قبل التغيير، يكون التخطيط كما يلي:
- تحتوي `E2` على `Row Labels`.
- تحتوي `E4` على `Q1`.
- تحتوي `F3` على `60`.
- تشارك تسمية الربع مع تسميات المنطقة في العمود E، بينما تشغل القيم العمود F.
- يغطي نطاق الجدول المحوري المعروض `E2:F12`.
بعد استدعاء `SetShowInCompactForm(false)`، تنتقل التسميات المتداخلة إلى عمود خاص بها، بينما يبقى تخطيط المخطط التفصيلي مُمكّنًا. يصبح التخطيط كما يلي:
- تحتوي `F2` على `quarter`.
- تحتوي `F4` على `Q1`.
- تحتوي `G3` على `60`.
- تشغل التسميات المتداخلة الآن العمود F، وتشغل القيم العمود G.
- يتسع نطاق الجدول المحوري المعروض إلى `E2:G12`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **إيقاف تخطيط المخطط التفصيلي**
يتحكم `PivotField.GetShowInOutlineForm()` في ما إذا كان الحقل يستخدم تخطيط المخطط التفصيلي. يؤدي استدعاء `SetShowInOutlineForm(false)` إلى تعطيل هذا التخطيط وإنتاج ترتيب جدولي:
- يتشارك أول عنصر متداخل صفه مع التسمية الخارجية.
- لا تتكرر التسمية الخارجية في صفوف التفاصيل التالية للمجموعة.
- تنتهي كل مجموعة بصف مجموع فرعي منفصل.
- لا يؤثر `GetShowInCompactForm()` عندما تُرجع `GetShowInOutlineForm()` القيمة `false`، ولذلك يترك المثال هذا الإعداد على قيمته الافتراضية.
1. أنشئ الجدول المحوري النموذجي نفسه من البداية.
2. استدعِ `SetShowInOutlineForm(false)` على `pivotTable.GetRowFields().Get(0)` واستدعِ `CalculateData()`.
3. اقرأ التخطيط الجدولي من الخلايا المعروضة.
4. احفظ المصنف باسم `outputPivotFieldTabularLayout.xlsx`.
يغطي التخطيط الجدولي النطاق `E2:G12`. رؤوسه هي `Row Labels` في `E2`، و`quarter` في `F2`، و`Sum of sales` في `G2`.
تشغل مجموعة `West` الصفوف 3–5:
- القيمة في `E3` هي `West`، وفي `F3` هي `Q1`، وفي `G3` هي `40`.
- القيمة في `F4` هي `Q2`، وفي `G4` هي `20`. تسمية المنطقة غائبة عن الصف 4.
- القيمة في `E5` هي `West Total`، وفي `G5` هي `60`.
تشغل مجموعة `East` الصفوف 6–8:
- القيمة في `E6` هي `East`، وفي `F6` هي `Q1`، وفي `G6` هي `10`.
- القيمة في `F7` هي `Q2`، وفي `G7` هي `60`.
- القيمة في `E8` هي `East Total`، وفي `G8` هي `70`.
تشغل مجموعة `North` الصفوف 9–11:
- القيمة في `E9` هي `North`، وفي `F9` هي `Q1`، وفي `G9` هي `30`.
- القيمة في `F10` هي `Q2`، وفي `G10` هي `50`.
- القيمة في `E11` هي `North Total`، وفي `G11` هي `80`.
القيمة في `E12` هي `Grand Total`، وفي `G12` هي `210`. تظهر صفوف المجاميع الفرعية المنفصلة أسفل مجموعاتها في هذا التخطيط، أيًا كانت القيمة التي تُرجعها `GetShowSubtotalAtTop()`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **إظهار المجاميع الفرعية أسفل صفوف التفاصيل**
يتحكم `PivotField.GetShowSubtotalAtTop()` في موضع المجموع الفرعي للعنصر الخارجي. في التخطيط المضغوط الافتراضي، تُرجع `GetShowSubtotalAtTop()` القيمة `true`، ويظهر المجموع الفرعي للمنطقة في صف المنطقة نفسه، في أعلى المجموعة. عند استدعاء `SetShowSubtotalAtTop(false)`، يبقى صف المنطقة يحمل تسميته دون قيمة، تليه صفوف التفاصيل، ثم تنتهي المجموعة بصف منفصل مثل `West Total`.
1. أنشئ الجدول المحوري النموذجي من الصفر واستدعِ `CalculateData()`.
2. اطبع `regionField.GetShowSubtotalAtTop()` واقرأ `F3` لعرض تخطيط المجموع الفرعي الافتراضي في الأعلى.
3. استدعِ `regionField.SetShowSubtotalAtTop(false)` واستدعِ `CalculateData()` مرة أخرى.
4. اقرأ التخطيط الجديد واحفظ المصنف باسم `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. أعد تحميل المصنف المحفوظ، واحصل على `pivotTable.GetRowFields().Get(0)` مرة أخرى، واستدعِ `GetShowSubtotalAtTop()` لإظهار أن الإعداد مخزن في الجدول المحوري.
قبل التغيير، تمتد منطقة الجدول المحوري عبر `E2:F12`:
- القيمة في `E3` هي `West`، وفي `F3` هي `60`.
- القيمة في `E4` هي `Q1`، وفي `F4` هي `40`.
- القيمة في `E5` هي `Q2`، وفي `F5` هي `20`.
- القيمة في `E6` هي `East`.
بعد التغيير، تمتد منطقة الجدول المحوري عبر `E2:F15`:
- تظل القيمة في `E3` هي `West`، لكن `F3` خالية.
- القيمة في `E4` هي `Q1`، والقيمة في `F4` هي `40`.
- القيمة في `E5` هي `Q2`، والقيمة في `F5` هي `20`.
- القيمة في `E6` هي `West Total`، والقيمة في `F6` هي `60`.
- تشغل مجموعة `East` الصفوف 7–10 وتنتهي بـ `East Total` والقيمة `70` في الصف 10.
- تشغل مجموعة `North` الصفوف 11–14 وتنتهي بـ `North Total` والقيمة `80` في الصف 14.
- القيمة في `E15` هي `Grand Total`، وفي `F15` هي `210`.
تقع صفوف المجاميع الفرعية المنفصلة في أسفل كل مجموعة. وتصبح منطقة الجدول المحوري أطول بثلاثة صفوف لأن كل مجموعة من المجموعات الإقليمية الثلاث تكتسب صف مجموع فرعي منفصل.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **مقالات ذات صلة**
- [فرز حقل الجدول المحوري تلقائيًا](/cells/ar/cpp/auto-sort-pivot-field/)
- [فرز حقل الجدول المحوري يدويًا](/cells/ar/cpp/manual-sort-pivot-field/)
- [توسيع عناصر حقل الجدول المحوري وطيها](/cells/ar/cpp/expand-and-collapse-pivot-field-items/)
- [تجميع حقول الجدول المحوري في الجدول المحوري](/cells/ar/cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المتقطع لعناصر حقل الجدول المحوري](/cells/ar/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}