---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att autosortera ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna i ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser tillbaka inställningarna för autosortering med Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, pivottabell, autosortering, PivotField, sort_by, SortOrder, sort_setting, totalsumma, Python, Excel-pivottabell
type: docs
weight: 110
url: /sv/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med metoderna `PivotField.sort_by`, som motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.sort_by(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` sorterar objekten efter värdena i ett datafält. Ange `None` som argumentet `cell_name` för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller i en värderad för att rangordna objekten endast efter den valda kolumnen eller raden.
- `PivotField.sort_setting` returnerar den tillämpade autosorteringskonfigurationen som ett `PivotFieldSortSetting`-objekt.
Argumentet `field_sorted_by` är det nollbaserade indexet för datafältet vars värden används för att rangordna objekten, så att `0` anger det första fältet i dataområdet och `1` det andra. `SortOrder` anger `ASCENDING`, `DESCENDING` och `NATURAL`, där `NATURAL` behåller objekten i deras källordning.
När en sortering har tillämpats anropar du `pivot_table.calculate_data()` så att det renderade pivottabellområdet återspeglar den nya objektordningen. Samlingen `pivot_field.pivot_items` för själva fältet behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är anledningen till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.is_auto_sort`, `PivotField.is_ascend_sort`, `PivotField.auto_sort_field` och `PivotField.non_auto_sort_default` är föråldrade. Överlagringarna `sort_by(SortOrder, int)` med två argument och `sort_by(SortOrder, int, PivotLineType, str)` med fyra argument är också föråldrade. Använd i stället metoderna `sort_by` med en respektive tre argument tillsammans med `PivotField.sort_setting`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättast att läsa när de starkaste resultaten kommer först. Att sortera ett radfält efter totalsummorna i ett datafält i fallande ordning flyttar den högsta totalsumman till toppen.
- När en pivottabell placerar ett fält i kolumnområdet är det ofta endast en rad som är intressant för rankningen, till exempel en rad med värden för ett enskilt kvartal eller en enskild region. Vid sortering efter en vald rad eller kolumn rangordnas objekten efter värdena i den specifika raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som återöppnar sparade arbetsböcker kan verifiera en befintlig autosorteringskonfiguration via `PivotField.sort_setting` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`PivotField.sort_by(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `pivot_table.calculate_data()` har anropats.
Exempeldata innehåller tre regioner i icke-alfabetisk källordning: `West`, `East` och `North`. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa pivottabellen med `worksheet.pivot_tables.add("=A1:C7", 1, 4)` och använd den returnerade `PivotTable` direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivot_table.calculate_data()` en gång så att pivottabellområdet genereras.
4. Anropa `region_field.sort_by(SortOrder.ASCENDING)` på radfältet.
5. Anropa `pivot_table.calculate_data()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
Den renderade radordningen ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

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
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
Om fältet redan har en värdebaserad autosorteringskonfiguration ändrar anropet med ett argument till `sort_by(SortOrder)` endast sorteringsriktningen i den konfigurationen; det återställer inte fältet till etikettsortering. Kontrollera `PivotField.sort_setting.is_sort_by_labels` för att bekräfta vilket läge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cell_name` är `None` rangordnas objekten efter totalsummorna i datafältet som identifieras av `field_sorted_by`.
I exempeldata är totalsummorna `60` för `West`, `70` för `East` och `80` för `North`. En fallande sortering efter totalsummor flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma pivottabell med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivot_table.calculate_data()` en gång så att pivottabellområdet genereras.
3. Anropa `region_field.sort_by(SortOrder.DESCENDING, 0, None)` så att datafältet med index `0` rangordnar regionerna efter deras totalsummor.
4. Anropa `pivot_table.calculate_data()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
Den renderade radordningen ändras från `West`, `East`, `North` till ordningen nedan.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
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
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **Sortera efter en vald rad eller kolumn**
Överlagringen med tre argument rangordnar på samma sätt objekten efter värdena i en vald kolumn eller rad när `cell_name` anger en cell i den kolumnen eller raden. Varje cell i värdekolumnen fungerar för ett radfält, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer vilken kolumn cellen tillhör. Detsamma gäller för en rad med värden när fältet är ett kolumnfält. Exemplen använder totalsummecellen. En cell utanför värdekolumnerna, till exempel en radetikettcell eller en cell utanför pivottabellområdet, gör att `ArgumentOutOfRangeException` uppstår.
I exemplet placeras nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cellen `E2`, så att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och raden med totalsumman är rad `7`. Kolumnen `G` innehåller `Q2`-värdena, vilket gör `G7` till totalsummecellen i `Q2`-kolumnen.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa pivottabellen med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivot_table.calculate_data()` en gång så att pivottabellområdet genereras.
3. Anropa `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` för att rangordna regionerna efter värdena i `Q2`-kolumnen.
4. Anropa `pivot_table.calculate_data()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
`Q2`-värdena är `60` för `East`, `50` för `North` och `20` för `West`, så en fallande sortering ger ordningen nedan.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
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
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

Ett kolumnfält sorteras på samma sätt, med undantaget att den valda cellen identifierar en rad. Den kolumn som visar totalsumman är `H`, och `West`-raden är rad `4`, så `H4` är totalsummecellen i `West`-raden. `West`-raden innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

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
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **Hämta inställningarna för automatisk sortering**
`PivotField.sort_setting` returnerar ett `PivotFieldSortSetting`-objekt som representerar den autosorteringskonfiguration som för närvarande tillämpas på fältet. Dess medlemmar visar hur fältet sorteras:
- `sort_type` returnerar sorteringsriktningen (`SortOrder`), till exempel `SortOrder.ASCENDING` eller `SortOrder.DESCENDING`. Ett nytt fält rapporterar `SortOrder.NATURAL`, vilket behåller objekten i deras källordning.
- `is_sort_by_labels` returnerar `True` när objekten sorteras efter sina etiketter.
- `sort_by` returnerar det nollbaserade indexet för datafältet vars värden används för att rangordna objekten, eller `-1` när fältet sorteras efter etiketter.
- `cell` returnerar namnet på cellen som identifierar den valda värdekolumnen eller värderaden, eller `None` för etikettsortering och totalsummesortering.
- `line_type_sorted_by` returnerar `PivotLineType.GRAND_TOTAL` när objekten rangordnas efter totalsummor och `PivotLineType.REGULAR` när de rangordnas efter en vald rad eller kolumn. En etikettsortering rapporterar också `PivotLineType.GRAND_TOTAL`, så `is_sort_by_labels` är den medlem som skiljer lägena åt.
- `is_simple_sort` returnerar `True` för ett nytt fält och förblir `True` efter att metoderna `sort_by` har tillämpats.
När medlemmarna med enumvärden skrivs ut returnerar de sina heltalsvärden: `SortOrder.ASCENDING` är `0`, `SortOrder.DESCENDING` är `1`, `SortOrder.NATURAL` är `2`, `PivotLineType.REGULAR` är `0`, `PivotLineType.SUBTOTAL` är `1` och `PivotLineType.GRAND_TOTAL` är `2`. De utskrivna talen i exemplet nedan motsvarar dessa konstanter.
Konfigurationen lagras i pivottabellen och finns kvar när arbetsboken sparas och läses in igen.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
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
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/python-net/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/python-net/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}