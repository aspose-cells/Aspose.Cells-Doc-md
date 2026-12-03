---
title: Expand and Collapse Pivot Field Items
linktitle: Expand and Collapse
description: Learn how to expand or collapse pivot field items in an Excel pivot table, manage details for an entire pivot field, and control the expand/collapse drill buttons with Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, pivot table, expand, collapse, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel pivot table
type: docs
weight: 100
url: /javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
A PivotTable with multiple fields in the row area displays an outline. In an outline that contains an outer `category` field and an inner `product` field, each category item contains the corresponding product items beneath it.
Aspose.Cells provides three separate controls for managing this outline:
- `PivotItem.isDetailHidden` controls the expanded or collapsed state of an individual pivot item.
- `PivotField.showAllDetails()` and `PivotField.hideAllDetails()` control the details of every item in a field.
- `PivotTable.showDrill` controls whether the expand and collapse `+` and `-` buttons appear in the row-label area.
Item state and button visibility are separate concerns. Setting `showDrill` to `false` hides the drill buttons but does not expand or collapse any pivot items.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` and `PivotField.hideAllDetails()` are parameterless methods and must be called on the intended `PivotField` instance.
{{% /alert %}}

## **Possible Usage Scenarios**
- A PivotTable that contains two or more fields in the row area, such as `category` and `product`, displays each outer category item with its inner product items underneath it.
- Large outlines can become difficult to scan. Collapsing selected items produces a summary-first report while allowing users to expand the relevant items when needed.
- Aspose.Cells supports item-level control through `PivotItem.isDetailHidden`, field-wide control through `PivotField.showAllDetails()` and `PivotField.hideAllDetails()`, and drill-button visibility through `PivotTable.showDrill`.

## **Expand or Collapse a Single Pivot Item**
`PivotItem.isDetailHidden` is a settable boolean property. Set it to `true` to collapse an item and hide the rows contributed by the inner row field. Set it to `false` to expand the item and show those rows again.
The sample outline uses `category` as the outer row field and `product` as the inner row field. Retrieve the `fruit` item through the pivot item collection, for example `field.getPivotItems().get("fruit")`.
Use the following sequence to control an individual item:
1. Create the sample PivotTable with `sheet.getPivotTables().add("=A1:C6", 1, 4)` and use the returned `PivotTable` directly.
2. Add `category` to the row area first and `product` to the row area second. Add `amount` to the data area.
3. Obtain the `category` `PivotField` from the PivotTable’s row-field collection.
4. Set `field.getPivotItems().get("fruit").isDetailHidden` to `true` to collapse only the `fruit` item.
5. Call `pivotTable.calculateData()` to refresh the rendered PivotTable layout.
6. Read `field.getPivotItems().get("fruit").isDetailHidden` again and verify that its value is `true`.
7. Save the workbook as `outputExpandCollapsePivotItem.xlsx`.
To expand the same item later, set its `isDetailHidden` property to `false` and call `pivotTable.calculateData()` again.
The expected layout before collapsing `fruit` is:
- `fruit` has a subtotal of `105` and displays `apple` with `50`, `banana` with `30`, and `cherry` with `25`.
- `vegetable` has a subtotal of `60` and displays `carrot` with `20` and `potato` with `40`.
- `Grand Total` is `165`.
After collapsing only `fruit`:
- The `fruit` child rows are hidden, and the `fruit` row shows `105`.
- `vegetable` remains expanded and shows `60`, with `carrot` showing `20` and `potato` showing `40`.
- `Grand Total` remains `165`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById("runExample").addEventListener("click", async () => {
                const { AsposeCells } = require("aspose.cells.js");
                const { Workbook, SaveFormat } = AsposeCells;
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const categoryField = pivotTable.rowFields.get(0);
                const fruitItem = categoryField.pivotItems.get("fruit");
                fruitItem.isDetailHidden = true;
                pivotTable.calculateData();
                // The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
                const isDetailHidden = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(isDetailHidden ? "True" : "False"); // This prints: True
                const outputData = workbook.save(SaveFormat.Xlsx);
                if (!outputData || outputData.byteLength === 0) {
                    throw new Error("The output workbook was not created.");
                }
                const blob = new Blob([outputData], {
                    type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                });
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotItem.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">The fruit pivot item is collapsed. Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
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
9. Save the workbook as `outputExpandCollapsePivotField.xlsx`.
The restored outline contains `fruit` with `105`, `apple` with `50`, `banana` with `30`, `cherry` with `25`, `vegetable` with `60`, `carrot` with `20`, `potato` with `40`, and `Grand Total` with `165`.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8" />
    <title>Aspose.Cells Example</title>
</head>
<body>
    <h1>Aspose.Cells Example</h1>
    <button id="runExample">Run Example</button>
    <a id="downloadLink" style="display: none;">Download Result</a>
    <div id="result"></div>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const sheet = workbook.worksheets.get(0);
                const cells = sheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = sheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                const categoryField = pivotTable.rowFields.get(0);
                categoryField.hideAllDetails();
                pivotTable.calculateData();
                // Every category item is collapsed after HideAllDetails.
                const fruitHiddenAfterCollapse = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                const vegetableHiddenAfterCollapse = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                categoryField.showAllDetails();
                pivotTable.calculateData();
                // Every category item is expanded again after ShowAllDetails.
                const fruitHiddenAfterExpand = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                const vegetableHiddenAfterExpand = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                document.getElementById("result").innerHTML = `
                    <p style="color: green;">
                        fruit IsDetailHidden after collapse: ${fruitHiddenAfterCollapse ? "True" : "False"}<br />
                        vegetable IsDetailHidden after collapse: ${vegetableHiddenAfterCollapse ? "True" : "False"}<br />
                        fruit IsDetailHidden after expand: ${fruitHiddenAfterExpand ? "True" : "False"}<br />
                        vegetable IsDetailHidden after expand: ${vegetableHiddenAfterExpand ? "True" : "False"}
                    </p>
                    <p style="color: green;">Done! Click the download link to get the result file.</p>
                `;
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotField.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</body>
</html>
```

## **Show or Hide the Expand/Collapse Buttons**
`PivotTable.showDrill` is a plain boolean property with a default value of `true`. It corresponds to Excel’s **Show expand/collapse buttons** option in PivotTable Options.
Set `showDrill` to `false` to hide the `+` and `-` drill buttons next to row labels. The property is stored in the PivotTable definition as the `showDrill` attribute and survives saving and reloading the workbook.
`showDrill` only controls button visibility. It does not change which pivot items are expanded or collapsed. Do not confuse it with `enableDrilldown`, which controls double-click drill-through to the source rows rather than the display of outline expansion controls.
Use the following sequence to hide the buttons and verify that the setting is persisted:
1. Create the same sample PivotTable, with `category` and `product` in the row area in that order and `amount` in the data area.
2. Confirm that the new PivotTable’s `showDrill` value is `true`.
3. Set `pivotTable.showDrill` to `false` without changing `enableDrilldown`.
4. Call `pivotTable.calculateData()` to refresh the PivotTable layout.
5. Save the workbook as `outputShowDrillButtons.xlsx`.
6. Reopen the saved workbook, inspect the first PivotTable on its first worksheet, and verify that `showDrill` remains `false`.
The `+` and `-` buttons no longer appear next to the row labels. The pivot items retain their existing expansion state. Because the sample does not explicitly collapse any items, its default expanded outline remains expanded.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        const runButton = document.getElementById('runExample');
        runButton.disabled = true;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            runButton.disabled = false;
            runButton.addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "category";
                worksheet.cells.get("B1").value = "product";
                worksheet.cells.get("C1").value = "amount";
                worksheet.cells.get("A2").value = "fruit";
                worksheet.cells.get("B2").value = "apple";
                worksheet.cells.get("C2").value = 50;
                worksheet.cells.get("A3").value = "fruit";
                worksheet.cells.get("B3").value = "banana";
                worksheet.cells.get("C3").value = 30;
                worksheet.cells.get("A4").value = "vegetable";
                worksheet.cells.get("B4").value = "carrot";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "vegetable";
                worksheet.cells.get("B5").value = "potato";
                worksheet.cells.get("C5").value = 40;
                worksheet.cells.get("A6").value = "fruit";
                worksheet.cells.get("B6").value = "cherry";
                worksheet.cells.get("C6").value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                // A new PivotTable shows the expand/collapse buttons by default.
                console.log(pivotTable.showDrill ? "True" : "False"); // This prints: True
                pivotTable.showDrill = false;
                pivotTable.calculateData();
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const reloadedWorkbook = new Workbook(new Uint8Array(await blob.arrayBuffer()));
                const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                // ShowDrill stays disabled after the workbook is saved and reloaded.
                console.log(reloadedPivotTable.showDrill ? "True" : "False"); // This prints: False
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputShowDrillButtons.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML =
                    '<p style="color: green;">Done! Drill buttons are disabled, and the setting was preserved after saving and reloading. Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Discrete Grouping of Pivot Field Items](/cells/javascript-cpp/discrete-group-pivot-fields/)
- [Top 10 Show or Filter in Pivot Table](/cells/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Refresh Pivot Table](/cells/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}