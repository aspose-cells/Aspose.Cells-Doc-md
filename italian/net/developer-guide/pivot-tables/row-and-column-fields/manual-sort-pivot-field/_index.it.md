---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo PivotTable in Aspose.Cells for .NET utilizzando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, .NET, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /it/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo PivotTable in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for .NET 26.11 fornisce diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.Move(int offset)` sposta un elemento su o giù di un numero relativo di posizioni.
- `PivotItem.Position` ottiene o imposta la posizione a indice zero di un elemento all'interno del suo campo.
- `PivotItemCollection.SwapItem(int index1, int index2)` scambia due elementi nelle loro posizioni correnti.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` sposta un elemento all'interno del suo nodo genitore quando più campi sono nidificati nell'area riga o colonna.
Gli elementi del campo sono accessibili tramite la raccolta `PivotItems` del campo. Ad esempio, `productField.PivotItems["cherry"]` restituisce l'elemento `cherry` del campo `product`.
Un ordine manuale viene rispettato finché il campo non è ordinato automaticamente. La modifica dell'ordine degli elementi aggiorna la raccolta di elementi della PivotTable. Le righe della PivotTable renderizzate mostrano il nuovo ordine dopo la chiamata a `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere utilizzati per nuovo codice:
- `PivotItem.PositionInSameParentNode` è obsoleto. Utilizzare `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.Move(int offset, bool isSameParent)` è obsoleto. Utilizzare la versione a un argomento `PivotItem.Move(int)` per tutti gli altri spostamenti e `PivotTable.MoveItem(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.Index` è obsoleto. Utilizzare `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` è obsoleto. Utilizzare `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità è più leggibile in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né quello dei dati di origine.
- Un report deve seguire una sequenza fissa dell'azienda, ad esempio i territori di vendita o i mesi nell'ordine dell'anno fiscale.
- Un solo elemento è fuori posto, come un nuovo elemento che dovrebbe trovarsi in cima o alla fine, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area riga e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.Move(int offset)` modifica la posizione di un elemento rispetto alla sua posizione attuale:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` lascia l'elemento nella sua posizione corrente.
- Se un offset dovrebbe spostare l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel limite invece di generare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma completo autonomo che utilizza gli spazi dei nomi `System`, `Aspose.Cells` e `Aspose.Cells.Pivot`, ricrea i dati di origine, crea la propria cartella di lavoro e PivotTable e non dipende da nessun altro esempio.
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
2. Creare una PivotTable assegnando il risultato di `worksheet.PivotTables.Add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Usare `AddFieldToArea` per aggiungere `product` all'area riga e `amount` all'area dati, quindi chiamare `PivotTable.CalculateData()`.
4. Ottenere il campo `product` tramite `pivotTable.RowFields[0]`.
5. Spostare `cherry` in cima con `productField.PivotItems["cherry"].Move(-4)`.
6. Spostare `banana` verso il basso di due posizioni con `productField.PivotItems["banana"].Move(2)`.
7. Chiamare nuovamente `PivotTable.CalculateData()` e leggere le etichette di riga renderizzate dall'intervallo della PivotTable.
8. Stampare le etichette renderizzate e `productField.PivotItems["banana"].Position`.
9. Salvare la cartella di lavoro come `outputManualSortByMove.xlsx`.
L'ordine degli elementi renderizzato è `cherry apple carrot potato banana`. La posizione a indice zero di `banana` è `4`.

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

## **Impostare la posizione assoluta di un elemento**
`PivotItem.Position` è una proprietà intera a indice zero, con getter e setter, che rappresenta la posizione di un elemento tra tutti gli elementi del suo campo. Assegnare una posizione sposta l'elemento in quella posizione, e gli elementi compresi tra le vecchie e le nuove posizioni si spostano di un'unità.
Un valore inferiore a `0` è interpretato come prima posizione. Un valore oltre l'ultima posizione valida è interpretato come l'ultima posizione.
`PivotField.Items` elenca le didascalie degli elementi nel loro ordine corrente. `PivotField.OriginalItems` conserva l'ordine dei dati di origine, consentendo di confrontare le sequenze corrente e originale.
Utilizzare i seguenti passaggi per impostare posizioni assolute degli elementi:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la PivotTable.
2. Usare `AddFieldToArea` per aggiungere `product` all'area riga e `amount` all'area dati, quindi calcolare la PivotTable.
3. Ottenere il campo `product` e il suo elemento `cherry`.
4. Leggere e stampare la posizione iniziale di `cherry`, che è `4`.
5. Assegnare `cherry.Position = 0`.
6. Assegnare `productField.PivotItems["apple"].Position = 4`.
7. Chiamare `PivotTable.CalculateData()`.
8. Stampare l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampare la posizione finale di `cherry`.
10. Salvare la cartella di lavoro come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di `cherry` è `0`.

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

## **Scambiare due elementi**
`PivotItemCollection.SwapItem(int index1, int index2)` scambia due elementi in una sola chiamata. È l'unico overload di `SwapItem`.
Entrambi i parametri sono posizioni a indice zero nell'ordine corrente del campo. Non si riferiscono agli indici dei dati di origine originali. Un indice al di fuori della raccolta genera un'`ArgumentOutOfRangeException`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Utilizzare i seguenti passaggi per scambiare gli elementi della PivotTable:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la PivotTable con `product` nell'area riga e `amount` nell'area dati.
2. Calcolare la PivotTable e ottenere `productField.PivotItems` come `PivotItemCollection`.
3. Scambiare le posizioni `0` e `4`.
4. Scambiare le posizioni `1` e `3`.
5. Chiamare `PivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
6. Stampare le etichette renderizzate.
7. Salvare la cartella di lavoro come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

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

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.Move` e `PivotItem.Position` conteggiano le posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Usare `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `PivotFieldType.Row` o `PivotFieldType.Column`.
- `nodes` è il percorso delle didascalie degli elementi dall'elemento esterno fino all'elemento da spostare.
- Un percorso come `fruit`, `cherry` individua `cherry` all'interno del nodo `fruit`.
- Un percorso contenente una sola didascalia indirizza un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel limite.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`PivotTable.MoveItem` è l'unico overload di questo metodo.
Utilizzare i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Creare la cartella di lavoro e popolare i dati di esempio comuni in `A1:C6`.
2. Creare la PivotTable con `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Usare `AddFieldToArea` per aggiungere `category` e quindi `product` all'area riga, e aggiungere `amount` all'area dati.
4. Chiamare `PivotTable.CalculateData()`.
5. Spostare `cherry` nella prima posizione all'interno del nodo `fruit` con `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Spostare `potato` di una posizione verso l'alto all'interno del nodo `vegetable` con `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Spostare il nodo esterno `vegetable` stesso in cima con `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Chiamare `PivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
9. Stampare le etichette renderizzate.
10. Salvare la cartella di lavoro come `outputManualSortInNode.xlsx`.
11. Ricaricare quella cartella di lavoro con `new Workbook("outputManualSortInNode.xlsx")`.
12. Ottenere la PivotTable ricaricata, chiamare `CalculateData()`, leggere nuovamente le etichette e stamparle per dimostrare che l'ordine manuale sopravvive al salvataggio e al ricaricamento.
La sequenza delle etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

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
Un ordine manuale vale finché il campo non è ordinato automaticamente. L'esecuzione di `PivotField.SortBy(SortOrder.Ascending)` o `PivotField.SortBy(SortOrder.Descending)` sovrascrive l'ordine manuale. L'esecuzione di `PivotField.SortBy(SortOrder.Natural)` ripristina l'ordine manuale.
I campi colonna utilizzano le stesse chiamate `PivotTable.MoveItem` dei campi riga. Ad esempio, `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` sposta `Q2` prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/net/auto-sort-pivot-field/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/net/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}