---
title: Change Pivot Field Layout
linktitle: Change Layout
description: Learn how to change nested PivotTable row field layouts in Aspose.Cells for Java using outline form, compact form, tabular form, and configurable pivot table subtotals.
keywords: Aspose.Cells, Aspose.Cells for Java, pivot table, pivot field, showInOutlineForm, showInCompactForm, showSubtotalAtTop, outline form, compact form, tabular form, subtotals
type: docs
weight: 130
url: /java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
When two or more fields are placed in the row area of a PivotTable, such as `region` over `quarter`, the items of the inner field are nested under the items of the outer field. The defaults and rendered results shown on this page were checked against Aspose.Cells for Java 26.11.
Aspose.Cells controls this nesting through three readable and writable `boolean` properties of the outer `PivotField`. Java exposes these properties through getter and setter methods. These properties correspond to the following options under the **Layout & Print** tab in Excel's Field Settings dialog:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Show item labels in outline form**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Display labels from the next field in the same column (compact form)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Show subtotals at top of group**
- **`PivotField.getShowInOutlineForm()` and `PivotField.setShowInOutlineForm(boolean)`**
  - This is a readable and writable `boolean` property.
  - Its default value is `true` on a newly created PivotTable.
  - Setting it to `false` turns off the outline layout and produces the tabular layout.
  - In the tabular layout, the first nested item shares its row with the outer label, the outer label is not repeated on subsequent detail rows, and each group ends with a separate subtotal row such as `West Total`.
- **`PivotField.getShowInCompactForm()` and `PivotField.setShowInCompactForm(boolean)`**
  - This is a readable and writable `boolean` property.
  - Its default value is `true` on a newly created PivotTable.
  - While the property is `true`, labels from the nested field appear in the same column as the outer field's labels.
  - Setting it to `false` gives the nested field a column of its own, producing the non-compact outline form.
  - Compact form is a sub-mode of the outline layout. Therefore, `getShowInCompactForm()` affects rendering only while `getShowInOutlineForm()` returns `true`.
- **`PivotField.getShowSubtotalAtTop()` and `PivotField.setShowSubtotalAtTop(boolean)`**
  - This is a readable and writable `boolean` property.
  - Its default value is `true` on a newly created PivotTable.
  - When it is `true`, an outer item's subtotal appears on that item's own row at the top of its group.
  - Setting it to `false` places the subtotal after the group's detail rows in a separate row labeled with the item name followed by the word `Total`, such as `West Total`.

{{% alert color="primary" %}}
The three properties interact. `getShowInCompactForm()` affects the rendering only while `getShowInOutlineForm()` returns `true`, and the tabular layout produced by `setShowInOutlineForm(false)` shows the subtotal rows below their groups whatever the value returned by `getShowSubtotalAtTop()`.
{{% /alert %}}

Apply these properties to the outer row field, which is the field whose items contain the nested field. After changing a property, call `PivotTable.calculateData()` so that the rendered PivotTable range reflects the new layout. The property values are stored in the PivotTable definition and survive saving and reloading the workbook.
Aspose.Cells also provides the following parameterless whole-table shortcuts:
- `PivotTable.showInCompactForm()` turns the outline form and the compact form on for every row field.
- `PivotTable.showInOutlineForm()` turns the outline form on and the compact form off for every row field.
- `PivotTable.showInTabularForm()` turns both off for every row field.
`showInTabularForm()` is a `PivotTable` method. For a single field, the tabular layout is reached by calling `setShowInOutlineForm(false)` on that field.

## **Possible Usage Scenarios**
- **Reducing horizontal width:** A report with several nested row fields becomes wide in outline form because each field occupies a column. Compact form keeps the row labels in one column and saves horizontal space.
- **Producing a tabular listing:** Some readers prefer a listing in which each group begins with the outer label and first inner item side by side, continues with the remaining detail rows, and ends with a separate subtotal row. Turning off the outline layout produces this result.
- **Creating accounting-style reports:** An accounting report may need each subtotal to follow the detail rows of its group. Calling `setShowSubtotalAtTop(false)` moves each subtotal to the bottom of the group.

## **Display the Nested Labels in a Separate Column**
`PivotField.getShowInCompactForm()` and `PivotField.setShowInCompactForm(boolean)` control whether the nested field's labels share the outer field's column. A PivotTable created with Aspose.Cells starts in compact form.
1. Create the sample workbook and PivotTable.
2. Add `region` and then `quarter` to the row area, add `sales` to the data area, and call `calculateData()`.
3. Read the default compact layout from the rendered cells.
4. Call `setShowInCompactForm(false)` on `pivotTable.getRowFields().get(0)`, then call `calculateData()` again.
5. Read the outline layout and save the workbook as `outputPivotFieldOutlineForm.xlsx`.
Before the change, the layout is as follows:
- `E2` contains `Row Labels`.
- `E4` contains `Q1`.
- `F3` contains `60`.
- The quarter label shares column E with the region labels, while the values occupy column F.
- The rendered pivot area occupies `E2:F12`.
After `setShowInCompactForm(false)` is applied, the nested labels move to their own column while the outline layout remains enabled. The layout is then as follows:
- `F2` contains `quarter`.
- `F4` contains `Q1`.
- `G3` contains `60`.
- The nested labels now occupy column F, and the values occupy column G.
- The rendered pivot area grows to `E2:G12`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Turn Off the Outline Layout**
`PivotField.getShowInOutlineForm()` and `PivotField.setShowInOutlineForm(boolean)` control whether the field uses the outline layout. Setting it to `false` turns that layout off and produces a tabular arrangement:
- The first nested item shares a row with the outer label.
- The outer label is not repeated on the group's following detail rows.
- Each group ends with a separate subtotal row.
- `getShowInCompactForm()` has no effect while `getShowInOutlineForm()` returns `false`, so the example leaves it at its default value.
1. Create the same sample PivotTable from scratch.
2. Call `setShowInOutlineForm(false)` on `pivotTable.getRowFields().get(0)` and call `calculateData()`.
3. Read the tabular layout from the rendered cells.
4. Save the workbook as `outputPivotFieldTabularLayout.xlsx`.
The tabular layout occupies `E2:G12`. Its headers are `Row Labels` in `E2`, `quarter` in `F2`, and `Sum of sales` in `G2`.
The West group occupies rows 3–5:
- `E3` is `West`, `F3` is `Q1`, and `G3` is `40`.
- `F4` is `Q2` and `G4` is `20`. The region label is absent from row 4.
- `E5` is `West Total` and `G5` is `60`.
The East group occupies rows 6–8:
- `E6` is `East`, `F6` is `Q1`, and `G6` is `10`.
- `F7` is `Q2` and `G7` is `60`.
- `E8` is `East Total` and `G8` is `70`.
The North group occupies rows 9–11:
- `E9` is `North`, `F9` is `Q1`, and `G9` is `30`.
- `F10` is `Q2` and `G10` is `50`.
- `E11` is `North Total` and `G11` is `80`.
`E12` is `Grand Total` and `G12` is `210`. Separate subtotal rows appear below their groups in this layout whatever the value returned by `getShowSubtotalAtTop()`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Show the Subtotals Below the Detail Rows**
`PivotField.getShowSubtotalAtTop()` and `PivotField.setShowSubtotalAtTop(boolean)` control the position of an outer item's subtotal. In the default compact layout the property is `true`, and the subtotal of a region appears on the region's own row at the top of its group. When the property is `false`, the region row keeps its label but carries no value, the detail rows follow, and a separate row such as `West Total` closes the group.
1. Create the sample PivotTable from scratch and call `calculateData()`.
2. Print the value returned by `regionField.getShowSubtotalAtTop()` and read `F3` to show the default top-subtotal layout.
3. Call `setShowSubtotalAtTop(false)` on `regionField` and call `calculateData()` again.
4. Read the new layout and save the workbook as `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Reload the saved workbook, obtain `pivotTable.getRowFields().get(0)` again, and call `getShowSubtotalAtTop()` to show that the setting is stored in the PivotTable.
Before the change, the pivot area occupies `E2:F12`:
- `E3` is `West` and `F3` is `60`.
- `E4` is `Q1` and `F4` is `40`.
- `E5` is `Q2` and `F5` is `20`.
- `E6` is `East`.
After the change, the pivot area occupies `E2:F15`:
- `E3` remains `West`, but `F3` is empty.
- `E4` is `Q1` with `40` in `F4`.
- `E5` is `Q2` with `20` in `F5`.
- `E6` is `West Total` with `60` in `F6`.
- The East group occupies rows 7–10 and ends with `East Total` and `70` in row 10.
- The North group occupies rows 11–14 and ends with `North Total` and `80` in row 14.
- `E15` is `Grand Total` and `F15` is `210`.
The separate subtotal rows are at the bottom of every group. The pivot area becomes three rows taller because each of the three regional groups gains a separate subtotal row.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Related Articles**
- [Auto Sort Pivot Field](/cells/java/auto-sort-pivot-field/)
- [Manual Sort Pivot Field](/cells/java/manual-sort-pivot-field/)
- [Expand and Collapse Pivot Field Items](/cells/java/expand-and-collapse-pivot-field-items/)
- [Group Pivot Fields in the Pivot Table](/cells/java/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}