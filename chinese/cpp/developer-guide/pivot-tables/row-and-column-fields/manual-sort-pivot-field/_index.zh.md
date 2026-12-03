---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 使用相对移动、绝对位置、项交换和父节点移动，在 Aspose.Cells for C++ 中手动对 PivotTable 字段项进行排序。
keywords: Aspose.Cells, C++, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /zh/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动到任意位置。得到的自定义顺序可能既不同于源数据的顺序，也不同于字母顺序。
Aspose.Cells for C++ 26.11 提供了多种用于建立手动项顺序的当前 API：
- `PivotItem.Move(int32_t offset)` 通过相对位置数将项向上或向下移动。
- `PivotItem.GetPosition()` 和 `PivotItem.SetPosition(int32_t)` 读取和写入该项在其字段内的零基位置。
- `PivotItemCollection.SwapItem(int index1, int index2)` 在当前的位置交换两个项。
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` 当多个字段嵌套在行或列区域时，将项在其父节点内移动。
字段项可通过字段的 `PivotItems` 集合访问。例如，`productField.GetPivotItems().Get(u"cherry")` 返回 `product` 字段的 `cherry` 项。
只要字段未自动排序，手动顺序将被保留。更改项顺序会更新 PivotTable 的项集合。调用 `PivotTable.CalculateData()` 后，呈现的 PivotTable 行会显示新的顺序。

{{% alert color="primary" %}}
以下成员已过时，不能在新代码中使用：
- `PivotItem.GetPositionInSameParentNode()` 已过时。使用 `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` 在其父节点内移动项。
- `PivotItem.Move(int32_t offset, bool isSameParent)` 已过时。对于其他移动，请使用当前的一参数 `PivotItem.Move(int32_t)`；在父节点内移动，请使用 `PivotTable.MoveItem(...)`。
- `PivotItem.GetIndex()` 已过时。请使用 `PivotItem.GetPosition()`。
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` 已过时。请使用 `PivotItemCollection.SwapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段最好使用业务顺序，例如 **高、中、低**，该顺序既非按字母顺序也非源数据顺序。
- 报表必须遵循固定的公司顺序，例如销售地区或财年月份顺序。
- 仅有单个项位置错误，例如新项应位于顶部或末尾，移动该项比对整个字段进行排序更高效。
- 两个字段嵌套在行区域中，内部字段的项需要在外部某个分组内有不同的顺序。

## **通过相对偏移移动项**
`PivotItem.Move(int32_t offset)` 根据相对当前位置更改项的位置：
- 负数偏移会将项向上移动。
- 正数偏移会将项向下移动。
- 偏移为 `0` 时，项保持在当前位置。
- 如果偏移会将项移动到首位或末位之外，项将在该边界处停止，而不会抛出异常。
所有示例均使用以下源数据。每个示例都是独立完整的程序，包含 `Aspose.Cells.h` 并使用唯一的 `Aspose::Cells` 命名空间，重新创建源数据，创建自己的工作簿和 PivotTable，且不依赖其他示例。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
使用以下步骤通过相对偏移移动项：
1. 创建工作簿并使用公共示例数据填充单元格 `A1:C6`。
2. 通过将 `worksheet.PivotTables.Add("=A1:C6", 1, 4)` 的返回值赋给 `PivotTable` 变量，直接创建 PivotTable。
3. 使用 `AddFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后调用 `PivotTable.CalculateData()`。
4. 通过 `pivotTable.GetRowFields().Get(0)` 获取 `product` 字段。
5. 使用 `productField.GetPivotItems().Get(u"cherry").Move(-4)` 将 `cherry` 移动到顶部。
6. 使用 `productField.GetPivotItems().Get(u"banana").Move(2)` 将 `banana` 向下移动两个位置。
7. 再次调用 `PivotTable.CalculateData()`，并从 PivotTable 区域读取呈现的行标签。
8. 打印呈现的标签以及 `productField.GetPivotItems().Get(u"banana").GetPosition()`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现后的项顺序为 `cherry apple carrot potato banana`。`banana` 的零基位置为 `4`。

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
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **设置项的绝对位置**
`PivotItem.GetPosition()` 和 `PivotItem.SetPosition(int32_t)` 读取和写入项在其字段中所有项的零基位置。设置位置会将项移动到该位置，旧位置与新位置之间的项会向后（或向前）移动一个位置。
小于 `0` 的值视为第一位置。超过最后有效位置的值视为最后位置。
`PivotField.Items` 按当前顺序列出项标题。`PivotField.OriginalItems` 保留源数据顺序，便于比较当前序列与原始序列。
使用以下步骤设置项的绝对位置：
1. 创建工作簿，填充公共示例数据，并创建 PivotTable。
2. 使用 `AddFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后计算 PivotTable。
3. 获取 `product` 字段及其 `cherry` 项。
4. 读取并打印 `cherry` 的初始位置，值为 `4`。
5. 使用 `cherry.SetPosition(0)` 将 `cherry` 移动到第一位置。
6. 使用 `productField.GetPivotItems().Get(u"apple").SetPosition(4)` 将 `apple` 移动到最后位置。
7. 调用 `PivotTable.CalculateData()`。
8. 打印当前项顺序和原始源顺序。
9. 打印 `cherry` 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序保持为 `apple banana carrot potato cherry`，`cherry` 的最终位置为 `0`。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **交换两个项**
`PivotItemCollection.SwapItem(int index1, int index2)` 在一次调用中交换两个项。它是 `SwapItem` 唯一的重载。
两个参数都是字段当前顺序中的零基位置。它们不指向原始源数据中的索引。索引超出集合范围会导致 Aspose 异常，该异常不继承自 `std::exception`。提供相同的索引两次时，顺序保持不变。
使用以下步骤交换 PivotTable 项：
1. 创建工作簿，填充公共示例数据，并使用 `product` 为行字段、`amount` 为数据字段创建 PivotTable。
2. 计算 PivotTable，并将 `productField.GetPivotItems()` 获取为 `PivotItemCollection`。
3. 交换位置 `0` 与 `4`。
4. 交换位置 `1` 与 `3`。
5. 调用 `PivotTable.CalculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现的顺序为 `cherry potato carrot banana apple`。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **在父节点内部移动项**
当多个字段嵌套在行或列区域时，内部字段的每个项都属于显示在其上方的父项。`PivotItem.Move(int32_t)` 和 `PivotItem.GetPosition()` 在整个字段的所有项中计数位置，不考虑父节点。因此，`1` 的相对偏移可能会跳过属于其他节点的项。
使用 `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` 可在父节点内部对项进行排序：
- `region` 标识字段区域，可为 `PivotFieldType::Row` 或 `PivotFieldType::Column`。
- `nodes` 是从外部项到待移动项的标题路径。
- 如 `fruit`, `cherry` 的路径标识 `fruit` 节点下的 `cherry` 项。
- 包含单个标题的路径指向外部字段的项。
- 当 `absolute` 为 `true` 时，`offset` 表示节点内的目标位置：`0` 为第一位置，负值表示最后位置，超过最后同级项的值会停在最后位置。
- 当 `absolute` 为 `false` 时，`offset` 为相对位置数。负值会将项向上移动。
- 项永远不会离开其父节点。
- 偏移或目标位置超出首个或最后一个同级项时，会停在该边界。
- 如果路径未能标识指定字段的项，则顺序保持不变。
`PivotTable.MoveItem` 是此方法唯一的重载。
使用以下步骤在嵌套的行字段节点内重新排序项：
1. 创建工作簿，并在 `A1:C6` 中填充公共示例数据。
2. 使用 `worksheet.PivotTables.Add("=A1:C6", 1, 4)` 创建 PivotTable。
3. 使用 `AddFieldToArea` 将 `category` 和随后 `product` 添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `PivotTable.CalculateData()`。
5. 使用 `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` 将 `cherry` 移动到 `fruit` 节点内的第一位置。
6. 使用 `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)` 将 `potato` 在 `vegetable` 节点内上移一个位置。
7. 使用 `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)` 将外部 `vegetable` 节点本身移至顶部。
8. 调用 `PivotTable.CalculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `Workbook workbook("outputManualSortInNode.xlsx")` 重新加载该工作簿。
12. 获取重新加载的 PivotTable，调用 `CalculateData()`，再次读取标签并打印，以演示手动顺序在保存和重新加载后仍然保留。
重新加载前后的呈现标签顺序为 `vegetable potato carrot fruit cherry apple banana`。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
手动顺序在字段未自动排序时生效。调用 `PivotField.SortBy(SortOrder::Ascending)` 或 `PivotField.SortBy(SortOrder::Descending)` 会覆盖手动顺序。调用 `PivotField.SortBy(SortOrder::Natural)` 则切换回手动顺序。
列字段使用与行字段相同的 `PivotTable.MoveItem` 调用。例如，`PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` 将 `Q2` 移动到其前面的项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/cpp/auto-sort-pivot-field/)
- [在数据透视表中分组 数据透视字段](/cells/zh/cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/cpp/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}