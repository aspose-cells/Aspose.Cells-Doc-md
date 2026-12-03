---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 在 Aspose.Cells for .NET 中使用相对移动、绝对位置、项交换和父节点移动来手动排序 PivotTable 字段项。
keywords: Aspose.Cells, .NET, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /zh/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将 PivotTable 字段的项拖动到任意位置。生成的自定义顺序可能既不同于源数据的顺序，也不同于字母顺序。
Aspose.Cells for .NET 26.11 提供了若干用于建立手动项顺序的当前 API：
- `PivotItem.Move(int offset)` 通过相对位置数将项向上或向下移动。
- `PivotItem.Position` 获取或设置项在其字段内的零基位置。
- `PivotItemCollection.SwapItem(int index1, int index2)` 交换两个项在当前的位置。
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` 在行或列区域中有多个字段嵌套时，将项在其父节点内移动。
字段项可通过字段的 `PivotItems` 集合访问。例如，`productField.PivotItems["cherry"]` 返回 `product` 字段的 `cherry` 项。
手动顺序在字段未自动排序时有效。更改项顺序会更新 PivotTable 的项集合。调用 `PivotTable.CalculateData()` 后，呈现的 PivotTable 行会显示新的顺序。

{{% alert color="primary" %}}
以下成员已弃用，新代码中不得使用：
- `PivotItem.PositionInSameParentNode` 已弃用。请使用 `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` 在父节点内移动项。
- `PivotItem.Move(int offset, bool isSameParent)` 已弃用。请使用当前的单参数 `PivotItem.Move(int)` 进行其他移动，使用 `PivotTable.MoveItem(...)` 在父节点内移动。
- `PivotItem.Index` 已弃用。请使用 `PivotItem.Position`。
- `PivotItemCollection.ChangeitemsOrder` 已弃用。请使用 `PivotItemCollection.SwapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段以业务顺序（例如 **高、中、低**）呈现最佳，该顺序既不是字母顺序，也不是源数据顺序。
- 报告必须遵循固定的公司顺序，例如销售地区或财政年度顺序的月份。
- 仅有一个项位置错误，例如一个新项应位于顶部或底部，移动该项比对整个字段进行排序更高效。
- 两个字段嵌套在行区域中，内部字段的项需要在外部组之一内采用不同的顺序。

## **通过相对偏移移动项**
`PivotItem.Move(int offset)` 会相对于当前所在位置改变项的位置：
- 负偏移量将项向上移动。
- 正偏移量将项向下移动。
- `0` 的偏移量保持项在当前位置不变。
- 如果偏移量会将项移动超出第一或最后位置，项将在该边界停止，而不会抛出异常。
所有示例均使用以下源数据。每个示例都是一个独立的完整程序，使用 `System`、`Aspose.Cells` 和 `Aspose.Cells.Pivot` 命名空间，重新创建源数据，生成自己的工作簿和 PivotTable，且不依赖其他示例。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
使用以下步骤通过相对偏移移动项：
1. 创建工作簿并使用通用示例数据填充单元格 `A1:C6`。
2. 通过将 `worksheet.PivotTables.Add("=A1:C6", 1, 4)` 的返回结果赋给 `PivotTable` 变量，直接创建 PivotTable。
3. 使用 `AddFieldToArea` 将 `product` 添加到行区域、`amount` 添加到数据区域，然后调用 `PivotTable.CalculateData()`。
4. 通过 `pivotTable.RowFields[0]` 获取 `product` 字段。
5. 使用 `productField.PivotItems["cherry"].Move(-4)` 将 `cherry` 移动到顶部。
6. 使用 `productField.PivotItems["banana"].Move(2)` 将 `banana` 向下移动两个位置。
7. 再次调用 `PivotTable.CalculateData()` 并从 PivotTable 区域读取呈现的行标签。
8. 打印呈现的标签以及 `productField.PivotItems["banana"].Position`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现的项顺序为 `cherry apple carrot potato banana`。`banana` 的零基位置为 `4`。

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **设置项的绝对位置**
`PivotItem.Position` 是一个零基的可读写整数属性，表示项在其字段中所有项中的位置。为其赋值会将项移动到指定位置，旧位置与新位置之间的项会移动一个位置。
小于 `0` 的值视为第一位置。超过最后有效位置的值视为最后位置。
`PivotField.Items` 按当前顺序列出项标题。`PivotField.OriginalItems` 保留源数据顺序，以便比较当前顺序与原始顺序。
使用以下步骤设置绝对项位置：
1. 创建工作簿，填充通用示例数据，并创建 PivotTable。
2. 使用 `AddFieldToArea` 将 `product` 添加到行区域、`amount` 添加到数据区域，然后计算 PivotTable。
3. 获取 `product` 字段及其 `cherry` 项。
4. 读取并打印 `cherry` 的初始位置，值为 `4`。
5. 将 `cherry.Position = 0`。
6. 将 `productField.PivotItems["apple"].Position = 4`。
7. 调用 `PivotTable.CalculateData()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 `cherry` 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序仍为 `apple banana carrot potato cherry`，且 `cherry` 的最终位置为 `0`。

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **交换两个项**
`PivotItemCollection.SwapItem(int index1, int index2)` 在一次调用中交换两个项。它是 `SwapItem` 的唯一重载。
两个参数均为字段当前顺序中的零基位置。它们不指向原始源数据中的索引。索引超出集合范围会导致 `ArgumentOutOfRangeException`。提供相同的索引两次则保持顺序不变。
使用以下步骤交换 PivotTable 项：
1. 创建工作簿，填充通用示例数据，并使用 `product` 在行区域、`amount` 在数据区域创建 PivotTable。
2. 计算 PivotTable 并将 `productField.PivotItems` 获取为 `PivotItemCollection`。
3. 交换位置 `0` 与 `4`。
4. 交换位置 `1` 与 `3`。
5. 调用 `PivotTable.CalculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现的顺序为 `cherry potato carrot banana apple`。

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **在父节点内部移动项**
当在行或列区域中嵌套多个字段时，内部字段的每个项都属于其上方显示的父项。`PivotItem.Move` 和 `PivotItem.Position` 在计算位置时会跨越字段的所有项，而不考虑父节点。因此，相对偏移量 `1` 可能会跳过属于另一个节点的项。
使用 `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` 在父节点内部对项进行排序：
- `region` 标识字段区域，可为 `PivotFieldType.Row` 或 `PivotFieldType.Column`。
- `nodes` 是从外层项到待移动项的标题路径。
- 如 `fruit`, `cherry` 的路径标识 `fruit` 节点下的 `cherry` 项。
- 仅包含一个标题的路径指向外层字段的项。
- 当 `absolute` 为 `true` 时，`offset` 为节点内部的目标位置：`0` 为第一位置，负值表示最后一个位置，超出最后同级项的值则停在最后位置。
- 当 `absolute` 为 `false` 时，`offset` 为相对位置数。负值将项向上移动。
- 该项永不离开其父节点。
- 超出首个或最后同级项的偏移或目标位置会在该边界停止。
- 如果路径未能标识指定字段的项，顺序保持不变。
`PivotTable.MoveItem` 是此方法的唯一重载。
使用以下步骤在嵌套的行字段节点内部重新排序项：
1. 创建工作簿并在 `A1:C6` 中填充通用示例数据。
2. 使用 `worksheet.PivotTables.Add("=A1:C6", 1, 4)` 创建 PivotTable。
3. 使用 `AddFieldToArea` 将 `category` 然后 `product` 添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `PivotTable.CalculateData()`。
5. 使用 `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)` 将 `cherry` 移动到 `fruit` 节点内部的第一位置。
6. 使用 `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)` 将 `potato` 在 `vegetable` 节点内部上移一个位置。
7. 使用 `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)` 将外层 `vegetable` 节点自身移动到顶部。
8. 调用 `PivotTable.CalculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `new Workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载的 PivotTable，调用 `CalculateData()`，再次读取标签并打印，以演示手动顺序在保存和重新加载后仍然保留。
重新加载前后呈现的标签顺序为 `vegetable potato carrot fruit cherry apple banana`。

```csharp
using System;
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
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
在字段未进行自动排序时，手动顺序生效。调用 `PivotField.SortBy(SortOrder.Ascending)` 或 `PivotField.SortBy(SortOrder.Descending)` 会覆盖手动顺序。调用 `PivotField.SortBy(SortOrder.Natural)` 则恢复手动顺序。
列字段使用与行字段相同的 `PivotTable.MoveItem` 调用。例如，`pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` 将 `Q2` 移动到其前一项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/net/auto-sort-pivot-field/)
- [在数据透视表中对数据透视字段分组](/cells/zh/net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/net/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}