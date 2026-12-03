---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scoprire come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali generali di un campo dati o ai valori di una riga o colonna selezionata e come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, tabella pivot, ordinamento automatico, PivotField, SortBy, SortOrder, SortSetting, totale generale, C#, tabella pivot di Excel
type: docs
weight: 110
url: /it/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine dell'origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot tramite i metodi `PivotField.SortBy`, che corrispondono alle opzioni **AutoSort** di una PivotTable di Excel:
- `PivotField.SortBy(SortOrder)` ordina gli elementi in base alle rispettive didascalie, ovvero tramite l'ordinamento per etichette.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` ordina gli elementi in base ai valori di un campo dati. Passare `null` come argomento `cellName` per classificare gli elementi in base ai totali generali, oppure passare il nome di una cella all'interno di una colonna di valori o di una riga di valori per classificarli esclusivamente in base alla colonna o alla riga selezionata.
- `PivotField.SortSetting` rilegge la configurazione di ordinamento automatico applicata e la restituisce come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice in base zero del campo dati i cui valori determinano la classificazione degli elementi, pertanto `0` indica il primo campo nell'area dei dati e `1` il secondo. `SortOrder` fornisce `Ascending`, `Descending` e `Natural`, dove `Natural` mantiene gli elementi nell'ordine dell'origine.
Dopo l'applicazione di un ordinamento, chiamare `PivotTable.CalculateData()` affinché l'area della PivotTable renderizzata rifletta il nuovo ordine degli elementi. La raccolta `PivotItems` del campo stesso mantiene l'ordine dell'origine; vengono riordinate solo le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area pivot.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` e `PivotField.NonAutoSortDefault` sono deprecati. Anche la variante `SortBy(SortOrder, int)` a due argomenti e la variante `SortBy(SortOrder, int, PivotLineType, string)` a quattro argomenti sono deprecate. Utilizzare invece i metodi `SortBy` a uno e a tre argomenti insieme a `PivotField.SortSetting`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che elenca le regioni nell'ordine dell'origine è difficile da consultare. L'ordinamento alfabetico del campo di riga in base all'etichetta produce un ordine stabile e prevedibile.
- Un rapporto sulle vendite si legge meglio quando i risultati migliori compaiono per primi. L'ordinamento di un campo di riga in base ai totali generali di un campo dati in ordine decrescente sposta il totale più alto in cima.
- Quando una PivotTable colloca un campo nell'area delle colonne, la classificazione di interesse riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o a una colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché ai totali generali.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `PivotField.SortSetting` senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.SortBy(SortOrder)` ordina gli elementi di un campo pivot in base alle loro didascalie. Applicato a un campo di riga, le etichette di riga vengono visualizzate in ordine alfabetico crescente dopo la chiamata a `PivotTable.CalculateData()`.
I dati di esempio contengono tre regioni in un ordine di origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo di riga per etichetta:
1. Creare la PivotTable di esempio con `worksheet.PivotTables.Add("=A1:C7", 1, 4)` e utilizzare direttamente la `PivotTable` restituita.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare una volta `pivotTable.CalculateData()` affinché il corpo della tabella pivot esista.
4. Chiamare `regionField.SortBy(SortOrder.Ascending)` sul campo di riga.
5. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine di origine `West`, `East`, `North` all'ordine alfabetico mostrato di seguito.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Se il campo dispone già di una configurazione di ordinamento automatico basata sui valori, la chiamata a `SortBy(SortOrder)` con un argomento modifica soltanto la direzione di tale configurazione; non riporta il campo all'ordinamento per etichette. Controllare `PivotField.SortSetting.IsSortByLabels` per confermare la modalità attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle didascalie. Quando `cellName` è `null`, gli elementi vengono classificati in base ai totali generali del campo dati identificato da `fieldSortedBy`.
I dati di esempio producono i totali regionali `West` con `60`, `East` con `70` e `North` con `80`. Di conseguenza, un ordinamento decrescente in base ai totali generali sposta `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo di riga in base ai totali generali:
1. Creare la stessa PivotTable di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare una volta `pivotTable.CalculateData()` affinché il corpo della tabella pivot esista.
3. Chiamare `regionField.SortBy(SortOrder.Descending, 0, null)` in modo che il campo dati all'indice `0` classifichi le regioni in base ai totali generali.
4. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classificazione seguente.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordinamento in base a una riga o colonna selezionata**
La stessa variante a tre argomenti classifica gli elementi in base ai valori di una colonna o di una riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Per un campo di riga, è possibile utilizzare qualsiasi cella della colonna dei valori, indipendentemente dal fatto che sia una cella del corpo, la cella del totale generale o la cella dell'intestazione di colonna, perché Aspose.Cells determina la colonna corrispondente alla cella; lo stesso vale per una riga di valori quando il campo è di colonna. Gli esempi utilizzano la cella del totale generale. Una cella esterna alle colonne dei valori, ad esempio una cella dell'etichetta di riga o una cella esterna all'area della tabella pivot, genera l'eccezione `ArgumentOutOfRangeException`.
Nell'esempio, il campo `quarter` è ora posizionato nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`; pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga del totale generale è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale generale della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Creare la PivotTable di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare una volta `pivotTable.CalculateData()` affinché il corpo della tabella pivot esista.
3. Chiamare `regionField.SortBy(SortOrder.Descending, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette di riga renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, pertanto un ordinamento decrescente produce l'ordine seguente.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo di colonna viene ordinato allo stesso modo, tranne per il fatto che la cella selezionata identifica una riga. La colonna del totale generale è la colonna `H` e la riga `West` è la riga `4`, pertanto `H4` è la cella del totale generale della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, quindi un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.SortSetting` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I suoi membri indicano come viene ordinato il campo:
- `SortType` restituisce la direzione `SortOrder`, ad esempio `Ascending` o `Descending`. Un nuovo campo restituisce `Natural`, che mantiene gli elementi nell'ordine di origine.
- `IsSortByLabels` restituisce `true` quando gli elementi vengono ordinati in base alle didascalie.
- `SortBy` restituisce l'indice in base zero del campo dati i cui valori determinano la classificazione degli elementi, oppure `-1` quando il campo viene ordinato per etichette.
- `Cell` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata, oppure `null` per gli ordinamenti per etichette e in base ai totali generali.
- `LineTypeSortedBy` restituisce `GrandTotal` quando gli elementi vengono classificati in base ai totali generali e `Regular` quando vengono classificati in base a una riga o colonna selezionata. Anche un ordinamento per etichette restituisce `GrandTotal`, quindi `IsSortByLabels` è il membro che distingue le modalità.
- `IsSimpleSort` restituisce `true` per un nuovo campo e rimane `true` dopo l'applicazione dei metodi `SortBy`.
La configurazione viene memorizzata con la PivotTable e permane dopo il salvataggio e il ricaricamento della cartella di lavoro.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/net/discrete-group-pivot-fields/)
- [Mostra o filtra i primi 10 nella tabella pivot](/cells/it/net/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}