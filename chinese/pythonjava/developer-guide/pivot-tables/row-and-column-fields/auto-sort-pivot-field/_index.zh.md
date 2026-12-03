---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何对 Excel 数据透视表中的数据透视字段按标签、数据字段总计或选定行或列的值进行自动排序，以及如何使用 Aspose.Cells for Python via Java 读取自动排序设置。
keywords: Aspose.Cells, Python via Java, 数据透视表, 自动排序, PivotField, sortBy, SortOrderType, getSortSetting, 总计, Python, Excel 数据透视表
type: docs
weight: 110
url: /zh/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段中的项按源顺序排列。Aspose.Cells 可通过 `PivotField.sortBy` 方法自动对数据透视字段中的项进行排序；这些方法对应 Excel 数据透视表的 **自动排序** 选项：
- `PivotField.sortBy(SortOrderType)` 根据项标题对项进行排序，即按标签排序。
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` 根据数据字段的值对项进行排序。将 `None` 作为 `cellName` 参数传入，以按总计对项进行排序；也可传入值列或值行中单元格的名称，仅按选定列或行的值对项进行排序。
- `PivotField.getSortSetting()` 返回已应用自动排序配置对应的 `PivotFieldSortSetting` 对象。
`fieldSortedBy` 参数是数据字段的零基索引，该字段的值用于对项进行排序；其中 `0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrderType` 提供 `ASCENDING`、`DESCENDING` 和 `NATURAL` 三个选项，其中 `NATURAL` 保持项的源顺序。
应用排序后，调用 `PivotTable.calculateData()`，使渲染后的数据透视表区域反映新的项顺序。该字段自身的 `PivotField.getPivotItems()` 集合仍保持源顺序；只有渲染后的行和列会重新排序。因此，以下示例读取的是数据透视区域中渲染后的单元格。

{{% alert color="primary" %}}
`PivotField.isAutoSort()`、`PivotField.isAscendSort()`、`PivotField.getAutoSortField()` 和 `PivotField.getNonAutoSortDefault()` 已弃用。双参数 `sortBy(SortOrderType, int)` 重载和四参数 `sortBy(SortOrderType, int, PivotLineType, String)` 重载也已弃用。请改用单参数和三参数的 `sortBy` 方法，并结合 `PivotField.getSortSetting()`。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出区域的 `PivotTable` 难以快速浏览。按标签对行字段进行字母升序排序，可得到稳定、可预测的顺序。
- 销售报告通常在业绩最佳的项排在最前面时最易于阅读。按数据字段的总计对行字段进行降序排序，会将总计值最高的项移至顶部。
- 当 `PivotTable` 将字段置于列区域时，通常只需关注某一行中的排名，例如单个季度或单个区域的数值。按选定行或列排序时，将根据该特定行或列的值对项进行排序，而不是根据总计进行排序。
- 重新打开已保存工作簿的工作流程可以通过 `PivotField.getSortSetting()` 验证现有的自动排序配置，而无需重新应用排序。

## **按标签排序**
`PivotField.sortBy(SortOrderType)` 根据项标题对数据透视字段中的项进行排序。应用于行字段时，调用 `PivotTable.calculateData()` 后，行标签将按字母升序显示。
示例数据包含三个区域，其源顺序并非按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.getPivotTables().add("=A1:C7", 1, 4)` 创建示例 `PivotTable`，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
4. 对行字段调用 `regionField.sortBy(SortOrderType.ASCENDING)`。
5. 再次调用 `pivotTable.calculateData()`，并读取渲染后的行标签。
6. 将工作簿保存为 `outputAutoSortByLabel.xlsx`。
渲染后的行从源顺序 `West`、`East`、`North` 变为以下字母顺序。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
如果字段已应用基于值的自动排序配置，调用单参数 `sortBy(SortOrderType)` 只会更改该配置的排序方向，并不会将字段切换回标签排序。请检查 `PivotField.getSortSetting().isSortByLabels()`，以确认当前生效的排序模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` 根据数据字段的值而非项标题对数据透视字段中的项进行排序。当 `cellName` 为 `None` 时，将根据 `fieldSortedBy` 指定的数据字段总计对项进行排序。
示例数据得到的区域总计为：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计降序排序会将 `North` 移至顶部。
使用以下步骤按总计对行字段进行排序：
1. 创建相同的示例 `PivotTable`，其中 `region` 位于行区域，`sales` 是唯一的数据字段。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrderType.DESCENDING, 0, None)`，按索引 `0` 处数据字段的总计对各区域进行排名。
4. 再次调用 `pivotTable.calculateData()`，并读取渲染后的行标签。
5. 将工作簿保存为 `outputAutoSortByGrandTotal.xlsx`。
渲染后的行从 `West`、`East`、`North` 变为以下排序结果。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **按选定的行或列排序**
当 `cellName` 指向某一列或行中的单元格时，同一个三参数重载方法会根据该选定列或行的值对项进行排序。对于行字段，值列中的任意单元格均可使用，无论是数据透视表主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会将该单元格解析到其所在列；对于列字段的值行同理。示例使用总计单元格。值列之外的单元格，例如行标签单元格或数据透视区域之外的单元格，会抛出 `IllegalArgumentException`。
渲染后的数据透视表从单元格 `E2` 开始，因此季度标题位于第 `3` 行，区域行位于第 `4` 行至第 `6` 行，总计行为第 `7` 行。`G` 列包含 `Q2` 的值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定列对行字段进行排序：
1. 创建示例 `PivotTable`，其中 `region` 位于行区域，`quarter` 位于列区域，`sales` 位于数据区域。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")`，根据 `Q2` 列的值对各区域进行排名。
4. 再次调用 `pivotTable.calculateData()`，并读取渲染后的行标签。
5. 将工作簿保存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 列中的值分别为：`East` 为 `60`，`North` 为 `50`，`West` 为 `20`，因此降序排序后的顺序如下。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

列字段的排序方式相同，但选定单元格用于标识行。总计列是列 `H`，`West` 行是行 `4`，因此 `H4` 是 `West` 行的总计单元格。`West` 行包含 `Q1` 值 `40` 和 `Q2` 值 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **获取自动排序设置**
`PivotField.getSortSetting()` 返回当前应用于字段的自动排序配置，并以 `PivotFieldSortSetting` 对象表示。其成员用于说明字段的排序方式：
- `getSortType()` 返回 `SortOrderType` 类型的排序方向，例如 `ASCENDING` 或 `DESCENDING`。对于新字段，返回 `NATURAL`，表示项保持源顺序。
- 当项按其标题排序时，`isSortByLabels()` 返回 `True`。
- `getSortBy()` 返回用于对项进行排名的数据字段的零基索引；如果字段按标签排序，则返回 `-1`。
- `getCell()` 返回用于标识选定值列或行的单元格名称；如果按标签或总计排序，则返回 `None`。
- 当项按总计排序时，`getLineTypeSortedBy()` 返回 `PivotLineType.GRAND_TOTAL`；当项按选定行或列排序时，返回 `PivotLineType.REGULAR`。标签排序也会返回 `PivotLineType.GRAND_TOTAL`，因此应使用 `isSortByLabels()` 区分这些模式。
- `isSimpleSort()` 对新字段返回 `True`，应用 `sortBy` 方法后也仍返回 `True`。
该配置随 `PivotTable` 一起存储，在保存并重新加载工作簿后仍然保留。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/python-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/python-java/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/python-java/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}