---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo della tabella pivot in Aspose.Cells for Node.js via C++ utilizzando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, Node.js via C++, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /it/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo della tabella pivot in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for Node.js via C++ 26.11 fornisce diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.move(int offset)` sposta un elemento verso l'alto o verso il basso di un numero relativo di posizioni.
- `PivotItem.position` ottiene o imposta la posizione a base zero di un elemento all'interno del suo campo.
- `PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi nelle loro posizioni attuali.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` sposta un elemento all'interno del suo nodo genitore quando più campi sono nidificati nell'area di riga o colonna.
Gli elementi del campo sono accessibili tramite la collezione `getPivotItems()` del campo. Ad esempio, `productField.getPivotItems().get("cherry")` restituisce l'elemento `cherry` del campo `product`.
Un ordine manuale viene rispettato finché il campo non è ordinato automaticamente. Modificando l'ordine degli elementi si aggiorna la collezione di elementi della tabella pivot. Le righe della tabella pivot renderizzate mostrano il nuovo ordine dopo che viene chiamato `pivotTable.calculateData()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere utilizzati per nuovo codice:
- `PivotItem.positionInSameParentNode` è obsoleto. Utilizzare `pivotTable.moveItem(PivotFieldType, string[], bool, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.move(int offset, bool isSameParent)` è obsoleto. Utilizzare l'attuale `PivotItem.move(int)` a un argomento per tutti gli altri spostamenti e `pivotTable.moveItem(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.index` è obsoleto. Utilizzare `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` è obsoleto. Utilizzare `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità risulta più leggibile in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né basato sull'ordine dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, ad esempio i territori di vendita o i mesi in ordine di anno fiscale.
- Solo un elemento è fuori posto, ad esempio un nuovo elemento che dovrebbe trovarsi in cima o in fondo, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area di riga e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.move(int offset)` cambia la posizione di un elemento in modo relativo rispetto alla sua posizione attuale:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` mantiene l'elemento nella sua posizione corrente.
- Se un offset dovesse spostare l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel limite invece di generare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma autonomo completo che ricrea i dati di origine, crea la propria cartella di lavoro e tabella pivot, e non dipende da altri esempi.
| Riga | Colonna A | Colonna B | Colonna C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilizzare i seguenti passaggi per spostare gli elementi di un offset relativo:
1. Creare una cartella di lavoro e popolare le celle `A1:C6` con i dati di esempio comuni.
2. Creare una tabella pivot assegnando direttamente il risultato di `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Utilizzare `addFieldToArea` per aggiungere `product` all'area di riga e `amount` all'area dei dati, quindi chiamare `pivotTable.calculateData()`.
4. Ottenere il campo `product` tramite `pivotTable.getRowFields().get(0)`.
5. Spostare `cherry` in cima con `productField.getPivotItems().get("cherry").move(-4)`.
6. Spostare `banana` verso il basso di due posizioni con `productField.getPivotItems().get("banana").move(2)`.
7. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette di riga renderizzate dall'intervallo della tabella pivot.
8. Stampare le etichette renderizzate e `productField.getPivotItems().get("banana").position`.
9. Salvare la cartella di lavoro come `outputManualSortByMove.xlsx`.
L'ordine renderizzato degli elementi è `cherry apple carrot potato banana`. La posizione a base zero di `banana` è `4`.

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

## **Impostare la posizione assoluta di un elemento**
`PivotItem.position` è una proprietà intera get/set a base zero che rappresenta la posizione di un elemento tra tutti gli elementi del suo campo. Assegnare una posizione sposta l'elemento a quella posizione, e gli elementi tra la vecchia e la nuova posizione si spostano di un'unità.
Un valore inferiore a `0` è trattato come la prima posizione. Un valore superiore all'ultima posizione valida è trattato come l'ultima posizione.
`PivotField.getItems()` elenca le didascalie degli elementi nel loro ordine corrente. `PivotField.getOriginalItems()` conserva l'ordine dei dati di origine, consentendo di confrontare le sequenze corrente e originale.
Utilizzare i seguenti passaggi per impostare posizioni assolute degli elementi:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la tabella pivot.
2. Utilizzare `addFieldToArea` per aggiungere `product` all'area di riga e `amount` all'area dei dati, quindi calcolare la tabella pivot.
3. Ottenere il campo `product` e il suo elemento `cherry`.
4. Leggere e stampare la posizione iniziale di `cherry`, che è `4`.
5. Assegnare `cherry.setPosition(0)`.
6. Assegnare `productField.getPivotItems().get("apple").position = 4`.
7. Chiamare `pivotTable.calculateData()`.
8. Stampare l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampare la posizione finale di `cherry`.
10. Salvare la cartella di lavoro come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di `cherry` è `0`.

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

## **Scambiare due elementi**
`PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi in una sola chiamata. È l'unico overload di `swapItem`.
Entrambi gli argomenti sono posizioni a base zero nell'ordine corrente del campo. Non si riferiscono a indici nei dati di origine originali. Un indice fuori dalla collezione genera un semplice `Error`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Utilizzare i seguenti passaggi per scambiare gli elementi della tabella pivot:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la tabella pivot con `product` nell'area di riga e `amount` nell'area dei dati.
2. Calcolare la tabella pivot e ottenere `productField.getPivotItems()` come `PivotItemCollection`.
3. Scambiare le posizioni `0` e `4` con `productField.getPivotItems().swapItem(0, 4)`.
4. Scambiare le posizioni `1` e `3` con `productField.getPivotItems().swapItem(1, 3)`.
5. Chiamare `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
6. Stampare le etichette renderizzate.
7. Salvare la cartella di lavoro come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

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

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area di riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.move` e `PivotItem.position` contano le posizioni tra tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Utilizzare `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `AsposeCells.PivotFieldType.Row` o `AsposeCells.PivotFieldType.Column`.
- `nodes` è il percorso delle didascalie degli elementi dall'elemento esterno fino all'elemento da spostare.
- Un percorso come `fruit`, `cherry` identifica `cherry` all'interno del nodo `fruit`.
- Un percorso contenente una sola didascalia indirizza un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel limite.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`pivotTable.moveItem` è l'unico overload di questo metodo.
Utilizzare i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Creare la cartella di lavoro e popolare i dati di esempio comuni in `A1:C6`.
2. Creare la tabella pivot con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Utilizzare `addFieldToArea` per aggiungere `category` e poi `product` all'area di riga, e aggiungere `amount` all'area dei dati.
4. Chiamare `pivotTable.calculateData()`.
5. Spostare `cherry` nella prima posizione all'interno del nodo `fruit` con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Spostare `potato` di una posizione verso l'alto all'interno del nodo `vegetable` con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Spostare il nodo esterno `vegetable` stesso in cima con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Chiamare `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
9. Stampare le etichette renderizzate.
10. Salvare la cartella di lavoro come `outputManualSortInNode.xlsx`.
11. Ricaricare quella cartella di lavoro con `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Ottenere la tabella pivot ricaricata, chiamare `calculateData()`, leggere nuovamente le etichette e stamparle per dimostrare che l'ordine manuale sopravvive al salvataggio e al ricaricamento.
La sequenza di etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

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
Un ordine manuale si applica finché il campo non è ordinato automaticamente. Chiamare `PivotField.sortBy(SortOrder.Ascending)` o `PivotField.sortBy(SortOrder.Descending)` sovrascrive l'ordine manuale. Chiamare `PivotField.sortBy(SortOrder.Natural)` ripristina l'ordine manuale.
I campi colonna utilizzano le stesse chiamate `pivotTable.moveItem` dei campi riga. Ad esempio, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` sposta `Q2` prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/nodejs-cpp/auto-sort-pivot-field/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-cpp/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}