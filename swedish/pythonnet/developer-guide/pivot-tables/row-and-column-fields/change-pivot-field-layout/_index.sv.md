---
title: Ändra layout för pivotfält
linktitle: Ändra layout
description: Lär dig hur du ändrar layouten för kapslade radfält i pivottabeller i Aspose.Cells for Python via .NET med hjälp av konturform, kompakt form, tabellform och konfigurerbara delsummor för pivottabeller.
keywords: Aspose.Cells, Python via .NET, pivottabell, pivotfält, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, konturform, kompakt form, tabellform, delsummor
type: docs
weight: 130
url: /sv/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
När två eller flera fält placeras i radområdet i en pivottabell, till exempel `region` ovanför `quarter`, placeras posterna i det inre fältet under posterna i det yttre fältet. De standardvärden och renderade resultat som visas på den här sidan har verifierats med hjälp av Aspose.Cells for Python via .NET 26.11.
Aspose.Cells styr den här nästlingen med tre läs- och skrivbara egenskaper av typen `bool` för det yttre `PivotField`-objektet. Dessa egenskaper motsvarar följande alternativ under fliken **Layout & utskrift** i dialogrutan Fältinställningar i Excel:
- `show_in_outline_form`: **Visa objektetiketter i konturform**
- `show_in_compact_form`: **Visa etiketter från nästa fält i samma kolumn (kompakt form)**
- `show_subtotal_at_top`: **Visa delsummor överst i gruppen**
- **`PivotField.show_in_outline_form`**
  - Detta är en egenskap av typen `bool` som kan läsas och skrivas.
  - Dess standardvärde är `true` i en ny pivottabell.
  - Om värdet sätts till `false` inaktiveras konturlayouten och en tabelllayout skapas.
  - I tabelllayouten ligger den första kapslade posten på samma rad som den yttre etiketten. Den yttre etiketten upprepas inte på de efterföljande detaljraderna, och varje grupp avslutas med en separat rad med delsumma, till exempel `West Total`.
- **`PivotField.show_in_compact_form`**
  - Detta är en egenskap av typen `bool` som kan läsas och skrivas.
  - Dess standardvärde är `true` i en ny pivottabell.
  - När egenskapen har värdet `true` visas etiketter från det kapslade fältet i samma kolumn som etiketterna för det yttre fältet.
  - Om värdet sätts till `false` får det kapslade fältet en egen kolumn, vilket ger konturform utan kompakt form.
  - Kompakt form är ett underläge i konturlayouten. Därför påverkar `show_in_compact_form` endast renderingen när `show_in_outline_form` är `true`.
- **`PivotField.show_subtotal_at_top`**
  - Detta är en egenskap av typen `bool` som kan läsas och skrivas.
  - Dess standardvärde är `true` i en ny pivottabell.
  - När egenskapen har värdet `true` visas en yttre posts delsumma på postens egen rad överst i gruppen.
  - Om värdet sätts till `false` placeras delsumman efter gruppens detaljrader i en separat rad. Radens etikett består av postnamnet följt av ordet `Total`, till exempel `West Total`.

{{% alert color="primary" %}}
De tre egenskaperna samverkar. `show_in_compact_form` påverkar endast renderingen när `show_in_outline_form` är `true`. När `show_in_outline_form = false` skapas en tabelllayout där raderna med delsumma visas nedanför sina grupper, oavsett värdet på `show_subtotal_at_top`.
{{% /alert %}}

Använd dessa egenskaper på det yttre radfältet, alltså det fält vars poster innehåller det kapslade fältet. När du har ändrat en egenskap ska du anropa `pivot_table.calculate_data()` så att det renderade intervallet i pivottabellen återspeglar den nya layouten. Egenskapsvärdena lagras i pivottabellens definition och behålls när arbetsboken sparas och läses in igen.
Aspose.Cells tillhandahåller även följande genvägar utan parametrar för hela pivottabellen:
- `pivot_table.show_in_compact_form()` sätter `show_in_outline_form` och `show_in_compact_form` till `true` för varje radfält.
- `pivot_table.show_in_outline_form()` sätter `show_in_outline_form` till `true` och `show_in_compact_form` till `false` för varje radfält.
- `pivot_table.show_in_tabular_form()` sätter båda egenskaperna till `false` för varje radfält.
`show_in_tabular_form()` är en `PivotTable`-metod. För ett enda fält uppnås tabelllayouten genom att sätta egenskapen `show_in_outline_form` till `false`.

## **Möjliga användningsscenarier**
- **Minska den horisontella bredden:** En rapport med flera kapslade radfält blir bred i konturform eftersom varje fält upptar en kolumn. Kompakt form samlar radetiketterna i en kolumn och sparar horisontellt utrymme.
- **Skapa en tabellformad lista:** Vissa läsare föredrar en lista där varje grupp börjar med den yttre etiketten och den första posten i det inre fältet sida vid sida, fortsätter med de återstående detaljraderna och avslutas med en separat rad med delsumma. När konturlayouten inaktiveras skapas detta resultat.
- **Skapa rapporter i redovisningsstil:** En redovisningsrapport kan kräva att varje delsumma placeras efter gruppens detaljrader. När `show_subtotal_at_top` sätts till `false` flyttas varje delsumma till botten av gruppen.

## **Visa kapslade etiketter i en separat kolumn**
`PivotField.show_in_compact_form` styr om etiketterna för det kapslade fältet placeras i samma kolumn som etiketterna för det yttre fältet. En pivottabell som skapas med Aspose.Cells börjar i kompakt form.
1. Skapa exempelarbetsboken och pivottabellen.
2. Lägg till `region` och därefter `quarter` i radområdet, lägg till `sales` i dataområdet och anropa `pivot_table.calculate_data()`.
3. Läs av den kompakta standardlayouten från de renderade cellerna.
4. Sätt `show_in_compact_form` till `false` för `pivot_table.row_fields[0]` och anropa `pivot_table.calculate_data()` igen.
5. Läs av konturlayouten och spara arbetsboken som `outputPivotFieldOutlineForm.xlsx`.
Före ändringen är layouten följande:
- `E2` innehåller `Row Labels`.
- `E4` innehåller `Q1`.
- `F3` innehåller `60`.
- Etiketten för `quarter` ligger i kolumn E, tillsammans med etiketterna för `region`, medan värdena upptar kolumn F.
- Det renderade pivotområdet upptar `E2:F12`.
När värdet på `show_in_compact_form` sätts till `false` flyttas de kapslade etiketterna till en egen kolumn, medan konturlayouten fortfarande är aktiverad. Layouten är då följande:
- `F2` innehåller `quarter`.
- `F4` innehåller `Q1`.
- `G3` innehåller `60`.
- De kapslade etiketterna upptar nu kolumn F, medan värdena upptar kolumn G.
- Det renderade pivotområdet utvidgas till `E2:G12`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **Inaktivera konturlayouten**
`PivotField.show_in_outline_form` styr om fältet använder konturlayouten. När värdet sätts till `false` inaktiveras konturlayouten och en tabellformad layout skapas:
- Den första kapslade posten ligger på samma rad som den yttre etiketten.
- Den yttre etiketten upprepas inte på gruppens efterföljande detaljrader.
- Varje grupp avslutas med en separat rad med delsumma.
- `show_in_compact_form` har ingen effekt när `show_in_outline_form` är `false`, så exemplet lämnar egenskapen på dess standardvärde.
1. Skapa samma exempelpivottabell från början.
2. Sätt `show_in_outline_form` till `false` för `pivot_table.row_fields[0]` och anropa `pivot_table.calculate_data()`.
3. Läs av tabelllayouten från de renderade cellerna.
4. Spara arbetsboken som `outputPivotFieldTabularLayout.xlsx`.
Tabelllayouten upptar `E2:G12`. Rubrikerna är `Row Labels` i `E2`, `quarter` i `F2` och `Sum of sales` i `G2`.
Gruppen West upptar raderna 3–5:
- `E3` är `West`, `F3` är `Q1` och `G3` är `40`.
- `F4` är `Q2` och `G4` är `20`. Regionetiketten saknas på rad 4.
- `E5` är `West Total` och `G5` är `60`.
Gruppen East upptar raderna 6–8:
- `E6` är `East`, `F6` är `Q1` och `G6` är `10`.
- `F7` är `Q2` och `G7` är `60`.
- `E8` är `East Total` och `G8` är `70`.
Gruppen North upptar raderna 9–11:
- `E9` är `North`, `F9` är `Q1` och `G9` är `30`.
- `F10` är `Q2` och `G10` är `50`.
- `E11` är `North Total` och `G11` är `80`.
`E12` är `Grand Total` och `G12` är `210`. Separata rader med delsumma visas nedanför sina grupper i den här layouten, oavsett värdet på `show_subtotal_at_top`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **Visa delsummorna under detaljraderna**
`PivotField.show_subtotal_at_top` styr positionen för en yttre posts delsumma. I den kompakta standardlayouten är egenskapen `true`, och en regions delsumma visas på regionens egen rad överst i gruppen. När egenskapen är `false` behåller regionraden sin etikett men saknar värde. Detaljraderna följer efter, och en separat rad som `West Total` avslutar gruppen.
1. Skapa exempelpivottabellen från början och anropa `pivot_table.calculate_data()`.
2. Skriv ut `region_field.show_subtotal_at_top` och läs av `F3` för att visa standardlayouten med delsumman överst.
3. Sätt `region_field.show_subtotal_at_top` till `false` och anropa `pivot_table.calculate_data()` igen.
4. Läs av den nya layouten och spara arbetsboken som `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Läs in den sparade arbetsboken igen, hämta `pivot_table.row_fields[0]` på nytt och läs av `show_subtotal_at_top` för att visa att inställningen lagras i pivottabellen.
Före ändringen upptar pivotområdet `E2:F12`:
- `E3` är `West` och `F3` är `60`.
- `E4` är `Q1` och `F4` är `40`.
- `E5` är `Q2` och `F5` är `20`.
- `E6` är `East`.
Efter ändringen upptar pivotområdet `E2:F15`:
- `E3` är fortfarande `West`, men `F3` är tom.
- `E4` är `Q1` och `40` finns i `F4`.
- `E5` är `Q2` och `20` finns i `F5`.
- `E6` är `West Total` och `60` finns i `F6`.
- Gruppen East upptar raderna 7–10 och avslutas med `East Total` och `70` på rad 10.
- Gruppen North upptar raderna 11–14 och avslutas med `North Total` och `80` på rad 14.
- `E15` är `Grand Total` och `F15` är `210`.
Raderna med delsumma ligger nederst i varje grupp. Pivotområdet blir tre rader högre eftersom var och en av de tre regionala grupperna får en separat rad med delsumma.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/python-net/auto-sort-pivot-field/)
- [Sortera pivotfält manuellt](/cells/sv/python-net/manual-sort-pivot-field/)
- [Expandera och komprimera pivotfältens poster](/cells/sv/python-net/expand-and-collapse-pivot-field-items/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av pivotfältens poster](/cells/sv/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}