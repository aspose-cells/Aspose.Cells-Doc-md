---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلّم كيف توسّع عناصر حقول الجدول المحوري في جدول محوري في Excel أو تطويها، وتدير تفاصيل حقل جدول محوري بالكامل، وتتحكم في أزرار التنقل الخاصة بالتوسيع والطي باستخدام Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, جدول محوري, توسيع, طي, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, جدول محوري في Excel
type: docs
weight: 100
url: /ar/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. وفي بنية هرمية تضم حقل `category` في المستوى الخارجي وحقل `product` في المستوى الداخلي، يحتوي كل عنصر من `category` على عناصر `product` المقابلة أسفله.
يوفر Aspose.Cells ثلاث وسائل تحكم منفصلة لإدارة هذه البنية الهرمية:
- يتحكم `PivotItem.setDetailHidden(Boolean)` في حالة التوسيع أو الطي لعنصر منفرد في الجدول المحوري.
- يتحكم `PivotField.showAllDetails()` و`PivotField.hideAllDetails()` في تفاصيل جميع عناصر الحقل.
- يتحكم `PivotTable.setShowDrill(Boolean)` في ظهور أزرار التوسيع والطي `+` و`-` في منطقة تسميات الصفوف.
حالة العنصر ورؤية الأزرار هما أمران منفصلان. استدعاء `pivotTable.setShowDrill(false)` يخفي أزرار التنقل، لكنه لا يوسّع أي عناصر في الجدول المحوري ولا يطويها.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` و`PivotField.hideAllDetails()` هما طريقتان لا تقبلان معاملات ويجب استدعاؤهما على مثيل `PivotField` المستهدف.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر خارجي من `category` مع عناصر `product` الداخلية أسفله.
- قد تصبح البنيات الهرمية الكبيرة صعبة الاستعراض. يؤدي طيّ العناصر المحددة إلى إنشاء تقرير يركز على الملخصات أولًا، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- يدعم Aspose.Cells التحكم على مستوى العنصر عبر `PivotItem.setDetailHidden(Boolean)`، والتحكم على مستوى الحقل عبر `PivotField.showAllDetails()` و`PivotField.hideAllDetails()`، والتحكم في رؤية أزرار التنقل عبر `PivotTable.setShowDrill(Boolean)`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
يتحكم `PivotItem.setDetailHidden(Boolean)` في حالة إخفاء التفاصيل لعنصر منفرد في الجدول المحوري. مرّر `true` لطي العنصر وإخفاء الصفوف التي يوفرها حقل الصفوف الداخلي. مرّر `false` لتوسيع العنصر وإظهار تلك الصفوف مرة أخرى.
تستخدم البنية الهرمية النموذجية `category` كحقل الصفوف الخارجي و`product` كحقل الصفوف الداخلي. استرجع عنصر `fruit` عبر واجهة الوصول النصية في `PivotItemCollection`، على سبيل المثال `field.getPivotItems().get("fruit")`.
اتبع التسلسل التالي للتحكم في عنصر منفرد:
1. أنشئ الجدول المحوري النموذجي باستخدام `sheet.getPivotTables().add("=A1:C6", 1, 4)`، واستخدم `PivotTable` الذي تم إرجاعه مباشرة.
2. أضف `category` إلى منطقة الصفوف أولًا، ثم `product` إلى منطقة الصفوف. أضف `amount` إلى منطقة البيانات.
3. استخرج `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف في الجدول المحوري.
4. استدعِ `field.getPivotItems().get("fruit").setDetailHidden(true)` لطي عنصر `fruit` فقط.
5. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري المعروض.
6. استدعِ `field.getPivotItems().get("fruit").isDetailHidden()` مرة أخرى وتحقق من أن قيمته `true`.
7. احفظ المصنف باستخدام `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
لتوسيع العنصر نفسه لاحقًا، استدعِ `setDetailHidden(false)` على العنصر ثم استدعِ `pivotTable.calculateData()` مرة أخرى.
يُتوقع أن يكون التخطيط قبل طي `fruit` كما يلي:
- يحتوي `fruit` على مجموع فرعي قدره `105`، ويعرض `apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`.
- يحتوي `vegetable` على مجموع فرعي قدره `60`، ويعرض `carrot` بقيمة `20`، و`potato` بقيمة `40`.
- يبلغ `Grand Total` قيمة `165`.
بعد طي `fruit` فقط:
- تُخفى الصفوف الفرعية لـ `fruit`، ويعرض صف `fruit` القيمة `105`.
- يظل `vegetable` موسعًا ويعرض `60`، مع عرض `carrot` للقيمة `20` و`potato` للقيمة `40`.
- تبقى قيمة `Grand Total` عند `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.hideAllDetails()` جميع عناصر الحقل المحدد، بينما يوسّع `PivotField.showAllDetails()` جميع العناصر التي طُويت سابقًا في ذلك الحقل. لا تقبل أي من الطريقتين معاملات.
طبّق العملية على الحقل الخارجي `category` بحيث تتأثر تفاصيل `product` الداخلية الموجودة أسفل كل عنصر من `category`. استدعِ `pivotTable.calculateData()` بعد كل عملية لتحديث التخطيط المعروض.
اتبع التسلسل التالي للتحكم في حقل كامل:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. استخرج `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف.
3. استدعِ `categoryField.hideAllDetails()` من دون أي معاملات.
4. استدعِ `pivotTable.calculateData()`.
5. تأكد من بقاء `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165` فقط.
6. استدعِ `categoryField.showAllDetails()` من دون أي معاملات.
7. استدعِ `pivotTable.calculateData()` مرة أخرى.
8. تأكد من استعادة البنية الهرمية بالكامل.
9. احفظ المصنف باستخدام `workbook.save("outputExpandCollapsePivotField.xlsx")`.
تتضمن البنية الهرمية المستعادة `fruit` بقيمة `105`، و`apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`، و`vegetable` بقيمة `60`، و`carrot` بقيمة `20`، و`potato` بقيمة `40`، و`Grand Total` بقيمة `165`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
يتيح `PivotTable.getShowDrill()` و`PivotTable.setShowDrill(Boolean)` الوصول إلى خاصية Boolean عادية، وقيمتها الافتراضية هي `true`. وتقابل هذه الخاصية الخيار **إظهار أزرار التوسيع/الطي** في خيارات الجدول المحوري.
استدعِ `pivotTable.setShowDrill(false)` لإخفاء أزرار التنقل `+` و`-` بجوار تسميات الصفوف. تُخزَّن الخاصية في تعريف الجدول المحوري باسم السمة `showDrill` وتبقى كما هي بعد حفظ المصنف وإعادة تحميله.
لا يتحكم `getShowDrill()` إلا في رؤية الأزرار، ولا يغيّر حالة توسيع عناصر الجدول المحوري أو طيها. لا تخلطه مع `getEnableDrilldown()` و`setEnableDrilldown(Boolean)`، اللذين يتحكمان في الانتقال بالنقر المزدوج إلى صفوف المصدر، لا في عرض أدوات التحكم الخاصة بتوسيع البنية الهرمية.
اتبع التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وضع `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. تأكد من أن `pivotTable.getShowDrill()` يُرجع `true` للجدول المحوري الجديد.
3. استدعِ `pivotTable.setShowDrill(false)` من دون تغيير إعداد `EnableDrilldown`.
4. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري.
5. احفظ المصنف باستخدام `workbook.save("outputShowDrillButtons.xlsx")`.
6. أعد فتح المصنف المحفوظ، وافحص أول جدول محوري في ورقة العمل الأولى، وتحقق من أن `getShowDrill()` يُرجع `false`.
لم تعد أزرار `+` و`-` تظهر بجوار تسميات الصفوف. تحتفظ عناصر الجدول المحوري بحالة التوسيع الحالية. ولأن العينة لا تطوي أي عناصر صراحةً، تبقى البنية الهرمية الافتراضية الموسعة على حالها.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/nodejs-java/discrete-group-pivot-fields/)
- [عرض أو تصفية أعلى 10 عناصر في الجدول المحوري](/cells/ar/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}