---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för kapslade radfält i pivottabeller med Aspose.Cells for Node.js via C++ med hjälp av konturform, kompakt form, tabellform och konfigurerbara delsummor för pivottabeller.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, pivottabell, pivotfält, showInOutlineForm, showInCompactForm, showSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller flera fält placeras i radområdet för en pivottabell, till exempel `region` ovanför `quarter`, placeras det inre fältets objekt under det yttre fältets objekt. De standardvärden och renderade resultat som visas på den här sidan har kontrollerats i Aspose.Cells for Node.js via C++ 26.11.
Aspose.Cells styr den här nästlningen med hjälp av tre läs- och skrivbara `Boolean`-egenskaper för det yttre `PivotField`. De här egenskaperna motsvarar följande alternativ under fliken **Layout och utskrift** i Excel-dialogruten för fältinställningar:
- `showInOutlineForm`: **Visa objektetiketter i konturform**
- `showInCompactForm`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `showSubtotalAtTop`: **Visa delsummor överst i gruppen**
- **`PivotField.showInOutlineForm`**
  - Detta är en `Boolean`-egenskap som kan läsas och skrivas.
  - Standardvärdet är `true` för en ny pivottabell.
  - När egenskapen sätts till `false` stängs konturlayouten av och tabelllayouten används i stället.
  - I tabelllayouten delar det första kapslade objektet rad med den yttre etiketten. Den yttre etiketten upprepas inte på de efterföljande detaljraderna, och varje grupp avslutas med en separat rad med delsumma, till exempel `West Total`.
- **`PivotField.showInCompactForm`**
  - Detta är en `Boolean`-egenskap som kan läsas och skrivas.
  - Standardvärdet är `true` för en ny pivottabell.
  - Medan egenskapen är `true` visas etiketter från det kapslade fältet i samma kolumn som etiketterna i det yttre fältet.
  - När egenskapen sätts till `false` får det kapslade fältet en egen kolumn, vilket ger den icke-kompakta konturformen.
  - Kompakt form är ett delläge i konturlayouten. Därför påverkar `showInCompactForm` endast renderingen så länge `showInOutlineForm` är `true`.
- **`PivotField.showSubtotalAtTop`**
  - Detta är en `Boolean`-egenskap som kan läsas och skrivas.
  - Standardvärdet är `true` för en ny pivottabell.
  - När egenskapen är `true` visas det yttre objektets delsumma på objektets egen rad, överst i gruppen.
  - När egenskapen sätts till `false` placeras delsumman efter gruppens detaljrader på en separat rad med objektnamnet följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre egenskaperna samverkar. `showInCompactForm` påverkar endast renderingen så länge `showInOutlineForm` är `true`, och den tabelllayout som skapas av `showInOutlineForm = false` visar raderna med delsummor under respektive grupp oavsett värdet på `showSubtotalAtTop`.
{{% /alert %}}

Tillämpa dessa egenskaper på det yttre radfältet, alltså det fält vars objekt innehåller det kapslade fältet. Efter att du har ändrat en egenskap ska du anropa `pivotTable.calculateData()` så att det renderade pivottabellintervallet återger den nya layouten. Egenskapernas värden lagras i pivottabellens definition och bevaras när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande parameterlösa genastarter för hela pivottabellen:
- `pivotTable.showInCompactForm()` sätter `showInOutlineForm` och `showInCompactForm` till `true` på alla radfält.
- `pivotTable.showInOutlineForm()` sätter `showInOutlineForm` till `true` och `showInCompactForm` till `false` på alla radfält.
- `pivotTable.showInTabularForm()` sätter båda egenskaperna till `false` på alla radfält.
`showInTabularForm()` är en `PivotTable`-metod. För ett enskilt fält kan tabelllayouten aktiveras genom att sätta fältets `showInOutlineForm`-egenskap till `false`.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera kapslade radfält tar större horisontell plats i konturform eftersom varje fält upptar en kolumn. Kompakt form håller radetiketterna i en kolumn och sparar horisontellt utrymme.
- **Skapa en tabellformaterad lista:** Vissa läsare föredrar en lista i vilken varje grupp börjar med den yttre etiketten och det första inre objektet bredvid varandra, fortsätter med de återstående detaljraderna och avslutas med en separat rad med delsumma. Om konturlayouten stängs av skapas detta resultat.
- **Skapa rapporter i bokföringsstil:** En bokföringsrapport kan kräva att varje delsumma kommer efter detaljraderna i gruppen. När `showSubtotalAtTop` sätts till `false` flyttas varje delsumma till gruppens slut.

## **Visa de kapslade etiketterna i en separat kolumn**
`PivotField.showInCompactForm` styr om det kapslade fältets etiketter använder samma kolumn som etiketterna i det yttre fältet. En pivottabell som skapas med Aspose.Cells startar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `calculateData()`.
3. Läs av den kompakta standardlayouten från de renderade cellerna.
4. Ange `showInCompactForm` till `false` för `pivotTable.rowFields.get(0)` och anropa sedan `calculateData()` igen.
5. Läs av konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Före ändringen är layouten följande:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Kvartalsetiketten delar kolumn E med regionetiketterna, medan värdena upptar kolumn F.
- Det renderade pivottabellområdet upptar `E2:F12`.
Efter att `showInCompactForm` har angetts till `false` flyttas de kapslade etiketterna till en egen kolumn medan konturlayouten fortfarande är aktiverad. Layouten är då följande:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De kapslade etiketterna upptar nu kolumn F, medan värdena upptar kolumn G.
- Det renderade pivottabellområdet växer till `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Stäng av konturlayouten**
`PivotField.showInOutlineForm` styr om fältet använder konturlayouten. När egenskapen sätts till `false` stängs layouten av och en tabelllayout skapas:
- Det första kapslade objektet delar rad med den yttre etiketten.
- Den yttre etiketten upprepas inte på de följande detaljraderna i gruppen.
- Varje grupp avslutas med en separat rad med delsumma.
- `showInCompactForm` har ingen effekt när `showInOutlineForm` är `false`, så exemplet lämnar egenskapen på sitt standardvärde.
1. Återskapa samma pivottabell.
2. Ange `showInOutlineForm` till `false` för `pivotTable.rowFields.get(0)` och anropa `calculateData()`.
3. Läs av tabelllayouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Västgruppen upptar raderna 3–5:
- `E3` är `West`, `F3` är `Q1` och `G3` är `40`.
- `F4` är `Q2` och `G4` är `20`. Regionetiketten saknas på rad 4.
- `E5` är `West Total` och `G5` är `60`.
Östgruppen upptar raderna 6–8:
- `E6` är `East`, `F6` är `Q1` och `G6` är `10`.
- `F7` är `Q2` och `G7` är `60`.
- `E8` är `East Total` och `G8` är `70`.
Nordgruppen upptar raderna 9–11:
- `E9` är `North`, `F9` är `Q1` och `G9` är `30`.
- `F10` är `Q2` och `G10` är `50`.
- `E11` är `North Total` och `G11` är `80`.
`E12` är `Grand Total` och `G12` är `210`. Separata rader med delsummor visas under grupperna i denna layout oavsett värdet på `showSubtotalAtTop`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Visa delsummorna under detaljraderna**
`PivotField.showSubtotalAtTop` styr positionen för det yttre objektets delsumma. I den kompakta standardlayouten är egenskapen `true`, och en regions delsumma visas på regionens egen rad, överst i gruppen. När egenskapen är `false` behåller regionraden sin etikett men är tom, detaljraderna följer därefter och en separat rad med etiketten `West Total` avslutar gruppen.
1. Återskapa pivottabellen i exemplet och anropa `calculateData()`.
2. Skriv ut `regionField.showSubtotalAtTop` och läs av `F3` för att visa standardlayouten med delsummor överst.
3. Ange `regionField.showSubtotalAtTop` till `false` och anropa `calculateData()` igen.
4. Läs av den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken på nytt, hämta `rowFields.get(0)` på nytt och läs av `showSubtotalAtTop` för att visa att inställningen lagras i pivottabellen.
Före ändringen upptar pivottabellområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivottabellområdet `E2:F15`:
- `E3` förblir `West`, men `F3` är tom.
- `E4` är `Q1` med `40` i `F4`.
- `E5` är `Q2` med `20` i `F5`.
- `E6` är `West Total` med `60` i `F6`.
- Östgruppen upptar raderna 7–10 och avslutas med `East Total` och `70` på rad 10.
- Nordgruppen upptar raderna 11–14 och avslutas med `North Total` och `80` på rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
Delsummorna ligger längst ned i varje grupp. Pivottabellområdet blir tre rader högre eftersom varje av de tre regionala grupperna får en separat rad med delsumma.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/nodejs-cpp/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/nodejs-cpp/manual-sort-pivot-field/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}