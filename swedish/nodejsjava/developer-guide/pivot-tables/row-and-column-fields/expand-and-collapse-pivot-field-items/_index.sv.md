---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar pivotfältsobjekt i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr knapparna för expandering och komprimering med Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, pivottabell, expandera, komprimera, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel-pivottabell
type: docs
weight: 100
url: /sv/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visar en hierarkisk struktur. I en hierarki med ett yttre `category`-fält och ett inre `product`-fält innehåller varje kategoriobjekt de motsvarande produktobjekten under sig.
Aspose.Cells tillhandahåller tre separata kontroller för att hantera denna struktur:
- `PivotItem.setDetailHidden(Boolean)` styr det expanderade eller komprimerade tillståndet för ett enskilt pivotobjekt.
- `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` styr detaljerna för varje objekt i ett fält.
- `PivotTable.setShowDrill(Boolean)` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Objektens tillstånd och knapparnas synlighet är separata frågor. Att anropa `pivotTable.setShowDrill(false)` döljer knapparna för expandering och komprimering men expanderar eller komprimerar inga pivotobjekt.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` och `PivotField.hideAllDetails()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med sina inre produktobjekt under sig.
- Stora hierarkiska strukturer kan bli svåra att överblicka. Genom att komprimera valda objekt skapas en sammanfattande rapport, samtidigt som användare kan expandera relevanta objekt vid behov.
- Aspose.Cells erbjuder styrning på objektnivå via `PivotItem.setDetailHidden(Boolean)`, fältomfattande styrning via `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` samt kontroll av knapparnas synlighet via `PivotTable.setShowDrill(Boolean)`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.setDetailHidden(Boolean)` styr om detaljerna är dolda för ett enskilt pivotobjekt. Ange `true` för att komprimera ett objekt och dölja de rader som det inre radfältet tillför. Ange `false` för att expandera objektet och visa raderna igen.
Exempelstrukturen använder `category` som yttre radfält och `product` som inre radfält. Hämta `fruit`-objektet via den strängbaserade åtkomsten i `PivotItemCollection`, till exempel `field.getPivotItems().get("fruit")`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa pivottabellen i exemplet med `sheet.getPivotTables().add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable` direkt.
2. Lägg till `category` i radområdet först och `product` i radområdet därefter. Lägg till `amount` i dataområdet.
3. Hämta `PivotField`-objektet för `category` från pivottabellens radfältssamling.
4. Anropa `field.getPivotItems().get("fruit").setDetailHidden(true)` för att endast komprimera `fruit`-objektet.
5. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens återgivna layout.
6. Anropa `field.getPivotItems().get("fruit").isDetailHidden()` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken med `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
Anropa `setDetailHidden(false)` på objektet och anropa `pivotTable.calculateData()` igen för att expandera samma objekt senare.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har en delsumma på `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma på `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter komprimering av endast `fruit`:
- De underordnade raderna för `fruit` är dolda och raden `fruit` visar `105`.
- Objektet `vegetable` förblir expanderat och visar `60`, med `carrot` som visar `20` och `potato` som visar `40`.
- `Grand Total` är fortfarande `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.hideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.showAllDetails()` expanderar alla objekt som tidigare komprimerats i fältet. Båda metoderna tar inga argument.
Tillämpa åtgärden på det yttre `category`-fältet, så att de inre `product`-detaljerna under varje kategori påverkas. Anropa `pivotTable.calculateData()` efter varje åtgärd för att uppdatera pivottabellens återgivna layout.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma pivottabell, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField`-objektet för `category` från pivottabellens radfältssamling.
3. Anropa `categoryField.hideAllDetails()` utan argument.
4. Anropa `pivotTable.calculateData()`.
5. Kontrollera att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` visas.
6. Anropa `categoryField.showAllDetails()` utan argument.
7. Anropa `pivotTable.calculateData()` igen.
8. Kontrollera att den fullständiga hierarkin har återställts.
9. Spara arbetsboken med `workbook.save("outputExpandCollapsePivotField.xlsx")`.
Den återställda strukturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```javascript
const AsposeCells = require("aspose.cells");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.getShowDrill()` och `PivotTable.setShowDrill(Boolean)` ger åtkomst till en Boolean-egenskap vars standardvärde är `true`. Det motsvarar Excel-alternativet **Visa knappar för expandering/komprimering** i PivotTable-inställningarna.
Anropa `pivotTable.setShowDrill(false)` för att dölja knapparna `+` och `-` bredvid radetiketterna. Egenskapen lagras i pivottabellens definition som attributet `showDrill` och bevaras när arbetsboken sparas och läses in igen.
`getShowDrill()` styr endast knapparnas synlighet. Den ändrar inte vilka pivotobjekt som är expanderade eller komprimerade. Undvik att förväxla den med `getEnableDrilldown()` och `setEnableDrilldown(Boolean)`, som styr drilldown till källraderna vid dubbelklick i stället för visningen av kontrollerna för expandering och komprimering.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen bevaras:
1. Skapa samma pivottabell, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Kontrollera att `pivotTable.getShowDrill()` returnerar `true` för den nya pivottabellen.
3. Anropa `pivotTable.setShowDrill(false)` utan att ändra inställningen `EnableDrilldown`.
4. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken med `workbook.save("outputShowDrillButtons.xlsx")`.
6. Öppna den sparade arbetsboken igen, kontrollera den första pivottabellen på det första kalkylbladet och verifiera att `getShowDrill()` returnerar `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt befintliga expansionstillstånd. Eftersom exemplet inte uttryckligen komprimerar några objekt förblir dess standardexpanderade struktur expanderad.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-java/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabell](/cells/sv/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}