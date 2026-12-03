---
title: Auto Sort Pivot Field
linktitle: Auto Sort Pivot Field
description: Learn how to auto sort a pivot field in an Excel pivot table by labels, by the grand totals of a data field, or by the values of a selected row or column, and how to read the auto sort settings back with Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, pivot table, auto sort, PivotField, sortBy, SortOrder, PivotFieldSortSetting, grand total, JavaScript, Excel pivot table
type: docs
weight: 110
url: /nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
By default, a pivot field keeps its items in source order. Aspose.Cells can sort the items of a pivot field automatically through the `PivotField.sortBy` methods, which correspond to the **AutoSort** options of an Excel PivotTable:
- `PivotField.sortBy(SortOrder)` sorts the items by their captions, which is the label sort.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` sorts the items by the values of a data field. Pass `null` as the `cellName` argument to rank the items by grand totals, or pass the name of a cell inside a value column or a value row to rank the items by that selected column or row only.
- `PivotField.getSortSetting()` reads the applied auto sort configuration back as a `PivotFieldSortSetting` object.
The `fieldSortedBy` argument is the zero-based index of the data field whose values rank the items, so `0` refers to the first field in the data area and `1` to the second. `SortOrder` provides `Ascending`, `Descending`, and `Natural`, where `Natural` keeps the items in their source order.
After a sort is applied, call `pivotTable.calculateData()` so the rendered PivotTable area reflects the new item order. The `pivotField.getPivotItems()` collection of the field itself keeps the source order; only the rendered rows and columns are reordered, which is why the examples below read the rendered cells of the pivot area.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField`, and `PivotField.nonAutoSortDefault` are deprecated. The two-argument `sortBy(SortOrder, number)` overload and the four-argument `sortBy(SortOrder, number, PivotLineType, string)` overload are deprecated as well. Use the one-argument and three-argument `sortBy` methods together with `PivotField.getSortSetting()` instead.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that lists regions in source order is hard to scan. Sorting the row field alphabetically by label produces a stable, predictable order.
- A sales report reads best when the strongest performers come first. Sorting a row field by the grand totals of a data field in descending order moves the highest total to the top.
- When a PivotTable places a field in the column area, the interesting ranking often belongs to one row only, such as the figures of a single quarter or a single region. Sorting by a selected row or column ranks the items by the values of that specific row or column instead of the grand totals.
- A workflow that reopens saved workbooks can verify an existing auto sort configuration through `PivotField.getSortSetting()` without re-applying any sort.

## **Sort by Label**
`PivotField.sortBy(SortOrder)` sorts the items of a pivot field by their captions. Applied to a row field, the row labels appear in ascending alphabetical order after `pivotTable.calculateData()` is called.
The sample data contains three regions in non-alphabetical source order: `West`, `East`, and `North`. The `sales` column is the only data field.
Use the following sequence to sort a row field by label:
1. Create the sample PivotTable with `worksheet.getPivotTables().add("=A1:C7", 1, 4)` and use the returned `PivotTable` directly.
2. Add `region` to the row area and `sales` to the data area.
3. Call `pivotTable.calculateData()` once so the pivot body exists.
4. Call `regionField.sortBy(SortOrder.Ascending)` on the row field.
5. Call `pivotTable.calculateData()` again and read the rendered row labels.
6. Save the workbook as `outputAutoSortByLabel.xlsx`.
The rendered rows change from the source order `West`, `East`, `North` to the alphabetical order shown below.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
If the field already carries a value-based auto sort configuration, the one-argument `sortBy(SortOrder)` call changes only the direction of that configuration; it does not switch the field back to label sorting. Check `PivotField.getSortSetting().getIsSortByLabels()` to confirm which mode is active.
{{% /alert %}}

## **Sort by Grand Totals of a Data Field**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` ranks the items of a pivot field by the values of a data field instead of by their captions. When `cellName` is `null`, the items are ranked by the grand totals of the data field identified by `fieldSortedBy`.
The sample data produces the region totals `West` with `60`, `East` with `70`, and `North` with `80`. A descending sort by grand totals therefore moves `North` to the top.
Use the following sequence to sort a row field by grand totals:
1. Create the same sample PivotTable with `region` in the row area and `sales` as the only data field.
2. Call `pivotTable.calculateData()` once so the pivot body exists.
3. Call `regionField.sortBy(SortOrder.Descending, 0, null)` so the data field at index `0` ranks the regions by their grand totals.
4. Call `pivotTable.calculateData()` again and read the rendered row labels.
5. Save the workbook as `outputAutoSortByGrandTotal.xlsx`.
The rendered rows change from `West`, `East`, `North` to the ranking below.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Sort by a Selected Row or Column**
The same three-argument overload ranks the items by the values of one selected column or row when `cellName` names a cell inside that column or row. Any cell of the value column works for a row field, whether it is a body cell, the grand-total cell, or the column-header cell, because Aspose.Cells resolves the cell to its column; the same applies to a value row for a column field. The examples use the grand-total cell. A cell outside the value columns, such as a row-label cell or a cell outside the pivot area, raises an out-of-range error.
The sample now places `quarter` in the column area. The rendered pivot starts at cell `E2`, so the quarter headers sit in row `3`, the region rows occupy rows `4` to `6`, and the grand-total row is row `7`. Column `G` holds the `Q2` values, which makes `G7` the grand-total cell of the `Q2` column.
Use the following sequence to sort a row field by a selected column:
1. Create the sample PivotTable with `region` in the row area, `quarter` in the column area, and `sales` in the data area.
2. Call `pivotTable.calculateData()` once so the pivot body exists.
3. Call `regionField.sortBy(SortOrder.Descending, 0, "G7")` to rank the regions by the values of the `Q2` column.
4. Call `pivotTable.calculateData()` again and read the rendered row labels.
5. Save the workbook as `outputAutoSortBySelectedColumn.xlsx`.
The `Q2` values are `East` with `60`, `North` with `50`, and `West` with `20`, so a descending sort produces the order below.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

A column field is sorted the same way, except that the selected cell identifies a row. The grand-total column is column `H`, and the `West` row is row `4`, so `H4` is the grand-total cell of the `West` row. The `West` row holds `Q1` with `40` and `Q2` with `20`, so a descending sort by that row places `Q1` before `Q2`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Get the Auto Sort Settings**
The `sortSetting` property of a pivot field (also exposed as the `getSortSetting()` method) returns the auto sort configuration that is currently applied to the field as a `PivotFieldSortSetting` object. Its members report how the field sorts:
- `sortType` returns the sort direction: `0` for `Ascending`, `1` for `Descending`, and `2` for `Natural`, which keeps the items in their source order. A new field reports `2`.
- `isSortByLabels` returns `true` when the items sort by their captions.
- `sortBy` returns the zero-based index of the data field whose values rank the items, or `-1` when the field sorts by labels.
- `cell` returns the name of the cell that identifies the selected value column or row, or an empty string (`""`) for label sorts and grand-total sorts, which is why the `cell == null` check below prints `false`.
- `lineTypeSortedBy` returns `2` (`GrandTotal`) when the items rank by grand totals and `0` (`Regular`) when they rank by a selected row or column. A label sort reports `2` as well, so `isSortByLabels` is the member that tells the modes apart.
- `isSimpleSort` returns `true` for a new field and stays `true` after the `sortBy` methods are applied.
The configuration is stored with the PivotTable and survives saving and reloading the workbook.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/nodejs-cpp/discrete-group-pivot-fields/)
- [Top 10 Show or Filter in Pivot Table](/cells/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expand and Collapse Pivot Field Items](/cells/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}