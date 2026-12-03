---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 通过 Aspose.Cells for Python via .NET 使用相对移动、绝对位置、项交换和父节点移动手动对数据透视字段项进行排序。
keywords: Aspose.Cells, Python via .NET, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /zh/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动到任意位置。自定义的顺序可能既不同于源数据顺序，也不同于字母顺序。
Aspose.Cells for Python via .NET 26.11 提供了多种用于建立手动项顺序的当前 API：
- `PivotItem.move(int offset)` 通过相对位置偏移将项上移或下移。
- `PivotItem.position` 获取或设置项在其字段内的零基位置。
- `PivotItemCollection.swap_item(int index1, int index2)` 交换两个项在当前顺序中的位置。
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` 在行或列区域中多字段嵌套时，将项在其父节点内移动。
字段项通过字段的 `pivot_items` 集合访问。例如，`product_field.pivot_items.get("cherry")` 返回 **product** 字段的 **cherry** 项。
手动顺序在字段未自动排序时生效。更改项顺序会更新数据透视表的项集合。调用 `pivot_table.calculate_data()` 后，呈现的数据显示新顺序。

{{% alert color="primary" %}}
以下成员已废弃，不能用于新代码：
- `PivotItem.position_in_same_parent_node` 已过时。请使用 `PivotTable.move_item(PivotFieldType, list, bool, int)` 在其父节点内移动项。
- `PivotItem.move(int offset, bool is_same_parent)` 已过时。请使用当前的单参数 `PivotItem.move(int)` 完成所有其他移动，并使用 `PivotTable.move_item(...)` 进行父节点内的移动。
- `PivotItem.index` 已过时。请使用 `PivotItem.position`。
- `PivotItemCollection.changeitems_order(int, int)` 已过时。请使用 `PivotItemCollection.swap_item`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段需要以业务顺序（例如 **高、中、低**）展示，该顺序既非字母顺序也非源数据顺序。
- 报表必须遵循固定的公司顺序，如销售地区或财政年度顺序的月份。
- 仅有一个项位置错误，例如新项应位于顶部或末尾，此时移动该项比对整个字段排序更高效。
- 两个字段嵌套在行区域，内部字段的项需要在外部某一分组内采用不同的顺序。

## **通过相对偏移移动项**
`PivotItem.move(int offset)` 根据相对于当前位置信息改变项的位置：
- 负数偏移将项上移。
- 正数偏移将项下移。
- 偏移为 `0` 时保持当前位置不变。
- 若偏移会将项移动超出首位或末位，项将在边界停止，而不会抛出异常。
所有示例均使用以下源数据。每个示例都是独立的完整程序，导入 `aspose.cells` 和 `aspose.cells.pivot`，重新创建源数据，生成各自的工作簿和数据透视表，且不依赖其他示例。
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
2. 直接通过 `worksheet.pivot_tables.add("=A1:C6", 1, 4)` 的返回值创建 `PivotTable` 实例。
3. 使用 `add_field_to_area` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后调用 `pivot_table.calculate_data()`。
4. 通过 `pivot_table.row_fields[0]` 获取 `product` 字段。
5. 使用 `product_field.pivot_items.get("cherry").move(-4)` 将 **cherry** 移动到顶部。
6. 使用 `product_field.pivot_items.get("banana").move(2)` 将 **banana** 下移两个位置。
7. 再次调用 `pivot_table.calculate_data()`，并从数据透视表区域读取呈现的行标签。
8. 打印呈现的标签以及 `product_field.pivot_items.get("banana").position`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现的项顺序为 `cherry apple carrot potato banana`。**banana** 的零基位置为 `4`。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **设置项的绝对位置**
`PivotItem.position` 是一个零基的读写整数属性，表示项在其字段所有项中的位置。给定位置会将项移动到该位置，旧位置与新位置之间的项会向前或向后移动一个位置。
小于 `0` 的值视为第一位置。超出最后有效位置的值视为最后位置。
`PivotField.items` 列出当前顺序下的项标题。`PivotField.original_items` 保留源数据顺序，便于比较当前顺序与原始顺序。
使用以下步骤设置绝对项位置：
1. 创建工作簿，填充通用示例数据，并创建数据透视表。
2. 使用 `add_field_to_area` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后计算数据透视表。
3. 获取 `product` 字段及其 **cherry** 项。
4. 读取并打印 **cherry** 的初始位置，值为 `4`。
5. 赋值 `cherry.position = 0`。
6. 赋值 `product_field.pivot_items.get("apple").position = 4`。
7. 调用 `pivot_table.calculate_data()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 **cherry** 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序仍为 `apple banana carrot potato cherry`，**cherry** 的最终位置为 `0`。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **交换两个项**
`PivotItemCollection.swap_item(int index1, int index2)` 在一次调用中交换两个项。它是 `swap_item` 唯一的重载。
两个参数都是字段当前顺序中的零基位置，指向的不是原始源数据的索引。超出集合范围会导致 `RuntimeError`。如果两次提供相同的索引，顺序保持不变。
使用以下步骤交换数据透视项：
1. 创建工作簿，填充通用示例数据，并创建包含 `product` 行字段和 `amount` 数据字段的数据透视表。
2. 计算数据透视表并获取 `product_field.pivot_items`，其类型为 `PivotItemCollection`。
3. 交换位置 `0` 与 `4`。
4. 交换位置 `1` 与 `3`。
5. 调用 `pivot_table.calculate_data()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现顺序为 `cherry potato carrot banana apple`。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **在父节点内部移动项**
当行或列区域中嵌套多个字段时，内部字段的每个项都属于其上方显示的父项。`PivotItem.move` 与 `PivotItem.position` 在计数时会跨越所有项，忽略父节点的归属。因此，相对偏移 `1` 可能会跳过属于其他节点的项。
使用 `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` 在父节点内对项进行排序：
- `region` 标识字段所在的区域，可为 `PivotFieldType.ROW` 或 `PivotFieldType.COLUMN`。
- `nodes` 为从外层项到待移动项的标题路径。
- 如路径 `fruit`, `cherry` 标识 **fruit** 节点下的 **cherry** 项。
- 包含单个标题的路径对应外层字段的项。
- 当 `absolute` 为 `true` 时，`offset` 表示在节点内的目标位置：`0` 为首位，负值表示末位，超出最后同级项时止于末位。
- 当 `absolute` 为 `false` 时，`offset` 为相对位移数，负值上移。
- 项永远不会离开其父节点。
- 超出首位或末位的偏移或目标位置会在边界停止。
- 如果路径未能定位到指定字段的项，则顺序保持不变。
`pivot_table.move_item` 是此方法唯一的重载。
使用以下步骤在嵌套的行字段节点内重新排序项：
1. 创建工作簿并在 `A1:C6` 填充通用示例数据。
2. 使用 `worksheet.pivot_tables.add("=A1:C6", 1, 4)` 创建数据透视表。
3. 使用 `add_field_to_area` 将 `category` 与 `product` 依次添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `pivot_table.calculate_data()`。
5. 使用 `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)` 将 **cherry** 移动到 **fruit** 节点内部的首位。
6. 使用 `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)` 将 **potato** 在 **vegetable** 节点内上移一位。
7. 使用 `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)` 将外层 **vegetable** 节点本身移至顶部。
8. 调用 `pivot_table.calculate_data()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `Workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载的数据透视表，调用 `calculate_data()`，再次读取标签并打印，以演示手动顺序在保存与重新加载后仍然保持。
重新加载前后的呈现标签序列为 `vegetable potato carrot fruit cherry apple banana`。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手动顺序在字段未自动排序时生效。调用 `PivotField.sort_by(SortOrder.ASCENDING)` 或 `PivotField.sort_by(SortOrder.DESCENDING)` 会覆盖手动顺序。调用 `PivotField.sort_by(SortOrder.NATURAL)` 可恢复手动顺序。
列字段使用与行字段相同的 `pivot_table.move_item` 调用。例如，`pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` 将 **Q2** 移动到其前一项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/python-net/auto-sort-pivot-field/)
- [在数据透视表中对数据透视字段进行分组](/cells/zh/python-net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/python-net/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}