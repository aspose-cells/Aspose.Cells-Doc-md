---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 在 Aspose.Cells for Java 中手动对数据透视字段项进行排序，使用相对移动、绝对位置、项交换和父节点移动。
keywords: Aspose.Cells, Java, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /zh/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动到任意位置。生成的自定义顺序可能与源数据顺序以及字母顺序都不同。
Aspose.Cells for Java 26.11 提供了多种用于建立手动项顺序的 API：
- `PivotItem.move(int offset)` 将项相对移动若干位置，上移或下移。
- `PivotItem.getPosition()` 获取或 `PivotItem.setPosition(int)` 设置项在其字段内的零基位置。
- `PivotItemCollection.swapItem(int index1, int index2)` 交换两个项在当前顺序中的位置。
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` 在行或列区域中嵌套多个字段时，按父节点在其内部移动项。
通过字段的 `PivotItems` 集合访问字段项。例如，`productField.getPivotItems().get("cherry")` 返回 `product` 字段的 `cherry` 项。
只要字段未自动排序，手动顺序就会生效。修改项顺序会更新数据透视表的项集合。调用 `pivotTable.calculateData()` 后，呈现出的数据透视表行会显示新的顺序。

{{% alert color="primary" %}}
以下成员已废弃，严禁在新代码中使用：
- `PivotItem.getPositionInSameParentNode()` 已废弃。请使用 `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` 在父节点内移动项。
- `PivotItem.move(int offset, boolean isSameParent)` 已废弃。请使用单参数 `PivotItem.move(int)` 进行其他移动，使用 `PivotTable.moveItem(...)` 在父节点内移动。
- `PivotItem.getIndex()` 已废弃。请使用 `PivotItem.getPosition()`。
- `PivotItemCollection.changeitemsOrder(int, int)` 已废弃。请使用 `PivotItemCollection.swapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段需要按照业务顺序（如 **高、中、低**）显示，该顺序既不是字母顺序也不是源数据顺序。
- 报表必须遵循固定的公司顺序，例如销售地区或财政年度的月份顺序。
- 只有单个项位置错误，例如新项应位于顶部或底部，移动该项比对整个字段排序更高效。
- 两个字段嵌套在行区域中，内部字段的项在外部分组内需要不同的顺序。

## **通过相对偏移移动项**
`PivotItem.move(int offset)` 根据相对于当前的位置改变项的位置：
- 负数偏移将项向上移动。
- 正数偏移将项向下移动。
- `0` 偏移保持项在当前位置。
- 若偏移导致项超出首位或末位，项会停在该边界，而不会抛出异常。
所有示例使用以下源数据。每个示例都是独立的完整程序，导入 `com.aspose.cells.*`，重新创建源数据，创建自己的工作簿和数据透视表，互不依赖。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
使用以下步骤按相对偏移移动项：
1. 创建工作簿并将单元格 `A1:C6` 填充为上述示例数据。
2. 直接通过 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 的返回值创建 `PivotTable` 变量。
3. 使用 `addFieldToArea` 将 `product` 添加到行区域，`amount` 添加到数据区域，然后调用 `pivotTable.calculateData()`。
4. 通过 `pivotTable.getRowFields().get(0)` 获取 `product` 字段。
5. 使用 `productField.getPivotItems().get("cherry").move(-4)` 将 `cherry` 移至顶部。
6. 使用 `productField.getPivotItems().get("banana").move(2)` 将 `banana` 向下移动两个位置。
7. 再次调用 `pivotTable.calculateData()`，并从数据透视表区域读取呈现后的行标签。
8. 打印呈现的标签以及 `productField.getPivotItems().get("banana").getPosition()`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现后的项顺序为 `cherry apple carrot potato banana`。`banana` 的零基位置为 `4`。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **设置项的绝对位置**
`PivotItem.getPosition()` 与 `PivotItem.setPosition(int)` 读取或写入项在其字段所有项中的零基位置。设置位置会将项移动到该位置，旧位置与新位置之间的项会各向左或向右移动一格。
小于 `0` 的值视为第一位，超出最后有效位置的值视为最后一位。
`PivotField.getItems()` 列出当前顺序下的项标题。`PivotField.getOriginalItems()` 保留源数据顺序，便于比较当前顺序与原始顺序。
使用以下步骤设置绝对位置：
1. 创建工作簿，填充通用示例数据，并创建数据透视表。
2. 使用 `addFieldToArea` 将 `product` 添加到行区域，`amount` 添加到数据区域，然后计算数据透视表。
3. 获取 `product` 字段及其 `cherry` 项。
4. 读取并打印 `cherry` 的初始位置，结果为 `4`。
5. 使用 `cherry.setPosition(0)` 将 `cherry` 移至第一位。
6. 使用 `productField.getPivotItems().get("apple").setPosition(4)` 将 `apple` 移至最后一位。
7. 调用 `pivotTable.calculateData()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 `cherry` 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序保持为 `apple banana carrot potato cherry`，且 `cherry` 的最终位置为 `0`。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **交换两个项**
`PivotItemCollection.swapItem(int index1, int index2)` 在一次调用中交换两个项的位置。它是 `swapItem` 唯一的重载形式。
两个参数均为字段当前顺序中的零基位置，不对应原始源数据中的索引。若索引超出集合范围，将抛出 `java.lang.IndexOutOfBoundsException`。若两次传入相同索引，顺序保持不变。
使用以下步骤交换数据透视项：
1. 创建工作簿，填充通用示例数据，并创建包含行区域 `product`、数据区域 `amount` 的数据透视表。
2. 计算数据透视表并通过 `productField.getPivotItems()` 获取 `PivotItemCollection`。
3. 交换位置 `0` 与 `4`。
4. 交换位置 `1` 与 `3`。
5. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现的顺序为 `cherry potato carrot banana apple`。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **在父节点内部移动项**
当行或列区域中嵌套多个字段时，内部字段的每个项都属于其上方显示的父项。`PivotItem.move` 与 `PivotItem.getPosition()` 计数时会跨越所有项，忽略父节点的划分。因此，相对偏移 `1` 可能会跳过属于其他节点的项。
使用 `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` 可在父节点内部对项进行排序：
- `region` 标识字段所在的区域，可为 `PivotFieldType.ROW` 或 `PivotFieldType.COLUMN`。
- `nodes` 是从外层项到被移动项的标题路径。
- 例如路径 `fruit`, `cherry` 标识位于 `fruit` 节点下的 `cherry`。
- 单个标题的路径对应外层字段的项。
- 当 `absolute` 为 `true` 时，`offset` 表示节点内的目标位置：`0` 为第一位，负值表示最后一位，超出最后同级项的值会停在最后一位。
- 当 `absolute` 为 `false` 时，`offset` 为相对位移数，负值向上移动。
- 项始终不离开其父节点。
- 超出首位或末位的偏移或目标位置会停在相应边界。
- 若路径未能标识指定字段的项，顺序保持不变。
`pivotTable.moveItem` 是此方法唯一的重载。
使用以下步骤对嵌套的行字段节点内的项重新排序：
1. 创建工作簿并在 `A1:C6` 填充通用示例数据。
2. 使用 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 创建数据透视表。
3. 使用 `addFieldToArea` 将 `category` 再将 `product` 添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `pivotTable.calculateData()`。
5. 使用 `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)` 将 `cherry` 移至 `fruit` 节点的第一位。
6. 使用 `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)` 将 `potato` 在 `vegetable` 节点内上移一位。
7. 使用 `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)` 将外层 `vegetable` 节点本身移至顶部。
8. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `new Workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载的数据透视表，调用 `calculateData()`，再次读取标签并打印，以演示手动顺序在保存和重新加载后仍然保持。
重新加载前后的呈现标签序列为 `vegetable potato carrot fruit cherry apple banana`。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手动顺序在字段未自动排序时有效。调用 `PivotField.sortBy(SortOrder.ASCENDING)` 或 `PivotField.sortBy(SortOrder.DESCENDING)` 会覆盖手动顺序。调用 `PivotField.sortBy(SortOrder.NATURAL)` 则恢复手动顺序。
列字段使用与行字段相同的 `pivotTable.moveItem` 调用。例如，`pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` 将 `Q2` 移至其前一项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/java/auto-sort-pivot-field/)
- [在数据透视表中对数据透视字段进行分组](/cells/zh/java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/java/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}