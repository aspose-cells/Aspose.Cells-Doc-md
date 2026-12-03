---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar objekt i pivotfält i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr knapparna för expandering och komprimering med Aspose.Cells for C++.
keywords: Aspose.Cells, C++, pivottabell, expandera, komprimera, PivotItem, PivotField, ShowDrill, IsDetailHidden, pivottabell i Excel
type: docs
weight: 100
url: /sv/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visas som en kontur. I en kontur med ett yttre `category`-fält och ett inre `product`-fält visas de motsvarande produktobjekten under varje kategoriobjekt.
Aspose.Cells erbjuder tre separata kontrollmekanismer för att hantera konturen:
- `PivotItem.GetIsDetailHidden()` och `PivotItem.SetIsDetailHidden(bool)` styr om ett enskilt pivotobjekt är expanderat eller komprimerat.
- `PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` styr om detaljerna visas för varje objekt i ett fält.
- `PivotTable.GetShowDrill()` och `PivotTable.SetShowDrill(bool)` styr om knapparna `+` och `-` visas i radetikettområdet.
Objektens tillstånd och knapparnas synlighet är oberoende av varandra. Att anropa `SetShowDrill(false)` döljer knapparna för expandering och komprimering utan att expandera eller komprimera några pivotobjekt.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med de inre produktobjekten under sig.
- Stora konturer kan bli svåra att överblicka. Genom att komprimera utvalda objekt skapas en rapport där sammanfattningen prioriteras, samtidigt som användare kan expandera relevanta objekt vid behov.
- Aspose.Cells stöder styrning på objektnivå via `PivotItem.SetIsDetailHidden(bool)`, styrning på fältnivå via `PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` samt styrning av knapparnas synlighet via `PivotTable.SetShowDrill(bool)`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.GetIsDetailHidden()` returnerar om ett objekt är expanderat eller komprimerat, och `PivotItem.SetIsDetailHidden(bool)` ändrar detta tillstånd. Ange värdet till `true` för att komprimera ett objekt och dölja de rader som det inre radfältet bidrar med. Ange värdet till `false` för att expandera objektet och visa raderna igen.
Exempelkonturen använder `category` som ytterfält i radområdet och `product` som inre radfält. Hämta `fruit`-objektet via den `PivotItemCollection` som returneras av `PivotField.GetPivotItems()`, till exempel `field.GetPivotItems().Get("fruit")`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa exempelets pivottabell med `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable`-instansen direkt.
2. Lägg till `category` i radområdet först och `product` därefter. Lägg till `amount` i dataområdet.
3. Hämta `PivotField`-instansen för `category` från pivottabellens samling av radfält med `pivotTable.GetRowFields().Get("category")`.
4. Anropa `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` för att endast komprimera `fruit`-objektet.
5. Anropa `pivotTable.CalculateData()` för att uppdatera den renderade layouten för pivottabellen.
6. Läs `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
Anropa `SetIsDetailHidden(false)` och `pivotTable.CalculateData()` igen för att expandera samma objekt senare.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har en delsumma med värdet `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma med värdet `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Endast `fruit` har komprimerats:
- De underordnade raderna för `fruit` är dolda och raden `fruit` visar `105`.
- `vegetable` förblir expanderat och visar `60`, där `carrot` visar `20` och `potato` visar `40`.
- `Grand Total` förblir `165`.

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

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.HideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.ShowAllDetails()` expanderar alla objekt som tidigare komprimerats i det fältet. Båda metoderna är parameterlösa.
Använd det yttre `category`-fältet så att detaljerna i det inre `product`-fältet under varje kategori påverkas. Anropa `pivotTable.CalculateData()` efter varje åtgärd för att uppdatera den renderade layouten.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma pivottabell som i exemplet, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField`-instansen för `category` från samlingen av radfält med `pivotTable.GetRowFields().Get("category")`.
3. Anropa `categoryField.HideAllDetails()` utan parametrar.
4. Anropa `pivotTable.CalculateData()`.
5. Bekräfta att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` finns kvar.
6. Anropa `categoryField.ShowAllDetails()` utan parametrar.
7. Anropa `pivotTable.CalculateData()` igen.
8. Bekräfta att hela konturen har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda konturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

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

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.GetShowDrill()` och `PivotTable.SetShowDrill(bool)` ger åtkomst till en `bool`-egenskap med standardvärdet `true`. Det motsvarar Excel-alternativet **Visa knappar för expandering och komprimering** i pivottabellens inställningar.
Anropa `SetShowDrill(false)` för att dölja knapparna `+` och `-` bredvid radetiketterna. Egenskapen lagras i pivottabellens definition som attributet `showDrill` och behålls när arbetsboken sparas och läses in igen.
`ShowDrill` styr endast knapparnas synlighet och ändrar inte vilka pivotobjekt som är expanderade eller komprimerade. Förväxla inte `ShowDrill` med `EnableDrilldown`, som nås via `PivotTable.GetEnableDrilldown()` och `PivotTable.SetEnableDrilldown(bool)` och som styr åtkomst till källraderna vid dubbelklick, inte visningen av kontrollerna för expandering och komprimering.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen sparas:
1. Skapa samma pivottabell som i exemplet, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Bekräfta att `GetShowDrill()` för den nya pivottabellen returnerar `true`.
3. Anropa `pivotTable.SetShowDrill(false)` utan att ändra `EnableDrilldown`.
4. Anropa `pivotTable.CalculateData()` för att uppdatera den renderade layouten för pivottabellen.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, granska den första pivottabellen på det första kalkylbladet och kontrollera att `GetShowDrill()` fortfarande returnerar `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt befintliga tillstånd, oavsett om de är expanderade eller komprimerade. Eftersom exemplet inte uttryckligen komprimerar några objekt förblir standardkonturen expanderad.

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

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/cpp/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/cpp/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabell](/cells/sv/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}