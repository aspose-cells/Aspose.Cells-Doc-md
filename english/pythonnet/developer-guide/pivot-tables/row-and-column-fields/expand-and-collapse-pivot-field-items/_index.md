---
title: Expand and Collapse Pivot Field Items
linktitle: Expand and Collapse
description: Learn how to expand or collapse pivot field items in an Excel pivot table, manage details for an entire pivot field, and control the expand/collapse drill buttons with Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, pivot table, expand, collapse, PivotItem, PivotField, show_drill, is_detail_hidden, Python, Excel pivot table
type: docs
weight: 100
url: /python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
A PivotTable with multiple fields in the row area displays an outline. In an outline that contains an outer `category` field and an inner `product` field, each category item contains the corresponding product items beneath it.
Aspose.Cells provides three separate controls for managing this outline:
- `PivotItem.is_detail_hidden` controls the expanded or collapsed state of an individual pivot item.
- `PivotField.show_all_details()` and `PivotField.hide_all_details()` control the details of every item in a field.
- `PivotTable.show_drill` controls whether the expand and collapse `+` and `-` buttons appear in the row-label area.
Item state and button visibility are separate concerns. Setting `show_drill` to `false` hides the drill buttons but does not expand or collapse any pivot items.

{{% alert color="primary" %}}
`PivotField.show_all_details()` and `PivotField.hide_all_details()` are parameterless methods and must be called on the intended `PivotField` instance.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that contains two or more fields in the row area, such as `category` and `product`, displays each outer category item with its inner product items underneath it.
- Large outlines can become difficult to scan. Collapsing selected items produces a summary-first report while allowing users to expand the relevant items when needed.
- Aspose.Cells supports item-level control through `PivotItem.is_detail_hidden`, field-wide control through `PivotField.show_all_details()` and `PivotField.hide_all_details()`, and drill-button visibility through `PivotTable.show_drill`.

## **Expand or Collapse a Single Pivot Item**
`PivotItem.is_detail_hidden` is a settable Boolean property. Set it to `true` to collapse an item and hide the rows contributed by the inner row field. Set it to `false` to expand the item and show those rows again.
The sample outline uses `category` as the outer row field and `product` as the inner row field. Retrieve the `fruit` item through the `PivotItemCollection` string indexer, for example `field.pivot_items["fruit"]`.
Use the following sequence to control an individual item:
1. Create the sample PivotTable with `sheet.pivot_tables.add("=A1:C6", 1, 4)` and use the returned `PivotTable` directly.
2. Add `category` to the row area first and `product` to the row area second. Add `amount` to the data area.
3. Obtain the `category` `PivotField` from the PivotTable’s row-field collection.
4. Set `field.pivot_items["fruit"].is_detail_hidden` to `true` to collapse only the `fruit` item.
5. Call `pivot_table.calculate_data()` to refresh the rendered PivotTable layout.
6. Read `field.pivot_items["fruit"].is_detail_hidden` again and verify that its value is `true`.
7. Save the workbook as `outputExpandCollapsePivotItem.xlsx`.
To expand the same item later, set its `is_detail_hidden` property to `false` and call `pivot_table.calculate_data()` again.
The expected layout before collapsing `fruit` is:
- `fruit` has a subtotal of `105` and displays `apple` with `50`, `banana` with `30`, and `cherry` with `25`.
- `vegetable` has a subtotal of `60` and displays `carrot` with `20` and `potato` with `40`.
- `Grand Total` is `165`.
After collapsing only `fruit`:
- The `fruit` child rows are hidden, and the `fruit` row shows `105`.
- `vegetable` remains expanded and shows `60`, with `carrot` showing `20` and `potato` showing `40`.
- `Grand Total` remains `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Expand or Collapse an Entire Pivot Field**
`PivotField.hide_all_details()` collapses all items in the selected field, while `PivotField.show_all_details()` expands all previously collapsed items in that field. Both methods take no arguments.
Apply the operation to the outer `category` field so that the inner `product` details beneath each category are affected. Call `pivot_table.calculate_data()` after each operation to refresh the rendered layout.
Use the following sequence to control an entire field:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Obtain the `category` `PivotField` from the row-field collection.
3. Call `category_field.hide_all_details()` with no arguments.
4. Call `pivot_table.calculate_data()`.
5. Confirm that only `fruit` with `105`, `vegetable` with `60`, and `Grand Total` with `165` remain.
6. Call `category_field.show_all_details()` with no arguments.
7. Call `pivot_table.calculate_data()` again.
8. Confirm that the complete outline is restored.
9. Save the workbook as `outputExpandCollapsePivotField.xlsx`.
The restored outline contains `fruit` with `105`, `apple` with `50`, `banana` with `30`, `cherry` with `25`, `vegetable` with `60`, `carrot` with `20`, `potato` with `40`, and `Grand Total` with `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Show or Hide the Expand/Collapse Buttons**
`PivotTable.show_drill` is a plain Boolean property with a default value of `true`. It corresponds to Excel’s **Show expand/collapse buttons** option in PivotTable Options.
Set `show_drill` to `false` to hide the `+` and `-` drill buttons next to row labels. The property is stored in the PivotTable definition as the `showDrill` attribute and survives saving and reloading the workbook.
`show_drill` only controls button visibility. It does not change which pivot items are expanded or collapsed. Do not confuse it with `enable_drilldown`, which controls double-click drill-through to the source rows rather than the display of outline expansion controls.
Use the following sequence to hide the buttons and verify that the setting is persisted:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Confirm that the new PivotTable’s `show_drill` value is `true`.
3. Set `pivot_table.show_drill` to `false` without changing `enable_drilldown`.
4. Call `pivot_table.calculate_data()` to refresh the PivotTable layout.
5. Save the workbook as `outputShowDrillButtons.xlsx`.
6. Reopen the saved workbook, inspect the first PivotTable on its first worksheet, and verify that `show_drill` remains `false`.
The `+` and `-` buttons no longer appear next to the row labels. The pivot items retain their existing expansion state. Because the sample does not explicitly collapse any items, its default expanded outline remains expanded.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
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
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/python-net/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/python-net/discrete-group-pivot-fields/)
- [Top 10 Show or Filter in Pivot Table](/cells/python-net/top-10-show-or-filter-in-pivot-table/)
- [Refresh Pivot Table](/cells/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}