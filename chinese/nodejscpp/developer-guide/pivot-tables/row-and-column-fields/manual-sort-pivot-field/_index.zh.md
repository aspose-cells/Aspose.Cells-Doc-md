---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 在 Aspose.Cells for Node.js via C++ 中手动对数据透视字段项进行排序，使用相对移动、绝对位置、项交换和父节点移动。
keywords: Aspose.Cells, Node.js via C++, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /zh/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动到任意位置。由此产生的自定义顺序可能与源数据顺序以及字母顺序均不同。
Aspose.Cells for Node.js via C++ 26.11 提供了多种用于建立手动项顺序的 API：
- `PivotItem.move(int offset)` 将项向上或向下移动相对的若干位置。
- `PivotItem.position` 获取或设置项在其字段内的零基位置。
- `PivotItemCollection.swapItem(int index1, int index2)` 在当前的顺序中交换两个项。
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` 在行或列区域内嵌套多个字段时，将项在其父节点内移动。
`getPivotItems()` 集合用于访问字段的项。例如，`productField.getPivotItems().get("cherry")` 返回 `product` 字段的 `cherry` 项。
当字段未自动排序时，会保留手动顺序。更改项顺序会更新数据透视表的项集合。调用 `pivotTable.calculateData()` 后，呈现的数据透视表行会显示新的顺序。

{{% alert color="primary" %}}
以下成员已过时，禁止在新代码中使用：
- `PivotItem.positionInSameParentNode` 已过时。请使用 `pivotTable.moveItem(PivotFieldType, string[], bool, int)` 在父节点内移动项。
- `PivotItem.move(int offset, bool isSameParent)` 已过时。请使用当前的一参数 `PivotItem.move(int)` 进行其他移动，使用 `pivotTable.moveItem(...)` 在父节点内移动。
- `PivotItem.index` 已过时。请使用 `PivotItem.position`。
- `PivotItemCollection.changeitemsOrder(int, int)` 已过时。请使用 `PivotItemCollection.swapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段在业务顺序（如 **高、中、低**）下阅读效果最佳，该顺序既不是字母顺序，也不是源数据顺序。
- 报告必须遵循固定的公司顺序，例如销售区域或财年月份顺序。
- 仅有单个项位置错误，例如新项应位于顶部或末尾，移动该项比对整个字段进行排序更高效。
- 行区域中嵌套了两个字段，内部字段的项需要在外部某个分组内有不同的顺序。

## **通过相对偏移移动项**
`PivotItem.move(int offset)` 将项相对于其当前位置进行移动：
- 负数偏移会将项向上移动。
- 正数偏移会将项向下移动。
- `0` 偏移保持项在当前位置不变。
- 如果偏移导致项超出首位或末位，项会停在该边界，而不会抛出异常。
所有示例均使用以下源数据。每个示例都是独立的完整程序，重新创建源数据并生成自己的工作簿和数据透视表，互不依赖。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
使用以下步骤通过相对偏移移动项：
1. 创建工作簿并将公共示例数据填充到单元格 `A1:C6`。
2. 直接通过将 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 的返回结果赋给 `PivotTable` 变量来创建数据透视表。
3. 使用 `addFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后调用 `pivotTable.calculateData()`。
4. 通过 `pivotTable.getRowFields().get(0)` 获取 `product` 字段。
5. 使用 `productField.getPivotItems().get("cherry").move(-4)` 将 `cherry` 移动到顶部。
6. 使用 `productField.getPivotItems().get("banana").move(2)` 将 `banana` 向下移动两个位置。
7. 再次调用 `pivotTable.calculateData()` 并从数据透视表范围读取呈现的行标签。
8. 打印呈现的标签以及 `productField.getPivotItems().get("banana").position`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现后的项顺序为 `cherry apple carrot potato banana`。`banana` 的零基位置为 `4`。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **设置项的绝对位置**
`PivotItem.position` 是一个零基的整数属性，可获取或设置项在其字段所有项中的位置。为该属性赋值会将项移动到指定位置，原位置与新位置之间的项会向下或向上移动一个位置。
`0` 以下的值视为第一位置。超出最后有效位置的值视为最后位置。
`PivotField.getItems()` 按当前顺序列出项标题。`PivotField.getOriginalItems()` 保留源数据顺序，便于比较当前顺序与原始顺序。
使用以下步骤设置项的绝对位置：
1. 创建工作簿，填充公共示例数据，并创建数据透视表。
2. 使用 `addFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后计算数据透视表。
3. 获取 `product` 字段及其 `cherry` 项。
4. 读取并打印 `cherry` 的初始位置，其值为 `4`。
5. 将 `cherry.position` 设为 `0`。
6. 将 `productField.getPivotItems().get("apple").position = 4` 进行赋值。
7. 调用 `pivotTable.calculateData()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 `cherry` 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序保持为 `apple banana carrot potato cherry`，且 `cherry` 的最终位置为 `0`。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **交换两个项**
`PivotItemCollection.swapItem(int index1, int index2)` 在一次调用中交换两个项。它是 `swapItem` 唯一的重载。
两个参数都是字段当前顺序中的零基位置。它们不对应原始源数据中的索引。索引超出集合会触发普通的 `Error`。提供相同的索引两次则保持顺序不变。
使用以下步骤交换数据透视项：
1. 创建工作簿，填充公共示例数据，并在行区域放置 `product`、在数据区域放置 `amount` 创建数据透视表。
2. 计算数据透视表并获取 `productField.getPivotItems()` 作为 `PivotItemCollection`。
3. 使用 `productField.getPivotItems().swapItem(0, 4)` 交换位置 `0` 与 `4`。
4. 使用 `productField.getPivotItems().swapItem(1, 3)` 交换位置 `1` 与 `3`。
5. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现的顺序为 `cherry potato carrot banana apple`。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **在父节点内部移动项**
当行或列区域内嵌套多个字段时，内部字段的每个项都属于其上方显示的父项。`PivotItem.move` 和 `PivotItem.position` 在计数时会跨越字段的所有项，而不考虑父节点。因此，`1` 的相对偏移可能会跳过属于其他节点的项。
使用 `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` 在父节点内对项进行排序：
- `region` 标识字段区域，可为 `AsposeCells.PivotFieldType.Row` 或 `AsposeCells.PivotFieldType.Column`。
- `nodes` 是从外层项到被移动项的标题路径。
- 例如路径 `fruit`, `cherry` 标识 `fruit` 节点下的 `cherry` 项。
- 仅包含一个标题的路径对应外层字段的项。
- 当 `absolute` 为 `true` 时，`offset` 表示节点内的目标位置：`0` 为首位，负值表示最后一位，超出最后同级项的值会停在最后一位。
- 当 `absolute` 为 `false` 时，`offset` 为相对位移数。负值会将项向上移动。
- 该项永不离开其父节点。
- 偏移或目标位置超出首位或末位时会停在该边界。
- 如果路径未能定位指定字段的项，则顺序保持不变。
`pivotTable.moveItem` 是此方法唯一的重载。
使用以下步骤在嵌套的行字段节点内重新排序项：
1. 创建工作簿并在 `A1:C6` 中填充公共示例数据。
2. 使用 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 创建数据透视表。
3. 使用 `addFieldToArea` 将 `category` 然后 `product` 添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `pivotTable.calculateData()`。
5. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)` 将 `cherry` 移动到 `fruit` 节点内的首位。
6. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)` 将 `potato` 在 `vegetable` 节点内上移一位。
7. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)` 将外层 `vegetable` 节点本身移动到顶部。
8. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `new AsposeCells.Workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载的数据透视表，调用 `calculateData()`，再次读取标签并打印，以演示手动顺序在保存和重新加载后仍然保留。
重新加载前后的呈现标签顺序为 `vegetable potato carrot fruit cherry apple banana`。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
当字段未自动排序时，手动顺序会生效。调用 `PivotField.sortBy(SortOrder.Ascending)` 或 `PivotField.sortBy(SortOrder.Descending)` 会覆盖手动顺序。调用 `PivotField.sortBy(SortOrder.Natural)` 则恢复手动顺序。
列字段使用与行字段相同的 `pivotTable.moveItem` 调用。例如，`pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` 将 `Q2` 移动到其前一项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/nodejs-cpp/auto-sort-pivot-field/)
- [在数据透视表中分组数据透视字段](/cells/zh/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/nodejs-cpp/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}