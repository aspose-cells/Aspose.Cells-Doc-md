---
title: توسيع عناصر حقول الجدول المحوري وطيها
linktitle: توسيع وطي
description: تعلّم كيفية توسيع عناصر الحقول المحورية في جدول محوري في Excel أو طيها، وإدارة تفاصيل حقل محوري بأكمله، والتحكم في أزرار التنقل الخاصة بالتوسيع والطي باستخدام Aspose.Cells for C++.
keywords: Aspose.Cells, C++, جدول محوري, توسيع, طي, PivotItem, PivotField, ShowDrill, IsDetailHidden, جدول محوري في Excel
type: docs
weight: 100
url: /ar/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يعرض الجدول المحوري الذي يحتوي على حقول متعددة في منطقة الصفوف بنية هرمية. وفي بنية تضم حقل `category` خارجيًا وحقل `product` داخليًا، يحتوي كل عنصر من عناصر `category` على عناصر `product` المقابلة أسفله.
يوفر Aspose.Cells ثلاث أدوات تحكم منفصلة لإدارة هذه البنية الهرمية:
- `PivotItem.GetIsDetailHidden()` و`PivotItem.SetIsDetailHidden(bool)` تتحكم في حالة توسيع عنصر محوري فردي أو طيه.
- `PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()` تتحكم في تفاصيل جميع عناصر الحقل.
- `PivotTable.GetShowDrill()` و`PivotTable.SetShowDrill(bool)` تتحكم في ظهور أزرار التنقل `+` و`-` في منطقة تسميات الصفوف.
تعد حالة العنصر وظهور الأزرار مسألتين منفصلتين. إن استدعاء `SetShowDrill(false)` يخفي أزرار التنقل، لكنه لا يوسع أي عنصر محوري ولا يطويه.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()` فهما طريقتان بلا معاملات، ويجب استدعاؤهما على كائن `PivotField` المستهدف.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يعرض الجدول المحوري الذي يحتوي على حقلين أو أكثر في منطقة الصفوف، مثل `category` و`product`، كل عنصر `category` خارجي مع عناصر `product` الداخلية أسفله.
- قد يصعب استعراض البنى الهرمية الكبيرة. يؤدي طي العناصر المحددة إلى إنشاء تقرير يبرز الملخصات أولًا، مع السماح للمستخدمين بتوسيع العناصر ذات الصلة عند الحاجة.
- يوفر Aspose.Cells التحكم على مستوى العنصر من خلال `PivotItem.SetIsDetailHidden(bool)`، والتحكم على مستوى الحقل من خلال `PivotField.ShowAllDetails()` و`PivotField.HideAllDetails()`، والتحكم في ظهور أزرار التنقل من خلال `PivotTable.SetShowDrill(bool)`.

## **توسيع عنصر واحد من الجدول المحوري أو طيه**
تعرض `PivotItem.GetIsDetailHidden()` حالة توسيع العنصر أو طيه، وتغيّرها `PivotItem.SetIsDetailHidden(bool)`. اضبط القيمة على `true` لطي العنصر وإخفاء الصفوف التي يساهم بها حقل الصفوف الداخلي. اضبطها على `false` لتوسيع العنصر وإظهار تلك الصفوف مجددًا.
يستخدم المخطط النموذجي `category` كحقل صفوف خارجي و`product` كحقل صفوف داخلي. استرجع عنصر `fruit` من مجموعة `PivotItemCollection` التي تُرجعها `PivotField.GetPivotItems()`، على سبيل المثال `field.GetPivotItems().Get("fruit")`.
استخدم التسلسل التالي للتحكم في عنصر فردي:
1. أنشئ الجدول المحوري النموذجي باستخدام `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` واستخدم كائن PivotTable الناتج مباشرةً.
2. أضف `category` أولًا إلى منطقة الصفوف، ثم `product` إلى منطقة الصفوف. أضف `amount` إلى منطقة البيانات.
3. احصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف الخاصة بالجدول المحوري باستخدام `pivotTable.GetRowFields().Get("category")`.
4. استدعِ `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` لطي عنصر `fruit` فقط.
5. استدعِ `pivotTable.CalculateData()` لتحديث تخطيط الجدول المحوري المعروض.
6. اقرأ `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` مجددًا وتحقق من أن القيمة التي يُرجعها التعبير هي `true`.
7. احفظ المصنف باسم `outputExpandCollapsePivotItem.xlsx`.
لتوسيع العنصر نفسه لاحقًا، استدعِ `SetIsDetailHidden(false)` ثم استدعِ `pivotTable.CalculateData()` مجددًا.
التخطيط المتوقع قبل طي `fruit` هو:
- يبلغ المجموع الفرعي لـ `fruit` القيمة `105`، ويعرض `apple` بقيمة `50` و`banana` بقيمة `30` و`cherry` بقيمة `25`.
- يبلغ المجموع الفرعي لـ `vegetable` القيمة `60`، ويعرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- قيمة `Grand Total` هي `165`.
بعد طي `fruit` فقط:
- تُخفى الصفوف الفرعية لـ `fruit`، ويعرض صف `fruit` القيمة `105`.
- يبقى `vegetable` في حالة التوسيع ويعرض `60`، مع عرض `carrot` بقيمة `20` و`potato` بقيمة `40`.
- يبقى `Grand Total` بقيمة `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **توسيع حقل الجدول المحوري بالكامل أو طيه**
تطوي `PivotField.HideAllDetails()` جميع عناصر الحقل المحدد، بينما توسع `PivotField.ShowAllDetails()` جميع العناصر التي طُويت سابقًا في ذلك الحقل. كلتا الطريقتين لا تقبلان أي معاملات.
طبّق العملية على حقل `category` الخارجي حتى تتأثر تفاصيل `product` الداخلية الموجودة أسفل كل `category`. استدعِ `pivotTable.CalculateData()` بعد كل عملية لتحديث التخطيط المعروض.
استخدم التسلسل التالي للتحكم في حقل بأكمله:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وجود `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. احصل على `PivotField` الخاص بـ `category` من مجموعة حقول الصفوف باستخدام `pivotTable.GetRowFields().Get("category")`.
3. استدعِ `categoryField.HideAllDetails()` من دون معاملات.
4. استدعِ `pivotTable.CalculateData()`.
5. تحقق من أن ما تبقى هو `fruit` بقيمة `105` و`vegetable` بقيمة `60` و`Grand Total` بقيمة `165` فقط.
6. استدعِ `categoryField.ShowAllDetails()` من دون معاملات.
7. استدعِ `pivotTable.CalculateData()` مجددًا.
8. تحقق من استعادة البنية الهرمية الكاملة.
9. احفظ المصنف باسم `outputExpandCollapsePivotField.xlsx`.
تحتوي البنية المستعادة على `fruit` بقيمة `105`، و`apple` بقيمة `50`، و`banana` بقيمة `30`، و`cherry` بقيمة `25`، و`vegetable` بقيمة `60`، و`carrot` بقيمة `20`، و`potato` بقيمة `40`، و`Grand Total` بقيمة `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **إظهار أزرار التوسيع/الطي أو إخفاؤها**
تتيح `PivotTable.GetShowDrill()` و`PivotTable.SetShowDrill(bool)` الوصول إلى خاصية `bool` قيمتها الافتراضية `true`. وهي تطابق خيار **إظهار أزرار التوسيع والطي** في Excel ضمن خيارات الجدول المحوري.
استدعِ `SetShowDrill(false)` لإخفاء أزرار التنقل `+` و`-` بجوار تسميات الصفوف. تُخزّن الخاصية في تعريف PivotTable باسم السمة `showDrill`، وتبقى محفوظة عند حفظ المصنف وإعادة تحميله.
يتحكم `ShowDrill` فقط في ظهور الأزرار، ولا يغيّر حالة توسيع العناصر المحورية أو طيها. لا تخلطه مع `EnableDrilldown`، الذي يُتاح عبر `PivotTable.GetEnableDrilldown()` و`PivotTable.SetEnableDrilldown(bool)`، ويتحكم في الانتقال التفصيلي عبر النقر المزدوج إلى صفوف المصدر، بدلًا من التحكم في عرض أدوات توسيع البنية.
استخدم التسلسل التالي لإخفاء الأزرار والتحقق من حفظ الإعداد:
1. أنشئ الجدول المحوري النموذجي نفسه، مع وجود `category` و`product` في منطقة الصفوف بهذا الترتيب و`amount` في منطقة البيانات.
2. تحقق من أن قيمة `GetShowDrill()` في الجدول المحوري الجديد هي `true`.
3. استدعِ `pivotTable.SetShowDrill(false)` دون تغيير `EnableDrilldown`.
4. استدعِ `pivotTable.CalculateData()` لتحديث تخطيط الجدول المحوري.
5. احفظ المصنف باسم `outputShowDrillButtons.xlsx`.
6. أعد فتح المصنف المحفوظ، وافحص أول PivotTable في ورقة العمل الأولى، وتحقق من أن قيمة `GetShowDrill()` تبقى `false`.
لا تظهر الأزرار `+` و`-` بجوار تسميات الصفوف. وتحتفظ العناصر المحورية بحالة التوسيع الحالية. ولأن العينة لا تطوي أي عناصر صراحةً، تظل البنية الافتراضية في حالة التوسيع.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/cpp/discrete-group-pivot-fields/)
- [عرض أفضل 10 عناصر أو التصفية في الجدول المحوري](/cells/ar/cpp/top-10-show-or-filter-in-pivot-table/)
- [تحديث الجدول المحوري](/cells/ar/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}