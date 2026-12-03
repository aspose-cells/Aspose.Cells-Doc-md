---
title: Expand and Collapse Pivot Field Items
linktitle: Expand and Collapse
description: Learn how to expand or collapse pivot field items in an Excel pivot table, manage details for an entire pivot field, and control the expand/collapse drill buttons with Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, pivot table, expand, collapse, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel pivot table
type: docs
weight: 100
url: /nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
A PivotTable with multiple fields in the row area displays an outline. In an outline that contains an outer `category` field and an inner `product` field, each category item contains the corresponding product items beneath it.
Aspose.Cells provides three separate controls for managing this outline:
- `PivotItem.setDetailHidden(Boolean)` controls the expanded or collapsed state of an individual pivot item.
- `PivotField.showAllDetails()` and `PivotField.hideAllDetails()` control the details of every item in a field.
- `PivotTable.setShowDrill(Boolean)` controls whether the expand and collapse `+` and `-` buttons appear in the row-label area.
Item state and button visibility are separate concerns. Calling `pivotTable.setShowDrill(false)` hides the drill buttons but does not expand or collapse any pivot items.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` and `PivotField.hideAllDetails()` are parameterless methods and must be called on the intended `PivotField` instance.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that contains two or more fields in the row area, such as `category` and `product`, displays each outer category item with its inner product items underneath it.
- Large outlines can become difficult to scan. Collapsing selected items produces a summary-first report while allowing users to expand the relevant items when needed.
- Aspose.Cells supports item-level control through `PivotItem.setDetailHidden(Boolean)`, field-wide control through `PivotField.showAllDetails()` and `PivotField.hideAllDetails()`, and drill-button visibility through `PivotTable.setShowDrill(Boolean)`.

## **Expand or Collapse a Single Pivot Item**
`PivotItem.setDetailHidden(Boolean)` controls the hidden-detail state of an individual pivot item. Pass `true` to collapse an item and hide the rows contributed by the inner row field. Pass `false` to expand the item and show those rows again.
The sample outline uses `category` as the outer row field and `product` as the inner row field. Retrieve the `fruit` item through the `PivotItemCollection` string accessor, for example `field.getPivotItems().get("fruit")`.
Use the following sequence to control an individual item:
1. Create the sample PivotTable with `sheet.getPivotTables().add("=A1:C6", 1, 4)` and use the returned `PivotTable` directly.
2. Add `category` to the row area first and `product` to the row area second. Add `amount` to the data area.
3. Obtain the `category` `PivotField` from the PivotTable’s row-field collection.
4. Call `field.getPivotItems().get("fruit").setDetailHidden(true)` to collapse only the `fruit` item.
5. Call `pivotTable.calculateData()` to refresh the rendered PivotTable layout.
6. Call `field.getPivotItems().get("fruit").isDetailHidden()` again and verify that its value is `true`.
7. Save the workbook with `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
To expand the same item later, call `setDetailHidden(false)` on the item and call `pivotTable.calculateData()` again.
The expected layout before collapsing `fruit` is:
- `fruit` has a subtotal of `105` and displays `apple` with `50`, `banana` with `30`, and `cherry` with `25`.
- `vegetable` has a subtotal of `60` and displays `carrot` with `20` and `potato` with `40`.
- `Grand Total` is `165`.
After collapsing only `fruit`:
- The `fruit` child rows are hidden, and the `fruit` row shows `105`.
- `vegetable` remains expanded and shows `60`, with `carrot` showing `20` and `potato` showing `40`.
- `Grand Total` remains `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Expand or Collapse an Entire Pivot Field**
`PivotField.hideAllDetails()` collapses all items in the selected field, while `PivotField.showAllDetails()` expands all previously collapsed items in that field. Both methods take no arguments.
Apply the operation to the outer `category` field so that the inner `product` details beneath each category are affected. Call `pivotTable.calculateData()` after each operation to refresh the rendered layout.
Use the following sequence to control an entire field:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Obtain the `category` `PivotField` from the row-field collection.
3. Call `categoryField.hideAllDetails()` with no arguments.
4. Call `pivotTable.calculateData()`.
5. Confirm that only `fruit` with `105`, `vegetable` with `60`, and `Grand Total` with `165` remain.
6. Call `categoryField.showAllDetails()` with no arguments.
7. Call `pivotTable.calculateData()` again.
8. Confirm that the complete outline is restored.
9. Save the workbook with `workbook.save("outputExpandCollapsePivotField.xlsx")`.
The restored outline contains `fruit` with `105`, `apple` with `50`, `banana` with `30`, `cherry` with `25`, `vegetable` with `60`, `carrot` with `20`, `potato` with `40`, and `Grand Total` with `165`.

```javascript
const AsposeCells = require("aspose.cells");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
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
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Show or Hide the Expand/Collapse Buttons**
`PivotTable.getShowDrill()` and `PivotTable.setShowDrill(Boolean)` access a plain Boolean property whose default value is `true`. It corresponds to Excel’s **Show expand/collapse buttons** option in PivotTable Options.
Call `pivotTable.setShowDrill(false)` to hide the `+` and `-` drill buttons next to row labels. The property is stored in the PivotTable definition as the `showDrill` attribute and survives saving and reloading the workbook.
`getShowDrill()` only controls button visibility. It does not change which pivot items are expanded or collapsed. Do not confuse it with `getEnableDrilldown()` and `setEnableDrilldown(Boolean)`, which control double-click drill-through to the source rows rather than the display of outline expansion controls.
Use the following sequence to hide the buttons and verify that the setting is persisted:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Confirm that `pivotTable.getShowDrill()` returns `true` for the new PivotTable.
3. Call `pivotTable.setShowDrill(false)` without changing the `EnableDrilldown` setting.
4. Call `pivotTable.calculateData()` to refresh the PivotTable layout.
5. Save the workbook with `workbook.save("outputShowDrillButtons.xlsx")`.
6. Reopen the saved workbook, inspect the first PivotTable on its first worksheet, and verify that `getShowDrill()` returns `false`.
The `+` and `-` buttons no longer appear next to the row labels. The pivot items retain their existing expansion state. Because the sample does not explicitly collapse any items, its default expanded outline remains expanded.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/nodejs-java/discrete-group-pivot-fields/)
- [Top 10 Show or Filter in Pivot Table](/cells/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Refresh Pivot Table](/cells/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}