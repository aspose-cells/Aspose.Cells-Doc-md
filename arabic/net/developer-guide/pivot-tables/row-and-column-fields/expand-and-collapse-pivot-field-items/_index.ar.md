---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلّم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة تفاصيل حقل جدول محوري بالكامل، والتحكم في أزرار التوسيع والطي عبر Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, جدول محوري, توسيع, طي, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, جدول محوري في Excel
type: docs
weight: 100
url: /ar/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض `PivotTable` الذي يحتوي على حقول متعددة في منطقة الصفوف هيكلًا هرميًا. في الهيكل الهرمي الذي يضم `category` كحقل خارجي و`product` كحقل داخلي، يحتوي كل عنصر في `category` على عناصر `product` المقابلة تحته.
توفر Aspose.Cells ثلاث أدوات تحكم منفصلة لإدارة هذا الهيكل الهرمي:
- `PivotItem.IsDetailHidden` يتحكم في حالة توسيع عنصر الجدول المحوري الفردي أو طيه.
- `PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()` تتحكمان في تفاصيل كل عنصر في الحقل.
- `PivotTable.ShowDrill` يتحكم في ظهور زرَّي التوسيع والطي `+` و`-` في منطقة تسميات الصفوف.
تُعد حالة العنصر ورؤية الأزرار أمرين منفصلين. يؤدي ضبط `ShowDrill` على `false` إلى إخفاء أزرار التوسيع والطي، دون توسيع أي عنصر من عناصر الجدول المحوري أو طيه.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()` عمليتين بلا معاملات، ويجب استدعاؤهما على نسخة `PivotField` المستهدفة.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض `PivotTable` الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر `category` خارجي مع عناصر `product` الداخلية تحته.
- قد يصعب استعراض الهياكل الهرمية الكبيرة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يُبرز الملخصات أولًا، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- تدعم Aspose.Cells التحكم على مستوى العنصر من خلال `PivotItem.IsDetailHidden`، والتحكم على مستوى الحقل من خلال `PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()`، والتحكم في رؤية أزرار التوسيع والطي من خلال `PivotTable.ShowDrill`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
`PivotItem.IsDetailHidden` هي خاصية منطقية يمكن تعيينها. اضبطها على `true` لطي العنصر وإخفاء الصفوف التي يساهم بها حقل الصفوف الداخلي. اضبطها على `false` لتوسيع العنصر وإظهار تلك الصفوف مرة أخرى.
يستخدم الهيكل الهرمي النموذجي `category` كحقل الصفوف الخارجي و`product` كحقل الصفوف الداخلي. استرجع عنصر `fruit` من خلال مفهرس السلسلة النصية في `PivotItemCollection`، مثل `field.PivotItems["fruit"]`.
استخدم التسلسل التالي للتحكم في عنصر فردي:
1. أنشئ `PivotTable` النموذجي باستخدام `sheet.PivotTables.Add("=A1:C6", 1, 4)`، واستخدم كائن `PivotTable` الذي يُرجعه مباشرةً.
2. أضف `category` إلى منطقة الصفوف أولًا، ثم `product` إلى منطقة الصفوف. أضف `amount` إلى منطقة البيانات.
3. احصل على `PivotField` الخاص بـ`category` من مجموعة حقول الصفوف في `PivotTable`.
4. اضبط `field.PivotItems["fruit"].IsDetailHidden` على `true` لطي عنصر `fruit` فقط.
5. استدع `pivotTable.CalculateData()` لتحديث تخطيط `PivotTable` المعروض.
6. اقرأ `field.PivotItems["fruit"].IsDetailHidden` مرة أخرى وتأكد من أن قيمتها `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، اضبط خاصية `IsDetailHidden` الخاصة به على `false`، ثم استدع `pivotTable.CalculateData()` مرة أخرى.
يكون التخطيط المتوقع قبل طي `fruit` كما يلي:
- `fruit` له مجموع فرعي بقيمة `105`، ويعرض `apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`.
- `vegetable` له مجموع فرعي بقيمة `60`، ويعرض `carrot` بقيمة `20`، و`potato` بقيمة `40`.
- قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تُخفى الصفوف الفرعية لـ`fruit`، ويعرض صف `fruit` القيمة `105`.
- يظل `vegetable` موسعًا ويعرض `60`، مع عرض `carrot` للقيمة `20` و`potato` للقيمة `40`.
- تظل قيمة `Grand Total` هي `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.HideAllDetails()` جميع العناصر في الحقل المحدد، بينما يوسّع `PivotField.ShowAllDetails()` جميع العناصر التي سبق طيها في ذلك الحقل. لا تتطلب أي من الدالتين معاملات.
طبّق العملية على الحقل الخارجي `category` بحيث تتأثر تفاصيل `product` الداخلية الواقعة أسفل كل عنصر في `category`. استدع `pivotTable.CalculateData()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في حقل بأكمله:
1. أنشئ `PivotTable` النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. احصل على `PivotField` الخاص بـ`category` من مجموعة حقول الصفوف.
3. استدع `categoryField.HideAllDetails()` دون أي معاملات.
4. استدع `pivotTable.CalculateData()`.
5. تأكد من أن ما يبقى هو `fruit` بقيمة `105`، و`vegetable` بقيمة `60`، و`Grand Total` بقيمة `165` فقط.
6. استدع `categoryField.ShowAllDetails()` دون أي معاملات.
7. استدع `pivotTable.CalculateData()` مرة أخرى.
8. تأكد من استعادة الهيكل الهرمي بالكامل.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
يحتوي الهيكل الهرمي المستعاد على `fruit` بقيمة `105`، و`apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`، و`vegetable` بقيمة `60`، و`carrot` بقيمة `20`، و`potato` بقيمة `40`، و`Grand Total` بقيمة `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
`PivotTable.ShowDrill` هي خاصية منطقية عادية بقيمة افتراضية `true`. تمثل في Excel خيار **إظهار أزرار التوسيع والطي** ضمن خيارات `PivotTable`.
اضبط `ShowDrill` على `false` لإخفاء زرَّي التوسيع والطي `+` و`-` بجوار تسميات الصفوف. تُخزَّن الخاصية في تعريف `PivotTable` تحت اسم السمة `showDrill`، وتظل كما هي بعد حفظ المصنف وإعادة تحميله.
يتحكم `ShowDrill` في رؤية الأزرار فقط، ولا يغيّر حالة توسيع عناصر الجدول المحوري أو طيها. لا تخلط بينه وبين `EnableDrilldown`، الذي يتحكم في الانتقال بالنقر المزدوج إلى صفوف المصدر، بدلًا من التحكم في عرض أدوات توسيع الهيكل الهرمي.
استخدم التسلسل التالي لإخفاء الأزرار والتأكد من حفظ الإعداد:
1. أنشئ `PivotTable` النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. تأكد من أن قيمة `ShowDrill` في `PivotTable` الجديد هي `true`.
3. اضبط `pivotTable.ShowDrill` على `false` دون تغيير `EnableDrilldown`.
4. استدع `pivotTable.CalculateData()` لتحديث تخطيط `PivotTable`.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص `PivotTable` الأول في ورقة العمل الأولى، وتأكد من أن قيمة `ShowDrill` تبقى `false`.
لا يظهر زرّا التوسيع والطي `+` و`-` بجوار تسميات الصفوف. تحتفظ عناصر الجدول المحوري بحالة التوسيع أو الطي الحالية. ولأن العينة لا تطبق طيًا صريحًا لأي عنصر، يظل الهيكل الافتراضي للعناصر موسعًا.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/net/discrete-group-pivot-fields/)
- [إظهار أفضل 10 أو الترشيح في الجدول المحوري](/cells/ar/net/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}