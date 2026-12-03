---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: فرز عناصر حقل جدول محوري يدويًا في Aspose.Cells for .NET باستخدام التحركات النسبية، المواضع المطلقة، تبديل العناصر، وتحركات عقدة الأب.
keywords: Aspose.Cells, .NET, جدول محوري, حقل محوري, فرز يدوي, عناصر محورية, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ar/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يتيح Microsoft Excel للمستخدمين سحب عناصر حقل جدول محوري إلى أي موضع. قد يختلف الترتيب المخصص الناتج عن ترتيب البيانات الأصلي أو الترتيب الأبجدي.
Aspose.Cells for .NET 26.11 يوفر العديد من واجهات برمجة التطبيقات الحالية لتحديد ترتيب يدوي للعناصر:
- `PivotItem.Move(int offset)` ينقل عنصرًا إلى أعلى أو أسفل بعدد نسبي من المواقع.
- `PivotItem.Position` يحصل على أو يعيّن الموضع الصفري للعنصر داخل حقلّه.
- `PivotItemCollection.SwapItem(int index1, int index2)` يستبدل عنصرين في مواضعهما الحالية.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` ينقل عنصرًا داخل عقدة الأب عندما تكون عدة حقول متداخلة في منطقة الصف أو العمود.
يتم الوصول إلى عناصر الحقل عبر مجموعة `PivotItems` الخاصة بالحقل. على سبيل المثال، `productField.PivotItems["cherry"]` تُعيد العنصر `cherry` من حقل `product`.
يتم احترام الترتيب اليدوي طالما أن الحقل غير مُرتَّب تلقائيًا. يؤدي تغيير ترتيب العناصر إلى تحديث مجموعة عناصر جدول محوري. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.PositionInSameParentNode` مهجور. استخدم `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` لنقل عنصر داخل عقدة الأب.
- `PivotItem.Move(int offset, bool isSameParent)` مهجور. استخدم النسخة الحالية ذات المعامل الواحد `PivotItem.Move(int)` لجميع التحركات الأخرى و`PivotTable.MoveItem(...)` للتحركات داخل عقدة الأب.
- `PivotItem.Index` مهجور. استخدم `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` مهجور. استخدم `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- حقل الحالة أو الأولوية يُقرأ بأفضل شكل في ترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا يتبع ترتيب البيانات المصدر.
- يجب أن يتبع التقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- إذا كان عنصر واحد فقط في غير مكانه، مثل عنصر جديد يجب أن يكون في الأعلى أو النهاية، يكون نقل ذلك العنصر أكثر كفاءة من فرز الحقل بأكمله.
- تم تداخل حقلين في منطقة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.Move(int offset)` يغيّر موضع العنصر نسبةً إلى موضعه الحالي:
- إزاحة سالبة تنقل العنصر للأعلى.
- إزاحة موجبة تنقل العنصر للأسفل.
- إزاحة `0` تترك العنصر في موضعه الحالي.
- إذا كانت الإزاحة ستحرك العنصر خارج الحدود الأولى أو الأخيرة، يتوقف العنصر عند تلك الحافة بدلًا من رمي استثناء.
تستخدم جميع الأمثلة البيانات المصدرية التالية. كل مثال هو برنامج مستقل كامل يستخدم مساحات الأسماء `System`، `Aspose.Cells`، و`Aspose.Cells.Pivot`، يعيد إنشاء البيانات المصدرية، ينشئ مصنفًا وجدولًا محوريًا خاصًا به، ولا يعتمد على مثال آخر.
| الصف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لنقل العناصر بإزاحة نسبية:
1. أنشئ مصنفًا واملأ الخلايا `A1:C6` بالبيانات النموذجية المشتركة.
2. أنشئ جدولًا محوريًا مباشرةً عن طريق إسناد نتيجة `worksheet.PivotTables.Add("=A1:C6", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدم `AddFieldToArea` لإضافة `product` إلى منطقة الصف وإضافة `amount` إلى منطقة البيانات، ثم استدعِ `PivotTable.CalculateData()`.
4. احصل على حقل `product` عبر `pivotTable.RowFields[0]`.
5. انقل `cherry` إلى الأعلى باستخدام `productField.PivotItems["cherry"].Move(-4)`.
6. انقل `banana` إلى الأسفل بمقدار موقعين باستخدام `productField.PivotItems["banana"].Move(2)`.
7. استدعِ `PivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة من نطاق جدول محوري.
8. اطبع التسميات المعروضة و`productField.PivotItems["banana"].Position`.
9. احفظ المصنف باسم `outputManualSortByMove.xlsx`.
ترتيب العناصر المعروض هو `cherry apple carrot potato banana`. الموضع الصفري للعنصر `banana` هو `4`.

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.Position` هي خاصية عددية صفرية (get/set) تمثل موضع العنصر بين جميع عناصر حقلّه. تعيين موضع ينقل العنصر إلى ذلك الموضع، وتتحرك العناصر بين الموضع القديم والجديد بمقدار واحد.
القيمة الأقل من `0` تُعامل كالموضع الأول. القيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.Items` يسرد عناوين العناصر بترتيبها الحالي. `PivotField.OriginalItems` يحفظ ترتيب البيانات المصدرية، مما يسمح بمقارنة التسلسل الحالي بالأصلي.
استخدم الخطوات التالية لتعيين مواضع العناصر المطلقة:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ جدولًا محوريًا.
2. استخدم `AddFieldToArea` لإضافة `product` إلى منطقة الصف و`amount` إلى منطقة البيانات، ثم احسب الجدول المحوري.
3. احصل على حقل `product` وعنصره `cherry`.
4. اقرأ واطبع الموضع الأولي للعنصر `cherry`، وهو `4`.
5. عيّن `cherry.Position = 0`.
6. عيّن `productField.PivotItems["apple"].Position = 4`.
7. استدعِ `PivotTable.CalculateData()`.
8. اطبع ترتيب العناصر الحالي وترتيب المصدر الأصلي.
9. اطبع الموضع النهائي للعنصر `cherry`.
10. احفظ المصنف باسم `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. ترتيب المصدر الأصلي يظل `apple banana carrot potato cherry`، والموضع النهائي للعنصر `cherry` هو `0`.

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **تبديل عنصرين**
`PivotItemCollection.SwapItem(int index1, int index2)` يستبدل عنصرين في استدعاء واحد. وهو التحميل الزائد الوحيد لـ `SwapItem`.
كلا المعاملين هما مواضع صفرية في ترتيب الحقل الحالي. لا تشير إلى فهارس في البيانات المصدرية الأصلية. فهرس خارج المجموعة يتسبب في استثناء `ArgumentOutOfRangeException`. إعطاء نفس الفهرس مرتين يترك الترتيب دون تغيير.
استخدم الخطوات التالية لتبديل عناصر جدول محوري:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ جدولًا محوريًا مع `product` في منطقة الصف و`amount` في منطقة البيانات.
2. احسب جدولًا محوريًا واحصل على `productField.PivotItems` كـ `PivotItemCollection`.
3. بدّل المواضع `0` و`4`.
4. بدّل المواضع `1` و`3`.
5. استدعِ `PivotTable.CalculateData()` واقرأ تسميات الصفوف المعروضة.
6. اطبع التسميات المعروضة.
7. احفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المعروض هو `cherry potato carrot banana apple`.

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **نقل عنصر داخل عقدة الأب**
عند تداخل عدة حقول في منطقة الصف أو العمود، ينتمي كل عنصر من حقل داخلي إلى العنصر الأب المعروض فوقه. `PivotItem.Move` و`PivotItem.Position` يحسبان المواضع عبر جميع عناصر الحقل، بغض النظر عن عقدة الأب. وبالتالي، قد تتخطى إزاحة نسبية مقدارها `1` العناصر التي تنتمي إلى عقدة أخرى.
استخدم `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد منطقة الحقل وهو إما `PivotFieldType.Row` أو `PivotFieldType.Column`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي إلى العنصر الجاري نقله.
- مسار مثل `fruit`, `cherry` يحدد `cherry` داخل عقدة `fruit`.
- مسار يحتوي على تسمية واحدة يشير إلى عنصر في الحقل الخارجي.
- عندما تكون `absolute` تساوي `true`، فإن `offset` يكون الموضع المستهدف داخل العقدة: `0` هو الموضع الأول، القيمة السلبية تمثل الموضع الأخير، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند الموضع الأخير.
- عندما تكون `absolute` تساوي `false`، فإن `offset` هو عدد نسبي من المواضع. القيمة السلبية تنقل العنصر للأعلى.
- العنصر لا يترك عقدة الأب أبدًا.
- إزاحة أو موضع هدف يتجاوز الشقيقة الأولى أو الأخيرة يتوقف عند تلك الحافة.
- إذا لم يحدد المسار عنصرًا في الحقل المحدد، يظل الترتيب دون تغيير.
`PivotTable.MoveItem` هو التحميل الزائد الوحيد لهذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد صفوف متداخلة:
1. أنشئ المصنف واملأ البيانات النموذجية المشتركة في `A1:C6`.
2. أنشئ جدولًا محوريًا باستخدام `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. استخدم `AddFieldToArea` لإضافة `category` ثم `product` إلى منطقة الصف، وإضافة `amount` إلى منطقة البيانات.
4. استدعِ `PivotTable.CalculateData()`.
5. انقل `cherry` إلى الموضع الأول داخل عقدة `fruit` باستخدام `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. انقل `potato` موقعًا واحدًا أعلى داخل عقدة `vegetable` باستخدام `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. انقل عقدة `vegetable` الخارجية نفسها إلى الأعلى باستخدام `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. استدعِ `PivotTable.CalculateData()` واقرأ تسميات الصفوف المعروضة.
9. اطبع التسميات المعروضة.
10. احفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. أعد تحميل ذلك المصنف باستخدام `new Workbook("outputManualSortInNode.xlsx")`.
12. احصل على جدول محوري معاد التحميل، استدعِ `CalculateData()`، اقرأ التسميات مرة أخرى، واطبعها لإظهار أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المعروضة قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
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
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
الترتيب اليدوي ساري طالما أن الحقل غير مُرتَّب تلقائيًا. استدعاء `PivotField.SortBy(SortOrder.Ascending)` أو `PivotField.SortBy(SortOrder.Descending)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.SortBy(SortOrder.Natural)` يعيد الترتيب إلى اليدوي.
تستخدم حقول الأعمدة نفس استدعاءات `PivotTable.MoveItem` كما في حقول الصفوف. على سبيل المثال، `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` ينقل `Q2` قبل العنصر الذي يسبقه.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/net/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/net/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}