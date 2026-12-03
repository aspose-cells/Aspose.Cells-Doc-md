---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Sortera manuellt PivotTable-fältobjekt i Aspose.Cells for C++ med relativa förflyttningar, absoluta positioner, objektbyten och förflyttningar inom föräldranod.
keywords: Aspose.Cells, C++, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /sv/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekten i ett PivotTable-fält till valfri position. Den resulterande anpassade ordningen kan skilja sig både från källdataordningen och från en alfabetisk ordning.
Aspose.Cells for C++ 26.11 tillhandahåller flera aktuella API:er för att skapa en manuell objektordning:
- `PivotItem.Move(int32_t offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.GetPosition()` och `PivotItem.SetPosition(int32_t)` läser och skriver den nollbaserade positionen för ett objekt inom dess fält.
- `PivotItemCollection.SwapItem(int index1, int index2)` byter plats på två objekt i deras nuvarande positioner.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `PivotItems`-samling. Till exempel returnerar `productField.GetPivotItems().Get(u"cherry")` objektet `cherry` från `product`-fältet.
En manuell ordning respekteras så länge fältet inte sorteras automatiskt. Att förändra objektordningen uppdaterar PivotTable:s objektkollektion. De renderade PivotTable-raderna visar den nya ordningen efter att `PivotTable.CalculateData()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och får inte användas i ny kod:
- `PivotItem.GetPositionInSameParentNode()` är föråldrad. Använd `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.Move(int32_t offset, bool isSameParent)` är föråldrad. Använd den nuvarande enda argumentet `PivotItem.Move(int32_t)` för alla andra förflyttningar och `PivotTable.MoveItem(...)` för förflyttningar inom en föräldranod.
- `PivotItem.GetIndex()` är föråldrad. Använd `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` är föråldrad. Använd `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioritetsfält läses bäst i en affärsmässig ordning som **Hög, Medel, Låg**, vilket varken är alfabetisk eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, exempelvis försäljningsområden eller månader i räkenskapsårsordning.
- Endast ett objekt är felplacerat, till exempel ett nytt objekt som ska placeras högst upp eller längst ner, och att flytta det objektet är mer effektivt än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.Move(int32_t offset)` ändrar ett objekts position relativt till dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet upp.
- Ett positivt förskjutningsvärde flyttar objektet ner.
- Ett förskjutningsvärde på `0` lämnar objektet i sin nuvarande position.
- Om ett förskjutningsvärde skulle flytta objektet utanför den första eller sista positionen, stoppar objektet vid den gränsen istället för att kasta ett undantag.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som inkluderar `Aspose.Cells.h` och använder det enkla `Aspose::Cells`-namnutrymmet, återskapar källdatan, skapar sin egen arbetsbok och PivotTable, och är oberoende av andra exempel.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Använd följande steg för att flytta objekt med relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med de vanliga exempeldatan.
2. Skapa en PivotTable direkt genom att tilldela resultatet av `worksheet.PivotTables.Add("=A1:C6", 1, 4)` till en `PivotTable`-variabel.
3. Använd `AddFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `PivotTable.CalculateData()`.
4. Hämta `product`-fältet via `pivotTable.GetRowFields().Get(0)`.
5. Flytta `cherry` till toppen med `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Flytta `banana` ner två positioner med `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Anropa `PivotTable.CalculateData()` igen och läs de renderade radetiketterna från PivotTable-intervallet.
8. Skriv ut de renderade etiketterna och `productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen är `cherry apple carrot potato banana`. Den nollbaserade positionen för `banana` är `4`.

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

## **Ange den absoluta positionen för ett objekt**
`PivotItem.GetPosition()` och `PivotItem.SetPosition(int32_t)` läser och skriver ett objekts nollbaserade position bland alla objekt i dess fält. Att ange en position flyttar objektet till den positionen, och objekten mellan dess gamla och nya position förskjuts med ett.
Ett värde under `0` behandlas som den första positionen. Ett värde bortom den sista giltiga positionen behandlas som den sista positionen.
`PivotField.Items` listar objektrubriker i deras nuvarande ordning. `PivotField.OriginalItems` bevarar källdataordningen, vilket möjliggör jämförelse mellan aktuell och ursprunglig sekvens.
Använd följande steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll med de vanliga exempeldatan och skapa PivotTable.
2. Använd `AddFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan PivotTable.
3. Hämta `product`-fältet och dess `cherry`-objekt.
4. Läs och skriv ut den initiala positionen för `cherry`, som är `4`.
5. Flytta `cherry` till den första positionen med `cherry.SetPosition(0)`.
6. Flytta `apple` till den sista positionen med `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Anropa `PivotTable.CalculateData()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källdataordningen.
9. Skriv ut den slutgiltiga positionen för `cherry`.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den aktuella objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källdataordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för `cherry` är `0`.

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

## **Byt plats på två objekt**
`PivotItemCollection.SwapItem(int index1, int index2)` byter plats på två objekt i ett anrop. Det är det enda överlagrade `SwapItem`.
Båda argumenten är nollbaserade positioner i fältets nuvarande ordning. De refererar inte till index i den ursprungliga källdata. Ett index utanför samlingen orsakar ett Aspose-undantag som inte är härlett från `std::exception`. Att ange samma index två gånger lämnar ordningen oförändrad.
Använd följande steg för att byta plats på PivotTable-objekt:
1. Skapa arbetsboken, fyll med de vanliga exempeldatan och skapa PivotTable med `product` i radområdet och `amount` i dataområdet.
2. Beräkna PivotTable och hämta `productField.GetPivotItems()` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4`.
4. Byt plats på positionerna `1` och `3`.
5. Anropa `PivotTable.CalculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutliga renderade ordningen är `cherry potato carrot banana apple`.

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

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.Move(int32_t)` och `PivotItem.GetPosition()` räknar positioner över alla objekt i fältet, oavsett föräldranod. Följaktligen kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `PivotFieldType::Row` eller `PivotFieldType::Column`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till objektet som flyttas.
- En sökväg såsom `fruit`, `cherry` identifierar `cherry` inom `fruit`-noden.
- En sökväg med en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde bortom sista syskonet stoppar vid den sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet upp.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition bortom första eller sista syskonet stoppar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet förblir ordningen oförändrad.
`PivotTable.MoveItem` är det enda överlagrade av denna metod.
Använd följande steg för att ordna objekt inom nästlade rad-fältnoder:
1. Skapa arbetsboken och fyll med de vanliga exempeldatan i `A1:C6`.
2. Skapa PivotTable med `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Använd `AddFieldToArea` för att lägga till `category` och sedan `product` i radområdet, samt `amount` i dataområdet.
4. Anropa `PivotTable.CalculateData()`.
5. Flytta `cherry` till den första positionen i `fruit`-noden med `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Flytta `potato` upp en position i `vegetable`-noden med `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Flytta den yttre `vegetable`-noden själv till toppen med `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Anropa `PivotTable.CalculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in arbetsboken igen med `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa PivotTable, anropa `CalculateData()`, läs etiketterna igen och skriv ut dem för att visa att den manuella ordningen överlever sparning och inläsning.
Den renderade etikettsekvensen före och efter inläsning är `vegetable potato carrot fruit cherry apple banana`.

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
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Anrop av `PivotField.SortBy(SortOrder::Ascending)` eller `PivotField.SortBy(SortOrder::Descending)` åsidosätter den manuella ordningen. Anrop av `PivotField.SortBy(SortOrder::Natural)` återställer den manuella ordningen.
Kolumnfält använder samma `PivotTable.MoveItem`-anrop som radfält. Till exempel flyttar `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` `Q2` före objektet som föregår det.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/cpp/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/cpp/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}