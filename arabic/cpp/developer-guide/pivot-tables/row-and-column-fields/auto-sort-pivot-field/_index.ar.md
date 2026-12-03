---
title: الفرز التلقائي لحقل الجدول المحوري
linktitle: الفرز التلقائي لحقل الجدول المحوري
description: تعلّم كيفية إجراء الفرز التلقائي لحقل في جدول محوري في Excel حسب التسميات، أو حسب الإجماليات الكلية لحقل بيانات، أو حسب قيم صف أو عمود محدد، وكيف تقرأ إعدادات الفرز التلقائي لاحقًا باستخدام Aspose.Cells for C++.
keywords: Aspose.Cells for C++, جدول محوري, الفرز التلقائي, PivotField, SortBy, SortOrder, SortSetting, الإجمالي الكلي, C++, جدول محوري في Excel
type: docs
weight: 110
url: /ar/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **مقدمة**
افتراضيًا، يحافظ حقل الجدول المحوري على عناصره وفق ترتيب المصدر. يمكن لـ Aspose.Cells فرز عناصر حقل الجدول المحوري تلقائيًا عبر طرائق `PivotField.SortBy`، التي تقابل خيارات **AutoSort** في PivotTable في Excel:
- يرتّب `PivotField.SortBy(SortOrder::Ascending)` العناصر حسب تسمياتها، أي حسب التسمية.
- يرتّب `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` العناصر حسب قيم حقل بيانات. مرّر `nullptr` كمعامل `cellName` لترتيب العناصر حسب الإجماليات الكلية، أو مرّر اسم خلية داخل عمود قيم أو صف قيم لترتيبها حسب ذلك العمود أو الصف المحدد فقط.
- يقرأ `PivotField.GetSortSetting()` إعداد الفرز التلقائي المطبق ويعيده في صورة كائن `PivotFieldSortSetting`.
يمثل المعامل `fieldSortedBy` الفهرس الذي يبدأ من الصفر لحقل البيانات الذي ترتب العناصر وفق قيمه، لذا يشير `0` إلى الحقل الأول في منطقة البيانات ويشير `1` إلى الحقل الثاني. يوفر `SortOrder` القيم `SortOrder::Ascending` و`SortOrder::Descending` و`SortOrder::Natural`، حيث يحافظ `Natural` على العناصر وفق ترتيب المصدر.
بعد تطبيق الفرز، استدعِ `PivotTable.CalculateData()` حتى تعكس منطقة PivotTable المعروضة ترتيب العناصر الجديد. تحتفظ مجموعة `PivotField.GetPivotItems()` الخاصة بالحقل نفسه بترتيب المصدر؛ ولا يُعاد ترتيب سوى الصفوف والأعمدة المعروضة، ولهذا تقرأ الأمثلة التالية الخلايا المعروضة في منطقة الجدول المحوري.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()` و`PivotField.IsAscendSort()` و`PivotField.GetAutoSortField()` و`PivotField.GetNonAutoSortDefault()` مهملة. كما أن طريقة `SortBy(SortOrder, int)` ذات المعاملين وطريقة `SortBy(SortOrder, int, PivotLineType, String)` ذات المعاملات الأربعة مهملتان. استخدم طرائق `SortBy` ذات المعامل الواحد والثلاثة مع `PivotField.GetSortSetting()` بدلًا من هذه الطرق.
{{% /alert %}}

## **سيناريوهات الاستخدام المحتملة**
- يصعب استعراض PivotTable الذي يعرض المناطق وفق ترتيب المصدر. يؤدي الفرز الأبجدي لحقل الصف حسب التسمية إلى ترتيب ثابت يمكن التنبؤ به.
- تظهر تقارير المبيعات بأفضل صورة عندما تتصدر العناصر الأكثر أداءً. يضع الفرز التنازلي لحقل صف حسب الإجماليات الكلية لحقل بيانات الإجمالي الأعلى في المقدمة.
- عندما يضع PivotTable حقلًا في منطقة الأعمدة، غالبًا ما يقتصر الترتيب المطلوب على صف واحد فقط، مثل أرقام ربع واحد أو منطقة واحدة. يؤدي الفرز حسب صف أو عمود محدد إلى ترتيب العناصر وفق قيم ذلك الصف أو العمود المحدد بدلًا من الإجماليات الكلية.
- يمكن لمسار عمل يعيد فتح المصنفات المحفوظة التحقق من إعداد فرز تلقائي موجود عبر `PivotField.GetSortSetting()` دون إعادة تطبيق أي عملية فرز.

## **الفرز حسب التسمية**
يرتّب `PivotField.SortBy(SortOrder::Ascending)` عناصر حقل الجدول المحوري حسب تسمياتها. عند تطبيقه على حقل صف، تظهر تسميات الصفوف بترتيب أبجدي تصاعدي بعد استدعاء `PivotTable.CalculateData()`.
تحتوي بيانات العينة على ثلاث مناطق وفق ترتيب مصدر غير أبجدي: `West` و`East` و`North`. ويُعد العمود `sales` حقل البيانات الوحيد.
استخدم التسلسل التالي لفرز حقل صف حسب التسمية:
1. أنشئ PivotTable للعينة باستخدام `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` واستخدم كائن PivotTable الذي يُرجع مباشرةً.
2. أضف `region` إلى منطقة الصفوف و`sales` إلى منطقة البيانات.
3. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى يتوفر جسم الجدول المحوري.
4. استدعِ `regionField.SortBy(SortOrder::Ascending)` على حقل الصف.
5. استدعِ `pivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
6. احفظ المصنف باسم `outputAutoSortByLabel.xlsx`.
ينتقل ترتيب الصفوف المعروضة من ترتيب المصدر `West` و`East` و`North` إلى الترتيب الأبجدي الموضح أدناه.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
إذا كان الحقل يحمل بالفعل إعداد فرز تلقائي قائم على القيم، فإن استدعاء `SortBy(SortOrder)` ذي المعامل الواحد يغيّر اتجاه هذا الإعداد فقط، ولا يعيد الحقل إلى الفرز حسب التسمية. استخدم `PivotField.GetSortSetting().GetIsSortByLabels()` للتحقق من الوضع النشط.
{{% /alert %}}

## **الفرز حسب الإجماليات الكلية لحقل بيانات**
يرتّب `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` عناصر حقل الجدول المحوري وفق قيم حقل البيانات بدلًا من تسمياتها. عندما تكون قيمة `cellName` هي `nullptr`، تُرتب العناصر وفق الإجماليات الكلية لحقل البيانات الذي يحدده `fieldSortedBy`.
ينتج عن بيانات العينة الإجماليات التالية للمناطق: `West` بقيمة `60`، و`East` بقيمة `70`، و`North` بقيمة `80`. وعليه، يضع الفرز التنازلي حسب الإجماليات الكلية `North` في المقدمة.
استخدم التسلسل التالي لفرز حقل صف حسب الإجماليات الكلية:
1. أنشئ PivotTable للعينة نفسها مع وضع `region` في منطقة الصفوف و`sales` كحقل البيانات الوحيد.
2. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى يتوفر جسم الجدول المحوري.
3. استدعِ `regionField.SortBy(SortOrder::Descending, 0, nullptr)` حتى يرتّب حقل البيانات الموجود عند الفهرس `0` المناطق وفق إجمالياتها الكلية.
4. استدعِ `pivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortByGrandTotal.xlsx`.
ينتقل ترتيب الصفوف المعروضة من `West` و`East` و`North` إلى الترتيب أدناه.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **الفرز حسب صف أو عمود محدد**
الطريقة نفسها ذات المعاملات الثلاثة ترتّب العناصر وفق قيم عمود واحد أو صف واحد محدد عندما يشير `cellName` إلى خلية داخل ذلك العمود أو الصف. تُقبل أي خلية في عمود القيم عند فرز حقل صف، سواء كانت خلية في جسم الجدول المحوري أو خلية الإجمالي الكلي أو خلية رأس العمود، لأن Aspose.Cells يحدد العمود الذي تنتمي إليه الخلية. وينطبق الأمر نفسه على صف القيم عند فرز حقل عمود. تستخدم الأمثلة خلية الإجمالي الكلي. وإذا كانت الخلية خارج أعمدة القيم، مثل خلية تسمية صف أو خلية خارج منطقة الجدول المحوري، فيُطرح الاستثناء `ArgumentOutOfRangeException`.
يضع الجدول المحوري في العينة الآن `quarter` في منطقة الأعمدة. ويبدأ الجدول المحوري المعروض عند الخلية `E2`، لذا تقع ترويسات الأرباع في الصف `3`، وتقع صفوف المناطق في الصفوف من `4` إلى `6`، ويقع صف الإجمالي الكلي في الصف `7`. يحتوي العمود `G` على قيم `Q2`، لذا تصبح `G7` خلية الإجمالي الكلي في عمود `Q2`.
استخدم التسلسل التالي لفرز حقل صف حسب عمود محدد:
1. أنشئ PivotTable للعينة مع وضع `region` في منطقة الصفوف و`quarter` في منطقة الأعمدة و`sales` في منطقة البيانات.
2. استدعِ `pivotTable.CalculateData()` مرة واحدة حتى يتوفر جسم الجدول المحوري.
3. استدعِ `regionField.SortBy(SortOrder::Descending, 0, "G7")` لترتيب المناطق وفق قيم عمود `Q2`.
4. استدعِ `pivotTable.CalculateData()` مرة أخرى واقرأ تسميات الصفوف المعروضة.
5. احفظ المصنف باسم `outputAutoSortBySelectedColumn.xlsx`.
قيم `Q2` هي `East` بقيمة `60`، و`North` بقيمة `50`، و`West` بقيمة `20`، لذا ينتج الفرز التنازلي الترتيب أدناه.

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
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

يُفرز حقل العمود بالطريقة نفسها، إلا أن الخلية المحددة تحدد صفًا. عمود الإجمالي الكلي هو العمود `H`، وصف `West` هو الصف `4`، لذا تمثل `H4` خلية الإجمالي الكلي في صف `West`. يحتوي صف `West` على `Q1` بقيمة `40` و`Q2` بقيمة `20`، لذلك يضع الفرز التنازلي وفق ذلك الصف `Q1` قبل `Q2`.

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
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **الحصول على إعدادات الفرز التلقائي**
يعيد `PivotField.GetSortSetting()` إعداد الفرز التلقائي المطبق حاليًا على الحقل في صورة كائن `PivotFieldSortSetting`. وتوضح أعضاؤه طريقة فرز الحقل:
- يعيد `GetSortType()` اتجاه `SortOrder`، مثل `SortOrder::Ascending` أو `SortOrder::Descending`. وتُبلّغ حالة الحقل الجديد عن `SortOrder::Natural`، الذي يحافظ على العناصر وفق ترتيب المصدر.
- يعيد `GetIsSortByLabels()` القيمة `true` عندما تُرتب العناصر حسب تسمياتها.
- يعيد `GetSortBy()` الفهرس الذي يبدأ من الصفر لحقل البيانات الذي ترتب العناصر وفق قيمه، أو `-1` عندما يرتّب الحقل العناصر حسب التسميات.
- يعيد `GetCell()` اسم الخلية التي تحدد عمود القيم أو الصف المحدد، أو `nullptr` في الفرز حسب التسمية والإجماليات الكلية.
- يعيد `GetLineTypeSortedBy()` القيمة `PivotLineType::GrandTotal` عندما تُرتب العناصر وفق الإجماليات الكلية، والقيمة `PivotLineType::Regular` عندما تُرتب وفق صف أو عمود محدد. كما تُبلّغ عملية الفرز حسب التسمية عن `PivotLineType::GrandTotal` أيضًا، لذا يكون `GetIsSortByLabels()` هو العضو الذي يميّز بين هذه الأوضاع.
- يعيد `GetIsSimpleSort()` القيمة `true` للحقل الجديد ويظل `true` بعد تطبيق طرائق `SortBy`.
يُخزن الإعداد مع PivotTable ويبقى موجودًا بعد حفظ المصنف وإعادة تحميله.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **مقالات ذات صلة**
- [تجميع الحقول المحورية في الجدول المحوري](/cells/ar/cpp/group-pivot-fields-in-the-pivot-table/)
- [التجميع المنفصل لعناصر حقول الجدول المحوري](/cells/ar/cpp/discrete-group-pivot-fields/)
- [عرض أفضل 10 أو التصفية في الجدول المحوري](/cells/ar/cpp/top-10-show-or-filter-in-pivot-table/)
- [توسيع عناصر حقول الجدول المحوري وطيها](/cells/ar/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}