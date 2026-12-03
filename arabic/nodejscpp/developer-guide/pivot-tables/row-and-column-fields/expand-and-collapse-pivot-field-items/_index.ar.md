---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلّم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة التفاصيل الخاصة بحقل جدول محوري بأكمله، والتحكم في أزرار التوسيع والطي باستخدام Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, جدول محوري, توسيع, طي, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, جدول محوري في Excel
type: docs
weight: 100
url: /ar/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. وفي بنية هرمية تضم `category` في المستوى الخارجي و`product` في المستوى الداخلي، يحتوي كل عنصر من عناصر `category` على عناصر `product` المقابلة تحته.
توفر Aspose.Cells ثلاث وسائل تحكم منفصلة لإدارة هذه البنية الهرمية:
- `PivotItem.isDetailHidden` و`PivotItem.setIsDetailHidden(value)` يتيحان التحكم في حالة التوسيع أو الطي لعنصر واحد في الجدول المحوري.
- `PivotField.showAllDetails()` و`PivotField.hideAllDetails()` يتيحان التحكم في تفاصيل كل عنصر في الحقل.
- `PivotTable.getShowDrill()` و`PivotTable.setShowDrill(value)` يتيحان التحكم في ظهور أزرار `+` و`-` الخاصة بالتوسيع والطي في منطقة تسميات الصفوف.
حالة العنصر ورؤية الأزرار هما مسألتان منفصلتان. إن استدعاء `pivotTable.setShowDrill(false)` يخفي أزرار التوسيع/الطي، لكنه لا يوسّع أو يطوي أي عنصر في الجدول المحوري.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` و`PivotField.hideAllDetails()` أسلوبين بلا معاملات، ويجب استدعاؤهما على مثيل `PivotField` المقصود.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر في الحقل الخارجي `category` مع عناصر الحقل الداخلي `product` أسفله.
- قد تصبح البنية الهرمية الكبيرة صعبة الاستعراض. يؤدي طي العناصر المحددة إلى إنشاء تقرير يركز على الملخصات، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- تتيح Aspose.Cells التحكم على مستوى العنصر من خلال `PivotItem.isDetailHidden` و`PivotItem.setIsDetailHidden(value)`، والتحكم على مستوى الحقل من خلال `PivotField.showAllDetails()` و`PivotField.hideAllDetails()`، والتحكم في ظهور أزرار التوسيع/الطي من خلال `PivotTable.getShowDrill()` و`PivotTable.setShowDrill(value)`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
تتيح `PivotItem.isDetailHidden` و`PivotItem.setIsDetailHidden(value)` الوصول إلى حالة التوسيع أو الطي لعنصر فردي في الجدول المحوري. اضبط القيمة على `true` لطي العنصر وإخفاء الصفوف التي يضيفها الحقل الداخلي في منطقة الصفوف. اضبطها على `false` لتوسيع العنصر وإظهار تلك الصفوف مجددًا.
تستخدم البنية الهرمية النموذجية `category` كحقل في المستوى الخارجي ضمن منطقة الصفوف، و`product` كحقل في المستوى الداخلي ضمن منطقة الصفوف. استرجع عنصر `fruit` عبر أداة الوصول النصية في `PivotItemCollection`، على سبيل المثال `field.getPivotItems().get("fruit")`.
استخدم التسلسل التالي للتحكم في عنصر فردي:
1. أنشئ الجدول المحوري النموذجي عبر `sheet.getPivotTables().add("=A1:C6", 1, 4)`، واستخدم PivotTable الذي يُعيده مباشرة.
2. أضف `category` إلى منطقة الصفوف أولًا، ثم `product` إلى منطقة الصفوف ثانيًا. أضف `amount` إلى منطقة البيانات.
3. احصل على PivotField الخاص بـ `category` من `pivotTable.getRowFields()`.
4. استدعِ `field.getPivotItems().get("fruit").setIsDetailHidden(true)` لطي عنصر `fruit` فقط.
5. استدعِ `pivotTable.calculateData()` لإعادة حساب بيانات الجدول المحوري وتحديث تخطيطه المعروض.
6. اقرأ `field.getPivotItems().get("fruit").isDetailHidden` مرة أخرى، وتحقق من أن قيمته `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، استدعِ `field.getPivotItems().get("fruit").setIsDetailHidden(false)` ثم استدعِ `pivotTable.calculateData()` مرة أخرى.
التخطيط المتوقع قبل طي `fruit` هو:
- يحتوي `fruit` على إجمالي فرعي بقيمة `105` ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يحتوي `vegetable` على إجمالي فرعي بقيمة `60` ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- تكون قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تُخفى الصفوف الفرعية لـ `fruit`، ويعرض صف `fruit` القيمة `105`.
- يبقى `vegetable` موسّعًا ويعرض `60`، حيث يعرض `carrot` القيمة `20` ويعرض `potato` القيمة `40`.
- تبقى قيمة `Grand Total` هي `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.hideAllDetails()` جميع العناصر في الحقل المحدد، بينما يوسّع `PivotField.showAllDetails()` جميع العناصر التي كانت مطوية سابقًا في ذلك الحقل. لا يتطلب أيٌّ من الأسلوبين معاملات.
طبّق العملية على حقل `category` الخارجي بحيث تتأثر تفاصيل `product` الداخلية الموجودة أسفل كل عنصر من عناصر `category`. استدعِ `pivotTable.calculateData()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في حقل بأكمله:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. احصل على PivotField الخاص بـ `category` من `pivotTable.getRowFields()`.
3. استدعِ `categoryField.hideAllDetails()` دون معاملات.
4. استدعِ `pivotTable.calculateData()`.
5. تأكد من أن ما يتبقى هو `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165` فقط.
6. استدعِ `categoryField.showAllDetails()` دون معاملات.
7. استدعِ `pivotTable.calculateData()` مرة أخرى.
8. تأكد من استعادة البنية الهرمية الكاملة.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
تتضمن البنية الهرمية المستعادة `fruit` بقيمة `105`، و`apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`، و`vegetable` بقيمة `60`، و`carrot` بقيمة `20`، و`potato` بقيمة `40`، و`Grand Total` بقيمة `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
تعيد `PivotTable.getShowDrill()` قيمة منطقية افتراضيها `true`، وتتيح `PivotTable.setShowDrill(value)` تغييرها. يقابل هذا الإعداد خيار **إظهار أزرار التوسيع/الطي** في Excel ضمن خيارات الجدول المحوري.
استدعِ `pivotTable.setShowDrill(false)` لإخفاء أزرار التوسيع/الطي `+` و`-` المجاورة لتسميات الصفوف. تُخزَّن الخاصية في تعريف الجدول المحوري تحت اسم السمة `showDrill`، وتبقى محفوظة عند حفظ المصنف وإعادة تحميله.
يتحكم إعداد إظهار أزرار التوسيع/الطي في ظهور الأزرار فقط، ولا يغيّر حالة التوسيع أو الطي لأي عنصر في الجدول المحوري. لا تخلط بين هذا الإعداد وبين `PivotTable.getEnableDrilldown()` و`PivotTable.setEnableDrilldown(value)`، فهما يتحكمان في الانتقال إلى صفوف المصدر عبر النقر المزدوج، لا في عرض أدوات توسيع البنية الهرمية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. تأكد من أن قيمة `pivotTable.getShowDrill()` في الجدول المحوري الجديد هي `true`.
3. استدعِ `pivotTable.setShowDrill(false)` دون تغيير القيمة التي تعيدها `pivotTable.getEnableDrilldown()`.
4. استدعِ `pivotTable.calculateData()` لإعادة حساب بيانات الجدول المحوري وتحديث تخطيطه.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص أول جدول محوري في ورقة العمل الأولى، وتحقق من أن قيمة `pivotTable.getShowDrill()` تبقى `false`.
لم تعد أزرار `+` و`-` تظهر بجوار تسميات الصفوف. تحتفظ عناصر الجدول المحوري بحالة التوسيع أو الطي الحالية. ولأن العينة لا تطبّق الطي على أي عنصر صراحةً، تظل البنية الهرمية الافتراضية موسعة.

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
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/nodejs-cpp/discrete-group-pivot-fields/)
- [عرض أو تصفية أفضل 10 في الجدول المحوري](/cells/ar/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}