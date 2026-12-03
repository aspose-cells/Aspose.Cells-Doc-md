---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att automatiskt sortera ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna i ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser tillbaka inställningarna för automatisk sortering med Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, pivottabell, automatisk sortering, PivotField, SortBy, SortOrder, SortSetting, totalsumma, C#, Excel-pivottabell
type: docs
weight: 110
url: /sv/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordningen. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av metoderna `PivotField.SortBy`, vilka motsvarar alternativen **AutoSort** i en Excel-pivottabell:
- `PivotField.SortBy(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` sorterar objekten efter värdena i ett datafält. Ange `null` som argumentet `cellName` för att rangordna objekten efter totalsummorna, eller ange namnet på en cell i en värdekolumn eller värderad för att rangordna objekten efter endast den valda kolumnen eller raden.
- `PivotField.SortSetting` returnerar den tillämpade konfigurationen för automatisk sortering som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för det datafält vars värden rangordnar objekten, så `0` refererar till det första fältet i dataområdet och `1` till det andra. `SortOrder` har värdena `Ascending`, `Descending` och `Natural`, där `Natural` behåller objekten i källordningen.
När en sortering har tillämpats ska du anropa `PivotTable.CalculateData()` så att det renderade pivottabellområdet återger den nya objektordningen. Fältets `PivotItems`-samling behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är anledningen till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` och `PivotField.NonAutoSortDefault` är föråldrade. Överlagringen `SortBy(SortOrder, int)` med två argument och överlagringen `SortBy(SortOrder, int, PivotLineType, string)` med fyra argument är också föråldrade. Använd i stället metoderna `SortBy` med ett respektive tre argument tillsammans med `PivotField.SortSetting`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättast att läsa när de resultat som presterar bäst kommer först. När ett radfält sorteras efter totalsummorna i ett datafält i fallande ordning flyttas den högsta totalsumman till toppen.
- När en pivottabell placerar ett fält i kolumnområdet är rankningen ofta endast relevant för en enskild rad, till exempel siffrorna för ett kvartal eller en region. När du sorterar efter en vald rad eller kolumn rangordnas objekten efter värdena i den specifika raden eller kolumnen i stället för efter totalsummorna.
- I ett arbetsflöde där sparade arbetsböcker öppnas igen kan en befintlig konfiguration för automatisk sortering verifieras via `PivotField.SortSetting` utan att sorteringen tillämpas igen.

## **Sortera efter etikett**
`PivotField.SortBy(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radetiketterna i alfabetisk stigande ordning efter att `PivotTable.CalculateData()` har anropats.
Exempeldata innehåller tre regioner i icke-alfabetisk källordning: `West`, `East` och `North`. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa en exempelpivottabell med `worksheet.PivotTables.Add("=A1:C7", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.SortBy(SortOrder.Ascending)` på radfältet.
5. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Om fältet redan har en värdebaserad konfiguration för automatisk sortering ändrar anropet `SortBy(SortOrder)` med ett argument endast konfigurationens riktning; det växlar inte tillbaka fältet till etikettsortering. Kontrollera `PivotField.SortSetting.IsSortByLabels` för att bekräfta vilket sorteringsläge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `null` rangordnas objekten efter totalsummorna för det datafält som anges av `fieldSortedBy`.
Exempeldata ger totalsummorna `60` för `West`, `70` för `East` och `80` för `North`. En fallande sortering efter totalsummorna flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma exempelpivottabell med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.SortBy(SortOrder.Descending, 0, null)` så att regionerna rangordnas efter totalsummorna i datafältet med index `0`.
4. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från `West`, `East`, `North` till rangordningen nedan.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **Sortera efter en vald rad eller kolumn**
Samma överlagring med tre argument rangordnar objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den kolumnen eller raden. För ett radfält fungerar valfri cell i värdekolumnen, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer cellens kolumn. Det samma gäller för en rad med värden i ett kolumnfält. Exemplen använder totalsummecellen. En cell utanför värdekolumnerna, till exempel en radetikettcell eller en cell utanför pivottabellområdet, kastar ett `ArgumentOutOfRangeException`.
Exemplet placerar nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cellen `E2`, så att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och raden med totalsumma är rad `7`. Kolumn `G` innehåller `Q2`-värdena, vilket gör att `G7` blir totalsummecellen i kolumnen `Q2`.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa exempelpivottabellen med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.SortBy(SortOrder.Descending, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
`Q2`-värdena är `60` för `East`, `50` för `North` och `20` för `West`, så en fallande sortering ger ordningen nedan.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

Ett kolumnfält sorteras på samma sätt, men den valda cellen anger i stället en rad. Totalsummekolumnen är kolumn `H`, och raden `West` ligger på rad `4`, så `H4` är totalsummecellen i raden `West`. Raden `West` innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **Hämta inställningarna för automatisk sortering**
`PivotField.SortSetting` returnerar den konfiguration för automatisk sortering som för närvarande är tillämpad på fältet, i form av ett `PivotFieldSortSetting`-objekt. Medlemmarna anger hur fältet sorteras:
- `SortType` returnerar sorteringsriktningen enligt `SortOrder`, till exempel `Ascending` eller `Descending`. För ett nytt fält returneras `Natural`, vilket behåller objekten i källordningen.
- `IsSortByLabels` returnerar `true` när objekten sorteras efter sina etiketter.
- `SortBy` returnerar det nollbaserade indexet för det datafält vars värden rangordnar objekten, eller `-1` när fältet sorteras efter etiketter.
- `Cell` returnerar namnet på cellen som identifierar den valda värdekolumnen eller värderaden, eller `null` för etikettsorteringar och totalsummesorteringar.
- `LineTypeSortedBy` returnerar `GrandTotal` när objekten rangordnas efter totalsummor och `Regular` när de rangordnas efter en vald rad eller kolumn. För en etikettsortering returneras också `GrandTotal`, så det är `IsSortByLabels` som skiljer mellan lägena.
- `IsSimpleSort` returnerar `true` för ett nytt fält och förblir `true` efter att `SortBy`-metoderna har tillämpats.
Konfigurationen lagras i pivottabellen och finns kvar när arbetsboken sparas och läses in igen.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/net/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/net/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}