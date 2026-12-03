---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for Python via .NET 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视表字段的明细，以及控制展开/折叠钻取按钮的显示。
keywords: Aspose.Cells, Python via .NET, 数据透视表, 展开, 折叠, PivotItem, PivotField, show_drill, is_detail_hidden, Python, Excel 数据透视表
type: docs
weight: 100
url: /zh/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
在行区域中包含多个字段的数据透视表会显示大纲结构。在包含外层 `category` 字段和内层 `product` 字段的大纲结构中，每个类别项下方都会显示相应的产品项。
Aspose.Cells 提供了三种相互独立的控件来管理此大纲结构：
- `PivotItem.is_detail_hidden` 控制单个数据透视表项处于展开还是折叠状态。
- `PivotField.show_all_details()` 和 `PivotField.hide_all_details()` 控制字段中所有项的明细显示状态。
- `PivotTable.show_drill` 控制行标签区域中是否显示展开和折叠 `+` 与 `-` 按钮。
项的状态与按钮的可见性是两个彼此独立的问题。将 `show_drill` 设置为 `false` 会隐藏钻取按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.show_all_details()` 和 `PivotField.hide_all_details()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 在行区域中包含两个或更多字段（例如 `category` 和 `product`）的数据透视表，会在每个外层类别项下方显示相应的内层产品项。
- 大型大纲结构可能难以快速浏览。折叠选定项可生成以汇总信息为主的报告，同时允许用户按需展开相关项。
- Aspose.Cells 支持通过 `PivotItem.is_detail_hidden` 对单个项进行控制，通过 `PivotField.show_all_details()` 和 `PivotField.hide_all_details()` 对整个字段进行控制，以及通过 `PivotTable.show_drill` 控制钻取按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.is_detail_hidden` 是一个可赋值的布尔属性。将其设置为 `true` 可折叠某个项，并隐藏内层行字段对应的明细行；将其设置为 `false` 可展开该项，并重新显示这些行。
示例中的大纲结构使用 `category` 作为外层行字段，使用 `product` 作为内层行字段。通过 `PivotItemCollection` 的字符串索引器获取 `fruit` 项，例如 `field.pivot_items["fruit"]`。
使用以下步骤控制单个项：
1. 使用 `sheet.pivot_tables.add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 依次将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
3. 从数据透视表的行字段集合中获取 `category` 对应的 `PivotField`。
4. 将 `field.pivot_items["fruit"].is_detail_hidden` 设置为 `true`，仅折叠 `fruit` 项。
5. 调用 `pivot_table.calculate_data()`，刷新数据透视表的显示布局。
6. 再次读取 `field.pivot_items["fruit"].is_detail_hidden`，并确认其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
若要稍后展开同一个项，将其 `is_detail_hidden` 属性设置为 `false`，并再次调用 `pivot_table.calculate_data()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（`50`）、`banana`（`30`）和 `cherry`（`25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（`20`）和 `potato`（`40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开状态并显示 `60`，其下的 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 保持为 `165`。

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

## **展开或折叠整个数据透视表字段**
`PivotField.hide_all_details()` 会折叠所选字段中的所有项，而 `PivotField.show_all_details()` 会展开该字段中先前已折叠的所有项。这两个方法均不接受参数。
将此操作应用于外层 `category` 字段，以便每个类别下方的内层 `product` 明细随之隐藏或显示。每次操作后调用 `pivot_table.calculate_data()`，以刷新数据透视表的显示布局。
使用以下步骤控制整个字段：
1. 创建同一个示例数据透视表，在行区域中依次添加 `category` 和 `product`，并在数据区域中添加 `amount`。
2. 从行字段集合中获取 `category` 对应的 `PivotField`。
3. 调用 `category_field.hide_all_details()`，不传入任何参数。
4. 调用 `pivot_table.calculate_data()`。
5. 确认仅剩 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用 `category_field.show_all_details()`，不传入任何参数。
7. 再次调用 `pivot_table.calculate_data()`。
8. 确认完整的大纲结构已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲结构包含 `fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）和 `Grand Total`（`165`）。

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

## **显示或隐藏展开/折叠按钮**
`PivotTable.show_drill` 是一个常规布尔属性，默认值为 `true`。它对应于 Excel 的数据透视表选项中的 **“显示展开/折叠按钮”** 选项。
将 `show_drill` 设置为 `false`，可隐藏行标签旁的 `+` 和 `-` 钻取按钮。该属性以 `showDrill` 属性形式存储在数据透视表定义中，并且在保存并重新加载工作簿后仍然有效。
`show_drill` 仅控制按钮的可见性，不会更改哪些数据透视表项处于展开或折叠状态。不要将其与 `enable_drilldown` 混淆，后者控制双击下钻到源行的行为，而不是大纲结构展开控件的显示。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建同一个示例数据透视表，在行区域中依次添加 `category` 和 `product`，并在数据区域中添加 `amount`。
2. 确认新数据透视表的 `show_drill` 值为 `true`。
3. 将 `pivot_table.show_drill` 设置为 `false`，且不更改 `enable_drilldown`。
4. 调用 `pivot_table.calculate_data()`，以刷新数据透视表的显示布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开保存的工作簿，检查第一个工作表中的第一个数据透视表，并确认 `show_drill` 仍为 `false`。
设置后，`+` 和 `-` 按钮不再显示在行标签旁。数据透视表项保持原有的展开或折叠状态。由于示例未显式折叠任何项，其默认展开的大纲结构仍保持展开。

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

## **相关文章**
- [对数据透视表中的字段进行分组](/cells/zh/python-net/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/python-net/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/python-net/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}