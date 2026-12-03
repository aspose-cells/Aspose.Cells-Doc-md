---
title: Manual Sort Pivot Field
linktitle: Manual Sort Pivot Field
description: Manually sort PivotTable field items in Aspose.Cells for C++ using relative moves, absolute positions, item swaps, and parent-node moves.
keywords: Aspose.Cells, C++, pivot table, pivot field, manual sort, pivot items, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel allows users to drag the items of a PivotTable field to any position. The resulting custom order can differ from both the source-data order and an alphabetical order.
Aspose.Cells for C++ 26.11 provides several current APIs for establishing a manual item order:
- `PivotItem.Move(int32_t offset)` moves an item up or down by a relative number of positions.
- `PivotItem.GetPosition()` and `PivotItem.SetPosition(int32_t)` read and write the zero-based position of an item within its field.
- `PivotItemCollection.SwapItem(int index1, int index2)` exchanges two items at their current positions.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` moves an item within its parent node when multiple fields are nested in the row or column area.
Field items are accessed through the field's `PivotItems` collection. For example, `productField.GetPivotItems().Get(u"cherry")` returns the `cherry` item of the `product` field.
A manual order is honored while the field is not automatically sorted. Changing the item order updates the PivotTable's item collection. The rendered PivotTable rows display the new order after `PivotTable.CalculateData()` is called.

{{% alert color="primary" %}}
The following members are obsolete and must not be used for new code:
- `PivotItem.GetPositionInSameParentNode()` is obsolete. Use `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` to move an item within its parent node.
- `PivotItem.Move(int32_t offset, bool isSameParent)` is obsolete. Use the current one-argument `PivotItem.Move(int32_t)` for all other moves and `PivotTable.MoveItem(...)` for moves within a parent node.
- `PivotItem.GetIndex()` is obsolete. Use `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` is obsolete. Use `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Possible Usage Scenarios**
- A status or priority field reads best in a business order such as **High, Medium, Low**, which is neither alphabetical nor the source-data order.
- A report must follow a fixed company sequence, such as sales territories or months in fiscal-year order.
- Only one item is misplaced, such as a new item that belongs at the top or end, and moving that item is more efficient than sorting the whole field.
- Two fields are nested in the row area, and the items of the inner field need a different order within one of the outer groups.

## **Move an Item by a Relative Offset**
`PivotItem.Move(int32_t offset)` changes an item's position relative to its current position:
- A negative offset moves the item up.
- A positive offset moves the item down.
- An offset of `0` leaves the item in its current position.
- If an offset would move the item beyond the first or last position, the item stops at that boundary instead of throwing an exception.
All examples use the following source data. Each example is a standalone complete program that includes `Aspose.Cells.h` and uses the single `Aspose::Cells` namespace, recreates the source data, creates its own workbook and PivotTable, and does not depend on another example.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Use the following steps to move items by a relative offset:
1. Create a workbook and populate cells `A1:C6` with the common sample data.
2. Create a PivotTable directly by assigning the result of `worksheet.PivotTables.Add("=A1:C6", 1, 4)` to a `PivotTable` variable.
3. Use `AddFieldToArea` to add `product` to the row area and `amount` to the data area, and then call `PivotTable.CalculateData()`.
4. Obtain the product field through `pivotTable.GetRowFields().Get(0)`.
5. Move `cherry` to the top with `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Move `banana` down by two positions with `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Call `PivotTable.CalculateData()` again and read the rendered row labels from the PivotTable range.
8. Print the rendered labels and `productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. Save the workbook as `outputManualSortByMove.xlsx`.
The rendered item order is `cherry apple carrot potato banana`. The zero-based position of `banana` is `4`.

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

## **Set the Absolute Position of an Item**
`PivotItem.GetPosition()` and `PivotItem.SetPosition(int32_t)` read and write an item's zero-based position among all items of its field. Setting a position moves the item to that position, and the items between its old and new positions shift by one.
A value below `0` is treated as the first position. A value beyond the last valid position is treated as the last position.
`PivotField.Items` lists item captions in their current order. `PivotField.OriginalItems` preserves the source-data order, allowing the current and original sequences to be compared.
Use the following steps to set absolute item positions:
1. Create the workbook, populate the common sample data, and create the PivotTable.
2. Use `AddFieldToArea` to add `product` to the row area and `amount` to the data area, and then calculate the PivotTable.
3. Get the product field and its `cherry` item.
4. Read and print the initial position of `cherry`, which is `4`.
5. Move `cherry` to the first position with `cherry.SetPosition(0)`.
6. Move `apple` to the last position with `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Call `PivotTable.CalculateData()`.
8. Print the current item order and the original source order.
9. Print the final position of `cherry`.
10. Save the workbook as `outputManualSortByPosition.xlsx`.
The current item order is `cherry banana carrot potato apple`. The original source order remains `apple banana carrot potato cherry`, and the final position of `cherry` is `0`.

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

## **Swap Two Items**
`PivotItemCollection.SwapItem(int index1, int index2)` exchanges two items in one call. It is the only overload of `SwapItem`.
Both arguments are zero-based positions in the field's current order. They do not refer to indexes in the original source data. An index outside the collection causes an Aspose exception that is not derived from `std::exception`. Supplying the same index twice leaves the order unchanged.
Use the following steps to swap PivotTable items:
1. Create the workbook, populate the common sample data, and create the PivotTable with `product` in the row area and `amount` in the data area.
2. Calculate the PivotTable and obtain `productField.GetPivotItems()` as a `PivotItemCollection`.
3. Swap positions `0` and `4`.
4. Swap positions `1` and `3`.
5. Call `PivotTable.CalculateData()` and read the rendered row labels.
6. Print the rendered labels.
7. Save the workbook as `outputManualSortBySwap.xlsx`.
The final rendered order is `cherry potato carrot banana apple`.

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

## **Move an Item Inside Its Parent Node**
When multiple fields are nested in the row or column area, each item of an inner field belongs to the parent item displayed above it. `PivotItem.Move(int32_t)` and `PivotItem.GetPosition()` count positions across all items of the field, regardless of parent node. Consequently, a relative offset of `1` can skip items belonging to another node.
Use `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` to order items within a parent node:
- `region` identifies the field area and is either `PivotFieldType::Row` or `PivotFieldType::Column`.
- `nodes` is the path of item captions from the outer item down to the item being moved.
- A path such as `fruit`, `cherry` identifies `cherry` within the `fruit` node.
- A path containing one caption addresses an item of the outer field.
- When `absolute` is `true`, `offset` is the target position within the node: `0` is the first position, a negative value is the last position, and a value beyond the last sibling stops at the last position.
- When `absolute` is `false`, `offset` is a relative number of positions. A negative value moves the item up.
- The item never leaves its parent node.
- An offset or target position beyond the first or last sibling stops at that boundary.
- If the path does not identify an item of the specified field, the order remains unchanged.
`PivotTable.MoveItem` is the only overload of this method.
Use the following steps to reorder items within nested row-field nodes:
1. Create the workbook and populate the common sample data in `A1:C6`.
2. Create the PivotTable with `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Use `AddFieldToArea` to add `category` and then `product` to the row area, and add `amount` to the data area.
4. Call `PivotTable.CalculateData()`.
5. Move `cherry` to the first position inside the `fruit` node with `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Move `potato` up one position inside the `vegetable` node with `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Move the `vegetable` outer node itself to the top with `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Call `PivotTable.CalculateData()` and read the rendered row labels.
9. Print the rendered labels.
10. Save the workbook as `outputManualSortInNode.xlsx`.
11. Reload that workbook with `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Obtain the reloaded PivotTable, call `CalculateData()`, read the labels again, and print them to demonstrate that the manual order survives saving and reloading.
The rendered label sequence before and after reloading is `vegetable potato carrot fruit cherry apple banana`.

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
A manual order applies while the field is not automatically sorted. Calling `PivotField.SortBy(SortOrder::Ascending)` or `PivotField.SortBy(SortOrder::Descending)` overrides the manual order. Calling `PivotField.SortBy(SortOrder::Natural)` switches back to the manual order.
Column fields use the same `PivotTable.MoveItem` calls as row fields. For example, `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` moves `Q2` before the item that precedes it.
{{% /alert %}}

## **Related Articles**
- [Auto Sort Pivot Field](/cells/cpp/auto-sort-pivot-field/)
- [Group Pivot Fields in the Pivot Table](/cells/cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/cpp/discrete-group-pivot-fields/)
- [Expand and Collapse Pivot Field Items](/cells/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}