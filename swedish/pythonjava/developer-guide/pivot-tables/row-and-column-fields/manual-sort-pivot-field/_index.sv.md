---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Sortera manuellt pivotfältens objekt i Aspose.Cells for Python via Java med relativa förflyttningar, absoluta positioner, byte av objekt och förflyttningar i överordnad nod.
keywords: Aspose.Cells, Python via Java, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /sv/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel låter användare dra objekten i ett pivottabellfält till valfri position. Den resulterande anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for Python via Java 26.11 tillhandahåller flera aktuella API-er för att skapa en manuell objektordning:
- `PivotItem.move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.getPosition()` hämtar objektets nollbaserade position inom fältet; `PivotItem.setPosition(int)` anger positionen.
- `PivotItemCollection.swapItem(int index1, int index2)` byter plats på två objekt på deras nuvarande positioner.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `getPivotItems()`-samling. Till exempel returnerar `product_field.getPivotItems().get("cherry")` **cherry**-objektet i **product**-fältet.
En manuell ordning gäller så länge fältet inte sorteras automatiskt. När objektordningen ändras uppdateras pivottabellens objektssamling. De renderade pivottabellraderna visar den nya ordningen efter att `pivot_table.calculateData()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och får inte användas i ny kod:
- `PivotItem.getPositionInSameParentNode()` är föråldrad. Använd `pivot_table.moveItem(PivotFieldType, list, boolean, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.move(int offset, boolean isSameParent)` är föråldrad. Använd den nuvarande varianten med ett enda argument `PivotItem.move(int)` för alla andra flyttningar och `pivot_table.moveItem(...)` för flyttningar inom en föräldranod.
- `PivotItem.getIndex()` är föråldrad. Använd `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` är föråldrad. Använd `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioritetsfält läses bäst i en affärsordning som **Hög, Medel, Låg**, vilket varken är alfabetiskt eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, t.ex. försäljningsområden eller månader i räkenskapsårsordning.
- Endast ett objekt är felplacerat, t.ex. ett nytt objekt som ska ligga högst upp eller längst ner, och att flytta just det objektet är effektivare än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.move(int offset)` ändrar ett objekts position relativt mot dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet uppåt.
- Ett positivt förskjutningsvärde flyttar objektet nedåt.
- Ett förskjutningsvärde på `0` lämnar objektet på sin nuvarande position.
- Om ett förskjutningsvärde skulle flytta objektet bortom den första eller sista positionen, stannar objektet vid den gränsen utan att ett undantag kastas.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som importerar `jpype` och `asposecells`, hämtar API-klasserna från `asposecells.api`, återskapar källdata, skapar en egen arbetsbok och pivottabell, och är oberoende av andra exempel.
| Rad | Kolumn A | Kolumn B | Kolumn C |
| --- | -------- | -------- | -------- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Använd följande steg för att flytta objekt med en relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med de gemensamma exempeldata.
2. Skapa en pivottabell direkt genom att tilldela resultatet av `worksheet.getPivotTables().add("=A1:C6", 1, 4)` till en `PivotTable`-variabel.
3. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa därefter `pivot_table.calculateData()`.
4. Hämta `product`-fältet via `pivot_table.getRowFields().get(0)`.
5. Flytta **cherry** till toppen med `product_field.getPivotItems().get("cherry").move(-4)`.
6. Flytta **banana** ned två positioner med `product_field.getPivotItems().get("banana").move(2)`.
7. Anropa `pivot_table.calculateData()` igen och läs de renderade radetiketterna från pivottabellintervallet.
8. Skriv ut de renderade etiketterna och `product_field.getPivotItems().get("banana").getPosition()`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen blir `cherry apple carrot potato banana`. Den nollbaserade positionen för **banana** är `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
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
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.getPosition()` läser och `PivotItem.setPosition(int)` skriver ett objekts nollbaserade position bland alla objekt i dess fält. Att ange en position flyttar objektet till den positionen, och objekten mellan den gamla och nya positionen skiftas med ett steg.
Ett värde under `0` behandlas som den första positionen. Ett värde som ligger bortom den sista giltiga positionen behandlas som den sista positionen.
`PivotField.getItems()` listar objektrubriker i deras nuvarande ordning. `PivotField.getOriginalItems()` bevarar källdataordningen, vilket möjliggör jämförelse mellan den aktuella och den ursprungliga sekvensen.
Använd följande steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa en pivottabell.
2. Använd `addFieldToArea` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan pivottabellen.
3. Hämta `product`-fältet och dess **cherry**-objekt.
4. Läs och skriv ut den ursprungliga positionen för **cherry**, som är `4`.
5. Sätt `cherry` till den första positionen med `cherry.setPosition(0)`.
6. Sätt `apple` till den sista positionen med `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Anropa `pivot_table.calculateData()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källdataordningen.
9. Skriv ut den slutliga positionen för **cherry**.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den aktuella objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källdataordningen förblir `apple banana carrot potato cherry`, och den slutliga positionen för **cherry** är `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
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
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **Byt plats på två objekt**
`PivotItemCollection.swapItem(int index1, int index2)` byter plats på två objekt i ett anrop. Det är den enda överlagringen av `swapItem`.
Båda argumenten är nollbaserade positioner i fältets nuvarande ordning. De refererar inte till index i den ursprungliga källdata. Ett index utanför samlingen ger ett `java.lang.IndexOutOfBoundsException`. Att ange samma index två gånger lämnar ordningen oförändrad.
Använd följande steg för att byta plats på pivottabell-objekt:
1. Skapa arbetsboken, fyll med de gemensamma exempeldata och skapa en pivottabell med `product` i radområdet och `amount` i dataområdet.
2. Beräkna pivottabellen och hämta `product_field.getPivotItems()` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4` med `product_field.getPivotItems().swapItem(0, 4)`.
4. Byt plats på positionerna `1` och `3` med `product_field.getPivotItems().swapItem(1, 3)`.
5. Anropa `pivot_table.calculateData()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutliga renderade ordningen blir `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.move` och `PivotItem.setPosition` räknar positioner över alla objekt i fältet, oavsett föräldranod. Följaktligen kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `PivotFieldType.ROW` eller `PivotFieldType.COLUMN`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till objektet som ska flyttas.
- En sökväg som `fruit`, `cherry` identifierar **cherry** inom **fruit**-noden.
- En sökväg med en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpunkten inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde bortom den sista syskonet stannar vid sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet uppåt.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition bortom den första eller sista syskonet stannar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det angivna fältet förblir ordningen oförändrad.
`pivot_table.moveItem` är den enda överlagringen av denna metod.
Använd följande steg för att omordna objekt inom nästlade rad-fält-noder:
1. Skapa arbetsboken och fyll med de gemensamma exempeldata i `A1:C6`.
2. Skapa en pivottabell med `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Använd `addFieldToArea` för att lägga till `category` och sedan `product` i radområdet, samt `amount` i dataområdet.
4. Anropa `pivot_table.calculateData()`.
5. Flytta **cherry** till den första positionen inom **fruit**-noden med `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Flytta **potato** upp en position inom **vegetable**-noden med `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Flytta den yttre **vegetable**-noden själv till toppen med `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Anropa `pivot_table.calculateData()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in arbetsboken igen med `Workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa pivottabellen, anropa `calculateData()`, läs etiketterna igen och skriv ut dem för att demonstrera att den manuella ordningen överlever sparning och återladdning.
Den renderade etikettsekvensen före och efter återladdning är `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
En manuell ordning gäller så länge fältet inte sorteras automatiskt. Att anropa `PivotField.sortBy(SortOrder.ASCENDING)` eller `PivotField.sortBy(SortOrder.DESCENDING)` åsidosätter den manuella ordningen. Att anropa `PivotField.sortBy(SortOrder.NATURAL)` återställer den manuella ordningen.
Kolumnfält använder samma `pivot_table.moveItem`-anrop som radfält. Till exempel flyttar `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` **Q2** före föregående objekt.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/python-java/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/python-java/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}