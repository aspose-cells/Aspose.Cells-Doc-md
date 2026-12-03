---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo di una tabella pivot in Aspose.Cells for Python via Java utilizzando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, Python via Java, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /it/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo di una tabella pivot in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for Python via Java 26.11 offre diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.move(int offset)` sposta un elemento su o giù di un numero relativo di posizioni.
- `PivotItem.getPosition()` restituisce la posizione a base zero di un elemento all'interno del suo campo; `PivotItem.setPosition(int)` imposta la posizione.
- `PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi nelle loro posizioni correnti.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` sposta un elemento all'interno del nodo genitore quando più campi sono nidificati nell'area righe o colonne.
Gli elementi del campo sono accessibili tramite la collezione `getPivotItems()` del campo. Ad esempio, `product_field.getPivotItems().get("cherry")` restituisce l'elemento **cherry** del campo **product**.
Un ordine manuale è rispettato finché il campo non è ordinato automaticamente. Modificando l'ordine degli elementi si aggiorna la collezione di elementi della tabella pivot. Le righe renderizzate della tabella pivot mostrano il nuovo ordine dopo la chiamata a `pivot_table.calculateData()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere usati in nuovo codice:
- `PivotItem.getPositionInSameParentNode()` è obsoleto. Utilizzare `pivot_table.moveItem(PivotFieldType, list, boolean, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.move(int offset, boolean isSameParent)` è obsoleto. Utilizzare la versione corrente a un solo argomento `PivotItem.move(int)` per tutti gli altri spostamenti e `pivot_table.moveItem(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.getIndex()` è obsoleto. Utilizzare `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` è obsoleto. Utilizzare `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità è più leggibile in un ordine di business come **Alto, Medio, Basso**, che non è né alfabetico né nell'ordine dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, ad esempio territori di vendita o mesi in ordine di anno fiscale.
- Solo un elemento è fuori posto, ad esempio un nuovo elemento che deve trovarsi in cima o alla fine, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area righe e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.move(int offset)` modifica la posizione di un elemento rispetto alla sua posizione corrente:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset `0` mantiene l'elemento nella sua posizione attuale.
- Se un offset spostasse l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel limite invece di generare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma completo autonomo che importa `jpype` e `asposecells`, recupera le classi API da `asposecells.api`, ricrea i dati di origine, crea il proprio workbook e la tabella pivot, e non dipende da altri esempi.
| Riga | Colonna A | Colonna B | Colonna C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Segui questi passaggi per spostare gli elementi di un offset relativo:
1. Crea un workbook e popola le celle `A1:C6` con i dati di esempio comuni.
2. Crea una tabella pivot assegnando il risultato di `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Usa `addFieldToArea` per aggiungere `product` all'area righe e `amount` all'area dati, quindi chiama `pivot_table.calculateData()`.
4. Ottieni il campo `product` tramite `pivot_table.getRowFields().get(0)`.
5. Sposta **cherry** in cima con `product_field.getPivotItems().get("cherry").move(-4)`.
6. Sposta **banana** verso il basso di due posizioni con `product_field.getPivotItems().get("banana").move(2)`.
7. Chiama nuovamente `pivot_table.calculateData()` e leggi le etichette di riga renderizzate dall'intervallo della tabella pivot.
8. Stampa le etichette renderizzate e `product_field.getPivotItems().get("banana").getPosition()`.
9. Salva il workbook come `outputManualSortByMove.xlsx`.
L'ordine renderizzato degli elementi è `cherry apple carrot potato banana`. La posizione a base zero di **banana** è `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Impostare la posizione assoluta di un elemento**
`PivotItem.getPosition()` legge e `PivotItem.setPosition(int)` scrive la posizione a base zero di un elemento tra tutti gli elementi del suo campo. Impostare una posizione sposta l'elemento a quella posizione, facendo scorrere di un'unità gli elementi compresi tra la vecchia e la nuova posizione.
Un valore inferiore a `0` è trattato come prima posizione. Un valore superiore all'ultima posizione valida è trattato come ultima posizione.
`PivotField.getItems()` elenca le etichette degli elementi nel loro ordine corrente. `PivotField.getOriginalItems()` conserva l'ordine dei dati di origine, consentendo di confrontare le sequenze corrente e originale.
Segui questi passaggi per impostare posizioni assolute degli elementi:
1. Crea il workbook, popola i dati di esempio comuni e crea la tabella pivot.
2. Usa `addFieldToArea` per aggiungere `product` all'area righe e `amount` all'area dati, quindi calcola la tabella pivot.
3. Ottieni il campo `product` e il suo elemento **cherry**.
4. Leggi e stampa la posizione iniziale di **cherry**, che è `4`.
5. Imposta `cherry` nella prima posizione con `cherry.setPosition(0)`.
6. Imposta `apple` nell'ultima posizione con `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Chiama `pivot_table.calculateData()`.
8. Stampa l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampa la posizione finale di **cherry**.
10. Salva il workbook come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di **cherry** è `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **Scambiare due elementi**
`PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi in una singola chiamata. È l'unico overload di `swapItem`.
Entrambi gli argomenti sono posizioni a base zero nell'ordine corrente del campo. Non si riferiscono agli indici nei dati di origine originali. Un indice fuori dalla collezione genera una `java.lang.IndexOutOfBoundsException`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Segui questi passaggi per scambiare gli elementi di una tabella pivot:
1. Crea il workbook, popola i dati di esempio comuni e crea la tabella pivot con `product` nell'area righe e `amount` nell'area dati.
2. Calcola la tabella pivot e ottieni `product_field.getPivotItems()` come `PivotItemCollection`.
3. Scambia le posizioni `0` e `4` con `product_field.getPivotItems().swapItem(0, 4)`.
4. Scambia le posizioni `1` e `3` con `product_field.getPivotItems().swapItem(1, 3)`.
5. Chiama `pivot_table.calculateData()` e leggi le etichette di riga renderizzate.
6. Stampa le etichette renderizzate.
7. Salva il workbook come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area righe o colonne, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.move` e `PivotItem.setPosition` conteggiano le posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Usa `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `PivotFieldType.ROW` o `PivotFieldType.COLUMN`.
- `nodes` è il percorso delle etichette degli elementi dal elemento esterno fino a quello da spostare.
- Un percorso come `fruit`, `cherry` identifica **cherry** all'interno del nodo **fruit**.
- Un percorso contenente una sola etichetta indirizza un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel limite.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`pivot_table.moveItem` è l'unico overload di questo metodo.
Segui questi passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Crea il workbook e popola i dati di esempio comuni in `A1:C6`.
2. Crea la tabella pivot con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Usa `addFieldToArea` per aggiungere `category` e poi `product` all'area righe, e aggiungi `amount` all'area dati.
4. Chiama `pivot_table.calculateData()`.
5. Sposta **cherry** nella prima posizione all'interno del nodo **fruit** con `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Sposta **potato** di una posizione verso l'alto all'interno del nodo **vegetable** con `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Sposta il nodo esterno **vegetable** stesso in cima con `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Chiama `pivot_table.calculateData()` e leggi le etichette di riga renderizzate.
9. Stampa le etichette renderizzate.
10. Salva il workbook come `outputManualSortInNode.xlsx`.
11. Ricarica quel workbook con `Workbook("outputManualSortInNode.xlsx")`.
12. Ottieni la tabella pivot ricaricata, chiama `calculateData()`, leggi nuovamente le etichette e stampale per dimostrare che l'ordine manuale sopravvive al salvataggio e al caricamento.
La sequenza delle etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Un ordine manuale si applica finché il campo non è ordinato automaticamente. Chiamare `PivotField.sortBy(SortOrder.ASCENDING)` o `PivotField.sortBy(SortOrder.DESCENDING)` sovrascrive l'ordine manuale. Chiamare `PivotField.sortBy(SortOrder.NATURAL)` riattiva l'ordine manuale.
I campi colonna usano le stesse chiamate `pivot_table.moveItem` dei campi riga. Per esempio, `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` sposta **Q2** prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/python-java/auto-sort-pivot-field/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/python-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/python-java/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}