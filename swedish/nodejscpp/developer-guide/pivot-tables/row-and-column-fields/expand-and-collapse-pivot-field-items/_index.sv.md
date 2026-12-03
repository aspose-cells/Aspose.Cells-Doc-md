---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar pivotfältobjekt i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr knapparna för expandering och komprimering med Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, pivottabell, expandera, komprimera, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel-pivottabell
type: docs
weight: 100
url: /sv/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visar ett kontrollträd. I ett kontrollträd med ett yttre `category`-fält och ett inre `product`-fält visas de motsvarande produktobjekten under varje kategoriobjekt.
Aspose.Cells erbjuder tre separata kontroller för att hantera detta kontrollträd:
- `PivotItem.isDetailHidden` och `PivotItem.setIsDetailHidden(value)` styr det expanderade eller komprimerade tillståndet för ett enskilt pivotobjekt.
- `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` styr om detaljerna för varje objekt i ett fält visas.
- `PivotTable.getShowDrill()` och `PivotTable.setShowDrill(value)` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Pivotobjektens tillstånd och knapparnas synlighet är separata frågor. Att anropa `pivotTable.setShowDrill(false)` döljer knapparna för expandering och komprimering men expanderar eller komprimerar inga pivotobjekt.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` och `PivotField.hideAllDetails()` är metoder utan parametrar och måste anropas på den `PivotField`-instans som avses.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller fler fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med sina inre produktobjekt under sig.
- Stora kontrollträd kan vara svåra att överblicka. Att komprimera valda objekt skapar en rapport där sammanfattningen prioriteras, samtidigt som användarna kan expandera relevanta objekt vid behov.
- Aspose.Cells stöder styrning på objektnivå via `PivotItem.isDetailHidden` och `PivotItem.setIsDetailHidden(value)`, styrning av hela fältet via `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` samt styrning av knapparnas synlighet via `PivotTable.getShowDrill()` och `PivotTable.setShowDrill(value)`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.isDetailHidden` och `PivotItem.setIsDetailHidden(value)` ger åtkomst till det expanderade eller komprimerade tillståndet för ett enskilt pivotobjekt. Ange värdet till `true` för att komprimera ett objekt och dölja de rader som tillhör det inre radfältet. Ange värdet till `false` för att expandera objektet och visa de raderna igen.
I exempelkontrollträdet används `category` som ytterradfält och `product` som inre radfält. Hämta objektet `fruit` med hjälp av strängåtkomsten i `PivotItemCollection`, till exempel `field.getPivotItems().get("fruit")`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa pivottabellen i exemplet med `sheet.getPivotTables().add("=A1:C6", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `category` i radområdet först och `product` i radområdet sedan. Lägg till `amount` i dataområdet.
3. Hämta `PivotField` för `category` från `pivotTable.getRowFields()`.
4. Anropa `field.getPivotItems().get("fruit").setIsDetailHidden(true)` för att endast komprimera objektet `fruit`.
5. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens renderade layout.
6. Läs `field.getPivotItems().get("fruit").isDetailHidden` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
För att expandera samma objekt senare, anropa `field.getPivotItems().get("fruit").setIsDetailHidden(false)` och anropa `pivotTable.calculateData()` igen.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har delsumman `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har delsumman `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` har komprimerats:
- De underordnade raderna för `fruit` är dolda och raden `fruit` visar `105`.
- `vegetable` förblir expanderat och visar `60`; `carrot` visar `20` och `potato` visar `40`.
- `Grand Total` förblir `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.hideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.showAllDetails()` expanderar alla objekt som tidigare komprimerats i det fältet. Båda metoderna tar inga argument.
Tillämpa åtgärden på det yttre `category`-fältet, så att de inre `product`-detaljerna under varje kategori påverkas. Anropa `pivotTable.calculateData()` efter varje åtgärd för att uppdatera pivottabellens renderade layout.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma pivottabell som i exemplet, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField` för `category` från `pivotTable.getRowFields()`.
3. Anropa `categoryField.hideAllDetails()` utan argument.
4. Anropa `pivotTable.calculateData()`.
5. Kontrollera att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` finns kvar.
6. Anropa `categoryField.showAllDetails()` utan argument.
7. Anropa `pivotTable.calculateData()` igen.
8. Kontrollera att det fullständiga kontrollträdet har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Det återställda kontrollträdet innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.getShowDrill()` returnerar ett booleskt värde vars standardvärde är `true`, och `PivotTable.setShowDrill(value)` ändrar värdet. Den här inställningen motsvarar Excel-alternativet **Visa expandera/komprimera-knappar** i alternativdialogen för pivottabeller.
Anropa `pivotTable.setShowDrill(false)` för att dölja knapparna `+` och `-` som används för expandering och komprimering bredvid radetiketterna. Egenskapen lagras i definitionen av pivottabellen som attributet `showDrill` och behålls när arbetsboken sparas och läses in igen.
Den här inställningen styr endast knapparnas synlighet. Den påverkar inte vilka pivotobjekt som är expanderade eller komprimerade. Förväxla den inte med `PivotTable.getEnableDrilldown()` och `PivotTable.setEnableDrilldown(value)`, som styr drilldown till källraderna via dubbelklick i stället för att visa kontrollerna för expandering och komprimering i kontrollträdet.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen sparas:
1. Skapa samma pivottabell som i exemplet, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Kontrollera att värdet från `pivotTable.getShowDrill()` är `true` för den nya pivottabellen.
3. Anropa `pivotTable.setShowDrill(false)` utan att ändra värdet som returneras av `pivotTable.getEnableDrilldown()`.
4. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, granska den första pivottabellen på det första kalkylbladet och kontrollera att `pivotTable.getShowDrill()` är `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt nuvarande tillstånd. Eftersom inga objekt komprimeras uttryckligen i exemplet förblir kontrollträdet expanderat enligt standardinställningen.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-cpp/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabell](/cells/sv/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}