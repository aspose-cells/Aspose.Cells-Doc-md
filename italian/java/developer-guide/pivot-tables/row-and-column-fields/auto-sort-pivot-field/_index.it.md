---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali generali di un campo dati o ai valori di una riga o colonna selezionata e come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for Java.
keywords: Aspose.Cells, Java, tabella pivot, ordinamento automatico, PivotField, sortBy, SortOrder, SortSetting, totale generale, tabella pivot di Excel
type: docs
weight: 110
url: /it/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine di origine. Aspose.Cells consente di ordinare automaticamente gli elementi di un campo pivot mediante i metodi `PivotField.sortBy`, che corrispondono alle opzioni **AutoSort** di una tabella pivot di Excel:
- `PivotField.sortBy(SortOrder)` ordina gli elementi in base alle rispettive didascalie, ovvero tramite l'ordinamento per etichette.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ordina gli elementi in base ai valori di un campo dati. Passare `null` come argomento `cellName` per classificare gli elementi in base ai totali generali oppure il nome di una cella all'interno di una colonna o di una riga di valori per classificarli esclusivamente in base alla colonna o alla riga selezionata.
- `PivotField.getSortSetting()` rilegge la configurazione di ordinamento automatico applicata come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice in base zero del campo dati i cui valori determinano la classificazione degli elementi, pertanto `0` fa riferimento al primo campo nell'area dei dati e `1` al secondo. `SortOrder` fornisce `ASCENDING`, `DESCENDING` e `NATURAL`, dove `NATURAL` mantiene gli elementi nell'ordine di origine.
Dopo aver applicato un ordinamento, chiamare `PivotTable.calculateData()` affinché l'area della tabella pivot renderizzata rifletta il nuovo ordine degli elementi. La raccolta `PivotField.getPivotItems()` del campo mantiene l'ordine di origine; vengono riordinate soltanto le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area pivot.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` e `PivotField.getNonAutoSortDefault()` sono deprecati. Sono deprecati anche la variante `sortBy(SortOrder, int)` a due argomenti e la variante `sortBy(SortOrder, int, PivotLineType, String)` a quattro argomenti. Utilizzare invece i metodi `sortBy` a uno e tre argomenti insieme a `PivotField.getSortSetting()`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una tabella pivot che elenca le regioni nell'ordine di origine è difficile da consultare. L'ordinamento del campo di riga in modo alfabetico in base all'etichetta produce un ordine stabile e prevedibile.
- Un report sulle vendite è più leggibile quando i risultati migliori compaiono per primi. L'ordinamento di un campo di riga in modo decrescente in base ai totali generali di un campo dati sposta il totale più elevato in cima.
- Quando una tabella pivot colloca un campo nell'area delle colonne, la classificazione rilevante riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o a una colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché in base ai totali generali.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `PivotField.getSortSetting()` senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.sortBy(SortOrder)` ordina gli elementi di un campo pivot in base alle rispettive didascalie. Quando viene applicato a un campo di riga, le etichette delle righe vengono visualizzate in ordine alfabetico crescente dopo la chiamata a `PivotTable.calculateData()`.
I dati di esempio contengono tre regioni in un ordine di origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo di riga in base all'etichetta:
1. Creare la tabella pivot di esempio con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` e utilizzare direttamente l'oggetto `PivotTable` restituito.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare `pivotTable.calculateData()` una volta in modo che il corpo della tabella pivot esista.
4. Chiamare `regionField.sortBy(SortOrder.ASCENDING)` sul campo di riga.
5. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine di origine `West`, `East`, `North` all'ordine alfabetico mostrato di seguito.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Se il campo dispone già di una configurazione di ordinamento automatico basata sui valori, la chiamata a un argomento `sortBy(SortOrder)` modifica soltanto la direzione di tale configurazione; non riporta il campo all'ordinamento per etichette. Verificare `PivotField.getSortSetting().getIsSortByLabels()` per confermare la modalità attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle loro didascalie. Quando `cellName` è `null`, gli elementi vengono classificati in base ai totali generali del campo dati identificato da `fieldSortedBy`.
I dati di esempio producono i seguenti totali regionali: `West` con `60`, `East` con `70` e `North` con `80`. Un ordinamento decrescente in base ai totali generali sposta quindi `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo di riga in base ai totali generali:
1. Creare la stessa tabella pivot di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare `pivotTable.calculateData()` una volta in modo che il corpo della tabella pivot esista.
3. Chiamare `regionField.sortBy(SortOrder.DESCENDING, 0, null)` in modo che il campo dati all'indice `0` classifichi le regioni in base ai loro totali generali.
4. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classificazione riportata di seguito.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordinamento in base a una riga o colonna selezionata**
La stessa variante a tre argomenti classifica gli elementi in base ai valori di una colonna o di una riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Per un campo di riga è possibile utilizzare una qualsiasi cella della colonna dei valori, sia che sia una cella del corpo, la cella del totale generale o la cella dell'intestazione di colonna, poiché Aspose.Cells risolve la cella nella relativa colonna; lo stesso vale per una riga di valori di un campo di colonna. Gli esempi utilizzano la cella del totale generale. Una cella esterna alle colonne dei valori, come una cella di etichetta di riga o una cella esterna all'area pivot, genera l'eccezione `IllegalArgumentException`.
L'esempio colloca ora `quarter` nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`, pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga dei totali generali è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale generale della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Creare la tabella pivot di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare `pivotTable.calculateData()` una volta in modo che il corpo della tabella pivot esista.
3. Chiamare `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, quindi un ordinamento decrescente produce l'ordine riportato di seguito.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo di colonna viene ordinato allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna dei totali generali è la colonna `H` e la riga `West` è la riga `4`, perciò `H4` è la cella del totale generale della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, quindi un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.getSortSetting()` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I suoi membri indicano come il campo esegue l'ordinamento:
- `getSortType()` restituisce la direzione `SortOrder`, ad esempio `ASCENDING` o `DESCENDING`. Un nuovo campo indica `NATURAL`, che mantiene gli elementi nell'ordine di origine.
- `isSortByLabels()` restituisce `true` quando gli elementi vengono ordinati in base alle didascalie.
- `getSortBy()` restituisce l'indice in base zero del campo dati i cui valori determinano la classificazione degli elementi oppure `-1` quando il campo viene ordinato in base alle etichette.
- `getCell()` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata oppure `null` per gli ordinamenti per etichette e per totali generali.
- `getLineTypeSortedBy()` restituisce `GRAND_TOTAL` quando gli elementi vengono classificati in base ai totali generali e `REGULAR` quando vengono classificati in base a una riga o a una colonna selezionata. Anche un ordinamento per etichette indica `GRAND_TOTAL`, pertanto `getIsSortByLabels()` è il membro che distingue le due modalità.
- `isSimpleSort()` restituisce `true` per un nuovo campo e rimane `true` dopo l'applicazione dei metodi `sortBy`.
In Java i getter con valori di enumerazione restituiscono le costanti intere sottostanti: `SortOrder.ASCENDING` è `0`, `DESCENDING` è `1`, `NATURAL` è `2`, mentre `PivotLineType.REGULAR` è `0`, `SUBTOTAL` è `1` e `GRAND_TOTAL` è `2`. I numeri stampati nell'esempio seguente corrispondono a tali costanti.
La configurazione viene memorizzata con la `PivotTable` e rimane valida dopo il salvataggio e il ricaricamento della cartella di lavoro.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/java/discrete-group-pivot-fields/)
- [Visualizzazione o filtro dei primi 10 in una tabella pivot](/cells/it/java/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}