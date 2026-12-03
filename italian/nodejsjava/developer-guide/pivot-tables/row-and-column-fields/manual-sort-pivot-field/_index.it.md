---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo di una PivotTable in Aspose.Cells for Node.js via Java usando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, Node.js via Java, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /it/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo di una PivotTable in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for Node.js via Java 26.11 fornisce diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.move(int offset)` sposta un elemento verso l'alto o verso il basso di un numero relativo di posizioni.
- `PivotItem.getPosition` e `PivotItem.setPosition(int)` leggono e impostano la posizione basata su zero di un elemento all'interno del suo campo.
- `PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi nelle loro posizioni correnti.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` sposta un elemento all'interno del nodo genitore quando più campi sono nidificati nell'area riga o colonna.
Gli elementi del campo sono accessibili tramite la collezione `getPivotItems()` del campo. Ad esempio, `productField.getPivotItems().get("cherry")` restituisce l'elemento `cherry` del campo `product`.
Un ordine manuale viene rispettato finché il campo non è ordinato automaticamente. La modifica dell'ordine degli elementi aggiorna la collezione di elementi della PivotTable. Le righe della PivotTable renderizzate mostrano il nuovo ordine dopo la chiamata a `pivotTable.calculateData()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere usati in nuovo codice:
- `PivotItem.getPositionInSameParentNode` è obsoleto. Usa `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.move(int offset, boolean isSameParent)` è obsoleto. Usa la versione a un argomento `PivotItem.move(int)` per tutti gli altri spostamenti e `pivotTable.moveItem(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.getIndex` è obsoleto. Usa `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` è obsoleto. Usa `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità è più leggibile in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né quello dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, ad esempio i territori di vendita o i mesi in ordine di esercizio fiscale.
- Solo un elemento è fuori posto, come un nuovo elemento che dovrebbe trovarsi in cima o in fondo, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area riga e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.move(int offset)` cambia la posizione di un elemento rispetto alla sua posizione corrente:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` mantiene l'elemento nella posizione corrente.
- Se un offset spostasse l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma al limite invece di generare un'eccezione.
Tutti gli esempi utilizzano i dati di origine seguenti. Ogni esempio è un programma autonomo completo che usa il pacchetto `aspose.cells`, caricato con `require("aspose.cells")`, il quale espone le classi API di Aspose.Cells alla radice del pacchetto, ricrea i dati di origine, crea la propria cartella di lavoro e PivotTable, e non dipende da un altro esempio.
| Riga | Colonna A | Colonna B | Colonna C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilizza i seguenti passaggi per spostare gli elementi di un offset relativo:
1. Crea una cartella di lavoro e popola le celle `A1:C6` con i dati di esempio comuni.
2. Crea una PivotTable assegnando direttamente il risultato di `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Usa `addFieldToArea` per aggiungere `product` all'area riga e `amount` all'area dati, quindi chiama `pivotTable.calculateData()`.
4. Ottieni il campo `product` tramite `pivotTable.getRowFields().get(0)`.
5. Sposta `cherry` in cima con `productField.getPivotItems().get("cherry").move(-4)`.
6. Sposta `banana` verso il basso di due posizioni con `productField.getPivotItems().get("banana").move(2)`.
7. Chiama nuovamente `pivotTable.calculateData()` e leggi le etichette di riga renderizzate dall'intervallo della PivotTable.
8. Stampa le etichette renderizzate e `productField.getPivotItems().get("banana").getPosition()`.
9. Salva la cartella di lavoro come `outputManualSortByMove.xlsx`.
L'ordine degli elementi renderizzato è `cherry apple carrot potato banana`. La posizione basata su zero di `banana` è `4`.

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

## **Impostare la posizione assoluta di un elemento**
`PivotItem.getPosition` e `PivotItem.setPosition(int)` leggono e scrivono una proprietà di posizione basata su zero che rappresenta la posizione di un elemento tra tutti gli elementi del suo campo. Impostare una posizione sposta l'elemento a quella posizione, e gli elementi compresi tra la vecchia e la nuova posizione si spostano di un'unità.
Un valore inferiore a `0` è trattato come prima posizione. Un valore oltre l'ultima posizione valida è trattato come ultima posizione.
`PivotField.getItems()` elenca le didascalie degli elementi nel loro ordine corrente. `PivotField.getOriginalItems()` conserva l'ordine dei dati di origine, consentendo il confronto tra le sequenze corrente e originale.
Utilizza i seguenti passaggi per impostare le posizioni assolute degli elementi:
1. Crea la cartella di lavoro, popola i dati di esempio comuni e crea la PivotTable.
2. Usa `addFieldToArea` per aggiungere `product` all'area riga e `amount` all'area dati, quindi calcola la PivotTable.
3. Ottieni il campo `product` e il suo elemento `cherry`.
4. Leggi e stampa la posizione iniziale di `cherry`, che è `4`.
5. Imposta `cherry` alla prima posizione con `cherry.setPosition(0)`.
6. Imposta `apple` all'ultima posizione con `productField.getPivotItems().get("apple").setPosition(4)`.
7. Chiama `pivotTable.calculateData()`.
8. Stampa l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampa la posizione finale di `cherry`.
10. Salva la cartella di lavoro come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di `cherry` è `0`.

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

## **Scambiare due elementi**
`PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi in una singola chiamata. È l'unico overload di `SwapItem`.
Entrambi gli argomenti sono posizioni basate su zero nell'ordine corrente del campo. Non fanno riferimento a indici nei dati di origine originali. Un indice fuori dalla collezione genera una `java.lang.IndexOutOfBoundsException`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Utilizza i seguenti passaggi per scambiare gli elementi della PivotTable:
1. Crea la cartella di lavoro, popola i dati di esempio comuni e crea la PivotTable con `product` nell'area riga e `amount` nell'area dati.
2. Calcola la PivotTable e ottieni `productField.getPivotItems()` come `PivotItemCollection`.
3. Scambia le posizioni `0` e `4`.
4. Scambia le posizioni `1` e `3`.
5. Chiama `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
6. Stampa le etichette renderizzate.
7. Salva la cartella di lavoro come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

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

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.move` e `PivotItem.getPosition` contano le posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Usa `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `AsposeCells.PivotFieldType.ROW` oppure `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` è il percorso delle didascalie degli elementi dal elemento esterno fino a quello da spostare.
- Un percorso come `fruit`, `cherry` identifica `cherry` all'interno del nodo `fruit`.
- Un percorso contenente una sola didascalia indirizza un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel limite.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`pivotTable.moveItem` è l'unico overload di questo metodo.
Utilizza i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Crea la cartella di lavoro e popola i dati di esempio comuni in `A1:C6`.
2. Crea la PivotTable con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Usa `addFieldToArea` per aggiungere `category` e poi `product` all'area riga, e aggiungi `amount` all'area dati.
4. Chiama `pivotTable.calculateData()`.
5. Sposta `cherry` nella prima posizione all'interno del nodo `fruit` con `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Sposta `potato` su una posizione verso l'alto all'interno del nodo `vegetable` con `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Sposta il nodo esterno `vegetable` stesso in cima con `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Chiama `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
9. Stampa le etichette renderizzate.
10. Salva la cartella di lavoro come `outputManualSortInNode.xlsx`.
11. Ricarica quella cartella di lavoro con `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Ottieni la PivotTable ricaricata, chiama `calculateData()`, leggi nuovamente le etichette e stampale per dimostrare che l'ordine manuale sopravvive al salvataggio e al ricaricamento.
La sequenza di etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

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
Un ordine manuale si applica finché il campo non è ordinato automaticamente. Chiamare `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` o `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` sovrascrive l'ordine manuale. Chiamare `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` riporta all'ordine manuale.
I campi colonna usano le stesse chiamate `pivotTable.moveItem` dei campi riga. Ad esempio, `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` sposta `Q2` prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/nodejs-java/auto-sort-pivot-field/)
- [Raggruppa campi pivot nella tabella pivot](/cells/it/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-java/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}