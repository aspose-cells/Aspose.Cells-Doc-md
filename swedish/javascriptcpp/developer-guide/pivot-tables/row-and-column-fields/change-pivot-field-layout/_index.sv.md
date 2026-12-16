---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för nästlade radfält i pivottabeller i Aspose.Cells for JavaScript via C++ med konturform, kompakt form, tabellform och konfigurerbara delsummor.
keywords: Aspose.Cells, JavaScript via C++, pivottabell, pivotfält, showInOutlineForm, showInCompactForm, showSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller fler fält placeras i radområdet i en pivottabell, till exempel `region` ovanför `quarter`, placeras objekten i det inre fältet under objekten i det yttre fältet. De standardvärden och de renderade resultat som visas på den här sidan har verifierats med Aspose.Cells for JavaScript via C++ 26.11.
Aspose.Cells styr denna hierarki med hjälp av tre läsbara och skrivbara booleska egenskaper för det yttre fältet `PivotField`. Dessa egenskaper motsvarar följande alternativ under fliken **Layout och utskrift** i Excels dialogruta för fältinställningar:
- `showInOutlineForm`: **Visa etiketter för objekt i konturform**
- `showInCompactForm`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `showSubtotalAtTop`: **Visa delsummor överst i gruppen**
- **`PivotField.showInOutlineForm`**
  - Detta är en läsbar och skrivbar boolesk egenskap.
  - Standardvärdet är `true` för en ny pivottabell.
  - Att sätta den till `false` inaktiverar konturlayouten och ger tabelllayout.
  - I tabelllayouten delar det första objektet i det nästlade fältet rad med den yttre etiketten, den yttre etiketten upprepas inte på de efterföljande detaljraderna och varje grupp avslutas med en separat rad med en delsumma, till exempel `West Total`.
- **`PivotField.showInCompactForm`**
  - Detta är en läsbar och skrivbar boolesk egenskap.
  - Standardvärdet är `true` för en ny pivottabell.
  - När egenskapen är `true` visas etiketterna från det nästlade fältet i samma kolumn som etiketterna för det yttre fältet.
  - Att sätta den till `false` ger det nästlade fältet en egen kolumn och resulterar i den icke-kompakta konturformen.
  - Kompakt form är ett deläge i konturlayouten. Därför påverkar `showInCompactForm` endast renderingen när `showInOutlineForm` är `true`.
- **`PivotField.showSubtotalAtTop`**
  - Detta är en läsbar och skrivbar boolesk egenskap.
  - Standardvärdet är `true` för en ny pivottabell.
  - När den är `true` visas det yttre objektets delsumma på objektets egen rad, överst i gruppen.
  - Att sätta den till `false` placerar delsumman efter gruppens detaljrader i en separat rad märkt med objektets namn följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre egenskaperna interagerar. `showInCompactForm` påverkar endast renderingen när `showInOutlineForm` är `true`, och tabelllayouten som skapas av `showInOutlineForm = false` visar raderna med delsummor under sina grupper oavsett värdet på `showSubtotalAtTop`.
{{% /alert %}}

Tillämpa dessa egenskaper på det yttre radfältet, alltså det fält som omfattar det nästlade fältet. När du har ändrat en egenskap anropar du `pivotTable.calculateData()` så att pivottabellens renderade intervall återspeglar den nya layouten. Egenskapernas värden lagras i pivottabellens definition och behålls när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande parametrlösa genvägar för hela pivottabellen:
- `PivotTable.showInCompactForm()` aktiverar konturformen och den kompakta formen för varje radfält.
- `PivotTable.showInOutlineForm()` aktiverar konturformen och inaktiverar den kompakta formen för varje radfält.
- `PivotTable.showInTabularForm()` inaktiverar båda för varje radfält.
`showInTabularForm()` är en `PivotTable`-metod. För ett enskilt fält nås tabelllayouten genom att sätta fältets egenskap `showInOutlineForm` till `false`.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera nästlade radfält blir bred i konturform eftersom varje fält upptar en kolumn. Kompakt form samlar radetiketterna i en kolumn och sparar plats i sidled.
- **Skapa en lista i tabellform:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och det första objektet i det inre fältet sida vid sida, följs av de återstående detaljraderna och avslutas med en separat rad med en delsumma. Att inaktivera konturlayouten ger detta resultat.
- **Skapa rapporter i bokföringsstil:** En bokföringsrapport kan kräva att varje delsumma kommer efter detaljraderna i gruppen. Att sätta `showSubtotalAtTop` till `false` flyttar varje delsumma till slutet av gruppen.

## **Visa de nästlade etiketterna i en separat kolumn**
`PivotField.showInCompactForm` styr om etiketterna för det nästlade fältet delar kolumn med det yttre fältet. En pivottabell som skapas med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `calculateData()`.
3. Läs den kompakta standardlayouten från de renderade cellerna.
4. Sätt `showInCompactForm` till `false` på `pivotTable.rowFields.get(0)` och anropa `calculateData()` igen.
5. Läs konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Före ändringen ser layouten ut så här:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Kvartalsetiketten delar kolumn E med regionetiketterna, medan värdena upptar kolumn F.
- Det renderade pivotområdet upptar `E2:F12`.
När `showInCompactForm` sätts till `false` flyttas de nästlade etiketterna till en egen kolumn medan konturlayouten förblir aktiverad. Layouten ser då ut så här:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De nästlade etiketterna upptar nu kolumn F, och värdena upptar kolumn G.
- Det renderade pivotområdet utökas till `E2:G12`.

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

## **Stäng av konturlayouten**
`PivotField.showInOutlineForm` styr om fältet använder konturlayouten. Att sätta den till `false` inaktiverar layouten och resulterar i tabellform:
- Det första objektet i det nästlade fältet delar en rad med den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens efterföljande detaljrader.
- Varje grupp avslutas med en separat rad med en delsumma.
- `showInCompactForm` har ingen effekt när `showInOutlineForm` är `false`, så exemplet lämnar egenskapen på sitt standardvärde.
1. Skapa samma pivottabell som i exemplet från grunden.
2. Sätt `showInOutlineForm` till `false` på `pivotTable.rowFields.get(0)` och anropa `calculateData()`.
3. Läs tabelllayouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Gruppen `West` upptar raderna 3–5:
- `E3` är `West`, `F3` är `Q1` och `G3` är `40`.
- `F4` är `Q2` och `G4` är `20`. Regionetiketten saknas på rad 4.
- `E5` är `West Total` och `G5` är `60`.
Gruppen `East` upptar raderna 6–8:
- `E6` är `East`, `F6` är `Q1` och `G6` är `10`.
- `F7` är `Q2` och `G7` är `60`.
- `E8` är `East Total` och `G8` är `70`.
Gruppen `North` upptar raderna 9–11:
- `E9` är `North`, `F9` är `Q1` och `G9` är `30`.
- `F10` är `Q2` och `G10` är `50`.
- `E11` är `North Total` och `G11` är `80`.
`E12` är `Grand Total` och `G12` är `210`. Separata rader med delsummor visas under grupperna i den här layouten oavsett värdet på `showSubtotalAtTop`.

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

## **Visa delsummorna under detaljraderna**
`PivotField.showSubtotalAtTop` styr placeringen av det yttre objektets delsumma. I den kompakta standardlayouten är egenskapen `true`, och en regions delsumma visas på regionens egen rad överst i gruppen. När egenskapen är `false` behåller raden för regionen sin etikett men saknar värde, följt av detaljraderna, och gruppen avslutas med en separat rad som `West Total`.
1. Skapa pivottabellen i exemplet från grunden och anropa `calculateData()`.
2. Skriv ut `regionField.showSubtotalAtTop` och läs `F3` för att visa standardlayouten med delsummor överst.
3. Sätt `regionField.showSubtotalAtTop` till `false` och anropa `calculateData()` igen.
4. Läs den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken igen, hämta `rowFields.get(0)` på nytt och läs `showSubtotalAtTop` för att visa att inställningen lagras i pivottabellen.
Före ändringen upptar pivotområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivotområdet `E2:F15`:
- `E3` är fortfarande `West`, men `F3` är tom.
- `E4` är `Q1` med `40` i `F4`.
- `E5` är `Q2` med `20` i `F5`.
- `E6` är `West Total` med `60` i `F6`.
- Gruppen `East` upptar raderna 7–10 och avslutas med `East Total` och `70` i rad 10.
- Gruppen `North` upptar raderna 11–14 och avslutas med `North Total` och `80` i rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
De separata raderna med delsummor ligger i slutet av varje grupp. Pivotområdet utökas med tre rader eftersom var och en av de tre regionala grupperna får en separat rad med en delsumma.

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

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/javascript-cpp/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/javascript-cpp/manual-sort-pivot-field/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}