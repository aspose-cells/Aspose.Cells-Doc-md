---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo PivotTable in Aspose.Cells for JavaScript via C++ utilizzando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, JavaScript via C++, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /it/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo PivotTable in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for JavaScript via C++ 26.11 offre diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.move(int offset)` sposta un elemento verso l'alto o verso il basso di un numero relativo di posizioni.
- `PivotItem.position` ottiene o imposta la posizione basata su zero di un elemento all'interno del suo campo.
- `PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi nelle loro posizioni correnti.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` sposta un elemento all'interno del suo nodo genitore quando più campi sono nidificati nell'area di riga o colonna.
Gli elementi del campo sono accessibili tramite la collezione `pivotItems` del campo. Ad esempio, `productField.pivotItems.get("cherry")` restituisce l'elemento `cherry` del campo `product`.
Un ordine manuale viene rispettato finché il campo non è ordinato automaticamente. Modificando l'ordine degli elementi si aggiorna la collezione di elementi della PivotTable. Le righe della PivotTable renderizzate mostrano il nuovo ordine dopo la chiamata a `pivotTable.calculateData()`.

{{% alert color="primary" %}}
- `PivotItem.positionInSameParentNode` è obsoleto. Utilizzare `pivotTable.moveItem(PivotFieldType, string[], bool, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.move(int offset, bool isSameParent)` è obsoleto. Utilizzare l'attuale metodo a un argomento `PivotItem.move(int)` per tutti gli altri spostamenti e `pivotTable.moveItem(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.index` è obsoleto. Utilizzare `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` è obsoleto. Utilizzare `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità è più leggibile in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né l'ordine dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, come i territori di vendita o i mesi nell'ordine dell'anno fiscale.
- Solo un elemento è posizionato in modo errato, ad esempio un nuovo elemento che dovrebbe trovarsi in cima o in fondo, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area di riga e gli elementi del campo interno richiedono un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.move(int offset)` modifica la posizione di un elemento in relazione alla sua posizione corrente:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` lascia l'elemento nella sua posizione attuale.
- Se un offset spostasse l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel limite anziché generare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma completo autonomo che utilizza la libreria Aspose.Cells for JavaScript via C++, ricrea i dati di origine, crea la propria cartella di lavoro e PivotTable, e non dipende da altri esempi.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilizzare i seguenti passaggi per spostare gli elementi di un offset relativo:
1. Creare una cartella di lavoro e popolare le celle `A1:C6` con i dati di esempio comuni.
2. Creare una PivotTable direttamente assegnando il risultato di `ws.pivotTables.add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Utilizzare `addFieldToArea` per aggiungere `product` all'area di riga e `amount` all'area dati, quindi chiamare `pivotTable.calculateData()`.
4. Ottenere il campo `product` tramite `pivotTable.rowFields.get(0)`.
5. Spostare `cherry` in cima con `productField.pivotItems.get("cherry").move(-4)`.
6. Spostare `banana` verso il basso di due posizioni con `productField.pivotItems.get("banana").move(2)`.
7. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette di riga renderizzate dall'intervallo della PivotTable.
8. Stampare le etichette renderizzate e `productField.pivotItems.get("banana").position`.
9. Salvare la cartella di lavoro come `outputManualSortByMove.xlsx`.
L'ordine degli elementi renderizzato è `cherry apple carrot potato banana`. La posizione basata su zero di `banana` è `4`.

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

## **Impostare la posizione assoluta di un elemento**
`PivotItem.position` è una proprietà intera get/set basata su zero che rappresenta la posizione di un elemento tra tutti gli elementi del suo campo. Assegnare una posizione sposta l'elemento a quella posizione, e gli elementi tra la vecchia e la nuova posizione si spostano di un'unità.
Un valore inferiore a `0` è trattato come prima posizione. Un valore oltre l'ultima posizione valida è trattato come ultima posizione.
`PivotField.Items` e `PivotField.OriginalItems` non sono popolati dal binding WebAssembly JavaScript via C++. L'ordine corrente degli elementi è letto direttamente dalla collezione `pivotItems` del campo: iterare `pivotItems.count` elementi e prendere il `name` di ciascun `pivotItems.get(i)`. Per confrontare l'ordine corrente con l'ordine dei dati di origine, acquisire i nomi prima del primo spostamento manuale.
Utilizzare i seguenti passaggi per impostare le posizioni assolute degli elementi:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la PivotTable.
2. Utilizzare `addFieldToArea` per aggiungere `product` all'area di riga e `amount` all'area dati, quindi calcolare la PivotTable.
3. Ottenere il campo `product` e il suo elemento `cherry`.
4. Leggere e stampare la posizione iniziale di `cherry`, che è `4`.
5. Assegnare `cherry.position = 0`.
6. Assegnare `productField.pivotItems.get("apple").position = 4`.
7. Chiamare `pivotTable.calculateData()`.
8. Stampare l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampare la posizione finale di `cherry`.
10. Salvare la cartella di lavoro come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di `cherry` è `0`.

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

## **Scambiare due elementi**
`PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi in una chiamata. È l'unico overload di `SwapItem`.
Entrambi gli argomenti sono posizioni basate su zero nell'ordine corrente del campo. Non fanno riferimento agli indici nei dati di origine originali. Un indice al di fuori della collezione genera un semplice `Error`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Utilizzare i seguenti passaggi per scambiare gli elementi della PivotTable:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la PivotTable con `product` nell'area di riga e `amount` nell'area dati.
2. Calcolare la PivotTable e ottenere `productField.pivotItems` come `PivotItemCollection`.
3. Scambiare le posizioni `0` e `4`.
4. Scambiare le posizioni `1` e `3`.
5. Chiamare `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
6. Stampare le etichette renderizzate.
7. Salvare la cartella di lavoro come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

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

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area di riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.move` e `PivotItem.position` contano le posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Utilizzare `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è o `AsposeCells.PivotFieldType.Row` o `AsposeCells.PivotFieldType.Column`.
- `nodes` è il percorso delle didascalie degli elementi dall'elemento esterno fino all'elemento da spostare.
- Un percorso come `fruit`, `cherry` identifica `cherry` all'interno del nodo `fruit`.
- Un percorso contenente una sola didascalia indirizza un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel confine.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`pivotTable.moveItem` è l'unico overload di questo metodo.
Utilizzare i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Creare la cartella di lavoro e popolare i dati di esempio comuni in `A1:C6`.
2. Creare la PivotTable con `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. Utilizzare `addFieldToArea` per aggiungere `category` e poi `product` all'area di riga, e aggiungere `amount` all'area dati.
4. Chiamare `pivotTable.calculateData()`.
5. Spostare `cherry` nella prima posizione all'interno del nodo `fruit` con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Spostare `potato` su una posizione all'interno del nodo `vegetable` con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Spostare il nodo esterno `vegetable` in cima con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Chiamare `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
9. Stampare le etichette renderizzate.
10. Salvare la cartella di lavoro come `outputManualSortInNode.xlsx`.
11. Ricaricare i byte salvati con `new Workbook(outputData)` per ottenere la cartella di lavoro ricaricata.
12. Ottenere la PivotTable ricaricata con `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, chiamare `calculateData()`, leggere nuovamente le etichette e stamparle per dimostrare che l'ordine manuale sopravvive al salvataggio e al ricaricamento.
La sequenza di etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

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
Un ordine manuale si applica finché il campo non è ordinato automaticamente. Chiamare `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` o `PivotField.sortBy(AsposeCells.SortOrder.Descending)` sovrascrive l'ordine manuale. Chiamare `PivotField.sortBy(AsposeCells.SortOrder.Natural)` ripristina l'ordine manuale.
I campi colonna utilizzano le stesse chiamate `pivotTable.moveItem` dei campi riga. Ad esempio, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` sposta `Q2` prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/javascript-cpp/auto-sort-pivot-field/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/javascript-cpp/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}