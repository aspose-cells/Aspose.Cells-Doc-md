---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة التفاصيل لحقل جدول محوري بأكمله، والتحكم في أزرار التوسعة/الطي باستخدام Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, جدول محوري, توسيع, طي, PivotItem, PivotField, showDrill, isDetailHidden, Python, جدول محوري في Excel
type: docs
weight: 100
url: /ar/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. في بنية هرمية تضم حقل `category` خارجيًا وحقل `product` داخليًا، يحتوي كل عنصر من `category` على عناصر `product` المقابلة أسفله.
توفر Aspose.Cells ثلاث أدوات تحكم منفصلة لإدارة هذه البنية:
- تتحكم `PivotItem.isDetailHidden()` و`PivotItem.setDetailHidden()` في حالة توسيع عنصر الجدول المحوري الفردي أو طيه.
- تتحكم `PivotField.showAllDetails()` و`PivotField.hideAllDetails()` في تفاصيل كل عنصر في الحقل.
- تتحكم `PivotTable.getShowDrill()` و`PivotTable.setShowDrill()` في ظهور أزرار التوسعة/الطي `+` و`-` في منطقة تسميات الصفوف.
حالة العنصر ورؤية الأزرار أمور منفصلة. يؤدي تعيين قيمة أزرار التوسعة/الطي إلى `False` إلى إخفاء هذه الأزرار، لكنه لا يوسّع أي عنصر محوري ولا يطويه.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` و`PivotField.hideAllDetails()` لا يقبلان معاملات ويجب استدعاؤهما على كائن `PivotField` المستهدف.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر خارجي في `category` مع عناصر `product` الداخلية أسفله.
- قد تصبح البنى الهرمية الكبيرة صعبة القراءة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يركز على الملخصات مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- تدعم Aspose.Cells التحكم على مستوى العنصر من خلال `PivotItem.isDetailHidden()` و`PivotItem.setDetailHidden()`، والتحكم على مستوى الحقل من خلال `PivotField.showAllDetails()` و`PivotField.hideAllDetails()`، والتحكم في رؤية أزرار التوسعة/الطي من خلال `PivotTable.getShowDrill()` و`PivotTable.setShowDrill()`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
يوفر `PivotItem.isDetailHidden()` معلومات عن ما إذا كان عنصر الجدول المحوري الفردي موسعًا أم مطويًا، ويحدّث `PivotItem.setDetailHidden()` حالته. مرّر `True` لطهي العنصر وإخفاء الصفوف التي يساهم بها حقل الصفوف الداخلي. مرّر `False` لتوسيع العنصر وإظهار تلك الصفوف مرة أخرى.
تستخدم البنية الهرمية في المثال حقل `category` كحقل صفوف خارجي وحقل `product` كحقل صفوف داخلي. استرجع عنصر `fruit` عبر `PivotItemCollection`، على سبيل المثال `field.getPivotItems().get("fruit")`.
استخدم التسلسل التالي للتحكم في عنصر فردي:
1. أنشئ الجدول المحوري النموذجي باستخدام `sheet.getPivotTables().add("=A1:C6", 1, 4)`، واستخدم الجدول المحوري الذي يُرجعه الأمر مباشرة.
2. أضف `category` إلى منطقة الصفوف أولًا، ثم `product` إلى منطقة الصفوف. أضف `amount` إلى منطقة البيانات.
3. احصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف في الجدول المحوري.
4. استدعِ `field.getPivotItems().get("fruit").setDetailHidden(True)` لطي عنصر `fruit` فقط.
5. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري المعروض.
6. استدعِ `field.getPivotItems().get("fruit").isDetailHidden()` مرة أخرى، وتحقق من أن قيمته `True`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، استدعِ `field.getPivotItems().get("fruit").setDetailHidden(False)` ثم استدعِ `pivotTable.calculateData()` مرة أخرى.
يكون التخطيط المتوقع قبل طي `fruit` كما يلي:
- يبلغ الإجمالي الفرعي لـ `fruit` قيمة `105`، ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يبلغ الإجمالي الفرعي لـ `vegetable` قيمة `60`، ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تُخفى الصفوف الفرعية لـ `fruit`، ويعرض صف `fruit` القيمة `105`.
- يبقى `vegetable` موسعًا ويعرض `60`، مع عرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- تبقى قيمة `Grand Total` هي `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.hideAllDetails()` جميع عناصر الحقل المحدد، بينما يوسّع `PivotField.showAllDetails()` جميع العناصر التي كانت مطوية سابقًا في ذلك الحقل. لا تقبل أي من الطريقتين معاملات.
طبق العملية على حقل `category` الخارجي بحيث تتأثر تفاصيل `product` الداخلية أسفل كل `category`. استدعِ `pivotTable.calculateData()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في الحقل بأكمله:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` ثم `product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. احصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف.
3. استدعِ `categoryField.hideAllDetails()` دون معاملات.
4. استدعِ `pivotTable.calculateData()`.
5. تحقق من أن ما يبقى هو `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165`، لا غير.
6. استدعِ `categoryField.showAllDetails()` دون معاملات.
7. استدعِ `pivotTable.calculateData()` مرة أخرى.
8. تحقق من استعادة البنية الهرمية بالكامل.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
تحتوي البنية الهرمية المستعادة على `fruit` بقيمة `105` و`apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25` و`vegetable` بقيمة `60` و`carrot` بقيمة `20` و`potato` بقيمة `40` و`Grand Total` بقيمة `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
يتيح الجدول المحوري إعداد أزرار التوسعة/الطي في صورة قيمة منطقية عادية من خلال `getShowDrill()` و`setShowDrill()`، وقيمته الافتراضية هي `True`. وهو يقابل خيار **إظهار أزرار التوسعة/الطي** في خيارات الجدول المحوري.
استدعِ `pivotTable.setShowDrill(False)` لإخفاء أزرار التوسعة/الطي `+` و`-` بجوار تسميات الصفوف. يُخزَّن الإعداد في تعريف الجدول المحوري في صورة السمة `showDrill` ويبقى محفوظًا بعد حفظ المصنف وإعادة تحميله.
لا يتحكم إعداد أزرار التوسعة/الطي إلا في رؤية الأزرار. فهو لا يغيّر حالة توسيع العناصر المحورية أو طيها. لا تخلطه بـ `PivotTable.getEnableDrilldown()` و`PivotTable.setEnableDrilldown()`، اللتين تتحكمان في الانتقال بالنقر المزدوج إلى الصفوف المصدر بدلًا من عرض أدوات التحكم بتوسيع البنية الهرمية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` ثم `product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. تحقق من أن `pivotTable.getShowDrill()` يُرجع `True` للجدول المحوري الجديد.
3. استدعِ `pivotTable.setShowDrill(False)` دون تغيير إعداد الانتقال إلى التفاصيل الذي توفره `getEnableDrilldown()` و`setEnableDrilldown()`.
4. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص أول جدول محوري في أول ورقة عمل، وتحقق من أن `pivotTable.getShowDrill()` لا يزال يُرجع `False`.
لم تعد أزرار `+` و`-` ظاهرة بجوار تسميات الصفوف. تحتفظ العناصر المحورية بحالة التوسيع الحالية. وبما أن المثال لا يطوي أي عناصر صراحةً، فإن البنية الهرمية الافتراضية الموسعة تبقى كما هي.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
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
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/python-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/python-java/discrete-group-pivot-fields/)
- [عرض أو ترشيح أعلى 10 في الجدول المحوري](/cells/ar/python-java/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}