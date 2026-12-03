---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 在 Aspose.Cells for Python via Java 中使用相对移动、绝对位置、项交换和父节点移动手动对数据透视字段项进行排序。
keywords: Aspose.Cells, Python via Java, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /zh/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动到任意位置。生成的自定义顺序可能既不同于源数据顺序，也不同于字母顺序。
Aspose.Cells for Python via Java 26.11 提供了若干用于建立手动项顺序的当前 API：
- `PivotItem.move(int offset)` 通过相对的位移数将项向上或向下移动。
- `PivotItem.getPosition()` 获取项在其字段中的零基位置；`PivotItem.setPosition(int)` 设置位置。
- `PivotItemCollection.swapItem(int index1, int index2)` 交换两个项在当前顺序中的位置。
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` 当在行或列区域中嵌套多个字段时，在其父节点内部移动项。
字段项通过字段的 `getPivotItems()` 集合访问。例如，`product_field.getPivotItems().get("cherry")` 返回 **product** 字段的 **cherry** 项。
手动排序在字段未自动排序时生效。更改项顺序会更新数据透视表的项集合。调用 `pivot_table.calculateData()` 后，呈现的数据透视表行会显示新的顺序。

{{% alert color="primary" %}}
以下成员已过时，必须不在新代码中使用：
- `PivotItem.getPositionInSameParentNode()` 已过时。请使用 `pivot_table.moveItem(PivotFieldType, list, boolean, int)` 在父节点内部移动项。
- `PivotItem.move(int offset, boolean isSameParent)` 已过时。请对所有其他移动使用单参数 `PivotItem.move(int)`，在父节点内部移动请使用 `pivot_table.moveItem(...)`。
- `PivotItem.getIndex()` 已过时。请使用 `PivotItem.getPosition()` / `PivotItem.setPosition(int)`。
- `PivotItemCollection.changeitemsOrder(int, int)` 已过时。请使用 `PivotItemCollection.swapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段需要按照业务顺序（例如 **高、中、低**）显示，该顺序既不是字母顺序也不是源数据顺序。
- 报表必须遵循固定的公司顺序，例如按销售区域或财政年度顺序的月份。
- 仅有一个项放错位置，例如新项应位于顶部或末尾，此时移动该项比对整个字段排序更高效。
- 两个字段嵌套在行区域中，内部字段的项需要在外部组内拥有不同的顺序。

## **通过相对偏移移动项**
`PivotItem.move(int offset)` 根据相对于当前位置信息更改项的位置：
- 负数偏移向上移动项。
- 正数偏移向下移动项。
- `0` 偏移保持项在当前**位置**。
- 若偏移导致项超出首位或末位，项会停在该边界而不会抛出异常。
以下示例均使用相同的源数据。每个示例都是独立完整的程序，导入 `jpype` 与 `asposecells`，从 `asposecells.api` 获取 API 类，重新创建源数据，生成自己的工作簿和数据透视表，且相互独立。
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
2. 直接通过 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 的返回值创建 `PivotTable` 并赋给变量。
3. 使用 `addFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后调用 `pivot_table.calculateData()`。
4. 通过 `pivot_table.getRowFields().get(0)` 获取 `product` 字段。
5. 使用 `product_field.getPivotItems().get("cherry").move(-4)` 将 **cherry** 移到顶部。
6. 使用 `product_field.getPivotItems().get("banana").move(2)` 将 **banana** 向下移动两个位置。
7. 再次调用 `pivot_table.calculateData()`，并从数据透视表范围读取呈现后的行标签。
8. 打印呈现的标签以及 `product_field.getPivotItems().get("banana").getPosition()`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现后的项顺序为 `cherry apple carrot potato banana`。**banana** 的零基位置为 `4`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **设置项的绝对位置**
`PivotItem.getPosition()` 读取项在其字段中的零基位置，`PivotItem.setPosition(int)` 将项写入指定的零基位置。设置位置会将项移动到该位置，旧位置与新位置之间的项会各向前或向后移动一个位置。
小于 `0` 的值视为第一位置。超出最后有效位置的值视为最后位置。
`PivotField.getItems()` 列出项标题的当前顺序。`PivotField.getOriginalItems()` 保持源数据顺序，便于比较当前顺序与原始顺序。
使用以下步骤设置绝对项位置：
1. 创建工作簿，填充通用示例数据，并创建数据透视表。
2. 使用 `addFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后计算数据透视表。
3. 获取 `product` 字段及其 **cherry** 项。
4. 读取并打印 **cherry** 的初始位置，值为 `4`。
5. 使用 `cherry.setPosition(0)` 将 **cherry** 设置为第一位置。
6. 使用 `product_field.getPivotItems().get("apple").setPosition(4)` 将 **apple** 设置为最后位置。
7. 调用 `pivot_table.calculateData()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 **cherry** 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序仍为 `apple banana carrot potato cherry`，且 **cherry** 的最终位置为 `0`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **交换两个项**
`PivotItemCollection.swapItem(int index1, int index2)` 在一次调用中交换两个项的位置。它是唯一的 `swapItem` 重载。
两个参数均为字段当前顺序中的零基位置，不指向原始源数据中的索引。索引超出集合会抛出 `java.lang.IndexOutOfBoundsException`。若两次提供相同索引，顺序保持不变。
使用以下步骤交换数据透视项：
1. 创建工作簿，填充通用示例数据，并创建包含行区域 `product` 与数据区域 `amount` 的数据透视表。
2. 计算数据透视表并获取 `product_field.getPivotItems()`，得到 `PivotItemCollection`。
3. 使用 `product_field.getPivotItems().swapItem(0, 4)` 交换位置 `0` 与 `4`。
4. 使用 `product_field.getPivotItems().swapItem(1, 3)` 交换位置 `1` 与 `3`。
5. 调用 `pivot_table.calculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现顺序为 `cherry potato carrot banana apple`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **在父节点内部移动项**
当在行或列区域中嵌套多个字段时，内部字段的每个项都属于其上方显示的父项。`PivotItem.move` 与 `PivotItem.setPosition` 在计算位置时会跨越所有项，而不考虑父节点。因此，偏移量为 `1` 可能会跳过属于其他节点的项。
使用 `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` 在父节点内部对项进行排序：
- `region` 标识字段区域，可为 `PivotFieldType.ROW` 或 `PivotFieldType.COLUMN`。
- `nodes` 是从外层项到被移动项的标题路径。
- 如 `fruit`, `cherry` 标识 **fruit** 节点下的 **cherry** 项。
- 包含单个标题的路径对应外层字段的项。
- 当 `absolute` 为 `true` 时，`offset` 为节点内的目标位置：`0` 为第一位置，负值为最后位置，超出最后同级项时停在最后位置。
- 当 `absolute` 为 `false` 时，`offset` 为相对位移数。负值向上移动项。
- 项永远不会离开其父节点。
- 超出首位或末位的偏移或目标位置会停在相应边界。
- 若路径未能标识指定字段的项，顺序保持不变。
`pivot_table.moveItem` 是此方法唯一的重载。
使用以下步骤对嵌套行字段节点内部的项重新排序：
1. 创建工作簿并使用通用示例数据填充 `A1:C6`。
2. 通过 `worksheet.getPivotTables().add("=A1:C6", 1, 4)` 创建数据透视表。
3. 使用 `addFieldToArea` 将 `category` 再将 `product` 添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `pivot_table.calculateData()`。
5. 使用 `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)` 将 **cherry** 移到 **fruit** 节点的第一位置。
6. 使用 `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)` 将 **potato** 在 **vegetable** 节点内上移一位。
7. 使用 `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)` 将 **vegetable** 外层节点本身移动到顶部。
8. 调用 `pivot_table.calculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `Workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载后的数据透视表，调用 `calculateData()`，再次读取标签并打印，以演示手动顺序在保存和重新加载后仍然保留。
重新加载前后的呈现标签序列为 `vegetable potato carrot fruit cherry apple banana`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
手动顺序在字段未自动排序时生效。调用 `PivotField.sortBy(SortOrder.ASCENDING)` 或 `PivotField.sortBy(SortOrder.DESCENDING)` 会覆盖手动顺序。调用 `PivotField.sortBy(SortOrder.NATURAL)` 会恢复手动顺序。
列字段使用与行字段相同的 `pivot_table.moveItem` 调用。例如，`pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` 将 **Q2** 移到其前一项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/python-java/auto-sort-pivot-field/)
- [在数据透视表中分组数据透视字段](/cells/zh/python-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/python-java/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}