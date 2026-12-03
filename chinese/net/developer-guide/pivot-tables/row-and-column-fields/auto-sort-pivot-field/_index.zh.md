---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何使用 Aspose.Cells for .NET 在 Excel 数据透视表中按标签、数据字段的总计或选定行或列的值自动排序数据透视字段，以及如何读取自动排序设置。
keywords: Aspose.Cells, .NET, 数据透视表, 自动排序, PivotField, SortBy, SortOrder, SortSetting, 总计, C#, Excel 数据透视表
type: docs
weight: 110
url: /zh/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段的项按源顺序排列。Aspose.Cells 可通过 `PivotField.SortBy` 方法自动对数据透视字段的项进行排序；这些方法对应于 Excel 数据透视表的**自动排序**选项：
- `PivotField.SortBy(SortOrder)` 按项标题对项进行排序，即标签排序。
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` 根据数据字段的值对项进行排名。将 `null` 作为 `cellName` 参数传入，可根据总计对项进行排名；也可传入值列或值行中的单元格名称，仅按选定列或行的值对项进行排名。
- `PivotField.SortSetting` 读取字段已应用的自动排序配置，并以 `PivotFieldSortSetting` 对象返回。
`fieldSortedBy` 参数是一个数据字段的从零开始的索引，该数据字段的值用于对项进行排名。因此，`0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 提供 `Ascending`、`Descending` 和 `Natural`，其中 `Natural` 会使项保持源顺序。
应用排序后，调用 `PivotTable.CalculateData()`，使呈现的数据透视表区域反映新的项顺序。字段自身的 `PivotItems` 集合仍保持源顺序；只有呈现的行和列会重新排序。因此，以下示例读取数据透视表区域中呈现的单元格。

{{% alert color="primary" %}}
`PivotField.IsAutoSort`、`PivotField.IsAscendSort`、`PivotField.AutoSortField` 和 `PivotField.NonAutoSortDefault` 已弃用。双参数 `SortBy(SortOrder, int)` 重载和四参数 `SortBy(SortOrder, int, PivotLineType, string)` 重载也已弃用。请改用单参数和三参数 `SortBy` 方法，并结合 `PivotField.SortSetting` 使用。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出地区的数据透视表不便浏览。按标签对行字段进行字母升序排序，可以获得稳定、可预测的顺序。
- 销售报表将表现最佳的项排在最前时更易于阅读。按数据字段的总计对行字段进行降序排序，会将总计最高的项移至顶部。
- 当数据透视表将字段置于列区域时，通常只需关注某一行的排名，例如单个季度或单个地区的数值。按选定的行或列排序，可根据该行或列的值对项进行排名，而不是根据总计进行排名。
- 重新打开已保存工作簿的工作流可以通过 `PivotField.SortSetting` 验证现有的自动排序配置，而无需重新应用排序。

## **按标签排序**
`PivotField.SortBy(SortOrder)` 根据数据透视字段项的标题进行排序。对于行字段，调用 `PivotTable.CalculateData()` 后，行标签按字母升序显示。
示例数据包含三个地区，其源顺序未按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.PivotTables.Add("=A1:C7", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable` 对象。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.CalculateData()`，确保数据透视表主体已生成。
4. 对行字段调用 `regionField.SortBy(SortOrder.Ascending)`。
5. 再次调用 `pivotTable.CalculateData()`，并读取呈现的行标签。
6. 将工作簿另存为 `outputAutoSortByLabel.xlsx`。
呈现的行从源顺序 `West`、`East`、`North` 变为如下所示的字母顺序。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
如果该字段已应用基于值的自动排序配置，单参数 `SortBy(SortOrder)` 调用只会更改该配置的排序方向，并不会将字段切回标签排序。请检查 `PivotField.SortSetting.IsSortByLabels` 以确认当前使用的模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` 根据数据字段的值对数据透视字段的项进行排名，而不是根据项标题进行排名。当 `cellName` 为 `null` 时，根据 `fieldSortedBy` 所标识数据字段的总计对项进行排名。
示例数据生成的地区总计为：`West` 为 `60`、`East` 为 `70`、`North` 为 `80`。因此，按总计降序排序会将 `North` 移至顶部。
使用以下步骤按总计对行字段进行排序：
1. 创建相同的示例数据透视表，将 `region` 放在行区域，并将 `sales` 作为唯一的数据字段。
2. 调用一次 `pivotTable.CalculateData()`，确保数据透视表主体已生成。
3. 调用 `regionField.SortBy(SortOrder.Descending, 0, null)`，以便使用索引为 `0` 的数据字段的总计对地区进行排名。
4. 再次调用 `pivotTable.CalculateData()`，并读取呈现的行标签。
5. 将工作簿另存为 `outputAutoSortByGrandTotal.xlsx`。
呈现的行从 `West`、`East`、`North` 变为如下所示的排序结果。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **按选定的行或列排序**
当 `cellName` 指定选定列或行中的某个单元格时，同一个三参数重载会根据该列或行的值对项进行排名。对于行字段，值列中的任意单元格均可使用，无论是主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会根据该单元格确定其所属列。对于列字段的值行也是如此。示例使用总计单元格。位于值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格）会抛出 `ArgumentOutOfRangeException`。
示例将 `quarter` 置于列区域。呈现的数据透视表从单元格 `E2` 开始，因此季度标题位于第 `3` 行，地区行位于第 `4` 至 `6` 行，总计行位于第 `7` 行。`G` 列包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定的列对行字段进行排序：
1. 创建示例数据透视表，将 `region` 放在行区域，将 `quarter` 放在列区域，并将 `sales` 放在数据区域。
2. 调用一次 `pivotTable.CalculateData()`，确保数据透视表主体已生成。
3. 调用 `regionField.SortBy(SortOrder.Descending, 0, "G7")`，根据 `Q2` 列的值对地区进行排名。
4. 再次调用 `pivotTable.CalculateData()`，并读取呈现的行标签。
5. 将工作簿另存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 列的值分别为：`East` 为 `60`、`North` 为 `50`、`West` 为 `20`，因此降序排序结果如下。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

列字段的排序方式相同，但选定单元格标识的是行。总计列为 `H` 列，`West` 位于第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中，`Q1` 的值为 `40`，`Q2` 的值为 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **获取自动排序设置**
`PivotField.SortSetting` 返回当前应用于该字段的自动排序配置，类型为 `PivotFieldSortSetting`。其成员指示字段的排序方式：
- `SortType` 返回 `SortOrder` 排序方向，例如 `Ascending` 或 `Descending`。新字段返回 `Natural`，这会使项保持源顺序。
- 当项按项标题排序时，`IsSortByLabels` 返回 `true`。
- `SortBy` 返回用于对项进行排名的数据字段的从零开始的索引；字段按标签排序时返回 `-1`。
- `Cell` 返回用于标识选定值列或值行的单元格名称；标签排序和总计排序均返回 `null`。
- 当项根据总计进行排名时，`LineTypeSortedBy` 返回 `GrandTotal`；当项根据选定的行或列进行排名时，返回 `Regular`。标签排序也报告为 `GrandTotal`，因此应使用 `IsSortByLabels` 区分这些模式。
- 对新字段，`IsSimpleSort` 返回 `true`，且应用 `SortBy` 方法后仍保持为 `true`。
该配置随数据透视表一同存储，保存并重新加载工作簿后仍然保留。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/net/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/net/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}