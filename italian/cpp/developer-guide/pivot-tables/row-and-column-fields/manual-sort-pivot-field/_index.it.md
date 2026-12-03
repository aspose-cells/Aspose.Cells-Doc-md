---
title: Ordinamento manuale del campo pivot
linktitle: Ordinamento manuale del campo pivot
description: Ordina manualmente gli elementi del campo della tabella pivot in Aspose.Cells for C++ usando spostamenti relativi, posizioni assolute, scambi di elementi e spostamenti tra nodi genitori.
keywords: Aspose.Cells, C++, tabella pivot, campo pivot, ordinamento manuale, elementi pivot, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /it/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Microsoft Excel consente agli utenti di trascinare gli elementi di un campo della tabella pivot in qualsiasi posizione. L'ordine personalizzato risultante può differire sia dall'ordine dei dati di origine sia da un ordine alfabetico.
Aspose.Cells for C++ 26.11 fornisce diverse API attuali per stabilire un ordine manuale degli elementi:
- `PivotItem.Move(int32_t offset)` sposta un elemento verso l'alto o verso il basso di un numero relativo di posizioni.
- `PivotItem.GetPosition()` e `PivotItem.SetPosition(int32_t)` leggono e scrivono la posizione basata su zero di un elemento all'interno del suo campo.
- `PivotItemCollection.SwapItem(int index1, int index2)` scambia due elementi nelle loro posizioni correnti.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` sposta un elemento all'interno del suo nodo genitore quando più campi sono nidificati nell'area di riga o colonna.
Gli elementi del campo sono accessibili tramite la collezione `PivotItems` del campo. Ad esempio, `productField.GetPivotItems().Get(u"cherry")` restituisce l'elemento `cherry` del campo `product`.
Un ordine manuale viene rispettato finché il campo non è ordinato automaticamente. Modificando l'ordine degli elementi si aggiorna la collezione di elementi della tabella pivot. Le righe della tabella pivot renderizzate mostrano il nuovo ordine dopo la chiamata a `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
I seguenti membri sono obsoleti e non devono essere utilizzati nel nuovo codice:
- `PivotItem.GetPositionInSameParentNode()` è obsoleto. Utilizzare `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` per spostare un elemento all'interno del suo nodo genitore.
- `PivotItem.Move(int32_t offset, bool isSameParent)` è obsoleto. Utilizzare `PivotItem.Move(int32_t)` a parametro singolo per tutti gli altri spostamenti e `PivotTable.MoveItem(...)` per spostamenti all'interno di un nodo genitore.
- `PivotItem.GetIndex()` è obsoleto. Utilizzare `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` è obsoleto. Utilizzare `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un campo di stato o priorità è più leggibile in un ordine aziendale come **Alto, Medio, Basso**, che non è né alfabetico né basato sull'ordine dei dati di origine.
- Un report deve seguire una sequenza aziendale fissa, ad esempio i territori di vendita o i mesi nell'ordine dell'anno fiscale.
- Solo un elemento è fuori posto, come un nuovo elemento che dovrebbe trovarsi in cima o alla fine, e spostare quell'elemento è più efficiente rispetto all'ordinamento dell'intero campo.
- Due campi sono nidificati nell'area delle righe e gli elementi del campo interno necessitano di un ordine diverso all'interno di uno dei gruppi esterni.

## **Spostare un elemento di un offset relativo**
`PivotItem.Move(int32_t offset)` modifica la posizione di un elemento rispetto alla sua posizione attuale:
- Un offset negativo sposta l'elemento verso l'alto.
- Un offset positivo sposta l'elemento verso il basso.
- Un offset di `0` mantiene l'elemento nella sua posizione attuale.
- Se un offset spostasse l'elemento oltre la prima o l'ultima posizione, l'elemento si ferma a quel limite invece di generare un'eccezione.
Tutti gli esempi utilizzano i seguenti dati di origine. Ogni esempio è un programma completo e autonomo che include `Aspose.Cells.h` e utilizza lo spazio dei nomi `Aspose::Cells`, ricrea i dati di origine, crea la propria cartella di lavoro e tabella pivot, e non dipende da altri esempi.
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
2. Creare una tabella pivot direttamente assegnando il risultato di `worksheet.PivotTables.Add("=A1:C6", 1, 4)` a una variabile `PivotTable`.
3. Utilizzare `AddFieldToArea` per aggiungere `product` all'area delle righe e `amount` all'area dei dati, quindi chiamare `PivotTable.CalculateData()`.
4. Ottenere il campo `product` tramite `pivotTable.GetRowFields().Get(0)`.
5. Spostare `cherry` in cima con `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Spostare `banana` verso il basso di due posizioni con `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Chiamare nuovamente `PivotTable.CalculateData()` e leggere le etichette di riga renderizzate dall'intervallo della tabella pivot.
8. Stampare le etichette renderizzate e `productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. Salvare la cartella di lavoro come `outputManualSortByMove.xlsx`.
L'ordine degli elementi renderizzato è `cherry apple carrot potato banana`. La posizione basata su zero di `banana` è `4`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Impostare la posizione assoluta di un elemento**
`PivotItem.GetPosition()` e `PivotItem.SetPosition(int32_t)` leggono e scrivono la posizione basata su zero di un elemento tra tutti gli elementi del suo campo. Impostare una posizione sposta l'elemento a quella posizione, e gli elementi tra la vecchia e la nuova posizione si spostano di un'unità.
Un valore inferiore a `0` è considerato la prima posizione. Un valore oltre l'ultima posizione valida è considerato l'ultima posizione.
`PivotField.Items` elenca le didascalie degli elementi nel loro ordine corrente. `PivotField.OriginalItems` conserva l'ordine dei dati di origine, consentendo di confrontare le sequenze attuale e originale.
Utilizzare i seguenti passaggi per impostare le posizioni assolute degli elementi:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la tabella pivot.
2. Utilizzare `AddFieldToArea` per aggiungere `product` all'area delle righe e `amount` all'area dei dati, quindi calcolare la tabella pivot.
3. Ottenere il campo `product` e il suo elemento `cherry`.
4. Leggere e stampare la posizione iniziale di `cherry`, che è `4`.
5. Spostare `cherry` nella prima posizione con `cherry.SetPosition(0)`.
6. Spostare `apple` nell'ultima posizione con `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Chiamare `PivotTable.CalculateData()`.
8. Stampare l'ordine corrente degli elementi e l'ordine originale dei dati di origine.
9. Stampare la posizione finale di `cherry`.
10. Salvare la cartella di lavoro come `outputManualSortByPosition.xlsx`.
L'ordine corrente degli elementi è `cherry banana carrot potato apple`. L'ordine originale dei dati di origine rimane `apple banana carrot potato cherry`, e la posizione finale di `cherry` è `0`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Scambiare due elementi**
`PivotItemCollection.SwapItem(int index1, int index2)` scambia due elementi con una sola chiamata. È l'unico overload di `SwapItem`.
Entrambi gli argomenti sono posizioni basate su zero nell'ordine corrente del campo. Non si riferiscono agli indici nei dati di origine originali. Un indice fuori dalla collezione genera un'eccezione Aspose che non deriva da `std::exception`. Fornire lo stesso indice due volte mantiene l'ordine invariato.
Utilizzare i seguenti passaggi per scambiare gli elementi della tabella pivot:
1. Creare la cartella di lavoro, popolare i dati di esempio comuni e creare la tabella pivot con `product` nell'area delle righe e `amount` nell'area dei dati.
2. Calcolare la tabella pivot e ottenere `productField.GetPivotItems()` come `PivotItemCollection`.
3. Scambiare le posizioni `0` e `4`.
4. Scambiare le posizioni `1` e `3`.
5. Chiamare `PivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
6. Stampare le etichette renderizzate.
7. Salvare la cartella di lavoro come `outputManualSortBySwap.xlsx`.
L'ordine finale renderizzato è `cherry potato carrot banana apple`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Spostare un elemento all'interno del suo nodo genitore**
Quando più campi sono nidificati nell'area di riga o colonna, ogni elemento di un campo interno appartiene all'elemento genitore visualizzato sopra di esso. `PivotItem.Move(int32_t)` e `PivotItem.GetPosition()` contano le posizioni su tutti gli elementi del campo, indipendentemente dal nodo genitore. Di conseguenza, un offset relativo di `1` può saltare elementi appartenenti a un altro nodo.
Utilizzare `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` per ordinare gli elementi all'interno di un nodo genitore:
- `region` identifica l'area del campo ed è `PivotFieldType::Row` o `PivotFieldType::Column`.
- `nodes` è il percorso delle didascalie degli elementi dall'elemento esterno fino all'elemento da spostare.
- Un percorso come `fruit`, `cherry` identifica `cherry` all'interno del nodo `fruit`.
- Un percorso contenente una sola didascalia si riferisce a un elemento del campo esterno.
- Quando `absolute` è `true`, `offset` è la posizione target all'interno del nodo: `0` è la prima posizione, un valore negativo è l'ultima posizione, e un valore oltre l'ultimo fratello si ferma all'ultima posizione.
- Quando `absolute` è `false`, `offset` è un numero relativo di posizioni. Un valore negativo sposta l'elemento verso l'alto.
- L'elemento non lascia mai il suo nodo genitore.
- Un offset o una posizione target oltre il primo o l'ultimo fratello si ferma a quel limite.
- Se il percorso non identifica un elemento del campo specificato, l'ordine rimane invariato.
`PivotTable.MoveItem` è l'unico overload di questo metodo.
Utilizzare i seguenti passaggi per riordinare gli elementi all'interno di nodi di campo riga nidificati:
1. Creare la cartella di lavoro e popolare i dati di esempio comuni in `A1:C6`.
2. Creare la tabella pivot con `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Utilizzare `AddFieldToArea` per aggiungere `category` e poi `product` all'area delle righe, e aggiungere `amount` all'area dei dati.
4. Chiamare `PivotTable.CalculateData()`.
5. Spostare `cherry` nella prima posizione all'interno del nodo `fruit` con `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Spostare `potato` di una posizione verso l'alto all'interno del nodo `vegetable` con `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Spostare il nodo esterno `vegetable` stesso in cima con `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Chiamare `PivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
9. Stampare le etichette renderizzate.
10. Salvare la cartella di lavoro come `outputManualSortInNode.xlsx`.
11. Ricaricare quella cartella di lavoro con `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Ottenere la tabella pivot ricaricata, chiamare `CalculateData()`, leggere nuovamente le etichette e stamparle per dimostrare che l'ordine manuale sopravvive al salvataggio e al ricaricamento.
La sequenza delle etichette renderizzate prima e dopo il ricaricamento è `vegetable potato carrot fruit cherry apple banana`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Un ordine manuale si applica finché il campo non è ordinato automaticamente. La chiamata a `PivotField.SortBy(SortOrder::Ascending)` o `PivotField.SortBy(SortOrder::Descending)` sovrascrive l'ordine manuale. La chiamata a `PivotField.SortBy(SortOrder::Natural)` ritorna all'ordine manuale.
I campi colonna utilizzano le stesse chiamate `PivotTable.MoveItem` dei campi riga. Ad esempio, `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` sposta `Q2` prima dell'elemento che lo precede.
{{% /alert %}}

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/cpp/auto-sort-pivot-field/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/cpp/discrete-group-pivot-fields/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}