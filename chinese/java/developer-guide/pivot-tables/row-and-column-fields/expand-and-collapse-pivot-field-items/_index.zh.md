---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for Java 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个字段中所有项的明细，以及控制展开/折叠按钮的显示。
keywords: Aspose.Cells, Java, 数据透视表, 展开, 折叠, PivotItem, PivotField, showDrill, isDetailHidden, Excel 数据透视表
type: docs
weight: 100
url: /zh/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
在行区域中包含多个字段的数据透视表会显示大纲。在包含外层 `category` 字段和内层 `product` 字段的大纲中，每个类别项下方都显示相应的产品项。
Aspose.Cells 提供三个相互独立的控件来管理此大纲：
- `PivotItem.isDetailHidden()` 和 `PivotItem.setDetailHidden(boolean)` 用于控制单个数据透视表项的展开或折叠状态。
- `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 用于控制字段中所有项的明细显示。
- `PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill(boolean)` 用于控制行标签区域中是否显示展开/折叠 `+` 和 `-` 按钮。
项状态与按钮可见性是相互独立的两个方面。调用 `pivotTable.setShowDrill(false)` 会隐藏展开/折叠按钮，但不会展开或折叠任何数据透视表项。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 在行区域中包含两个或更多字段（例如 `category` 和 `product`）的数据透视表，会在每个外层类别项下方显示对应的内层产品项。
- 大型大纲可能难以快速浏览。折叠选定项可生成以汇总信息为主的报告，同时允许用户在需要时展开相关项。
- Aspose.Cells 支持对单个项进行控制（`PivotItem.isDetailHidden()` 和 `PivotItem.setDetailHidden(boolean)`）、对整个字段进行控制（`PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()`），以及控制展开/折叠按钮的可见性（`PivotTable.getShowDrill()` 和 `PivotTable.setShowDrill(boolean)`）。

## **展开或折叠单个数据透视表项**
`PivotItem.isDetailHidden()` 返回数据透视表项的展开或折叠状态，而 `PivotItem.setDetailHidden(boolean)` 用于更改该状态。将值设置为 `true` 可折叠该项，并隐藏内层行字段所贡献的行；将其设置为 `false` 可展开该项，并再次显示这些行。
示例大纲使用 `category` 作为外层行字段，使用 `product` 作为内层行字段。通过 `PivotItemCollection` 的字符串索引器获取 `fruit` 项，例如 `field.getPivotItems().get("fruit")`。
使用以下步骤控制单个数据透视表项：
1. 使用 `sheet.getPivotTables().add("=A1:C6", 1, 4)` 创建示例 `PivotTable`，并直接使用返回的 `PivotTable` 实例。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 从 `PivotTable` 的行字段集合中获取 `category` 对应的 `PivotField`。
4. 调用 `field.getPivotItems().get("fruit").setDetailHidden(true)`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.calculateData()`，刷新 `PivotTable` 的显示布局。
6. 再次读取 `field.getPivotItems().get("fruit").isDetailHidden()`，并验证其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
若要在稍后展开同一项，请调用 `field.getPivotItems().get("fruit").setDetailHidden(false)`，并再次调用 `pivotTable.calculateData()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（值为 `50`）、`banana`（值为 `30`）和 `cherry`（值为 `25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（值为 `20`）和 `potato`（值为 `40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 保持为 `165`。

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **展开或折叠整个数据透视表字段**
`PivotField.hideAllDetails()` 会折叠所选字段中的所有项，而 `PivotField.showAllDetails()` 会展开该字段中先前折叠的所有项。两个方法均不接受参数。
将此操作应用于外层 `category` 字段，使每个类别下方的内层 `product` 明细也受到影响。每次操作后调用 `pivotTable.calculateData()`，以刷新显示布局。
使用以下步骤控制整个字段：
1. 创建上述示例 `PivotTable`，依次将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 从行字段集合中获取 `category` 对应的 `PivotField`。
3. 调用不带参数的 `categoryField.hideAllDetails()`。
4. 调用 `pivotTable.calculateData()`。
5. 确认仅剩 `fruit`（值为 `105`）、`vegetable`（值为 `60`）和 `Grand Total`（值为 `165`）。
6. 调用不带参数的 `categoryField.showAllDetails()`。
7. 再次调用 `pivotTable.calculateData()`。
8. 确认完整的大纲已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲包含 `fruit`（值为 `105`）、`apple`（值为 `50`）、`banana`（值为 `30`）、`cherry`（值为 `25`）、`vegetable`（值为 `60`）、`carrot`（值为 `20`）、`potato`（值为 `40`）以及 `Grand Total`（值为 `165`）。

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **显示或隐藏展开/折叠按钮**
`PivotTable.getShowDrill()` 返回展开/折叠按钮的可见性设置，默认值为 `true`。该设置对应于 Excel 数据透视表选项中的 **显示展开/折叠按钮** 选项。
调用 `pivotTable.setShowDrill(false)` 可隐藏行标签旁的 `+` 和 `-` 展开/折叠按钮。该设置以 `showDrill` 属性存储在 `PivotTable` 定义中，并且在保存并重新加载工作簿后仍会保留。
展开/折叠按钮设置仅控制按钮的可见性，不会改变哪些数据透视表项处于展开或折叠状态。不要将其与 `PivotTable.getEnableDrilldown()` 和 `PivotTable.setEnableDrilldown(boolean)` 混淆；后两者控制双击时能否下钻到源行，而不是控制大纲展开/折叠控件的显示。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建上述示例 `PivotTable`，依次将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 对于新创建的 `PivotTable`，确认 `pivotTable.getShowDrill()` 返回 `true`。
3. 调用 `pivotTable.setShowDrill(false)`，且不更改 `pivotTable.getEnableDrilldown()`。
4. 调用 `pivotTable.calculateData()`，刷新 `PivotTable` 的显示布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开保存的工作簿，检查第一个工作表上的第一个 `PivotTable`，并验证 `pivotTable.getShowDrill()` 返回 `false`。
此后，行标签旁不再显示 `+` 和 `-` 按钮。数据透视表项会保留现有的展开状态。由于示例未显式折叠任何项，因此默认处于展开状态的大纲仍保持展开。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **相关文章**
- [在数据透视表中对透视字段进行分组](/cells/zh/java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/java/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/java/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}