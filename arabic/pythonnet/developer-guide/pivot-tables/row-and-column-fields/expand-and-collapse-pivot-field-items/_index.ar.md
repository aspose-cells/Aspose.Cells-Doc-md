---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة التفاصيل الخاصة بحقل جدول محوري بالكامل، والتحكم في أزرار التوسيع والطي باستخدام Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, جدول محوري, توسيع, طي, PivotItem, PivotField, show_drill, is_detail_hidden, Python, جدول محوري في Excel
type: docs
weight: 100
url: /ar/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. وفي بنية تتضمن حقل `category` خارجيًا وحقل `product` داخليًا، يحتوي كل عنصر في `category` على عناصر `product` مقابلة أسفله.
يوفر Aspose.Cells ثلاث وسائل تحكم منفصلة لإدارة هذه البنية:
- يتحكم `PivotItem.is_detail_hidden` في حالة التوسيع أو الطي لعنصر واحد في الجدول المحوري.
- تتحكم الدالتان `PivotField.show_all_details()` و`PivotField.hide_all_details()` في تفاصيل كل عنصر في الحقل.
- يتحكم `PivotTable.show_drill` في ظهور زري التوسيع والطي `+` و `-` في منطقة تسميات الصفوف.
تعدّ حالة العنصر ورؤية الأزرار أمورًا منفصلة. يؤدي تعيين `show_drill` إلى `false` إلى إخفاء أزرار التوسيع والطي، لكنه لا يوسّع أي عناصر في الجدول المحوري ولا يطويها.

{{% alert color="primary" %}}
`PivotField.show_all_details()` و`PivotField.hide_all_details()` أي معاملات، ويجب استدعاؤهما على كائن `PivotField` المستهدف.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر خارجي في `category` مع عناصر `product` الداخلية تحته.
- قد يصعب استعراض البنى الهرمية الكبيرة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يركز على الملخصات مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- يدعم Aspose.Cells التحكم على مستوى العنصر عبر `PivotItem.is_detail_hidden`، والتحكم على مستوى الحقل عبر `PivotField.show_all_details()` و`PivotField.hide_all_details()`، ورؤية أزرار التوسيع والطي عبر `PivotTable.show_drill`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
`PivotItem.is_detail_hidden` خاصية منطقية يمكن تعيين قيمتها. عيّنها إلى `true` لطي عنصر وإخفاء الصفوف التي يوفّرها حقل الصف الداخلي. عيّنها إلى `false` لتوسيع العنصر وإظهار تلك الصفوف مجددًا.
تستخدم البنية الهرمية في المثال `category` كحقل صف خارجي و`product` كحقل صف داخلي. استرجع عنصر `fruit` باستخدام فهرس السلسلة النصية في `PivotItemCollection`، على سبيل المثال `field.pivot_items["fruit"]`.
استخدم التسلسل التالي للتحكم في عنصر فردي:
1. أنشئ الجدول المحوري النموذجي باستخدام `sheet.pivot_tables.add("=A1:C6", 1, 4)`، واستخدم كائن `PivotTable` المُعاد مباشرةً.
2. أضف `category` إلى منطقة الصفوف أولًا، ثم `product` إلى منطقة الصفوف. أضف `amount` إلى منطقة البيانات.
3. احصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف في الجدول المحوري.
4. اضبط `field.pivot_items["fruit"].is_detail_hidden` على `true` لطي عنصر `fruit` فقط.
5. استدعِ `pivot_table.calculate_data()` لتحديث تخطيط الجدول المحوري المعروض.
6. اقرأ `field.pivot_items["fruit"].is_detail_hidden` مجددًا، وتحقق من أن قيمته `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، عيّن قيمة `is_detail_hidden` الخاصة به إلى `false`، واستدعِ `pivot_table.calculate_data()` مجددًا.
التخطيط المتوقع قبل طي `fruit` هو:
- يحتوي `fruit` على مجموع فرعي قدره `105`، ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يحتوي `vegetable` على مجموع فرعي قدره `60`، ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تكون الصفوف الفرعية المرتبطة بـ `fruit` مخفية، ويعرض صف `fruit` القيمة `105`.
- يبقى `vegetable` في حالة التوسيع، ويعرض القيمة `60`، مع عرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- تبقى قيمة `Grand Total` هي `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.hide_all_details()` جميع عناصر الحقل المحدد، بينما يوسّع `PivotField.show_all_details()` جميع العناصر التي طُويت سابقًا في ذلك الحقل. ولا تقبل أي من الدالتين معاملات.
طبّق العملية على الحقل الخارجي `category` لتتأثر تفاصيل `product` الداخلية الواقعة أسفل كل عنصر من `category`. استدعِ `pivot_table.calculate_data()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في حقل بأكمله:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. احصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف.
3. استدعِ `category_field.hide_all_details()` دون معاملات.
4. استدعِ `pivot_table.calculate_data()`.
5. تأكد من أن ما يبقى هو `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165` فقط.
6. استدعِ `category_field.show_all_details()` دون معاملات.
7. استدعِ `pivot_table.calculate_data()` مجددًا.
8. تأكد من استعادة البنية الهرمية كاملة.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
تحتوي البنية الهرمية المستعادة على `fruit` بقيمة `105` و`apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25` و`vegetable` بقيمة `60` و`carrot` بقيمة `20` و`potato` بقيمة `40` و`Grand Total` بقيمة `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
`PivotTable.show_drill` خاصية منطقية عادية ذات قيمة افتراضية `true`. وهي تقابل الخيار **إظهار أزرار التوسيع والطي** في Excel ضمن خيارات الجدول المحوري.
عيّن `show_drill` إلى `false` لإخفاء زري التوسيع والطي `+` و `-` بجوار تسميات الصفوف. تُخزَّن هذه الخاصية في تعريف الجدول المحوري باسم السمة `showDrill`، وتظل كما هي بعد حفظ المصنف وإعادة تحميله.
يتحكم `show_drill` في رؤية الأزرار فقط، ولا يغيّر حالة توسيع عناصر الجدول المحوري أو طيها. لا تخلط بينه وبين `enable_drilldown`، الذي يتحكم في الانتقال إلى صفوف المصدر بالنقر المزدوج، لا في عرض أدوات توسيع البنية الهرمية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. تأكد من أن قيمة `show_drill` في الجدول المحوري الجديد هي `true`.
3. عيّن `pivot_table.show_drill` إلى `false` دون تغيير `enable_drilldown`.
4. استدعِ `pivot_table.calculate_data()` لتحديث تخطيط الجدول المحوري.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص أول جدول محوري في ورقة العمل الأولى، وتحقق من أن `show_drill` يظل `false`.
لا تظهر زرا `+` و `-` بجوار تسميات الصفوف بعد الآن. تحتفظ عناصر الجدول المحوري بحالة التوسيع الحالية. ولأن المثال لا يطوي أي عناصر بشكل صريح، تبقى البنية الهرمية موسعة افتراضيًا.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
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
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/python-net/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/python-net/discrete-group-pivot-fields/)
- [عرض أفضل 10 أو تصفية الجدول المحوري](/cells/ar/python-net/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}