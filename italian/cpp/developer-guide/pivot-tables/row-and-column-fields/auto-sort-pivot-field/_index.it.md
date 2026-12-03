---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali complessivi di un campo dati o ai valori di una riga o colonna selezionata e come leggere le impostazioni di ordinamento automatico con Aspose.Cells for C++.
keywords: Aspose.Cells for C++, tabella pivot, ordinamento automatico, PivotField, SortBy, SortOrder, SortSetting, totale complessivo, C++, tabella pivot di Excel
type: docs
weight: 110
url: /it/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine di origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot mediante i metodi `PivotField.SortBy`, che corrispondono alle opzioni **AutoSort** di una PivotTable di Excel:
- `PivotField.SortBy(SortOrder::Ascending)` ordina gli elementi in base alle rispettive didascalie, ovvero esegue l'ordinamento per etichetta.
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` ordina gli elementi in base ai valori di un campo dati. Passare `nullptr` come argomento `cellName` per classificare gli elementi in base ai totali complessivi oppure passare il nome di una cella all'interno di una colonna o riga di valori per classificarli esclusivamente in base a tale colonna o riga selezionata.
- `PivotField.GetSortSetting()` legge la configurazione di ordinamento automatico applicata e la restituisce sotto forma di oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice in base zero del campo dati i cui valori determinano la classificazione degli elementi, pertanto `0` fa riferimento al primo campo nell'area dei dati e `1` al secondo. `SortOrder` fornisce `SortOrder::Ascending`, `SortOrder::Descending` e `SortOrder::Natural`, dove `Natural` mantiene gli elementi nell'ordine di origine.
Dopo aver applicato un ordinamento, chiamare `PivotTable.CalculateData()` in modo che l'area della PivotTable renderizzata rifletta il nuovo ordine degli elementi. La raccolta `PivotField.GetPivotItems()` del campo stesso mantiene l'ordine di origine; vengono riordinati soltanto le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle dell'area pivot come vengono renderizzate.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`, `PivotField.IsAscendSort()`, `PivotField.GetAutoSortField()` e `PivotField.GetNonAutoSortDefault()` sono obsoleti. Sono obsoleti anche la variante a due argomenti `SortBy(SortOrder, int)` e la variante a quattro argomenti `SortBy(SortOrder, int, PivotLineType, String)`. Utilizzare invece le varianti a uno e tre argomenti di `SortBy` insieme a `PivotField.GetSortSetting()`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che elenca le regioni nell'ordine di origine è difficile da consultare. L'ordinamento alfabetico del campo riga in base all'etichetta produce un ordine stabile e prevedibile.
- Un report sulle vendite è più leggibile quando i migliori performer compaiono per primi. L'ordinamento di un campo riga in base ai totali complessivi di un campo dati in ordine decrescente sposta il totale più elevato in cima.
- Quando una PivotTable colloca un campo nell'area delle colonne, la classificazione più interessante riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché ai totali complessivi.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione esistente di ordinamento automatico tramite `PivotField.GetSortSetting()` senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.SortBy(SortOrder::Ascending)` ordina gli elementi di un campo pivot in base alle rispettive didascalie. Se applicato a un campo riga, le etichette delle righe vengono visualizzate in ordine alfabetico crescente dopo la chiamata a `PivotTable.CalculateData()`.
I dati di esempio contengono tre regioni in un ordine di origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo riga per etichetta:
1. Creare la PivotTable di esempio con `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` e utilizzare direttamente l'oggetto `PivotTable` restituito.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare `pivotTable.CalculateData()` una volta in modo che il corpo della tabella pivot esista.
4. Chiamare `regionField.SortBy(SortOrder::Ascending)` sul campo riga.
5. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette delle righe renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine di origine `West`, `East`, `North` all'ordine alfabetico riportato di seguito.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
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
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Se il campo dispone già di una configurazione di ordinamento automatico basata sui valori, la chiamata a un argomento `SortBy(SortOrder)` modifica soltanto la direzione di tale configurazione; non riporta il campo all'ordinamento per etichetta. Controllare `PivotField.GetSortSetting().GetIsSortByLabels()` per confermare quale modalità è attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle rispettive didascalie. Quando `cellName` è `nullptr`, gli elementi vengono classificati in base ai totali complessivi del campo dati identificato da `fieldSortedBy`.
I dati di esempio producono i totali regionali `West` con `60`, `East` con `70` e `North` con `80`. Di conseguenza, un ordinamento decrescente in base ai totali complessivi sposta `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo riga in base ai totali complessivi:
1. Creare la stessa PivotTable di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare `pivotTable.CalculateData()` una volta in modo che il corpo della tabella pivot esista.
3. Chiamare `regionField.SortBy(SortOrder::Descending, 0, nullptr)` affinché il campo dati all'indice `0` classifichi le regioni in base ai loro totali complessivi.
4. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classificazione riportata di seguito.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Ordinamento in base a una riga o colonna selezionata**
La stessa variante a tre argomenti classifica gli elementi in base ai valori di una singola colonna o riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Per un campo riga è possibile utilizzare qualsiasi cella della colonna dei valori, sia una cella del corpo, sia la cella del totale complessivo, sia la cella dell'intestazione di colonna, perché Aspose.Cells risolve la cella rispetto alla sua colonna; lo stesso vale per una riga di valori di un campo colonna. Gli esempi utilizzano la cella del totale complessivo. Una cella esterna alle colonne dei valori, come una cella dell'etichetta di riga o una cella esterna all'area pivot, provoca l'eccezione `ArgumentOutOfRangeException`.
Il campione ora colloca `quarter` nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`, pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga dei totali complessivi è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale complessivo della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo riga in base a una colonna selezionata:
1. Creare la PivotTable di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare `pivotTable.CalculateData()` una volta in modo che il corpo della tabella pivot esista.
3. Chiamare `regionField.SortBy(SortOrder::Descending, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, quindi un ordinamento decrescente produce l'ordine riportato di seguito.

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
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

Un campo colonna viene ordinato allo stesso modo, tranne che la cella selezionata identifica una riga. La colonna dei totali complessivi è la colonna `H` e la riga `West` è la riga `4`, pertanto `H4` è la cella del totale complessivo della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, quindi un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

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
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.GetSortSetting()` restituisce la configurazione di ordinamento automatico attualmente applicata al campo sotto forma di oggetto `PivotFieldSortSetting`. I suoi membri indicano il modo in cui il campo viene ordinato:
- `GetSortType()` restituisce la direzione `SortOrder`, come `SortOrder::Ascending` o `SortOrder::Descending`. Un campo nuovo restituisce `SortOrder::Natural`, che mantiene gli elementi nell'ordine di origine.
- `GetIsSortByLabels()` restituisce `true` quando gli elementi vengono ordinati in base alle rispettive didascalie.
- `GetSortBy()` restituisce l'indice in base zero del campo dati i cui valori determinano la classificazione degli elementi oppure `-1` quando il campo viene ordinato per etichette.
- `GetCell()` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata oppure `nullptr` per gli ordinamenti per etichette e in base ai totali complessivi.
- `GetLineTypeSortedBy()` restituisce `PivotLineType::GrandTotal` quando gli elementi vengono classificati in base ai totali complessivi e `PivotLineType::Regular` quando vengono classificati in base a una riga o colonna selezionata. Anche un ordinamento per etichette indica `PivotLineType::GrandTotal`, pertanto `GetIsSortByLabels()` è il membro che distingue le diverse modalità.
- `GetIsSimpleSort()` restituisce `true` per un campo nuovo e rimane `true` dopo l'applicazione dei metodi `SortBy`.
La configurazione viene archiviata con la PivotTable e viene conservata durante il salvataggio e il ricaricamento della cartella di lavoro.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/cpp/discrete-group-pivot-fields/)
- [Mostra o filtra i primi 10 in una tabella pivot](/cells/it/cpp/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}