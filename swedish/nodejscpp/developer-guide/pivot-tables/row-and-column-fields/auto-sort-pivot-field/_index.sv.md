---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att automatiskt sortera ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna i ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser tillbaka inställningarna för automatisk sortering med Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, pivottabell, automatisk sortering, PivotField, sortBy, SortOrder, PivotFieldSortSetting, totalsummor, JavaScript, Excel-pivottabell
type: docs
weight: 110
url: /sv/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med metoderna `PivotField.sortBy`, som motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.sortBy(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` sorterar objekten efter värdena i ett datafält. Ange `null` som `cellName`-argumentet för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller värderad för att rangordna objekten enbart efter den valda kolumnen eller raden.
- `PivotField.getSortSetting()` returnerar den tillämpade konfigurationen för automatisk sortering som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är ett nollbaserat index för det datafält vars värden används för att rangordna objekten. `0` avser alltså det första fältet i dataområdet och `1` det andra. `SortOrder` definierar `Ascending`, `Descending` och `Natural`, där `Natural` behåller objekten i deras källordning.
När en sortering har tillämpats ska du anropa `pivotTable.calculateData()` så att det renderade pivottabellområdet visar den nya objektordningen. Samlingen `pivotField.getPivotItems()` för fältet självt behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är därför skälet till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField` och `PivotField.nonAutoSortDefault` är föråldrade. Överladdningen `sortBy(SortOrder, number)` med två argument och överladdningen `sortBy(SortOrder, number, PivotLineType, string)` med fyra argument är också föråldrade. Använd i stället `sortBy`-metoderna med ett respektive tre argument tillsammans med `PivotField.getSortSetting()`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En säljrapport är lättare att läsa när de starkaste resultaten kommer först. Att sortera ett radfält efter totalsummorna i ett datafält i fallande ordning flyttar den största totalen till toppen.
- När en pivottabell placerar ett fält i kolumnområdet är rangordningen ofta intressant endast för en rad, till exempel värdena för ett enskilt kvartal eller en enskild region. Sortering efter en vald rad eller kolumn rangordnar objekten efter värdena i den specifika raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som återöppnar sparade arbetsböcker kan verifiera en befintlig konfiguration för automatisk sortering via `PivotField.getSortSetting()` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`PivotField.sortBy(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radernas etiketter i stigande alfabetisk ordning efter att `pivotTable.calculateData()` har anropats.
Exempeldata innehåller tre regioner i en källordning som inte är alfabetisk: `West`, `East` och `North`. `sales`-kolumnen är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa pivottabellen i exemplet med `worksheet.getPivotTables().add("=A1:C7", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.sortBy(SortOrder.Ascending)` på radfältet.
5. Anropa `pivotTable.calculateData()` igen och läs etiketterna i de renderade raderna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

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
Om fältet redan har en konfiguration för automatisk sortering som baseras på värden ändrar anropet med ett argument till `sortBy(SortOrder)` endast riktningen på den konfigurationen; det återställer inte fältet till etikettsortering. Kontrollera `PivotField.getSortSetting().getIsSortByLabels()` för att bekräfta vilket sorteringsläge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `null` rangordnas objekten efter totalsummorna i det datafält som `fieldSortedBy` identifierar.
Med exempeldata är regionernas totalsummor `60` för `West`, `70` för `East` och `80` för `North`. En sortering i fallande ordning efter totalsummorna flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma pivottabell som i exemplet, med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrder.Descending, 0, null)` så att datafältet med index `0` rangordnar regionerna efter deras totalsummor.
4. Anropa `pivotTable.calculateData()` igen och läs etiketterna i de renderade raderna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till rankningen nedan.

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

## **Sortera efter en vald rad eller kolumn**
Överladdningen med tre argument rangordnar på samma sätt objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den aktuella kolumnen eller raden. Varje cell i en värdekolumn fungerar för ett radfält, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells avgör vilken kolumn cellen hör till. Det motsvarande gäller för en värderad och ett kolumnfält. I exemplen används totalsummecellen. En cell utanför värdekolumnerna, till exempel en cell med en radetikett eller en cell utanför pivottabellområdet, utlöser ett fel om ett värde ligger utanför intervallet.
I exemplet placeras nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cell `E2`, så kvartalsrubrikerna ligger i rad `3`, regionraderna upptar rad `4` till `6` och totalsummaraden är rad `7`. Kolumn `G` innehåller `Q2`-värdena, vilket gör att `G7` är totalsummecellen i `Q2`-kolumnen.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa pivottabellen i exemplet med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrder.Descending, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.calculateData()` igen och läs etiketterna i de renderade raderna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
`Q2`-värdena är `60` för `East`, `50` för `North` och `20` för `West`, så en sortering i fallande ordning ger ordningen nedan.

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

Ett kolumnfält sorteras på samma sätt, men den valda cellen identifierar i detta fall en rad. Totalsummakolumnen är kolumn `H`, och `West`-raden är rad `4`, så `H4` är totalsummecellen i `West`-raden. `West`-raden innehåller `Q1` med `40` och `Q2` med `20`, så en sortering i fallande ordning efter den raden placerar `Q1` före `Q2`.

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

## **Hämta inställningarna för automatisk sortering**
Egenskapen `sortSetting` för ett pivotfält, som också exponeras via metoden `getSortSetting()`, returnerar den konfiguration för automatisk sortering som för närvarande är tillämpad på fältet, i form av ett `PivotFieldSortSetting`-objekt. Medlemmarna anger hur fältet sorteras:
- `sortType` returnerar sorteringsriktningen: `0` för `Ascending`, `1` för `Descending` och `2` för `Natural`, där `Natural` behåller objekten i deras källordning. Ett nytt fält returnerar `2`.
- `isSortByLabels` returnerar `true` när objekten sorteras efter deras etiketter.
- `sortBy` returnerar ett nollbaserat index för det datafält vars värden används för att rangordna objekten, eller `-1` när fältet sorteras efter etiketter.
- `cell` returnerar namnet på den cell som identifierar den valda värdekolumnen eller värderaden, eller en tom sträng (`""`) vid etikettsortering och totalsummossortering. Därför skriver kontrollen `cell == null` nedan ut `false`.
- `lineTypeSortedBy` returnerar `2` (`GrandTotal`) när objekten rangordnas efter totalsummor och `0` (`Regular`) när de rangordnas efter en vald rad eller kolumn. Etikettsortering returnerar också `2`, så `isSortByLabels` är den medlem som skiljer sorteringslägena åt.
- `isSimpleSort` returnerar `true` för ett nytt fält och fortsätter att returnera `true` efter att metoderna `sortBy` har tillämpats.
Konfigurationen lagras i pivottabellen och återfinns när arbetsboken sparas och läses in igen.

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

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-cpp/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}