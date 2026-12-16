---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati di una tabella pivot in Aspose.Cells for JavaScript via C++ utilizzando il layout a struttura, il layout compatto, il layout tabellare e subtotali configurabili.
keywords: Aspose.Cells, JavaScript via C++, tabella pivot, campo pivot, showInOutlineForm, showInCompactForm, showSubtotalAtTop, layout a struttura, layout compatto, layout tabellare, subtotali
type: docs
weight: 130
url: /it/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono posizionati nell'area delle righe di una tabella pivot, ad esempio `region` sopra `quarter`, gli elementi del campo interno sono annidati sotto gli elementi del campo esterno. I valori predefiniti e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for JavaScript via C++ 26.11.
Aspose.Cells controlla questo annidamento mediante tre proprietà booleane di lettura e scrittura dell'oggetto `PivotField` esterno. Queste proprietà corrispondono alle seguenti opzioni della scheda **Layout e stampa** della finestra di dialogo Impostazioni campo di Excel:
- `showInOutlineForm`: **Mostra le etichette degli elementi in formato a struttura**
- `showInCompactForm`: **Visualizza le etichette del campo successivo nella stessa colonna (formato compatto)**
- `showSubtotalAtTop`: **Mostra i subtotali nella parte superiore del gruppo**
- **`PivotField.showInOutlineForm`**
  - È una proprietà booleana di lettura e scrittura.
  - Il valore predefinito è `true` in una tabella pivot appena creata.
  - L'impostazione di `false` disattiva il layout a struttura e produce il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta del campo esterno; l'etichetta del campo esterno non viene ripetuta nelle righe di dettaglio successive e ogni gruppo termina con una riga separata di subtotale, ad esempio `West Total`.
- **`PivotField.showInCompactForm`**
  - È una proprietà booleana di lettura e scrittura.
  - Il valore predefinito è `true` in una tabella pivot appena creata.
  - Quando la proprietà è `true`, le etichette del campo annidato compaiono nella stessa colonna delle etichette del campo esterno.
  - L'impostazione di `false` assegna al campo annidato una colonna propria, producendo il layout a struttura non compatto.
  - Il layout compatto è un sottomodo del layout a struttura. Pertanto, `showInCompactForm` influisce sulla visualizzazione solo finché `showInOutlineForm` rimane `true`.
- **`PivotField.showSubtotalAtTop`**
  - È una proprietà booleana di lettura e scrittura.
  - Il valore predefinito è `true` in una tabella pivot appena creata.
  - Quando è `true`, il subtotale di un elemento del campo esterno compare sulla riga dell'elemento stesso, all'inizio del gruppo.
  - L'impostazione di `false` colloca il subtotale dopo le righe di dettaglio del gruppo, in una riga separata con un'etichetta costituita dal nome dell'elemento seguito dalla parola `Total`, ad esempio `West Total`.

{{% alert color="primary" %}}
Le tre proprietà interagiscono tra loro. `showInCompactForm` influisce sulla visualizzazione solo finché `showInOutlineForm` è `true`, mentre il layout tabellare prodotto da `showInOutlineForm = false` mostra le righe di subtotale sotto i rispettivi gruppi, indipendentemente dal valore di `showSubtotalAtTop`.
{{% /alert %}}

Applicare queste proprietà al campo di riga esterno, ovvero al campo i cui elementi contengono il campo annidato. Dopo aver modificato una proprietà, chiamare `pivotTable.calculateData()` in modo che l'intervallo renderizzato della tabella pivot rifletta il nuovo layout. I valori delle proprietà sono memorizzati nella definizione della tabella pivot e persistono dopo il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells fornisce inoltre i seguenti metodi senza parametri per l'intera tabella pivot:
- `PivotTable.showInCompactForm()` attiva il layout a struttura e il layout compatto per ogni campo di riga.
- `PivotTable.showInOutlineForm()` attiva il layout a struttura e disattiva il layout compatto per ogni campo di riga.
- `PivotTable.showInTabularForm()` disattiva entrambi i layout per ogni campo di riga.
`showInTabularForm()` è un metodo di `PivotTable`. Per un singolo campo, il layout tabellare si ottiene impostando su `false` la proprietà `showInOutlineForm` del campo.

## **Possibili scenari di utilizzo**
- **Riduzione della larghezza orizzontale:** Un report con più campi di riga annidati diventa più largo nel layout a struttura perché ogni campo occupa una colonna. Il layout compatto mantiene le etichette di riga in un'unica colonna e riduce lo spazio orizzontale.
- **Produzione di un elenco tabellare:** Alcuni lettori preferiscono un elenco in cui ogni gruppo inizia con l'etichetta del campo esterno e il primo elemento del campo interno sulla stessa riga, prosegue con le righe di dettaglio rimanenti e termina con una riga separata di subtotale. La disattivazione del layout a struttura produce questo risultato.
- **Creazione di report in stile contabile:** Un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del rispettivo gruppo. L'impostazione di `showSubtotalAtTop` su `false` sposta ogni subtotale in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.showInCompactForm` controlla se le etichette del campo annidato condividono la colonna del campo esterno. Una tabella pivot creata con Aspose.Cells utilizza inizialmente il layout compatto.
1. Creare la cartella di lavoro di esempio e la tabella pivot.
2. Aggiungere `region` e quindi `quarter` all'area delle righe, aggiungere `sales` all'area dei dati e chiamare `calculateData()`.
3. Leggere il layout compatto predefinito dalle celle renderizzate.
4. Impostare `showInCompactForm` su `false` sull'oggetto `pivotTable.rowFields.get(0)`, quindi chiamare di nuovo `calculateData()`.
5. Leggere il layout a struttura e salvare la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del trimestre condivide la colonna E con le etichette della regione, mentre i valori occupano la colonna F.
- L'area renderizzata della tabella pivot occupa `E2:F12`.
Dopo aver impostato `showInCompactForm` su `false`, le etichette annidate si spostano in una colonna propria mentre il layout a struttura rimane attivo. Il layout risultante è il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F, mentre i valori occupano la colonna G.
- L'area renderizzata della tabella pivot si estende fino a `E2:G12`.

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
            document.getElementById('runExample').addEventListener('click', async () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
                console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                regionField.showInCompactForm = false;
                pivotTable.calculateData();
                console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
                console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q1
                console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 60
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldOutlineForm.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Disattivare il layout a struttura**
`PivotField.showInOutlineForm` controlla se il campo utilizza il layout a struttura. L'impostazione di `false` disattiva il layout a struttura e produce una disposizione tabellare:
- Il primo elemento annidato condivide la riga con l'etichetta del campo esterno.
- L'etichetta del campo esterno non viene ripetuta nelle righe di dettaglio successive del gruppo.
- Ogni gruppo termina con una riga separata di subtotale.
- `showInCompactForm` non ha alcun effetto mentre `showInOutlineForm` è `false`, quindi l'esempio non ne modifica il valore predefinito.
1. Creare da zero la stessa tabella pivot di esempio.
2. Impostare `showInOutlineForm` su `false` sull'oggetto `pivotTable.rowFields.get(0)` e chiamare `calculateData()`.
3. Leggere il layout tabellare dalle celle renderizzate.
4. Salvare la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo West occupa le righe 3–5:
- `E3` è `West`, `F3` è `Q1` e `G3` è `40`.
- `F4` è `Q2` e `G4` è `20`. L'etichetta della regione non compare nella riga 4.
- `E5` è `West Total` e `G5` è `60`.
Il gruppo East occupa le righe 6–8:
- `E6` è `East`, `F6` è `Q1` e `G6` è `10`.
- `F7` è `Q2` e `G7` è `60`.
- `E8` è `East Total` e `G8` è `70`.
Il gruppo North occupa le righe 9–11:
- `E9` è `North`, `F9` è `Q1` e `G9` è `30`.
- `F10` è `Q2` e `G10` è `50`.
- `E11` è `North Total` e `G11` è `80`.
`E12` è `Grand Total` e `G12` è `210`. In questo layout, le righe separate di subtotale compaiono sotto i rispettivi gruppi, indipendentemente dal valore di `showSubtotalAtTop`.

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
            document.getElementById('runExample').addEventListener('click', async () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.showInOutlineForm = false;
                pivotTable.calculateData();
                const outputLines = [];
                const printCell = (address) => {
                    const line = address + ": " + worksheet.cells.get(address).stringValue;
                    outputLines.push(line);
                    console.log(line);
                };
                printCell("E2"); // This prints: E2: Row Labels
                printCell("F2"); // This prints: F2: quarter
                printCell("G2"); // This prints: G2: Sum of sales
                printCell("E3"); // This prints: E3: West
                printCell("F3"); // This prints: F3: Q1
                printCell("G3"); // This prints: G3: 40
                printCell("F4"); // This prints: F4: Q2
                printCell("G4"); // This prints: G4: 20
                printCell("E5"); // This prints: E5: West Total
                printCell("G5"); // This prints: G5: 60
                printCell("E6"); // This prints: E6: East
                printCell("F6"); // This prints: F6: Q1
                printCell("G6"); // This prints: G6: 10
                printCell("F7"); // This prints: F7: Q2
                printCell("G7"); // This prints: G7: 60
                printCell("E8"); // This prints: E8: East Total
                printCell("G8"); // This prints: G8: 70
                printCell("E9"); // This prints: E9: North
                printCell("F9"); // This prints: F9: Q1
                printCell("G9"); // This prints: G9: 30
                printCell("F10"); // This prints: F10: Q2
                printCell("G10"); // This prints: G10: 50
                printCell("E11"); // This prints: E11: North Total
                printCell("G11"); // This prints: G11: 80
                printCell("E12"); // This prints: E12: Grand Total
                printCell("G12"); // This prints: G12: 210
                const result = document.getElementById('result');
                result.textContent = '';
                const pre = document.createElement('pre');
                pre.style.whiteSpace = 'pre-wrap';
                pre.textContent = outputLines.join('\n');
                result.appendChild(pre);
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldTabularLayout.xlsx";
                downloadLink.style.display = "block";
                const doneMessage = document.createElement('p');
                doneMessage.style.color = "green";
                doneMessage.textContent = "Done! Click the download link to get the result file.";
                result.appendChild(doneMessage);
            });
        });
    </script>
</html>
```

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.showSubtotalAtTop` controlla la posizione del subtotale di un elemento del campo esterno. Nel layout compatto predefinito, la proprietà è `true` e il subtotale di una regione compare sulla riga della regione stessa, all'inizio del gruppo. Quando la proprietà è `false`, la riga della regione conserva l'etichetta ma non contiene alcun valore, le righe di dettaglio sono riportate di seguito e una riga separata, come `West Total`, chiude il gruppo.
1. Creare da zero la tabella pivot di esempio e chiamare `calculateData()`.
2. Stampare `regionField.showSubtotalAtTop` e leggere `F3` per mostrare il layout predefinito con i subtotali in cima.
3. Impostare `regionField.showSubtotalAtTop` su `false` e chiamare di nuovo `calculateData()`.
4. Leggere il nuovo layout e salvare la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricaricare la cartella di lavoro salvata, accedere nuovamente a `rowFields.get(0)` e leggere `showSubtotalAtTop` per mostrare che l'impostazione è memorizzata nella tabella pivot.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` è `West` e `F3` è `60`.
- `E4` è `Q1` e `F4` è `40`.
- `E5` è `Q2` e `F5` è `20`.
- `E6` è `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- `E3` rimane `West`, ma la cella `F3` è vuota.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `West Total` e `F6` contiene `60`.
- Il gruppo East occupa le righe 7–10 e termina con `East Total` e `70` nella riga 10.
- Il gruppo North occupa le righe 11–14 e termina con `North Total` e `80` nella riga 14.
- `E15` contiene `Grand Total` e `F15` contiene `210`.
Le righe separate di subtotale si trovano in fondo a ogni gruppo. L'area della tabella pivot aumenta di tre righe perché ciascuno dei tre gruppi regionali acquisisce una riga separata di subtotale.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Pivot Field Subtotals at Bottom Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Pivot Field Subtotals at Bottom Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                const { Workbook, SaveFormat } = AsposeCells;
                document.getElementById("runExample").addEventListener("click", async () => {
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
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: True
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
                    regionField.showSubtotalAtTop = false;
                    pivotTable.calculateData();
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: False
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    const f3 = worksheet.cells.get("F3").stringValue;
                    console.log("F3 is empty: " + (f3 === "" ? "True" : "False")); // This prints: F3 is empty: True
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
                    console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
                    console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
                    const f7 = worksheet.cells.get("F7").stringValue;
                    console.log("F7 is empty: " + (f7 === "" ? "True" : "False")); // This prints: F7 is empty: True
                    console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
                    console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
                    console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
                    console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
                    console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
                    console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
                    console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
                    const f11 = worksheet.cells.get("F11").stringValue;
                    console.log("F11 is empty: " + (f11 === "" ? "True" : "False")); // This prints: F11 is empty: True
                    console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
                    console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
                    console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
                    console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
                    console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
                    console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
                    console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
                    console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    const blob = new Blob([outputData]);
                    const downloadLink = document.getElementById("downloadLink");
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputPivotFieldSubtotalsAtBottom.xlsx";
                    downloadLink.style.display = "block";
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                    const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                    const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop after reload: " + (reloadedRegionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop after reload: False
                    document.getElementById("result").innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
                });
            });
        </script>
    </body>
</html>
```

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/javascript-cpp/auto-sort-pivot-field/)
- [Ordinamento manuale del campo pivot](/cells/it/javascript-cpp/manual-sort-pivot-field/)
- [Espansione e compressione degli elementi del campo pivot](/cells/it/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Raggruppamento di campi pivot nella tabella pivot](/cells/it/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi del campo pivot](/cells/it/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}