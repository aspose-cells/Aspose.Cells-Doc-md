---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig att expandera eller komprimera objekt i pivotfält i en Excel-pivottabell, hantera detaljer för ett helt pivotfält och styra knapparna för expandering och komprimering med Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, pivottabell, expandera, komprimera, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, Excel-pivottabell
type: docs
weight: 100
url: /sv/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visas som en kontur. I en kontur med ett yttre `category`-fält och ett inre `product`-fält ligger motsvarande produktobjekt under varje kategoriobjekt.
Aspose.Cells tillhandahåller tre separata kontrollmekanismer för att hantera denna kontur:
- `PivotItem.IsDetailHidden` styr om ett enskilt pivotobjekt är expanderat eller komprimerat.
- `PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` styr detaljerna för varje objekt i ett fält.
- `PivotTable.ShowDrill` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Objektens tillstånd och knapparnas synlighet är oberoende av varandra. Om `ShowDrill` anges till `false` döljs knapparna för expandering och komprimering, men inga pivotobjekt expanderas eller komprimeras.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med sina inre produktobjekt under sig.
- Stora konturer kan bli svåra att överblicka. Genom att komprimera valda objekt skapas en rapport där sammanfattningen visas först, samtidigt som användarna kan expandera relevanta objekt vid behov.
- Aspose.Cells stöder styrning på objektnivå via `PivotItem.IsDetailHidden`, styrning på fältnivå via `PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` samt kontroll av knapparnas synlighet via `PivotTable.ShowDrill`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.IsDetailHidden` är en boolesk egenskap vars värde kan anges. Ange den till `true` för att komprimera ett objekt och dölja de rader som det inre radfältet bidrar med. Ange den till `false` för att expandera objektet och visa raderna igen.
I exempelkonturen är `category` det yttre radfältet och `product` det inre radfältet. Hämta objektet `fruit` med hjälp av strängindexeraren i `PivotItemCollection`, till exempel `field.PivotItems["fruit"]`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa exempel-pivottabellen med `sheet.PivotTables.Add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable`-instansen direkt.
2. Lägg först till `category` i radområdet och sedan `product` i radområdet. Lägg till `amount` i dataområdet.
3. Hämta `PivotField` för `category` från samlingen av radfält.
4. Ange `field.PivotItems["fruit"].IsDetailHidden` till `true` för att endast komprimera objektet `fruit`.
5. Anropa `pivotTable.CalculateData()` för att uppdatera den renderade layouten i pivottabellen.
6. Läs `field.PivotItems["fruit"].IsDetailHidden` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
Om du senare vill expandera samma objekt anger du egenskapen `IsDetailHidden` till `false` och anropar `pivotTable.CalculateData()` igen.
Den förväntade layouten före komprimering av `fruit` är:
- `fruit` har en delsumma på `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma på `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` har komprimerats:
- De underordnade raderna för `fruit` är dolda och raden `fruit` visar `105`.
- `vegetable` förblir expanderat och visar `60`, med `carrot` som visar `20` och `potato` som visar `40`.
- `Grand Total` är fortfarande `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.HideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.ShowAllDetails()` expanderar alla tidigare komprimerade objekt i fältet. Båda metoderna tar inga argument.
Utför åtgärden på det yttre `category`-fältet, så att de inre `product`-detaljerna under varje kategori påverkas. Anropa `pivotTable.CalculateData()` efter varje åtgärd för att uppdatera den renderade layouten.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma exempel-pivottabell med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField` för `category` från samlingen av radfält.
3. Anropa `categoryField.HideAllDetails()` utan argument.
4. Anropa `pivotTable.CalculateData()`.
5. Bekräfta att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` återstår.
6. Anropa `categoryField.ShowAllDetails()` utan argument.
7. Anropa `pivotTable.CalculateData()` igen.
8. Bekräfta att hela konturen har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda konturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.ShowDrill` är en enkel egenskap av typen Boolean med standardvärdet `true`. Det motsvarar Excel-alternativet **Visa knappar för expandering/komprimering** under pivottabellens inställningar.
Ange `ShowDrill` till `false` för att dölja knapparna `+` och `-` bredvid radetiketterna. Egenskapen lagras i pivottabellens definition som attributet `showDrill` och bevaras när arbetsboken sparas och läses in igen.
`ShowDrill` styr endast knapparnas synlighet. Den påverkar inte vilka pivotobjekt som är expanderade eller komprimerade. Blanda inte ihop den med `EnableDrilldown`, som styr drilldown till källraderna vid dubbelklick, inte visningen av kontrollerna för konturens expandering.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen bevaras:
1. Skapa samma exempel-pivottabell med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Bekräfta att den nya pivottabellens `ShowDrill`-värde är `true`.
3. Ange `pivotTable.ShowDrill` till `false` utan att ändra `EnableDrilldown`.
4. Anropa `pivotTable.CalculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, granska den första pivottabellen på det första kalkylbladet i arbetsboken och kontrollera att `ShowDrill` fortfarande är `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt nuvarande expanderade eller komprimerade tillstånd. Eftersom exemplet inte uttryckligen komprimerar några objekt förblir den standardmässigt expanderade konturen expanderad.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/net/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/net/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabell](/cells/sv/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}