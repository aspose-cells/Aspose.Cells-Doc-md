---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Manuell sortering av fältobjekt i en PivotTable i Aspose.Cells for .NET med hjälp av relativa förflyttningar, absoluta positioner, objektbyten och förflyttningar inom föräldranod.
keywords: Aspose.Cells, .NET, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /sv/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekt i ett pivotfält till valfri position. Den resulterande anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for .NET 26.11 tillhandahåller flera aktuella API:er för att fastställa en manuell objektordning:
- `PivotItem.Move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.Position` hämtar eller anger den nollbaserade positionen för ett objekt inom sitt fält.
- `PivotItemCollection.SwapItem(int index1, int index2)` byter två objekt på deras nuvarande positioner.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `PivotItems`-samling. Till exempel returnerar `productField.PivotItems["cherry"]` objektet `cherry` i fältet `product`.
En manuell ordning följs så länge fältet inte sorteras automatiskt. Ändring av objektordningen uppdaterar PivotTable-objektsamlingen. De renderade PivotTable-raderna visar den nya ordningen efter att `PivotTable.CalculateData()` anropas.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och får inte användas i ny kod:
- `PivotItem.PositionInSameParentNode` är föråldrad. Använd `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.Move(int offset, bool isSameParent)` är föråldrad. Använd den nuvarande varianten med ett enda argument `PivotItem.Move(int)` för alla andra förflyttningar och `PivotTable.MoveItem(...)` för förflyttningar inom en föräldranod.
- `PivotItem.Index` är föråldrad. Använd `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` är föråldrad. Använd `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioritetsfält läses bäst i en affärsmässig ordning såsom **Hög, Medel, Låg**, vilket varken är alfabetiskt eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, till exempel försäljningsregioner eller månader i räkenskapsår.
- Endast ett objekt är felplacerat, exempelvis ett nytt objekt som ska ligga högst upp eller längst ner, och det är mer effektivt att flytta just detta objekt än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.Move(int offset)` ändrar ett objekts position relativt till dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet uppåt.
- Ett positivt förskjutningsvärde flyttar objektet nedåt.
- Ett förskjutningsvärde på `0` lämnar objektet på sin nuvarande plats.
- Om ett förskjutningsvärde skulle föra objektet utanför första eller sista positionen stoppar objektet vid den gränsen istället för att kasta ett undantag.
Alla exempel använder följande källdata. Varje exempel är ett fristående fullständigt program som använder namnområdena `System`, `Aspose.Cells` och `Aspose.Cells.Pivot`, återskapar källdata, skapar en egen arbetsbok och PivotTable och är oberoende av andra exempel.
| Rad | Kolumn A | Kolumn B | Kolumn C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Följ dessa steg för att flytta objekt med en relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med de gemensamma exempeldata.
2. Skapa en PivotTable direkt genom att tilldela resultatet av `worksheet.PivotTables.Add("=A1:C6", 1, 4)` till en `PivotTable`-variabel.
3. Använd `AddFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `PivotTable.CalculateData()`.
4. Hämta `product`-fältet via `pivotTable.RowFields[0]`.
5. Flytta `cherry` till toppen med `productField.PivotItems["cherry"].Move(-4)`.
6. Flytta `banana` nedåt två positioner med `productField.PivotItems["banana"].Move(2)`.
7. Anropa `PivotTable.CalculateData()` igen och läs de renderade radetiketterna från PivotTable-intervallet.
8. Skriv ut de renderade etiketterna och `productField.PivotItems["banana"].Position`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen är `cherry apple carrot potato banana`. Den nollbaserade positionen för `banana` är `4`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.Position` är en nollbaserad get/set-egenskap som representerar ett objekts position bland alla objekt i dess fält. Att tilldela en position flyttar objektet till den positionen, och objekten mellan dess gamla och nya position skiftas med ett steg.
Ett värde under `0` behandlas som den första positionen. Ett värde bortom den sista giltiga positionen behandlas som den sista positionen.
`PivotField.Items` listar objektrubriker i deras nuvarande ordning. `PivotField.OriginalItems` bevarar källdataordningen, vilket möjliggör jämförelse mellan aktuell och ursprunglig sekvens.
Använd följande steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa PivotTable.
2. Använd `AddFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan PivotTable.
3. Hämta `product`-fältet och dess `cherry`-objekt.
4. Läs och skriv ut den initiala positionen för `cherry`, som är `4`.
5. Tilldela `cherry.Position = 0`.
6. Tilldela `productField.PivotItems["apple"].Position = 4`.
7. Anropa `PivotTable.CalculateData()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källdataordningen.
9. Skriv ut den slutgiltiga positionen för `cherry`.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den aktuella objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källdataordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för `cherry` är `0`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **Byt plats på två objekt**
`PivotItemCollection.SwapItem(int index1, int index2)` byter två objekt i ett anrop. Det är den enda överlagringen av `SwapItem`.
Båda argumenten är nollbaserade positioner i fältets aktuella ordning. De refererar inte till index i den ursprungliga källdata. Ett index utanför samlingen ger ett `ArgumentOutOfRangeException`. Att ange samma index två gånger lämnar ordningen oförändrad.
Använd följande steg för att byta PivotTable-objekt:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa PivotTable med `product` i radområdet och `amount` i dataområdet.
2. Beräkna PivotTable och hämta `productField.PivotItems` som en `PivotItemCollection`.
3. Byt positionerna `0` och `4`.
4. Byt positionerna `1` och `3`.
5. Anropa `PivotTable.CalculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutgiltiga renderade ordningen är `cherry potato carrot banana apple`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält föräldraobjektet som visas ovanför det. `PivotItem.Move` och `PivotItem.Position` räknar positioner över alla objekt i fältet, oavsett föräldranod. Därför kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `PivotFieldType.Row` eller `PivotFieldType.Column`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till objektet som ska flyttas.
- En sökväg som `fruit`, `cherry` identifierar `cherry` inom noden `fruit`.
- En sökväg med en enda objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde bortom sista syskonet stoppar vid sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet uppåt.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition bortom första eller sista syskonet stoppar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet förblir ordningen oförändrad.
`PivotTable.MoveItem` är den enda överlagringen av denna metod.
Använd följande steg för att omordna objekt inom nästlade radfältsnoder:
1. Skapa arbetsboken och fyll med de gemensamma exempeldata i `A1:C6`.
2. Skapa PivotTable med `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Använd `AddFieldToArea` för att lägga till `category` och sedan `product` i radområdet, samt `amount` i dataområdet.
4. Anropa `PivotTable.CalculateData()`.
5. Flytta `cherry` till den första positionen inom noden `fruit` med `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Flytta `potato` upp en position inom noden `vegetable` med `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Flytta hela den yttre `vegetable`-noden till toppen med `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Anropa `PivotTable.CalculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in arbetsboken igen med `new Workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa PivotTable, anropa `CalculateData()`, läs etiketterna igen och skriv ut dem för att demonstrera att den manuella ordningen överlever sparning och laddning.
Den renderade etikettsekvensen före och efter inläsning är `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Att anropa `PivotField.SortBy(SortOrder.Ascending)` eller `PivotField.SortBy(SortOrder.Descending)` åsidosätter den manuella ordningen. Att anropa `PivotField.SortBy(SortOrder.Natural)` återställer den manuella ordningen.
Kolumnfält använder samma `PivotTable.MoveItem`-anrop som radfält. Till exempel flyttar `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` `Q2` före föregående objekt.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/net/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/net/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}