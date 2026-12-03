---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何按标签、值字段总计或选定行或列中的值，自动对 Excel 数据透视表中的数据透视字段进行排序，以及如何使用 Aspose.Cells for Python via .NET 读取自动排序设置。
keywords: Aspose.Cells, Python via .NET, 数据透视表, 自动排序, PivotField, sort_by, SortOrder, sort_setting, 总计, Python, Excel 数据透视表
type: docs
weight: 110
url: /zh/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段中的项按源顺序排列。Aspose.Cells 可通过 `PivotField.sort_by` 方法自动对数据透视字段中的项进行排序；这些方法对应 Excel 数据透视表的 **AutoSort** 选项：
- `PivotField.sort_by(SortOrder)` 按各项的标题文本排序，即标签排序。
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` 按值字段中的值对项进行排名。将 `None` 作为 `cell_name` 参数传入时，项按总计排名；也可以传入值列或值行中单元格的名称，仅按该选定列或行对项进行排名。
- `PivotField.sort_setting` 读取已应用的自动排序配置，并以 `PivotFieldSortSetting` 对象返回。
`field_sorted_by` 参数是值字段的从 0 开始的索引，该值字段中的值用于对项进行排名。因此，`0` 表示值区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 包含 `ASCENDING`、`DESCENDING` 和 `NATURAL`，其中 `NATURAL` 使项保持源顺序。
应用排序后，调用 `pivot_table.calculate_data()`，以使呈现的数据透视表区域反映新的项顺序。字段自身的 `pivot_field.pivot_items` 集合仍保持源顺序；仅呈现的行和列会重新排序。因此，以下示例读取数据透视表呈现区域中的单元格。

{{% alert color="primary" %}}
`PivotField.is_auto_sort`、`PivotField.is_ascend_sort`、`PivotField.auto_sort_field` 和 `PivotField.non_auto_sort_default` 已弃用。双参数 `sort_by(SortOrder, int)` 重载和四参数 `sort_by(SortOrder, int, PivotLineType, str)` 重载也已弃用。请改用单参数和三参数 `sort_by` 方法，并结合 `PivotField.sort_setting` 使用。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出区域的数据透视表不便于浏览。按标签以字母顺序对行字段排序，可获得稳定且可预测的顺序。
- 当表现最佳的项排在前面时，销售报告最易于阅读。按值字段的总计对行字段执行降序排序，会将总计最高者移至顶部。
- 当数据透视表将字段放在列区域时，所需的排名通常仅针对某一行，例如单个季度或单个区域的数值。按选定的行或列排序时，项将按该特定行或列中的值排名，而不是按总计排名。
- 重新打开已保存工作簿的工作流可以通过 `PivotField.sort_setting` 验证现有的自动排序配置，无需重新应用排序。

## **按标签排序**
`PivotField.sort_by(SortOrder)` 按数据透视字段中各项的标题文本排序，即标签排序。应用于行字段时，调用 `pivot_table.calculate_data()` 后，呈现的行标签按字母升序显示。
示例数据包含三个区域，其源顺序并非按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的值字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.pivot_tables.add("=A1:C7", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到值区域。
3. 调用 `pivot_table.calculate_data()` 一次，以生成数据透视表主体区域。
4. 对行字段调用 `region_field.sort_by(SortOrder.ASCENDING)`。
5. 再次调用 `pivot_table.calculate_data()`，并读取呈现结果中的行标签。
6. 将工作簿保存为 `outputAutoSortByLabel.xlsx`。
呈现的行由源顺序 `West`、`East`、`North` 变为如下所示的字母顺序。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
如果字段已应用基于值的自动排序配置，单参数 `sort_by(SortOrder)` 调用只会修改该配置的排序方向，而不会将字段恢复为标签排序。检查 `PivotField.sort_setting.is_sort_by_labels` 以确认当前使用的模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` 按值字段中的值而非标题文本对数据透视字段中的项进行排名。当 `cell_name` 为 `None` 时，项按 `field_sorted_by` 所标识的值字段总计进行排名。
示例数据中各区域的总计为：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计执行降序排序会将 `North` 移至顶部。
使用以下步骤按总计对行字段进行排序：
1. 创建与上一示例相同的数据透视表，其中 `region` 位于行区域，`sales` 是唯一的值字段。
2. 调用 `pivot_table.calculate_data()` 一次，以生成数据透视表主体区域。
3. 调用 `region_field.sort_by(SortOrder.DESCENDING, 0, None)`，以便使用索引为 `0` 的值字段按总计对各区域进行排名。
4. 再次调用 `pivot_table.calculate_data()`，并读取呈现结果中的行标签。
5. 将工作簿保存为 `outputAutoSortByGrandTotal.xlsx`。
呈现的行从 `West`、`East`、`North` 变为如下所示的排名结果。

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **按选定的行或列排序**
当 `cell_name` 指定某一列或行中的单元格时，三参数重载方法会按该选定列或行中的值对项进行排名。对于行字段，值列中的任意单元格都可用，包括主体单元格、总计单元格或列标题单元格，因为 Aspose.Cells 会根据该单元格解析出其所属的列；对于列字段的值行，同理。示例使用总计单元格。位于值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格）会抛出 `ArgumentOutOfRangeException`。
本例将 `quarter` 放在列区域。呈现的数据透视表从单元格 `E2` 开始，因此季度标题位于第 `3` 行，区域行占用第 `4` 至 `6` 行，总计行为第 `7` 行。`G` 列包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定的列对行字段进行排序：
1. 创建示例数据透视表，其中 `region` 位于行区域，`quarter` 位于列区域，`sales` 位于值区域。
2. 调用 `pivot_table.calculate_data()` 一次，以生成数据透视表主体区域。
3. 调用 `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")`，以按 `Q2` 列中的值对各区域进行排名。
4. 再次调用 `pivot_table.calculate_data()`，并读取呈现结果中的行标签。
5. 将工作簿保存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 列中，`East` 的值为 `60`，`North` 的值为 `50`，`West` 的值为 `20`，因此降序排序会产生如下所示的顺序。

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

列字段采用相同的排序方式，但所选单元格标识的是一行。总计列为 `H` 列，`West` 位于第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中 `Q1` 的值为 `40`，`Q2` 的值为 `20`，因此按该行执行降序排序时，`Q1` 会排在 `Q2` 之前。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **获取自动排序设置**
`PivotField.sort_setting` 返回当前应用于该字段的自动排序配置，并以 `PivotFieldSortSetting` 对象表示。其成员用于说明该字段的排序方式：
- `sort_type` 返回表示排序方向的 `SortOrder` 值，例如 `SortOrder.ASCENDING` 或 `SortOrder.DESCENDING`。新字段的该值为 `SortOrder.NATURAL`，使项保持源顺序。
- 按标签排序时，`is_sort_by_labels` 返回 `True`。
- `sort_by` 返回用于对项进行排名的值字段索引（从 0 开始）；当字段按标签排序时返回 `-1`。
- `cell` 返回用于标识选定值列或行的单元格名称；对于标签排序和总计排序，返回 `None`。
- 按总计对项进行排名时，`line_type_sorted_by` 返回 `PivotLineType.GRAND_TOTAL`；按选定的行或列排名时，返回 `PivotLineType.REGULAR`。标签排序同样返回 `PivotLineType.GRAND_TOTAL`，因此应使用 `is_sort_by_labels` 成员区分这些模式。
- 对新字段，`is_simple_sort` 返回 `True`，并且在应用 `sort_by` 方法后仍返回 `True`。
打印枚举值类型的成员时，会输出其整数值：`SortOrder.ASCENDING` 为 `0`，`SortOrder.DESCENDING` 为 `1`，`SortOrder.NATURAL` 为 `2`，`PivotLineType.REGULAR` 为 `0`，`PivotLineType.SUBTOTAL` 为 `1`，`PivotLineType.GRAND_TOTAL` 为 `2`。下面示例中打印的数字对应这些常量。
该配置随数据透视表一同存储，在保存并重新加载工作簿后仍然保留。

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/python-net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/python-net/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/python-net/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}