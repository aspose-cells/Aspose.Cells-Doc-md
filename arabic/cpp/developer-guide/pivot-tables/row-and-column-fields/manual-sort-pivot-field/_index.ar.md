---
title: فرز يدوي لحقل جدول محوري
linktitle: فرز يدوي لحقل جدول محوري
description: ترتيب عناصر حقل PivotTable يدويًا في Aspose.Cells for C++ باستخدام التحركات النسبية، المواضع المطلقة، تبادل العناصر، وتحركات العقدة الأب.
keywords: Aspose.Cells, C++, جدول محوري, حقل محوري, ترتيب يدوي, عناصر محورية, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ar/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
يتيح Microsoft Excel للمستخدمين سحب عناصر حقل PivotTable إلى أي موضع. يمكن أن يختلف الترتيب المخصص الناتج عن ترتيب مصدر البيانات أو الترتيب الأبجدي.
توفر Aspose.Cells for C++ 26.11 عدة واجهات برمجة تطبيقات حالية لإنشاء ترتيب يدوي للعناصر:
- `PivotItem.Move(int32_t offset)` ينقل العنصر لأعلى أو لأسفل بإزاحة نسبية.
- `PivotItem.GetPosition()` و `PivotItem.SetPosition(int32_t)` تقرأ وتكتب الموضع الصفري للعنصر داخل حقله.
- `PivotItemCollection.SwapItem(int index1, int index2)` تبدل عنصرين في مواضعهما الحالية.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` يحرك عنصرًا داخل عقدة الأب عندما تكون عدة حقول متداخلة في منطقة الصف أو العمود.
يتم الوصول إلى عناصر الحقل عبر مجموعة `PivotItems` الخاصة بالحقل. على سبيل المثال، `productField.GetPivotItems().Get(u"cherry")` تُعيد العنصر `cherry` من الحقل `product`.
يتم تطبيق ترتيب يدوي ما دام الحقل غير مرتّب تلقائيًا. يؤدي تغيير ترتيب العناصر إلى تحديث مجموعة عناصر PivotTable. يُعرض الترتيب الجديد في الصفوف المعروضة بعد استدعاء `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
الأعضاء التالية مهجورة ولا يجب استخدامها في الشيفرة الجديدة:
- `PivotItem.GetPositionInSameParentNode()` مهجور. استخدم `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` لتحريك عنصر داخل عقدة الأب.
- `PivotItem.Move(int32_t offset, bool isSameParent)` مهجور. استخدم الدالة ذات المعامل الواحد `PivotItem.Move(int32_t)` لجميع التحركات الأخرى و`PivotTable.MoveItem(...)` للتحركات داخل عقدة الأب.
- `PivotItem.GetIndex()` مهجور. استخدم `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` مهجور. استخدم `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- حقل الحالة أو الأولوية يفضَّل عرضه بترتيب تجاري مثل **عالي، متوسط، منخفض**، وهو ليس أبجديًا ولا يطابق ترتيب مصدر البيانات.
- يجب أن يتبع تقرير تسلسلًا ثابتًا للشركة، مثل مناطق المبيعات أو الأشهر بترتيب السنة المالية.
- يوجد عنصر واحد فقط في غير مكانه، مثل عنصر جديد يجب أن يكون في أعلى القائمة أو نهايتها، ونقل هذا العنصر يكون أكثر كفاءة من فرز الحقل بأكمله.
- حقلان متداخلان في منطقة الصف، وتحتاج عناصر الحقل الداخلي إلى ترتيب مختلف داخل إحدى المجموعات الخارجية.

## **نقل عنصر بإزاحة نسبية**
`PivotItem.Move(int32_t offset)` يغيّر موضع العنصر نسبةً إلى موضعه الحالي:
- إزاحة سلبية تحرك العنصر لأعلى.
- إزاحة إيجابية تحرك العنصر لأسفل.
- إزاحة `0` تجعل العنصر يبقى في موقعه الحالي.
- إذا كانت الإزاحة ستحرك العنصر إلى ما وراء الموضع الأول أو الأخير، يتوقف العنصر عند ذلك الحد بدلًا من إلقاء استثناء.
جميع الأمثلة تستخدم بيانات المصدر التالية. كل مثال هو برنامج كامل مستقل يتضمن `Aspose.Cells.h` ويستخدم مساحة الاسم `Aspose::Cells`، ويعيد إنشاء بيانات المصدر، ويخلق مصنفًا خاصًا به وPivotTable، ولا يعتمد على مثال آخر.
| الصف | العمود A | العمود B | العمود C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
استخدم الخطوات التالية لنقل العناصر بإزاحة نسبية:
1. إنشاء مصنف وتعبئة الخلايا `A1:C6` ببيانات العينة المشتركة.
2. إنشاء PivotTable مباشرةً عبر إسناد نتيجة `worksheet.PivotTables.Add("=A1:C6", 1, 4)` إلى متغيّر من نوع `PivotTable`.
3. استخدام `AddFieldToArea` لإضافة `product` إلى منطقة الصفوف و`amount` إلى منطقة البيانات، ثم استدعاء `PivotTable.CalculateData()`.
4. الحصول على حقل `product` عبر `pivotTable.GetRowFields().Get(0)`.
5. نقل `cherry` إلى الأعلى باستخدام `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. نقل `banana` إلى أسفل بموقعين باستخدام `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. استدعاء `PivotTable.CalculateData()` مرة أخرى وقراءة تسميات الصفوف المعروضة من نطاق PivotTable.
8. طباعة التسميات المعروضة و`productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. حفظ المصنف باسم `outputManualSortByMove.xlsx`.
ترتيب العناصر المعروضة هو `cherry apple carrot potato banana`. الموضع الصفري للـ `banana` هو `4`.

```cpp
#include "Aspose.Cells.h"
#include <string>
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **تعيين الموضع المطلق لعنصر**
`PivotItem.GetPosition()` و `PivotItem.SetPosition(int32_t)` تقرأ وتكتب الموضع الصفري للعنصر بين جميع عناصر حقله. تعيين موضع ينقل العنصر إلى ذلك الموضع، وتتحرك العناصر بين الموضعين القديم والجديد بمقدار واحد.
قيمة أقل من `0` تُعامل كالموضع الأول. قيمة تتجاوز آخر موضع صالح تُعامل كآخر موضع.
`PivotField.Items` يُظهر عناوين العناصر بترتيبها الحالي. `PivotField.OriginalItems` يحافظ على ترتيب مصدر البيانات، مما يتيح مقارنة التسلسل الحالي بالأصل.
استخدم الخطوات التالية لتعيين مواضع العناصر المطلقة:
1. إنشاء المصنف، تعبئة بيانات العينة المشتركة، وإنشاء PivotTable.
2. استخدام `AddFieldToArea` لإضافة `product` إلى منطقة الصفوف و`amount` إلى منطقة البيانات، ثم حساب PivotTable.
3. الحصول على حقل `product` وعناصر `cherry` الخاصة به.
4. قراءة وطباعة الموضع الأولي للـ `cherry`، وهو `4`.
5. نقل `cherry` إلى الموضع الأول باستخدام `cherry.SetPosition(0)`.
6. نقل `apple` إلى الموضع الأخير باستخدام `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. استدعاء `PivotTable.CalculateData()`.
8. طباعة ترتيب العناصر الحالي والترتيب الأصلي لمصدر البيانات.
9. طباعة الموضع النهائي للـ `cherry`.
10. حفظ المصنف باسم `outputManualSortByPosition.xlsx`.
ترتيب العناصر الحالي هو `cherry banana carrot potato apple`. يبقى ترتيب مصدر البيانات الأصلي `apple banana carrot potato cherry`، والموضع النهائي للـ `cherry` هو `0`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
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
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **تبديل عنصرين**
`PivotItemCollection.SwapItem(int index1, int index2)` تبدل عنصرين في مكالمة واحدة. هذه هي النسخة الوحيدة من `SwapItem`.
كلا المعاملين هما مواضع صفرية في ترتيب الحقل الحالي. لا يشيران إلى الفهارس في بيانات المصدر الأصلية. فهرس خارج المجموعة يسبب استثناء Aspose غير مشتق من `std::exception`. استخدام نفس الفهرس مرتين يجعل الترتيب يبقى دون تغيير.
استخدم الخطوات التالية لتبديل عناصر PivotTable:
1. إنشاء المصنف، تعبئة بيانات العينة المشتركة، وإنشاء PivotTable مع `product` في منطقة الصفوف و`amount` في منطقة البيانات.
2. حساب PivotTable والحصول على `productField.GetPivotItems()` كمجموعة `PivotItemCollection`.
3. تبديل المواضع `0` و `4`.
4. تبديل المواضع `1` و `3`.
5. استدعاء `PivotTable.CalculateData()` وقراءة تسميات الصفوف المعروضة.
6. طباعة التسميات المعروضة.
7. حفظ المصنف باسم `outputManualSortBySwap.xlsx`.
الترتيب النهائي المعروض هو `cherry potato carrot banana apple`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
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
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **نقل عنصر داخل عقدة الأب**
عند تداخل عدة حقول في منطقة الصف أو العمود، كل عنصر من حقل داخلي يتبع العنصر الأب المعروض فوقه. `PivotItem.Move(int32_t)` و `PivotItem.GetPosition()` تحتسب المواضع عبر جميع عناصر الحقل بغض النظر عن عقدة الأب. وبالتالي، إزاحة نسبية `1` قد تتخطى العناصر التي تنتمي إلى عقدة أخرى.
- `region` يحدد منطقة الحقل وهو إما `PivotFieldType::Row` أو `PivotFieldType::Column`.
- `nodes` هو مسار عناوين العناصر من العنصر الخارجي حتى العنصر الذي يتم تحريكه.
- مسار مثل `fruit`, `cherry` يحدد `cherry` داخل عقدة `fruit`.
- مسار يحتوي على عنوان واحد يشير إلى عنصر من الحقل الخارجي.
- عند `absolute` = `true`، `offset` هو الموضع المستهدف داخل العقدة: `0` هو الموضع الأول، القيمة السالبة هي الموضع الأخير، والقيمة التي تتجاوز الشقيقة الأخيرة تتوقف عند الموضع الأخير.
- عند `absolute` = `false`، `offset` هو عدد المواضع النسبية. القيمة السالبة تحرك العنصر لأعلى.
- العنصر لا يغادر عقدة الأب أبدًا.
- إزاحة أو موضع مستهدف يتجاوز الشقيقة الأولى أو الأخيرة يتوقف عند ذلك الحد.
- إذا لم يحدد المسار عنصرًا من الحقل المحدد، يبقى الترتيب دون تغيير.
`PivotTable.MoveItem` هو التحميل الزائد الوحيد لهذه الطريقة.
استخدم الخطوات التالية لإعادة ترتيب العناصر داخل عقدة الصفوف المتداخلة:
1. إنشاء المصنف وتعبئة بيانات العينة المشتركة في `A1:C6`.
2. إنشاء PivotTable عبر `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. استخدام `AddFieldToArea` لإضافة `category` ثم `product` إلى منطقة الصفوف، وإضافة `amount` إلى منطقة البيانات.
4. استدعاء `PivotTable.CalculateData()`.
5. نقل `cherry` إلى الموضع الأول داخل عقدة `fruit` باستخدام `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. نقل `potato` أعلى موضع واحد داخل عقدة `vegetable` باستخدام `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. نقل عقدة `vegetable` الخارجية نفسها إلى الأعلى باستخدام `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. استدعاء `PivotTable.CalculateData()` وقراءة تسميات الصفوف المعروضة.
9. طباعة التسميات المعروضة.
10. حفظ المصنف باسم `outputManualSortInNode.xlsx`.
11. إعادة تحميل ذلك المصنف عبر `Workbook workbook("outputManualSortInNode.xlsx")`.
12. الحصول على PivotTable المعاد تحميله، استدعاء `CalculateData()`، قراءة التسميات مرة أخرى، وطباعةها لإظهار أن الترتيب اليدوي يبقى بعد الحفظ وإعادة التحميل.
تسلسل التسميات المعروضة قبل وبعد إعادة التحميل هو `vegetable potato carrot fruit cherry apple banana`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
ترتيب يدوي يُطبق ما دام الحقل غير مرتّب تلقائيًا. استدعاء `PivotField.SortBy(SortOrder::Ascending)` أو `PivotField.SortBy(SortOrder::Descending)` يتجاوز الترتيب اليدوي. استدعاء `PivotField.SortBy(SortOrder::Natural)` يعيد الترتيب اليدوي.
تستخدم حقول الأعمدة نفس استدعاءات `PivotTable.MoveItem` كما هي في حقول الصفوف. على سبيل المثال، `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` يحرك `Q2` قبل العنصر الذي يسبقها.
{{% /alert %}}

## **مقالات ذات صلة**
- [الفرز التلقائي لحقل الجدول المحوري](/cells/ar/cpp/auto-sort-pivot-field/)
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/cpp/discrete-group-pivot-fields/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}