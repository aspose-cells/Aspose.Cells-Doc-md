---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: فرز عناصر حقل PivotTable يدويًا في Aspose.Cells for Java باستخدام التحركات النسبية، المواقع المطلقة، تبادل العناصر، وتحريك العقدة الأب.
keywords: Aspose.Cells, Java, جدول محوري, حقل Pivot, فرز يدوي, عناصر Pivot, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /ar/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يسمح Microsoft Excel للمستخدمين بسحب عناصر حقل PivotTable إلى أي موقع. يمكن أن يختلف الترتيب المخصص الناتج عن ترتيب البيانات المصدر أو الترتيب الأبجدي.
توفر Aspose.Cells for Java 26.11 عدة واجهات برمجة تطبيقات حالية لإنشاء ترتيب يدوي للعناصر:
- `PivotItem.move(int offset)` ينقل العنصر أعلى أو أسفل بعدد نسبي من المواضع.
- `PivotItem.getPosition()` يحصل على أو `PivotItem.setPosition(int)` يضبط الموضع الصفري للعنصر داخل حقله.
- `PivotItemCollection.swapItem(int index1, int index2)` يبادل عنصرين في مواضعهما الحالية.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` ينقل عنصرًا داخل عقدة الأب عندما تكون عدة حقول متداخلة في مساحة الصف أو العمود.
يمكن الوصول إلى عناصر الحقل عبر مجموعة `PivotItems` الخاصة بالحقل. على سبيل المثال، `productField.getPivotItems().get("cherry")` تُعيد العنصر `cherry` من الحقل `product`.
يتم احترام الترتيب اليدوي طالما أن الحقل غير مُرتّب تلقائيًا. تحديث ترتيب العنصر يحدّث مجموعة عناصر PivotTable. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `pivotTable.calculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.getPositionInSameParentNode()` مهجور. استخدم `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` لنقل عنصر داخل العقدة الأب.
- `PivotItem.move(int offset, boolean isSameParent)` مهجور. استخدم `PivotItem.move(int)` للانتقالات الأخرى و `PivotTable.moveItem(...)` للانتقالات داخل عقدة الأب.
- `PivotItem.getIndex()` مهجور. استخدم `PivotItem.getPosition()`.
- `PivotItemCollection.changeitemsOrder(int, int)` مهجور. استخدم `PivotItemCollection.swapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- حقل الحالة أو الأولوية يقرَأ أفضل بترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا بترتيب البيانات المصدر.
- يحتاج تقرير إلى اتباع تسلسل ثابت للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- عنصر واحد فقط في غير مكانه، مثل عنصر جديد يجب أن يكون في الأعلى أو الأسفل، وتحريك هذا العنصر أكثر فعالية من فرز الحقل بالكامل.
- حقلان متداخلان في منطقة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.move(int offset)` يغيّر موضع العنصر نسبةً إلى موضعه الحالي:
- الموضع السالب ينقل العنصر للأعلى.
- الموضع الموجب ينقل العنصر للأسفل.
- الموضع `0` يترك العنصر في موضعه الحالي.
- إذا كان الموضع سيتجاوز أول أو آخر موقع، يتوقف العنصر عند الحد دون إطلاق استثناء.
جميع الأمثلة تستخدم البيانات المصدر التالية. كل مثال هو برنامج كامل مستقل يستورد `com.aspose.cells.*`، يُعيد إنشاء البيانات المصدر، ينشئ مصنفه الخاص وPivotTable، ولا يعتمد على مثال آخر.
| صف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لنقل العناصر بموضع نسبي:
1. أنشئ مصنفًا واملأ الخلايا `A1:C6` بالبيانات النموذجية المشتركة.
2. أنشئ PivotTable مباشرةً عن طريق إسناد نتيجة `worksheet.getPivotTables().add("=A1:C6", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدم `addFieldToArea` لإضافة `product` إلى منطقة الصفوف و`amount` إلى منطقة البيانات، ثم استدعِ `pivotTable.calculateData()`.
4. احصل على حقل `product` عبر `pivotTable.getRowFields().get(0)`.
5. انقل `cherry` إلى الأعلى باستخدام `productField.getPivotItems().get("cherry").move(-4)`.
6. انقل `banana` إلى الأسفل بمكانين باستخدام `productField.getPivotItems().get("banana").move(2)`.
7. استدعِ `pivotTable.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة من نطاق PivotTable.
8. اطبع التسميات المعروضة و`productField.getPivotItems().get("banana").getPosition()`.
9. احفظ المصنف باسم `outputManualSortByMove.xlsx`.
ترتيب العناصر المعروض هو `cherry apple carrot potato banana`. الموضع الصفري للعنصر `banana` هو `4`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.getPosition()` و`PivotItem.setPosition(int)` يقرآن ويكتبان موضع العنصر الصفري بين جميع عناصر حقلّه. ضبط الموضع ينقل العنصر إلى ذلك الموضع، والعناصر بين الموضعين القديم والجديد تتحرك بمقدار واحد.
القيمة الأقل من `0` تُعامل كأول موضع؛ والقيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.getItems()` يسرد عناوين العناصر بترتيبها الحالي. `PivotField.getOriginalItems()` يحتفظ بترتيب البيانات المصدر، مما يتيح مقارنة التسلسل الحالي بالأصلي.
استخدم الخطوات التالية لتعيين مواضع العناصر المطلقة:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ PivotTable.
2. استخدم `addFieldToArea` لإضافة `product` إلى منطقة الصفوف و`amount` إلى منطقة البيانات، ثم احسب PivotTable.
3. احصل على حقل `product` وعنصر `cherry`.
4. اقرأ واطبع الموضع الأولي للعنصر `cherry`، وهو `4`.
5. انقل `cherry` إلى الموضع الأول باستخدام `cherry.setPosition(0)`.
6. انقل `apple` إلى الموضع الأخير باستخدام `productField.getPivotItems().get("apple").setPosition(4)`.
7. استدعِ `pivotTable.calculateData()`.
8. اطبع ترتيب العناصر الحالي والترتيب الأصلي للبيانات.
9. اطبع الموضع النهائي للعنصر `cherry`.
10. احفظ المصنف باسم `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. يظل ترتيب المصدر الأصلي `apple banana carrot potato cherry`، والموضع النهائي للعنصر `cherry` هو `0`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **تبديل عنصرين**
`PivotItemCollection.swapItem(int index1, int index2)` يبدل عنصرين في نداء واحد. وهو التحميل الزائد الوحيد للطريقة `swapItem`.
كلا المعاملين هما موضعان صفريان في ترتيب الحقل الحالي. لا يشيران إلى فهارس في البيانات المصدر الأصلية. فهارس خارج المجموعة تسبب استثناء `java.lang.IndexOutOfBoundsException`. تمكين نفس الفهرس مرتين يبقي الترتيب دون تغيير.
استخدم الخطوات التالية لتبديل عناصر PivotTable:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ PivotTable مع `product` في منطقة الصفوف و`amount` في منطقة البيانات.
2. احسب PivotTable واحصل على `productField.getPivotItems()` ككائن `PivotItemCollection`.
3. بدّل المواضع `0` و `4`.
4. بدّل المواضع `1` و `3`.
5. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
6. اطبع التسميات المعروضة.
7. احفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المعروض هو `cherry potato carrot banana apple`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **نقل عنصر داخل عقدة الأب**
عند وجود عدة حقول متداخلة في مساحة الصف أو العمود، كل عنصر من حقل داخلي ينتمي إلى العنصر الأب المعروض فوقه. كل من `PivotItem.move` و`PivotItem.getPosition()` يحسبان المواضع عبر جميع عناصر الحقل، بغض النظر عن عقدة الأب. وبالتالي، قد يتخطى الموضع النسبي `1` عناصر تتبع عقدة أخرى.
استخدم `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد مساحة الحقل وهو إما `PivotFieldType.ROW` أو `PivotFieldType.COLUMN`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي إلى العنصر المُنقَل.
- مسار مثل `fruit`, `cherry` يحدد `cherry` داخل عقدة `fruit`.
- مسار يحتوي على عنوان واحد يحدد عنصرًا من الحقل الخارجي.
- عندما تكون `absolute` `true`، يكون `offset` هو الموضع الهدف داخل العقدة: `0` هو أول موضع، والقيمة السلبية هي آخر موضع، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند الأخير.
- عندما تكون `absolute` `false`, يكون `offset` عددًا نسبيًا من المواضع. القيمة السلبية تنقل العنصر للأعلى.
- العنصر لا يغادر عقدة الأب أبدًا.
- أي موضع أو هدف يتجاوز الشقيقة الأولى أو الأخيرة يتوقف عند الحد.
- إذا لم يحدد المسار عنصرًا من الحقل المحدد، يبقى الترتيب دون تغيير.
`pivotTable.moveItem` هو التحميل الزائد الوحيد لهذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد صفوف متداخلة:
1. أنشئ المصنف واملأ البيانات النموذجية المشتركة في `A1:C6`.
2. أنشئ PivotTable باستخدام `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. استخدم `addFieldToArea` لإضافة `category` ثم `product` إلى منطقة الصفوف، وأضف `amount` إلى منطقة البيانات.
4. استدعِ `pivotTable.calculateData()`.
5. انقل `cherry` إلى الموضع الأول داخل عقدة `fruit` باستخدام `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)`.
6. انقل `potato` أعلى موضع واحد داخل عقدة `vegetable` باستخدام `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)`.
7. انقل عقدة `vegetable` الخارجية نفسها إلى الأعلى باستخدام `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)`.
8. استدعِ `pivotTable.calculateData()` واقرأ تسميات الصفوف المعروضة.
9. اطبع التسميات المعروضة.
10. احفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. أعد تحميل المصنف باستخدام `new Workbook("outputManualSortInNode.xlsx")`.
12. احصل على PivotTable المعاد تحميله، استدعِ `calculateData()`, اقرأ التسميات مرة أخرى، واطبعها لإظهار أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المعروضة قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
يطبق الترتيب اليدوي طالما أن الحقل غير مُرتّب تلقائيًا. استدعاء `PivotField.sortBy(SortOrder.ASCENDING)` أو `PivotField.sortBy(SortOrder.DESCENDING)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.sortBy(SortOrder.NATURAL)` يعيد التبديل إلى الترتيب اليدوي.
تستخدم حقول الأعمدة نفس استدعاءات `pivotTable.moveItem` كما في حقول الصف. على سبيل المثال، `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` ينقل `Q2` قبل العنصر الذي يسبقه.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/java/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/java/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}