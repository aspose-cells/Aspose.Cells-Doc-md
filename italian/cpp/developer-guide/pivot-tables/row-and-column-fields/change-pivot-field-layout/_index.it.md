---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati di una tabella pivot con Aspose.Cells for C++, utilizzando i formati struttura, compatto e tabellare e configurando i subtotali della tabella pivot.
keywords: Aspose.Cells, C++, tabella pivot, campo pivot, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, formato struttura, formato compatto, formato tabellare, subtotali
type: docs
weight: 130
url: /it/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono posizionati nell'area di riga di una tabella pivot, ad esempio con `region` come campo esterno e `quarter` come campo interno, gli elementi del campo interno sono annidati sotto gli elementi del campo esterno. I valori predefiniti e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for C++ 26.11.
Aspose.Cells controlla questo annidamento mediante tre impostazioni `bool` accessibili in lettura e scrittura del `PivotField` esterno. Queste impostazioni corrispondono alle seguenti opzioni della scheda **Layout e stampa** nella finestra di dialogo Impostazioni campo di Excel:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Mostra le etichette degli elementi in formato struttura**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Visualizza le etichette del campo successivo nella stessa colonna (formato compatto)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Mostra i subtotali all'inizio del gruppo**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - Il metodo getter restituisce il valore `bool` corrente.
  - L'impostazione ha come valore predefinito `true` in una tabella pivot appena creata.
  - La chiamata a `SetShowInOutlineForm(false)` disattiva il layout in formato struttura e produce il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta del campo esterno; l'etichetta del campo esterno non viene ripetuta nelle successive righe di dettaglio e ogni gruppo termina con una riga di subtotale separata, come `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - Il metodo getter restituisce il valore `bool` corrente.
  - L'impostazione ha come valore predefinito `true` in una tabella pivot appena creata.
  - Mentre `GetShowInCompactForm()` restituisce `true`, le etichette del campo annidato vengono visualizzate nella stessa colonna delle etichette del campo esterno.
  - La chiamata a `SetShowInCompactForm(false)` assegna al campo annidato una colonna separata, producendo la visualizzazione non compatta del layout in formato struttura.
  - Il formato compatto è una modalità secondaria del layout in formato struttura. Pertanto, `GetShowInCompactForm()` influisce sulla visualizzazione solo se `GetShowInOutlineForm()` restituisce `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - Il metodo getter restituisce il valore `bool` corrente.
  - L'impostazione ha come valore predefinito `true` in una tabella pivot appena creata.
  - Quando `GetShowSubtotalAtTop()` restituisce `true`, il subtotale di un elemento del campo esterno compare sulla riga dell'elemento stesso, all'inizio del gruppo.
  - La chiamata a `SetShowSubtotalAtTop(false)` colloca il subtotale dopo le righe di dettaglio del gruppo, in una riga separata con l'etichetta costituita dal nome dell'elemento seguito dalla parola `Total`, come `West Total`.

{{% alert color="primary" %}}
Le tre impostazioni interagiscono tra loro. `GetShowInCompactForm()` influisce sulla visualizzazione solo mentre `GetShowInOutlineForm()` restituisce `true`; inoltre, il layout tabellare prodotto da `SetShowInOutlineForm(false)` mostra le righe di subtotale sotto i rispettivi gruppi, indipendentemente dal valore restituito da `GetShowSubtotalAtTop()`.
{{% /alert %}}

Applicare queste impostazioni al campo di riga esterno, cioè il campo i cui elementi contengono il campo annidato. Dopo aver modificato un'impostazione, richiamare `PivotTable.CalculateData()` affinché l'intervallo renderizzato della tabella pivot rifletta il nuovo layout. I valori delle impostazioni vengono memorizzati nella definizione della tabella pivot e conservati durante il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells offre inoltre le seguenti scorciatoie senza parametri per l'intera tabella pivot:
- `PivotTable.ShowInCompactForm()` imposta `SetShowInOutlineForm(true)` e `SetShowInCompactForm(true)` su ogni campo di riga.
- `PivotTable.ShowInOutlineForm()` imposta `SetShowInOutlineForm(true)` e `SetShowInCompactForm(false)` su ogni campo di riga.
- `PivotTable.ShowInTabularForm()` imposta `SetShowInOutlineForm(false)` e `SetShowInCompactForm(false)` su ogni campo di riga.
`ShowInTabularForm()` è un metodo di `PivotTable`. Per un singolo campo, richiamare `SetShowInOutlineForm(false)` su quel campo per utilizzare il layout tabellare.

## **Possibili scenari di utilizzo**
- **Riduzione della larghezza orizzontale:** Un report con diversi campi di riga annidati diventa più largo nel layout in formato struttura, poiché ogni campo occupa una colonna. Il formato compatto riunisce le etichette di riga in un'unica colonna e riduce lo spazio orizzontale necessario.
- **Creazione di un elenco tabellare:** Alcuni utenti preferiscono un elenco in cui ogni gruppo inizia con l'etichetta del campo esterno e il primo elemento interno affiancati, prosegue con le restanti righe di dettaglio e termina con una riga di subtotale separata. Disattivando il layout in formato struttura si ottiene questo risultato.
- **Creazione di report in stile contabile:** Un report contabile può richiedere che ogni subtotale sia collocato dopo le righe di dettaglio del proprio gruppo. La chiamata a `SetShowSubtotalAtTop(false)` sposta ogni subtotale in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.GetShowInCompactForm()` controlla se le etichette del campo annidato condividono la colonna del campo esterno. Una tabella pivot creata con Aspose.Cells si presenta inizialmente nel formato compatto.
1. Creare la cartella di lavoro di esempio e la tabella pivot.
2. Aggiungere `region` e quindi `quarter` all'area di riga, aggiungere `sales` all'area dei dati e richiamare `CalculateData()`.
3. Leggere il layout compatto predefinito dalle celle renderizzate.
4. Richiamare `SetShowInCompactForm(false)` su `pivotTable.GetRowFields().Get(0)`, quindi richiamare nuovamente `CalculateData()`.
5. Leggere il layout in formato struttura e salvare la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del trimestre condivide la colonna E con le etichette delle regioni, mentre i valori occupano la colonna F.
- L'area renderizzata della tabella pivot occupa `E2:F12`.
Dopo aver richiamato `SetShowInCompactForm(false)`, le etichette annidate passano a una colonna separata mentre il layout in formato struttura rimane attivo. Il layout risultante è il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F, mentre i valori occupano la colonna G.
- L'area renderizzata della tabella pivot occupa ora l'intervallo `E2:G12`.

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
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Disattivare il layout in formato struttura**
`PivotField.GetShowInOutlineForm()` controlla se il campo utilizza il layout in formato struttura. La chiamata a `SetShowInOutlineForm(false)` disattiva questo layout e produce una disposizione tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta del campo esterno.
- L'etichetta del campo esterno non viene ripetuta nelle successive righe di dettaglio del gruppo.
- Ogni gruppo termina con una riga di subtotale separata.
- `GetShowInCompactForm()` non ha alcun effetto mentre `GetShowInOutlineForm()` restituisce `false`, quindi l'esempio lo mantiene al valore predefinito.
1. Creare la stessa tabella pivot di esempio da zero.
2. Richiamare `SetShowInOutlineForm(false)` su `pivotTable.GetRowFields().Get(0)` e richiamare `CalculateData()`.
3. Leggere il layout tabellare dalle celle renderizzate.
4. Salvare la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo West occupa le righe 3–5:
- `E3` contiene `West`, `F3` contiene `Q1` e `G3` contiene `40`.
- `F4` contiene `Q2` e `G4` contiene `20`. L'etichetta della regione non è presente nella riga 4.
- `E5` contiene `West Total` e `G5` contiene `60`.
Il gruppo East occupa le righe 6–8:
- `E6` contiene `East`, `F6` contiene `Q1` e `G6` contiene `10`.
- `F7` contiene `Q2` e `G7` contiene `60`.
- `E8` contiene `East Total` e `G8` contiene `70`.
Il gruppo North occupa le righe 9–11:
- `E9` contiene `North`, `F9` contiene `Q1` e `G9` contiene `30`.
- `F10` contiene `Q2` e `G10` contiene `50`.
- `E11` contiene `North Total` e `G11` contiene `80`.
`E12` contiene `Grand Total` e `G12` contiene `210`. Le righe di subtotale separate compaiono sotto i rispettivi gruppi in questo layout, indipendentemente dal valore restituito da `GetShowSubtotalAtTop()`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.GetShowSubtotalAtTop()` controlla la posizione del subtotale di un elemento del campo esterno. Nel layout compatto predefinito, `GetShowSubtotalAtTop()` restituisce `true` e il subtotale di una regione compare sulla riga della regione stessa, all'inizio del gruppo. Quando viene richiamato `SetShowSubtotalAtTop(false)`, la riga della regione conserva l'etichetta ma non riporta alcun valore; le righe di dettaglio seguono quella riga e una riga separata, come `West Total`, chiude il gruppo.
1. Creare la tabella pivot di esempio da zero e richiamare `CalculateData()`.
2. Stampare `regionField.GetShowSubtotalAtTop()` e leggere `F3` per mostrare il layout predefinito con i subtotali in alto.
3. Richiamare `regionField.SetShowSubtotalAtTop(false)` e richiamare nuovamente `CalculateData()`.
4. Leggere il nuovo layout e salvare la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricaricare la cartella di lavoro salvata, ottenere di nuovo `pivotTable.GetRowFields().Get(0)` dalla tabella pivot ricaricata e richiamare `GetShowSubtotalAtTop()` per mostrare che l'impostazione è memorizzata nella tabella pivot.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` contiene `West` e `F3` contiene `60`.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- `E3` rimane `West`, ma la cella `F3` è vuota.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `West Total` e `F6` contiene `60`.
- Il gruppo East occupa le righe 7–10 e termina con `East Total` e `70` nella riga 10.
- Il gruppo North occupa le righe 11–14 e termina con `North Total` e `80` nella riga 14.
- `E15` contiene `Grand Total` e `F15` contiene `210`.
Le righe di subtotale separate si trovano in fondo a ogni gruppo. L'area della tabella pivot cresce di tre righe, poiché ciascuno dei tre gruppi regionali ottiene una riga di subtotale separata.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/cpp/auto-sort-pivot-field/)
- [Ordinamento manuale del campo pivot](/cells/it/cpp/manual-sort-pivot-field/)
- [Espansione e compressione degli elementi del campo pivot](/cells/it/cpp/expand-and-collapse-pivot-field-items/)
- [Raggruppamento dei campi pivot nella tabella pivot](/cells/it/cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi del campo pivot](/cells/it/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}