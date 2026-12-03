---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali generali di un campo dati o ai valori di una riga o di una colonna selezionata e come recuperare le impostazioni di ordinamento automatico con Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, tabella pivot, ordinamento automatico, PivotField, sortBy, SortOrder, PivotFieldSortSetting, totale generale, JavaScript, tabella pivot Excel
type: docs
weight: 110
url: /it/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine dell'origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot mediante i metodi `PivotField.sortBy`, che corrispondono alle opzioni **AutoSort** di una PivotTable Excel:
- `PivotField.sortBy(SortOrder)` ordina gli elementi in base alle rispettive didascalie, ovvero mediante l'ordinamento per etichetta.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` ordina gli elementi in base ai valori di un campo dati. Passa `null` come argomento `cellName` per classificare gli elementi in base ai totali generali oppure il nome di una cella all'interno di una colonna o di una riga di valori per classificarli in base solo alla colonna o alla riga selezionata.
- `PivotField.getSortSetting()` rilegge la configurazione di ordinamento automatico applicata e la restituisce come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice in base zero del campo dati i cui valori determinano la classifica degli elementi: `0` indica il primo campo nell'area dei dati e `1` il secondo. `SortOrder` fornisce `Ascending`, `Descending` e `Natural`, dove `Natural` mantiene gli elementi nell'ordine dell'origine.
Dopo aver applicato un ordinamento, chiama `pivotTable.calculateData()` affinché l'area della PivotTable renderizzata rifletta il nuovo ordine degli elementi. La raccolta `pivotField.getPivotItems()` del campo stesso mantiene l'ordine dell'origine; vengono riordinati solo le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area pivot.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField` e `PivotField.nonAutoSortDefault` sono deprecati. Sono deprecati anche la variante `sortBy(SortOrder, number)` a due argomenti e la variante `sortBy(SortOrder, number, PivotLineType, string)` a quattro argomenti. Utilizza invece i metodi `sortBy` a uno e tre argomenti insieme a `PivotField.getSortSetting()`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una tabella pivot che elenca le regioni nell'ordine dell'origine è difficile da consultare. L'ordinamento alfabetico del campo di riga in base all'etichetta produce un ordine stabile e prevedibile.
- Un rapporto sulle vendite si legge meglio quando i migliori risultati compaiono per primi. L'ordinamento decrescente di un campo di riga in base ai totali generali di un campo dati porta il totale più alto in cima.
- Quando una tabella pivot colloca un campo nell'area delle colonne, la classifica interessante riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o a una colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché ai totali generali.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `PivotField.getSortSetting()` senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.sortBy(SortOrder)` ordina gli elementi di un campo pivot in base alle rispettive didascalie. Applicato a un campo di riga, le etichette di riga vengono visualizzate in ordine alfabetico crescente dopo la chiamata a `pivotTable.calculateData()`.
I dati di esempio contengono tre regioni in un ordine dell'origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Usa la seguente sequenza per ordinare un campo di riga in base all'etichetta:
1. Crea la tabella pivot di esempio con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` e usa direttamente la `PivotTable` restituita.
2. Aggiungi `region` all'area delle righe e `sales` all'area dei dati.
3. Chiama `pivotTable.calculateData()` una sola volta affinché venga creato il corpo della tabella pivot.
4. Chiama `regionField.sortBy(SortOrder.Ascending)` sul campo di riga.
5. Chiama di nuovo `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
6. Salva la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine dell'origine `West`, `East`, `North` all'ordine alfabetico mostrato di seguito.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Se il campo è già associato a una configurazione di ordinamento automatico basata sui valori, la chiamata `sortBy(SortOrder)` a un argomento modifica soltanto la direzione di tale configurazione; non riporta il campo all'ordinamento per etichetta. Controlla `PivotField.getSortSetting().getIsSortByLabels()` per confermare la modalità attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle rispettive didascalie. Quando `cellName` è `null`, gli elementi vengono classificati in base ai totali generali del campo dati identificato da `fieldSortedBy`.
I dati di esempio producono i totali regionali `West` con `60`, `East` con `70` e `North` con `80`. Pertanto, un ordinamento decrescente in base ai totali generali porta `North` in cima.
Usa la seguente sequenza per ordinare un campo di riga in base ai totali generali:
1. Crea la stessa tabella pivot di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiama `pivotTable.calculateData()` una sola volta affinché venga creato il corpo della tabella pivot.
3. Chiama `regionField.sortBy(SortOrder.Descending, 0, null)` affinché il campo dati all'indice `0` classifichi le regioni in base ai loro totali generali.
4. Chiama di nuovo `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
5. Salva la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classifica seguente.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordinamento in base a una riga o colonna selezionata**
La stessa variante a tre argomenti classifica gli elementi in base ai valori di una colonna o di una riga selezionata quando `cellName` indica una cella all'interno di quella colonna o riga. Per un campo di riga, è possibile utilizzare qualsiasi cella della colonna dei valori, sia una cella del corpo, sia la cella del totale generale o la cella dell'intestazione di colonna, perché Aspose.Cells risolve la cella alla colonna corrispondente; lo stesso vale per una riga di valori associata a un campo di colonna. Gli esempi utilizzano la cella del totale generale. Una cella esterna alle colonne dei valori, come una cella dell'etichetta di riga o una cella esterna all'area pivot, genera un errore di indice fuori intervallo.
Nel campione, `quarter` è ora collocato nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`; pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga dei totali generali è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale generale della colonna `Q2`.
Usa la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Crea la tabella pivot di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiama `pivotTable.calculateData()` una sola volta affinché venga creato il corpo della tabella pivot.
3. Chiama `regionField.sortBy(SortOrder.Descending, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiama di nuovo `pivotTable.calculateData()` e leggi le etichette di riga renderizzate.
5. Salva la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, perciò un ordinamento decrescente produce l'ordine seguente.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo di colonna viene ordinato allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna dei totali generali è la colonna `H` e la riga `West` è la riga `4`, quindi `H4` è la cella del totale generale della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, perciò un ordinamento decrescente in base a quella riga colloca `Q1` prima di `Q2`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Ottenere le impostazioni di ordinamento automatico**
La proprietà `sortSetting` di un campo pivot, esposta anche tramite il metodo `getSortSetting()`, restituisce la configurazione di ordinamento automatico attualmente applicata al campo sotto forma di oggetto `PivotFieldSortSetting`. I suoi membri indicano come viene ordinato il campo:
- `sortType` restituisce la direzione dell'ordinamento: `0` per `Ascending`, `1` per `Descending` e `2` per `Natural`, che mantiene gli elementi nell'ordine dell'origine. Un nuovo campo restituisce `2`.
- `isSortByLabels` restituisce `true` quando gli elementi vengono ordinati in base alle rispettive didascalie.
- `sortBy` restituisce l'indice in base zero del campo dati i cui valori determinano la classifica degli elementi oppure `-1` quando il campo viene ordinato in base alle etichette.
- `cell` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata oppure una stringa vuota (`""`) per gli ordinamenti per etichetta e per totale generale; pertanto il controllo `cell == null` riportato di seguito stampa `false`.
- `lineTypeSortedBy` restituisce `2` (`GrandTotal`) quando gli elementi vengono classificati in base ai totali generali e `0` (`Regular`) quando vengono classificati in base a una riga o a una colonna selezionata. Anche un ordinamento per etichetta restituisce `2`, quindi `isSortByLabels` è il membro che distingue le modalità.
- `isSimpleSort` restituisce `true` per un nuovo campo e rimane `true` dopo l'applicazione dei metodi `sortBy`.
La configurazione viene memorizzata con la PivotTable e persiste dopo il salvataggio e il ricaricamento della cartella di lavoro.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-cpp/discrete-group-pivot-fields/)
- [Visualizza o filtra i primi 10 nella tabella pivot](/cells/it/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}