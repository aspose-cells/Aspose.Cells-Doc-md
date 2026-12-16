---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Lernen Sie, wie Sie in Aspose.Cells for JavaScript via C++ die Layouts verschachtelter PivotTable-Zeilenfelder mithilfe der Gliederungsform, der Kompaktform, der tabellarischen Form und konfigurierbarer PivotTable-Zwischensummen ändern.
keywords: Aspose.Cells, JavaScript via C++, PivotTable, Pivot-Feld, showInOutlineForm, showInCompactForm, showSubtotalAtTop, Gliederungsform, Kompaktform, tabellarische Form, Zwischensummen
type: docs
weight: 130
url: /de/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, beispielsweise `region` über `quarter`, werden die Elemente des inneren Felds unter den Elementen des äußeren Felds verschachtelt. Die auf dieser Seite gezeigten Standardwerte und Darstellungsergebnisse wurden mit Aspose.Cells for JavaScript via C++ 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung durch drei les- und schreibbare boolesche Eigenschaften des äußeren `PivotField`. Diese Eigenschaften entsprechen den folgenden Optionen im Dialogfeld „Feldeinstellungen“ von Excel auf der Registerkarte **Layout & Druck**:
- `showInOutlineForm`: **Elementbezeichnungen in Gliederungsform anzeigen**
- `showInCompactForm`: **Bezeichnungen des nächsten Felds in derselben Spalte anzeigen (Kompaktform)**
- `showSubtotalAtTop`: **Zwischensummen am oberen Rand der Gruppe anzeigen**
- **`PivotField.showInOutlineForm`**
  - Hierbei handelt es sich um eine les- und schreibbare boolesche Eigenschaft.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn Sie sie auf `false` setzen, wird das Gliederungslayout deaktiviert und das tabellarische Layout verwendet.
  - Im tabellarischen Layout belegt das erste verschachtelte Element dieselbe Zeile wie die äußere Bezeichnung. Die äußere Bezeichnung wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile, beispielsweise `West Total`.
- **`PivotField.showInCompactForm`**
  - Hierbei handelt es sich um eine les- und schreibbare boolesche Eigenschaft.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Solange die Eigenschaft `true` ist, erscheinen die Bezeichnungen des verschachtelten Felds in derselben Spalte wie die Bezeichnungen des äußeren Felds.
  - Wenn Sie sie auf `false` setzen, erhält das verschachtelte Feld eine eigene Spalte, wodurch die nicht kompakte Gliederungsform entsteht.
  - Die Kompaktform ist ein Untermodus des Gliederungslayouts. Daher beeinflusst `showInCompactForm` nur die Darstellung, solange `showInOutlineForm` `true` bleibt.
- **`PivotField.showSubtotalAtTop`**
  - Hierbei handelt es sich um eine les- und schreibbare boolesche Eigenschaft.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn sie `true` ist, wird die Zwischensumme eines äußeren Elements in der Zeile des Elements am oberen Rand seiner Gruppe angezeigt.
  - Wenn Sie sie auf `false` setzen, wird die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile platziert, die mit dem Elementnamen gefolgt vom Wort `Total` beschriftet ist, beispielsweise `West Total`.

{{% alert color="primary" %}}
Die drei Eigenschaften wirken aufeinander ein. `showInCompactForm` beeinflusst die Darstellung nur, solange `showInOutlineForm` `true` ist, und das durch `showInOutlineForm = false` erzeugte tabellarische Layout zeigt die Zwischensummenzeilen unabhängig vom Wert von `showSubtotalAtTop` unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Eigenschaften auf das äußere Zeilenfeld an, also auf das Feld, dem das verschachtelte Feld untergeordnet ist. Nachdem Sie eine Eigenschaft geändert haben, rufen Sie `pivotTable.calculateData()` auf, damit der dargestellte PivotTable-Bereich das neue Layout widerspiegelt. Die Eigenschaftswerte werden in der PivotTable-Definition gespeichert und bleiben beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells bietet außerdem die folgenden parameterlosen Methoden für die gesamte PivotTable an:
- `PivotTable.showInCompactForm()` aktiviert für jedes Zeilenfeld sowohl die Gliederungsform als auch die Kompaktform.
- `PivotTable.showInOutlineForm()` aktiviert für jedes Zeilenfeld die Gliederungsform und deaktiviert die Kompaktform.
- `PivotTable.showInTabularForm()` deaktiviert für jedes Zeilenfeld sowohl die Gliederungsform als auch die Kompaktform.
`showInTabularForm()` ist eine `PivotTable`-Methode. Für ein einzelnes Feld wird das tabellarische Layout erreicht, indem Sie die Eigenschaft `showInOutlineForm` dieses Felds auf `false` setzen.

## **Mögliche Anwendungsfälle**
- **Reduzieren der horizontalen Breite:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird im Gliederungslayout horizontal breit, da jedes Feld eine Spalte belegt. Die Kompaktform fasst die Zeilenbezeichnungen in einer Spalte zusammen und spart horizontalen Platz.
- **Erstellen einer tabellarischen Liste:** Einige Leser bevorzugen eine Liste, in der jede Gruppe mit der äußeren Bezeichnung und dem ersten inneren Element nebeneinander beginnt, mit den übrigen Detailzeilen fortgesetzt wird und mit einer separaten Zwischensummenzeile endet. Das Deaktivieren des Gliederungslayouts erzeugt dieses Ergebnis.
- **Erstellen buchhaltungsorientierter Berichte:** In buchhaltungsorientierten Berichten wird möglicherweise erwartet, dass jede Zwischensumme den Detailzeilen ihrer Gruppe folgt. Wenn Sie `showSubtotalAtTop` auf `false` setzen, wird jede Zwischensumme an das Ende der Gruppe verschoben.

## **Verschachtelte Bezeichnungen in einer separaten Spalte anzeigen**
`PivotField.showInCompactForm` steuert, ob die Bezeichnungen des verschachtelten Felds dieselbe Spalte wie die Bezeichnungen des äußeren Felds belegen. Eine mit Aspose.Cells erstellte PivotTable verwendet zunächst die Kompaktform.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `calculateData()` auf.
3. Ermitteln Sie das kompakte Standardlayout anhand der dargestellten Zellen.
4. Setzen Sie `showInCompactForm` für `pivotTable.rowFields.get(0)` auf `false` und rufen Sie anschließend erneut `calculateData()` auf.
5. Ermitteln Sie das Gliederungslayout und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbezeichnung und die Regionsbezeichnungen belegen Spalte E, während die Werte Spalte F belegen.
- Der dargestellte Pivot-Bereich erstreckt sich über `E2:F12`.
Nachdem `showInCompactForm` auf `false` gesetzt wurde, werden die verschachtelten Bezeichnungen in ihre eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Bezeichnungen belegen nun die Spalte F, während die Werte die Spalte G belegen.
- Der dargestellte Pivot-Bereich wächst auf `E2:G12`.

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

## **Gliederungslayout deaktivieren**
`PivotField.showInOutlineForm` steuert, ob das Feld das Gliederungslayout verwendet. Wenn Sie die Eigenschaft auf `false` setzen, wird dieses Layout deaktiviert und eine tabellarische Anordnung erzeugt:
- Das erste verschachtelte Element belegt dieselbe Zeile wie die äußere Bezeichnung.
- Die äußere Bezeichnung wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `showInCompactForm` hat keine Wirkung, solange `showInOutlineForm` `false` ist. Daher bleibt sie im Beispiel auf ihrem Standardwert.
1. Erstellen Sie dieselbe Beispiel-PivotTable erneut.
2. Setzen Sie `showInOutlineForm` für `pivotTable.rowFields.get(0)` auf `false` und rufen Sie `calculateData()` auf.
3. Ermitteln Sie das tabellarische Layout anhand der dargestellten Zellen.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout erstreckt sich über `E2:G12`. Seine Überschriften sind `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe West belegt die Zeilen 3–5:
- `E3` ist `West`, `F3` ist `Q1` und `G3` ist `40`.
- `F4` ist `Q2` und `G4` ist `20`. Die Regionsbezeichnung fehlt in Zeile 4.
- `E5` ist `West Total` und `G5` ist `60`.
Die Gruppe East belegt die Zeilen 6–8:
- `E6` ist `East`, `F6` ist `Q1` und `G6` ist `10`.
- `F7` ist `Q2` und `G7` ist `60`.
- `E8` ist `East Total` und `G8` ist `70`.
Die Gruppe North belegt die Zeilen 9–11:
- `E9` ist `North`, `F9` ist `Q1` und `G9` ist `30`.
- `F10` ist `Q2` und `G10` ist `50`.
- `E11` ist `North Total` und `G11` ist `80`.
`E12` ist `Grand Total` und `G12` ist `210`. In diesem Layout werden unabhängig vom Wert von `showSubtotalAtTop` separate Zwischensummenzeilen unterhalb der jeweiligen Gruppen angezeigt.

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

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.showSubtotalAtTop` steuert die Position der Zwischensumme eines äußeren Elements. In der standardmäßigen Kompaktform ist die Eigenschaft `true`, und die Zwischensumme einer Region wird in der Regionszeile am oberen Rand der jeweiligen Gruppe angezeigt. Ist die Eigenschaft `false`, behält die Regionszeile ihre Bezeichnung, enthält jedoch keinen Wert; danach folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable von Grund auf und rufen Sie `calculateData()` auf.
2. Geben Sie `regionField.showSubtotalAtTop` aus und lesen Sie `F3` aus, um das Standardlayout mit Zwischensummen am oberen Rand zu veranschaulichen.
3. Setzen Sie `regionField.showSubtotalAtTop` auf `false` und rufen Sie erneut `calculateData()` auf.
4. Ermitteln Sie das neue Layout und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie `rowFields.get(0)` erneut ab und lesen Sie `showSubtotalAtTop` aus, um zu zeigen, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung erstreckt sich der Pivot-Bereich über `E2:F12`:
- `E3` ist `West` und `F3` ist `60`.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `East`.
Nach der Änderung erstreckt sich der Pivot-Bereich über `E2:F15`:
- `E3` bleibt `West`, `F3` ist jedoch leer.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `West Total` und `F6` ist `60`.
- Die Gruppe East belegt die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe North belegt die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` ist `Grand Total` und `F15` ist `210`.
Die separaten Zwischensummenzeilen werden am unteren Rand jeder Gruppe angezeigt. Der Pivot-Bereich wächst um drei Zeilen, da jede der drei regionalen Gruppen eine separate Zwischensummenzeile erhält.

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

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/javascript-cpp/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/javascript-cpp/manual-sort-pivot-field/)
- [Elemente eines Pivot-Felds erweitern und reduzieren](/cells/de/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}