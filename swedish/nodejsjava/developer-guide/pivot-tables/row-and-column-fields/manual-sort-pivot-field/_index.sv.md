---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Manuell sortering av PivotTable-fältobjekt i Aspose.Cells for Node.js via Java med relativa förflyttningar, absoluta positioner, objektbyten och förflyttningar inom föräldranod.
keywords: Aspose.Cells, Node.js via Java, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /sv/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekten i ett PivotTable-fält till någon position. Den anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for Node.js via Java 26.11 tillhandahåller flera aktuella API:er för att etablera en manuell objektsordning:
- `PivotItem.move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.getPosition` och `PivotItem.setPosition(int)` läser och skriver den nollbaserade positionsegenskapen för ett objekt i dess fält.
- `PivotItemCollection.swapItem(int index1, int index2)` byter två objekt på deras nuvarande positioner.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `getPivotItems()`-samling. Till exempel returnerar `productField.getPivotItems().get("cherry")` objektet **cherry** i fältet **product**.
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Ändring av objektsordningen uppdaterar PivotTable-objektssamlingen. De renderade PivotTable-raderna visar den nya ordningen efter att `pivotTable.calculateData()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och bör inte användas i ny kod:
- `PivotItem.getPositionInSameParentNode` är föråldrad. Använd `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.move(int offset, boolean isSameParent)` är föråldrad. Använd den nuvarande en-argument-varianten `PivotItem.move(int)` för alla andra flyttningar och `pivotTable.moveItem(...)` för flyttningar inom en föräldranod.
- `PivotItem.getIndex` är föråldrad. Använd `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` är föråldrad. Använd `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioriteringsfält läses bäst i en affärsordning såsom **Hög, Medel, Låg**, vilket varken är alfabetiskt eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, exempelvis försäljningsområden eller månader i räkenskapsår.
- Endast ett objekt är felplacerat, exempelvis ett nytt objekt som ska stå högst upp eller längst ner, och en enskild flyttning är mer effektiv än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.move(int offset)` ändrar ett objekts position relativt till dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet upp.
- Ett positivt förskjutningsvärde flyttar objektet ner.
- Ett förskjutningsvärde på `0` lämnar objektet på sin nuvarande plats.
- Om ett förskjutningsvärde skulle flytta objektet utanför första eller sista positionen stoppas objektet vid den gränsen istället för att ett undantag kastas.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som använder paketet `aspose.cells`, laddat med `require("aspose.cells")`, vilket exponerar Aspose.Cells-API-klasserna i paketroten, återskapar källdatan, skapar en egen arbetsbok och PivotTable, och är oberoende av andra exempel.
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
2. Skapa en PivotTable direkt genom att tilldela resultatet av `worksheet.getPivotTables().add("=A1:C6", 1, 4)` till en `PivotTable`-variabel.
3. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `pivotTable.calculateData()`.
4. Hämta `product`-fältet via `pivotTable.getRowFields().get(0)`.
5. Flytta `cherry` till toppen med `productField.getPivotItems().get("cherry").move(-4)`.
6. Flytta `banana` ner två positioner med `productField.getPivotItems().get("banana").move(2)`.
7. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna från PivotTable-intervallet.
8. Skriv ut de renderade etiketterna och `productField.getPivotItems().get("banana").getPosition()`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen är `cherry apple carrot potato banana`. Den nollbaserade positionen för `banana` är `4`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.getPosition` och `PivotItem.setPosition(int)` läser och skriver en nollbaserad positionsegenskap som representerar ett objekts position bland alla objekt i dess fält. Att ange en position flyttar objektet till den positionen, och objekten mellan den gamla och nya positionen förskjuts med ett steg.
Ett värde under `0` behandlas som första positionen. Ett värde som överstiger sista giltiga positionen behandlas som sista positionen.
`PivotField.getItems()` listar objektrubriker i deras aktuella ordning. `PivotField.getOriginalItems()` bevarar källdataordningen, vilket möjliggör jämförelse mellan den aktuella och den ursprungliga sekvensen.
Följ dessa steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa PivotTable.
2. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan PivotTable.
3. Hämta `product`-fältet och dess `cherry`-objekt.
4. Läs och skriv ut den initiala positionen för `cherry`, som är `4`.
5. Sätt `cherry` till första positionen med `cherry.setPosition(0)`.
6. Sätt `apple` till sista positionen med `productField.getPivotItems().get("apple").setPosition(4)`.
7. Anropa `pivotTable.calculateData()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källdataordningen.
9. Skriv ut den slutgiltiga positionen för `cherry`.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den aktuella objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källdataordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för `cherry` är `0`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **Byt plats på två objekt**
`PivotItemCollection.swapItem(int index1, int index2)` byter två objekt i ett anrop. Det är det enda överlagrade `SwapItem`.
Båda argumenten är nollbaserade positioner i fältets aktuella ordning. De refererar inte till index i den ursprungliga källdatan. Ett index utanför samlingen orsakar ett `java.lang.IndexOutOfBoundsException`. Om samma index anges två gånger förblir ordningen oförändrad.
Följ dessa steg för att byta plats på PivotTable-objekt:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa PivotTable med `product` i radområdet och `amount` i dataområdet.
2. Beräkna PivotTable och hämta `productField.getPivotItems()` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4`.
4. Byt plats på positionerna `1` och `3`.
5. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutgiltiga renderade ordningen är `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.move` och `PivotItem.getPosition` räknar positioner över alla objekt i fältet, oavsett föräldranod. Följaktligen kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `AsposeCells.PivotFieldType.ROW` eller `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till det objekt som skall flyttas.
- En sökväg som `fruit`, `cherry` identifierar `cherry` inom noden `fruit`.
- En sökväg som innehåller en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är första positionen, ett negativt värde är sista positionen, och ett värde bortom sista syskonet stoppar vid sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet upp.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition som ligger utanför första eller sista syskonet stoppar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet förblir ordningen oförändrad.
`pivotTable.moveItem` är den enda överlagringen av denna metod.
Följ dessa steg för att omordna objekt inom nästlade rad-fält-noder:
1. Skapa arbetsboken och fyll med de gemensamma exempeldata i `A1:C6`.
2. Skapa PivotTable med `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Använd `addFieldToArea` för att lägga till `category` och sedan `product` i radområdet, samt `amount` i dataområdet.
4. Anropa `pivotTable.calculateData()`.
5. Flytta `cherry` till första positionen i `fruit`-noden med `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Flytta `potato` upp en position i `vegetable`-noden med `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Flytta den yttre `vegetable`-noden till toppen med `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in den arbetsboken igen med `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa PivotTable, anropa `calculateData()`, läs etiketterna på nytt och skriv ut dem för att demonstrera att den manuella ordningen överlever sparande och inläsning.
Den renderade etikettsekvensen före och efter inläsning är `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Att anropa `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` eller `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` åsidosätter den manuella ordningen. Att anropa `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` återställer den manuella ordningen.
Kolumnfält använder samma `pivotTable.moveItem`-anrop som radfält. Till exempel flyttar `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` `Q2` före föregående objekt.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/nodejs-java/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-java/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}