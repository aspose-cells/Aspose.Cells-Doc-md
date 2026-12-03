---
title: Auto Sort Pivot Field
linktitle: Auto Sort Pivot Field
description: Learn how to auto sort a pivot field in an Excel pivot table by labels, by the grand totals of a data field, or by the values of a selected row or column, and how to read the auto sort settings back with Aspose.Cells for Java.
keywords: Aspose.Cells, Java, pivot table, auto sort, PivotField, sortBy, SortOrder, SortSetting, grand total, Excel pivot table
type: docs
weight: 110
url: /java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
By default, a pivot field keeps its items in source order. Aspose.Cells can sort the items of a pivot field automatically through the `PivotField.sortBy` methods, which correspond to the **AutoSort** options of an Excel PivotTable:
- `PivotField.sortBy(SortOrder)` sorts the items by their captions, which is the label sort.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sorts the items by the values of a data field. Pass `null` as the `cellName` argument to rank the items by grand totals, or pass the name of a cell inside a value column or a value row to rank the items by that selected column or row only.
- `PivotField.getSortSetting()` reads the applied auto sort configuration back as a `PivotFieldSortSetting` object.
The `fieldSortedBy` argument is the zero-based index of the data field whose values rank the items, so `0` refers to the first field in the data area and `1` to the second. `SortOrder` provides `ASCENDING`, `DESCENDING`, and `NATURAL`, where `NATURAL` keeps the items in their source order.
After a sort is applied, call `PivotTable.calculateData()` so the rendered PivotTable area reflects the new item order. The `PivotField.getPivotItems()` collection of the field itself keeps the source order; only the rendered rows and columns are reordered, which is why the examples below read the rendered cells of the pivot area.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()`, and `PivotField.getNonAutoSortDefault()` are deprecated. The two-argument `sortBy(SortOrder, int)` overload and the four-argument `sortBy(SortOrder, int, PivotLineType, String)` overload are deprecated as well. Use the one-argument and three-argument `sortBy` methods together with `PivotField.getSortSetting()` instead.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that lists regions in source order is hard to scan. Sorting the row field alphabetically by label produces a stable, predictable order.
- A sales report reads best when the strongest performers come first. Sorting a row field by the grand totals of a data field in descending order moves the highest total to the top.
- When a PivotTable places a field in the column area, the interesting ranking often belongs to one row only, such as the figures of a single quarter or a single region. Sorting by a selected row or column ranks the items by the values of that specific row or column instead of the grand totals.
- A workflow that reopens saved workbooks can verify an existing auto sort configuration through `PivotField.getSortSetting()` without re-applying any sort.

## **Sort by Label**
`PivotField.sortBy(SortOrder)` sorts the items of a pivot field by their captions. Applied to a row field, the row labels appear in ascending alphabetical order after `PivotTable.calculateData()` is called.
The sample data contains three regions in non-alphabetical source order: `West`, `East`, and `North`. The `sales` column is the only data field.
Use the following sequence to sort a row field by label:
1. Create the sample PivotTable with `worksheet.getPivotTables().add("=A1:C7", 1, 4)` and use the returned `PivotTable` directly.
2. Add `region` to the row area and `sales` to the data area.
3. Call `pivotTable.calculateData()` once so the pivot body exists.
4. Call `regionField.sortBy(SortOrder.ASCENDING)` on the row field.
5. Call `pivotTable.calculateData()` again and read the rendered row labels.
6. Save the workbook as `outputAutoSortByLabel.xlsx`.
The rendered rows change from the source order `West`, `East`, `North` to the alphabetical order shown below.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
If the field already carries a value-based auto sort configuration, the one-argument `sortBy(SortOrder)` call changes only the direction of that configuration; it does not switch the field back to label sorting. Check `PivotField.getSortSetting().getIsSortByLabels()` to confirm which mode is active.
{{% /alert %}}

## **Sort by Grand Totals of a Data Field**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ranks the items of a pivot field by the values of a data field instead of by their captions. When `cellName` is `null`, the items are ranked by the grand totals of the data field identified by `fieldSortedBy`.
The sample data produces the region totals `West` with `60`, `East` with `70`, and `North` with `80`. A descending sort by grand totals therefore moves `North` to the top.
Use the following sequence to sort a row field by grand totals:
1. Create the same sample PivotTable with `region` in the row area and `sales` as the only data field.
2. Call `pivotTable.calculateData()` once so the pivot body exists.
3. Call `regionField.sortBy(SortOrder.DESCENDING, 0, null)` so the data field at index `0` ranks the regions by their grand totals.
4. Call `pivotTable.calculateData()` again and read the rendered row labels.
5. Save the workbook as `outputAutoSortByGrandTotal.xlsx`.
The rendered rows change from `West`, `East`, `North` to the ranking below.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Sort by a Selected Row or Column**
The same three-argument overload ranks the items by the values of one selected column or row when `cellName` names a cell inside that column or row. Any cell of the value column works for a row field, whether it is a body cell, the grand-total cell, or the column-header cell, because Aspose.Cells resolves the cell to its column; the same applies to a value row for a column field. The examples use the grand-total cell. A cell outside the value columns, such as a row-label cell or a cell outside the pivot area, throws `IllegalArgumentException`.
The sample now places `quarter` in the column area. The rendered pivot starts at cell `E2`, so the quarter headers sit in row `3`, the region rows occupy rows `4` to `6`, and the grand-total row is row `7`. Column `G` holds the `Q2` values, which makes `G7` the grand-total cell of the `Q2` column.
Use the following sequence to sort a row field by a selected column:
1. Create the sample PivotTable with `region` in the row area, `quarter` in the column area, and `sales` in the data area.
2. Call `pivotTable.calculateData()` once so the pivot body exists.
3. Call `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` to rank the regions by the values of the `Q2` column.
4. Call `pivotTable.calculateData()` again and read the rendered row labels.
5. Save the workbook as `outputAutoSortBySelectedColumn.xlsx`.
The `Q2` values are `East` with `60`, `North` with `50`, and `West` with `20`, so a descending sort produces the order below.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

A column field is sorted the same way, except that the selected cell identifies a row. The grand-total column is column `H`, and the `West` row is row `4`, so `H4` is the grand-total cell of the `West` row. The `West` row holds `Q1` with `40` and `Q2` with `20`, so a descending sort by that row places `Q1` before `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Get the Auto Sort Settings**
`PivotField.getSortSetting()` returns the auto sort configuration that is currently applied to the field as a `PivotFieldSortSetting` object. Its members report how the field sorts:
- `getSortType()` returns the `SortOrder` direction, such as `ASCENDING` or `DESCENDING`. A new field reports `NATURAL`, which keeps the items in their source order.
- `isSortByLabels()` returns `true` when the items sort by their captions.
- `getSortBy()` returns the zero-based index of the data field whose values rank the items, or `-1` when the field sorts by labels.
- `getCell()` returns the name of the cell that identifies the selected value column or row, or `null` for label sorts and grand-total sorts.
- `getLineTypeSortedBy()` returns `GRAND_TOTAL` when the items rank by grand totals and `REGULAR` when they rank by a selected row or column. A label sort reports `GRAND_TOTAL` as well, so `getIsSortByLabels()` is the member that tells the modes apart.
- `isSimpleSort()` returns `true` for a new field and stays `true` after the `sortBy` methods are applied.
On Java the enum-valued getters return the underlying integer constants: `SortOrder.ASCENDING` is `0`, `DESCENDING` is `1`, `NATURAL` is `2`, and `PivotLineType.REGULAR` is `0`, `SUBTOTAL` is `1`, `GRAND_TOTAL` is `2`. The printed numbers in the example below map to those constants.
The configuration is stored with the PivotTable and survives saving and reloading the workbook.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/java/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/java/discrete-group-pivot-fields/)
- [Top 10 Show or Filter in Pivot Table](/cells/java/top-10-show-or-filter-in-pivot-table/)
- [Expand and Collapse Pivot Field Items](/cells/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}