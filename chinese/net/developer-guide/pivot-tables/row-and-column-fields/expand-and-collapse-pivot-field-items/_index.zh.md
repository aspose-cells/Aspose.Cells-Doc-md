---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for .NET 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视表字段的明细，以及控制展开/折叠钻取按钮的显示。
keywords: Aspose.Cells, .NET, 数据透视表, 展开, 折叠, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, Excel 数据透视表
type: docs
weight: 100
url: /zh/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
行区域中包含多个字段的数据透视表会显示大纲结构。在包含外层 `category` 字段和内层 `product` 字段的大纲结构中，每个类别项下方都包含相应的产品项。
Aspose.Cells 提供三个相互独立的控件，用于管理此大纲结构：
- `PivotItem.IsDetailHidden` 控制单个数据透视表项的展开或折叠状态。
- `PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 控制字段中所有项的明细。
- `PivotTable.ShowDrill` 控制行标签区域中是否显示用于展开和折叠的 `+` 和 `-` 按钮。
项状态与按钮可见性彼此独立。将 `ShowDrill` 设置为 `false` 会隐藏钻取按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 包含两个或多个行区域字段（例如 `category` 和 `product`）的数据透视表，会在每个外层类别项下方显示其内层产品项。
- 大型大纲结构可能不便于浏览。折叠选定的项可生成以汇总信息为主的报表，同时允许用户按需展开相关项。
- Aspose.Cells 支持通过 `PivotItem.IsDetailHidden` 进行项级控制、通过 `PivotField.ShowAllDetails()` 和 `PivotField.HideAllDetails()` 进行字段级控制，以及通过 `PivotTable.ShowDrill` 控制钻取按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.IsDetailHidden` 是一个可赋值的布尔属性。将它设置为 `true` 可折叠项，并隐藏内层行字段生成的行；将其设置为 `false` 可展开项并再次显示这些行。
示例大纲将 `category` 用作外层行字段，将 `product` 用作内层行字段。通过 `PivotItemCollection` 的字符串索引器获取 `fruit` 项，例如 `field.PivotItems["fruit"]`。
可使用以下步骤控制单个项：
1. 使用 `sheet.PivotTables.Add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable` 实例。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 从数据透视表的行字段集合中获取 `category` 对应的 `PivotField`。
4. 将 `field.PivotItems["fruit"].IsDetailHidden` 设置为 `true`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.CalculateData()` 刷新数据透视表的显示布局。
6. 再次读取 `field.PivotItems["fruit"].IsDetailHidden`，并验证其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
稍后要展开同一项，请将其 `IsDetailHidden` 属性设置为 `false`，并再次调用 `pivotTable.CalculateData()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（值为 `50`）、`banana`（值为 `30`）和 `cherry`（值为 `25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（值为 `20`）和 `potato`（值为 `40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子级行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 仍保持展开状态并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 仍为 `165`。

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **展开或折叠整个数据透视表字段**
`PivotField.HideAllDetails()` 会折叠所选字段中的所有项，而 `PivotField.ShowAllDetails()` 会展开该字段中先前已折叠的所有项。这两个方法均不接收参数。
将此操作应用于外层 `category` 字段，以控制每个类别下方的内层 `product` 明细。每次操作后，调用 `pivotTable.CalculateData()` 刷新显示布局。
可使用以下步骤控制整个字段：
1. 创建相同的示例数据透视表，按此顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 从行字段集合中获取 `category` 对应的 `PivotField`。
3. 调用 `categoryField.HideAllDetails()`，不传入参数。
4. 调用 `pivotTable.CalculateData()`。
5. 确认仅剩 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用 `categoryField.ShowAllDetails()`，不传入参数。
7. 再次调用 `pivotTable.CalculateData()`。
8. 确认完整的大纲结构已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲结构包含 `fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）和 `Grand Total`（`165`）。

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **显示或隐藏展开/折叠按钮**
`PivotTable.ShowDrill` 是一个标准布尔属性，默认值为 `true`。在 Excel 的数据透视表选项中，它对应 **显示展开/折叠按钮** 选项。
将 `ShowDrill` 设置为 `false` 可隐藏行标签旁的 `+` 和 `-` 钻取按钮。此设置存储在数据透视表定义中，对应 `showDrill` 属性；保存并重新加载工作簿后，该值仍会保留。
`ShowDrill` 仅控制按钮的可见性，不会改变哪些数据透视表项处于展开或折叠状态。请勿将其与 `EnableDrilldown` 混淆；后者控制双击钻取到源行的行为，而非大纲展开控件的显示。
可使用以下步骤隐藏按钮并验证设置是否持久生效：
1. 创建相同的示例数据透视表，按此顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 确认新数据透视表的 `ShowDrill` 值为 `true`。
3. 将 `pivotTable.ShowDrill` 设置为 `false`，同时不更改 `EnableDrilldown`。
4. 调用 `pivotTable.CalculateData()` 刷新数据透视表布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开已保存的工作簿，检查该工作簿第一个工作表上的第一个数据透视表，并确认 `ShowDrill` 仍为 `false`。
将 `ShowDrill` 设置为 `false` 后，行标签旁不再显示 `+` 和 `-` 按钮。数据透视表项保留其现有展开状态。由于示例未显式折叠任何项，因此大纲仍按默认状态保持展开。

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/net/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/net/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}