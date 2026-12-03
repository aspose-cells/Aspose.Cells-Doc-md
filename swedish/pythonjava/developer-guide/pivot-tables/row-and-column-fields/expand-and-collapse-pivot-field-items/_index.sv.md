---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar objekt i pivotfält i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr knapparna för expandering och komprimering med Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, pivottabell, expandera, komprimera, PivotItem, PivotField, showDrill, isDetailHidden, Python, Excel-pivottabell
type: docs
weight: 100
url: /sv/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En `PivotTable` med flera fält i radområdet visas som en trädstruktur. I en trädstruktur med ett yttre `category`-fält och ett inre `product`-fält visas de motsvarande produktobjekten under respektive kategori.
Aspose.Cells tillhandahåller tre separata kontroller för att administrera denna trädstruktur:
- `PivotItem.isDetailHidden()` och `PivotItem.setDetailHidden()` styr om ett enskilt pivotobjekt är expanderad eller komprimerat.
- `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` styr om detaljerna för varje objekt i ett fält visas eller döljs.
- `PivotTable.getShowDrill()` och `PivotTable.setShowDrill()` styr om knapparna `+` och `-` för expandering och komprimering visas i området för radetiketter.
Objektets tillstånd och knapparnas synlighet är oberoende av varandra. Om värdet för drillknapparna sätts till `False`, döljs knapparna, men inga pivotobjekt expanderas eller komprimeras.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` och `PivotField.hideAllDetails()` är parametrlösa metoder och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En `PivotTable` som innehåller två eller fler fält i radområdet, till exempel `category` och `product`, visar varje objekt i det yttre fältet med de motsvarande objekten i det inre fältet under sig.
- Stora trädstrukturer kan bli svåra att överblicka. Genom att komprimera valda objekt skapas en rapport där sammanfattningen visas först, samtidigt som användarna kan expandera relevanta objekt vid behov.
- Aspose.Cells stöder kontroll på objektnivå via `PivotItem.isDetailHidden()` och `PivotItem.setDetailHidden()`, kontroll av hela fältet via `PivotField.showAllDetails()` och `PivotField.hideAllDetails()` samt kontroll av drillknapparnas synlighet via `PivotTable.getShowDrill()` och `PivotTable.setShowDrill()`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.isDetailHidden()` anger om ett enskilt pivotobjekt är expanderad eller komprimerad, och `PivotItem.setDetailHidden()` uppdaterar dess tillstånd. Använd `True` för att komprimera ett objekt och dölja de rader som hör till det inre radfältet. Använd `False` för att expandera objektet och visa dessa rader igen.
Exempelstrukturen använder `category` som det yttre radfältet och `product` som det inre radfältet. Hämta objektet `fruit` via `PivotItemCollection`, till exempel med `field.getPivotItems().get("fruit")`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa en exempeltabell med `sheet.getPivotTables().add("=A1:C6", 1, 4)` och använd den returnerade `PivotTable`-instansen direkt.
2. Lägg till `category` i radområdet först och `product` i radområdet sedan. Lägg till `amount` i dataområdet.
3. Hämta `PivotField` för `category` från `PivotTable`-instansens radfältssamling.
4. Anropa `field.getPivotItems().get("fruit").setDetailHidden(True)` för att endast komprimera objektet `fruit`.
5. Anropa `pivotTable.calculateData()` för att uppdatera den renderade layouten hos pivottabellen.
6. Anropa `field.getPivotItems().get("fruit").isDetailHidden()` igen och kontrollera att värdet är `True`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
Anropa `field.getPivotItems().get("fruit").setDetailHidden(False)` och sedan `pivotTable.calculateData()` igen för att senare expandera samma objekt.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har en delsumma på `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har en delsumma på `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` har komprimerats:
- De underordnade raderna för `fruit` är dolda och raden `fruit` visar `105`.
- Objektet `vegetable` förblir expanderat och visar `60`, där `carrot` visar `20` och `potato` visar `40`.
- `Grand Total` förblir `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.hideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.showAllDetails()` expanderar alla komprimerade objekt i fältet. Båda metoderna tar inga argument.
Tillämpa åtgärden på det yttre `category`-fältet så att de inre `product`-detaljerna under varje kategori påverkas. Anropa `pivotTable.calculateData()` efter varje åtgärd för att uppdatera den renderade layouten.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma exempeltabell med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField` för `category` från radfältssamlingen.
3. Anropa `categoryField.hideAllDetails()` utan argument.
4. Anropa `pivotTable.calculateData()`.
5. Bekräfta att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` finns kvar.
6. Anropa `categoryField.showAllDetails()` utan argument.
7. Anropa `pivotTable.calculateData()` igen.
8. Bekräfta att hela trädstrukturen har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda trädstrukturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable` exponerar inställningen för drillknappar som ett vanligt booleskt värde via `getShowDrill()` och `setShowDrill()`. Standardvärdet är `True`. Inställningen motsvarar Excel-alternativet **Visa knappar för expandering och komprimering** i pivottabellens inställningar.
Anropa `pivotTable.setShowDrill(False)` för att dölja drillknapparna `+` och `-` bredvid radetiketterna. Inställningen lagras i pivottabellens definition som attributet `showDrill` och behålls när arbetsboken sparas och läses in igen.
Inställningen för drillknappar styr endast knapparnas synlighet. Den ändrar inte vilka pivotobjekt som är expanderade eller komprimerade. Förväxla den inte med `PivotTable.getEnableDrilldown()` och `PivotTable.setEnableDrilldown()`, som styr drilldown till källdraderna via dubbelklick i stället för visningen av kontrollerna för expandering och komprimering.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen har bevarats:
1. Skapa samma exempeltabell med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Bekräfta att `pivotTable.getShowDrill()` returnerar `True` för den nya PivotTable.
3. Anropa `pivotTable.setShowDrill(False)` utan att ändra inställningen för drilldown som exponeras av `getEnableDrilldown()` och `setEnableDrilldown()`.
4. Anropa `pivotTable.calculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, inspektera den första pivottabellen på det första kalkylbladet och kontrollera att `pivotTable.getShowDrill()` fortfarande returnerar `False`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller sitt nuvarande expanderingstillstånd. Eftersom exemplet inte uttryckligen komprimerar några objekt förblir trädstrukturen i sitt standardmässigt expanderade tillstånd.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/python-java/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/python-java/top-10-show-or-filter-in-pivot-table/)
- [Uppdatera pivottabellen](/cells/sv/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}