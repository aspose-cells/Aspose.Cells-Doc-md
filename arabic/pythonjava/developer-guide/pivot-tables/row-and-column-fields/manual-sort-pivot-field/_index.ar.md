---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: ترتيب عناصر حقل PivotTable يدويًا في Aspose.Cells for Python via Java باستخدام التحركات النسبية، المواضع المطلقة، تبديل العناصر، وتحركات العقدة الأب.
keywords: Aspose.Cells, Python via Java, جدول محوري, حقل محوري, ترتيب يدوي, عناصر محورية, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /ar/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يسمح Microsoft Excel للمستخدمين بسحب عناصر حقل PivotTable إلى أي موضع. يمكن أن يختلف الترتيب المخصص الناتج عن كلٍ من ترتيب البيانات الأصلية والترتيب الأبجدي.
توفر Aspose.Cells for Python via Java 26.11 عدة واجهات برمجة تطبيقات حالية لإنشاء ترتيب يدوي للعناصر:
- `PivotItem.move(int offset)` ينقل العنصر لأعلى أو لأسفل بعدد نسبي من المواضع.
- `PivotItem.getPosition()` يحصل على الموضع الصفري للعنصر داخل حقله؛ `PivotItem.setPosition(int)` يضبط الموضع.
- `PivotItemCollection.swapItem(int index1, int index2)` يبدل عنصرين في مواضعهما الحالية.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` ينقل عنصرًا داخل العقدة الأب عندما يتم تعشيق حقول متعددة في مساحة الصف أو العمود.
يتم الوصول إلى عناصر الحقل من خلال مجموعة `getPivotItems()` الخاصة بالحقل. على سبيل المثال، يُعيد `product_field.getPivotItems().get("cherry")` العنصر **cherry** لحقل **product**.
يُحترم الترتيب اليدوي طالما لم يتم فرز الحقل تلقائيًا. يؤدي تغيير ترتيب العنصر إلى تحديث مجموعة عناصر PivotTable. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `pivot_table.calculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.getPositionInSameParentNode()` مهجور. استخدم `pivot_table.moveItem(PivotFieldType, list, boolean, int)` لنقل عنصر داخل العقدة الأب.
- `PivotItem.move(int offset, boolean isSameParent)` مهجور. استخدم النسخة ذات المعامل الواحد `PivotItem.move(int)` لجميع التحركات الأخرى و`pivot_table.moveItem(...)` للتحركات داخل عقدة الأب.
- `PivotItem.getIndex()` مهجور. استخدم `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` مهجور. استخدم `PivotItemCollection.swapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- حقل الحالة أو الأولوية يُقرأ بأفضل شكل بترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا يتبع ترتيب البيانات الأصلية.
- يجب أن يتبع تقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- عنصر واحد فقط في غير مكانه، مثل عنصر جديد يجب أن يكون في أعلى أو أسفل القائمة، وتحريك ذلك العنصر يكون أكثر كفاءة من فرز الحقل بالكامل.
- حقلان معشّقان في مساحة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.move(int offset)` يغيّر موضع العنصر نسبةً إلى موضعه الحالي:
- الموضع السالب ينقل العنصر للأعلى.
- الموضع الموجب ينقل العنصر للأسفل.
- الموضع `0` يبقي العنصر في موضعه الحالي.
- إذا كان الموضع سيتجاوز أول أو آخر موضع، يتوقف العنصر عند ذلك الحد دون إلقاء استثناء.
جميع الأمثلة تستخدم البيانات المصدرية التالية. كل مثال برنامج مستقل كامل يستورد `jpype` و `asposecells` ويجلب فئات API من `asposecells.api`، يعيد إنشاء البيانات المصدرية، ينشئ مصنفًا خاصًا به وPivotTable، ولا يعتمد على مثال آخر.
| صف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
اتبع الخطوات التالية لنقل العناصر بموضع نسبي:
1. أنشئ مصنفًا واملأ الخلايا `A1:C6` بالبيانات النموذجية المشتركة.
2. أنشئ PivotTable مباشرةً عن طريق إسناد نتيجة `worksheet.getPivotTables().add("=A1:C6", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدم `addFieldToArea` لإضافة `product` إلى مساحة الصف و`amount` إلى مساحة البيانات، ثم استدعِ `pivot_table.calculateData()`.
4. احصل على حقل `product` عبر `pivot_table.getRowFields().get(0)`.
5. انقل **cherry** إلى القمة باستخدام `product_field.getPivotItems().get("cherry").move(-4)`.
6. انقل **banana** للأسفل بموقعين باستخدام `product_field.getPivotItems().get("banana").move(2)`.
7. استدعِ `pivot_table.calculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة من نطاق PivotTable.
8. اطبع التسميات المعروضة و`product_field.getPivotItems().get("banana").getPosition()`.
9. احفظ المصنف كملف `outputManualSortByMove.xlsx`.
ترتيب العناصر المعروض هو `cherry apple carrot potato banana`. الموضع الصفري لـ **banana** هو `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.getPosition()` يقرأ و`PivotItem.setPosition(int)` يكتب الموضع الصفري للعنصر بين جميع عناصر حقله. ضبط موضع ينقل العنصر إلى ذلك الموضع، وتتحرك العناصر بين الموضعين القديم والجديد بمقدار موضع واحد.
القيمة الأقل من `0` تُعامل كأول موضع. والقيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.getItems()` تُظهر عناوين العناصر بترتيبها الحالي. `PivotField.getOriginalItems()` تحتفظ بترتيب البيانات الأصلية، مما يسمح بمقارنة التسلسل الحالي بالأصلي.
استخدم الخطوات التالية لتعيين مواضع العناصر المطلقة:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ PivotTable.
2. استخدم `addFieldToArea` لإضافة `product` إلى مساحة الصف و`amount` إلى مساحة البيانات، ثم احسب PivotTable.
3. احصل على حقل `product` وعنصره **cherry**.
4. اقرأ واطبع الموضع الأولي لـ **cherry**، وهو `4`.
5. اضبط `cherry` في الموضع الأول باستخدام `cherry.setPosition(0)`.
6. اضبط `apple` في الموضع الأخير باستخدام `product_field.getPivotItems().get("apple").setPosition(4)`.
7. استدعِ `pivot_table.calculateData()`.
8. اطبع ترتيب العناصر الحالي والترتيب الأصلي للبيانات.
9. اطبع الموضع النهائي لـ **cherry**.
10. احفظ المصنف كملف `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. يبقى الترتيب الأصلي للبيانات كما هو `apple banana carrot potato cherry`، والموضع النهائي لـ **cherry** هو `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **تبديل عنصرين**
`PivotItemCollection.swapItem(int index1, int index2)` يبدل عنصرين في استدعاء واحد. وهو التحميل الزائد الوحيد للـ `swapItem`.
كلا المعاملين يمثلان مواضع صفرية في ترتيب الحقل الحالي. لا يشيران إلى فهارس في البيانات الأصلية. وجود فهرس خارج المجموعة يُسبب استثناء `java.lang.IndexOutOfBoundsException`. إذا تم تمرير نفس الفهرس مرتين يبقى الترتيب دون تغيير.
استخدم الخطوات التالية لتبديل عناصر PivotTable:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ PivotTable مع وضع `product` في مساحة الصف و`amount` في مساحة البيانات.
2. احسب PivotTable واحصل على `product_field.getPivotItems()` كـ `PivotItemCollection`.
3. بدّل الموضعين `0` و`4` باستخدام `product_field.getPivotItems().swapItem(0, 4)`.
4. بدّل الموضعين `1` و`3` باستخدام `product_field.getPivotItems().swapItem(1, 3)`.
5. استدعِ `pivot_table.calculateData()` واقرأ تسميات الصفوف المعروضة.
6. اطبع التسميات المعروضة.
7. احفظ المصنف كملف `outputManualSortBySwap.xlsx`.
الترتيب النهائي المعروض هو `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **نقل عنصر داخل عقدة الأب**
عند تعشيق حقول متعددة في مساحة الصف أو العمود، كل عنصر من الحقل الداخلي ينتمي إلى العنصر الأب المعروض فوقه. `PivotItem.move` و`PivotItem.setPosition` يحسبان المواضع عبر جميع العناصر في الحقل، بغض النظر عن عقدة الأب. وبالتالي قد يتخطى التحريك النسبي `1` العناصر التابعة لعقدة أخرى.
استخدم `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد مساحة الحقل ويكون إما `PivotFieldType.ROW` أو `PivotFieldType.COLUMN`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي إلى العنصر الذي يُنقل.
- مسار مثل `fruit`, `cherry` يحدد **cherry** داخل عقدة **fruit**.
- مسار يحتوي على عنوان واحد يحدد عنصرًا من الحقل الخارجي.
- عندما تكون `absolute` مساوية `true`، يكون `offset` هو الموضع الهدف داخل العقدة: `0` هو أول موضع، والقيمة السلبية هي آخر موضع، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند آخر موضع.
- عندما تكون `absolute` مساوية `false`، يكون `offset` عددًا نسبيًا من المواضع. القيمة السلبية تنقل العنصر للأعلى.
- لا يترك العنصر عقدة الأب مطلقًا.
- أي موضع أو هدف يتجاوز الشقيقة الأولى أو الأخيرة يتوقف عند ذلك الحد.
- إذا لم يحدد المسار عنصرًا من الحقل المحدد، يبقى الترتيب دون تغيير.
`pivot_table.moveItem` هو التحميل الزائد الوحيد لهذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد الصف المتعششة:
1. أنشئ المصنف واملأ البيانات النموذجية المشتركة في `A1:C6`.
2. أنشئ PivotTable باستخدام `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. استخدم `addFieldToArea` لإضافة `category` ثم `product` إلى مساحة الصف، وأضف `amount` إلى مساحة البيانات.
4. استدعِ `pivot_table.calculateData()`.
5. انقل **cherry** إلى الموضع الأول داخل عقدة **fruit** باستخدام `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. انقل **potato** أعلى موضع واحد داخل عقدة **vegetable** باستخدام `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. انقل عقدة **vegetable** الخارجية نفسها إلى القمة باستخدام `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. استدعِ `pivot_table.calculateData()` واقرأ تسميات الصفوف المعروضة.
9. اطبع التسميات المعروضة.
10. احفظ المصنف كملف `outputManualSortInNode.xlsx`.
11. أعد تحميل ذلك المصنف باستخدام `Workbook("outputManualSortInNode.xlsx")`.
12. احصل على PivotTable المعاد تحميله، استدعِ `calculateData()`, اقرأ التسميات مرة أخرى، واطبعها لإظهار أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المعروضة قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
يُطبق الترتيب اليدوي طالما أن الحقل غير مُرتّب تلقائيًا. استدعاء `PivotField.sortBy(SortOrder.ASCENDING)` أو `PivotField.sortBy(SortOrder.DESCENDING)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.sortBy(SortOrder.NATURAL)` يعيد الترتيب إلى الحالة اليدوية.
تستخدم حقول الأعمدة نفس استدعاءات `pivot_table.moveItem` كما في حقول الصف. على سبيل المثال، `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` ينقل **Q2** قبل العنصر الذي يسبقها.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/python-java/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/python-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/python-java/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}