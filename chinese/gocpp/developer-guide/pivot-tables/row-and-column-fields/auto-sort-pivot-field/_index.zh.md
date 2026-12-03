---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何按标签、数据字段的总计或选定行或列中的值自动排序 Excel 数据透视表中的数据透视字段，以及如何使用 Aspose.Cells for Go via C++ 读取自动排序设置。
keywords: Aspose.Cells, Aspose.Cells for Go via C++, 数据透视表, 自动排序, PivotField, SortBy, SortOrder, SortSetting, 总计, C++, Excel 数据透视表
type: docs
weight: 110
url: /zh/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段中的项按源顺序排列。Aspose.Cells 可通过 `PivotField.SortBy` 方法自动对数据透视字段中的项进行排序；这些方法对应于 Excel 数据透视表的 **AutoSort** 选项：
- `PivotField.SortBy(SortOrder)` 按各项的标题排序，即标签排序。
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` 按数据字段的值对各项进行排序。Go 绑定无法向 `cellName` 传入 `null`，也会拒绝空字符串。因此，请传入值列或值行中单元格的名称，以便按选定列或行对各项进行排名；下方总计示例使用 `F6`（数据列的总计单元格）进行排名，由此生成总计顺序。
- `PivotField.GetSortSetting()` 读取已应用的自动排序配置，并将其作为 `PivotFieldSortSetting` 对象返回。
`fieldSortedBy` 参数是数据字段的从零开始索引，该字段的值用于对各项进行排名：`0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 提供 `SortOrder_Ascending`、`SortOrder_Descending` 和 `SortOrder_Natural`，其中 `SortOrder_Natural` 使各项保持源顺序。
应用排序后，调用 `PivotTable.CalculateData()`，使数据透视表的显示区域反映新的项顺序。字段自身的 `GetPivotItems()` 集合仍保持源顺序；只有实际显示的行和列会重新排序，因此下方示例读取数据透视表区域中实际显示的单元格。

{{% alert color="primary" %}}
Go 绑定未封装以下已弃用的经典自动排序成员：`IsAutoSort`、`IsAscendSort`、`AutoSortField`、`NonAutoSortDefault`，以及接受 `PivotLineType` 的 `SortBy` 重载。请改用 `SortBy_SortOrder`、`SortBy_SortOrder_Int_String` 和 `GetSortSetting()`。
{{% /alert %}}

## **可能的使用场景**
- 如果数据透视表按源顺序列出各区域，内容将难以浏览。按标签以字母顺序排列行字段，可以得到稳定、可预测的顺序。
- 当销售报告中表现最佳的项排在最前面时，报告最易于阅读。按数据字段的总计值以降序排列行字段，可将最高总计值移至顶部。
- 当数据透视表将字段放在列区域时，通常只需关注某一行的排名，例如单个季度或单个区域的数值。按选定行或列排序会依据该特定行或列的值对各项进行排名，而不是依据总计值。
- 重新打开已保存工作簿的工作流可以通过 `PivotField.GetSortSetting()` 验证现有的自动排序配置，无需重新应用排序。

## **按标签排序**
`PivotField.SortBy(SortOrder)` 按各项的标题对数据透视字段中的项进行排序。应用于行字段后，调用 `PivotTable.CalculateData()`，行标签将按字母升序显示。
示例数据包含三个区域，其源顺序不是按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.CalculateData()`，以生成数据透视表主体。
4. 在行字段上调用 `regionField.SortBy_SortOrder(SortOrder_Ascending)`。
5. 再次调用 `pivotTable.CalculateData()`，并读取显示的行标签。
6. 将工作簿保存为 `outputAutoSortByLabel.xlsx`。
显示的行顺序由源顺序 `West`、`East`、`North` 变为 `East`、`North`、`West`。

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
如果字段已应用基于值的自动排序配置，单参数 `SortBy_SortOrder` 调用只会更改该配置的方向，而不会将字段切换回标签排序。请检查 `PivotField.GetSortSetting().IsSortByLabels()`，以确认当前使用的模式。
{{% /alert %}}

{{% alert color="warning" %}}
**Go 绑定说明（v26.10）**：通过 `SortBy_SortOrder` 或 `SortBy_SortOrder_Int_String` 应用自动排序后（包括上述标签排序以及下方使用 `F6`/`G7`/`H4` 的示例），已排序字段的第一个显示项的标题偶尔会被读取为格式错误的字符串，而不是其标签（约半数运行中可观察到此情况，且格式错误的值可能会保留在已保存的工作簿中）。排序生成的项顺序是正确的，自动排序设置也不受影响；仅该显示字符串会损坏。因此，本页示例通过文字说明预期顺序，而不保证程序会打印固定结果。如果显示的标题看起来已损坏，请重新运行示例并重新打开已保存的工作簿。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` 根据数据字段的值（而非标题）对数据透视字段中的项进行排名。Go 绑定无法向 `cellName` 传入 `null`，并且会拒绝空字符串并返回 `Invalid cell name` 错误。因此，总计排名需通过 `F6`（数据列的总计单元格）完成：按唯一值列中的数值对各区域进行排名，所得顺序恰好就是总计顺序。
示例数据得到的各区域总计为：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计值降序排序会将 `North` 移至顶部。
使用以下步骤按总计值对行字段进行排序：
1. 创建与前述相同的示例数据透视表，将 `region` 放在行区域，并将 `sales` 作为唯一的数据字段。
2. 调用一次 `pivotTable.CalculateData()`，以生成数据透视表主体。
3. 调用 `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")`，按 `sales` 列的总计值对各区域进行排名。
4. 再次调用 `pivotTable.CalculateData()`，并读取显示的行标签。
5. 将工作簿保存为 `outputAutoSortByGrandTotal.xlsx`。
显示的行顺序由源顺序 `West`、`East`、`North` 变为 `North`、`East`、`West`。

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

## **按选定的行或列排序**
当 `cellName` 指向选定列或行中的某个单元格时，同一个三参数重载会按该列或行的值对各项进行排名。对于行字段，值列中的任意单元格都适用，无论是数据区单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会将该单元格解析为所属列；对于列字段的值行也是如此。示例使用总计单元格。如果使用值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格），绑定将返回越界错误。
本例将 `quarter` 放在列区域。生成的数据透视表从单元格 `E2` 开始，因此季度标题位于第 `3` 行，区域行位于第 `4` 至 `6` 行，总计行为第 `7` 行。`G` 列包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定列对行字段进行排序：
1. 创建示例数据透视表，将 `region` 放在行区域，将 `quarter` 放在列区域，并将 `sales` 放在数据区域。
2. 调用一次 `pivotTable.CalculateData()`，以生成数据透视表主体。
3. 调用 `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")`，按 `Q2` 列的值对各区域进行排名。
4. 再次调用 `pivotTable.CalculateData()`，并读取显示的行标签。
5. 将工作簿保存为 `outputAutoSortBySelectedColumn.xlsx`。
各区域的 `Q2` 值分别为：`East` 为 `60`，`North` 为 `50`，`West` 为 `20`，因此降序排序会产生 `East`、`North`、`West`（有关显示标题的问题，请参阅上文的 Go 绑定说明）。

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

列字段的排序方式相同，但选定单元格用于标识行。总计列为 `H` 列，`West` 行为第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中的 `Q1` 为 `40`，`Q2` 为 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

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

## **获取自动排序设置**
`PivotField.GetSortSetting()` 返回一个 `PivotFieldSortSetting` 对象，其中包含当前应用于该字段的自动排序配置。其成员用于说明字段的排序方式：
- `GetSortType()` 返回排序方向：`0` 表示 `SortOrder_Ascending`，`1` 表示 `SortOrder_Descending`，`2` 表示 `SortOrder_Natural`，后者使各项保持源顺序。新字段返回 `2`。
- 当各项按标题排序时，`IsSortByLabels()` 返回 `true`。
- `GetSortBy()` 返回用于对各项进行排名的数据字段索引（从零开始）；如果字段按标签排序，则返回 `-1`。
- `GetCell()` 返回用于标识所选值列或值行的单元格名称。在此绑定版本中，按单元格名称排序后，它会返回格式错误的字符串，因此下面的示例不会打印该值。
- 当各项按总计值排名时，`GetLineTypeSortedBy()` 返回 `2`（`GrandTotal`）；按选定行或列排名时返回 `0`（`Regular`）。标签排序也会返回 `2`，因此应使用 `IsSortByLabels()` 区分这些模式。
- `IsSimpleSort()` 对新字段返回 `true`，应用 `SortBy` 方法后仍保持为 `true`。
该配置随数据透视表一并存储，并在保存和重新加载工作簿后保留。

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

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}