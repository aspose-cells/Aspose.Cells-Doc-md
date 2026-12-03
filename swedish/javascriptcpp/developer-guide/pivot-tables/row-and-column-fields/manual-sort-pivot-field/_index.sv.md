---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Sortera manuellt fältobjekt i en PivotTable i Aspose.Cells for JavaScript via C++ med relativa förflyttningar, absoluta positioner, objektbyten och förflyttningar inom föräldranod.
keywords: Aspose.Cells, JavaScript via C++, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /sv/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekten i ett PivotTable-fält till valfri position. Den resulterande anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for JavaScript via C++ 26.11 tillhandahåller flera aktuella API:er för att fastställa en manuell objektordning:
- `PivotItem.move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.position` hämtar eller anger den nollbaserade positionen för ett objekt inom dess fält.
- `PivotItemCollection.swapItem(int index1, int index2)` byter plats på två objekt i deras nuvarande positioner.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `pivotItems`-samling. Till exempel returnerar `productField.pivotItems.get("cherry")` `cherry`-objektet för `product`-fältet.
En manuell ordning respekteras så länge fältet inte sorteras automatiskt. Att ändra objektordningen uppdaterar PivotTable-objektssamlingen. De renderade PivotTable-raderna visar den nya ordningen efter att `pivotTable.calculateData()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och får inte användas i ny kod:
- `PivotItem.positionInSameParentNode` är föråldrad. Använd `pivotTable.moveItem(PivotFieldType, string[], bool, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.move(int offset, bool isSameParent)` är föråldrad. Använd den aktuella en-argument-varianten `PivotItem.move(int)` för alla andra förflyttningar och `pivotTable.moveItem(...)` för förflyttningar inom en föräldranod.
- `PivotItem.index` är föråldrad. Använd `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` är föråldrad. Använd `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioritetsfält läses bäst i en affärsordning såsom **Hög, Medel, Låg**, vilket varken är alfabetiskt eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, t.ex. försäljningsregioner eller månader i räkenskapsårens ordning.
- Endast ett objekt är felplacerat, exempelvis ett nytt objekt som ska vara högst upp eller längst ner, och att flytta objektet är mer effektivt än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.move(int offset)` ändrar ett objekts position relativt till dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet upp.
- Ett positivt förskjutningsvärde flyttar objektet ner.
- Ett förskjutningsvärde på `0` lämnar objektet på sin nuvarande position.
- Om ett förskjutningsvärde skulle flytta objektet förbi den första eller sista positionen, stannar objektet vid den gränsen istället för att kasta ett undantag.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som använder Aspose.Cells for JavaScript via C++-biblioteket, återskapar källdatan, skapar sin egen arbetsbok och PivotTable, och är inte beroende av något annat exempel.
| Rad | Kolumn A | Kolumn B | Kolumn C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Följ dessa steg för att flytta objekt med en relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med den vanliga exempeldata.
2. Skapa en PivotTable direkt genom att tilldela resultatet av `ws.pivotTables.add("=A1:C6", 1, 4)` till en `PivotTable`-variabel.
3. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `pivotTable.calculateData()`.
4. Hämta `product`-fältet via `pivotTable.rowFields.get(0)`.
5. Flytta `cherry` till toppen med `productField.pivotItems.get("cherry").move(-4)`.
6. Flytta `banana` ner två positioner med `productField.pivotItems.get("banana").move(2)`.
7. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna från PivotTable-området.
8. Skriv ut de renderade etiketterna och `productField.pivotItems.get("banana").position`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen är `cherry apple carrot potato banana`. Den nollbaserade positionen för `banana` är `4`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Move Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Move Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using move - a negative offset moves the item up
                const productField = pivotTable.rowFields.get(0);
                productField.pivotItems.get("cherry").move(-4);
                productField.pivotItems.get("banana").move(2);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                const bananaPos = productField.pivotItems.get("banana").position;
                console.log(trimmedLabels); // This prints: cherry apple carrot potato banana
                console.log(bananaPos); // This prints: 4
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                    <p>Banana position: ${bananaPos}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByMove.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.position` är en nollbaserad, get/set-egenskap av typen heltal som representerar ett objekts position bland alla objekt i dess fält. Att tilldela en position flyttar objektet till den positionen, och objekten mellan den gamla och den nya positionen förflyttas med ett.
Ett värde under `0` behandlas som den första positionen. Ett värde som ligger bortom den sista giltiga positionen behandlas som den sista positionen.
`PivotField.Items` och `PivotField.OriginalItems` fylls inte i av JavaScript via C++ WebAssembly-bindningen. Den aktuella objektordningen läses direkt från fältets `pivotItems`-samling: iterera `pivotItems.count` objekt och hämta `name` för varje `pivotItems.get(i)`. För att jämföra den aktuella ordningen med källdataordningen, samla namnen innan den första manuella förflyttningen.
Följ dessa steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll den med den vanliga exempeldata och skapa PivotTable.
2. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan PivotTable.
3. Hämta `product`-fältet och dess `cherry`-objekt.
4. Läs och skriv ut den initiala positionen för `cherry`, som är `4`.
5. Tilldela `cherry.position = 0`.
6. Tilldela `productField.pivotItems.get("apple").position = 4`.
7. Anropa `pivotTable.calculateData()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källdataordningen.
9. Skriv ut den slutgiltiga positionen för `cherry`.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den aktuella objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källdataordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för `cherry` är `0`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Position Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Position Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const productField = pivotTable.rowFields.get(0);
                // The item captions in their current order - the collection itself
                // is reordered by a manual sort
                const order = () => {
                    const names = [];
                    for (let i = 0; i < productField.pivotItems.count; i++) {
                        names.push(productField.pivotItems.get(i).name);
                    }
                    return names.join(" ");
                };
                const originalOrder = order();
                const cherry = productField.pivotItems.get("cherry");
                console.log(cherry.position); // This prints: 4
                // Manual reordering by setting the positions
                cherry.position = 0;
                productField.pivotItems.get("apple").position = 4;
                pivotTable.calculateData();
                const newOrder = order();
                console.log(newOrder); // This prints: cherry banana carrot potato apple
                console.log(originalOrder); // This prints: apple banana carrot potato cherry
                console.log(cherry.position); // This prints: 0
                document.getElementById('result').innerHTML = `
                    <p>Current item order: ${newOrder}</p>
                    <p>Original source order: ${originalOrder}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByPosition.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Byt plats på två objekt**
`PivotItemCollection.swapItem(int index1, int index2)` byter plats på två objekt i ett anrop. Det är den enda överlagringen av `SwapItem`.
Båda argumenten är nollbaserade positioner i fältets aktuella ordning. De hänvisar inte till index i den ursprungliga källdatan. Ett index utanför samlingen orsakar ett enkelt `Error`. Att ange samma index två gånger lämnar ordningen oförändrad.
Följ dessa steg för att byta plats på PivotTable-objekt:
1. Skapa arbetsboken, fyll den med den vanliga exempeldata och skapa PivotTable med `product` i radområdet och `amount` i dataområdet.
2. Beräkna PivotTable och hämta `productField.pivotItems` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4`.
4. Byt plats på positionerna `1` och `3`.
5. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutgiltiga renderade ordningen är `cherry potato carrot banana apple`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Swap Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Swap Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using swapItem - the arguments are positions in the
                // current order of the field
                const productField = pivotTable.rowFields.get(0);
                const items = productField.pivotItems;
                items.swapItem(0, 4);
                items.swapItem(1, 3);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                console.log(trimmedLabels); // This prints: cherry potato carrot banana apple
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortBySwap.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.move` och `PivotItem.position` räknar positioner över alla objekt i fältet, oavsett föräldranod. Följaktligen kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `AsposeCells.PivotFieldType.Row` eller `AsposeCells.PivotFieldType.Column`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till objektet som ska flyttas.
- En väg som `fruit`, `cherry` identifierar `cherry` inom `fruit`-noden.
- En väg som innehåller en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde bortom den sista syskonen stannar vid den sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet upp.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition bortom den första eller sista syskonen stannar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet förblir ordningen oförändrad.
`pivotTable.moveItem` är den enda överlagringen av denna metod.
Följ dessa steg för att omordna objekt inom nästlade rad-fält-noder:
1. Skapa arbetsboken och fyll den med den vanliga exempeldata i `A1:C6`.
2. Skapa PivotTable med `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. Använd `addFieldToArea` för att lägga till `category` och sedan `product` i radområdet, samt lägga till `amount` i dataområdet.
4. Anropa `pivotTable.calculateData()`.
5. Flytta `cherry` till den första positionen i `fruit`-noden med `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Flytta `potato` upp en position i `vegetable`-noden med `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Flytta den yttre `vegetable`-noden till toppen med `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Anropa `pivotTable.calculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs om de sparade bytena med `new Workbook(outputData)` för att få den återladdade arbetsboken.
12. Hämta den återladdade PivotTable med `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, anropa `calculateData()`, läs etiketterna igen och skriv ut dem för att demonstrera att den manuella ordningen överlever sparande och omladdning.
Den renderade etikettsekvensen före och efter omladdning är `vegetable potato carrot fruit cherry apple banana`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort In Node Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort In Node Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table - the product field is nested under the
                // category field
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual item moves within the row field hierarchy
                pivotTable.moveItem(PivotFieldType.Row, ["fruit", "cherry"], true, 0);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable", "potato"], false, -1);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable"], true, 0);
                pivotTable.calculateData();
                // Read the rendered row labels
                const t = pivotTable.tableRange1;
                let labels = "";
                for (let row = t.startRow + 1; row < t.endRow; row++) {
                    labels += cells.get(row, t.startColumn).stringValue + " ";
                }
                console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${labels.trim()}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortInNode.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
                // Reload the saved data and verify that the ordering persisted
                const reloadedWorkbook = new Workbook(outputData);
                const reloadedPivot = reloadedWorkbook.worksheets.get(0).pivotTables.get(0);
                reloadedPivot.calculateData();
                const rt = reloadedPivot.tableRange1;
                let reloadedLabels = "";
                for (let row = rt.startRow + 1; row < rt.endRow; row++) {
                    reloadedLabels += reloadedWorkbook.worksheets.get(0).cells.get(row, rt.startColumn).stringValue + " ";
                }
                console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML += `
                    <p>Labels after reload: ${reloadedLabels.trim()}</p>
                `;
            });
        </script>
    </body>
</html>
```

{{% alert color="primary" %}}
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Att anropa `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` eller `PivotField.sortBy(AsposeCells.SortOrder.Descending)` åsidosätter den manuella ordningen. Att anropa `PivotField.sortBy(AsposeCells.SortOrder.Natural)` återställer den manuella ordningen.
Kolumnfält använder samma `pivotTable.moveItem`-anrop som radfält. Till exempel flyttar `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` `Q2` före det föregående objektet.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/javascript-cpp/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/javascript-cpp/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}