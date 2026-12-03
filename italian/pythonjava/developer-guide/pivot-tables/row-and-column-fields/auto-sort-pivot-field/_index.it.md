---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali generali di un campo dati o ai valori di una riga o colonna selezionata, e come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Python via Java, tabella pivot, ordinamento automatico, PivotField, sortBy, SortOrderType, getSortSetting, totale generale, Python, tabella pivot di Excel
type: docs
weight: 110
url: /it/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine dell'origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot tramite i metodi `PivotField.sortBy`, che corrispondono alle opzioni **AutoSort** di una tabella pivot di Excel:
- `PivotField.sortBy(SortOrderType)` ordina gli elementi in base alle rispettive didascalie, ovvero mediante l'ordinamento per etichette.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` ordina gli elementi in base ai valori di un campo dati. Passare `None` come argomento `cellName` per classificare gli elementi in base ai totali generali, oppure passare il nome di una cella all'interno di una colonna o riga di valori per classificarli in base soltanto alla colonna o alla riga selezionata.
- `PivotField.getSortSetting()` rilegge la configurazione di ordinamento automatico applicata come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice a base zero del campo dati i cui valori determinano la classificazione degli elementi: `0` fa riferimento al primo campo nell'area dei dati e `1` al secondo. `SortOrderType` fornisce `ASCENDING`, `DESCENDING` e `NATURAL`, dove `NATURAL` mantiene gli elementi nell'ordine dell'origine.
Dopo aver applicato un ordinamento, chiamare `PivotTable.calculateData()` affinché l'area renderizzata della tabella pivot rifletta il nuovo ordine degli elementi. La raccolta `PivotField.getPivotItems()` del campo stesso mantiene l'ordine dell'origine; vengono riordinati soltanto le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area della tabella pivot.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` e `PivotField.getNonAutoSortDefault()` sono deprecati. Anche l'overload a due argomenti `sortBy(SortOrderType, int)` e l'overload a quattro argomenti `sortBy(SortOrderType, int, PivotLineType, String)` sono deprecati. Utilizzare invece i metodi `sortBy` a uno e a tre argomenti insieme a `PivotField.getSortSetting()`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una tabella pivot che elenca le regioni nell'ordine dell'origine è difficile da consultare. L'ordinamento alfabetico del campo di riga in base all'etichetta produce un ordine stabile e prevedibile.
- Un rapporto sulle vendite si consulta meglio quando i risultati migliori compaiono per primi. L'ordinamento di un campo di riga in base ai totali generali di un campo dati, in ordine decrescente, porta il totale più alto in cima.
- Quando una tabella pivot colloca un campo nell'area delle colonne, la classificazione più utile riguarda spesso una sola riga, ad esempio i dati di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché ai totali generali.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `PivotField.getSortSetting()`, senza dover riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.sortBy(SortOrderType)` ordina gli elementi di un campo pivot in base alle rispettive didascalie. Quando applicato a un campo di riga, le etichette delle righe vengono visualizzate in ordine alfabetico crescente dopo la chiamata a `PivotTable.calculateData()`.
I dati di esempio contengono tre regioni in un ordine dell'origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo di riga in base all'etichetta:
1. Creare la tabella pivot di esempio con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` e utilizzare direttamente l'oggetto `PivotTable` restituito.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare una volta `pivotTable.calculateData()` in modo che il corpo della tabella pivot venga creato.
4. Chiamare `regionField.sortBy(SortOrderType.ASCENDING)` sul campo di riga.
5. Chiamare di nuovo `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine dell'origine `West`, `East`, `North` all'ordine alfabetico mostrato di seguito.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Se il campo è già associato a una configurazione di ordinamento automatico basata sui valori, la chiamata a un argomento `sortBy(SortOrderType)` modifica soltanto la direzione di tale configurazione; non riporta il campo alla modalità di ordinamento per etichette. Controllare `PivotField.getSortSetting().isSortByLabels()` per confermare quale modalità è attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle didascalie. Quando `cellName` è `None`, gli elementi vengono classificati in base ai totali generali del campo dati identificato da `fieldSortedBy`.
I dati di esempio producono i totali regionali `60` per `West`, `70` per `East` e `80` per `North`. Pertanto, un ordinamento decrescente in base ai totali generali porta `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo di riga in base ai totali generali:
1. Creare la stessa tabella pivot di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare una volta `pivotTable.calculateData()` in modo che il corpo della tabella pivot venga creato.
3. Chiamare `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` in modo che il campo dati all'indice `0` classifichi le regioni in base ai totali generali.
4. Chiamare di nuovo `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classifica seguente.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Ordinamento in base a una riga o colonna selezionata**
Lo stesso overload a tre argomenti classifica gli elementi in base ai valori di una colonna o riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Per un campo di riga è possibile utilizzare una qualsiasi cella della colonna dei valori, che si tratti di una cella del corpo, della cella del totale generale o della cella dell'intestazione di colonna, poiché Aspose.Cells determina la colonna a cui appartiene la cella; lo stesso vale per una riga di valori quando si tratta di un campo di colonna. Gli esempi utilizzano la cella del totale generale. Una cella esterna alle colonne dei valori, quale una cella con etichetta di riga o una cella esterna all'area della tabella pivot, causa l'eccezione `IllegalArgumentException`.
Nel campione, `quarter` viene ora collocato nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`; pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga del totale generale è la `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale generale della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Creare la tabella pivot di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare una volta `pivotTable.calculateData()` in modo che il corpo della tabella pivot venga creato.
3. Chiamare `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare di nuovo `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `60` per `East`, `50` per `North` e `20` per `West`; un ordinamento decrescente produce quindi l'ordine seguente.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Un campo di colonna viene ordinato allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna del totale generale è la `H` e la riga `West` è la `4`, pertanto `H4` è la cella del totale generale della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, perciò un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.getSortSetting()` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I suoi membri indicano come viene ordinato il campo:
- `getSortType()` restituisce la direzione `SortOrderType`, ad esempio `ASCENDING` o `DESCENDING`. Un campo nuovo segnala `NATURAL`, che mantiene gli elementi nell'ordine dell'origine.
- `isSortByLabels()` restituisce `True` quando gli elementi vengono ordinati in base alle didascalie.
- `getSortBy()` restituisce l'indice a base zero del campo dati i cui valori determinano la classificazione degli elementi, oppure `-1` quando il campo viene ordinato in base alle etichette.
- `getCell()` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata, oppure `None` per gli ordinamenti per etichette e per totali generali.
- `getLineTypeSortedBy()` restituisce `PivotLineType.GRAND_TOTAL` quando gli elementi vengono classificati in base ai totali generali e `PivotLineType.REGULAR` quando vengono classificati in base a una riga o colonna selezionata. Anche un ordinamento per etichette segnala `PivotLineType.GRAND_TOTAL`, pertanto `isSortByLabels()` è il membro che distingue le modalità.
- `isSimpleSort()` restituisce `True` per un campo nuovo e continua a restituire `True` dopo l'applicazione dei metodi `sortBy`.
La configurazione viene memorizzata con il `PivotTable` e viene conservata durante il salvataggio e il ricaricamento della cartella di lavoro.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/python-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/python-java/discrete-group-pivot-fields/)
- [Mostrare o filtrare i primi 10 in una tabella pivot](/cells/it/python-java/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}