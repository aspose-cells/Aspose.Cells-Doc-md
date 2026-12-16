---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig att ändra layouten för kapslade radfält i pivottabeller med Aspose.Cells for C++ med hjälp av konturform, kompakt form, tabellform och konfigurerbara delsummor för pivottabeller.
keywords: Aspose.Cells, C++, pivottabell, pivotfält, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller flera fält placeras i en pivottabells radområde, till exempel `region` ovanför `quarter`, placeras objekten i det inre fältet under objekten i det yttre fältet. Standardvärdena och de renderade resultaten som visas på den här sidan har kontrollerats med Aspose.Cells for C++ 26.11.
Aspose.Cells styr hur fälten nestas med hjälp av tre läsbara och skrivbara `bool`-inställningar för det yttre `PivotField`. De här inställningarna motsvarar följande alternativ under fliken **Layout och utskrift** i Excels dialogruta för fältinställningar:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Visa objektetiketter i konturform**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Visa delsummor överst i gruppen**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - Läsmetoden returnerar det aktuella `bool`-värdet.
  - Standardvärdet är `true` i en ny pivottabell.
  - Att anropa `SetShowInOutlineForm(false)` stänger av konturlayouten och resulterar i tabelllayout.
  - I tabelllayouten delar det första kapslade objektet sin rad med den yttre etiketten. Den yttre etiketten upprepas inte på de efterföljande detaljraderna, och varje grupp avslutas med en separat delsummarad, till exempel `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - Läsmetoden returnerar det aktuella `bool`-värdet.
  - Standardvärdet är `true` i en ny pivottabell.
  - När `GetShowInCompactForm()` returnerar `true` visas etiketter från det kapslade fältet i samma kolumn som etiketterna i det yttre fältet.
  - Att anropa `SetShowInCompactForm(false)` ger det kapslade fältet en egen kolumn och resulterar i en konturform som inte är kompakt.
  - Kompakt form är en delform av konturlayouten. Därför påverkar `GetShowInCompactForm()` endast renderingen så länge `GetShowInOutlineForm()` returnerar `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - Läsmetoden returnerar det aktuella `bool`-värdet.
  - Standardvärdet är `true` i en ny pivottabell.
  - När `GetShowSubtotalAtTop()` returnerar `true` visas delsumman för ett yttre objekt på objektets egen rad, överst i gruppen.
  - Att anropa `SetShowSubtotalAtTop(false)` placerar delsumman efter gruppens detaljrader i en separat rad med objektnamnet följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre inställningarna samverkar. `GetShowInCompactForm()` påverkar endast renderingen så länge `GetShowInOutlineForm()` returnerar `true`, och tabelllayouten som skapas av `SetShowInOutlineForm(false)` visar rader med delsummor under sina grupper oavsett vilket värde `GetShowSubtotalAtTop()` returnerar.
{{% /alert %}}

Använd de här inställningarna på det yttre radfältet, alltså det fält i vilket det kapslade fältet finns. Efter att du har ändrat en inställning anropar du `PivotTable.CalculateData()` så att det renderade pivottabellintervallet visar den nya layouten. Inställningsvärdena lagras i definitionen av pivottabellen och bevaras när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande parameterlösa genvägar för hela pivottabellen:
- `PivotTable.ShowInCompactForm()` anropar `SetShowInOutlineForm(true)` och `SetShowInCompactForm(true)` för varje radfält.
- `PivotTable.ShowInOutlineForm()` anropar `SetShowInOutlineForm(true)` och `SetShowInCompactForm(false)` för varje radfält.
- `PivotTable.ShowInTabularForm()` anropar båda inställningsmetoderna med `false` för varje radfält.
`ShowInTabularForm()` är en metod i klassen `PivotTable`. För ett enskilt fält anropar du `SetShowInOutlineForm(false)` på fältet för att använda tabelllayouten.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera kapslade radfält blir bred i konturform eftersom varje fält upptar en kolumn. Kompakt form håller radetiketterna i en kolumn och sparar horisontellt utrymme.
- **Skapa en tabellformad lista:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och det första kapslade objektet bredvid varandra, fortsätter med de återstående detaljraderna och avslutas med en separat delsummarad. Detta resultat fås när konturlayouten stängs av.
- **Skapa bokföringsliknande rapporter:** En bokföringsrapport kan behöva att varje delsumma följer gruppens detaljrader. Att anropa `SetShowSubtotalAtTop(false)` flyttar varje delsumma till gruppens slut.

## **Visa kapslade etiketter i en separat kolumn**
`PivotField.GetShowInCompactForm()` styr om etiketterna för det kapslade fältet visas i samma kolumn som etiketterna för det yttre fältet. En pivottabell som skapas med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `CalculateData()`.
3. Läs av den kompakta standardlayouten från de renderade cellerna.
4. Anropa `SetShowInCompactForm(false)` på `pivotTable.GetRowFields().Get(0)` och anropa sedan `CalculateData()` igen.
5. Läs av konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Innan ändringen ser layouten ut så här:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Etiketten för `quarter` visas i kolumn E tillsammans med etiketterna för `region`, medan värdena upptar kolumn F.
- Det renderade pivottabellområdet upptar `E2:F12`.
Efter att `SetShowInCompactForm(false)` har anropats flyttas de kapslade etiketterna till en egen kolumn, samtidigt som konturlayouten fortfarande är aktiverad. Layouten ser då ut så här:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De kapslade etiketterna upptar nu kolumn F, och värdena upptar kolumn G.
- Det renderade pivottabellområdet utökas till `E2:G12`.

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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Stäng av konturlayouten**
`PivotField.GetShowInOutlineForm()` styr om fältet använder konturlayouten. Att anropa `SetShowInOutlineForm(false)` stänger av den layouten och resulterar i en tabellformad layout:
- Det första kapslade objektet delar en rad med den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens följande detaljrader.
- Varje grupp avslutas med en separat delsummarad.
- `GetShowInCompactForm()` har ingen effekt när `GetShowInOutlineForm()` returnerar `false`, så exemplet lämnar värdet på dess standardvärde.
1. Skapa samma exempelpivottabell från början.
2. Anropa `SetShowInOutlineForm(false)` på `pivotTable.GetRowFields().Get(0)` och anropa `CalculateData()`.
3. Läs av tabelllayouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Gruppen `West` upptar raderna 3–5:
- `E3` är `West`, `F3` är `Q1` och `G3` är `40`.
- `F4` är `Q2` och `G4` är `20`. Regionetiketten saknas på rad 4.
- `E5` är `West Total` och `G5` är `60`.
Gruppen `East` upptar raderna 6–8:
- `E6` är `East`, `F6` är `Q1` och `G6` är `10`.
- `F7` är `Q2` och `G7` är `60`.
- `E8` är `East Total` och `G8` är `70`.
Gruppen `North` upptar raderna 9–11:
- `E9` är `North`, `F9` är `Q1` och `G9` är `30`.
- `F10` är `Q2` och `G10` är `50`.
- `E11` är `North Total` och `G11` är `80`.
`E12` är `Grand Total` och `G12` är `210`. Separata rader med delsummor visas under sina grupper i den här layouten oavsett vilket värde `GetShowSubtotalAtTop()` returnerar.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Visa delsummorna under detaljraderna**
`PivotField.GetShowSubtotalAtTop()` styr placeringen av delsumman för ett yttre objekt. I den kompakta standardlayouten returnerar `GetShowSubtotalAtTop()` `true`, och delsumman för en region visas på regionens egen rad, överst i gruppen. När `SetShowSubtotalAtTop(false)` anropas behåller regionraden sin etikett men saknar värde, detaljraderna följer efter och en separat rad som `West Total` avslutar gruppen.
1. Skapa exempelpivottabellen från början och anropa `CalculateData()`.
2. Skriv ut `regionField.GetShowSubtotalAtTop()` och läs av `F3` för att visa standardlayouten med delsumman överst.
3. Anropa `regionField.SetShowSubtotalAtTop(false)` och anropa `CalculateData()` igen.
4. Läs av den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken igen, hämta `pivotTable.GetRowFields().Get(0)` på nytt och anropa `GetShowSubtotalAtTop()` för att visa att inställningen lagras i pivottabellen.
Innan ändringen upptar pivottabellområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivottabellområdet `E2:F15`:
- `E3` är fortfarande `West`, men `F3` är tom.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `West Total` och `F6` är `60`.
- Gruppen `East` upptar raderna 7–10 och avslutas med `East Total` och `70` på rad 10.
- Gruppen `North` upptar raderna 11–14 och avslutas med `North Total` och `80` på rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
De separata raderna med delsummor placeras längst ned i respektive grupp. Pivottabellområdet utökas med tre rader eftersom var och en av de tre regionala grupperna får en separat delsummarad.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/cpp/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/cpp/manual-sort-pivot-field/)
- [Expandera och komprimera pivotfältsobjekt](/cells/sv/cpp/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av pivotfältsobjekt](/cells/sv/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}