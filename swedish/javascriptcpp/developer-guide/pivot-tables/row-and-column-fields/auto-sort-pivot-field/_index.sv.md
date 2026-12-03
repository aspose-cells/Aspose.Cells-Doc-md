---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att automatiskt sortera ett pivotfält i en pivottabell i Excel efter etiketter, efter totalsummorna i ett datafält eller efter värdena i en vald rad eller kolumn och hur du läser tillbaka inställningarna för automatisk sortering med Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, pivottabell, automatisk sortering, PivotField, sortBy, SortOrder, sortSetting, totalsumma, JavaScript, Excel-pivottabell
type: docs
weight: 110
url: /sv/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av metoderna `pivotField.sortBy`, som motsvarar **AutoSort**-alternativen i en pivottabell i Excel:
- `pivotField.sortBy(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` sorterar objekten efter värdena i ett datafält. Ange `null` som `cellName`-argumentet för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller i en värderad för att rangordna objekten endast efter den valda kolumnen eller raden.
- `pivotField.sortSetting` läser tillbaka den tillämpade konfigurationen för automatisk sortering som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för det datafält vars värden rangordnar objekten, så `0` avser det första fältet i dataområdet och `1` det andra fältet. `SortOrder` definierar `Ascending`, `Descending` och `Natural`, där `Natural` behåller objekten i källordning.
När en sortering har tillämpats ska du anropa `pivotTable.calculateData()` så att det renderade pivottabellområdet speglar den nya objektordningen. Fältets samling med pivotobjekt behåller källordningen; endast de renderade raderna och kolumnerna omordnas, vilket är anledningen till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` och `pivotField.nonAutoSortDefault` är föråldrade. Överlagringarna `sortBy(SortOrder, number)` (två argument) och `sortBy(SortOrder, number, PivotLineType, cellName)` (fyra argument) är också föråldrade. Använd i stället metoderna `sortBy` med ett respektive tre argument tillsammans med `pivotField.sortSetting`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättast att läsa när de bäst presterande objekten kommer först. Att sortera ett radfält efter totalsummorna i ett datafält i fallande ordning flyttar den högsta totalsumman till toppen.
- När en pivottabell placerar ett fält i kolumnområdet är den relevanta rangordningen ofta endast viktig för en rad, till exempel siffrorna för ett enskilt kvartal eller en enskild region. Sortering efter en vald rad eller kolumn rangordnar objekten efter värdena i den specifika raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som öppnar sparade arbetsböcker på nytt kan verifiera en befintlig konfiguration för automatisk sortering via `pivotField.sortSetting` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`pivotField.sortBy(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När det tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `pivotTable.calculateData()` har anropats.
Exempeldata omfattar tre regioner i en källordning som inte är alfabetisk: `West`, `East` och `North`. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa exempelets pivottabell med `worksheet.getPivotTables().add("=A1:C7", 1, 4)` och använd den returnerade `pivotTable` direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet genereras.
4. Anropa `regionField.sortBy(SortOrder.Ascending)` på radfältet.
5. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
Ordningen på de renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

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
Om fältet redan har en värdebaserad konfiguration för automatisk sortering ändrar anropet `sortBy(SortOrder)` endast konfigurationens riktning; det återställer inte fältet till etikettsortering. Kontrollera `pivotField.sortSetting.isSortByLabels` för att bekräfta vilket läge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `null` rangordnas objekten efter totalsummorna i det datafält som anges av `fieldSortedBy`.
Exempeldata ger regionernas totalsummor `60` för `West`, `70` för `East` och `80` för `North`. En fallande sortering efter totalsummor flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma pivottabell som i exemplet med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet genereras.
3. Anropa `regionField.sortBy(SortOrder.Descending, 0, null)` så att regionerna rangordnas efter totalsummorna i datafältet med index `0`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
Ordningen på de renderade raderna ändras från `West`, `East`, `North` till rangordningen nedan.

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

## **Sortera efter en vald rad eller kolumn**
Den överlagrading med tre argument rangordnar på samma sätt objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den valda kolumnen eller raden. För ett radfält fungerar valfri cell i värdekolumnen, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer vilken kolumn cellen tillhör. Detsamma gäller för en rad med värden när fältet är ett kolumnfält. Exemplen använder cellen med totalsumma. En cell utanför värdekolumnerna, till exempel en radetikett eller en cell utanför pivottabellområdet, orsakar ett fel där argumentet ligger utanför det tillåtna intervallet.
Det renderade pivottabellområdet börjar vid cellen `E2`, vilket innebär att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och raden med totalsumma är rad `7`. Kolumn `G` innehåller värdena för `Q2`, vilket gör att `G7` är cellen med totalsumma för kolumnen `Q2`.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa exempelets pivottabell med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet genereras.
3. Anropa `regionField.sortBy(SortOrder.Descending, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
Värdena för `Q2` är `60` för `East`, `50` för `North` och `20` för `West`, så en fallande sortering ger ordningen nedan.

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

Ett kolumnfält sorteras på samma sätt, men den valda cellen identifierar i stället en rad. Kolumnen med totalsumma är kolumn `H`, och raden `West` är rad `4`, så `H4` är cellen med totalsumma för raden `West`. Raden `West` innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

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

## **Hämta inställningarna för automatisk sortering**
`pivotField.sortSetting` returnerar den konfiguration för automatisk sortering som för närvarande är tillämpad på fältet, i form av ett `PivotFieldSortSetting`-objekt. Medlemmarna anger hur fältet sorteras:
- `sortType` returnerar sorteringsriktningen: `0` för `Ascending`, `1` för `Descending` och `2` för `Natural`, där `Natural` behåller objekten i källordning. Ett nytt fält rapporterar `2`.
- `isSortByLabels` returnerar `1` när objekten sorteras efter sina etiketter och `0` annars.
- `sortBy` returnerar det nollbaserade indexet för det datafält vars värden rangordnar objekten, eller `-1` när fältet sorteras efter etiketter.
- `cell` returnerar namnet på den cell som identifierar den valda värdekolumnen eller den valda värderaden, eller en tom sträng för etikettsortering och sortering efter totalsummor; `JSON.stringify(cell)` skriver ut `""`, som exemplet nedan visar.
- `lineTypeSortedBy` returnerar `2` (`GrandTotal`) när objekten rangordnas efter totalsummor och `0` (`Regular`) när de rangordnas efter en vald rad eller kolumn. En etikettsortering rapporterar också `2`, så det är `isSortByLabels` som skiljer lägena åt.
- `isSimpleSort` returnerar `1` för ett nytt fält och förblir `1` efter att `sortBy`-metoderna har tillämpats.
Konfigurationen lagras i pivottabellen och bibehålls när arbetsboken sparas och läses in igen.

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

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/javascript-cpp/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}