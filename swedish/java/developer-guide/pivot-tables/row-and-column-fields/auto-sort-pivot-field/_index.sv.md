---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig hur du automatiskt sorterar ett pivotfält i en Excel-pivottabell efter etiketter, totalsummorna i ett datafält eller värdena i en vald rad eller kolumn, och hur du läser tillbaka inställningarna för automatisk sortering med Aspose.Cells for Java.
keywords: Aspose.Cells, Java, pivottabell, automatisk sortering, PivotField, sortBy, SortOrder, SortSetting, totalsumma, Excel-pivottabell
type: docs
weight: 110
url: /sv/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av metoderna `PivotField.sortBy`, som motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.sortBy(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sorterar objekten efter värdena i ett datafält. Ange `null` som argumentet `cellName` för att rangordna objekten efter totalsummor, eller ange namnet på en cell i en värdekolumn eller värderad för att rangordna objekten endast efter den valda kolumnen eller raden.
- `PivotField.getSortSetting()` läser tillbaka den tillämpade konfigurationen för automatisk sortering som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för det datafält vars värden används för att rangordna objekten, så `0` avser det första fältet i dataområdet och `1` det andra. `SortOrder` definierar `ASCENDING`, `DESCENDING` och `NATURAL`, där `NATURAL` behåller objekten i källordning.
När en sortering har tillämpats, anropa `PivotTable.calculateData()` så att det renderade pivottabellområdet speglar objektens nya ordning. Fältets egen `PivotField.getPivotItems()`-samling behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är anledningen till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` och `PivotField.getNonAutoSortDefault()` är föråldrade. Även överladdningarna `sortBy(SortOrder, int)` och `sortBy(SortOrder, int, PivotLineType, String)` är föråldrade. Använd i stället metoderna `sortBy` med ett argument respektive tre argument tillsammans med `PivotField.getSortSetting()`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättast att läsa när de högsta resultaten kommer först. Om radfältet sorteras efter totalsummorna i ett datafält i fallande ordning flyttas den högsta totalsumman till toppen.
- När en pivottabell placerar ett fält i kolumnområdet gäller den relevanta rangordningen ofta endast en rad, till exempel värdena för ett enskilt kvartal eller en enskild region. Om objekten sorteras efter en vald rad eller kolumn rangordnas de efter värdena i den specifika raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som återöppnar sparade arbetsböcker kan verifiera en befintlig konfiguration för automatisk sortering via `PivotField.getSortSetting()` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`PivotField.sortBy(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `PivotTable.calculateData()` har anropats.
Exempeldata innehåller tre regioner i icke-alfabetisk källordning: `West`, `East` och `North`. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa en pivottabell med `worksheet.getPivotTables().add("=A1:C7", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.sortBy(SortOrder.ASCENDING)` på radfältet.
5. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till den alfabetiska ordning som visas nedan.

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
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Om fältet redan har en värdebaserad konfiguration för automatisk sortering ändrar anropet `sortBy(SortOrder)` endast riktningen för den konfigurationen; det återställer inte fältet till etikettsortering. Kontrollera `PivotField.getSortSetting().getIsSortByLabels()` för att bekräfta vilket läge som är aktivt.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. När `cellName` är `null` rangordnas objekten efter totalsummorna i det datafält som anges av `fieldSortedBy`.
Exempeldata ger totalsummorna per region: `West` med `60`, `East` med `70` och `North` med `80`. En fallande sortering efter totalsummor flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa samma pivottabell med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrder.DESCENDING, 0, null)` så att regionerna rangordnas efter totalsummorna i datafältet med index `0`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från `West`, `East`, `North` till rangordningen nedan.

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
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Sortera efter en vald rad eller kolumn**
Den treargumentiga överladdningen rangordnar på samma sätt objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den kolumnen eller raden. För ett radfält fungerar valfri cell i värdekolumnen, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer vilken kolumn cellen tillhör; samma sak gäller för en värderad i ett kolumnfält. Exemplen använder motsvarande cell med totalsumma. En cell utanför värdekolumnerna, till exempel en radetikettcell eller en cell utanför pivottabellområdet, medför att `IllegalArgumentException` kastas.
Exemplet placerar nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cell `E2`, så att kvartalsrubrikerna ligger i rad `3`, regionraderna upptar raderna `4` till `6` och totalsummaraden är rad `7`. Kolumn `G` innehåller `Q2`-värdena, vilket gör `G7` till cellen med totalsumman för kolumnen `Q2`.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa en pivottabell med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.calculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` för att rangordna regionerna efter värdena i kolumnen `Q2`.
4. Anropa `pivotTable.calculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
De `Q2`-värdena är `East` med `60`, `North` med `50` och `West` med `20`, så en fallande sortering ger ordningen nedan.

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
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Ett kolumnfält sorteras på samma sätt, med undantag av att den valda cellen anger en rad. Totalsummakolumnen är kolumn `H`. Eftersom `West`-raden är rad `4`, är `H4` cellen med totalsumman för `West`-raden. `West`-raden innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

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
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Hämta inställningarna för automatisk sortering**
`PivotField.getSortSetting()` returnerar den konfiguration för automatisk sortering som för närvarande tillämpas på fältet, i form av ett `PivotFieldSortSetting`-objekt. Medlemmarna anger hur fältet sorteras:
- `getSortType()` returnerar sorteringsriktningen enligt `SortOrder`, till exempel `ASCENDING` eller `DESCENDING`. Ett nytt fält rapporterar `NATURAL`, vilket behåller objekten i källordning.
- `isSortByLabels()` returnerar `true` när objekten sorteras efter sina etiketter.
- `getSortBy()` returnerar det nollbaserade indexet för det datafält vars värden används för att rangordna objekten, eller `-1` när fältet sorteras efter etiketter.
- `getCell()` returnerar namnet på den cell som identifierar den valda värdekolumnen eller värderaden, eller `null` för etikettsorteringar och sorteringar efter totalsummor.
- `getLineTypeSortedBy()` returnerar `GRAND_TOTAL` när objekten rangordnas efter totalsummor och `REGULAR` när de rangordnas efter en vald rad eller kolumn. En etikettsortering rapporterar också `GRAND_TOTAL`, så det är `getIsSortByLabels()` som skiljer lägena åt.
- `isSimpleSort()` returnerar `true` för ett nytt fält och förblir `true` även efter att `sortBy`-metoderna har tillämpats.
På Java returnerar getegenskaperna med enumvärden heltalsvärden: `SortOrder.ASCENDING` är `0`, `DESCENDING` är `1`, `NATURAL` är `2`, och `PivotLineType.REGULAR` är `0`, `SUBTOTAL` är `1`, `GRAND_TOTAL` är `2`. De tal som skrivs ut i exemplet nedan motsvarar dessa konstanter.
Konfigurationen lagras tillsammans med pivottabellen och bevaras när arbetsboken sparas och läses in igen.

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
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/java/group-pivot-fields-in-the-pivot-table/)
- [Diskret gruppering av objekt i pivotfält](/cells/sv/java/discrete-group-pivot-fields/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/java/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}