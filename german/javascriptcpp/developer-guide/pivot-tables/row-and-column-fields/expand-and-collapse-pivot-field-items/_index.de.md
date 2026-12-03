---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie Elemente eines Pivot-Felds in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Schaltflächen zum Erweitern und Reduzieren mit Aspose.Cells for JavaScript via C++ steuern.
keywords: Aspose.Cells, JavaScript via C++, PivotTable, erweitern, reduzieren, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel-PivotTable
type: docs
weight: 100
url: /de/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld enthält jedes Kategorieelement die zugehörigen Produktelemente darunter.
Aspose.Cells stellt drei getrennte Steuerungsmöglichkeiten zur Verwaltung dieser Gliederung bereit:
- `PivotItem.isDetailHidden` steuert den Erweiterungsstatus eines einzelnen Pivot-Elements.
- `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` steuern die Details aller Elemente eines Feldes.
- `PivotTable.showDrill` steuert, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Zeilenbeschriftungsbereich angezeigt werden.
Der Status der Elemente und die Sichtbarkeit der Schaltflächen sind getrennte Aspekte. Wenn `showDrill` auf `false` gesetzt wird, werden die Drilldown-Schaltflächen ausgeblendet; Pivot-Elemente werden dabei weder erweitert noch reduziert.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sind Methoden ohne Parameter und müssen auf der beabsichtigten `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die zwei oder mehr Felder im Zeilenbereich enthält, etwa `category` und `product`, zeigt jedes äußere Kategorieelement mit den darunterliegenden inneren Produktelementen an.
- Große Gliederungen können schwer zu überblicken sein. Durch das Reduzieren ausgewählter Elemente entsteht ein zusammenfassender Bericht, in dem Benutzer die relevanten Elemente bei Bedarf erweitern können.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.isDetailHidden`, auf Feldebene durch `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sowie die Sichtbarkeit der Drilldown-Schaltflächen durch `PivotTable.showDrill`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.isDetailHidden` ist eine setzbare boolesche Eigenschaft. Setzen Sie sie auf `true`, um ein Element zu reduzieren und die untergeordneten Zeilen des inneren Zeilenfelds auszublenden. Setzen Sie sie auf `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Das Beispiel verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das Element `fruit` über die Sammlung der Pivot-Elemente ab, beispielsweise mit `field.getPivotItems().get("fruit")`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.getPivotTables().add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst und `product` anschließend zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder der PivotTable ab.
4. Setzen Sie `field.getPivotItems().get("fruit").isDetailHidden` auf `true`, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.calculateData()` auf, um das dargestellte Layout der PivotTable zu aktualisieren.
6. Rufen Sie `field.getPivotItems().get("fruit").isDetailHidden` erneut ab und überprüfen Sie, dass der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Um dasselbe Element später zu erweitern, setzen Sie die Eigenschaft `isDetailHidden` des Elements auf `false` und rufen Sie erneut `pivotTable.calculateData()` auf.
Das erwartete Layout vor dem Reduzieren von `fruit` lautet:
- `fruit` hat eine Zwischensumme von `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat eine Zwischensumme von `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nachdem nur `fruit` reduziert wurde:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`; dabei werden `carrot` mit `20` und `potato` mit `40` angezeigt.
- `Grand Total` bleibt bei `165`.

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

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.hideAllDetails()` reduziert alle Elemente des ausgewählten Feldes, während `PivotField.showAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie die Operation auf das äußere `category`-Feld an, damit die inneren `product`-Details unterhalb jeder Kategorie ausgeblendet beziehungsweise wieder angezeigt werden. Rufen Sie nach jeder Operation `pivotTable.calculateData()` auf, um das dargestellte Layout zu aktualisieren.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich sowie `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder ab.
3. Rufen Sie `categoryField.hideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` verbleiben.
6. Rufen Sie `categoryField.showAllDetails()` ohne Argumente auf.
7. Rufen Sie erneut `pivotTable.calculateData()` auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt ist.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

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

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.showDrill` ist eine einfache boolesche Eigenschaft mit dem Standardwert `true`. Sie entspricht der Excel-Option **Schaltflächen zum Erweitern/Reduzieren anzeigen** in den PivotTable-Optionen.
Setzen Sie `showDrill` auf `false`, um die Drilldown-Schaltflächen `+` und `-` neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
`showDrill` steuert ausschließlich die Sichtbarkeit der Schaltflächen. Es ändert nicht, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie es nicht mit `enableDrilldown`, das den Drilldown per Doppelklick auf die Quellzeilen steuert und nicht die Anzeige der Steuerelemente zum Erweitern der Gliederung.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und die Persistenz der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich sowie `amount` im Datenbereich.
2. Bestätigen Sie, dass der Wert `showDrill` der neuen PivotTable `true` ist.
3. Setzen Sie `pivotTable.showDrill` auf `false`, ohne `enableDrilldown` zu ändern.
4. Rufen Sie `pivotTable.calculateData()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, rufen Sie die erste PivotTable im ersten Arbeitsblatt ab und bestätigen Sie, dass `showDrill` weiterhin `false` ist.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren vorhandenen Erweiterungsstatus. Da im Beispiel keine Elemente ausdrücklich reduziert werden, bleibt die Gliederung im Standardzustand erweitert.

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

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/javascript-cpp/discrete-group-pivot-fields/)
- [Top 10 in PivotTable anzeigen oder filtern](/cells/de/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}