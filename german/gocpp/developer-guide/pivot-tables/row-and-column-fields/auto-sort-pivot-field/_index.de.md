---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable nach Bezeichnungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte automatisch sortieren und wie Sie die Einstellungen für die automatische Sortierung mit Aspose.Cells for Go via C++ zurücklesen.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, PivotTable, automatische Sortierung, PivotField, SortBy, SortOrder, SortSetting, Gesamtsumme, C++, Excel-PivotTable
type: docs
weight: 110
url: /de/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der `PivotField.SortBy`-Methoden automatisch sortieren. Diese entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `PivotField.SortBy(SortOrder)` sortiert die Elemente nach ihren Beschriftungen (Sortierung nach Bezeichnungen).
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Die Go-Bindung kann `cellName` nicht als `null` übergeben und weist auch einen leeren `cellName` zurück. Übergeben Sie daher den Namen einer Zelle innerhalb einer Wertspalte oder Wertzeile, um die Elemente nach der ausgewählten Spalte oder Zeile zu ordnen; das Beispiel für Gesamtsummen unten verwendet `F6`, die Gesamtsummenzelle der Datenspalte, und erzeugt so die Reihenfolge der Gesamtsummen.
- `PivotField.GetSortSetting()` liest die angewendete Konfiguration für die automatische Sortierung als `PivotFieldSortSetting`-Objekt zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte für die Rangfolge der Elemente maßgeblich sind. `0` verweist auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` stellt `SortOrder_Ascending`, `SortOrder_Descending` und `SortOrder_Natural` bereit, wobei `SortOrder_Natural` die Elemente in ihrer Quellreihenfolge belässt.
Nachdem eine Sortierung angewendet wurde, rufen Sie `PivotTable.CalculateData()` auf, damit der dargestellte PivotTable-Bereich die neue Elementreihenfolge widerspiegelt. Die `GetPivotItems()`-Sammlung des Felds selbst behält die Quellreihenfolge bei; nur die dargestellten Zeilen und Spalten werden neu angeordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs aus.

{{% alert color="primary" %}}
Die veralteten klassischen Mitglieder für die automatische Sortierung (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault` und die `SortBy`-Überladung, die einen `PivotLineType` akzeptiert) werden von der Go-Bindung überhaupt nicht unterstützt. Verwenden Sie stattdessen `SortBy_SortOrder`, `SortBy_SortOrder_Int_String` und `GetSortSetting()`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in der Quellreihenfolge auflistet, ist nur schwer erfassbar. Die alphabetische Sortierung des Zeilenfelds nach Bezeichnungen erzeugt eine stabile, vorhersehbare Reihenfolge.
- Ein Vertriebsbericht ist am besten lesbar, wenn die leistungsstärksten Einträge zuerst erscheinen. Die Sortierung eines Zeilenfelds nach den Gesamtsummen eines Datenfelds in absteigender Reihenfolge bringt die höchste Gesamtsumme nach oben.
- Wenn eine PivotTable ein Feld im Spaltenbereich platziert, bezieht sich die relevante Rangfolge häufig nur auf eine einzelne Zeile, etwa auf die Zahlen eines einzelnen Quartals oder einer einzelnen Region. Die Sortierung nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte anstatt nach den Gesamtsummen.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann eine vorhandene Konfiguration für die automatische Sortierung über `PivotField.GetSortSetting()` überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.SortBy(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Wenn dies auf ein Zeilenfeld angewendet wird, werden die Zeilenbezeichnungen nach dem Aufruf von `PivotTable.CalculateData()` in aufsteigender alphabetischer Reihenfolge angezeigt.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Bezeichnungen zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der dargestellte PivotTable-Bereich vorhanden ist.
4. Rufen Sie `regionField.SortBy_SortOrder(SortOrder_Ascending)` für das Zeilenfeld auf.
5. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die dargestellten Zeilen ändern sich von der Quellreihenfolge `West`, `East`, `North` zu `East`, `North`, `West`.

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
Wenn das Feld bereits eine wertbasierte Konfiguration für die automatische Sortierung aufweist, ändert der Aufruf `SortBy_SortOrder` mit einem Argument lediglich die Richtung dieser Konfiguration; er stellt das Feld nicht wieder auf die Sortierung nach Bezeichnungen um. Prüfen Sie `PivotField.GetSortSetting().IsSortByLabels()`, um den aktiven Modus zu bestätigen.
{{% /alert %}}

{{% alert color="warning" %}}
**Hinweis zur Go-Bindung (v26.10)**: Nach Anwendung einer automatischen Sortierung über `SortBy_SortOrder` oder `SortBy_SortOrder_Int_String` – bei der Sortierung nach Bezeichnungen oben und in den Beispielen mit `F6`/`G7`/`H4` unten – wird die Beschriftung des ersten dargestellten Elements des sortierten Felds in etwa der Hälfte der Läufe als fehlerhafte Zeichenfolge anstelle der eigentlichen Bezeichnung ausgegeben (der fehlerhafte Wert kann in der gespeicherten Arbeitsmappe fortbestehen). Die von der Sortierung erzeugte Elementreihenfolge ist korrekt, und die Einstellungen für die automatische Sortierung bleiben unverändert; lediglich diese eine dargestellte Zeichenfolge ist beschädigt. Aus diesem Grund wird die erwartete Reihenfolge auf dieser Seite im Text beschrieben und nicht als garantierte Ausgabe dargestellt. Führen Sie das Beispiel erneut aus und öffnen Sie danach die gespeicherte Arbeitsmappe, wenn eine dargestellte Beschriftung beschädigt erscheint.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` ordnet die Elemente eines Pivot-Felds nach den Werten eines Datenfelds anstatt nach ihren Beschriftungen. Die Go-Bindung kann `cellName` nicht als `null` übergeben und weist auch einen leeren `cellName` mit dem Fehler `Invalid cell name` zurück. Die Sortierung nach Gesamtsummen erfolgt daher über `F6`, die Gesamtsummenzelle der Datenspalte: Die Sortierung der Regionen nach den Werten der einzigen Wertspalte ergibt genau die Reihenfolge der Gesamtsummen.
Aus den Beispieldaten ergeben sich die Gesamtsummen `60` für `West`, `70` für `East` und `80` für `North`. Eine absteigende Sortierung nach Gesamtsummen bringt daher `North` nach oben.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einzigem Datenfeld.
2. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der dargestellte PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` auf, um die Regionen nach den Gesamtsummenwerten der Spalte `sales` zu ordnen.
4. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die dargestellten Zeilen ändern sich von `West`, `East`, `North` zu `North`, `East`, `West`.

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

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten ordnet die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle innerhalb dieser Spalte oder Zeile benennt. Für ein Zeilenfeld funktioniert jede Zelle der Wertspalte – unabhängig davon, ob es sich um eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Spaltenkopfzelle handelt –, da Aspose.Cells die Zelle ihrer Spalte zuordnet; für ein Spaltenfeld gilt Entsprechendes für eine Wertzeile. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertspalten, etwa eine Zeilenbezeichnungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, führt in der Go-Bindung zu einem Fehler wegen eines Index außerhalb des gültigen Bereichs.
Im Beispiel wird `quarter` nun im Spaltenbereich platziert. Der dargestellte PivotTable-Bereich beginnt bei der Zelle `E2`; daher befinden sich die Quartalsköpfe in Zeile `3`, die Regionszeilen belegen die Zeilen `4` bis `6`, und die Gesamtsummenzeile ist Zeile `7`. Spalte `G` enthält die `Q2`-Werte, wodurch `G7` die Gesamtsummenzelle der Spalte `Q2` ist.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der dargestellte PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` zu ordnen.
4. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die Werte für `Q2` betragen `60` für `East`, `50` für `North` und `20` für `West`; eine absteigende Sortierung ergibt daher `East`, `North`, `West` (siehe den Hinweis zur Go-Bindung oben zu angezeigten Beschriftungen).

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

Ein Spaltenfeld wird auf dieselbe Weise sortiert, wobei die ausgewählte Zelle eine Zeile kennzeichnet. Die Gesamtsummenspalte ist Spalte `H`, und die Zeile `West` ist Zeile `4`; daher ist `H4` die Gesamtsummenzelle der Zeile `West`. Die Zeile `West` enthält `Q1` mit `40` und `Q2` mit `20`, sodass eine absteigende Sortierung nach dieser Zeile `Q1` vor `Q2` platziert.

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

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.GetSortSetting()` gibt die aktuell auf das Feld angewendete Konfiguration für die automatische Sortierung als `PivotFieldSortSetting`-Objekt zurück. Die Mitglieder des Objekts geben an, wie das Feld sortiert:
- `GetSortType()` gibt die Sortierrichtung zurück: `0` für `SortOrder_Ascending`, `1` für `SortOrder_Descending` und `2` für `SortOrder_Natural`, wobei `SortOrder_Natural` die Elemente in ihrer Quellreihenfolge belässt. Ein neues Feld gibt `2` zurück.
- `IsSortByLabels()` gibt `true` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `GetSortBy()` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Elemente ordnen, oder `-1`, wenn das Feld nach Bezeichnungen sortiert wird.
- `GetCell()` gibt den Namen der Zelle zurück, die die ausgewählte Wertspalte oder Wertzeile kennzeichnet. In dieser Version der Bindung liefert die Methode nach einer zellnamenbasierten Sortierung eine fehlerhafte Zeichenfolge zurück, weshalb das folgende Beispiel den Wert nicht ausgibt.
- `GetLineTypeSortedBy()` gibt `2` (`GrandTotal`) zurück, wenn die Elemente nach Gesamtsummen geordnet werden, und `0` (`Regular`), wenn sie nach einer ausgewählten Zeile oder Spalte geordnet werden. Eine Sortierung nach Bezeichnungen meldet ebenfalls `2`; daher dient `IsSortByLabels()` zur Unterscheidung der Modi.
- `IsSimpleSort()` gibt für ein neues Feld `true` zurück und bleibt nach der Anwendung der `SortBy`-Methoden `true`.
Die Konfiguration wird in der PivotTable gespeichert und bleibt erhalten, wenn die Arbeitsmappe gespeichert und erneut geladen wird.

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

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Top 10 in PivotTable anzeigen oder filtern](/cells/de/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}