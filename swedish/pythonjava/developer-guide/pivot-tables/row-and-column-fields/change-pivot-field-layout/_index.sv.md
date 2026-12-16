---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för nästlagna radfält i pivottabeller med hjälp av konturform, kompakt form, tabellform och konfigurerbara delsummor i Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Python via Java, pivottabell, pivotfält, showInOutlineForm, showInCompactForm, showSubtotalAtTop, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller fler fält placeras i radområdet för en pivottabell, till exempel `region` ovanför `quarter`, placeras objekten i det inre fältet under objekten i det yttre fältet. Standardvärdena och de renderade resultaten som visas på den här sidan har kontrollerats i Aspose.Cells for Python via Java 26.11.
Aspose.Cells styr den här nästlingen med hjälp av tre läs- och skrivbara `boolean`-egenskaper på det yttre `PivotField`-objektet. De här egenskaperna motsvarar följande alternativ på fliken **Layout & utskrift** i dialogrutan Fältinställningar i Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **Visa objektetiketter i konturform**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **Visa delsummor överst i gruppen**
- **`PivotField.getShowInOutlineForm()` och `PivotField.setShowInOutlineForm(...)`**
  - Det här är medlemmarna som läser respektive sätter `boolean`-värden.
  - Standardvärdet för `getShowInOutlineForm()` är `true` i en nyskapad pivottabell.
  - Anrop av `setShowInOutlineForm(false)` stänger av konturlayouten och ger en tabelllayout.
  - I tabelllayouten delar det första nästlagna objektet sin rad med den yttre etiketten. Den yttre etiketten upprepas inte på de efterföljande detaljraderna, och varje grupp avslutas med en separat rad med delsumma, till exempel `West Total`.
- **`PivotField.getShowInCompactForm()` och `PivotField.setShowInCompactForm(...)`**
  - Det här är medlemmarna som läser respektive sätter `boolean`-värden.
  - Standardvärdet för `getShowInCompactForm()` är `true` i en nyskapad pivottabell.
  - När egenskapen är `true` visas etiketter från det nästlagna fältet i samma kolumn som det yttre fältets etiketter.
  - Anrop av `setShowInCompactForm(false)` ger det nästlagna fältet en egen kolumn och skapar därmed den icke-kompakta konturformen.
  - Kompakt form är en variant av konturlayouten. Därför påverkar `getShowInCompactForm()` endast renderingen så länge `getShowInOutlineForm()` är `true`.
- **`PivotField.getShowSubtotalAtTop()` och `PivotField.setShowSubtotalAtTop(...)`**
  - Det här är medlemmarna som läser respektive sätter `boolean`-värden.
  - Standardvärdet för `getShowSubtotalAtTop()` är `true` i en nyskapad pivottabell.
  - När värdet är `true` visas en delsumma för ett yttre objekt på objektets egen rad, överst i gruppen.
  - Anrop av `setShowSubtotalAtTop(false)` placerar delsumman efter gruppens detaljraderna, i en separat rad märkt med objektnamnet följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre egenskaperna samverkar. `getShowInCompactForm()` påverkar endast renderingen så länge `getShowInOutlineForm()` är `true`, och tabelllayouten som erhålls när `setShowInOutlineForm(false)` anropas visar delsummaraderna under respektive grupp oavsett värdet på `getShowSubtotalAtTop()`.
{{% /alert %}}

Använd de här egenskaperna på det yttre radfältet, alltså det fält vars objekt innehåller objekten i det nästlagna fältet. När du har ändrat en egenskap ska du anropa `PivotTable.calculateData()` så att pivottabellens renderade intervall återspeglar den nya layouten. Egenskapernas värden lagras i pivottabellens definition och bevaras när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande parametrlösa genastarter för hela pivottabellen:
- `PivotTable.showInCompactForm()` aktiverar konturform och kompakt form för varje radfält.
- `PivotTable.showInOutlineForm()` aktiverar konturform och inaktiverar kompakt form för varje radfält.
- `PivotTable.showInTabularForm()` stänger av både konturform och kompakt form för varje radfält.
`showInTabularForm()` är en `PivotTable`-metod. För ett enda fält aktiveras tabelllayouten genom att anropa `setShowInOutlineForm(false)` på fältet.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera nästlagna radfält blir bred i konturform eftersom varje fält upptar en kolumn. Kompakt form samlar radetiketterna i en kolumn och sparar horisontellt utrymme.
- **Skapa en lista i tabellform:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och det första inre objektet bredvid varandra, fortsätter med de återstående detaljraderna och avslutas med en separat rad med delsumma. Detta resultat erhålls genom att stänga av konturlayouten.
- **Skapa bokföringsliknande rapporter:** En bokföringsrapport kan kräva att varje delsumma följer efter detaljraderna i gruppen. Anrop av `setShowSubtotalAtTop(false)` flyttar varje delsumma till slutet av gruppen.

## **Visa de nästlagna etiketterna i en separat kolumn**
`PivotField.getShowInCompactForm()` styr om etiketterna i det nästlagna fältet visas i samma kolumn som etiketterna i det yttre fältet. En pivottabell som skapas med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och en pivottabell.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `calculateData()`.
3. Läs standardlayouten i kompakt form från de renderade cellerna.
4. Anropa `setShowInCompactForm(false)` på `pivotTable.getRowFields().get(0)` och anropa sedan `calculateData()` igen.
5. Läs konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Före ändringen ser layouten ut så här:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Kvartalsetiketten delar kolumn E med regionetiketterna, medan värdena upptar kolumn F.
- Det renderade pivotområdet upptar `E2:F12`.
När `setShowInCompactForm(false)` har anropats flyttas de nästlagna etiketterna till en egen kolumn medan konturlayouten är fortsatt aktiverad. Layouten ser då ut så här:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De nästlagna etiketterna upptar nu kolumn F, och värdena upptar kolumn G.
- Det renderade pivotområdet växer till `E2:G12`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **Stäng av konturlayouten**
`PivotField.getShowInOutlineForm()` styr om fältet använder konturlayouten. Anrop av `setShowInOutlineForm(false)` stänger av den layouten och ger en tabelllayout:
- Det första nästlagna objektet delar sin rad med den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens efterföljande detaljraderna.
- Varje grupp avslutas med en separat rad med delsumma.
- `getShowInCompactForm()` har ingen effekt så länge `getShowInOutlineForm()` är `false`, så exemplet lämnar egenskapen på sitt standardvärde.
1. Skapa pivottabellen i exemplet på nytt.
2. Anropa `setShowInOutlineForm(false)` på `pivotTable.getRowFields().get(0)` och anropa därefter `calculateData()`.
3. Läs tabelllayouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Gruppen `West` upptar raderna 3–5:
- `E3` är `West`, `F3` är `Q1` och `G3` är `40`.
- `F4` är `Q2` och `G4` är `20`. Regionetiketten saknas på rad 4.
- `E5` är `West Total` och `G5` är `60`.
Gruppen `East` upptar raderna 6–8:
- `E6` är `East`, `F6` är `Q1` och `G6` är `10`.
- `F7` är `Q2` och `G7` är `60`.
- `E8` är `East Total` och `G8` är `70`.
Gruppen `North` upptar raderna 9–11:
- `E9` är `North`, `F9` är `Q1` och `G9` är `30`.
- `F10` är `Q2` och `G10` är `50`.
- `E11` är `North Total` och `G11` är `80`.
`E12` är `Grand Total` och `G12` är `210`. I den här layouten visas separata rader med delsummor under respektive grupp oavsett värdet på `getShowSubtotalAtTop()`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **Visa delsummorna under detaljraderna**
`PivotField.getShowSubtotalAtTop()` styr positionen för det yttre objektets delsumma. I standardlayouten i kompakt form är egenskapen `true`, och en regions delsumma visas på regionens egen rad, överst i gruppen. När egenskapen är `false` behåller regionraden sin etikett men saknar värde. De detaljrader som följer visas sedan, och en separat rad, till exempel `West Total`, avslutar gruppen.
1. Skapa pivottabellen i exemplet på nytt och anropa `calculateData()`.
2. Skriv ut `regionField.getShowSubtotalAtTop()` och läs `F3` för att visa standardlayouten med delsumman överst.
3. Anropa `setShowSubtotalAtTop(false)` på `regionField` och anropa sedan `calculateData()` igen.
4. Läs den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ladda om den sparade arbetsboken, hämta `getRowFields().get(0)` igen och läs `getShowSubtotalAtTop()` för att visa att inställningen lagras i pivottabellen.
Före ändringen upptar pivotområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivotområdet `E2:F15`:
- `E3` är fortfarande `West`, men `F3` är tom.
- `E4` är `Q1` och `F4` innehåller `40`.
- `E5` är `Q2` och `F5` innehåller `20`.
- `E6` är `West Total` och `F6` innehåller `60`.
- Gruppen `East` upptar raderna 7–10 och avslutas med `East Total` och `70` på rad 10.
- Gruppen `North` upptar raderna 11–14 och avslutas med `North Total` och `80` på rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
De separata raderna med delsummor ligger längst ned i respektive grupp. Pivotområdet växer med tre rader eftersom varje av de tre regiongrupperna får en separat rad med delsumma.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/python-java/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/python-java/manual-sort-pivot-field/)
- [Expandera och komprimera pivotfältsobjekt](/cells/sv/python-java/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av pivotfältsobjekt](/cells/sv/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}