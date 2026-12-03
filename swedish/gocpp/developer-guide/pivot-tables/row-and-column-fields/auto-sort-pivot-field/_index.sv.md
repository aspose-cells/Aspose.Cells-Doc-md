---
title: Sortera pivotfält automatiskt
linktitle: Sortera pivotfält automatiskt
description: Lär dig att autosortera ett pivotfält i en Excel-pivottabell efter etiketter, efter totalsummorna i ett datafält eller efter värdena i en vald rad eller kolumn, och hur du läser tillbaka autosorteringsinställningarna med Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, pivottabell, autosortering, PivotField, SortBy, SortOrder, SortSetting, totalsumma, C++, Excel-pivottabell
type: docs
weight: 110
url: /sv/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
Som standard behåller ett pivotfält sina objekt i källordning. Aspose.Cells kan sortera objekten i ett pivotfält automatiskt med hjälp av metoderna `PivotField.SortBy`, vilket motsvarar **AutoSort**-alternativen i en Excel-pivottabell:
- `PivotField.SortBy(SortOrder)` sorterar objekten efter deras etiketter, vilket är etikettsortering.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` sorterar objekten efter värdena i ett datafält. Go-bindningen kan inte skicka `null` för `cellName` och avvisar ett tomt värde. Ange därför namnet på en cell i en värdekolumn eller i en värderad för att rangordna objekten efter den valda kolumnen eller raden. Exemplet med totalsummor nedan rangordnar efter `F6`, totalsummecellen i datakolumnen, vilket ger ordningen efter totalsummor.
- `PivotField.GetSortSetting()` läser tillbaka den tillämpade autosorteringskonfigurationen som ett `PivotFieldSortSetting`-objekt.
Argumentet `fieldSortedBy` är det nollbaserade indexet för det datafält vars värden används för att rangordna objekten. `0` avser alltså det första fältet i dataområdet och `1` det andra. `SortOrder` innehåller `SortOrder_Ascending`, `SortOrder_Descending` och `SortOrder_Natural`, där `SortOrder_Natural` behåller objekten i källordning.
När en sortering har tillämpats ska du anropa `PivotTable.CalculateData()` så att det renderade pivottabellområdet återspeglar den nya objektordningen. `GetPivotItems()`-samlingen för själva fältet behåller källordningen; endast de renderade raderna och kolumnerna ordnas om, vilket är anledningen till att exemplen nedan läser de renderade cellerna i pivottabellområdet.

{{% alert color="primary" %}}
De föråldrade klassiska autosorteringsmedlemmarna (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault` och `SortBy`-överladdningen som tar en `PivotLineType`) finns inte alls i Go-bindningen. Använd i stället `SortBy_SortOrder`, `SortBy_SortOrder_Int_String` och `GetSortSetting()`.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som listrar regioner i källordning är svår att överblicka. Att sortera radfältet alfabetiskt efter etikett ger en stabil och förutsägbar ordning.
- En försäljningsrapport är lättare att läsa när de starkaste resultaten kommer först. Om ett radfält sorteras efter totalsummorna i ett datafält i fallande ordning flyttas den högsta summan till toppen.
- När en pivottabell placerar ett fält i kolumnområdet avser den intressanta rangordningen ofta endast en rad, till exempel värdena för ett enskilt kvartal eller en enskild region. Sortering efter en vald rad eller kolumn rangordnar objekten efter värdena i just den raden eller kolumnen i stället för efter totalsummorna.
- Ett arbetsflöde som återöppnar sparade arbetsböcker kan verifiera en befintlig autosorteringskonfiguration via `PivotField.GetSortSetting()` utan att tillämpa någon sortering igen.

## **Sortera efter etikett**
`PivotField.SortBy(SortOrder)` sorterar objekten i ett pivotfält efter deras etiketter. När metoden tillämpas på ett radfält visas radetiketterna i stigande alfabetisk ordning efter att `PivotTable.CalculateData()` har anropats.
Exempeldata innehåller de tre regionerna `West`, `East` och `North` i en källordning som inte är alfabetisk. Kolumnen `sales` är det enda datafältet.
Använd följande sekvens för att sortera ett radfält efter etikett:
1. Skapa en exempel-pivottabell med `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg till `region` i radområdet och `sales` i dataområdet.
3. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
4. Anropa `regionField.SortBy_SortOrder(SortOrder_Ascending)` på radfältet.
5. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
6. Spara arbetsboken som `outputAutoSortByLabel.xlsx`.
De renderade raderna ändras från källordningen `West`, `East`, `North` till `East`, `North`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
Om fältet redan har en värdebaserad autosorteringskonfiguration ändrar anropet till `SortBy_SortOrder` med ett argument endast sorteringsriktningen för konfigurationen; det återställer inte fältet till etikettsortering. Kontrollera `PivotField.GetSortSetting().IsSortByLabels()` för att bekräfta vilket läge som gäller.
{{% /alert %}}

{{% alert color="warning" %}}
**Go-bindningsinformation (v26.10)**: efter att en autosortering har tillämpats via `SortBy_SortOrder` eller `SortBy_SortOrder_Int_String` – etikettsorteringen ovan och exemplen med `F6`/`G7`/`H4` nedan – kan etiketten för det första renderade objektet i det sorterade fältet i vissa fall läsas som en felaktig sträng i stället för den avsedda etiketten (detta har observerats i ungefär hälften av körningarna, och det felaktiga värdet kan bestå i den sparade arbetsboken). Den objektordning som sorteringen ger är korrekt, och autosorteringsinställningarna påverkas inte; endast den renderade etiketten blir felaktig. Därför beskriver exemplen på den här sidan den förväntade ordningen i text i stället för att ange ett garanterat utskrivet resultat. Kör om exemplet och öppna den sparade arbetsboken igen om en renderad etikett verkar vara skadad.
{{% /alert %}}

## **Sortera efter totalsummor i ett datafält**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` rangordnar objekten i ett pivotfält efter värdena i ett datafält i stället för efter deras etiketter. Go-bindningen kan inte skicka `null` för `cellName` och avvisar ett tomt värde med felet `Invalid cell name`, så `F6`, totalsummecellen i datakolumnen, används för rangordning efter totalsummor. Att rangordna regionerna efter värdena i den enda värdekolumnen ger exakt ordningen efter totalsummor.
Exempeldata ger totalsummorna `60` för `West`, `70` för `East` och `80` för `North`. En fallande sortering efter totalsummor flyttar därför `North` till toppen.
Använd följande sekvens för att sortera ett radfält efter totalsummor:
1. Skapa exempel-pivottabellen på samma sätt, med `region` i radområdet och `sales` som enda datafält.
2. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` för att rangordna regionerna efter totalsummorna i kolumnen `sales`.
4. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortByGrandTotal.xlsx`.
De renderade raderna ändras från `West`, `East`, `North` till `North`, `East`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **Sortera efter en vald rad eller kolumn**
Överlagradingen med tre argument rangordnar objekten efter värdena i en vald kolumn eller rad när `cellName` anger en cell i den kolumnen eller raden. Alla celler i värdekolumnen fungerar för ett radfält, oavsett om det är en datacell, en totalsummecell eller en kolumnrubrikscell, eftersom Aspose.Cells bestämmer vilken kolumn cellen tillhör. Samma gäller för en värderad och ett kolumnfält. Exemplen använder totalsummecellen. En cell utanför värdekolumnerna, till exempel en cell med en radetikett eller en cell utanför pivottabellområdet, leder till att bindningen returnerar ett fel som anger att indexet ligger utanför intervallet.
Exemplet placerar nu `quarter` i kolumnområdet. Det renderade pivottabellområdet börjar vid cell `E2`, så kvartalsrubrikerna ligger i rad `3`, regionraderna upptar rad `4` till `6` och raden med totalsummor ligger i rad `7`. Kolumn `G` innehåller `Q2`-värdena, vilket gör att `G7` är totalsummecellen i `Q2`-kolumnen.
Använd följande sekvens för att sortera ett radfält efter en vald kolumn:
1. Skapa exempel-pivottabellen med `region` i radområdet, `quarter` i kolumnområdet och `sales` i dataområdet.
2. Anropa `pivotTable.CalculateData()` en gång så att pivottabellområdet skapas.
3. Anropa `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` för att rangordna regionerna efter värdena i `Q2`-kolumnen.
4. Anropa `pivotTable.CalculateData()` igen och läs de renderade radetiketterna.
5. Spara arbetsboken som `outputAutoSortBySelectedColumn.xlsx`.
`Q2`-värdena är `60` för `East`, `50` för `North` och `20` för `West`, så en fallande sortering ger `East`, `North`, `West` (se anteckningen om Go-bindningen ovan om renderade etiketter).

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

Ett kolumnfält sorteras på samma sätt, men den valda cellen identifierar i stället en rad. Totalsummekolumnen är kolumn `H`, och `West`-raden är rad `4`, så `H4` är totalsummecellen i `West`-raden. `West`-raden innehåller `Q1` med `40` och `Q2` med `20`, så en fallande sortering efter den raden placerar `Q1` före `Q2`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **Hämta inställningarna för automatisk sortering**
`PivotField.GetSortSetting()` returnerar den autosorteringskonfiguration som för närvarande är tillämpad på fältet, i form av ett `PivotFieldSortSetting`-objekt. Dess medlemmar visar hur fältet sorteras:
- `GetSortType()` returnerar sorteringsriktningen: `0` för `SortOrder_Ascending`, `1` för `SortOrder_Descending` och `2` för `SortOrder_Natural`, som behåller objekten i källordning. Ett nytt fält returnerar `2`.
- `IsSortByLabels()` returnerar `true` när objekten sorteras efter sina etiketter.
- `GetSortBy()` returnerar det nollbaserade indexet för det datafält vars värden rangordnar objekten, eller `-1` när fältet sorteras efter etiketter.
- `GetCell()` returnerar namnet på den cell som identifierar den valda värdekolumnen eller värderaden. I den här bindningsversionen returnerar metoden en felaktig sträng efter en sortering baserad på cellnamn, vilket är anledningen till att exemplet nedan inte skriver ut värdet.
- `GetLineTypeSortedBy()` returnerar `2` (`GrandTotal`) när objekten rangordnas efter totalsummor och `0` (`Regular`) när de rangordnas efter en vald rad eller kolumn. En etikettsortering returnerar också `2`, så det är `IsSortByLabels()` som skiljer lägena åt.
- `IsSimpleSort()` returnerar `true` för ett nytt fält och förblir `true` efter att `SortBy`-metoderna har tillämpats.
Konfigurationen lagras i pivottabellen och bevaras när arbetsboken sparas och läses in igen.

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expandera och komprimera objekt i pivotfält](/cells/sv/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}