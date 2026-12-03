---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 在 Aspose.Cells for Node.js via Java 中手动排序数据透视字段项，使用相对移动、绝对位置、项交换和父节点移动。
keywords: Aspose.Cells, Node.js via Java, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /zh/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动到任意位置。生成的自定义顺序可能既不同于源数据的顺序，也不同于字母顺序。
Aspose.Cells for Node.js via Java 26.11 提供了多个用于建立手动项顺序的 API：
- `PivotItem.move(int offset)` 按相对位置数上移或下移项。
- `PivotItem.getPosition` 和 `PivotItem.setPosition(int)` 获取和设置项在其字段内的零基位置。
- `PivotItemCollection.swapItem(int index1, int index2)` 交换两个项在当前的位置。
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` 在行或列区域中存在多个嵌套字段时，将项在其父节点内移动。
字段项可通过字段的 `getPivotItems()` 集合访问。例如，`productField.getPivotItems().get("cherry")` 返回 `product` 字段的 `cherry` 项。
在字段未自动排序时，会保留手动顺序。更改项顺序会更新数据透视表的项集合。调用 `pivotTable.calculateData()` 后，呈现的数据透视表行会显示新的顺序。

{{% alert color="primary" %}}
以下成员已过时，不能在新代码中使用：
- `PivotItem.getPositionInSameParentNode` 已过时。请使用 `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` 在其父节点内移动项。
- `PivotItem.move(int offset, boolean isSameParent)` 已过时。请使用当前的一参 `PivotItem.move(int)` 完成其他移动，使用 `pivotTable.moveItem(...)` 在父节点内移动。
- `PivotItem.getIndex` 已过时。请使用 `PivotItem.getPosition`。
- `PivotItemCollection.changeitemsOrder(int, int)` 已过时。请使用 `PivotItemCollection.swapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段在业务顺序（例如 **高、中、低**）下最易阅读，该顺序既非字母顺序也非源数据顺序。
- 报告必须遵循固定的公司顺序，例如销售区域或财务年度的月份顺序。
- 仅有一个项位置错误，例如一个新项应位于顶部或末尾，移动该项比对整个字段进行排序更高效。
- 行区域中嵌套了两个字段，内部字段的项需要在外部某个组内采用不同的顺序。

## **通过相对偏移移动项**
`PivotItem.move(int offset)` 根据相对偏移更改项的位置：
- 负数偏移将项向上移动。
- 正数偏移将项向下移动。
- `0` 偏移保持项在当前位子不变。
- 如果偏移会将项移动超出首位或末位，项将停在该边界，而不会抛出异常。
所有示例使用以下源数据。每个示例都是一个独立的完整程序，使用 `aspose.cells` 包（通过 `require("aspose.cells")` 加载），在包根部公开 Aspose.Cells API 类，重新创建源数据，创建自己的工作簿和数据透视表，且不依赖其他示例。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
使用以下步骤通过相对偏移移动项：
1. 创建工作簿，并使用通用示例数据填充单元格 `A1:C6`。
2. 直接调用 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 并将返回结果赋给 `PivotTable` 变量，以创建数据透视表。
3. 使用 `addFieldToArea` 将 `product` 添加到行区域，`amount` 添加到数据区域，然后调用 `pivotTable.calculateData()`。
4. 通过 `pivotTable.getRowFields().get(0)` 获取 `product` 字段。
5. 使用 `productField.getPivotItems().get("cherry").move(-4)` 将 `cherry` 移动到顶部。
6. 使用 `productField.getPivotItems().get("banana").move(2)` 将 `banana` 向下移动两个位置。
7. 再次调用 `pivotTable.calculateData()`，并从数据透视表**区域**读取呈现后的行标签。
8. 打印呈现的标签以及 `productField.getPivotItems().get("banana").getPosition()`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现后的项顺序为 `cherry apple carrot potato banana`。`banana` 的零基位置为 `4`。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **设置项的绝对位置**
`PivotItem.getPosition` 和 `PivotItem.setPosition(int)` 读取和写入零基位置属性，代表项在其字段中所有项中的位置。设置位置会把项移动到该位置，旧位置与新位置之间的项会向前或向后移动一个位置。
`0` 以下的值视为第一位置，超出最后有效位置的值视为最后位置。
`PivotField.getItems()` 按当前顺序列出项标题。`PivotField.getOriginalItems()` 保留源数据顺序，以便比较当前顺序与原始顺序。
使用以下步骤设置绝对项位置：
1. 创建工作簿，填充通用示例数据，并创建数据透视表。
2. 使用 `addFieldToArea` 将 `product` 添加到行区域，`amount` 添加到数据区域，然后计算数据透视表。
3. 获取 `product` 字段及其 `cherry` 项。
4. 读取并打印 `cherry` 的初始位置，值为 `4`。
5. 使用 `cherry.setPosition(0)` 将 `cherry` 设置为第一位置。
6. 使用 `productField.getPivotItems().get("apple").setPosition(4)` 将 `apple` 设置为最后位置。
7. 调用 `pivotTable.calculateData()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 `cherry` 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序仍为 `apple banana carrot potato cherry`，`cherry` 的最终位置为 `0`。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **交换两个项**
`PivotItemCollection.swapItem(int index1, int index2)` 在一次调用中交换两个项。这是 `SwapItem` 唯一的重载。
两个参数都是字段当前顺序中的零基位置。它们不对应原始源数据的索引。索引超出集合范围会抛出 `java.lang.IndexOutOfBoundsException`。如果两次提供相同的索引，顺序保持不变。
使用以下步骤交换数据透视项：
1. 创建工作簿，填充通用示例数据，并创建数据透视表，行区域放置 `product`，数据区域放置 `amount`。
2. 计算数据透视表，并获取 `productField.getPivotItems()` 作为 `PivotItemCollection`。
3. 交换位置 `0` 与 `4`。
4. 交换位置 `1` 与 `3`。
5. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现顺序为 `cherry potato carrot banana apple`。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **在父节点内部移动项**
当行或列区域中嵌套多个字段时，内部字段的每个项都属于其上方显示的父项。`PivotItem.move` 和 `PivotItem.getPosition` 在整个字段的所有项中计数位置，而不考虑父节点。因此，`1` 的相对偏移可能会跳过属于其他节点的项。
使用 `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` 在父节点内部对项排序：
- `region` 标识字段区域，可为 `AsposeCells.PivotFieldType.ROW` 或 `AsposeCells.PivotFieldType.COLUMN`。
- `nodes` 是从外层项到被移动项的标题路径。
- 例如路径 `fruit`, `cherry` 标识位于 `fruit` 节点下的 `cherry`。
- 包含单个标题的路径指向外层字段的项。
- 当 `absolute` 为 `true` 时，`offset` 为节点内的目标位置：`0` 为第一位置，负值为最后位置，超出最后同级项的值会停在最后位置。
- 当 `absolute` 为 `false` 时，`offset` 为相对位置数。负值将项向上移动。
- 项永远不会离开其父节点。
- 偏移或目标位置超出首位或末位同级项时，会停在该边界。
- 如果路径未标识指定字段的项，则顺序保持不变。
`pivotTable.moveItem` 是此方法唯一的重载。
使用以下步骤在嵌套的行字段节点内部重新排序项：
1. 创建工作簿，并在 `A1:C6` 中填充通用示例数据。
2. 使用 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 创建数据透视表。
3. 使用 `addFieldToArea` 将 `category` 和随后 `product` 添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `pivotTable.calculateData()`。
5. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)` 将 `cherry` 移动到 `fruit` 节点内部的第一位置。
6. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)` 将 `potato` 在 `vegetable` 节点内部上移一个位置。
7. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)` 将外层 `vegetable` 节点本身移到顶部。
8. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `new AsposeCells.Workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载的数据透视表，调用 `calculateData()`，再次读取标签并打印，以演示手动顺序在保存和重新加载后仍然保持。
重新加载前后的呈现标签序列为 `vegetable potato carrot fruit cherry apple banana`。

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
在字段未自动排序时，手动顺序生效。调用 `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` 或 `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` 将覆盖手动顺序。调用 `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` 则切换回手动顺序。
列字段使用与行字段相同的 `pivotTable.moveItem` 调用。例如，`pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` 将 `Q2` 移动到其前一项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/nodejs-java/auto-sort-pivot-field/)
- [在数据透视表中对数据透视字段分组](/cells/zh/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/nodejs-java/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}