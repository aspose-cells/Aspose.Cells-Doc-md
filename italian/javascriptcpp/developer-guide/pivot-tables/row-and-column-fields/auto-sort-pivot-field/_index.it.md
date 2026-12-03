---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Informazioni su come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali complessivi di un campo dati o ai valori di una riga o colonna selezionata, e su come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, tabella pivot, ordinamento automatico, PivotField, sortBy, SortOrder, sortSetting, totale complessivo, JavaScript, tabella pivot di Excel
type: docs
weight: 110
url: /it/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine dell'origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot tramite i metodi `pivotField.sortBy`, che corrispondono alle opzioni **AutoSort** di una tabella pivot di Excel:
- `pivotField.sortBy(SortOrder)` ordina gli elementi in base alle relative etichette, ovvero all'ordinamento per etichetta.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` ordina gli elementi in base ai valori di un campo dati. Passare `null` come argomento `cellName` per classificare gli elementi in base ai totali complessivi, oppure passare il nome di una cella all'interno di una colonna o di una riga di valori per classificarli in base soltanto alla colonna o alla riga selezionata.
- `pivotField.sortSetting` restituisce la configurazione di ordinamento automatico applicata come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice a base zero del campo dati i cui valori determinano la classificazione degli elementi: `0` indica il primo campo nell'area dei dati e `1` il secondo. `SortOrder` fornisce `Ascending`, `Descending` e `Natural`; `Natural` mantiene gli elementi nell'ordine dell'origine.
Dopo aver applicato un ordinamento, chiamare `pivotTable.calculateData()` in modo che l'area della tabella pivot renderizzata rifletta il nuovo ordine degli elementi. La raccolta di elementi del campo pivot mantiene l'ordine dell'origine; vengono riordinate solo le righe e le colonne renderizzate, motivo per cui gli esempi seguenti leggono le celle renderizzate dell'area pivot.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` e `pivotField.nonAutoSortDefault` sono obsoleti. Sono obsoleti anche i sovraccarichi `sortBy(SortOrder, number)` a due argomenti e `sortBy(SortOrder, number, PivotLineType, cellName)` a quattro argomenti. Utilizzare invece i metodi `sortBy` a uno e a tre argomenti insieme a `pivotField.sortSetting`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una tabella pivot che elenca le regioni nell'ordine dell'origine è difficile da consultare. L'ordinamento alfabetico del campo di riga in base all'etichetta produce un ordine stabile e prevedibile.
- Un report sulle vendite è più leggibile quando i risultati migliori compaiono per primi. L'ordinamento decrescente di un campo di riga in base ai totali complessivi di un campo dati porta il totale più alto in cima.
- Quando una tabella pivot colloca un campo nell'area delle colonne, la classificazione utile riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. L'ordinamento in base a una riga o colonna selezionata classifica gli elementi in base ai valori di quella specifica riga o colonna anziché ai totali complessivi.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `pivotField.sortSetting` senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`pivotField.sortBy(SortOrder)` ordina gli elementi di un campo pivot in base alle relative etichette. Se applicato a un campo di riga, dopo la chiamata a `pivotTable.calculateData()`, le etichette di riga compaiono in ordine alfabetico crescente.
I dati di esempio contengono tre regioni disposte in un ordine dell'origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo di riga per etichetta:
1. Creare la tabella pivot di esempio con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` e utilizzare direttamente il `pivotTable` restituito.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare `pivotTable.calculateData()` una volta affinché il corpo della tabella pivot venga creato.
4. Chiamare `regionField.sortBy(SortOrder.Ascending)` sul campo di riga.
5. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine dell'origine `West`, `East`, `North` all'ordine alfabetico mostrato di seguito.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.sortBy(AsposeCells.SortOrder.Ascending);
                pivotTable.calculateData();
                // The rendered row labels follow the sorted captions.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += worksheet.cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                labels = labels.trim();
                console.log(labels); // This prints: East North West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByLabel.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">' + labels + '</p>' +
                    '<p>Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

{{% alert color="primary" %}}
Se il campo dispone già di una configurazione di ordinamento automatico basata sui valori, la chiamata `sortBy(SortOrder)` a un argomento modifica soltanto la direzione di tale configurazione; non riporta il campo all'ordinamento per etichette. Controllare `pivotField.sortSetting.isSortByLabels` per confermare la modalità attiva.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché alle relative etichette. Quando `cellName` è `null`, gli elementi vengono classificati in base ai totali complessivi del campo dati identificato da `fieldSortedBy`.
I dati di esempio producono i totali regionali `West` con `60`, `East` con `70` e `North` con `80`. Di conseguenza, un ordinamento decrescente in base ai totali complessivi porta `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo di riga in base ai totali complessivi:
1. Creare la stessa tabella pivot di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare `pivotTable.calculateData()` una volta affinché il corpo della tabella pivot venga creato.
3. Chiamare `regionField.sortBy(SortOrder.Descending, 0, null)` affinché il campo dati all'indice `0` classifichi le regioni in base ai loro totali complessivi.
4. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano da `West`, `East`, `North` alla classificazione seguente.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                // fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
                regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                pivotTable.calculateData();
                // North totals 80, East totals 70, and West totals 60.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                const sortedLabels = labels.trim();
                console.log(sortedLabels); // This prints: North East West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByGrandTotal.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    `<p>Regions sorted by descending grand total: <strong>${sortedLabels}</strong></p>` +
                    '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Ordinamento in base a una riga o colonna selezionata**
Il medesimo sovraccarico a tre argomenti classifica gli elementi in base ai valori di una singola colonna o riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Per un campo di riga, è possibile utilizzare qualsiasi cella della colonna dei valori, che sia una cella del corpo, la cella del totale complessivo o la cella dell'intestazione della colonna, poiché Aspose.Cells risolve la cella alla colonna corrispondente; lo stesso vale per una riga di valori associata a un campo di colonna. Gli esempi utilizzano la cella del totale complessivo. Una cella esterna alle colonne dei valori, come una cella di etichetta di riga o una cella esterna all'area pivot, causa un errore di argomento fuori dall'intervallo.
La tabella pivot di esempio colloca ora `quarter` nell'area delle colonne. La tabella pivot renderizzata inizia dalla cella `E2`; pertanto le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga del totale complessivo è la riga `7`. La colonna `G` contiene i valori `Q2`, il che rende `G7` la cella del totale complessivo della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Creare la tabella pivot di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare `pivotTable.calculateData()` una volta affinché il corpo della tabella pivot venga creato.
3. Chiamare `regionField.sortBy(SortOrder.Descending, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivotTable.calculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori della colonna `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`; pertanto un ordinamento decrescente produce l'ordine seguente.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
        });
        document.getElementById('runExample').addEventListener('click', async () => {
            const workbook = new Workbook();
            const worksheet = workbook.worksheets.get(0);
            const cells = worksheet.cells;
            cells.get("A1").value = "region";
            cells.get("B1").value = "quarter";
            cells.get("C1").value = "sales";
            cells.get("A2").value = "West";
            cells.get("B2").value = "Q1";
            cells.get("C2").value = 40;
            cells.get("A3").value = "East";
            cells.get("B3").value = "Q1";
            cells.get("C3").value = 10;
            cells.get("A4").value = "West";
            cells.get("B4").value = "Q2";
            cells.get("C4").value = 20;
            cells.get("A5").value = "East";
            cells.get("B5").value = "Q2";
            cells.get("C5").value = 60;
            cells.get("A6").value = "North";
            cells.get("B6").value = "Q1";
            cells.get("C6").value = 30;
            cells.get("A7").value = "North";
            cells.get("B7").value = "Q2";
            cells.get("C7").value = 50;
            const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
            pivotTable.calculateData();
            const regionField = pivotTable.rowFields.get(0);
            // G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
            regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
            pivotTable.calculateData();
            // East has 60, North has 50, and West has 20 in the Q2 column.
            let labels = "";
            const tableRange = pivotTable.tableRange1;
            for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
                labels += cells.get(row, tableRange.startColumn).stringValue + " ";
            }
            labels = labels.trim();
            console.log(labels); // This prints: East North West
            document.getElementById('result').textContent = labels;
            const outputData = workbook.save(SaveFormat.Xlsx);
            const blob = new Blob([outputData]);
            const downloadLink = document.getElementById('downloadLink');
            downloadLink.href = URL.createObjectURL(blob);
            downloadLink.download = "outputAutoSortBySelectedColumn.xlsx";
            downloadLink.style.display = "block";
            document.getElementById('result').innerHTML +=
                '<p style="color: green;">Done! Click the download link to get the result file.</p>';
        });
    </script>
</html>
```

Un campo di colonna viene ordinato allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna del totale complessivo è la colonna `H` e la riga `West` è la riga `4`, pertanto `H4` è la cella del totale complessivo della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`, quindi un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const quarterField = pivotTable.columnFields.get(0);
                // H4 is the grand-total cell of the West row, so quarters rank by West values.
                quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
                pivotTable.calculateData();
                // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
                let headers = "";
                const tableRange = pivotTable.tableRange1;
                const headerRow = tableRange.startRow + 1;
                for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
                    headers += worksheet.cells.get(headerRow, col).stringValue + " ";
                }
                const printedHeaders = headers.trim();
                console.log(printedHeaders); // This prints: Q1 Q2 Grand Total
                document.getElementById("result").innerHTML =
                    "<p>" + printedHeaders + "</p>" +
                    "<p style=\"color: green;\">Done! Click the download link to get the result file.</p>";
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortBySelectedRow.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</html>
```

## **Ottenere le impostazioni di ordinamento automatico**
`pivotField.sortSetting` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I suoi membri indicano come viene ordinato il campo:
- `sortType` restituisce la direzione dell'ordinamento: `0` per `Ascending`, `1` per `Descending` e `2` per `Natural`, che mantiene gli elementi nell'ordine dell'origine. Un nuovo campo restituisce `2`.
- `isSortByLabels` restituisce `1` quando gli elementi sono ordinati in base alle relative etichette e `0` in caso contrario.
- `sortBy` restituisce l'indice a base zero del campo dati i cui valori determinano la classificazione degli elementi, oppure `-1` quando il campo viene ordinato per etichette.
- `cell` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata, oppure una stringa vuota per gli ordinamenti per etichette e per i totali complessivi; `JSON.stringify(cell)` produce `""`, come mostra l'esempio seguente.
- `lineTypeSortedBy` restituisce `2` (`GrandTotal`) quando gli elementi vengono classificati in base ai totali complessivi e `0` (`Regular`) quando vengono classificati in base a una riga o colonna selezionata. Anche un ordinamento per etichette restituisce `2`, pertanto `isSortByLabels` è il membro che distingue le modalità.
- `isSimpleSort` restituisce `1` per un nuovo campo e rimane `1` dopo l'applicazione dei metodi `sortBy`.
La configurazione viene memorizzata con la tabella pivot e viene conservata quando si salva e si ricarica la cartella di lavoro.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title>Aspose.Cells PivotTable Auto Sort Example</title>
    </head>
    <body>
        <h1>Aspose.Cells PivotTable Auto Sort Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                document.getElementById("runExample").addEventListener("click", async () => {
                    const workbook = new Workbook();
                    const worksheet = workbook.worksheets.get(0);
                    const cells = worksheet.cells;
                    cells.get("A1").value = "region";
                    cells.get("B1").value = "quarter";
                    cells.get("C1").value = "sales";
                    cells.get("A2").value = "West";
                    cells.get("B2").value = "Q1";
                    cells.get("C2").value = 40;
                    cells.get("A3").value = "East";
                    cells.get("B3").value = "Q1";
                    cells.get("C3").value = 10;
                    cells.get("A4").value = "West";
                    cells.get("B4").value = "Q2";
                    cells.get("C4").value = 20;
                    cells.get("A5").value = "East";
                    cells.get("B5").value = "Q2";
                    cells.get("C5").value = 60;
                    cells.get("A6").value = "North";
                    cells.get("B6").value = "Q1";
                    cells.get("C6").value = 30;
                    cells.get("A7").value = "North";
                    cells.get("B7").value = "Q2";
                    cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                    pivotTable.calculateData();
                    const setting = regionField.sortSetting;
                    console.log(setting.sortType); // This prints: 1
                    console.log(setting.isSortByLabels); // This prints: 0
                    console.log(setting.sortBy); // This prints: 0
                    console.log(JSON.stringify(setting.cell)); // This prints: ""
                    console.log(setting.lineTypeSortedBy); // This prints: 2
                    console.log(setting.isSimpleSort); // This prints: 1
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    // The auto sort configuration survives saving and reloading the workbook.
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedSetting = reloadedWorkbook.worksheets
                        .get(0)
                        .pivotTables.get(0)
                        .rowFields.get(0)
                        .sortSetting;
                    console.log(reloadedSetting.sortType); // This prints: 1
                    const downloadLink = document.getElementById("downloadLink");
                    const blob = new Blob([outputData], {
                        type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                    });
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputAutoSortSettings.xlsx";
                    downloadLink.style.display = "block";
                    const details = [
                        `setting.sortType = ${setting.sortType}`,
                        `setting.isSortByLabels = ${setting.isSortByLabels}`,
                        `setting.sortBy = ${setting.sortBy}`,
                        `setting.cell = ${JSON.stringify(setting.cell)}`,
                        `setting.lineTypeSortedBy = ${setting.lineTypeSortedBy}`,
                        `setting.isSimpleSort = ${setting.isSimpleSort}`,
                        `reloadedSetting.sortType = ${reloadedSetting.sortType}`
                    ].join("\n");
                    document.getElementById("result").innerHTML =
                        '<p style="color: green;">Done! Click the download link to get the result file.</p>' +
                        '<pre style="white-space: pre-wrap;"></pre>';
                    document.querySelector("#result pre").textContent = details;
                });
            });
        </script>
    </body>
</html>
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/javascript-cpp/discrete-group-pivot-fields/)
- [Mostrare o filtrare i primi 10 nella tabella pivot](/cells/it/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}