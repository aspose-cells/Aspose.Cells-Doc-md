---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för nästlade radfält i pivottabeller i Aspose.Cells for .NET med konturform, kompakt form, tabellform och konfigurerbara delsummor för pivottabeller.
keywords: Aspose.Cells, .NET, pivottabell, pivotfält, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller fler fält placeras i radområdet i en pivottabell, till exempel `region` ovanför `quarter`, placeras objekten i det inre fältet nästlade under objekten i det yttre fältet. De standardvärden och renderade resultat som visas på den här sidan har verifierats mot Aspose.Cells for .NET 26.11.
Aspose.Cells styr den här nästlingen med hjälp av tre läs- och skrivbara `bool`-egenskaper i det yttre `PivotField`. Egenskaperna motsvarar följande alternativ på fliken **Layout och utskrift** i dialogrutan Fältinställningar i Excel:
- `ShowInOutlineForm`: **Visa etiketter för objekt i konturform**
- `ShowInCompactForm`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `ShowSubtotalAtTop`: **Visa delsummor överst i gruppen**
- **`PivotField.ShowInOutlineForm`**
  - Detta är en `bool`-egenskap som kan läsas och skrivas.
  - Standardvärdet är `true` i en nyskapad pivottabell.
  - Om värdet sätts till `false` inaktiveras konturlayouten och tabelllayouten används i stället.
  - I tabelllayouten ligger det första nästlade objektet på samma rad som den yttre etiketten. Den yttre etiketten upprepas inte på de efterföljande detaljraderna, och varje grupp avslutas med en separat delsummarad, till exempel `West Total`.
- **`PivotField.ShowInCompactForm`**
  - Detta är en `bool`-egenskap som kan läsas och skrivas.
  - Standardvärdet är `true` i en nyskapad pivottabell.
  - När egenskapen är `true` visas etiketter från det nästlade fältet i samma kolumn som etiketterna i det yttre fältet.
  - Om värdet sätts till `false` får det nästlade fältet en egen kolumn, vilket ger den icke-kompakta konturformen.
  - Kompakt form är ett underläge i konturlayouten. Därför påverkar `ShowInCompactForm` endast renderingen när `ShowInOutlineForm` är `true`.
- **`PivotField.ShowSubtotalAtTop`**
  - Detta är en `bool`-egenskap som kan läsas och skrivas.
  - Standardvärdet är `true` i en nyskapad pivottabell.
  - När egenskapen är `true` visas det yttre objektets delsumma på objektets egen rad, överst i gruppen.
  - Om värdet sätts till `false` placeras delsumman efter gruppens detaljrader i en separat rad märkt med objektets namn följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre egenskaperna samverkar. `ShowInCompactForm` påverkar endast renderingen när `ShowInOutlineForm` är `true`, och tabelllayouten som skapas av `ShowInOutlineForm = false` visar rader med delsummor under sina grupper oavsett värdet på `ShowSubtotalAtTop`.
{{% /alert %}}

Använd dessa egenskaper på det yttre radfältet, alltså det fält vars objekt innehåller det nästlade fältet. När du har ändrat en egenskap anropar du `PivotTable.CalculateData()` så att det renderade pivottabellintervallet återspeglar den nya layouten. Värdena för egenskaperna lagras i pivottabellens definition och bibehålls när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller också följande parametrlösa genvägar för hela pivottabellen:
- `PivotTable.ShowInCompactForm()` sätter `ShowInOutlineForm` och `ShowInCompactForm` till `true` för alla radfält.
- `PivotTable.ShowInOutlineForm()` sätter `ShowInOutlineForm` till `true` och `ShowInCompactForm` till `false` för alla radfält.
- `PivotTable.ShowInTabularForm()` sätter båda egenskaperna till `false` för alla radfält.
`ShowInTabularForm()` är en `PivotTable`-metod. För ett enda fält uppnås tabellform genom att sätta fältets `ShowInOutlineForm`-egenskap till `false`.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera nästlade radfält blir bredare i konturform eftersom varje fält upptar en kolumn. Kompakt form håller radetiketterna i en kolumn och sparar horisontellt utrymme.
- **Skapa en tabellformad lista:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och det första inre objektet bredvid varandra, fortsätter med de återstående detaljraderna och avslutas med en separat delsummarad. Om konturlayouten inaktiveras skapas detta resultat.
- **Skapa redovisningsrapporter:** En redovisningsrapport kan kräva att varje delsumma kommer efter detaljraderna i respektive grupp. Om `ShowSubtotalAtTop` sätts till `false` flyttas varje delsumma till gruppens botten.

## **Visa de nästlade etiketterna i en separat kolumn**
`PivotField.ShowInCompactForm` styr om etiketterna för det nästlade fältet ligger i samma kolumn som etiketterna för det yttre fältet. En pivottabell som skapas med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen.
2. Lägg till `region` och sedan `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `CalculateData()`.
3. Läs den kompakta standardlayouten från de renderade cellerna.
4. Ange `ShowInCompactForm` till `false` för `pivotTable.RowFields[0]` och anropa sedan `CalculateData()` igen.
5. Läs konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Före ändringen är layouten följande:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Kvartalsetiketten ligger i samma kolumn E som regionetiketterna, medan värdena ligger i kolumn F.
- Det renderade pivotområdet upptar `E2:F12`.
När `ShowInCompactForm` sätts till `false` flyttas de nästlade etiketterna till en egen kolumn, samtidigt som konturlayouten förblir aktiverad. Layouten blir då följande:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De nästlade etiketterna upptar nu kolumn F, och värdena upptar kolumn G.
- Det renderade pivotområdet utökas till `E2:G12`.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Inaktivera konturlayouten**
`PivotField.ShowInOutlineForm` styr om fältet använder konturlayouten. Om värdet sätts till `false` inaktiveras layouten och en tabellformad ordning skapas:
- Det första nästlade objektet ligger på samma rad som den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens efterföljande detaljrader.
- Varje grupp avslutas med en separat delsummarad.
- `ShowInCompactForm` har ingen effekt när `ShowInOutlineForm` är `false`, så standardvärdet för `ShowInCompactForm` behålls i exemplet.
1. Skapa samma exempel-pivottabell från början.
2. Ange `ShowInOutlineForm` till `false` för `pivotTable.RowFields[0]` och anropa `CalculateData()`.
3. Läs den tabellformade layouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Den tabellformade layouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Gruppen `West` upptar raderna 3–5:
- `E3` är `West`, `F3` är `Q1` och `G3` är `40`.
- `F4` är `Q2` och `G4` är `20`. Regionetiketten saknas i rad 4.
- `E5` är `West Total` och `G5` är `60`.
Gruppen `East` upptar raderna 6–8:
- `E6` är `East`, `F6` är `Q1` och `G6` är `10`.
- `F7` är `Q2` och `G7` är `60`.
- `E8` är `East Total` och `G8` är `70`.
Gruppen `North` upptar raderna 9–11:
- `E9` är `North`, `F9` är `Q1` och `G9` är `30`.
- `F10` är `Q2` och `G10` är `50`.
- `E11` är `North Total` och `G11` är `80`.
`E12` är `Grand Total` och `G12` är `210`. I den här layouten visas separata rader med delsummor under sina respektive grupper oavsett värdet på `ShowSubtotalAtTop`.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Visa delsummorna under detaljraderna**
`PivotField.ShowSubtotalAtTop` bestämmer positionen för det yttre objektets delsumma. I den kompakta standardlayouten är egenskapen `true`, och en regions delsumma visas på regionens egen rad överst i gruppen. När egenskapen är `false` behåller regionraden sin etikett men saknar värde. Detaljraderna följer efter, och en separat rad, till exempel `West Total`, avslutar gruppen.
1. Skapa pivottabellen i exemplet från början och anropa `CalculateData()`.
2. Skriv ut `regionField.ShowSubtotalAtTop` och läs `F3` för att visa standardlayouten med delsummor överst.
3. Ange `regionField.ShowSubtotalAtTop` till `false` och anropa `CalculateData()` igen.
4. Läs den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken igen, hämta `RowFields[0]` på nytt och läs `ShowSubtotalAtTop` för att visa att inställningen lagras i pivottabellen.
Före ändringen upptar pivotområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivotområdet `E2:F15`:
- `E3` är fortfarande `West`, men `F3` är tom.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `West Total` och `F6` är `60`.
- Gruppen `East` upptar raderna 7–10 och avslutas med `East Total` och `70` i rad 10.
- Gruppen `North` upptar raderna 11–14 och avslutas med `North Total` och `80` i rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
De separata raderna med delsummor ligger i slutet av varje grupp. Pivotområdet utökas med tre rader eftersom var och en av de tre regionala grupperna får en separat rad med delsumma.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/net/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/net/manual-sort-pivot-field/)
- [Expandera och komprimera pivotfältsobjekt](/cells/sv/net/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av pivotfältsobjekt](/cells/sv/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}