---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable automatisch nach Beschriftungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte sortieren und wie Sie die Einstellungen der automatischen Sortierung mit Aspose.Cells for JavaScript via C++ zurücklesen.
keywords: Aspose.Cells, JavaScript via C++, PivotTable, automatische Sortierung, PivotField, sortBy, SortOrder, sortSetting, Gesamtsumme, JavaScript, Excel-PivotTable
type: docs
weight: 110
url: /de/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge bei. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `pivotField.sortBy` automatisch sortieren. Diese entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `pivotField.sortBy(SortOrder)` sortiert die Elemente nach ihren Beschriftungen. Dies ist die Beschriftungssortierung.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Geben Sie `null` für das Argument `cellName` an, um die Elemente nach Gesamtsummen zu ordnen, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertspalte oder Wertzeile, um sie ausschließlich nach der ausgewählten Spalte oder Zeile zu ordnen.
- `pivotField.sortSetting` gibt die angewendete Konfiguration der automatischen Sortierung als Objekt `PivotFieldSortSetting` zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte die Rangfolge der Elemente bestimmen. `0` verweist dabei auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` stellt `Ascending`, `Descending` und `Natural` bereit, wobei `Natural` die Elemente in ihrer Quellreihenfolge belässt.
Rufen Sie nach dem Anwenden einer Sortierung `pivotTable.calculateData()` auf, damit der dargestellte PivotTable-Bereich die neue Elementreihenfolge widergibt. Die Sammlung der Pivot-Elemente des Felds behält die Quellreihenfolge bei; nur die dargestellten Zeilen und Spalten werden neu angeordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs aus.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` und `pivotField.nonAutoSortDefault` sind als veraltet markiert. Auch die Überladung `sortBy(SortOrder, number)` und die Überladung `sortBy(SortOrder, number, PivotLineType, cellName)` sind als veraltet markiert. Verwenden Sie stattdessen die `sortBy`-Überladungen mit einem beziehungsweise drei Argumenten zusammen mit `pivotField.sortSetting`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in Quellreihenfolge auflistet, ist schwer zu überblicken. Die Sortierung des Zeilenfelds alphabetisch nach den Beschriftungen erzeugt eine stabile, vorhersehbare Reihenfolge.
- Ein Vertriebsbericht ist am besten lesbar, wenn die stärksten Leistungsträger zuerst erscheinen. Die Sortierung eines Zeilenfelds in absteigender Reihenfolge nach den Gesamtsummen eines Datenfelds bringt die höchste Gesamtsumme an den Anfang.
- Wenn eine PivotTable ein Feld im Spaltenbereich platziert, bezieht sich die relevante Rangfolge häufig nur auf eine einzelne Zeile, beispielsweise auf die Zahlen eines einzelnen Quartals oder einer einzelnen Region. Die Sortierung nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte statt nach den Gesamtsummen.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann eine vorhandene Konfiguration der automatischen Sortierung über `pivotField.sortSetting` überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`pivotField.sortBy(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Wird dies auf ein Zeilenfeld angewendet, erscheinen die Zeilenbeschriftungen nach dem Aufruf von `pivotTable.calculateData()` in aufsteigender alphabetischer Reihenfolge.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Beschriftung zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.getPivotTables().add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `pivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der dargestellte PivotTable-Bereich vorhanden ist.
4. Rufen Sie für das Zeilenfeld `regionField.sortBy(SortOrder.Ascending)` auf.
5. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
6. Speichern Sie die Arbeitsmappe unter dem Dateinamen `outputAutoSortByLabel.xlsx`.
Die dargestellten Zeilen wechseln aus der Quellreihenfolge `West`, `East`, `North` in die nachstehend dargestellte alphabetische Reihenfolge.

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
Wenn für das Feld bereits eine Konfiguration für die wertbasierte automatische Sortierung vorliegt, ändert der Aufruf von `sortBy(SortOrder)` mit einem Argument ausschließlich die Sortierrichtung dieser Konfiguration; das Feld wird dadurch nicht auf die Beschriftungssortierung zurückgesetzt. Prüfen Sie `pivotField.sortSetting.isSortByLabels`, um den aktiven Modus festzustellen.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` ordnet die Elemente eines Pivot-Felds nach den Werten eines Datenfelds statt nach ihren Beschriftungen. Wenn `cellName` `null` ist, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` identifizierten Datenfelds eingeordnet.
Die Beispieldaten ergeben die Regionssummen `60` für `West`, `70` für `East` und `80` für `North`. Eine absteigende Sortierung nach den Gesamtsummen setzt `North` daher an die erste Stelle.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einzigem Datenfeld.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der dargestellte PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.sortBy(SortOrder.Descending, 0, null)` auf, damit das Datenfeld mit dem Index `0` die Regionen nach ihren Gesamtsummen einordnet.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe unter dem Dateinamen `outputAutoSortByGrandTotal.xlsx`.
Die dargestellten Zeilen wechseln aus der Reihenfolge `West`, `East`, `North` in die nachstehende Rangfolge.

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

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten ordnet die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle innerhalb dieser Spalte oder Zeile bezeichnet. Bei einem Zeilenfeld kann jede Zelle der Wertspalte verwendet werden – eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Zelle mit der Spaltenüberschrift –, da Aspose.Cells die Zelle ihrer Spalte zuordnet. Bei einem Spaltenfeld gilt Entsprechendes für eine Wertzeile. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertspalten, etwa eine Zelle mit einer Zeilenbeschriftung oder eine Zelle außerhalb des PivotTable-Bereichs, führt zu einem Fehler, da das Argument außerhalb des gültigen Bereichs liegt.
In der Beispiel-PivotTable wird `quarter` nun im Spaltenbereich platziert. Der dargestellte PivotTable-Bereich beginnt bei Zelle `E2`. Daher befinden sich die Quartalsüberschriften in Zeile `3`, die Regionszeilen in den Zeilen `4` bis `6` und die Gesamtsummenzeile in Zeile `7`. Spalte `G` enthält die `Q2`-Werte. Somit ist `G7` die Gesamtsummenzelle der Spalte `Q2`.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der dargestellte PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.sortBy(SortOrder.Descending, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` einzuordnen.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe unter dem Dateinamen `outputAutoSortBySelectedColumn.xlsx`.
Für `East` beträgt der `Q2`-Wert `60`, für `North` `50` und für `West` `20`. Daher ergibt eine absteigende Sortierung die nachstehende Reihenfolge.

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

Ein Spaltenfeld wird auf dieselbe Weise sortiert, jedoch bezeichnet die ausgewählte Zelle eine Zeile. Die Gesamtsummenspalte ist die Spalte `H`, und die Zeile `West` ist Zeile `4`; daher ist `H4` die Gesamtsummenzelle der Zeile `West`. In der Zeile `West` liegen die Werte `Q1` mit `40` und `Q2` mit `20`. Daher stellt eine absteigende Sortierung nach dieser Zeile `Q1` vor `Q2`.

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

## **Einstellungen der automatischen Sortierung abrufen**
`pivotField.sortSetting` gibt die aktuell auf das Feld angewendete Konfiguration der automatischen Sortierung als Objekt `PivotFieldSortSetting` zurück. Die zugehörigen Eigenschaften geben an, wie das Feld sortiert wird:
- `sortType` gibt die Sortierrichtung zurück: `0` für `Ascending`, `1` für `Descending` und `2` für `Natural`, wobei `Natural` die Elemente in ihrer Quellreihenfolge belässt. Ein neues Feld weist `2` auf.
- `isSortByLabels` gibt `1` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden, andernfalls `0`.
- `sortBy` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Rangfolge der Elemente bestimmen, oder `-1`, wenn das Feld nach Beschriftungen sortiert wird.
- `cell` gibt den Namen der Zelle zurück, die die ausgewählte Wertspalte oder Wertzeile bezeichnet, oder eine leere Zeichenfolge für Beschriftungs- und Gesamtsummensortierungen; `JSON.stringify(cell)` gibt `""` aus, wie im Beispiel unten dargestellt.
- `lineTypeSortedBy` gibt `2` (`GrandTotal`) zurück, wenn die Elemente nach Gesamtsummen eingeordnet werden, und `0` (`Regular`), wenn sie nach einer ausgewählten Zeile oder Spalte eingeordnet werden. Eine Beschriftungssortierung meldet ebenfalls `2`; daher unterscheidet `isSortByLabels` die Modi.
- `isSimpleSort` gibt für ein neues Feld `1` zurück. Auch nach Anwendung der Methoden `sortBy` bleibt der Wert `1`.
Die Konfiguration wird in der PivotTable gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.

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

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/javascript-cpp/discrete-group-pivot-fields/)
- [Top 10 in einer PivotTable anzeigen oder filtern](/cells/de/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}