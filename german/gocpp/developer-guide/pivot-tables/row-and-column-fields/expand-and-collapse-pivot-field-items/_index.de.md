---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie mit Aspose.Cells for Go via C++ Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details für ein gesamtes Pivot-Feld verwalten und die Schaltflächen zum Erweitern und Reduzieren steuern.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, PivotTable, erweitern, reduzieren, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, Excel-PivotTable
type: docs
weight: 100
url: /de/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld werden unter jedem Kategorieelement die entsprechenden Produktelemente angezeigt.
Aspose.Cells bietet drei separate Steuerungsmöglichkeiten für die Verwaltung dieser Gliederung:
- `PivotItem.IsDetailHidden` steuert den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` steuern den erweiterten oder reduzierten Zustand aller Elemente eines Feldes.
- `PivotTable.ShowDrill` legt fest, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Zeilenbeschriftungsbereich angezeigt werden.
Der Zustand der Elemente und die Sichtbarkeit der Schaltflächen sind unabhängig voneinander. Wenn `ShowDrill` auf `false` gesetzt wird, werden die Schaltflächen zum Erweitern und Reduzieren ausgeblendet, ohne dass Pivot-Elemente erweitert oder reduziert werden.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` sind Methoden ohne Parameter und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable mit mindestens zwei Feldern im Zeilenbereich, etwa `category` und `product`, zeigt unter jedem äußeren Kategorieelement dessen innere Produktelemente an.
- Große Gliederungen können schwer zu überblicken sein. Durch das Reduzieren ausgewählter Elemente entsteht ein zusammenfassungsorientierter Bericht, in dem Benutzer die relevanten Elemente bei Bedarf erweitern können.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.IsDetailHidden`, die Steuerung auf Feldebene durch `PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` sowie die Sichtbarkeit der Schaltflächen zum Erweitern und Reduzieren durch `PivotTable.ShowDrill`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.IsDetailHidden` ist eine `bool`-Eigenschaft, die gesetzt werden kann. Setzen Sie sie auf `true`, um ein Element zu reduzieren und die Zeilen auszublenden, die durch das innere Zeilenfeld hinzugefügt wurden. Setzen Sie sie auf `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Die Beispieldgliederung verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das Element `fruit` über die `PivotItemCollection` ab, beispielsweise mit `field.PivotItems["fruit"]`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.PivotTables.Add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder der PivotTable ab.
4. Setzen Sie `field.PivotItems["fruit"].IsDetailHidden` auf `true`, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.CalculateData()` auf, um das Layout der PivotTable zu aktualisieren.
6. Lesen Sie `field.PivotItems["fruit"].IsDetailHidden` erneut aus und überprüfen Sie, dass der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Um dasselbe Element später zu erweitern, setzen Sie seine Eigenschaft `IsDetailHidden` auf `false` und rufen Sie `pivotTable.CalculateData()` erneut auf.
Die erwartete Gliederung vor dem Reduzieren von `fruit` lautet:
- `fruit` hat eine Zwischensumme von `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat eine Zwischensumme von `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nach dem Reduzieren von ausschließlich `fruit`:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`; `carrot` wird mit `20` und `potato` mit `40` angezeigt.
- `Grand Total` bleibt bei `165`.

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

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.HideAllDetails()` reduziert alle Elemente im ausgewählten Feld, während `PivotField.ShowAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie den Vorgang auf das äußere `category`-Feld an, damit die Details des inneren `product`-Felds unterhalb jeder Kategorie ausgeblendet beziehungsweise wieder angezeigt werden. Rufen Sie nach jedem Vorgang `pivotTable.CalculateData()` auf, um das Layout der PivotTable zu aktualisieren.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder ab.
3. Rufen Sie `categoryField.HideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.CalculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` angezeigt werden.
6. Rufen Sie `categoryField.ShowAllDetails()` ohne Argumente auf.
7. Rufen Sie `pivotTable.CalculateData()` erneut auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt wurde.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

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

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.ShowDrill` ist eine direkt les- und setzbare `bool`-Eigenschaft mit dem Standardwert `true`. Sie entspricht der Option **Schaltflächen zum Erweitern und Reduzieren anzeigen** in den PivotTable-Optionen.
Setzen Sie `ShowDrill` auf `false`, um die Schaltflächen zum Erweitern und Reduzieren (`+` und `-`) neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
`ShowDrill` steuert ausschließlich die Sichtbarkeit der Schaltflächen. Es ändert nicht, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie es nicht mit `EnableDrilldown`, das den Drilldown per Doppelklick zu den Quellzeilen steuert und nicht die Anzeige der Schaltflächen zum Erweitern und Reduzieren der Gliederung.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und die Persistenz der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Prüfen Sie, dass `ShowDrill` für die neue PivotTable `true` ist.
3. Setzen Sie `pivotTable.ShowDrill` auf `false`, ohne `EnableDrilldown` zu ändern.
4. Rufen Sie `pivotTable.CalculateData()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, prüfen Sie die erste PivotTable im ersten Arbeitsblatt und vergewissern Sie sich, dass `ShowDrill` weiterhin `false` ist.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren vorhandenen Erweiterungszustand. Da im Beispiel keine Elemente ausdrücklich reduziert werden, bleibt die standardmäßig vollständig erweiterte Gliederung erweitert.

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

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}