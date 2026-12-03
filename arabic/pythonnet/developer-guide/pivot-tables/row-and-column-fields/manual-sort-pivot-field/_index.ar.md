---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: فرز عناصر حقل جدول محوري يدويًا في Aspose.Cells for Python via .NET باستخدام حركات نسبية، مواضع مطلقة، تبديل العناصر، وحركات داخل العقدة الأب.
keywords: Aspose.Cells, Python via .NET, جدول محوري, حقل محوري, فرز يدوي, عناصر محورية, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /ar/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يتيح Microsoft Excel للمستخدمين سحب عناصر حقل جدول محوري إلى أي موضع. يمكن أن يختلف الترتيب المخصَّص الناتج عن ترتيب بيانات المصدر أو عن الترتيب الأبجدي.
Aspose.Cells for Python via .NET 26.11 يوفر عدة واجهات برمجية حالية لإنشاء ترتيب يدوي للعناصر:
- `PivotItem.move(int offset)` ينقل العنصر إلى أعلى أو أسفل بموضع نسبي.
- `PivotItem.position` يحصل على الموضع الصفري أو يحدده لعنصر داخل حقله.
- `PivotItemCollection.swap_item(int index1, int index2)` يبدل عنصرين في مواضعهما الحالية.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` ينقل عنصرًا داخل عقدة الأب عندما تكون عدة حقول متداخلة في منطقة الصف أو العمود.
يتم الوصول إلى عناصر الحقل عبر مجموعة `pivot_items` الخاصة بالحقل. على سبيل المثال، `product_field.pivot_items.get("cherry")` تُرجع العنصر **cherry** من حقل **product**.
يُحترم الترتيب اليدوي طالما أن الحقل غير مُرتّب تلقائيًا. تعديل ترتيب العناصر يُحدّث مجموعة عناصر جدول محوري. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `pivot_table.calculate_data()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.position_in_same_parent_node` مهجور. استخدم `PivotTable.move_item(PivotFieldType, list, bool, int)` لنقل عنصر داخل عقدة الأب.
- `PivotItem.move(int offset, bool is_same_parent)` مهجور. استخدم النسخة الحالية ذات المعامل الواحد `PivotItem.move(int)` لجميع الحركات الأخرى و `PivotTable.move_item(...)` للحركات داخل عقدة الأب.
- `PivotItem.index` مهجور. استخدم `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` مهجور. استخدم `PivotItemCollection.swap_item`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- حقل الحالة أو الأولوية يُظهر أفضل ترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا يتبع ترتيب بيانات المصدر.
- يجب أن يتبع التقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- هناك عنصر واحد فقط في غير موضعه، مثل عنصر جديد يجب أن يكون في الأعلى أو الأسفل، وتحريك هذا العنصر يكون أكثر كفاءة من فرز الحقل بأكمله.
- حقلان متداخلة في منطقة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.move(int offset)` يغيّر موضع العنصر نسبةً إلى موضعه الحالي:
- الإزاحة السلبية تنقل العنصر للأعلى.
- الإزاءة الإيجابية تنقل العنصر للأسفل.
- الإزاحة `0` تبقي العنصر في موضعه الحالي.
- إذا كانت الإزاحة ستحرك العنصر خارج أول أو آخر موضع، سيتوقف العنصر عند ذلك الحد بدلًا من إثارة استثناء.
تستخدم جميع الأمثلة البيانات المصدرية التالية. كل مثال هو برنامج مستقل كامل يستورد `aspose.cells` و `aspose.cells.pivot`، ويعيد إنشاء البيانات المصدرية، وينشئ مصنفه الخاص وجدولًا محوريًا، ولا يعتمد على مثال آخر.
| صف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لنقل العناصر بإزاحة نسبية:
1. أنشئ مصنفًا واملأ الخلايا `A1:C6` بالبيانات النموذجية المشتركة.
2. أنشئ جدولًا محوريًا مباشرةً عن طريق إسناد ناتج `worksheet.pivot_tables.add(\"=A1:C6\", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدم `add_field_to_area` لإضافة `product` إلى منطقة الصفوف و `amount` إلى منطقة البيانات، ثم استدعِ `pivot_table.calculate_data()`.
4. احصل على حقل `product` عبر `pivot_table.row_fields[0]`.
5. انقل **cherry** إلى الأعلى باستخدام `product_field.pivot_items.get(\"cherry\").move(-4)`.
6. انقل **banana** للأسفل بموقعين باستخدام `product_field.pivot_items.get(\"banana\").move(2)`.
7. استدعِ `pivot_table.calculate_data()` مرة أخرى واقرأ تسميات الصفوف المصغَّرة من نطاق جدول محوري.
8. اطبع التسميات المصغَّرة و`product_field.pivot_items.get(\"banana\").position`.
9. احفظ المصنف باسم `outputManualSortByMove.xlsx`.
ترتيب العناصر المصغَّرة هو `cherry apple carrot potato banana`. الموضع الصفري للعنصر **banana** هو `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.position` هي خاصية عددية صِفرية القاعدة، قابلة للقراءة والكتابة، تمثّل موضع العنصر بين جميع عناصر حقلها. تعيين موضع يقوم بنقل العنصر إلى ذلك الموضع، وتتحرك العناصر بين الموضع القديم والجديد بمقدار واحد.
القيمة الأقل من `0` تُعامل كأول موضع. القيمة التي تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.items` يُظهر عناوين العناصر بالترتيب الحالي. `PivotField.original_items` يحافظ على ترتيب بيانات المصدر، مما يسمح بمقارنة التسلسل الحالي بالأصلي.
استخدم الخطوات التالية لتحديد مواضع العناصر المطلقة:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ جدولًا محوريًا.
2. استخدم `add_field_to_area` لإضافة `product` إلى منطقة الصفوف و `amount` إلى منطقة البيانات، ثم احسب جدولًا محوريًا.
3. احصل على حقل `product` وعنصر **cherry**.
4. اقرأ واطبع الموضع الأولي للعنصر **cherry**، وهو `4`.
5. عيّن `cherry.position = 0`.
6. عيّن `product_field.pivot_items.get(\"apple\").position = 4`.
7. استدعِ `pivot_table.calculate_data()`.
8. اطبع ترتيب العناصر الحالي وترتيب المصدر الأصلي.
9. اطبع الموضع النهائي للعنصر **cherry**.
10. احفظ المصنف باسم `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. يبقى ترتيب المصدر الأصلي `apple banana carrot potato cherry`، والموضع النهائي للعنصر **cherry** هو `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **تبديل عنصرين**
`PivotItemCollection.swap_item(int index1, int index2)` يبدل عنصرين في استدعاء واحد. وهو التحميل الزائد الوحيد لـ `swap_item`.
كلا المعاملين هما مواضع صفرية القاعدة في ترتيب الحقل الحالي. لا تشير إلى فهارس في بيانات المصدر الأصلية. فهرس خارج المجموعة يسبب `RuntimeError`. تقديم نفس الفهرس مرتين يترك الترتيب دون تغيير.
استخدم الخطوات التالية لتبديل عناصر جدول محوري:
1. أنشئ المصنف، واملأ البيانات النموذجية المشتركة، وأنشئ جدولًا محوريًا مع `product` في منطقة الصفوف و `amount` في منطقة البيانات.
2. احسب جدولًا محوريًا واحصل على `product_field.pivot_items` كـ `PivotItemCollection`.
3. بدّل المواضع `0` و `4`.
4. بدّل المواضع `1` و `3`.
5. استدعِ `pivot_table.calculate_data()` واقرأ تسميات الصفوف المصغَّرة.
6. اطبع التسميات المصغَّرة.
7. احفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المصغَّر هو `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **نقل عنصر داخل عقدة الأب**
عندما تكون عدة حقول متداخلة في منطقة الصف أو العمود، ينتمي كل عنصر من الحقل الداخلي إلى العنصر الأب المعروض فوقه. `PivotItem.move` و `PivotItem.position` تحسب المواضع عبر جميع عناصر الحقل، بغض النظر عن عقدة الأب. وبالتالي، يمكن لإزاحة نسبية قدرها `1` أن تتخطى عناصر تنتمي إلى عقدة أخرى.
استخدم `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` لترتيب العناصر داخل عقدة الأب:
- `region` يحدد منطقة الحقل وهو إما `PivotFieldType.ROW` أو `PivotFieldType.COLUMN`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي حتى العنصر الذي يتم تحريكه.
- مسار مثل `fruit`, `cherry` يحدد **cherry** داخل عقدة **fruit**.
- مسار يحتوي على عنوان واحد يشير إلى عنصر من الحقل الخارجي.
- عندما تكون `absolute` مساوية `true`، يكون `offset` هو الموضع المستهدف داخل العقدة: `0` هو أول موضع، والقيمة السالبة تمثل آخر موضع، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند آخر موضع.
- عندما تكون `absolute` مساوية `false`، يكون `offset` عددًا نسبيًا من المواضع. القيمة السالبة تنقل العنصر للأعلى.
- العنصر لا يغادر عقدة الأب أبدًا.
- إزاحة أو موضع مستهدف خارج الشقيقة الأولى أو الأخيرة سيتوقف عند ذلك الحد.
- إذا لم يحدد المسار عنصرًا في الحقل المحدد، يبقى الترتيب دون تغيير.
`pivot_table.move_item` هو التحميل الزائد الوحيد لهذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقد صف متداخلة:
1. أنشئ المصنف واملأ البيانات النموذجية المشتركة في `A1:C6`.
2. أنشئ جدولًا محوريًا باستخدام `worksheet.pivot_tables.add(\"=A1:C6\", 1, 4)`.
3. استخدم `add_field_to_area` لإضافة `category` ثم `product` إلى منطقة الصفوف، وإضافة `amount` إلى منطقة البيانات.
4. استدعِ `pivot_table.calculate_data()`.
5. انقل **cherry** إلى الموضع الأول داخل عقدة **fruit** باستخدام `pivot_table.move_item(PivotFieldType.ROW, [\"fruit\", \"cherry\"], True, 0)`.
6. انقل **potato** للأعلى موضعًا واحدًا داخل عقدة **vegetable** باستخدام `pivot_table.move_item(PivotFieldType.ROW, [\"vegetable\", \"potato\"], False, -1)`.
7. انقل عقدة **vegetable** الخارجية نفسها إلى الأعلى باستخدام `pivot_table.move_item(PivotFieldType.ROW, [\"vegetable\"], True, 0)`.
8. استدعِ `pivot_table.calculate_data()` واقرأ تسميات الصفوف المصغَّرة.
9. اطبع التسميات المصغَّرة.
10. احفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. أعد تحميل ذلك المصنف باستخدام `Workbook(\"outputManualSortInNode.xlsx\")`.
12. احصل على جدول محوري معاد تحميله، واستدعِ `calculate_data()`، وقراء التسميات مرة أخرى، واطبعها لإظهار أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المصغَّة قبل وإبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
يطبق الترتيب اليدوي طالما أن الحقل غير مُرتّب تلقائيًا. استدعاء `PivotField.sort_by(SortOrder.ASCENDING)` أو `PivotField.sort_by(SortOrder.DESCENDING)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.sort_by(SortOrder.NATURAL)` يعيد الترتيب إلى الوضع اليدوي.
تستخدم حقول العمود نفس استدعاءات `pivot_table.move_item` كما في حقول الصف. على سبيل المثال، `pivot_table.move_item(PivotFieldType.COLUMN, [\"Q2\"], False, -1)` ينقل **Q2** أمام العنصر الذي يسبقه.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/python-net/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/python-net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/python-net/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}