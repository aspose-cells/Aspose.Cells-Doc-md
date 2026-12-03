---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: قم بفرز عناصر حقول جدول محوري يدويًا في Aspose.Cells for Node.js via C++ باستخدام التحركات النسبية، المواضع المطلقة، تبادل العناصر، وتحركات العقدة الأب.
keywords: Aspose.Cells, Node.js via C++, جدول محوري, حقل محوري, فرز يدوي, عناصر محورية, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ar/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يتيح Microsoft Excel للمستخدمين سحب عناصر حقل جدول محوري إلى أي موضع. يمكن أن يختلف الترتيب المخصص الناتج عن كلٍ من ترتيب البيانات المصدر والترتيب الأبجدي.
Aspose.Cells for Node.js via C++ 26.11 يوفر عدة واجهات برمجة تطبيقات حالية لإنشاء ترتيب يدوي للعناصر:
- `PivotItem.move(int offset)` ينقل عنصرًا لأعلى أو لأسفل بعدد نسبي من المواضع.
- `PivotItem.position` يحصل على أو يضبط الموضع الصفري للعنصر داخل حقله.
- `PivotItemCollection.swapItem(int index1, int index2)` يبادل عنصرين في مواضيعهما الحالية.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` ينقل عنصرًا داخل العقدة الأب عندما تكون حقول متعددة متداخلة في منطقة الصف أو العمود.
يمكن الوصول إلى عناصر الحقل من خلال مجموعة `getPivotItems()` الخاصة بالحقول. على سبيل المثال، `productField.getPivotItems().get("cherry")` تُعيد عنصر `cherry` من حقل `product`.
يُحترم الترتيب اليدوي ما دام الحقل غير مُرتّب تلقائيًا. يؤدي تغيير ترتيب العناصر إلى تحديث مجموعة عناصر جدول المحوري. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `pivotTable.calculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.positionInSameParentNode` مهجور. استخدم `pivotTable.moveItem(PivotFieldType, string[], bool, int)` لنقل عنصر داخل عقدة الأب.
- `PivotItem.move(int offset, bool isSameParent)` مهجور. استخدم نسخة المعامل الواحد `PivotItem.move(int)` لكافة التحركات الأخرى و `pivotTable.moveItem(...)` للتحركات داخل العقدة الأب.
- `PivotItem.index` مهجور. استخدم `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` مهجور. استخدم `PivotItemCollection.swapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- حقل الحالة أو الأولوية يُقرأ بشكل أفضل بترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا يتبع ترتيب البيانات المصدر.
- يجب أن يتبع تقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- عنصر واحد فقط في غير موضعه، مثل عنصر جديد يجب أن يكون في الأعلى أو النهاية، وتحريك ذلك العنصر أكثر كفاءة من فرز الحقل بالكامل.
- حقلان متداخلان في منطقة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.move(int offset)` يغيّر موضع العنصر بالنسبة لموضعه الحالي:
- موضع سلبي يتحرك العنصر إلى الأعلى.
- موضع إيجابي يتحرك العنصر إلى الأسفل.
- موضع `0` يترك العنصر في مكانه.
- إذا كان التحرك يتجاوز الموضع الأول أو الأخير، يتوقف العنصر عند ذلك الحد دون إلقاء استثناء.
جميع الأمثلة تستخدم البيانات المصدرية التالية. كل مثال هو برنامج مستقل كامل يعيد إنشاء البيانات المصدرية، وينشئ مصنفه وجدوله المحوري الخاص، ولا يعتمد على مثال آخر.
| الصف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لتحريك العناصر بموضع نسبي:
1. إنشاء مصنف وتعبئة الخلايا `A1:C6` بالبيانات النموذجية المشتركة.
2. إنشاء جدول محوري مباشرةً عبر إسناد نتيجة `worksheet.getPivotTables().add("=A1:C6", 1, 4)` إلى متغيّر `PivotTable`.
3. استخدم `addFieldToArea` لإضافة `product` إلى منطقة الصفوف و `amount` إلى منطقة البيانات، ثم استدعِ `pivotTable.calculateData()`.
4. الحصول على حقل `product` عبر `pivotTable.getRowFields().get(0)`.
5. تحريك `cherry` إلى الأعلى باستخدام `productField.getPivotItems().get("cherry").move(-4)`.
6. تحريك `banana` إلى الأسفل بموقعين باستخدام `productField.getPivotItems().get("banana").move(2)`.
7. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة من نطاق جدول المحوري.
8. طباعة التسميات المعروضة و`productField.getPivotItems().get("banana").position`.
9. حفظ المصنف باسم `outputManualSortByMove.xlsx`.
ترتيب العناصر المعروض هو `cherry apple carrot potato banana`. الموضع الصفري للعنصر `banana` هو `4`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.position` هي خاصية عددية صحيحة (صفرية) تُحصل أو تُضبط لتمثيل موضع العنصر بين جميع عناصر حقله. تعيين موضع ينقل العنصر إلى ذلك الموضع، وتتحرك العناصر الواقعة بين الموضعين القديم والجديد بمقدار موضع واحد.
القيمة الأقل من `0` تُعامل كأول موضع. القيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.getItems()` تسرد عناوين العناصر بالترتيب الحالي. `PivotField.getOriginalItems()` تحتفظ بترتيب البيانات المصدرية، مما يسمح بمقارنة التسلسل الحالي بالأصل.
استخدم الخطوات التالية لتعيين مواضع العناصر بصورة مطلقة:
1. إنشاء المصنف، تعبئة البيانات النموذجية المشتركة، وإنشاء جدول المحوري.
2. استخدم `addFieldToArea` لإضافة `product` إلى منطقة الصفوف و `amount` إلى منطقة البيانات، ثم احسب جدول المحوري.
3. الحصول على حقل `product` وعناصره، خصوصًا العنصر `cherry`.
4. قراءة وطباعة الموضع الأولي للعنصر `cherry`، والذي يساوي `4`.
5. تعيين `cherry.setPosition(0)`.
6. تعيين `productField.getPivotItems().get("apple").position = 4`.
7. استدعِ `pivotTable.calculateData()`.
8. طباعة ترتيب العناصر الحالي والترتيب الأصلي للبيانات المصدرية.
9. طباعة الموضع النهائي للعنصر `cherry`.
10. حفظ المصنف باسم `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. يبقى ترتيب المصدر الأصلي `apple banana carrot potato cherry`، والموضع النهائي للعنصر `cherry` هو `0`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **تبديل عنصرين**
`PivotItemCollection.swapItem(int index1, int index2)` يبدل عنصرين في مكالمة واحدة. وهو النسخة الوحيدة المتاحة من `swapItem`.
كلا المعاملين يمثلان مواضع صفرية في ترتيب الحقل الحالي. لا يشيران إلى الفهارس في البيانات المصدرية الأصلية. إذا كان الفهرس خارج المجموعة ينتج عنه `Error` عادي. تعيين نفس الفهرس مرتين يترك الترتيب دون تغيير.
استخدم الخطوات التالية لتبديل عناصر جدول المحوري:
1. إنشاء المصنف، تعبئة البيانات النموذجية المشتركة، وإنشاء جدول المحوري مع `product` في منطقة الصفوف و `amount` في منطقة البيانات.
2. حساب جدول المحوري والحصول على `productField.getPivotItems()` كـ `PivotItemCollection`.
3. تبديل الموضعين `0` و `4` باستخدام `productField.getPivotItems().swapItem(0, 4)`.
4. تبديل الموضعين `1` و `3` باستخدام `productField.getPivotItems().swapItem(1, 3)`.
5. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
6. طباعة التسميات المعروضة.
7. حفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المعروض هو `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **نقل عنصر داخل عقدة الأب**
عند وجود عدة حقول متداخلة في منطقة الصف أو العمود، ينتمي كل عنصر من الحقل الداخلي إلى العنصر الأب المعروض فوقه. `PivotItem.move` و `PivotItem.position` يحسبان المواضع عبر جميع عناصر الحقل، بغض النظر عن العقدة الأب. وبالتالي، قد يتجاوز التحرك النسبي `1` العناصر التي تنتمي إلى عقدة أخرى.
استخدم `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد منطقة الحقل ويكون إما `AsposeCells.PivotFieldType.Row` أو `AsposeCells.PivotFieldType.Column`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي إلى العنصر المراد تحريكه.
- مسار مثل `fruit`, `cherry` يحدد `cherry` داخل عقدة `fruit`.
- مسار يحتوي على عنوان واحد يحدد عنصرًا من الحقل الخارجي.
- عندما يكون `absolute` `true`، يكون `offset` هو الموضع الهدف داخل العقدة: `0` هو أول موضع، والقيمة السلبية هي آخر موضع، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند آخر موضع.
- عندما يكون `absolute` `false`, يكون `offset` عددًا نسبيًا من المواضع. القيمة السلبية تحرك العنصر للأعلى.
- لا يغادر العنصر عقدة الأب.
- أي إزاحة أو موضع هدف يتجاوز الشقيقة الأولى أو الأخيرة يتوقف عند ذلك الحد.
- إذا لم يحدد المسار عنصرًا من الحقل المحدد، يظل الترتيب دون تغيير.
`pivotTable.moveItem` هو النسخة الوحيدة من هذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد الصفوف المتداخلة:
1. إنشاء المصنف وتعبئة البيانات النموذجية المشتركة في `A1:C6`.
2. إنشاء جدول المحوري عبر `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. استخدم `addFieldToArea` لإضافة `category` ثم `product` إلى منطقة الصفوف، وأضف `amount` إلى منطقة البيانات.
4. استدعِ `pivotTable.calculateData()`.
5. تحريك `cherry` إلى الموضع الأول داخل عقدة `fruit` باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. تحريك `potato` موقعًا واحدًا للأعلى داخل عقدة `vegetable` باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. تحريك عقدة `vegetable` الخارجية نفسها إلى الأعلى باستخدام `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
9. طباعة التسميات المعروضة.
10. حفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. إعادة تحميل ذلك المصنف عبر `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. الحصول على جدول المحوري المعاد تحميله، استدعِ `calculateData()`, اقرأ التسميات مرة أخرى، واطبعها لإظهار أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المعروضة قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
يُطبق الترتيب اليدوي ما دام الحقل غير مُرتّب تلقائيًا. استدعاء `PivotField.sortBy(SortOrder.Ascending)` أو `PivotField.sortBy(SortOrder.Descending)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.sortBy(SortOrder.Natural)` يعيد الترتيب إلى الوضع اليدوي.
تستخدم الحقول العمودية نفس استدعاءات `pivotTable.moveItem` كما في الحقول الصفية. على سبيل المثال، `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` ينقل `Q2` قبل العنصر الذي يسبقه.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/nodejs-cpp/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/nodejs-cpp/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}