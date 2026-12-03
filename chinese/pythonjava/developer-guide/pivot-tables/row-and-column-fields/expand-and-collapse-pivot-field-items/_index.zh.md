---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for Python via Java 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视字段的明细，以及控制展开/折叠按钮。
keywords: Aspose.Cells, Aspose.Cells for Python via Java, 数据透视表, 展开, 折叠, PivotItem, PivotField, showDrill, isDetailHidden, Python, Excel 数据透视表
type: docs
weight: 100
url: /zh/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
在行区域中包含多个字段的数据透视表会显示大纲。在包含外层 `category` 字段和内层 `product` 字段的大纲中，每个类别项下方都会显示相应的产品项。
Aspose.Cells 提供三个独立的控件来管理此大纲：
- `PivotItem.isDetailHidden()` 和 `PivotItem.setDetailHidden()` 用于控制单个数据透视表项的展开或折叠状态。
- `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 用于控制字段中所有项的明细。
- `PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill()` 用于控制行标签区域中是否显示展开和折叠 `+` 与 `-` 按钮。
项的状态与按钮的可见性彼此独立。将展开/折叠按钮的设置值设为 `False` 会隐藏这些按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 当数据透视表的行区域包含两个或多个字段（例如 `category` 和 `product`）时，每个外层类别项下方都会显示其内层产品项。
- 大型大纲可能难以快速浏览。折叠选定项可生成以汇总信息为主的报表，同时允许用户按需展开相关项。
- Aspose.Cells 支持通过 `PivotItem.isDetailHidden()` 和 `PivotItem.setDetailHidden()` 控制单个项，通过 `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 控制整个字段，以及通过 `PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill()` 控制展开/折叠按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.isDetailHidden()` 用于判断单个数据透视表项是展开还是折叠，`PivotItem.setDetailHidden()` 用于更新其状态。传入 `True` 可折叠某个项并隐藏内层行字段生成的行。传入 `False` 可展开该项并再次显示这些行。
示例大纲使用 `category` 作为外层行字段，并使用 `product` 作为内层行字段。通过 `PivotItemCollection` 获取 `fruit` 项，例如 `field.getPivotItems().get("fruit")`。
使用以下步骤控制单个项：
1. 使用 `sheet.getPivotTables().add("=A1:C6", 1, 4)` 创建示例 `PivotTable`，并直接使用返回的 `PivotTable`。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 从 `PivotTable` 的行字段集合中获取 `category` 对应的 `PivotField`。
4. 调用 `field.getPivotItems().get("fruit").setDetailHidden(True)`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.calculateData()`，刷新 `PivotTable` 的呈现布局。
6. 再次调用 `field.getPivotItems().get("fruit").isDetailHidden()`，并确认其值为 `True`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
若要稍后展开同一项，请调用 `field.getPivotItems().get("fruit").setDetailHidden(False)`，然后再次调用 `pivotTable.calculateData()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（`50`）、`banana`（`30`）和 `cherry`（`25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（`20`）和 `potato`（`40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开状态并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 仍为 `165`。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **展开或折叠整个数据透视表字段**
`PivotField.hideAllDetails()` 会折叠所选字段中的所有项，而 `PivotField.showAllDetails()` 会展开该字段中先前已折叠的所有项。这两个方法均不接收参数。
将此操作应用于外层 `category` 字段，使每个类别下方的内层 `product` 明细随之折叠或展开。每次操作后调用 `pivotTable.calculateData()`，以刷新呈现的布局。
使用以下步骤控制整个字段：
1. 创建相同的示例 `PivotTable`，按此顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 从行字段集合中获取 `category` 对应的 `PivotField`。
3. 调用 `categoryField.hideAllDetails()`，且不传入参数。
4. 调用 `pivotTable.calculateData()`。
5. 确认此时仅剩 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用 `categoryField.showAllDetails()`，且不传入参数。
7. 再次调用 `pivotTable.calculateData()`。
8. 确认完整的大纲已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲包含 `fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）和 `Grand Total`（`165`）。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **显示或隐藏展开/折叠按钮**
`PivotTable` 通过 `getShowDrill()` 和 `setShowDrill()` 将展开/折叠按钮的设置公开为普通布尔值，默认值为 `True`。它对应于 Excel“数据透视表选项”中的 **“显示展开/折叠按钮”** 选项。
调用 `pivotTable.setShowDrill(False)` 可隐藏行标签旁的 `+` 和 `-` 展开/折叠按钮。该设置以 `showDrill` 属性存储在数据透视表定义中，保存并重新加载工作簿后仍会保留。
展开/折叠按钮设置仅控制按钮的可见性，不会改变数据透视表项的展开或折叠状态。请勿将其与 `PivotTable.getEnableDrilldown()` 和 `PivotTable.setEnableDrilldown()` 混淆，后两者控制双击后钻取到源行，而不是大纲展开控件的显示。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建相同的示例 `PivotTable`，按此顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 确认新创建的 `PivotTable` 的 `pivotTable.getShowDrill()` 返回 `True`。
3. 调用 `pivotTable.setShowDrill(False)`，但不更改 `getEnableDrilldown()` 和 `setEnableDrilldown()` 所公开的钻取设置。
4. 调用 `pivotTable.calculateData()`，刷新数据透视表布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开已保存的工作簿，检查其第一个工作表上的第一个数据透视表，并确认 `pivotTable.getShowDrill()` 仍返回 `False`。
`+` 和 `-` 按钮不再显示在行标签旁。数据透视表项保持现有的展开/折叠状态。由于示例未显式折叠任何项，因此默认的大纲仍保持展开状态。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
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
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **相关文章**
- [对数据透视表中的透视字段进行分组](/cells/zh/python-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/python-java/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/python-java/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}