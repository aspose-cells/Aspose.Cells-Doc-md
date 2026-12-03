---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scopri come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for C++.
keywords: Aspose.Cells, C++, tabella pivot, espandere, comprimere, PivotItem, PivotField, ShowDrill, IsDetailHidden, tabella pivot di Excel
type: docs
weight: 100
url: /it/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Una PivotTable con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura che contiene un campo `category` esterno e un campo `product` interno, ogni elemento di categoria contiene al proprio interno i corrispondenti elementi di prodotto.
Aspose.Cells fornisce tre controlli distinti per gestire questa struttura:
- `PivotItem.GetIsDetailHidden()` e `PivotItem.SetIsDetailHidden(bool)` controllano lo stato di espansione o compressione di un singolo elemento pivot.
- `PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` controllano i dettagli di tutti gli elementi di un campo.
- `PivotTable.GetShowDrill()` e `PivotTable.SetShowDrill(bool)` controllano se i pulsanti `+` e `-` di espansione e compressione vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono due aspetti distinti. La chiamata a `SetShowDrill(false)` nasconde i pulsanti di espansione/compressione, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` sono metodi senza parametri e devono essere chiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che contiene due o più campi nell'area delle righe, come `category` e `product`, visualizza ogni elemento di categoria esterno con i rispettivi elementi di prodotto al di sotto.
- Le strutture di grandi dimensioni possono diventare difficili da esaminare. La compressione degli elementi selezionati produce un rapporto incentrato sul riepilogo, consentendo però agli utenti di espandere gli elementi rilevanti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.SetIsDetailHidden(bool)`, il controllo a livello di campo tramite `PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` e la visibilità dei pulsanti di espansione/compressione tramite `PivotTable.SetShowDrill(bool)`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.GetIsDetailHidden()` restituisce lo stato di espansione o compressione di un elemento, mentre `PivotItem.SetIsDetailHidden(bool)` lo modifica. Impostare il valore su `true` per comprimere un elemento e nascondere le righe fornite dal campo riga interno. Impostarlo su `false` per espandere l'elemento e visualizzare nuovamente queste righe.
La struttura dell'esempio usa `category` come campo riga esterno e `product` come campo riga interno. Recuperare l'elemento `fruit` tramite la raccolta `PivotItemCollection` restituita da `PivotField.GetPivotItems()`, ad esempio `field.GetPivotItems().Get("fruit")`.
Utilizzare la seguente sequenza per controllare un singolo elemento:
1. Creare la PivotTable dell'esempio con `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` e utilizzare direttamente la PivotTable restituita.
2. Aggiungere prima `category` all'area delle righe, quindi `product` all'area delle righe. Aggiungere `amount` all'area dei dati.
3. Ottenere il `PivotField` relativo a `category` dalla raccolta dei campi riga della PivotTable con `pivotTable.GetRowFields().Get("category")`.
4. Chiamare `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` per comprimere solo l'elemento `fruit`.
5. Chiamare `pivotTable.CalculateData()` per aggiornare il layout renderizzato della PivotTable.
6. Leggere nuovamente `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` e verificare che il suo valore sia `true`.
7. Salvare la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere successivamente lo stesso elemento, chiamare `SetIsDetailHidden(false)` e chiamare nuovamente `pivotTable.CalculateData()`.
Il layout previsto prima della compressione di `fruit` è:
- `fruit` ha un subtotale di `105` e mostra `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e mostra `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso solo `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane pari a `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.HideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.ShowAllDetails()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi non accettano argomenti.
Applicare l'operazione al campo esterno `category` in modo che i dettagli del campo interno `product` al di sotto di ciascuna categoria vengano compressi o espansi. Chiamare `pivotTable.CalculateData()` dopo ogni operazione per aggiornare il layout renderizzato.
Utilizzare la seguente sequenza per controllare un intero campo:
1. Creare la stessa PivotTable dell'esempio, con `category` e `product` nell'area delle righe in questo ordine e `amount` nell'area dei dati.
2. Ottenere il `PivotField` relativo a `category` dalla raccolta dei campi riga con `pivotTable.GetRowFields().Get("category")`.
3. Chiamare `categoryField.HideAllDetails()` senza argomenti.
4. Chiamare `pivotTable.CalculateData()`.
5. Confermare che rimangano soltanto `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `categoryField.ShowAllDetails()` senza argomenti.
7. Chiamare nuovamente `pivotTable.CalculateData()`.
8. Confermare che la struttura completa sia ripristinata.
9. Salvare la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.GetShowDrill()` e `PivotTable.SetShowDrill(bool)` consentono di accedere a una proprietà `bool` il cui valore predefinito è `true`. La proprietà corrisponde all'opzione **Mostra pulsanti di espansione/compressione** di Excel nelle opzioni della PivotTable.
Chiamare `SetShowDrill(false)` per nascondere i pulsanti `+` e `-` di espansione/compressione accanto alle etichette di riga. La proprietà viene memorizzata nella definizione della PivotTable come attributo `showDrill` e viene conservata dopo il salvataggio e il ricaricamento della cartella di lavoro.
`ShowDrill` controlla soltanto la visibilità dei pulsanti e non modifica quali elementi pivot siano espansi o compressi. Non confonderlo con `EnableDrilldown`, a cui si accede tramite `PivotTable.GetEnableDrilldown()` e `PivotTable.SetEnableDrilldown(bool)` e che controlla l'approfondimento con doppio clic verso le righe di origine anziché la visualizzazione dei controlli di espansione della struttura.
Utilizzare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga conservata:
1. Creare la stessa PivotTable dell'esempio, con `category` e `product` nell'area delle righe in questo ordine e `amount` nell'area dei dati.
2. Confermare che il valore restituito da `GetShowDrill()` per la nuova PivotTable sia `true`.
3. Chiamare `pivotTable.SetShowDrill(false)` senza modificare `EnableDrilldown`.
4. Chiamare `pivotTable.CalculateData()` per aggiornare il layout della PivotTable.
5. Salvare la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riaprire la cartella di lavoro salvata, esaminare la prima PivotTable del primo foglio di lavoro e verificare che `GetShowDrill()` rimanga `false`.
I pulsanti `+` e `-` non vengono più visualizzati accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura espansa predefinita rimane espansa.

```cpp
#include "Aspose.Cells.h"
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/cpp/discrete-group-pivot-fields/)
- [Visualizza o filtra i primi 10 nella tabella pivot](/cells/it/cpp/top-10-show-or-filter-in-pivot-table/)
- [Aggiorna la tabella pivot](/cells/it/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}