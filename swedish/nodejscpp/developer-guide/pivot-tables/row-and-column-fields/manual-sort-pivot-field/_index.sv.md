---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Sortera manuellt fältobjekt i en PivotTable i Aspose.Cells for Node.js via C++ med relativa förflyttningar, absoluta positioner, objektbyten och förflyttningar i föräldranod.
keywords: Aspose.Cells, Node.js via C++, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /sv/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekten i ett PivotTable-fält till valfri position. Den resulterande anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for Node.js via C++ 26.11 tillhandahåller flera aktuella API:er för att fastställa en manuell objektordning:
- `PivotItem.move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.position` får eller anger den nollbaserade positionen för ett objekt inom dess fält.
- `PivotItemCollection.swapItem(int index1, int index2)` byter plats på två objekt på deras nuvarande positioner.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `getPivotItems()`-samling. Till exempel returnerar `productField.getPivotItems().get("cherry")` `cherry`-objektet i `product`-fältet.
En manuell ordning respekteras så länge fältet inte sorteras automatiskt. Att ändra objektordningen uppdaterar PivotTable-ens objektssamling. De renderade PivotTable-raderna visar den nya ordningen efter att `pivotTable.calculateData()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och får inte användas i ny kod:
- `PivotItem.positionInSameParentNode` är föråldrad. Använd `pivotTable.moveItem(PivotFieldType, string[], bool, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.move(int offset, bool isSameParent)` är föråldrad. Använd den aktuella ens-argument-varianten `PivotItem.move(int)` för alla andra förflyttningar och `pivotTable.moveItem(...)` för förflyttningar inom en föräldranod.
- `PivotItem.index` är föråldrad. Använd `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` är föråldrad. Använd `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioriteringsfält läses bäst i en affärsordning, till exempel **Hög, Medel, Låg**, som varken är alfabetisk eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, till exempel försäljningsområden eller månader i räkenskapsårens ordning.
- Endast ett objekt är felplacerat, till exempel ett nytt objekt som ska ligga överst eller sist, och att flytta det objektet är effektivare än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.move(int offset)` ändrar ett objekts position relativt dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet uppåt.
- Ett positivt förskjutningsvärde flyttar objektet nedåt.
- Ett förskjutningsvärde på `0` lämnar objektet på dess nuvarande position.
- Om ett förskjutningsvärde skulle flytta objektet förbi den första eller sista positionen, stannar objektet vid den gränsen i stället för att kasta ett undantag.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som återskapar källdatan, skapar sin egen arbetsbok och PivotTable och är inte beroende av något annat exempel.
| Rad | Kolumn A | Kolumn B | Kolumn C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Använd följande steg för att flytta objekt med en relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med den vanliga exempeldata.
2. Skapa en PivotTable direkt genom att tilldela resultatet av `worksheet.getPivotTables().add("=A1:C6", 1, 4)` till en variabel av typen `PivotTable`.
3. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `pivotTable.calculateData()`.
4. Hämta `product`-fältet via `pivotTable.getRowFields().get(0)`.
5. Flytta `cherry` till toppen med `productField.getPivotItems().get("cherry").move(-4)`.
6. Flytta `banana` ned två positioner med `productField.getPivotItems().get("banana").move(2)`.
7. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna från PivotTable-området.
8. Skriv ut de renderade etiketterna och `productField.getPivotItems().get("banana").position`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen är `cherry apple carrot potato banana`. Den nollbaserade positionen för `banana` är `4`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.position` är en nollbaserad, get/set heltalsegenskap som representerar ett objekts position bland alla objekt i dess fält. Att tilldela en position flyttar objektet till den positionen, och objekten mellan den gamla och den nya positionen förskjuts med ett.
Ett värde under `0` behandlas som den första positionen. Ett värde som ligger bortom den sista giltiga positionen behandlas som den sista positionen.
`PivotField.getItems()` listar objektrubriker i deras nuvarande ordning. `PivotField.getOriginalItems()` bevarar källdataordningen, vilket möjliggör jämförelse mellan den aktuella och den ursprungliga sekvensen.
Använd följande steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll den med den vanliga exempeldata, och skapa PivotTable.
2. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan PivotTable.
3. Hämta `product`-fältet och dess `cherry`-objekt.
4. Läs och skriv ut den initiala positionen för `cherry`, som är `4`.
5. Tilldela `cherry.setPosition(0)`.
6. Tilldela `productField.getPivotItems().get("apple").position = 4`.
7. Anropa `pivotTable.calculateData()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källordningen.
9. Skriv ut den slutgiltiga positionen för `cherry`.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den aktuella objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för `cherry` är `0`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Byt plats på två objekt**
`PivotItemCollection.swapItem(int index1, int index2)` byter plats på två objekt i ett anrop. Det är den enda överlagringen av `swapItem`.
Båda argumenten är nollbaserade positioner i fältets nuvarande ordning. De refererar inte till index i den ursprungliga källdatan. Ett index utanför samlingen orsakar ett vanligt `Error`. Att ange samma index två gånger lämnar ordningen oförändrad.
Använd följande steg för att byta plats på PivotTable-objekt:
1. Skapa arbetsboken, fyll den med den vanliga exempeldata, och skapa PivotTable med `product` i radområdet och `amount` i dataområdet.
2. Beräkna PivotTable och hämta `productField.getPivotItems()` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4` med `productField.getPivotItems().swapItem(0, 4)`.
4. Byt plats på positionerna `1` och `3` med `productField.getPivotItems().swapItem(1, 3)`.
5. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutgiltiga renderade ordningen är `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.move` och `PivotItem.position` räknar positioner över alla objekt i fältet, oavsett föräldranod. Därför kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `AsposeCells.PivotFieldType.Row` eller `AsposeCells.PivotFieldType.Column`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till objektet som ska flyttas.
- En sökväg som `fruit`, `cherry` identifierar `cherry` inom `fruit`-noden.
- En sökväg som innehåller en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde bortom den sista syskonen stannar vid den sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet uppåt.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition bortom den första eller sista syskonen stannar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet, förblir ordningen oförändrad.
`pivotTable.moveItem` är den enda överlagringen av denna metod.
Använd följande steg för att omordna objekt inom nästlade rad-fältsnoder:
1. Skapa arbetsboken och fyll den med vanliga exempeldata i `A1:C6`.
2. Skapa PivotTable med `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Använd `addFieldToArea` för att lägga till `category` och sedan `product` i radområdet, och lägg till `amount` i dataområdet.
4. Anropa `pivotTable.calculateData()`.
5. Flytta `cherry` till den första positionen inom `fruit`-noden med `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Flytta `potato` upp en position inom `vegetable`-noden med `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Flytta den yttre `vegetable`-noden till toppen med `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in arbetsboken på nytt med `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa PivotTable, anropa `calculateData()`, läs etiketterna igen och skriv ut dem för att visa att den manuella ordningen överlever sparning och omläsning.
Den renderade etikettsekvensen före och efter omläsning är `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Att anropa `PivotField.sortBy(SortOrder.Ascending)` eller `PivotField.sortBy(SortOrder.Descending)` åsidosätter den manuella ordningen. Att anropa `PivotField.sortBy(SortOrder.Natural)` återställer den manuella ordningen.
Kolumnfält använder samma `pivotTable.moveItem`-anrop som radfält. Till exempel flyttar `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` `Q2` före föregående objekt.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/nodejs-cpp/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-cpp/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}