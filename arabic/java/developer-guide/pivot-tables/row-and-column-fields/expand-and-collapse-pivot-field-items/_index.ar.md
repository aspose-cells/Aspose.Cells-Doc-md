---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلّم كيفية توسيع عناصر حقول الجدول المحوري في جدول محوري في Excel أو طيها، وإدارة تفاصيل حقل جدول محوري بالكامل، والتحكم في أزرار التوسيع/الطي باستخدام Aspose.Cells for Java.
keywords: Aspose.Cells, Java, جدول محوري, توسيع, طي, PivotItem, PivotField, showDrill, isDetailHidden, جدول محوري في Excel
type: docs
weight: 100
url: /ar/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف عرضًا هرميًا. في العرض الهرمي الذي يحتوي على حقل `category` خارجي وحقل `product` داخلي، يحتوي كل عنصر من عناصر `category` على عناصر `product` المقابلة أسفله.
توفر Aspose.Cells ثلاث آليات تحكم منفصلة لإدارة هذا العرض الهرمي:
- تتحكم `PivotItem.isDetailHidden()` و`PivotItem.setDetailHidden(boolean)` في حالة توسيع عنصر الجدول المحوري أو طيه.
- تتحكم `PivotField.showAllDetails()` و`PivotField.hideAllDetails()` في تفاصيل جميع عناصر الحقل.
- تتحكم `PivotTable.getShowDrill()` و`PivotTable.setShowDrill(boolean)` في ظهور أزرار التوسيع والطي `+` و`-` في منطقة تسميات الصفوف.
حالة العنصر ورؤية الأزرار أمران منفصلان. يؤدي استدعاء `pivotTable.setShowDrill(false)` إلى إخفاء أزرار التوسيع والطي، لكنه لا يوسّع أي عنصر من عناصر الجدول المحوري ولا يطوي أيًا منها.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` و`PivotField.hideAllDetails()` دالتين لا تستقبلان أي معاملات، ويجب استدعاؤهما على كائن `PivotField` المطلوب.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر `category` خارجي مع عناصر `product` الداخلية أسفله.
- قد يصعب فحص العروض الهرمية الكبيرة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يعرض الملخصات أولًا، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- تدعم Aspose.Cells التحكم على مستوى العنصر من خلال `PivotItem.isDetailHidden()` و`PivotItem.setDetailHidden(boolean)`، والتحكم على مستوى الحقل من خلال `PivotField.showAllDetails()` و`PivotField.hideAllDetails()`، والتحكم في رؤية أزرار التوسيع والطي من خلال `PivotTable.getShowDrill()` و`PivotTable.setShowDrill(boolean)`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
تُرجع `PivotItem.isDetailHidden()` حالة ما إذا كان العنصر موسعًا أو مطويًا، بينما تغيّر `PivotItem.setDetailHidden(boolean)` هذه الحالة. اضبط القيمة على `true` لطي العنصر وإخفاء الصفوف التي يساهم بها حقل الصفوف الداخلي. اضبطها على `false` لتوسيع العنصر وإظهار تلك الصفوف مجددًا.
يستخدم العرض الهرمي في النموذج `category` كحقل صفوف خارجي و`product` كحقل صفوف داخلي. استرجع عنصر `fruit` عبر مفهرس السلسلة الخاص بـ `PivotItemCollection`، على سبيل المثال `field.getPivotItems().get("fruit")`.
استخدم التسلسل التالي للتحكم في عنصر مفرد:
1. أنشئ الجدول المحوري النموذجي باستخدام `sheet.getPivotTables().add("=A1:C6", 1, 4)`، واستخدم كائن PivotTable الذي أعادته العملية مباشرةً.
2. أضف `category` إلى منطقة الصفوف أولًا و`product` إلى منطقة الصفوف ثانيًا. أضف `amount` إلى منطقة البيانات.
3. استحقل كائن `PivotField` المقابل للحقل `category` من مجموعة حقول الصفوف في الجدول المحوري.
4. استدعِ `field.getPivotItems().get("fruit").setDetailHidden(true)` لطي عنصر `fruit` فقط.
5. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري المعروض.
6. اقرأ `field.getPivotItems().get("fruit").isDetailHidden()` مجددًا وتحقق من أن قيمته هي `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، استدعِ `field.getPivotItems().get("fruit").setDetailHidden(false)` ثم استدعِ `pivotTable.calculateData()` مجددًا.
يكون التخطيط المتوقع قبل طي `fruit` كما يلي:
- يحتوي `fruit` على المجموع الفرعي `105` ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يحتوي `vegetable` على المجموع الفرعي `60` ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- تكون قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تُخفى الصفوف الفرعية لـ `fruit`، ويعرض صف `fruit` القيمة `105`.
- يظل العنصر `vegetable` موسعًا ويعرض القيمة `60`، مع عرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- تظل قيمة `Grand Total` هي `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
يطوي `PivotField.hideAllDetails()` جميع عناصر الحقل المحدد، بينما يوسّع `PivotField.showAllDetails()` جميع العناصر التي سبق طيها في ذلك الحقل. لا تستقبل كلتا الدالتين أي معاملات.
طبّق العملية على الحقل الخارجي `category` بحيث تتأثر تفاصيل `product` الداخلية الموجودة أسفل كل `category`. استدعِ `pivotTable.calculateData()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في حقل كامل:
1. أنشئ الجدول المحوري النموذجي نفسه، ضع `category` و`product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. استحقل كائن `PivotField` المقابل للحقل `category` من مجموعة حقول الصفوف.
3. استدعِ `categoryField.hideAllDetails()` دون تمرير أي معاملات.
4. استدعِ `pivotTable.calculateData()`.
5. تحقق من أن ما يبقى هو `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165` فقط.
6. استدعِ `categoryField.showAllDetails()` دون تمرير أي معاملات.
7. استدعِ `pivotTable.calculateData()` مجددًا.
8. تحقق من استعادة العرض الهرمي بالكامل.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
يحتوي العرض الهرمي المستعاد على `fruit` بقيمة `105` و`apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25` و`vegetable` بقيمة `60` و`carrot` بقيمة `20` و`potato` بقيمة `40` و`Grand Total` بقيمة `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
تُرجع `PivotTable.getShowDrill()` إعداد رؤية أزرار التوسيع والطي، وقيمته الافتراضية `true`. يقابل هذا الإعداد الخيار **إظهار أزرار التوسيع/الطي** في Excel ضمن خيارات PivotTable.
استدعِ `pivotTable.setShowDrill(false)` لإخفاء أزرار التوسيع والطي `+` و`-` بجوار تسميات الصفوف. يُخزَّن الإعداد في تعريف PivotTable تحت اسم السمة `showDrill` ويبقى ساريًا بعد حفظ المصنف وإعادة تحميله.
يتحكم إعداد أزرار التوسيع والطي في ظهورها فقط، ولا يغيّر حالة توسيع عناصر الجدول المحوري أو طيها. لا تخلط بين هذا الإعداد و`PivotTable.getEnableDrilldown()` و`PivotTable.setEnableDrilldown(boolean)`، اللذين يتحكمان في الانتقال بالنقر المزدوج إلى صفوف المصدر، لا في إظهار عناصر التحكم الخاصة بتوسيع البنية الهرمية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، ضع `category` و`product` في منطقة الصفوف بهذا الترتيب، و`amount` في منطقة البيانات.
2. تحقق من أن `pivotTable.getShowDrill()` تُرجع `true` في PivotTable الجديد.
3. استدعِ `pivotTable.setShowDrill(false)` دون تغيير `pivotTable.getEnableDrilldown()`.
4. استدعِ `pivotTable.calculateData()` لتحديث تخطيط الجدول المحوري.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص أول PivotTable في ورقة العمل الأولى، وتحقق من أن `pivotTable.getShowDrill()` تُرجع `false`.
لم تعد الأزرار `+` و`-` ظاهرة بجوار تسميات الصفوف. وتحتفظ عناصر الجدول المحوري بحالة التوسيع الحالية. ونظرًا إلى أن النموذج لا يطي أي عنصر صراحةً، يظل عرضه الهرمي الافتراضي موسعًا.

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
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/java/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/java/discrete-group-pivot-fields/)
- [عرض أو ترشيح أفضل 10 في الجدول المحوري](/cells/ar/java/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}