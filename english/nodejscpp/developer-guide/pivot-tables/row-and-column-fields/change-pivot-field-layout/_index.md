---
title: Change Pivot Field Layout
linktitle: Change Layout
description: Learn how to change nested PivotTable row field layouts in Aspose.Cells for Node.js via C++ using outline form, compact form, tabular form, and configurable pivot table subtotals.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, pivot table, pivot field, showInOutlineForm, showInCompactForm, showSubtotalAtTop, outline form, compact form, tabular form, subtotals
type: docs
weight: 130
url: /nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
When two or more fields are placed in the row area of a PivotTable, such as `region` over `quarter`, the items of the inner field are nested under the items of the outer field. The defaults and rendered results shown on this page were checked against Aspose.Cells for Node.js via C++ 26.11.
Aspose.Cells controls this nesting through three readable and writable Boolean properties of the outer `PivotField`. These properties correspond to the following options under the **Layout & Print** tab in Excel's Field Settings dialog:
- `showInOutlineForm`: **Show item labels in outline form**
- `showInCompactForm`: **Display labels from the next field in the same column (compact form)**
- `showSubtotalAtTop`: **Show subtotals at top of group**
- **`PivotField.showInOutlineForm`**
  - This is a get/set `Boolean` property.
  - Its default value is `true` on a newly created PivotTable.
  - Setting it to `false` turns off the outline layout and produces the tabular layout.
  - In the tabular layout, the first nested item shares its row with the outer label, the outer label is not repeated on subsequent detail rows, and each group ends with a separate subtotal row such as `West Total`.
- **`PivotField.showInCompactForm`**
  - This is a get/set `Boolean` property.
  - Its default value is `true` on a newly created PivotTable.
  - While the property is `true`, labels from the nested field appear in the same column as the outer field's labels.
  - Setting it to `false` gives the nested field a column of its own, producing the non-compact outline form.
  - Compact form is a sub-mode of the outline layout. Therefore, `showInCompactForm` affects rendering only while `showInOutlineForm` remains `true`.
- **`PivotField.showSubtotalAtTop`**
  - This is a get/set `Boolean` property.
  - Its default value is `true` on a newly created PivotTable.
  - When it is `true`, an outer item's subtotal appears on that item's own row at the top of its group.
  - Setting it to `false` places the subtotal after the group's detail rows in a separate row labeled with the item name followed by the word `Total`, such as `West Total`.

{{% alert color="primary" %}}
The three properties interact. `showInCompactForm` affects the rendering only while `showInOutlineForm` is `true`, and the tabular layout produced by `showInOutlineForm = false` shows the subtotal rows below their groups whatever the value of `showSubtotalAtTop`.
{{% /alert %}}

Apply these properties to the outer row field, which is the field whose items contain the nested field. After changing a property, call `pivotTable.calculateData()` so that the rendered PivotTable range reflects the new layout. The property values are stored in the PivotTable definition and survive saving and reloading the workbook.
Aspose.Cells also provides the following parameterless whole-table shortcuts:
- `pivotTable.showInCompactForm()` sets `showInOutlineForm` and `showInCompactForm` to `true` on every row field.
- `pivotTable.showInOutlineForm()` sets `showInOutlineForm` to `true` and `showInCompactForm` to `false` on every row field.
- `pivotTable.showInTabularForm()` sets both properties to `false` on every row field.
`showInTabularForm()` is a `PivotTable` method. For a single field, the tabular layout is reached by setting that field's `showInOutlineForm` property to `false`.

## **Possible Usage Scenarios**
- **Reducing horizontal width:** A report with several nested row fields becomes wide in outline form because each field occupies a column. Compact form keeps the row labels in one column and saves horizontal space.
- **Producing a tabular listing:** Some readers prefer a listing in which each group begins with the outer label and first inner item side by side, continues with the remaining detail rows, and ends with a separate subtotal row. Turning off the outline layout produces this result.
- **Creating accounting-style reports:** An accounting report may need each subtotal to follow the detail rows of its group. Setting `showSubtotalAtTop` to `false` moves each subtotal to the bottom of the group.

## **Display the Nested Labels in a Separate Column**
`PivotField.showInCompactForm` controls whether the nested field's labels share the outer field's column. A PivotTable created with Aspose.Cells starts in compact form.
1. Create the sample workbook and PivotTable.
2. Add `region` and then `quarter` to the row area, add `sales` to the data area, and call `calculateData()`.
3. Read the default compact layout from the rendered cells.
4. Set `showInCompactForm` to `false` on `pivotTable.rowFields.get(0)`, then call `calculateData()` again.
5. Read the outline layout and save the workbook as `outputPivotFieldOutlineForm.xlsx`.
Before the change, the layout is as follows:
- `E2` contains `Row Labels`.
- `E4` contains `Q1`.
- `F3` contains `60`.
- The quarter label shares column E with the region labels, while the values occupy column F.
- The rendered pivot area occupies `E2:F12`.
After `showInCompactForm` is set to `false`, the nested labels move to their own column while the outline layout remains enabled. The layout is then as follows:
- `F2` contains `quarter`.
- `F4` contains `Q1`.
- `G3` contains `60`.
- The nested labels now occupy column F, and the values occupy column G.
- The rendered pivot area grows to `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Turn Off the Outline Layout**
`PivotField.showInOutlineForm` controls whether the field uses the outline layout. Setting it to `false` turns that layout off and produces a tabular arrangement:
- The first nested item shares a row with the outer label.
- The outer label is not repeated on the group's following detail rows.
- Each group ends with a separate subtotal row.
- `showInCompactForm` has no effect while `showInOutlineForm` is `false`, so the example leaves it at its default value.
1. Create the same sample PivotTable from scratch.
2. Set `showInOutlineForm` to `false` on `pivotTable.rowFields.get(0)` and call `calculateData()`.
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
`E12` is `Grand Total` and `G12` is `210`. Separate subtotal rows appear below their groups in this layout whatever the value of `showSubtotalAtTop`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Show the Subtotals Below the Detail Rows**
`PivotField.showSubtotalAtTop` controls the position of an outer item's subtotal. In the default compact layout the property is `true`, and the subtotal of a region appears on the region's own row at the top of its group. When the property is `false`, the region row keeps its label but carries no value, the detail rows follow, and a separate row such as `West Total` closes the group.
1. Create the sample PivotTable from scratch and call `calculateData()`.
2. Print `regionField.showSubtotalAtTop` and read `F3` to show the default top-subtotal layout.
3. Set `regionField.showSubtotalAtTop` to `false` and call `calculateData()` again.
4. Read the new layout and save the workbook as `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Reload the saved workbook, obtain `rowFields.get(0)` again, and read `showSubtotalAtTop` to show that the setting is stored in the PivotTable.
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

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **Related Articles**
- [Auto Sort Pivot Field](/cells/nodejs-cpp/auto-sort-pivot-field/)
- [Manual Sort Pivot Field](/cells/nodejs-cpp/manual-sort-pivot-field/)
- [Expand and Collapse Pivot Field Items](/cells/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Group Pivot Fields in the Pivot Table](/cells/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}