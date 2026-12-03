---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何使用 Aspose.Cells for C++ 对 Excel 数据透视表中的数据透视字段进行自动排序（排序依据可以是标签、数据字段的总计或选定行或列的值），以及如何读回自动排序设置。
keywords: Aspose.Cells for C++, 数据透视表, 自动排序, PivotField, SortBy, SortOrder, SortSetting, 总计, C++, Excel 数据透视表
type: docs
weight: 110
url: /zh/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段中的项按源顺序排列。Aspose.Cells 可通过 `PivotField.SortBy` 方法自动对数据透视字段中的项进行排序；这些方法对应 Excel 数据透视表中的 **AutoSort** 选项：
- `PivotField.SortBy(SortOrder::Ascending)` 按各项的标题排序，即标签排序。
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` 按数据字段的值对项进行排名。将 `nullptr` 作为 `cellName` 参数传入，可按总计对项进行排名；也可传入值列或值行中单元格的名称，仅按所选列或行对项进行排名。
- `PivotField.GetSortSetting()` 读取已应用的自动排序配置，并以 `PivotFieldSortSetting` 对象返回。
`fieldSortedBy` 参数是用于对项进行排名的数据字段的零基索引，因此 `0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 提供 `SortOrder::Ascending`、`SortOrder::Descending` 和 `SortOrder::Natural`，其中 `Natural` 使项保持源顺序。
应用排序后，请调用 `PivotTable.CalculateData()`，以便生成的数据透视表区域反映新的项顺序。字段自身的 `PivotField.GetPivotItems()` 集合仍保持源顺序；只有生成的行和列会重新排序，因此以下示例读取数据透视表区域中显示的单元格。

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`、`PivotField.IsAscendSort()`、`PivotField.GetAutoSortField()` 和 `PivotField.GetNonAutoSortDefault()` 已弃用。双参数 `SortBy(SortOrder, int)` 重载和四参数 `SortBy(SortOrder, int, PivotLineType, String)` 重载也已弃用。请改用单参数和三参数 `SortBy` 方法，并使用 `PivotField.GetSortSetting()`。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出区域的数据透视表不便于浏览。按标签对行字段进行字母排序，可获得稳定、可预测的顺序。
- 将表现最佳的项排在最前面时，销售报告最易于阅读。按数据字段的总计对行字段进行降序排序，会将总计最高的项移至顶部。
- 当数据透视表将字段放在列区域中时，关注的排名通常只涉及某一行，例如某个季度或单个区域的数值。按选定的行或列排序，可按该特定行或列的值对项进行排名，而不是按总计排名。
- 重新打开已保存工作簿时，工作流可通过 `PivotField.GetSortSetting()` 验证现有的自动排序配置，而无需重新应用排序。

## **按标签排序**
`PivotField.SortBy(SortOrder::Ascending)` 按项标题对数据透视字段中的项进行排序。应用于行字段时，调用 `PivotTable.CalculateData()` 后，行标签将按字母升序排列。
示例数据包含三个区域，其源顺序并非按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.CalculateData()`，以生成数据透视表主体。
4. 在行字段上调用 `regionField.SortBy(SortOrder::Ascending)`。
5. 再次调用 `pivotTable.CalculateData()`，并读取显示的行标签。
6. 将工作簿另存为 `outputAutoSortByLabel.xlsx`。
显示的行将从源顺序 `West`、`East`、`North` 变为如下所示的字母顺序。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
如果字段已包含基于值的自动排序配置，单参数 `SortBy(SortOrder)` 调用只会更改该配置的排序方向；它不会将字段切换回标签排序。请检查 `PivotField.GetSortSetting().GetIsSortByLabels()` 以确认当前模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` 按数据字段的值（而非项标题）对数据透视字段中的项进行排名。当 `cellName` 为 `nullptr` 时，将根据 `fieldSortedBy` 标识的数据字段的总计对项进行排名。
示例数据生成的区域总计为：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计降序排序会将 `North` 移至顶部。
使用以下步骤按总计对行字段进行排序：
1. 创建相同的示例数据透视表，其中 `region` 位于行区域，`sales` 是唯一的数据字段。
2. 调用一次 `pivotTable.CalculateData()`，以生成数据透视表主体。
3. 调用 `regionField.SortBy(SortOrder::Descending, 0, nullptr)`，以便按索引为 `0` 的数据字段的总计对区域进行排名。
4. 再次调用 `pivotTable.CalculateData()`，并读取显示的行标签。
5. 将工作簿另存为 `outputAutoSortByGrandTotal.xlsx`。
显示的行将从 `West`、`East`、`North` 变为如下所示的排名。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **按选定的行或列排序**
当 `cellName` 指定某一列或行内的单元格时，三参数重载会按该选定列或行的值对项进行排名。对于行字段，值列中的任意单元格均适用，无论它是主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会根据该单元格确定其所属列；对于列字段的值行同样如此。这些示例使用总计单元格。值列之外的单元格，例如行标签单元格或数据透视表区域之外的单元格，会引发 `ArgumentOutOfRangeException`。
本示例将 `quarter` 放在列区域。生成的数据透视表从单元格 `E2` 开始，因此季度标题位于第 `3` 行，区域行占据第 `4` 至 `6` 行，总计行位于第 `7` 行。列 `G` 包含 `Q2` 的值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定列对行字段进行排序：
1. 创建示例数据透视表，其中 `region` 位于行区域，`quarter` 位于列区域，`sales` 位于数据区域。
2. 调用一次 `pivotTable.CalculateData()`，以生成数据透视表主体。
3. 调用 `regionField.SortBy(SortOrder::Descending, 0, "G7")`，按 `Q2` 列的值对区域进行排名。
4. 再次调用 `pivotTable.CalculateData()`，并读取显示的行标签。
5. 将工作簿另存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 的值分别为：`East` 为 `60`，`North` 为 `50`，`West` 为 `20`，因此降序排序会生成如下顺序。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

列字段的排序方式相同，只是选定单元格用于标识某一行。总计位于 `H` 列，而 `West` 位于第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中 `Q1` 的值为 `40`，`Q2` 的值为 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **获取自动排序设置**
`PivotField.GetSortSetting()` 以 `PivotFieldSortSetting` 对象形式返回当前应用于该字段的自动排序配置。其成员用于说明字段的排序方式：
- `GetSortType()` 返回 `SortOrder` 排序方向，例如 `SortOrder::Ascending` 或 `SortOrder::Descending`。新字段返回 `SortOrder::Natural`，使项保持源顺序。
- 当项按标题排序时，`GetIsSortByLabels()` 返回 `true`。
- `GetSortBy()` 返回用于对项进行排名的数据字段的零基索引；当字段按标签排序时返回 `-1`。
- `GetCell()` 返回标识选定值列或行的单元格名称；按标签排序和按总计排序时返回 `nullptr`。
- 当项按总计排名时，`GetLineTypeSortedBy()` 返回 `PivotLineType::GrandTotal`；当项按选定行或列排名时返回 `PivotLineType::Regular`。标签排序同样返回 `PivotLineType::GrandTotal`，因此可使用 `GetIsSortByLabels()` 区分这些模式。
- `GetIsSimpleSort()` 对新字段返回 `true`，并在应用 `SortBy` 方法后仍保持为 `true`。
该配置随数据透视表一并存储，并在保存及重新加载工作簿后仍然保留。

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/cpp/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/cpp/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}