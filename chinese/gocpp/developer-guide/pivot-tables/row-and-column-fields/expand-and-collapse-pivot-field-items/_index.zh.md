---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for Go via C++ 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视表字段的明细，以及控制展开/折叠钻取按钮的显示。
keywords: Aspose.Cells, Aspose.Cells for Go via C++, 数据透视表, 展开, 折叠, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, Excel 数据透视表
type: docs
weight: 100
url: /zh/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
行区域中包含多个字段的数据透视表会显示大纲结构。在包含外层 `category` 字段和内层 `product` 字段的大纲结构中，每个 `category` 项下方都包含相应的 `product` 项。
Aspose.Cells 提供三个独立的控件用于管理此大纲结构：
- `PivotItem.IsDetailHidden` 控制单个数据透视表项的展开或折叠状态。
- `PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 控制字段中所有项的明细显示状态。
- `PivotTable.ShowDrill` 控制行标签区域中是否显示展开和折叠 `+` 与 `-` 按钮。
数据透视表项的状态与按钮的可见性彼此独立。将 `ShowDrill` 设置为 `false` 会隐藏展开/折叠按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 行区域中包含两个或更多字段（例如 `category` 和 `product`）的数据透视表，会在每个外层 `category` 项下方显示对应的内层 `product` 项。
- 大型大纲结构可能难以浏览。折叠选定项可生成以汇总信息为主的报表，同时仍允许用户在需要时展开相关项。
- Aspose.Cells 支持通过 `PivotItem.IsDetailHidden` 进行项级控制、通过 `PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 进行字段级控制，以及通过 `PivotTable.ShowDrill` 控制展开/折叠按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.IsDetailHidden` 是可设置的 `bool` 属性。将其设置为 `true` 可折叠该项，并隐藏内层行字段所提供的行；将其设置为 `false` 可展开该项，并再次显示这些行。
示例大纲结构将 `category` 作为外层行字段，将 `product` 作为内层行字段。通过 `PivotItemCollection` 获取 `fruit` 项，例如 `field.PivotItems["fruit"]`。
使用以下步骤控制单个项：
1. 使用 `sheet.PivotTables.Add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 从数据透视表的行字段集合中获取 `category` 对应的 `PivotField`。
4. 将 `field.PivotItems["fruit"].IsDetailHidden` 设置为 `true`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.CalculateData()` 刷新数据透视表的显示布局。
6. 再次读取 `field.PivotItems["fruit"].IsDetailHidden`，并确认其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
稍后要再次展开同一项时，将其 `IsDetailHidden` 属性设置为 `false`，并再次调用 `pivotTable.CalculateData()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（`50`）、`banana`（`30`）和 `cherry`（`25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（`20`）和 `potato`（`40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开状态并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 仍为 `165`。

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

## **展开或折叠整个数据透视表字段**
`PivotField.HideAllDetails()` 会折叠所选字段中的所有项，而 `PivotField.ShowAllDetails()` 会展开该字段中先前已折叠的所有项。这两个方法均不接受参数。
将该操作应用于外层 `category` 字段，使每个类别项下方的内层 `product` 明细也受到影响。每次操作后调用 `pivotTable.CalculateData()`，以刷新显示布局。
使用以下步骤控制整个字段：
1. 创建与前述相同的示例数据透视表，在行区域中先添加 `category`，再添加 `product`，并在数据区域中添加 `amount`。
2. 从行字段集合中获取 `category` 对应的 `PivotField`。
3. 调用 `categoryField.HideAllDetails()`，不传入任何参数。
4. 调用 `pivotTable.CalculateData()`。
5. 确认仅保留 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用 `categoryField.ShowAllDetails()`，不传入任何参数。
7. 再次调用 `pivotTable.CalculateData()`。
8. 确认完整的大纲结构已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲结构包含 `fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）和 `Grand Total`（`165`）。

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

## **显示或隐藏展开/折叠按钮**
`PivotTable.ShowDrill` 是一个普通 `bool` 属性，默认值为 `true`。它对应 Excel“数据透视表选项”中的 **显示展开/折叠按钮** 选项。
将 `ShowDrill` 设置为 `false`，可隐藏行标签旁的 `+` 和 `-` 展开/折叠按钮。该属性以 `showDrill` 属性的形式存储在数据透视表定义中，保存并重新加载工作簿后仍然保留。
`ShowDrill` 仅控制按钮的可见性，不会更改处于展开或折叠状态的数据透视表项。请勿将其与 `EnableDrilldown` 混淆，后者控制双击时钻取到源行，而不是大纲结构中的展开控件。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建与前述相同的示例数据透视表，在行区域中先添加 `category`，再添加 `product`，并在数据区域中添加 `amount`。
2. 确认新数据透视表的 `ShowDrill` 值为 `true`。
3. 将 `pivotTable.ShowDrill` 设置为 `false`，且不更改 `EnableDrilldown`。
4. 调用 `pivotTable.CalculateData()` 刷新数据透视表布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开已保存的工作簿，检查第一个工作表中的第一个数据透视表，并确认 `ShowDrill` 仍为 `false`。
行标签旁不再显示 `+` 和 `-` 按钮。数据透视表项保持现有的展开状态。由于示例未显式折叠任何项，因此默认展开的大纲结构会保持展开。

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

## **相关文章**
- [在数据透视表中对数据透视字段进行分组](/cells/zh/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}