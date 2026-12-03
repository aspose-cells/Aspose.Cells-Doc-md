---
title: 展开和折叠数据透视字段项
linktitle: 展开和折叠
description: 了解如何使用 Aspose.Cells for JavaScript via C++ 展开或折叠 Excel 数据透视表中的数据透视字段项、管理整个数据透视字段的明细，以及控制展开/折叠钻取按钮。
keywords: Aspose.Cells, JavaScript via C++, 数据透视表, 展开, 折叠, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel 数据透视表
type: docs
weight: 100
url: /zh/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当数据透视表的行区域中包含多个字段时，会显示大纲。在包含外层 `category` 字段和内层 `product` 字段的大纲中，每个类别项下方都包含相应的产品项。
Aspose.Cells 提供三个彼此独立的控件来管理此大纲：
- `PivotItem.isDetailHidden` 控制单个数据透视项的展开或折叠状态。
- `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 控制字段中所有项的明细显示状态。
- `PivotTable.showDrill` 控制是否在行标签区域显示展开/折叠 `+` 和 `-` 按钮。
项状态和按钮可见性是彼此独立的两个方面。将 `showDrill` 设置为 `false` 会隐藏展开/折叠钻取按钮，但不会展开或折叠任何数据透视项。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 是无参数方法，必须在目标 `PivotField` 实例上调用。
{{% /alert %}}

## **可能的使用场景**
- 当数据透视表的行区域中包含两个或更多字段（例如 `category` 和 `product`）时，每个外层类别项下方都会显示其内层产品项。
- 大型大纲可能难以浏览。折叠选定项可生成以汇总信息为主的报告，同时允许用户根据需要展开相关项。
- Aspose.Cells 支持通过 `PivotItem.isDetailHidden` 进行项级控制，通过 `PivotField.showAllDetails()` 和 `PivotField.hideAllDetails()` 进行字段级控制，以及通过 `PivotTable.showDrill` 控制展开/折叠钻取按钮的可见性。

## **展开或折叠单个数据透视表项**
`PivotItem.isDetailHidden` 是一个可设置的布尔属性。将其设置为 `true` 可折叠该项并隐藏内层行字段生成的行。将其设置为 `false` 可展开该项并再次显示这些行。
示例大纲以 `category` 作为外层行字段，以 `product` 作为内层行字段。通过数据透视项集合获取 `fruit` 项，例如 `field.getPivotItems().get("fruit")`。
使用以下步骤控制单个项：
1. 使用 `sheet.getPivotTables().add("=A1:C6", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 先将 `category` 添加到行区域，再将 `product` 添加到行区域。将 `amount` 添加到数据区域。
3. 从数据透视表的行字段集合中获取 `category` 的 `PivotField`。
4. 将 `field.getPivotItems().get("fruit").isDetailHidden` 设置为 `true`，仅折叠 `fruit` 项。
5. 调用 `pivotTable.calculateData()` 刷新数据透视表的显示布局。
6. 再次读取 `field.getPivotItems().get("fruit").isDetailHidden`，并确认其值为 `true`。
7. 将工作簿保存为 `outputExpandCollapsePivotItem.xlsx`。
若要稍后展开同一项，请将其 `isDetailHidden` 属性设置为 `false`，并再次调用 `pivotTable.calculateData()`。
折叠 `fruit` 前的预期布局如下：
- `fruit` 的小计为 `105`，并显示 `apple`（`50`）、`banana`（`30`）和 `cherry`（`25`）。
- `vegetable` 的小计为 `60`，并显示 `carrot`（`20`）和 `potato`（`40`）。
- `Grand Total` 为 `165`。
仅折叠 `fruit` 后：
- `fruit` 的子行被隐藏，`fruit` 行显示 `105`。
- `vegetable` 保持展开并显示 `60`，其中 `carrot` 显示 `20`，`potato` 显示 `40`。
- `Grand Total` 保持为 `165`。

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

## **展开或折叠整个数据透视表字段**
`PivotField.hideAllDetails()` 会折叠选定字段中的所有项，而 `PivotField.showAllDetails()` 会展开该字段中先前已折叠的所有项。这两个方法均不接收参数。
将此操作应用于外层 `category` 字段，使每个类别下方的内层 `product` 明细随之显示或隐藏。每次操作后调用 `pivotTable.calculateData()`，以刷新显示布局。
使用以下步骤控制整个字段：
1. 创建相同的示例数据透视表，按顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 从行字段集合中获取 `category` 的 `PivotField`。
3. 调用不带参数的 `categoryField.hideAllDetails()`。
4. 调用 `pivotTable.calculateData()`。
5. 确认仅保留 `fruit`（`105`）、`vegetable`（`60`）和 `Grand Total`（`165`）。
6. 调用不带参数的 `categoryField.showAllDetails()`。
7. 再次调用 `pivotTable.calculateData()`。
8. 确认完整的大纲已恢复。
9. 将工作簿保存为 `outputExpandCollapsePivotField.xlsx`。
恢复后的大纲包含 `fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）和 `Grand Total`（`165`）。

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

## **显示或隐藏展开/折叠按钮**
`PivotTable.showDrill` 是一个普通布尔属性，默认值为 `true`。它对应于 Excel 数据透视表选项中的 **显示展开/折叠按钮** 选项。
将 `showDrill` 设置为 `false`，可隐藏行标签旁的 `+` 和 `-` 展开/折叠钻取按钮。该设置作为 `showDrill` 属性保存在数据透视表定义中，并且其值在保存并重新加载工作簿后仍会保留。
`showDrill` 仅控制按钮的可见性，不会更改数据透视项的展开或折叠状态。请勿将其与 `enableDrilldown` 混淆；后者控制双击钻取到源行，而不是大纲展开控件的显示。
使用以下步骤隐藏按钮并验证设置是否已持久化：
1. 创建相同的示例数据透视表，按顺序将 `category` 和 `product` 添加到行区域，并将 `amount` 添加到数据区域。
2. 确认新数据透视表的 `showDrill` 值为 `true`。
3. 将 `pivotTable.showDrill` 设置为 `false`，且不更改 `enableDrilldown`。
4. 调用 `pivotTable.calculateData()` 刷新数据透视表布局。
5. 将工作簿保存为 `outputShowDrillButtons.xlsx`。
6. 重新打开已保存的工作簿，检查其第一个工作表上的第一个数据透视表，并确认 `showDrill` 仍为 `false`。
此后，行标签旁不再显示 `+` 和 `-` 按钮。数据透视项保持其现有的展开状态。由于示例未显式折叠任何项，因此默认展开的大纲仍保持展开状态。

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

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/javascript-cpp/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [刷新数据透视表](/cells/zh/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}