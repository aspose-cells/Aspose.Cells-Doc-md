---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att autosortera ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna i ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser av inställningarna för autosortering med Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, pivottabell, autosortering, PivotField, sortBy, SortOrder, getSortSetting, totalsumma, JavaScript, Excel-pivottabell
type: docs
weight: 110
url: /sv/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av metoderna `PivotField.sortBy`, som motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.sortBy(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sorterar objekten efter värdena i ett datafält. Ange `null` som argumentet `cellName` för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller i en värderad för att rangordna objekten endast efter den valda kolumnen eller raden.
- `PivotField.getSortSetting()` returnerar den autosorteringskonfiguration som har tillämpats, i form av ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för det datafält vars värden rangordnar objekten, så `0` avser det första fältet i dataområdet och `1` det andra. `SortOrder` definierar `ASCENDING`, `DESCENDING` och `NATURAL`, där `NATURAL` håller objekten i källordning.
När en sortering har tillämpats ska du anropa `pivotTable.calculateData()` så att det renderade pivottabellområdet återges med den nya objektordningen. Pivotfältets egen `getPivotItems()`-samling behåller källordningen; endast de renderade raderna och kolumnerna ordnas om. Det är därför exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` och `PivotField.getNonAutoSortDefault()` är föråldrade. Även överladdningen `sortBy(SortOrder, int)` med två argument och överladdningen `sortBy(SortOrder, int, PivotLineType, String)` med fyra argument är föråldrade. Använd i stället `sortBy`-metoderna med ett respektive tre argument tillsammans med `PivotField.getSortSetting()`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättast att läsa när de starkaste resultaten kommer först. Att sortera ett radfält efter totalsummorna i ett datafält i fallande ordning flyttar den högsta totalsumman till toppen.
- När en pivottabell placerar ett fält i kolumnområdet är det ofta endast en rad som är intressant att rangordna, till exempel siffrorna för ett enskilt kvartal eller en enskild region. Att sortera efter en vald rad eller kolumn rangordnar objekten efter värdena i den specifika raden eller kolumnen i stället efter totalsummorna.
- Ett arbetsflöde som öppnar sparade arbetsböcker igen kan verifiera en befintlig autosorteringskonfiguration med `PivotField.getSortSetting()` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`PivotField.sortBy(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `pivotTable.calculateData()` har anropats.
Exempeldata innehåller tre regioner i icke-alfabetisk källordning: `West`, `East` och `North`. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa pivottabellen i exemplet med `worksheet.getPivotTables().add("=A1:C7", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.sortBy(SortOrder.ASCENDING)` på radfältet.
5. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Om fältet redan har en värdebaserad autosorteringskonfiguration, ändrar anropet `sortBy(SortOrder)` med ett argument endast konfigurationens sorteringsriktning; det återställer inte fältet till etikettsortering. Kontrollera `PivotField.getSortSetting().getIsSortByLabels()` för att bekräfta vilket läge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `null` rangordnas objekten efter totalsummorna i det datafält som anges av `fieldSortedBy`.
Exempeldata ger regiontotalerna `60` för `West`, `70` för `East` och `80` för `North`. En fallande sortering efter totalsummor flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma pivottabell med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrder.DESCENDING, 0, null)` så att regionerna rangordnas efter totalsummorna i datafältet med index `0`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från `West`, `East`, `North` till rangordningen nedan.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Sortera efter en vald rad eller kolumn**
Samma överladdning med tre argument rangordnar objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den kolumnen eller raden. Alla celler i värdekolumnen fungerar för ett radfält, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer cellens kolumn. Samma sak gäller en värderad för ett kolumnfält. Exemplen använder totalsummscellen. En cell utanför värdekolumnerna, till exempel en radetikettcell eller en cell utanför pivottabellområdet, leder till att `IllegalArgumentException` kastas.
Exemplet placerar nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cellen `E2`, så att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och raden med totalsumma är rad `7`. Kolumn `G` innehåller `Q2`-värdena, vilket gör att `G7` blir totalsummscellen i kolumnen `Q2`.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa pivottabellen i exemplet med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
`Q2`-värdena är `60` för `East`, `50` för `North` och `20` för `West`, så en fallande sortering ger ordningen nedan.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Ett kolumnfält sorteras på samma sätt, med undantaget att den valda cellen anger en rad. Kolumnen med totalsumma är kolumn `H`, och raden `West` är rad `4`, så `H4` är totalsummscellen i raden `West`. Raden `West` innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Hämta inställningarna för automatisk sortering**
`PivotField.getSortSetting()` returnerar den autosorteringskonfiguration som för närvarande är tillämpad på fältet, i form av ett `PivotFieldSortSetting`-objekt. Dess metoder anger hur fältet sorteras:
- `getSortType()` returnerar sorteringsriktningen: `0` för `SortOrder.ASCENDING`, `1` för `SortOrder.DESCENDING` och `2` för `SortOrder.NATURAL`, där `NATURAL` håller objekten i källordning. Ett nytt fält returnerar `2`.
- `isSortByLabels()` returnerar `true` när objekten sorteras efter deras etiketter.
- `getSortBy()` returnerar det nollbaserade indexet för det datafält vars värden rangordnar objekten, eller `-1` när fältet sorteras efter etiketter.
- `getCell()` returnerar namnet på den cell som identifierar den valda värdekolumnen eller värderaden, eller `null` för etikettsorteringar och sorteringar efter totalsummor.
- `getLineTypeSortedBy()` returnerar `2` (`PivotLineType.GRAND_TOTAL`) när objekten rangordnas efter totalsummor och `0` (`PivotLineType.REGULAR`) när de rangordnas efter en vald rad eller kolumn. En etikettsortering returnerar också `2`, så det är `isSortByLabels()` som skiljer lägena åt.
- `isSimpleSort()` returnerar `true` för ett nytt fält och förblir `true` efter att `sortBy`-metoderna har tillämpats.
Konfigurationen lagras tillsammans med pivottabellen och finns kvar när arbetsboken sparas och läses in igen.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-java/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}