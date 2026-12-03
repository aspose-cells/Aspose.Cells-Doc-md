---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali generali di un campo dati o ai valori di una riga o colonna selezionata e come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, tabella pivot, ordinamento automatico, PivotField, sort_by, SortOrder, sort_setting, totale generale, tabella pivot di Excel
type: docs
weight: 110
url: /it/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine della sorgente. Aspose.Cells consente di ordinare automaticamente gli elementi di un campo pivot tramite i metodi `PivotField.sort_by`, che corrispondono alle opzioni **AutoSort** di una PivotTable di Excel:
- `PivotField.sort_by(SortOrder)` ordina gli elementi in base alle loro didascalie, ovvero mediante l'ordinamento per etichette.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` ordina gli elementi in base ai valori di un campo dati. Passare `None` come argomento `cell_name` per classificare gli elementi in base ai totali generali, oppure passare il nome di una cella all'interno di una colonna o riga di valori per classificarli esclusivamente in base alla colonna o riga selezionata.
- `PivotField.sort_setting` consente di rileggere la configurazione di ordinamento automatico applicata come oggetto `PivotFieldSortSetting`.
L'argomento `field_sorted_by` è l'indice in base zero del campo dati i cui valori determinano la classifica degli elementi: `0` indica il primo campo nell'area dei dati e `1` il secondo. `SortOrder` fornisce `ASCENDING`, `DESCENDING` e `NATURAL`, dove `NATURAL` mantiene gli elementi nell'ordine della sorgente.
Una volta applicato un ordinamento, chiamare `pivot_table.calculate_data()` affinché l'area renderizzata della PivotTable rifletta il nuovo ordine degli elementi. La raccolta `pivot_field.pivot_items` del campo stesso mantiene l'ordine della sorgente; vengono riordinati solo le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area pivot.

{{% alert color="primary" %}}
`PivotField.is_auto_sort`, `PivotField.is_ascend_sort`, `PivotField.auto_sort_field` e `PivotField.non_auto_sort_default` sono deprecati. Anche le varianti `sort_by(SortOrder, int)` a due argomenti e `sort_by(SortOrder, int, PivotLineType, str)` a quattro argomenti sono deprecate. Utilizzare invece i metodi `sort_by` a un argomento e a tre argomenti insieme a `PivotField.sort_setting`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una tabella pivot che elenca le regioni nell'ordine della sorgente è difficile da consultare. L'ordinamento alfabetico del campo riga per etichetta produce un ordine stabile e prevedibile.
- Un rapporto sulle vendite si legge meglio quando i migliori risultati compaiono per primi. L'ordinamento di un campo riga in base ai totali generali di un campo dati in ordine decrescente porta il totale più alto in cima.
- Quando una tabella pivot colloca un campo nell'area delle colonne, la classifica rilevante riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché ai totali generali.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione esistente di ordinamento automatico tramite `PivotField.sort_setting` senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.sort_by(SortOrder)` ordina gli elementi di un campo pivot in base alle loro didascalie. Quando viene applicato a un campo riga, le etichette delle righe compaiono in ordine alfabetico crescente dopo la chiamata a `pivot_table.calculate_data()`.
I dati di esempio contengono tre regioni in un ordine della sorgente non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo riga per etichetta:
1. Creare la tabella pivot di esempio con `worksheet.pivot_tables.add("=A1:C7", 1, 4)` e utilizzare direttamente l'oggetto `PivotTable` restituito.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare `pivot_table.calculate_data()` una volta affinché il corpo della tabella pivot esista.
4. Chiamare `region_field.sort_by(SortOrder.ASCENDING)` sul campo riga.
5. Chiamare nuovamente `pivot_table.calculate_data()` e leggere le etichette delle righe renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine della sorgente `West`, `East`, `North` all'ordine alfabetico illustrato di seguito.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
Se il campo contiene già una configurazione di ordinamento automatico basata sui valori, la chiamata a `sort_by(SortOrder)` a un argomento modifica solo la direzione di tale configurazione; non riporta il campo all'ordinamento per etichette. Controllare `PivotField.sort_setting.is_sort_by_labels` per confermare la modalità attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle loro didascalie. Quando `cell_name` è `None`, gli elementi vengono classificati in base ai totali generali del campo dati identificato da `field_sorted_by`.
I dati di esempio producono i totali regionali `West` con `60`, `East` con `70` e `North` con `80`. Un ordinamento decrescente in base ai totali generali sposta quindi `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo riga in base ai totali generali:
1. Creare la stessa tabella pivot di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare `pivot_table.calculate_data()` una volta affinché il corpo della tabella pivot esista.
3. Chiamare `region_field.sort_by(SortOrder.DESCENDING, 0, None)` affinché il campo dati all'indice `0` classifichi le regioni in base ai totali generali.
4. Chiamare nuovamente `pivot_table.calculate_data()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classifica riportata di seguito.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **Ordinamento in base a una riga o colonna selezionata**
La stessa variante a tre argomenti classifica gli elementi in base ai valori di una colonna o riga selezionata quando `cell_name` indica una cella all'interno di tale colonna o riga. Per un campo riga è possibile utilizzare qualsiasi cella della colonna dei valori,whether che sia una cella del corpo, una cella di totale generale o una cella di intestazione della colonna, poiché Aspose.Cells risolve la cella rispetto alla colonna; lo stesso vale per una riga di valori di un campo colonna. Gli esempi usano la cella di totale generale. Una cella esterna alle colonne dei valori, ad esempio una cella con etichetta di riga o una cella fuori dall'area pivot, causa l'eccezione `ArgumentOutOfRangeException`.
Nel campione, `quarter` è ora nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`; pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga dei totali generali è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella di totale generale della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo riga in base a una colonna selezionata:
1. Creare la tabella pivot di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare `pivot_table.calculate_data()` una volta affinché il corpo della tabella pivot esista.
3. Chiamare `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivot_table.calculate_data()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, quindi un ordinamento decrescente produce l'ordine riportato di seguito.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

Un campo colonna viene ordinato allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna dei totali generali è la colonna `H` e la riga `West` è la riga `4`, pertanto `H4` è la cella di totale generale della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, quindi un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.sort_setting` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I suoi membri indicano come il campo viene ordinato:
- `sort_type` restituisce la direzione `SortOrder`, ad esempio `SortOrder.ASCENDING` o `SortOrder.DESCENDING`. Un campo nuovo restituisce `SortOrder.NATURAL`, che mantiene gli elementi nell'ordine della sorgente.
- `is_sort_by_labels` restituisce `True` quando gli elementi vengono ordinati in base alle didascalie.
- `sort_by` restituisce l'indice in base zero del campo dati i cui valori determinano la classifica degli elementi, oppure `-1` quando il campo viene ordinato per etichette.
- `cell` restituisce il nome della cella che identifica la colonna o riga di valori selezionata, oppure `None` per gli ordinamenti per etichette e in base ai totali generali.
- `line_type_sorted_by` restituisce `PivotLineType.GRAND_TOTAL` quando gli elementi vengono classificati in base ai totali generali e `PivotLineType.REGULAR` quando vengono classificati in base a una riga o colonna selezionata. Anche un ordinamento per etichette restituisce `PivotLineType.GRAND_TOTAL`, quindi `is_sort_by_labels` è il membro che distingue le modalità.
- `is_simple_sort` restituisce `True` per un campo nuovo e rimane `True` dopo l'applicazione dei metodi `sort_by`.
Quando vengono stampati, i membri con valori di enumerazione restituiscono i rispettivi valori interi: `SortOrder.ASCENDING` è `0`, `SortOrder.DESCENDING` è `1`, `SortOrder.NATURAL` è `2`, `PivotLineType.REGULAR` è `0`, `PivotLineType.SUBTOTAL` è `1` e `PivotLineType.GRAND_TOTAL` è `2`. I numeri stampati nell'esempio seguente corrispondono a tali costanti.
La configurazione è archiviata con la tabella pivot e viene mantenuta dopo il salvataggio e il ricaricamento della cartella di lavoro.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **Articoli correlati**
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/python-net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/python-net/discrete-group-pivot-fields/)
- [Mostrare o filtrare i primi 10 in una tabella pivot](/cells/it/python-net/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}