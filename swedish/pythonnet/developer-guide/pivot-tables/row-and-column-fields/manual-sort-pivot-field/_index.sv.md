---
title: Manuell sortering av pivotfält
linktitle: Manuell sortering av pivotfält
description: Sortera manuellt fältobjekt i en PivotTable i Aspose.Cells for Python via .NET med relativa förflyttningar, absoluta positioner, byte av objekt och förflyttningar inom föräldranod.
keywords: Aspose.Cells, Python via .NET, pivottabell, pivotfält, manuell sortering, pivotobjekt, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /sv/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Microsoft Excel tillåter användare att dra objekten i ett PivotTable-fält till vilken position som helst. Den anpassade ordningen kan skilja sig både från källdataordningen och en alfabetisk ordning.
Aspose.Cells for Python via .NET 26.11 tillhandahåller flera aktuella API:er för att etablera en manuell objektordning:
- `PivotItem.move(int offset)` flyttar ett objekt upp eller ner med ett relativt antal positioner.
- `PivotItem.position` får eller sätter den noll-baserade positionen för ett objekt inom dess fält.
- `PivotItemCollection.swap_item(int index1, int index2)` byter plats på två objekt på deras aktuella positioner.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` flyttar ett objekt inom dess föräldranod när flera fält är nästlade i rad- eller kolumnområdet.
Fältobjekt nås via fältets `pivot_items`-samling. Till exempel returnerar `product_field.pivot_items.get("cherry")` **cherry**-objektet i **product**-fältet.
En manuell ordning respekteras medan fältet inte sorteras automatiskt. Ändring av objektordningen uppdaterar PivotTable-objektssamlingen. De renderade PivotTable-raderna visar den nya ordningen efter att `pivot_table.calculate_data()` har anropats.

{{% alert color="primary" %}}
Följande medlemmar är föråldrade och ska inte användas i ny kod:
- `PivotItem.position_in_same_parent_node` är föråldrad. Använd `PivotTable.move_item(PivotFieldType, list, bool, int)` för att flytta ett objekt inom dess föräldranod.
- `PivotItem.move(int offset, bool is_same_parent)` är föråldrad. Använd den aktuella varianten med ett enda argument `PivotItem.move(int)` för alla andra förflyttningar och `PivotTable.move_item(...)` för förflyttningar inom en föräldranod.
- `PivotItem.index` är föråldrad. Använd `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` är föråldrad. Använd `PivotItemCollection.swap_item`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- Ett status- eller prioritetsfält läses bäst i en affärsordning som **Hög, Medel, Låg**, vilket varken är alfabetisk eller följer källdataordningen.
- En rapport måste följa en fast företagssekvens, t.ex. försäljningsområden eller månader i räkenskapsårsordning.
- Endast ett objekt är felplacerat, t.ex. ett nytt objekt som ska ligga högst upp eller längst ner, och att flytta det objektet är mer effektivt än att sortera hela fältet.
- Två fält är nästlade i radområdet, och objekten i det inre fältet behöver en annan ordning inom en av de yttre grupperna.

## **Flytta ett objekt med relativ förskjutning**
`PivotItem.move(int offset)` ändrar ett objekts position relativt till dess nuvarande position:
- Ett negativt förskjutningsvärde flyttar objektet uppåt.
- Ett positivt förskjutningsvärde flyttar objektet nedåt.
- Ett förskjutningsvärde på `0` lämnar objektet på sin nuvarande position.
- Om ett förskjutningsvärde skulle flytta objektet utanför den första eller sista positionen, stannar objektet vid den gränsen istället för att kasta ett undantag.
Alla exempel använder följande källdata. Varje exempel är ett fristående komplett program som importerar `aspose.cells` och `aspose.cells.pivot`, återskapar källdatan, skapar sin egen arbetsbok och pivottabell och är oberoende av andra exempel.
| Rad | Kolumn A | Kolumn B | Kolumn C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Använd följande steg för att flytta objekt med relativ förskjutning:
1. Skapa en arbetsbok och fyll cellerna `A1:C6` med de gemensamma exempeldata.
2. Skapa en pivottabell direkt genom att tilldela resultatet av `worksheet.pivot_tables.add("=A1:C6", 1, 4)` till en variabel av typen `PivotTable`.
3. Använd `add_field_to_area` för att lägga till `product` i radområdet och `amount` i dataområdet, och anropa sedan `pivot_table.calculate_data()`.
4. Hämta `product`-fältet via `pivot_table.row_fields[0]`.
5. Flytta **cherry** till toppen med `product_field.pivot_items.get("cherry").move(-4)`.
6. Flytta **banana** ner två positioner med `product_field.pivot_items.get("banana").move(2)`.
7. Anropa `pivot_table.calculate_data()` igen och läs de renderade radetiketterna från pivottabellens intervall.
8. Skriv ut de renderade etiketterna och `product_field.pivot_items.get("banana").position`.
9. Spara arbetsboken som `outputManualSortByMove.xlsx`.
Den renderade objektordningen är `cherry apple carrot potato banana`. Den noll-baserade positionen för **banana** är `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Ange den absoluta positionen för ett objekt**
`PivotItem.position` är en noll-baserad, läs/skriv-egenskap av typen heltal som representerar ett objekts position bland alla objekt i dess fält. Att tilldela en position flyttar objektet till den positionen, och objekten mellan dess gamla och nya position förskjuts med ett steg.
Ett värde under `0` behandlas som den första positionen. Ett värde som överstiger den sista giltiga positionen behandlas som den sista positionen.
`PivotField.items` listar objektrubriker i deras nuvarande ordning. `PivotField.original_items` bevarar källdataordningen, vilket möjliggör jämförelse mellan den aktuella och den ursprungliga sekvensen.
Använd följande steg för att ange absoluta objektpositioner:
1. Skapa arbetsboken, fyll den med de gemensamma exempeldata och skapa pivottabellen.
2. Använd `add_field_to_area` för att lägga till `product` i radområdet och `amount` i dataområdet, och beräkna sedan pivottabellen.
3. Hämta `product`-fältet och dess **cherry**-objekt.
4. Läs och skriv ut den initiala positionen för **cherry**, som är `4`.
5. Tilldela `cherry.position = 0`.
6. Tilldela `product_field.pivot_items.get("apple").position = 4`.
7. Anropa `pivot_table.calculate_data()`.
8. Skriv ut den aktuella objektordningen och den ursprungliga källordningen.
9. Skriv ut den slutgiltiga positionen för **cherry**.
10. Spara arbetsboken som `outputManualSortByPosition.xlsx`.
Den nuvarande objektordningen är `cherry banana carrot potato apple`. Den ursprungliga källordningen förblir `apple banana carrot potato cherry`, och den slutgiltiga positionen för **cherry** är `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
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
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **Byt plats på två objekt**
`PivotItemCollection.swap_item(int index1, int index2)` byter plats på två objekt i ett anrop. Det är det enda överlagringen av `swap_item`.
Båda argumenten är noll-baserade positioner i fältets nuvarande ordning. De refererar inte till index i den ursprungliga källdata. Ett index utanför samlingen orsakar ett `RuntimeError`. Att ange samma index två gånger lämnar ordningen oförändrad.
Använd följande steg för att byta plats på PivotTable-objekt:
1. Skapa arbetsboken, fyll den med de gemensamma exempeldata och skapa pivottabellen med `product` i radområdet och `amount` i dataområdet.
2. Beräkna pivottabellen och hämta `product_field.pivot_items` som en `PivotItemCollection`.
3. Byt plats på positionerna `0` och `4`.
4. Byt plats på positionerna `1` och `3`.
5. Anropa `pivot_table.calculate_data()` och läs de renderade radetiketterna.
6. Skriv ut de renderade etiketterna.
7. Spara arbetsboken som `outputManualSortBySwap.xlsx`.
Den slutliga renderade ordningen är `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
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
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Flytta ett objekt inom dess föräldranod**
När flera fält är nästlade i rad- eller kolumnområdet tillhör varje objekt i ett inre fält det föräldraobjekt som visas ovanför det. `PivotItem.move` och `PivotItem.position` räknar positioner över alla objekt i fältet, oavsett föräldranod. Följaktligen kan en relativ förskjutning på `1` hoppa över objekt som tillhör en annan nod.
Använd `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` för att ordna objekt inom en föräldranod:
- `region` identifierar fältområdet och är antingen `PivotFieldType.ROW` eller `PivotFieldType.COLUMN`.
- `nodes` är sökvägen av objektrubriker från det yttre objektet ner till det objekt som ska flyttas.
- En sökväg som `fruit`, `cherry` identifierar **cherry** inom **fruit**-noden.
- En sökväg som innehåller en objektrubrik adresserar ett objekt i det yttre fältet.
- När `absolute` är `true` är `offset` målpositionen inom noden: `0` är den första positionen, ett negativt värde är den sista positionen, och ett värde som överstiger det sista syskonet stannar vid sista positionen.
- När `absolute` är `false` är `offset` ett relativt antal positioner. Ett negativt värde flyttar objektet uppåt.
- Objektet lämnar aldrig sin föräldranod.
- En förskjutning eller målposition utanför det första eller sista syskonet stannar vid den gränsen.
- Om sökvägen inte identifierar ett objekt i det specificerade fältet, förblir ordningen oförändrad.
`pivot_table.move_item` är den enda överlagringen av denna metod.
Använd följande steg för att omordna objekt inom nästlade rad-fält-noder:
1. Skapa arbetsboken och fyll med de gemensamma exempeldata i `A1:C6`.
2. Skapa pivottabellen med `worksheet.pivot_tables.add("=A1:C6", 1, 4)`.
3. Använd `add_field_to_area` för att lägga till `category` och sedan `product` i radområdet, och lägg till `amount` i dataområdet.
4. Anropa `pivot_table.calculate_data()`.
5. Flytta **cherry** till den första positionen inom **fruit**-noden med `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Flytta **potato** upp en position inom **vegetable**-noden med `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Flytta själva **vegetable**-yttre noden till toppen med `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Anropa `pivot_table.calculate_data()` och läs de renderade radetiketterna.
9. Skriv ut de renderade etiketterna.
10. Spara arbetsboken som `outputManualSortInNode.xlsx`.
11. Läs in arbetsboken igen med `Workbook("outputManualSortInNode.xlsx")`.
12. Hämta den inlästa pivottabellen, anropa `calculate_data()`, läs etiketterna igen och skriv ut dem för att demonstrera att den manuella ordningen överlever sparning och återinläsning.
Den renderade etikettsekvensen före och efter återinläsning är `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
En manuell ordning gäller medan fältet inte sorteras automatiskt. Att anropa `PivotField.sort_by(SortOrder.ASCENDING)` eller `PivotField.sort_by(SortOrder.DESCENDING)` åsidosätter den manuella ordningen. Att anropa `PivotField.sort_by(SortOrder.NATURAL)` återställer den manuella ordningen.
Kolumnfält använder samma `pivot_table.move_item`-anrop som radfält. Till exempel, `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` flyttar **Q2** före föregående objekt.
{{% /alert %}}

## **Relaterade artiklar**
- [Sortera pivotfält automatiskt](/cells/sv/python-net/auto-sort-pivot-field/)
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/python-net/discrete-group-pivot-fields/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}