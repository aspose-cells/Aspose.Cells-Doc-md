---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo PivotTable in Aspose.Cells for Java utilizzando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, Java, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /it/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo PivotTable in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for Java 26.11 fornisce diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.move(int offset)` sposta un elemento su o giù di un numero relativo di posizioni.
- `PivotItem.getPosition()` ottiene oppure `PivotItem.setPosition(int)` imposta la posizione a base zero di un elemento all'interno del suo campo.
- `PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi alle loro posizioni attuali.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` sposta un elemento all'interno del suo nodo genitore quando più campi sono nidificati nell'area di riga o colonna.
Gli elementi del campo sono accessibili tramite la collezione `PivotItems` del campo. Ad esempio, `productField.getPivotItems().get("cherry")` restituisce l'elemento `cherry` del campo `product`.
Un ordine manuale viene rispettato finché il campo non è ordinato automaticamente. Modificare l'ordine degli elementi aggiorna la collezione di elementi della PivotTable. Le righe della PivotTable renderizzate mostrano il nuovo ordine dopo la chiamata a `pivotTable.calculateData()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere usati per nuovo codice:
- `PivotItem.getPositionInSameParentNode()` è obsoleto. Usa `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.move(int offset, boolean isSameParent)` è obsoleto. Usa l'attuale `PivotItem.move(int)` con un argomento per tutti gli altri spostamenti e `PivotTable.moveItem(...)` per gli spostamenti all'interno di un nodo genitore.
- `PivotItem.getIndex()` è obsoleto. Usa `PivotItem.getPosition()`.
- `PivotItemCollection.changeitemsOrder(int, int)` è obsoleto. Usa `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità risulta più leggibile in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né l'ordine dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, come i territori di vendita o i mesi in ordine di anno fiscale.
- Solo un elemento è fuori posto, ad esempio un nuovo elemento che dovrebbe trovarsi in cima o in fondo, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area di riga, e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.move(int offset)` cambia la posizione di un elemento rispetto alla sua posizione attuale:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` mantiene l'elemento nella sua posizione attuale.
- Se un offset spostasse l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel vincolo invece di generare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma completo autonomo che importa `com.aspose.cells.*`, ricrea i dati di origine, crea il proprio workbook e la propria PivotTable, e non dipende da un altro esempio.
| Riga | Colonna A | Colonna B | Colonna C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilizza i seguenti passaggi per spostare gli elementi di un offset relativo:
1. Crea un workbook e popolalo nelle celle `A1:C6` con i dati di esempio comuni.
2. Crea una PivotTable direttamente assegnando il risultato di `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Usa `addFieldToArea` per aggiungere `product` all'area di riga e `amount` all'area dati, quindi chiama `pivotTable.calculateData()`.
4. Ottieni il campo `product` tramite `pivotTable.getRowFields().get(0)`.
5. Sposta `cherry` in cima con `productField.getPivotItems().get("cherry").move(-4)`.
6. Sposta `banana` verso il basso di due posizioni con `productField.getPivotItems().get("banana").move(2)`.
7. Chiama nuovamente `pivotTable.calculateData()` e leggi le etichette di riga renderizzate dall'intervallo della PivotTable.
8. Stampa le etichette renderizzate e `productField.getPivotItems().get("banana").getPosition()`.
9. Salva il workbook come `outputManualSortByMove.xlsx`.
L'ordine degli elementi renderizzato è `cherry apple carrot potato banana`. La posizione a base zero di `banana` è `4`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **Impostare la posizione assoluta di un elemento**
`PivotItem.getPosition()` e `PivotItem.setPosition(int)` leggono e scrivono la posizione a base zero di un elemento tra tutti gli elementi del suo campo. Impostare una posizione sposta l'elemento a quella posizione, e gli elementi tra le vecchie e le nuove posizioni si spostano di una posizione.
Un valore inferiore a `0` viene trattato come prima posizione. Un valore oltre l'ultima posizione valida viene trattato come ultima posizione.
`PivotField.getItems()` elenca le didascalie degli elementi nel loro ordine corrente. `PivotField.getOriginalItems()` conserva l'ordine dei dati di origine, consentendo il confronto tra le sequenze corrente e originale.
Utilizza i seguenti passaggi per impostare posizioni assolute degli elementi:
1. Crea il workbook, popola i dati di esempio comuni e crea la PivotTable.
2. Usa `addFieldToArea` per aggiungere `product` all'area di riga e `amount` all'area dati, quindi calcola la PivotTable.
3. Ottieni il campo `product` e il suo elemento `cherry`.
4. Leggi e stampa la posizione iniziale di `cherry`, che è `4`.
5. Sposta `cherry` nella prima posizione con `cherry.setPosition(0)`.
6. Sposta `apple` nell'ultima posizione con `productField.getPivotItems().get("apple").setPosition(4)`.
7. Chiama `pivotTable.calculateData()`.
8. Stampa l'ordine attuale degli elementi e l'ordine originale dei dati.
9. Stampa la posizione finale di `cherry`.
10. Salva il workbook come `outputManualSortByPosition.xlsx`.
L'ordine attuale degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati rimane `apple banana carrot potato cherry`, e la posizione finale di `cherry` è `0`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Scambiare due elementi**
`PivotItemCollection.swapItem(int index1, int index2)` scambia due elementi in una sola chiamata. È l'unico overload di `swapItem`.
Entrambi gli argomenti sono posizioni a base zero nell'ordine corrente del campo. Non si riferiscono agli indici nei dati di origine originali. Un indice fuori dalla collezione provoca una `java.lang.IndexOutOfBoundsException`. Fornire lo stesso indice due volte lascia l'ordine invariato.
Utilizza i seguenti passaggi per scambiare gli elementi della PivotTable:
1. Crea il workbook, popola i dati di esempio comuni e crea la PivotTable con `product` nell'area di riga e `amount` nell'area dati.
2. Calcola la PivotTable e ottieni `productField.getPivotItems()` come `PivotItemCollection`.
3. Scambia le posizioni `0` e `4`.
4. Scambia le posizioni `1` e `3`.
5. Chiama `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
6. Stampa le etichette renderizzate.
7. Salva il workbook come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area di riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.move` e `PivotItem.getPosition()` contano posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Usa `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `PivotFieldType.ROW` o `PivotFieldType.COLUMN`.
- `nodes` è il percorso delle didascalie degli elementi dal elemento esterno fino all'elemento da spostare.
- Un percorso come `fruit`, `cherry` identifica `cherry` all'interno del nodo `fruit`.
- Un percorso contenente una sola didascalia si riferisce a un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel vincolo.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`pivotTable.moveItem` è l'unico overload di questo metodo.
Utilizza i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo nidificati nella riga:
1. Crea il workbook e popola i dati di esempio comuni in `A1:C6`.
2. Crea la PivotTable con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Usa `addFieldToArea` per aggiungere `category` e poi `product` all'area di riga, e aggiungi `amount` all'area dati.
4. Chiama `pivotTable.calculateData()`.
5. Sposta `cherry` nella prima posizione all'interno del nodo `fruit` con `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)`.
6. Sposta `potato` di una posizione verso l'alto all'interno del nodo `vegetable` con `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)`.
7. Sposta il nodo esterno `vegetable` stesso in cima con `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)`.
8. Chiama `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
9. Stampa le etichette renderizzate.
10. Salva il workbook come `outputManualSortInNode.xlsx`.
11. Ricarica quel workbook con `new Workbook("outputManualSortInNode.xlsx")`.
12. Ottieni la PivotTable ricaricata, chiama `calculateData()`, leggi nuovamente le etichette e stampale per dimostrare che l'ordine manuale sopravvive al salvataggio e al caricamento.
La sequenza di etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordine manuale si applica finché il campo non è ordinato automaticamente. Chiamare `PivotField.sortBy(SortOrder.ASCENDING)` o `PivotField.sortBy(SortOrder.DESCENDING)` sovrascrive l'ordine manuale. Chiamare `PivotField.sortBy(SortOrder.NATURAL)` ripristina l'ordine manuale.
I campi colonna utilizzano le stesse chiamate `pivotTable.moveItem` dei campi riga. Per esempio, `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` sposta `Q2` prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/java/auto-sort-pivot-field/)
- [Raggruppare campi pivot nella tabella pivot](/cells/it/java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/java/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}