---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali complessivi di un campo di dati o ai valori di una riga o di una colonna selezionata, e come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, tabella pivot, ordinamento automatico, PivotField, sortBy, SortOrder, getSortSetting, totale complessivo, JavaScript, tabella pivot di Excel
type: docs
weight: 110
url: /it/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine di origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot mediante i metodi `PivotField.sortBy`, che corrispondono alle opzioni **AutoSort** di una PivotTable di Excel:
- `PivotField.sortBy(SortOrder)` ordina gli elementi in base alle rispettive didascalie, ovvero mediante l'ordinamento per etichette.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ordina gli elementi in base ai valori di un campo di dati. Passare `null` come valore dell'argomento `cellName` per classificare gli elementi in base ai totali complessivi, oppure passare il nome di una cella all'interno di una colonna di valori o di una riga di valori per classificare gli elementi in base soltanto alla colonna o alla riga selezionata.
- `PivotField.getSortSetting()` legge la configurazione di ordinamento automatico applicata e la restituisce come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice a base zero del campo di dati i cui valori classificano gli elementi: `0` indica il primo campo nell'area dei dati e `1` il secondo. `SortOrder` fornisce `ASCENDING`, `DESCENDING` e `NATURAL`, dove `NATURAL` mantiene gli elementi nel loro ordine di origine.
Dopo l'applicazione di un ordinamento, chiamare `pivotTable.calculateData()` in modo che l'area della PivotTable renderizzata rifletta il nuovo ordine degli elementi. La raccolta `getPivotItems()` del campo stesso mantiene l'ordine di origine; vengono riordinati soltanto le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area pivot.

{{% alert color="primary" %}}
Sono obsoleti `PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` e `PivotField.getNonAutoSortDefault()`. Sono obsolete anche la firma `sortBy(SortOrder, int)` a due argomenti e la firma `sortBy(SortOrder, int, PivotLineType, String)` a quattro argomenti. Utilizzare invece i metodi `sortBy` a uno e a tre argomenti insieme a `PivotField.getSortSetting()`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che elenca le regioni nell'ordine di origine è difficile da consultare. L'ordinamento del campo di riga in ordine alfabetico per etichetta produce un ordine stabile e prevedibile.
- Un report sulle vendite si legge meglio quando i risultati migliori compaiono per primi. L'ordinamento di un campo di riga in base ai totali complessivi di un campo di dati, in ordine decrescente, sposta il totale più alto in cima.
- Quando una PivotTable colloca un campo nell'area delle colonne, la classifica utile riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o a una colonna selezionata classifica gli elementi in base ai valori di quella riga o colonna specifica anziché in base ai totali complessivi.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `PivotField.getSortSetting()`, senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.sortBy(SortOrder)` ordina gli elementi di un campo pivot in base alle didascalie. Applicato a un campo di riga, dopo la chiamata a `pivotTable.calculateData()` le etichette di riga vengono visualizzate in ordine alfabetico crescente.
I dati di esempio contengono tre regioni in un ordine di origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo di dati.
Utilizzare la seguente sequenza per ordinare un campo di riga per etichetta:
1. Creare la PivotTable di esempio con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` e utilizzare direttamente la `PivotTable` restituita.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare una volta `pivotTable.calculateData()` affinché il corpo della tabella pivot sia disponibile.
4. Chiamare `regionField.sortBy(SortOrder.ASCENDING)` sul campo di riga.
5. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine di origine `West`, `East`, `North` all'ordine alfabetico riportato di seguito.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Se il campo dispone già di una configurazione di ordinamento automatico basata sui valori, la chiamata `sortBy(SortOrder)` a un argomento modifica soltanto la direzione di tale configurazione; non riporta il campo all'ordinamento per etichette. Controllare `PivotField.getSortSetting().getIsSortByLabels()` per confermare la modalità attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo di dati anziché in base alle didascalie. Quando `cellName` è `null`, gli elementi vengono classificati in base ai totali complessivi del campo di dati identificato da `fieldSortedBy`.
I dati di esempio producono i totali delle regioni: `West` con `60`, `East` con `70` e `North` con `80`. Un ordinamento decrescente per totali complessivi sposta quindi `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo di riga in base ai totali complessivi:
1. Creare la stessa PivotTable di esempio con `region` nell'area delle righe e `sales` come unico campo di dati.
2. Chiamare una volta `pivotTable.calculateData()` affinché il corpo della tabella pivot sia disponibile.
3. Chiamare `regionField.sortBy(SortOrder.DESCENDING, 0, null)` affinché il campo di dati con indice `0` classifichi le regioni in base ai rispettivi totali complessivi.
4. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classifica riportata di seguito.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordinamento in base a una riga o colonna selezionata**
Lo stesso metodo a tre argomenti classifica gli elementi in base ai valori di una colonna o di una riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Per un campo di riga è possibile utilizzare qualsiasi cella della colonna di valori, sia una cella del corpo, sia la cella del totale complessivo, sia la cella dell'intestazione di colonna, perché Aspose.Cells determina la colonna di appartenenza della cella; lo stesso vale per una riga di valori quando si tratta di un campo di colonna. Gli esempi utilizzano la cella del totale complessivo. Una cella esterna alle colonne di valori, ad esempio una cella con un'etichetta di riga o una cella esterna all'area pivot, solleva `IllegalArgumentException`.
L'esempio corrente colloca `quarter` nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`; pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga dei totali complessivi è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale complessivo della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Creare la PivotTable di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare una volta `pivotTable.calculateData()` affinché il corpo della tabella pivot sia disponibile.
3. Chiamare `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette di riga renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, quindi un ordinamento decrescente produce l'ordine riportato di seguito.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo di colonna viene ordinato allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna dei totali complessivi è la colonna `H` e la riga `West` è la riga `4`, pertanto `H4` è la cella del totale complessivo della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, quindi un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.getSortSetting()` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I suoi metodi indicano come il campo viene ordinato:
- `getSortType()` restituisce la direzione dell'ordinamento: `0` per `SortOrder.ASCENDING`, `1` per `SortOrder.DESCENDING` e `2` per `SortOrder.NATURAL`, che mantiene gli elementi nel loro ordine di origine. Un nuovo campo restituisce `2`.
- `isSortByLabels()` restituisce `true` quando gli elementi vengono ordinati in base alle didascalie.
- `getSortBy()` restituisce l'indice a base zero del campo di dati i cui valori classificano gli elementi, oppure `-1` quando il campo viene ordinato per etichette.
- `getCell()` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata, oppure `null` per gli ordinamenti per etichette e per totali complessivi.
- `getLineTypeSortedBy()` restituisce `2` (`PivotLineType.GRAND_TOTAL`) quando gli elementi vengono classificati in base ai totali complessivi e `0` (`PivotLineType.REGULAR`) quando vengono classificati in base a una riga o a una colonna selezionata. Anche un ordinamento per etichette restituisce `2`, pertanto `isSortByLabels()` è il metodo che distingue le modalità.
- `isSimpleSort()` restituisce `true` per un nuovo campo e rimane `true` dopo l'applicazione dei metodi `sortBy`.
La configurazione viene memorizzata con la PivotTable e rimane intatta dopo il salvataggio e il ricaricamento della cartella di lavoro.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-java/discrete-group-pivot-fields/)
- [Mostra o filtra i primi 10 nella tabella pivot](/cells/it/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}