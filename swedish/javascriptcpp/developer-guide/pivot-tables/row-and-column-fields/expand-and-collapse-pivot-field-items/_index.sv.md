---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar pivotfältsobjekt i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr knapparna för expandering och komprimering med Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, pivottabell, expandera, komprimera, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel-pivottabell
type: docs
weight: 100
url: /sv/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visar en kontur. I en kontur med ett yttre `category`-fält och ett inre `product`-fält visas under varje kategoriobjekt de produktobjekt som hör till kategorin.
Aspose.Cells erbjuder tre separata kontroller för att hantera den här konturen:
- `PivotItem.isDetailHidden` styr om ett enskilt pivotobjekt är expanderat eller komprimerat.
- `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` styr detaljerna för alla objekt i ett fält.
- `PivotTable.showDrill` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Pivotobjektens tillstånd och knapparnas synlighet är oberoende av varandra. Om `showDrill` anges till `false` döljs knapparna för expandering och komprimering, men inga pivotobjekt expanderas eller komprimeras.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` och `PivotField.hideAllDetails()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med de inre produktobjekten under sig.
- Stora konturer kan vara svåra att överblicka. Att komprimera valda objekt ger en rapport där sammanfattningen visas först, samtidigt som användarna kan expandera relevanta objekt vid behov.
- Aspose.Cells stöder kontroll på objektnivå via `PivotItem.isDetailHidden`, kontroll på fältnivå via `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` samt styrning av synligheten för knapparna för expandering och komprimering via `PivotTable.showDrill`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.isDetailHidden` är en boolesk egenskap som kan anges. Ange den till `true` för att komprimera ett objekt och dölja de rader som tillkommer genom det inre radfältet. Ange den till `false` för att expandera objektet och visa raderna igen.
Konturen i exemplet använder `category` som yttre radfält och `product` som inre radfält. Hämta `fruit`-objektet från samlingen av pivotobjekt, till exempel med `field.getPivotItems().get("fruit")`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa exempel-pivottabellen med `sheet.getPivotTables().add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable`-instansen direkt.
2. Lägg först till `category` och därefter `product` i radområdet. Lägg till `amount` i dataområdet.
3. Hämta `PivotField` för `category` från pivottabellens radfältssamling.
4. Ange `field.getPivotItems().get("fruit").isDetailHidden` till `true` för att endast komprimera `fruit`-objektet.
5. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens visade layout.
6. Läs `field.getPivotItems().get("fruit").isDetailHidden` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
Om du senare vill expandera samma objekt anger du dess `isDetailHidden`-egenskap till `false` och anropar `pivotTable.calculateData()` igen.
Den förväntade layouten före komprimering av `fruit` är:
- `fruit` har en delsumma på `105` och visar `apple` med värdet `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma på `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` har komprimerats:
- Raderna under `fruit` är dolda och raden `fruit` visar `105`.
- `vegetable` är fortfarande expanderat och visar `60`, med `carrot` som visar `20` och `potato` som visar `40`.
- `Grand Total` är fortfarande `165`.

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

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.hideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.showAllDetails()` expanderar alla objekt som tidigare komprimerats i samma fält. Båda metoderna tar inga argument.
Använd åtgärden på det yttre `category`-fältet, så att de inre `product`-detaljerna under varje kategori påverkas. Anropa `pivotTable.calculateData()` efter varje åtgärd för att uppdatera den visade layouten.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma exempel-pivottabell, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField` för `category` från radfältssamlingen.
3. Anropa `categoryField.hideAllDetails()` utan argument.
4. Anropa `pivotTable.calculateData()`.
5. Kontrollera att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` återstår.
6. Anropa `categoryField.showAllDetails()` utan argument.
7. Anropa `pivotTable.calculateData()` igen.
8. Kontrollera att den fullständiga konturen har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda konturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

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

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.showDrill` är en vanlig boolesk egenskap med standardvärdet `true`. Den motsvarar Excels alternativ **Visa knappar för expandering och komprimering** för pivottabeller.
Ange `showDrill` till `false` för att dölja knapparna `+` och `-` bredvid radetiketterna. Egenskapen lagras i pivottabellens definition som attributet `showDrill` och bevaras när arbetsboken sparas och läses in igen.
`showDrill` styr endast knapparnas synlighet. Det ändrar inte vilka pivotobjekt som är expanderade eller komprimerade. Förväxla det inte med `enableDrilldown`, som styr navigering till källraderna via dubbelklick, i stället för att visa kontrollerna för expandering och komprimering.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen sparas:
1. Skapa samma exempel-pivottabell, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Kontrollera att `showDrill` är `true` i den nya pivottabellen.
3. Ange `pivotTable.showDrill` till `false` utan att ändra `enableDrilldown`.
4. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, kontrollera den första pivottabellen på det första kalkylbladet och bekräfta att `showDrill` fortfarande är `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt tidigare tillstånd vad gäller expandering och komprimering. Eftersom exemplet inte uttryckligen komprimerar några objekt är konturen fortfarande expanderad i enlighet med standardinställningen.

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

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/javascript-cpp/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabellen](/cells/sv/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}