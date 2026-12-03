---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar pivotfältsobjekt i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr drillknapparna för expandering och komprimering med Aspose.Cells for Java.
keywords: Aspose.Cells, Java, pivottabell, expandering, komprimering, PivotItem, PivotField, showDrill, isDetailHidden, Excel-pivottabell
type: docs
weight: 100
url: /sv/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visar en kontur. I en kontur med ett yttre `category`-fält och ett inre `product`-fält visas de motsvarande produktobjekten under varje kategoriobjekt.
Aspose.Cells tillhandahåller tre separata kontroller för att hantera den här konturen:
- `PivotItem.isDetailHidden()` och `PivotItem.setDetailHidden(boolean)` styr om ett enskilt pivotobjekt är expanderat eller komprimerat.
- `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` styr detaljerna för varje objekt i ett fält.
- `PivotTable.getShowDrill()` och `PivotTable.setShowDrill(boolean)` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Objektens tillstånd och knapparnas synlighet är oberoende av varandra. Att anropa `pivotTable.setShowDrill(false)` döljer drillknapparna men expanderar eller komprimerar inga pivotobjekt.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` och `PivotField.hideAllDetails()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt tillsammans med de inre produktobjekten under det.
- Stora konturer kan bli svåra att överskåda. Att komprimera valda objekt ger en rapport där sammanfattningen visas först, samtidigt som användarna kan expandera de relevanta objekten vid behov.
- Aspose.Cells stöder styrning på objektnivå med `PivotItem.isDetailHidden()` och `PivotItem.setDetailHidden(boolean)`, styrning på fältnivå med `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` samt styrning av drillknapparnas synlighet med `PivotTable.getShowDrill()` och `PivotTable.setShowDrill(boolean)`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.isDetailHidden()` returnerar om objektet är expanderat eller komprimerat, medan `PivotItem.setDetailHidden(boolean)` ändrar detta tillstånd. Ange värdet till `true` för att komprimera ett objekt och dölja de rader som det inre radfältet bidrar med. Ange värdet till `false` för att expandera objektet och visa de raderna igen.
I exempelkonturen används `category` som yttre radfält och `product` som inre radfält. Hämta objektet `fruit` med hjälp av indexeraren för strängar i `PivotItemCollection`, till exempel `field.getPivotItems().get("fruit")`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa exempelets pivottabell med `sheet.getPivotTables().add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable`-instansen.
2. Lägg till `category` i radområdet först och `product` i radområdet sedan. Lägg till `amount` i dataområdet.
3. Hämta `PivotField`-instansen för `category` från pivottabellens samling med radfält.
4. Anropa `field.getPivotItems().get("fruit").setDetailHidden(true)` för att komprimera endast objektet `fruit`.
5. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens renderade layout.
6. Läs `field.getPivotItems().get("fruit").isDetailHidden()` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
För att expandera samma objekt senare kan du anropa `field.getPivotItems().get("fruit").setDetailHidden(false)` och sedan `pivotTable.calculateData()` igen.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har en delsumma på `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma på `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` har komprimerats:
- Raderna under `fruit` döljs och raden `fruit` visar `105`.
- `vegetable` förblir expanderat och visar `60`, där `carrot` visar `20` och `potato` visar `40`.
- `Grand Total` är fortfarande `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.hideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.showAllDetails()` expanderar alla objekt som tidigare har komprimerats i det fältet. Båda metoderna tar inga parametrar.
Använd metoderna på det yttre `category`-fältet, så att de inre `product`-detaljerna under varje kategori påverkas. Anropa `pivotTable.calculateData()` efter varje åtgärd för att uppdatera pivottabellens renderade layout.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma pivottabell som i exemplet, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField`-instansen för `category` från samlingen med radfält.
3. Anropa `categoryField.hideAllDetails()` utan argument.
4. Anropa `pivotTable.calculateData()`.
5. Kontrollera att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` finns kvar.
6. Anropa `categoryField.showAllDetails()` utan argument.
7. Anropa `pivotTable.calculateData()` igen.
8. Kontrollera att den fullständiga konturen återställs.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda konturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.getShowDrill()` returnerar inställningen för drillknapparnas synlighet. Standardvärdet är `true`. Inställningen motsvarar alternativet **Visa expandera/komprimera-knappar** i dialogrutan PivotTable-inställningar i Excel.
Anropa `pivotTable.setShowDrill(false)` för att dölja drillknapparna `+` och `-` bredvid radetiketterna. Inställningen lagras i pivottabellens definition som attributet `showDrill` och är fortfarande i kraft när arbetsboken sparas och läses in igen.
Inställningen för drillknapparna styr endast deras synlighet. Den ändrar inte vilka pivotobjekt som är expanderade eller komprimerade. Förväxla inte inställningen med `PivotTable.getEnableDrilldown()` och `PivotTable.setEnableDrilldown(boolean)`, som styr om källraderna öppnas vid dubbelklick i stället för om expanderingskontrollerna i konturen visas.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen sparas:
1. Skapa samma pivottabell som i exemplet, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Kontrollera att `pivotTable.getShowDrill()` returnerar `true` för den nya pivottabellen.
3. Anropa `pivotTable.setShowDrill(false)` utan att ändra `pivotTable.getEnableDrilldown()`.
4. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, granska den första pivottabellen i det första kalkylbladet och kontrollera att `pivotTable.getShowDrill()` returnerar `false`.
`+`- och `-`-knapparna visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt befintliga tillstånd, oavsett om de är expanderade eller komprimerade. Eftersom exemplet inte uttryckligen komprimerar några objekt förblir konturen i sitt standardtillstånd expanderad.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/java/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/java/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabell](/cells/sv/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}