---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: فرز عناصر حقل جدول محوري يدويًا في Aspose.Cells for Node.js via Java باستخدام التحركات النسبية، المواضع المطلقة، تبادل العناصر، وتحريك العناصر داخل العقدة الأب.
keywords: Aspose.Cells, Node.js via Java, جدول محوري, حقل جدول محوري, فرز يدوي, عناصر جدول محوري, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ar/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يتيح Microsoft Excel للمستخدمين سحب عناصر حقل جدول محوري إلى أي موضع. قد يختلف الترتيب المخصص الناتج عن ترتيب البيانات الأصلية أو الترتيب الأبجدي.
توفر Aspose.Cells for Node.js via Java الإصدار 26.11 عدة واجهات برمجة تطبيقات حالية لتحديد ترتيب يدوي للعناصر:
- `PivotItem.move(int offset)` يقوم بتحريك العنصر لأعلى أو لأسفل بعدد نسبي من المواضع.
- `PivotItem.getPosition` و `PivotItem.setPosition(int)` يحصلان على موضع العنصر الصفري داخل حقله ويحددان هذا الموضع.
- `PivotItemCollection.swapItem(int index1, int index2)` يبدل عنصرين في مواضعهما الحالية.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` ينقل عنصرًا داخل عقدة الأب عندما تكون عدة حقول متداخلة في منطقة الصف أو العمود.
يتم الوصول إلى عناصر الحقل من خلال مجموعة `getPivotItems()` الخاصة بالحقل. على سبيل المثال، `productField.getPivotItems().get("cherry")` يُعيد العنصر `cherry` من حقل `product`.
يُحافظ على الترتيب اليدوي طالما أن الحقل غير مرتّب تلقائيًا. تعديل ترتيب العناصر يحدث تحديثًا لمجموعة عناصر جدول محوري. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `pivotTable.calculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.getPositionInSameParentNode` مهجور. استخدم `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` لنقل عنصر داخل عقدة الأب.
- `PivotItem.move(int offset, boolean isSameParent)` مهجور. استخدم `PivotItem.move(int)` للعمليات الأخرى و`pivotTable.moveItem(...)` للعمليات داخل عقدة الأب.
- `PivotItem.getIndex` مهجور. استخدم `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` مهجور. استخدم `PivotItemCollection.swapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يكون حقل الحالة أو الأولوية أكثر وضوحًا عندما يُعرض بترتيب تجاري مثل **عالي، متوسط، منخفض**، والذي لا يتبع الترتيب الأبجدي ولا ترتيب البيانات الأصلية.
- يجب أن يتبع التقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الشهور بترتيب السنة المالية.
- إذا كان عنصر واحد فقط ليس في موضعه، مثل عنصر جديد يجب أن يكون في الأعلى أو النهاية، فإن تحريك هذا العنصر أكثر كفاءة من فرز الحقل بالكامل.
- يتم تداخل حقلين في منطقة الصفوف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل أحد المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.move(int offset)` يغيّر موضع العنصر نسبةً إلى موضعه الحالي:
- الإزاحة السلبية تحرك العنصر للأعلى.
- الإزاحة الإيجابية تحرك العنصر للأسفل.
- إزاحة `0` تبقي العنصر في موضعه الحالي.
- إذا كانت الإزاحة ستحرك العنصر خارج أول أو آخر موضع، يتوقف العنصر عند الحد بدلًا من رمي استثناء.
جميع الأمثلة تستخدم البيانات المصدرية التالية. كل مثال برنامج كامل مستقل يستخدم حزمة `aspose.cells` التي تُحمَّل عبر `require("aspose.cells")`، وتُعيد إنشاء البيانات المصدرية، وتُنشئ مصنفًا وجداول محورية خاصة به، ولا تعتمد على مثال آخر.
| صف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لتحريك العناصر بإزاحة نسبية:
1. أنشئ مصنفًا واملأ الخلايا `A1:C6` بالبيانات النموذجية المشتركة.
2. أنشئ جدولًا محوريًا مباشرةً عبر إسناد نتيجة `worksheet.getPivotTables().add("=A1:C6", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدم `addFieldToArea` لإضافة `product` إلى منطقة الصفوف و `amount` إلى منطقة البيانات، ثم استدعِ `pivotTable.calculateData()`.
4. احصل على حقل `product` عبر `pivotTable.getRowFields().get(0)`.
5. حرك `cherry` إلى الأعلى باستخدام `productField.getPivotItems().get("cherry").move(-4)`.
6. حرك `banana` للأسفل بمقدار موضعين باستخدام `productField.getPivotItems().get("banana").move(2)`.
7. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة من نطاق جدول محوري.
8. اطبع التسميات المعروضة و `productField.getPivotItems().get("banana").getPosition()`.
9. احفظ المصنف باسم `outputManualSortByMove.xlsx`.
الترتيب المعروض للعناصر هو `cherry apple carrot potato banana`. الموضع الصفري لـ `banana` هو `4`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.getPosition` و `PivotItem.setPosition(int)` يقرآن ويكتبان خاصية الموضع الصفري التي تمثل موضع العنصر بين جميع عناصر حقلّه. تعيين موضع يتحرك العنصر إلى ذلك الموضع، وتتحرك العناصر التي تقع بين الموضعين القديم والجديد بمقدار واحد.
القيمة الأقل من `0` تُعامل كأول موضع. القيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.getItems()` يسرد عناوين العناصر بترتيبها الحالي. `PivotField.getOriginalItems()` يحافظ على ترتيب البيانات المصدرية، مما يسمح بمقارنة التسلسلين الحالي والأصلي.
استخدم الخطوات التالية لتعيين المواضع المطلقة للعناصر:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ جدولًا محوريًا.
2. استخدم `addFieldToArea` لإضافة `product` إلى منطقة الصفوف و `amount` إلى منطقة البيانات، ثم احسب الجدول المحوري.
3. احصل على حقل `product` وعنصره `cherry`.
4. اقرأ واطبع الموضع الأولي لـ `cherry`، وهو `4`.
5. اضبط `cherry` إلى الموضع الأول باستخدام `cherry.setPosition(0)`.
6. اضبط `apple` إلى الموضع الأخير باستخدام `productField.getPivotItems().get("apple").setPosition(4)`.
7. استدعِ `pivotTable.calculateData()`.
8. اطبع الترتيب الحالي للعناصر والترتيب الأصلي للبيانات.
9. اطبع الموضع النهائي لـ `cherry`.
10. احفظ المصنف باسم `outputManualSortByPosition.xlsx`.
الترتيب الحالي للعناصر هو `cherry banana carrot potato apple`. يبقى ترتيب المصدر الأصلي `apple banana carrot potato cherry`، والموضع النهائي لـ `cherry` هو `0`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **تبديل عنصرين**
`PivotItemCollection.swapItem(int index1, int index2)` يبدل عنصرين في مكالمة واحدة. إنه التحميل الزائد الوحيد لـ `SwapItem`.
كلا المعاملين هما موضعان صفريان في الترتيب الحالي للحقل. لا يشيران إلى فهارس في البيانات المصدرية الأصلية. إذا كان الفهرس خارج المجموعة سيسبب استثناء `java.lang.IndexOutOfBoundsException`. إذا تم تمرير نفس الفهرس مرتين يبقى الترتيب دون تغيير.
استخدم الخطوات التالية لتبادل عناصر جدول محوري:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ جدولًا محوريًا مع `product` في منطقة الصفوف و `amount` في منطقة البيانات.
2. احسب جدولًا محوريًا واحصل على `productField.getPivotItems()` كمجموعة `PivotItemCollection`.
3. ابدل الموضعين `0` و `4`.
4. ابدل الموضعين `1` و `3`.
5. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
6. اطبع التسميات المعروضة.
7. احفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المعروض هو `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **نقل عنصر داخل عقدة الأب**
عند تداخل عدة حقول في منطقة الصف أو العمود، ينتمي كل عنصر من الحقل الداخلي إلى العنصر الأب المعروض فوقه. `PivotItem.move` و `PivotItem.getPosition` يحسبان المواضع عبر جميع عناصر الحقل بغض النظر عن عقدة الأب. لذلك، إزاحة نسبية `1` قد تتخطى عناصر تنتمي إلى عقدة أخرى.
استخدم `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد منطقة الحقل ويكون إما `AsposeCells.PivotFieldType.ROW` أو `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي حتى العنصر الذي يتم تحريكه.
- مسار مثل `fruit`, `cherry` يحدد `cherry` داخل عقدة `fruit`.
- مسار يحتوي على عنوان واحد يشير إلى عنصر في الحقل الخارجي.
- عند كون `absolute` قيمته `true`, يكون `offset` هو الموضع الهدف داخل العقدة: `0` هو الموضع الأول، القيمة السلبية تمثل الموضع الأخير، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند الموضع الأخير.
- عند كون `absolute` قيمته `false`, يكون `offset` عددًا نسبيًا من المواضع. القيمة السلبية تحرك العنصر للأعلى.
- العنصر لا يترك عقدة الأب أبدًا.
- إزاحة أو موضع هدف يتجاوز الشقيقة الأولى أو الأخيرة يتوقف عند ذلك الحد.
- إذا لم يحدد المسار عنصرًا في الحقل المحدد، يبقى الترتيب دون تغيير.
`pivotTable.moveItem` هو التحميل الزائد الوحيد لهذه الدالة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد الصفوف المتداخلة:
1. أنشئ المصنف واملأ البيانات النموذجية المشتركة في `A1:C6`.
2. أنشئ جدولًا محوريًا باستخدام `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. استخدم `addFieldToArea` لإضافة `category` ثم `product` إلى منطقة الصفوف، وأضف `amount` إلى منطقة البيانات.
4. استدعِ `pivotTable.calculateData()`.
5. حرك `cherry` إلى الموضع الأول داخل عقدة `fruit` باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. حرك `potato` مكانًا واحدًا إلى الأعلى داخل عقدة `vegetable` باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. حرك عقدة `vegetable` الخارجية نفسها إلى الأعلى باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
9. اطبع التسميات المعروضة.
10. احفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. أعد تحميل المصنف باستخدام `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. احصل على جدول محوري مُعاد التحميل، استدعِ `calculateData()`، ثم اقرأ التسميات مرة أخرى واطبعها لتظهر أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المعروضة قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
يطبق الترتيب اليدوي طالما أن الحقل غير مرتّب تلقائيًا. استدعاء `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` أو `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` يعيد التبديل إلى الترتيب اليدوي.
تستخدم الحقول العمودية نفس استدعاءات `pivotTable.moveItem` كما في الحقول الصفية. على سبيل المثال، `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` يحرك `Q2` قبل العنصر الذي يسبقه.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/nodejs-java/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/nodejs-java/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}