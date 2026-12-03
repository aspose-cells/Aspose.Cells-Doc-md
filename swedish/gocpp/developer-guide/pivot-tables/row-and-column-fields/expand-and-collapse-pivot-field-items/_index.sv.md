---
title: Expandera och komprimera objekt i pivotfält
linktitle: Expandera och komprimera
description: Lär dig hur du expanderar eller komprimerar objekt i pivotfält i en Excel-pivottabell, hanterar detaljer för ett helt pivotfält och styr drillknapparna för expandering och komprimering med Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, pivottabell, expandera, komprimera, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, Excel-pivottabell
type: docs
weight: 100
url: /sv/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduktion**
En pivottabell med flera fält i radområdet visar en hierarkisk struktur. I en hierarkisk struktur som innehåller ett yttre `category`-fält och ett inre `product`-fält innehåller varje kategoriobjekt de tillhörande produktobjekten under sig.
Aspose.Cells tillhandahåller tre separata kontroller för att hantera den hierarkiska strukturen:
- `PivotItem.IsDetailHidden` styr om ett enskilt pivotobjekt är expanderat eller komprimerat.
- `PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` styr om detaljerna för varje objekt i ett fält visas eller doldas.
- `PivotTable.ShowDrill` styr om knapparna `+` och `-` för expandering och komprimering visas i området med radetiketter.
Objektens tillstånd och knapparnas synlighet är separata frågor. Om `ShowDrill` anges till `false` döljs drillknapparna, men inga pivotobjekt expanderas eller komprimeras.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` är metoder utan parametrar och måste anropas på den avsedda `PivotField`-instansen.
{{% /alert %}}

## **Möjliga användningsscenarier**
- En pivottabell som innehåller två eller flera fält i radområdet, till exempel `category` och `product`, visar varje yttre kategoriobjekt med sina inre produktobjekt under sig.
- Stora hierarkiska strukturer kan bli svåra att överblicka. Att komprimera valda objekt ger en rapport där sammanfattningen visas först, samtidigt som användarna kan expandera de relevanta objekten vid behov.
- Aspose.Cells stöder styrning på objektnivå via `PivotItem.IsDetailHidden`, styrning på fältnivå via `PivotField.ShowAllDetails()` och `PivotField.HideAllDetails()` samt styrning av drillknapparnas synlighet via `PivotTable.ShowDrill`.

## **Expandera eller komprimera ett enskilt pivotobjekt**
`PivotItem.IsDetailHidden` är en `bool`-egenskap vars värde kan ändras. Ange värdet till `true` för att komprimera ett objekt och dölja de rader som det inre radfältet bidrar med. Ange värdet till `false` för att expandera objektet och visa de raderna igen.
Exempelstrukturen använder `category` som yttre radfält och `product` som inre radfält. Hämta `fruit`-objektet via `PivotItemCollection`, till exempel med `field.PivotItems["fruit"]`.
Använd följande sekvens för att styra ett enskilt objekt:
1. Skapa exempelpivottabellen med `sheet.PivotTables.Add("=A1:C6", 1, 4)` och använd det returnerade `PivotTable`-objektet direkt.
2. Lägg först till `category` i radområdet och därefter `product` i radområdet. Lägg till `amount` i dataområdet.
3. Hämta `PivotField`-objektet för `category` från pivottabellens samling av radfält.
4. Sätt `field.PivotItems["fruit"].IsDetailHidden` till `true` för att endast komprimera `fruit`-objektet.
5. Anropa `pivotTable.CalculateData()` för att uppdatera pivottabellens layout.
6. Läs `field.PivotItems["fruit"].IsDetailHidden` igen och kontrollera att värdet är `true`.
7. Spara arbetsboken som `outputExpandCollapsePivotItem.xlsx`.
För att expandera samma objekt senare anger du dess `IsDetailHidden`-egenskap till `false` och anropar `pivotTable.CalculateData()` igen.
Den förväntade layouten innan `fruit` komprimeras är:
- `fruit` har delsumman `105` och visar `apple` med `50`, `banana` med `30` och `cherry` med `25`.
- `vegetable` har delsumman `60` och visar `carrot` med `20` och `potato` med `40`.
- `Grand Total` är `165`.
Efter att endast `fruit` komprimerats:
- De underliggande raderna för `fruit` är dolda och raden `fruit` visar `105`.
- Kategoriobjektet `vegetable` förblir expanderat och visar `60`, med `carrot` som visar `20` och `potato` som visar `40`.
- `Grand Total` förblir `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **Expandera eller komprimera ett helt pivotfält**
`PivotField.HideAllDetails()` komprimerar alla objekt i det valda fältet, medan `PivotField.ShowAllDetails()` expanderar alla objekt som tidigare komprimerats i det fältet. Båda metoderna tar inga argument.
Använd åtgärden på det yttre `category`-fältet så att detaljerna för det inre `product`-fältet under varje kategori påverkas. Anropa `pivotTable.CalculateData()` efter varje åtgärd för att uppdatera pivottabellens layout.
Använd följande sekvens för att styra ett helt fält:
1. Skapa samma exempelpivottabell med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Hämta `PivotField`-objektet för `category` från samlingen av radfält.
3. Anropa `categoryField.HideAllDetails()` utan argument.
4. Anropa `pivotTable.CalculateData()`.
5. Kontrollera att endast `fruit` med `105`, `vegetable` med `60` och `Grand Total` med `165` visas.
6. Anropa `categoryField.ShowAllDetails()` utan argument.
7. Anropa `pivotTable.CalculateData()` igen.
8. Kontrollera att hela den hierarkiska strukturen har återställts.
9. Spara arbetsboken som `outputExpandCollapsePivotField.xlsx`.
Den återställda hierarkiska strukturen innehåller `fruit` med `105`, `apple` med `50`, `banana` med `30`, `cherry` med `25`, `vegetable` med `60`, `carrot` med `20`, `potato` med `40` och `Grand Total` med `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **Visa eller dölj knapparna för expandering och komprimering**
`PivotTable.ShowDrill` är en `bool`-egenskap med standardvärdet `true`. Den motsvarar Excels alternativ **Visa expandera/komprimera-knappar** i pivottabellens inställningar.
Ange `ShowDrill` till `false` för att dölja drillknapparna `+` och `-` bredvid radetiketterna. Egenskapen lagras i pivottabellens definition som attributet `showDrill` och bibehålls när arbetsboken sparas och läses in igen.
`ShowDrill` styr endast knapparnas synlighet. Den påverkar inte vilka pivotobjekt som är expandade eller komprimerade. Blanda inte ihop den med `EnableDrilldown`, som styr drilldown till källraderna via dubbelklick, inte knapparnas synlighet.
Använd följande sekvens för att dölja knapparna och kontrollera att inställningen sparas:
1. Skapa samma exempelpivottabell med `category` och `product` i radområdet i den ordningen och `amount` i dataområdet.
2. Kontrollera att den nya pivottabellens `ShowDrill`-värde är `true`.
3. Ange `pivotTable.ShowDrill` till `false` utan att ändra `EnableDrilldown`.
4. Anropa `pivotTable.CalculateData()` för att uppdatera pivottabellens layout.
5. Spara arbetsboken som `outputShowDrillButtons.xlsx`.
6. Öppna den sparade arbetsboken igen, kontrollera den första pivottabellen på det första kalkylbladet och verifiera att `ShowDrill` förblir `false`.
Knapparna `+` och `-` visas inte längre bredvid radetiketterna. Pivotobjekten behåller det tillstånd de har. Eftersom exemplet inte komprimerar några objekt uttryckligen förblir den hierarkiska strukturen expanderad enligt standardinställningen.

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
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **Relaterade artiklar**
- [Gruppera pivotfält i pivottabellen](/cells/sv/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Visa eller filtrera topp 10 i pivottabell](/cells/sv/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}