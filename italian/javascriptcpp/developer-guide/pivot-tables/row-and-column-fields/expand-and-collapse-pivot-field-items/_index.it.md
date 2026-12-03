---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scopri come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, tabella pivot, espandere, comprimere, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tabella pivot di Excel
type: docs
weight: 100
url: /it/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Una PivotTable con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura che contiene un campo `category` esterno e un campo `product` interno, ogni elemento di `category` contiene sotto di sé gli elementi di `product` corrispondenti.
Aspose.Cells fornisce tre controlli distinti per gestire questa struttura:
- `PivotItem.isDetailHidden` controlla lo stato espanso o compresso di un singolo elemento pivot.
- `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` controllano i dettagli di ogni elemento di un campo.
- `PivotTable.showDrill` controlla se i pulsanti di espansione e compressione `+` e `-` vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono aspetti distinti. L'impostazione di `showDrill` su `false` nasconde i pulsanti, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` e `PivotField.hideAllDetails()` sono metodi senza parametri e devono essere richiamati sull'istanza `PivotField` prevista.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che contiene due o più campi nell'area delle righe, come `category` e `product`, visualizza ogni elemento esterno di `category` con i relativi elementi interni di `product` al di sotto.
- Le strutture gerarchiche di grandi dimensioni possono essere difficili da consultare. La compressione degli elementi selezionati produce una relazione riepilogativa, consentendo agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.isDetailHidden`, il controllo a livello di campo tramite `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` e la visibilità dei pulsanti di espansione/compressione tramite `PivotTable.showDrill`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.isDetailHidden` è una proprietà booleana impostabile. Impostarla su `true` per comprimere un elemento e nascondere le righe fornite dal campo riga interno. Impostarla su `false` per espandere l'elemento e visualizzare nuovamente tali righe.
La struttura gerarchica dell'esempio usa `category` come campo riga esterno e `product` come campo riga interno. Recuperare l'elemento `fruit` tramite la raccolta degli elementi pivot, ad esempio `field.getPivotItems().get("fruit")`.
Utilizzare la seguente sequenza per controllare un singolo elemento:
1. Creare la PivotTable di esempio con `sheet.getPivotTables().add("=A1:C6", 1, 4)` e utilizzare direttamente l'oggetto `PivotTable` restituito.
2. Aggiungere prima `category` all'area delle righe e poi `product` alla stessa area. Aggiungere `amount` all'area dei dati.
3. Ottenere l'oggetto `PivotField` corrispondente a `category` dalla raccolta dei campi riga della PivotTable.
4. Impostare `field.getPivotItems().get("fruit").isDetailHidden` su `true` per comprimere solo l'elemento `fruit`.
5. Chiamare `pivotTable.calculateData()` per aggiornare il layout della PivotTable renderizzata.
6. Leggere nuovamente `field.getPivotItems().get("fruit").isDetailHidden` e verificare che il suo valore sia `true`.
7. Salvare la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere in seguito lo stesso elemento, impostare la proprietà `isDetailHidden` su `false` e chiamare nuovamente `pivotTable.calculateData()`.
Il layout previsto prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e visualizza `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e visualizza `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo la compressione di solo `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById("runExample").addEventListener("click", async () => {
                const { AsposeCells } = require("aspose.cells.js");
                const { Workbook, SaveFormat } = AsposeCells;
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const categoryField = pivotTable.rowFields.get(0);
                const fruitItem = categoryField.pivotItems.get("fruit");
                fruitItem.isDetailHidden = true;
                pivotTable.calculateData();
                // The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
                const isDetailHidden = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(isDetailHidden ? "True" : "False"); // This prints: True
                const outputData = workbook.save(SaveFormat.Xlsx);
                if (!outputData || outputData.byteLength === 0) {
                    throw new Error("The output workbook was not created.");
                }
                const blob = new Blob([outputData], {
                    type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                });
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotItem.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">The fruit pivot item is collapsed. Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.hideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.showAllDetails()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi non accettano argomenti.
Applicare l'operazione al campo esterno `category` in modo che ne siano interessati i dettagli interni `product` sotto ciascuna categoria. Chiamare `pivotTable.calculateData()` dopo ogni operazione per aggiornare il layout renderizzato.
Utilizzare la seguente sequenza per controllare un intero campo:
1. Creare la stessa PivotTable di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Ottenere l'oggetto `PivotField` corrispondente a `category` dalla raccolta dei campi riga.
3. Chiamare `categoryField.hideAllDetails()` senza argomenti.
4. Chiamare `pivotTable.calculateData()`.
5. Confermare che rimangano solo `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `categoryField.showAllDetails()` senza argomenti.
7. Chiamare nuovamente `pivotTable.calculateData()`.
8. Confermare che la struttura gerarchica completa venga ripristinata.
9. Salvare la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura gerarchica ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8" />
    <title>Aspose.Cells Example</title>
</head>
<body>
    <h1>Aspose.Cells Example</h1>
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
                const sheet = workbook.worksheets.get(0);
                const cells = sheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = sheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                const categoryField = pivotTable.rowFields.get(0);
                categoryField.hideAllDetails();
                pivotTable.calculateData();
                // Every category item is collapsed after HideAllDetails.
                const fruitHiddenAfterCollapse = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                const vegetableHiddenAfterCollapse = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                categoryField.showAllDetails();
                pivotTable.calculateData();
                // Every category item is expanded again after ShowAllDetails.
                const fruitHiddenAfterExpand = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                const vegetableHiddenAfterExpand = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                document.getElementById("result").innerHTML = `
                    <p style="color: green;">
                        fruit IsDetailHidden after collapse: ${fruitHiddenAfterCollapse ? "True" : "False"}<br />
                        vegetable IsDetailHidden after collapse: ${vegetableHiddenAfterCollapse ? "True" : "False"}<br />
                        fruit IsDetailHidden after expand: ${fruitHiddenAfterExpand ? "True" : "False"}<br />
                        vegetable IsDetailHidden after expand: ${vegetableHiddenAfterExpand ? "True" : "False"}
                    </p>
                    <p style="color: green;">Done! Click the download link to get the result file.</p>
                `;
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotField.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</body>
</html>
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.showDrill` è una proprietà booleana semplice con un valore predefinito di `true`. Corrisponde all'opzione di Excel **Mostra pulsanti di espansione/compressione** in Opzioni tabella pivot.
Impostare `showDrill` su `false` per nascondere i pulsanti `+` e `-` accanto alle etichette di riga. La proprietà viene memorizzata nella definizione della PivotTable come attributo `showDrill` e viene mantenuta dopo il salvataggio e il ricaricamento della cartella di lavoro.
`showDrill` controlla soltanto la visibilità dei pulsanti. Non modifica quali elementi pivot sono espansi o compressi. Non confonderlo con `enableDrilldown`, che controlla la navigazione con doppio clic verso le righe di origine anziché la visualizzazione dei controlli di espansione della struttura.
Utilizzare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga mantenuta:
1. Creare la stessa PivotTable di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Confermare che il valore `showDrill` della nuova PivotTable sia `true`.
3. Impostare `pivotTable.showDrill` su `false` senza modificare `enableDrilldown`.
4. Chiamare `pivotTable.calculateData()` per aggiornare il layout della PivotTable.
5. Salvare la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riaprire la cartella di lavoro salvata, esaminare la prima PivotTable nel primo foglio di lavoro e verificare che `showDrill` rimanga `false`.
I pulsanti `+` e `-` non sono più visualizzati accanto alle etichette di riga. Gli elementi pivot mantengono il loro stato di espansione esistente. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura gerarchica inizialmente espansa rimane espansa.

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
        const runButton = document.getElementById('runExample');
        runButton.disabled = true;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            runButton.disabled = false;
            runButton.addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "category";
                worksheet.cells.get("B1").value = "product";
                worksheet.cells.get("C1").value = "amount";
                worksheet.cells.get("A2").value = "fruit";
                worksheet.cells.get("B2").value = "apple";
                worksheet.cells.get("C2").value = 50;
                worksheet.cells.get("A3").value = "fruit";
                worksheet.cells.get("B3").value = "banana";
                worksheet.cells.get("C3").value = 30;
                worksheet.cells.get("A4").value = "vegetable";
                worksheet.cells.get("B4").value = "carrot";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "vegetable";
                worksheet.cells.get("B5").value = "potato";
                worksheet.cells.get("C5").value = 40;
                worksheet.cells.get("A6").value = "fruit";
                worksheet.cells.get("B6").value = "cherry";
                worksheet.cells.get("C6").value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                // A new PivotTable shows the expand/collapse buttons by default.
                console.log(pivotTable.showDrill ? "True" : "False"); // This prints: True
                pivotTable.showDrill = false;
                pivotTable.calculateData();
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const reloadedWorkbook = new Workbook(new Uint8Array(await blob.arrayBuffer()));
                const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                // ShowDrill stays disabled after the workbook is saved and reloaded.
                console.log(reloadedPivotTable.showDrill ? "True" : "False"); // This prints: False
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputShowDrillButtons.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML =
                    '<p style="color: green;">Done! Drill buttons are disabled, and the setting was preserved after saving and reloading. Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/javascript-cpp/discrete-group-pivot-fields/)
- [Mostra o filtra i primi 10 nella tabella pivot](/cells/it/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Aggiorna la tabella pivot](/cells/it/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}