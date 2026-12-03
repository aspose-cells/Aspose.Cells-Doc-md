---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att automatiskt sortera ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna för ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser tillbaka inställningarna för automatisk sortering med Aspose.Cells for C++.
keywords: Aspose.Cells for C++, pivottabell, automatisk sortering, PivotField, SortBy, SortOrder, SortSetting, totalsumma, C++, Excel-pivottabell
type: docs
weight: 110
url: /sv/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av `PivotField.SortBy`-metoderna, som motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.SortBy(SortOrder::Ascending)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` sorterar objekten efter värdena i ett datafält. Ange `nullptr` som `cellName`-argumentet för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller värderad för att rangordna objekten endast efter den valda kolumnen eller raden.
- `PivotField.GetSortSetting()` returnerar den tillämpade konfigurationen för automatisk sortering som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för datafältet vars värden rangordnar objekten, så `0` avser det första fältet i dataområdet och `1` det andra. `SortOrder` definierar `SortOrder::Ascending`, `SortOrder::Descending` och `SortOrder::Natural`, där `Natural` behåller objekten i deras källordning.
När en sortering har tillämpats ska du anropa `PivotTable.CalculateData()` så att det renderade pivottabellområdet återger den nya objektordningen. Samlingen `PivotField.GetPivotItems()` för fältet självt behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är anledningen till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`, `PivotField.IsAscendSort()`, `PivotField.GetAutoSortField()` och `PivotField.GetNonAutoSortDefault()` är inaktuella. Även metodvarianten `SortBy(SortOrder, int)` med två argument och metodvarianten `SortBy(SortOrder, int, PivotLineType, String)` med fyra argument är inaktuella. Använd i stället metoderna `SortBy` med ett respektive tre argument tillsammans med `PivotField.GetSortSetting()`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport läses bäst när de bästa resultaten kommer först. Om ett radfält sorteras efter totalsummorna i ett datafält i fallande ordning flyttas den högsta totalsumman till toppen.
- När en pivottabell placerar ett fält i kolumnområdet gäller den relevanta rangordningen ofta endast en rad, till exempel värdena för ett enskilt kvartal eller en enskild region. När sorteringen sker efter en vald rad eller kolumn rangordnas objekten efter värdena i den specifika raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som öppnar sparade arbetsböcker igen kan verifiera en befintlig konfiguration för automatisk sortering via `PivotField.GetSortSetting()` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`PivotField.SortBy(SortOrder::Ascending)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `PivotTable.CalculateData()` har anropats.
Exempeldata innehåller tre regioner i en icke-alfabetisk källordning: `West`, `East` och `North`. `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa pivottabellen i exemplet med `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.SortBy(SortOrder::Ascending)` på radfältet.
5. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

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
Om fältet redan har en konfiguration för automatisk sortering baserad på värden ändrar anropet `SortBy(SortOrder)` med ett argument endast riktningen för den konfigurationen; det återställer inte fältet till etikettsortering. Kontrollera `PivotField.GetSortSetting().GetIsSortByLabels()` för att bekräfta vilket sorteringsläge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `nullptr` rangordnas objekten efter totalsummorna i det datafält som identifieras av `fieldSortedBy`.
Exempeldata ger följande totalsummor per region: `West` med `60`, `East` med `70` och `North` med `80`. En fallande sortering efter totalsummor flyttar därför `North` längst upp.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma exempeltabell med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.SortBy(SortOrder::Descending, 0, nullptr)` så att datafältet med index `0` rangordnar regionerna efter deras totalsummor.
4. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från `West`, `East`, `North` till rangordningen nedan.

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

## **Sortera efter en vald rad eller kolumn**
Den metodvariant med tre argument som används ovan rangordnar också objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den valda kolumnen eller raden. För ett radfält fungerar valfri cell i värdekolumnen, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer vilken kolumn cellen tillhör. Det motsvarande gäller för en värderad vid sortering av ett kolumnfält. Exemplen använder cellen med totalsumma. En cell utanför värdekolumnerna, till exempel en cell med radetikett eller en cell utanför pivottabellområdet, gör att `ArgumentOutOfRangeException` kastas.
Exemplet placerar nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cellen `E2`, vilket innebär att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och raden med totalsumma är rad `7`. Kolumn `G` innehåller `Q2`-värdena, så `G7` är cellen med totalsumma i kolumnen `Q2`.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa pivottabellen i exemplet med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.SortBy(SortOrder::Descending, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
`Q2`-värdena är `East` med `60`, `North` med `50` och `West` med `20`, så en fallande sortering ger följande ordning.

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

Ett kolumnfält sorteras på motsvarande sätt, men den valda cellen identifierar i så fall en rad. Kolumnen med totalsumma är kolumn `H`, och raden `West` är rad `4`, så `H4` är cellen med totalsumma i raden `West`. I raden `West` finns `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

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

## **Hämta inställningarna för automatisk sortering**
`PivotField.GetSortSetting()` returnerar den konfiguration för automatisk sortering som för närvarande tillämpas på fältet, i form av ett `PivotFieldSortSetting`-objekt. Medlemmarna i objektet anger hur fältet sorteras:
- `GetSortType()` returnerar sorteringsriktningen som ett `SortOrder`-värde, till exempel `SortOrder::Ascending` eller `SortOrder::Descending`. För ett nytt fält returneras `SortOrder::Natural`, vilket innebär att objekten behåller källordningen.
- `GetIsSortByLabels()` returnerar `true` när objekten sorteras efter sina etiketter.
- `GetSortBy()` returnerar det nollbaserade indexet för datafältet vars värden rangordnar objekten, eller `-1` när fältet sorteras efter etiketter.
- `GetCell()` returnerar namnet på den cell som identifierar den valda värdekolumnen eller värderaden, eller `nullptr` för sortering efter etiketter och totalsummor.
- `GetLineTypeSortedBy()` returnerar `PivotLineType::GrandTotal` när objekten rangordnas efter totalsummor och `PivotLineType::Regular` när de rangordnas efter en vald rad eller kolumn. En etikettsortering returnerar också `PivotLineType::GrandTotal`, så det är `GetIsSortByLabels()` som skiljer lägena åt.
- `GetIsSimpleSort()` returnerar `true` för ett nytt fält och förblir `true` efter att metoderna `SortBy` har tillämpats.
Konfigurationen lagras i `PivotTable` och bevaras när arbetsboken sparas och läses in igen.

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

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/cpp/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/cpp/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}