---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för nästlade radfält i pivottabeller i Aspose.Cells for Java med hjälp av konturform, kompakt form, tabellform och konfigurerbara delsummor.
keywords: Aspose.Cells, Aspose.Cells for Java, pivottabell, pivotfält, showInOutlineForm, showInCompactForm, showSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller flera fält placeras i radområdet i en pivottabell, till exempel `region` ovanför `quarter`, placeras det inre fältets objekt under det yttre fältets objekt. Standardvärdena och de renderade resultaten som visas på den här sidan har kontrollerats med Aspose.Cells for Java 26.11.
Aspose.Cells styr den här nästlingen med tre läsbara och skrivbara `boolean`-egenskaper hos det yttre `PivotField`. I Java exponeras egenskaperna med getter- och setter-metoder. De motsvarar följande alternativ under fliken **Layout och utskrift** i Excels dialogfönster **Fältinställningar**:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Visa objektetiketter i konturform**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Visa delsummor överst i gruppen**
- **`PivotField.getShowInOutlineForm()` och `PivotField.setShowInOutlineForm(boolean)`**
  - Detta är en läsbar och skrivbar `boolean`-egenskap.
  - Standardvärdet är `true` när en pivottabell skapas.
  - Om värdet sätts till `false` inaktiveras konturlayouten och tabelllayouten används i stället.
  - I tabelllayouten delar det första nästlade objektet rad med den yttre etiketten. Den yttre etiketten upprepas inte på de efterföljande detaljraderna, och varje grupp avslutas med en separat delsumrad, till exempel `West Total`.
- **`PivotField.getShowInCompactForm()` och `PivotField.setShowInCompactForm(boolean)`**
  - Detta är en läsbar och skrivbar `boolean`-egenskap.
  - Standardvärdet är `true` när en pivottabell skapas.
  - När egenskapen är `true` visas etiketterna från det nästlade fältet i samma kolumn som det yttre fältets etiketter.
  - Om värdet sätts till `false` får det nästlade fältet en egen kolumn, vilket ger den icke-kompakta konturformen.
  - Kompakt form är ett deläge i konturlayouten. Därför påverkar `getShowInCompactForm()` endast renderingen när `getShowInOutlineForm()` returnerar `true`.
- **`PivotField.getShowSubtotalAtTop()` och `PivotField.setShowSubtotalAtTop(boolean)`**
  - Detta är en läsbar och skrivbar `boolean`-egenskap.
  - Standardvärdet är `true` när en pivottabell skapas.
  - När värdet är `true` visas delsumman för det yttre objektet på objektets egen rad överst i gruppen.
  - Om värdet sätts till `false` placeras delsumman efter gruppens detaljrader i en separat rad med en etikett som består av objektnamnet följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre egenskaperna samverkar. `getShowInCompactForm()` påverkar endast renderingen när `getShowInOutlineForm()` returnerar `true`, och tabelllayouten som skapas av `setShowInOutlineForm(false)` visar delsumraderna under sina grupper oavsett vilket värde `getShowSubtotalAtTop()` returnerar.
{{% /alert %}}

Använd dessa egenskaper på det yttre radfältet, alltså det fält vars objekt innehåller det nästlade fältet. Efter att en egenskap har ändrats ska `PivotTable.calculateData()` anropas så att det renderade intervallet för pivottabellen återspeglar den nya layouten. Egenskapernas värden lagras i pivottabellens definition och bevaras när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande parametrlösa genastigheter för hela pivottabellen:
- `PivotTable.showInCompactForm()` aktiverar konturform och kompakt form för alla radfält.
- `PivotTable.showInOutlineForm()` aktiverar konturform och inaktiverar kompakt form för alla radfält.
- `PivotTable.showInTabularForm()` inaktiverar båda för alla radfält.
`showInTabularForm()` är en `PivotTable`-metod. För ett enda fält nås tabelllayouten genom att anropa `setShowInOutlineForm(false)` på fältet.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera nästlade radfält blir bred i konturform eftersom varje fält upptar en kolumn. Kompakt form samlar radetiketterna i en kolumn och sparar horisontell plats.
- **Producera en lista i tabellform:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och det första objektet i det inre fältet sida vid sida, fortsätter med de återstående detaljraderna och avslutas med en separat delsumrad. Om konturlayouten inaktiveras skapas detta resultat.
- **Skapa bokföringsliknande rapporter:** En bokföringsrapport kan kräva att varje delsumma följer efter detaljraderna i sin grupp. Om `setShowSubtotalAtTop(false)` anropas flyttas varje delsumma till slutet av gruppen.

## **Visa de nästlade etiketterna i en separat kolumn**
`PivotField.getShowInCompactForm()` och `PivotField.setShowInCompactForm(boolean)` styr om etiketterna för det nästlade fältet placeras i samma kolumn som etiketterna för det yttre fältet. En pivottabell som skapas med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen som ska användas.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `calculateData()`.
3. Läs den kompakta standardlayouten från de renderade cellerna.
4. Anropa `setShowInCompactForm(false)` på `pivotTable.getRowFields().get(0)` och anropa sedan `calculateData()` igen.
5. Läs konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Före ändringen ser layouten ut så här:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Etiketten för fältet `quarter` delar kolumn E med etiketterna för fältet `region`, medan värdena upptar kolumn F.
- Det renderade pivotområdet upptar `E2:F12`.
När `setShowInCompactForm(false)` har tillämpats flyttas de nästlade etiketterna till en egen kolumn medan konturlayouten fortfarande är aktiverad. Layouten ser då ut så här:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De nästlade etiketterna upptar nu kolumn F, och värdena upptar kolumn G.
- Det renderade pivotområdet utökas till `E2:G12`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Stäng av konturlayouten**
`PivotField.getShowInOutlineForm()` och `PivotField.setShowInOutlineForm(boolean)` styr om fältet använder konturlayouten. Om värdet sätts till `false` inaktiveras konturlayouten och tabelllayouten används i stället:
- Det första nästlade objektet delar rad med den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens följande detaljrader.
- Varje grupp avslutas med en separat delsumrad.
- `getShowInCompactForm()` har ingen effekt när `getShowInOutlineForm()` returnerar `false`, så exemplet lämnar egenskapen på sitt standardvärde.
1. Skapa en ny pivottabell med samma exempeldata.
2. Anropa `setShowInOutlineForm(false)` på `pivotTable.getRowFields().get(0)` och anropa sedan `calculateData()`.
3. Läs tabelllayouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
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
`E12` är `Grand Total` och `G12` är `210`. Delsummor i separata rader visas under sina grupper i den här layouten, oavsett vilket värde `getShowSubtotalAtTop()` returnerar.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Visa delsummorna under detaljraderna**
`PivotField.getShowSubtotalAtTop()` och `PivotField.setShowSubtotalAtTop(boolean)` styr placeringen av delsumman för det yttre objektet. I den kompakta standardlayouten är egenskapen `true`, och en regions delsumma visas på regionens egen rad överst i gruppen. När egenskapen är `false` behåller regionraden sin etikett men saknar värde. Detaljraderna följer efter och en separat rad, till exempel `West Total`, avslutar gruppen.
1. Skapa en ny pivottabell med exempeldata och anropa `calculateData()`.
2. Skriv ut värdet som returneras av `regionField.getShowSubtotalAtTop()` och läs `F3` för att visa standardlayouten med delsumman överst.
3. Anropa `setShowSubtotalAtTop(false)` på `regionField` och anropa sedan `calculateData()` igen.
4. Läs den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken igen, hämta `pivotTable.getRowFields().get(0)` på nytt och anropa `getShowSubtotalAtTop()` för att visa att inställningen lagras i pivottabellen.
Före ändringen upptar pivotområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivotområdet `E2:F15`:
- `E3` är fortfarande `West`, men cellen `F3` är tom.
- `E4` är `Q1` och `F4` innehåller `40`.
- `E5` är `Q2` och `F5` innehåller `20`.
- `E6` är `West Total` och `F6` innehåller `60`.
- Gruppen `East` upptar raderna 7–10 och avslutas med `East Total` och `70` i rad 10.
- Gruppen `North` upptar raderna 11–14 och avslutas med `North Total` och `80` i rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
Delsummorna i separata rader placeras längst ned i varje grupp. Pivotområdet utökas med tre rader eftersom var och en av de tre regionala grupperna får en separat delsumrad.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/java/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/java/manual-sort-pivot-field/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/java/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}