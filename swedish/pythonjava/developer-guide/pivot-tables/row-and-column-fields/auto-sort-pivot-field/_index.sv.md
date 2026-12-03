---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig hur du automatiskt sorterar ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna för ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser tillbaka inställningarna för automatisk sortering med Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Python via Java, pivottabell, automatisk sortering, PivotField, sortBy, SortOrderType, getSortSetting, totalsumma, Python, Excel-pivottabell
type: docs
weight: 110
url: /sv/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av metoderna `PivotField.sortBy`, som motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.sortBy(SortOrderType)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` sorterar objekten efter värdena i ett datafält. Ange `None` som `cellName`-argumentet för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller värderad för att rangordna objekten endast efter den valda kolumnen eller raden.
- `PivotField.getSortSetting()` läser tillbaka den tillämpade konfigurationen för automatisk sortering som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för det datafält vars värden används för att rangordna objekten, där `0` avser det första fältet i dataområdet och `1` det andra. `SortOrderType` definierar `ASCENDING`, `DESCENDING` och `NATURAL`, där `NATURAL` behåller objekten i deras källordning.
När en sortering har tillämpats anropar du `PivotTable.calculateData()` så att det renderade pivottabellområdet speglar den nya objektordningen. Samlingen `PivotField.getPivotItems()` för fältet självt behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är skälet till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` och `PivotField.getNonAutoSortDefault()` är föråldrade. Överlagringen `sortBy(SortOrderType, int)` med två argument och överlagringen `sortBy(SortOrderType, int, PivotLineType, String)` med fyra argument är också föråldrade. Använd i stället `sortBy`-metoderna med ett respektive tre argument tillsammans med `PivotField.getSortSetting()`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättast att läsa när de bästa resultaten kommer först. Att sortera ett radfält efter totalsummorna för ett datafält i fallande ordning flyttar den högsta summan till toppen.
- När en pivottabell placerar ett fält i kolumnområdet är en rangordning ofta endast intressant för en viss rad, till exempel siffrorna för ett enskilt kvartal eller en enskild region. Att sortera efter en vald rad eller kolumn rangordnar objekten efter värdena i just den raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som öppnar sparade arbetsböcker igen kan verifiera en befintlig konfiguration för automatisk sortering via `PivotField.getSortSetting()` utan att tillämpa någon sortering på nytt.

## **Sortera efter etikett**
`PivotField.sortBy(SortOrderType)` sorterar objekten i ett pivotfält efter deras etiketter. När det tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `PivotTable.calculateData()` har anropats.
Exempeldata innehåller tre regioner i icke-alfabetisk källordning: `West`, `East` och `North`. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa en exempelpivottabell med `worksheet.getPivotTables().add("=A1:C7", 1, 4)` och använd den returnerade `PivotTable`-instansen direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.sortBy(SortOrderType.ASCENDING)` på radfältet.
5. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Om fältet redan har en värdebaserad konfiguration för automatisk sortering ändrar anropet `sortBy(SortOrderType)` med ett argument endast riktningen för den konfigurationen; det återställer inte fältet till läget för sortering efter etiketter. Kontrollera `PivotField.getSortSetting().isSortByLabels()` för att bekräfta vilket läge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `None` rangordnas objekten efter totalsummorna för det datafält som identifieras av `fieldSortedBy`.
Exempeldata ger regionssummorna `West` med `60`, `East` med `70` och `North` med `80`. En fallande sortering efter totalsummor flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma exempelpivottabell med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` så att datafältet med index `0` används för att rangordna regionerna efter deras totalsummor.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från `West`, `East`, `North` till rangordningen nedan.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Sortera efter en vald rad eller kolumn**
Samma överlagring med tre argument rangordnar objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den kolumnen eller raden. För ett radfält fungerar valfri cell i värdekolumnen, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer vilken kolumn cellen tillhör; detsamma gäller en värderad för ett kolumnfält. Exemplen använder totalsummecellen. En cell utanför värdekolumnerna, till exempel en cell med en radetikett eller en cell utanför pivottabellområdet, utlöser `IllegalArgumentException`.
Exemplet placerar nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cellen `E2`, så att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och totalsummaraden är rad `7`. Kolumnen `G` innehåller `Q2`-värdena, vilket gör att `G7` blir totalsummecellen för kolumnen `Q2`.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa en exempelpivottabell med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
De `Q2`-värdena är `60` för `East`, `50` för `North` och `20` för `West`, så en fallande sortering ger ordningen nedan.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Ett kolumnfält sorteras på samma sätt, med undantaget att den valda cellen identifierar en rad. Totalsummekolumnen är kolumn `H`, och raden `West` är rad `4`, så `H4` är totalsummecellen för raden `West`. Raden `West` innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Hämta inställningarna för automatisk sortering**
`PivotField.getSortSetting()` returnerar den aktuella konfigurationen för automatisk sortering i form av ett `PivotFieldSortSetting`-objekt. Dess medlemmar anger hur fältet sorteras:
- `getSortType()` returnerar sorteringsriktningen som ett `SortOrderType`-värde, till exempel `ASCENDING` eller `DESCENDING`. För ett nytt fält anges `NATURAL`, vilket behåller objekten i deras källordning.
- `isSortByLabels()` returnerar `True` när objekten sorteras efter deras etiketter.
- `getSortBy()` returnerar det nollbaserade indexet för det datafält vars värden används för att rangordna objekten, eller `-1` när fältet sorteras efter etiketter.
- `getCell()` returnerar namnet på den cell som identifierar den valda värdekolumnen eller värderaden, eller `None` för etikettsorteringar och sorteringar efter totalsummor.
- `getLineTypeSortedBy()` returnerar `PivotLineType.GRAND_TOTAL` när objekten rangordnas efter totalsummor och `PivotLineType.REGULAR` när de rangordnas efter en vald rad eller kolumn. En etikettsortering anger också `PivotLineType.GRAND_TOTAL`, så det är `isSortByLabels()` som skiljer lägena åt.
- `isSimpleSort()` returnerar `True` för ett nytt fält och är fortfarande `True` efter att `sortBy`-metoderna har tillämpats.
Konfigurationen lagras tillsammans med pivottabellen och bevaras när arbetsboken sparas och läses in igen.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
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
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/python-java/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/python-java/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}