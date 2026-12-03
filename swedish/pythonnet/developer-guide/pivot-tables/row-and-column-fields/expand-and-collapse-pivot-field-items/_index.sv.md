---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig att expandera eller komprimera objekt i pivotfält i en Excel-pivottabell, hantera detaljer för ett helt pivotfält och styra knapparna för expandering och komprimering med Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, pivottabell, expandera, komprimera, PivotItem, PivotField, show_drill, is_detail_hidden, Python, Excel-pivottabell
type: docs
weight: 100
url: /sv/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visar en kontur. I en kontur med det yttre fältet `category` och det inre fältet `product` visas de motsvarande produktobjekten under varje kategoriobjekt.
Aspose.Cells tillhandahåller tre separata kontroller för att hantera konturen:
- `PivotItem.is_detail_hidden` styr om ett enskilt pivotobjekt är expanderat eller komprimerat.
- `PivotField.show_all_details()` och `PivotField.hide_all_details()` styr detaljerna för varje objekt i ett fält.
- `PivotTable.show_drill` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Objektens tillstånd och knapparnas synlighet är oberoende av varandra. Om `show_drill` sätts till `false` döljs knapparna, men inga pivotobjekt expanderas eller komprimeras.

{{% alert color="primary" %}}
`PivotField.show_all_details()` och `PivotField.hide_all_details()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med de inre produktobjekten under det.
- Stora konturer kan bli svåra att överskåda. Genom att komprimera utvalda objekt skapas en rapport där sammanfattningen prioriteras, samtidigt som användarna kan expandera de relevanta objekten vid behov.
- Aspose.Cells stöder kontroll på objektnivå via `PivotItem.is_detail_hidden`, fältomfattande kontroll via `PivotField.show_all_details()` och `PivotField.hide_all_details()` samt synligheten för knapparna för expandering och komprimering via `PivotTable.show_drill`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.is_detail_hidden` är en boolesk egenskap som kan anges. Sätt den till `true` för att komprimera ett objekt och dölja de rader som det inre radfältet bidrar med. Sätt den till `false` för att expandera objektet och visa raderna igen.
I exemplet används `category` som yttre radfält och `product` som inre radfält. Hämta objektet `fruit` med hjälp av strängindexeraren i `PivotItemCollection`, till exempel `field.pivot_items["fruit"]`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa exemplets pivottabell med `sheet.pivot_tables.add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable` direkt.
2. Lägg till `category` i radområdet först och `product` i radområdet därefter. Lägg till `amount` i dataområdet.
3. Hämta `PivotField` för `category` från pivottabellens radfältssamling.
4. Ange `field.pivot_items["fruit"].is_detail_hidden` till `true` för att endast komprimera objektet `fruit`.
5. Anropa `pivot_table.calculate_data()` för att uppdatera den renderade layouten av pivottabellen.
6. Läs `field.pivot_items["fruit"].is_detail_hidden` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
För att expandera samma objekt senare anger du egenskapen `is_detail_hidden` till `false` och anropar `pivot_table.calculate_data()` igen.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har en delsumma på `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma på `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` har komprimerats:
- Raderna under `fruit` är dolda och raden `fruit` visar `105`.
- `vegetable` förblir expanderat och visar `60`, medan `carrot` visar `20` och `potato` visar `40`.
- `Grand Total` förblir `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.hide_all_details()` komprimerar alla objekt i det valda fältet, medan `PivotField.show_all_details()` expanderar alla objekt som tidigare komprimerats i detta fält. Båda metoderna tar inga argument.
Använd metoden på det yttre fältet `category`, så att även detaljerna i det inre fältet `product` under varje kategori påverkas. Anropa `pivot_table.calculate_data()` efter varje åtgärd för att uppdatera den renderade layouten av pivottabellen.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma pivottabellsexempel, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField` för `category` från radfältssamlingen.
3. Anropa `category_field.hide_all_details()` utan argument.
4. Anropa `pivot_table.calculate_data()`.
5. Bekräfta att resultatet endast visar `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165`.
6. Anropa `category_field.show_all_details()` utan argument.
7. Anropa `pivot_table.calculate_data()` igen.
8. Bekräfta att hela konturen har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda konturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.show_drill` är en boolesk egenskap med standardvärdet `true`. Den motsvarar Excel-alternativet **Visa expandera/komprimera-knappar** i dialogrutan PivotTable-alternativ.
Ange `show_drill` till `false` för att dölja knapparna `+` och `-` bredvid radetiketterna. Egenskapen lagras i pivottabellens definition som attributet `showDrill` och behålls när arbetsboken sparas och läses in igen.
`show_drill` styr endast knapparnas synlighet. Den ändrar inte vilka pivotobjekt som är expanderade eller komprimerade. Blanda inte ihop den med `enable_drilldown`, som styr navigering till källraderna via dubbelklick i stället för visningen av kontrollerna för expandering i konturen.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen sparas:
1. Skapa samma pivottabellsexempel, med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Kontrollera att `show_drill` har värdet `true` i den nya pivottabellen.
3. Ange `pivot_table.show_drill` till `false` utan att ändra `enable_drilldown`.
4. Anropa `pivot_table.calculate_data()` för att uppdatera layouten av pivottabellen.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, granska den första pivottabellen i det första kalkylbladet och kontrollera att `show_drill` fortfarande är `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt nuvarande tillstånd för expandering. Eftersom exemplet inte uttryckligen komprimerar några objekt förblir konturen expanderad i sitt standardtillstånd.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/python-net/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/python-net/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabellen](/cells/sv/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}