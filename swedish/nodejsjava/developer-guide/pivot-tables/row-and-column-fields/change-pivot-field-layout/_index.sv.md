---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för kapslade radfält i pivottabeller med Aspose.Cells for Node.js via Java, med konturform, kompakt form, tabellform och konfigurerbara delsummor i pivottabeller.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, pivottabell, pivotfält, showInOutlineForm, showInCompactForm, showSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller flera fält placeras i radområdet i en pivottabell, till exempel `region` ovanför `quarter`, placeras objekten i det inre fältet under objekten i det yttre fältet. Standardvärdena och de renderade resultat som visas på den här sidan har verifierats med Aspose.Cells for Node.js via Java 26.11.
Aspose.Cells styr den här nästlingen via tre läs- och skrivbara `Boolean`-inställningar på det yttre `PivotField`-objektet, som exponeras via JavaBean-accessorer. Inställningarna motsvarar följande alternativ under fliken **Layout och utskrift** i Excels dialogruta för fältinställningar:
- Konturlayout (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **Visa objektetiketter i konturform**
- Kompakt layout (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- Delsummans placering (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **Visa delsummor överst i gruppen**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Detta är en läs- och skrivbar `Boolean`-inställning.
  - Standardvärdet är `true` i en nyligen skapad pivottabell.
  - Om inställningen sätts till `false` stängs konturlayouten av och tabelllayouten används.
  - I tabelllayouten ligger det första kapslade objektet på samma rad som den yttre etiketten, den yttre etiketten upprepas inte på de efterföljande detaljraderna och varje grupp avslutas med en separat rad med delsumma, till exempel `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Detta är en läs- och skrivbar `Boolean`-inställning.
  - Standardvärdet är `true` i en nyligen skapad pivottabell.
  - När inställningen är `true` visas etiketterna för det kapslade fältet i samma kolumn som etiketterna för det yttre fältet.
  - Om inställningen sätts till `false` tilldelas det kapslade fältet en egen kolumn, vilket ger den icke-kompakta konturformen.
  - Kompakt form är ett delläge i konturlayouten. Därför påverkar `setShowInCompactForm(Boolean)` endast renderingen när `getShowInOutlineForm()` returnerar `true`.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Detta är en läs- och skrivbar `Boolean`-inställning.
  - Standardvärdet är `true` i en nyligen skapad pivottabell.
  - När inställningen är `true` visas delsumman för ett objekt i det yttre fältet på objektets egen rad, överst i gruppen.
  - Om inställningen sätts till `false` placeras delsumman efter gruppens detaljrader i en separat rad som är märkt med objektets namn följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre inställningarna samverkar. `setShowInCompactForm(Boolean)` påverkar endast renderingen när `getShowInOutlineForm()` returnerar `true`, och tabelllayouten som skapas av `setShowInOutlineForm(false)` visar delsummorna under sina grupper oavsett vilket värde `getShowSubtotalAtTop()` returnerar.
{{% /alert %}}

Tillämpa inställningarna på det yttre radfältet, alltså det fält som innehåller det kapslade fältet. När du har ändrat en inställning ska du anropa `pivotTable.calculateData()` så att det renderade intervallet i pivottabellen återspeglar den nya layouten. Inställningsvärdena lagras i pivottabellens definition och bevaras när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande parameterlösa genvägar för hela pivottabellen:
- `PivotTable.showInCompactForm()` aktiverar både konturformen och den kompakta formen för varje radfält.
- `PivotTable.showInOutlineForm()` aktiverar konturformen och inaktiverar den kompakta formen för varje radfält.
- `PivotTable.showInTabularForm()` inaktiverar både konturformen och den kompakta formen för varje radfält.
`showInTabularForm()` är en `PivotTable`-metod. För ett enskilt fält nås tabelllayouten genom att anropa `setShowInOutlineForm(false)` på fältet.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera kapslade radfält blir bred i konturform eftersom varje fält upptar en kolumn. Kompakt form håller radetiketterna i en kolumn och sparar horisontellt utrymme.
- **Skapa en lista i tabellform:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och det första inre objektet sida vid sida, fortsätter med de återstående detaljraderna och avslutas med en separat rad med delsumma. När konturlayouten stängs av blir resultatet så här.
- **Skapa bokföringsrapporter:** En bokföringsrapport kan kräva att varje delsumma placeras efter gruppens detaljrader. Anropet till `setShowSubtotalAtTop(false)` flyttar varje delsumma till slutet av gruppen.

## **Visa de kapslade etiketterna i en separat kolumn**
`PivotField.getShowInCompactForm()` och `PivotField.setShowInCompactForm(Boolean)` avgör om etiketterna för det kapslade fältet visas i samma kolumn som etiketterna för det yttre fältet. En pivottabell som skapats med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `pivotTable.calculateData()`.
3. Läs av den kompakta standardlayouten i de renderade cellerna.
4. Anropa `setShowInCompactForm(false)` på `pivotTable.getRowFields().get(0)` och anropa därefter `pivotTable.calculateData()` igen.
5. Läs av konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Så här ser layouten ut före ändringen:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Etiketten för kvartal placeras i kolumn E tillsammans med regionetiketterna, medan värdena upptar kolumn F.
- Det renderade pivottabellområdet upptar `E2:F12`.
Efter att `setShowInCompactForm(false)` har anropats flyttas de kapslade etiketterna till en egen kolumn medan konturlayouten fortfarande är aktiverad. Då ser layouten ut så här:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De kapslade etiketterna upptar nu kolumn F, och värdena upptar kolumn G.
- Det renderade pivottabellområdet utökas till `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Stäng av konturlayouten**
`PivotField.getShowInOutlineForm()` och `PivotField.setShowInOutlineForm(Boolean)` avgör om fältet använder konturlayouten. Om inställningen sätts till `false` stängs konturlayouten av och en tabelllayout används:
- Det första kapslade objektet ligger på samma rad som den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens efterföljande detaljrader.
- Varje grupp avslutas med en separat rad med delsumma.
- `getShowInCompactForm()` har ingen effekt så länge `getShowInOutlineForm()` returnerar `false`, så exemplet lämnar inställningen på standardvärdet.
1. Skapa samma exempel-pivottabell på nytt.
2. Anropa `setShowInOutlineForm(false)` på `pivotTable.getRowFields().get(0)` och anropa därefter `pivotTable.calculateData()`.
3. Läs av tabelllayouten i de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Gruppen `West` omfattar raderna 3–5:
- `E3` innehåller `West`, `F3` innehåller `Q1` och `G3` innehåller `40`.
- `F4` innehåller `Q2` och `G4` innehåller `20`. Regionsetiketten saknas på rad 4.
- `E5` innehåller `West Total` och `G5` innehåller `60`.
Gruppen `East` omfattar raderna 6–8:
- `E6` innehåller `East`, `F6` innehåller `Q1` och `G6` innehåller `10`.
- `F7` innehåller `Q2` och `G7` innehåller `60`.
- `E8` innehåller `East Total` och `G8` innehåller `70`.
Gruppen `North` omfattar raderna 9–11:
- `E9` innehåller `North`, `F9` innehåller `Q1` och `G9` innehåller `30`.
- `F10` innehåller `Q2` och `G10` innehåller `50`.
- `E11` innehåller `North Total` och `G11` innehåller `80`.
`E12` innehåller `Grand Total` och `G12` innehåller `210`. I den här layouten visas delsummor i separata rader under respektive grupp, oavsett vilket värde `getShowSubtotalAtTop()` returnerar.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Visa delsummorna under detaljraderna**
`PivotField.getShowSubtotalAtTop()` och `PivotField.setShowSubtotalAtTop(Boolean)` styr placeringen av delsumman för ett objekt i det yttre fältet. I den kompakta standardlayouten returnerar `getShowSubtotalAtTop()` `true`, och en regions delsumma visas på regionens egen rad, överst i gruppen. När `setShowSubtotalAtTop(false)` anropas behåller regionraden sin etikett men saknar värde, detaljraderna följer efter och en separat rad som `West Total` avslutar gruppen.
1. Skapa exempel-pivottabellen på nytt och anropa `pivotTable.calculateData()`.
2. Skriv ut `regionField.getShowSubtotalAtTop()` och läs av `F3` för att visa standardlayouten med delsumman överst.
3. Anropa `regionField.setShowSubtotalAtTop(false)` och anropa därefter `pivotTable.calculateData()` igen.
4. Läs av den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken igen, hämta `pivotTable.getRowFields().get(0)` på nytt och anropa `getShowSubtotalAtTop()` för att visa att inställningen har lagrats i pivottabellen.
Före ändringen omfattar pivottabellområdet `E2:F12`:
- `E3` innehåller `West` och `F3` innehåller `60`.
- `E4` innehåller `Q1` och `F4` innehåller `40`.
- `E5` innehåller `Q2` och `F5` innehåller `20`.
- `E6` innehåller `East`.
Efter ändringen omfattar pivottabellområdet `E2:F15`:
- `E3` innehåller fortfarande `West`, men `F3` är tom.
- `E4` innehåller `Q1` och `F4` innehåller `40`.
- `E5` innehåller `Q2` och `F5` innehåller `20`.
- `E6` innehåller `West Total` och `F6` innehåller `60`.
- Gruppen `East` omfattar raderna 7–10 och avslutas på rad 10 med `East Total` och `70`.
- Gruppen `North` omfattar raderna 11–14 och avslutas på rad 14 med `North Total` och `80`.
- `E15` innehåller `Grand Total` och `F15` innehåller `210`.
De separata raderna med delsumma ligger längst ned i varje grupp. Pivottabellområdet utökas med tre rader eftersom var och en av de tre regionala grupperna får en separat rad med delsumma.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/nodejs-java/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/nodejs-java/manual-sort-pivot-field/)
- [Expandera och komprimera poster i pivotfält](/cells/sv/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av poster i pivotfält](/cells/sv/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}