---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo PivotTable in Aspose.Cells per Python via .NET utilizzando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, Python via .NET, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /it/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo PivotTable in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells per Python via .NET 26.11 fornisce diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.move(int offset)` sposta un elemento verso l'alto o verso il basso di un numero relativo di posizioni.
- `PivotItem.position` ottiene o imposta la posizione a base zero di un elemento all'interno del suo campo.
- `PivotItemCollection.swap_item(int index1, int index2)` scambia due elementi nelle loro posizioni correnti.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` sposta un elemento all'interno del nodo genitore quando più campi sono nidificati nell'area riga o colonna.
Gli elementi del campo sono accessibili tramite la collezione `pivot_items` del campo. Ad esempio, `product_field.pivot_items.get("cherry")` restituisce l'elemento **cherry** del campo **product**.
Un ordine manuale è rispettato finché il campo non è ordinato automaticamente. La modifica dell'ordine degli elementi aggiorna la collezione di elementi della PivotTable. Le righe della PivotTable visualizzano il nuovo ordine dopo la chiamata a `pivot_table.calculate_data()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere usati in nuovo codice:
- `PivotItem.position_in_same_parent_node` è obsoleto. Utilizzare `PivotTable.move_item(PivotFieldType, list, bool, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.move(int offset, bool is_same_parent)` è obsoleto. Utilizzare il metodo a un argomento `PivotItem.move(int)` per tutti gli altri spostamenti e `PivotTable.move_item(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.index` è obsoleto. Utilizzare `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` è obsoleto. Utilizzare `PivotItemCollection.swap_item`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo stato o priorità viene letto al meglio in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né quello dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, ad esempio i territori di vendita o i mesi nell'ordine dell'anno fiscale.
- Un solo elemento è posizionato in modo errato, ad esempio un nuovo elemento che dovrebbe trovarsi in testa o in fondo, e spostarlo è più efficiente rispetto all'ordinamento di tutto il campo.
- Due campi sono nidificati nell'area riga e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.move(int offset)` modifica la posizione di un elemento rispetto alla sua posizione corrente:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` lascia l'elemento nella sua posizione attuale.
- Se un offset dovesse spostare l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel limite invece di sollevare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma autonomo completo che importa `aspose.cells` e `aspose.cells.pivot`, ricrea i dati di origine, crea la propria cartella di lavoro e PivotTable e non dipende da altri esempi.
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
2. Creare una PivotTable assegnando il risultato di `worksheet.pivot_tables.add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Usare `add_field_to_area` per aggiungere `product` all'area riga e `amount` all'area dati, quindi chiamare `pivot_table.calculate_data()`.
4. Ottenere il campo `product` tramite `pivot_table.row_fields[0]`.
5. Spostare **cherry** in cima con `product_field.pivot_items.get("cherry").move(-4)`.
6. Spostare **banana** verso il basso di due posizioni con `product_field.pivot_items.get("banana").move(2)`.
7. Chiamare nuovamente `pivot_table.calculate_data()` e leggere le etichette di riga renderizzate dall'intervallo della PivotTable.
8. Stampare le etichette renderizzate e `product_field.pivot_items.get("banana").position`.
9. Salvare la cartella di lavoro come `outputManualSortByMove.xlsx`.
L'ordine renderizzato degli elementi è `cherry apple carrot potato banana`. La posizione a base zero di **banana** è `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Impostare la posizione assoluta di un elemento**
`PivotItem.position` è una proprietà intera a base zero, di tipo get/set, che rappresenta la posizione di un elemento tra tutti gli elementi del suo campo. Assegnare una posizione sposta l'elemento in quella posizione, e gli elementi tra la vecchia e la nuova posizione si spostano di un'unità.
Un valore inferiore a `0` è trattato come la prima posizione. Un valore superiore all'ultima posizione valida è trattato come l'ultima posizione.
`PivotField.items` elenca le didascalie degli elementi nell'ordine corrente. `PivotField.original_items` conserva l'ordine dei dati di origine, consentendo di confrontare le sequenze corrente e originale.
Utilizzare i seguenti passaggi per impostare posizioni assolute degli elementi:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la PivotTable.
2. Usare `add_field_to_area` per aggiungere `product` all'area riga e `amount` all'area dati, quindi calcolare la PivotTable.
3. Ottenere il campo `product` e il suo elemento **cherry**.
4. Leggere e stampare la posizione iniziale di **cherry**, che è `4`.
5. Assegnare `cherry.position = 0`.
6. Assegnare `product_field.pivot_items.get("apple").position = 4`.
7. Chiamare `pivot_table.calculate_data()`.
8. Stampare l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampare la posizione finale di **cherry**.
10. Salvare la cartella di lavoro come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di **cherry** è `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **Scambiare due elementi**
`PivotItemCollection.swap_item(int index1, int index2)` scambia due elementi in una singola chiamata. È l'unico overload di `swap_item`.
Entrambi gli argomenti sono posizioni a base zero nell'ordine corrente del campo. Non si riferiscono agli indici nei dati di origine originali. Un indice fuori dalla collezione genera un `RuntimeError`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Utilizzare i seguenti passaggi per scambiare gli elementi di una PivotTable:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la PivotTable con `product` nell'area riga e `amount` nell'area dati.
2. Calcolare la PivotTable e ottenere `product_field.pivot_items` come `PivotItemCollection`.
3. Scambiare le posizioni `0` e `4`.
4. Scambiare le posizioni `1` e `3`.
5. Chiamare `pivot_table.calculate_data()` e leggere le etichette di riga renderizzate.
6. Stampare le etichette renderizzate.
7. Salvare la cartella di lavoro come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.move` e `PivotItem.position` contano le posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Usare `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `PivotFieldType.ROW` o `PivotFieldType.COLUMN`.
- `nodes` è il percorso delle didascalie degli elementi dall'elemento esterno fino a quello da spostare.
- Un percorso come `fruit`, `cherry` identifica **cherry** all'interno del nodo **fruit**.
- Un percorso contenente una sola didascalia indirizza un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel limite.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`pivot_table.move_item` è l'unico overload di questo metodo.
Utilizzare i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Creare la cartella di lavoro e popolare i dati di esempio comuni in `A1:C6`.
2. Creare la PivotTable con `worksheet.pivot_tables.add("=A1:C6", 1, 4)`.
3. Usare `add_field_to_area` per aggiungere `category` e poi `product` all'area riga, e aggiungere `amount` all'area dati.
4. Chiamare `pivot_table.calculate_data()`.
5. Spostare **cherry** nella prima posizione all'interno del nodo **fruit** con `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Spostare **potato** di una posizione verso l'alto all'interno del nodo **vegetable** con `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Spostare il nodo esterno **vegetable** stesso in cima con `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Chiamare `pivot_table.calculate_data()` e leggere le etichette di riga renderizzate.
9. Stampare le etichette renderizzate.
10. Salvare la cartella di lavoro come `outputManualSortInNode.xlsx`.
11. Ricaricare quella cartella di lavoro con `Workbook("outputManualSortInNode.xlsx")`.
12. Ottenere la PivotTable ricaricata, chiamare `calculate_data()`, leggere nuovamente le etichette e stamparle per dimostrare che l'ordine manuale sopravvive al salvataggio e al ricaricamento.
La sequenza di etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordine manuale si applica finché il campo non è ordinato automaticamente. Chiamare `PivotField.sort_by(SortOrder.ASCENDING)` o `PivotField.sort_by(SortOrder.DESCENDING)` sovrascrive l'ordine manuale. Chiamare `PivotField.sort_by(SortOrder.NATURAL)` ritorna all'ordine manuale.
I campi colonna usano le stesse chiamate `pivot_table.move_item` dei campi riga. Ad esempio, `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` sposta **Q2** prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/python-net/auto-sort-pivot-field/)
- [Raggruppa campi pivot nella tabella pivot](/cells/it/python-net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/python-net/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}