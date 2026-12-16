---
title: 更改数据透视字段布局
linktitle: 更改布局
description: 了解如何通过 Aspose.Cells for JavaScript via C++ 使用大纲形式、紧凑形式、表格形式和可配置的数据透视表小计功能，更改数据透视表中嵌套行字段的布局。
keywords: Aspose.Cells, JavaScript via C++, 数据透视表, 数据透视字段, showInOutlineForm, showInCompactForm, showSubtotalAtTop, 大纲形式, 紧凑形式, 表格形式, 小计
type: docs
weight: 130
url: /zh/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
当两个或多个字段放在数据透视表的行区域中时，例如 `region` 位于 `quarter` 上方，内层字段的项会嵌套在外层字段的项之下。本页显示的默认值和呈现结果已针对 Aspose.Cells for JavaScript via C++ 26.11 进行核对。
Aspose.Cells 通过外层 `PivotField` 的三个可读写布尔属性控制这种嵌套关系。这些属性对应 Excel 的“字段设置”对话框中 **布局和打印** 选项卡下的以下选项：
- `showInOutlineForm`: **以大纲形式显示项目标签**
- `showInCompactForm`: **在同一列中显示下一个字段的标签（紧凑形式）**
- `showSubtotalAtTop`: **在组顶部显示小计**
- **`PivotField.showInOutlineForm`**
  - 这是一个可读写的布尔属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 将其设置为 `false` 会关闭大纲布局并生成表格布局。
  - 在表格布局中，第一个嵌套项与外层标签共用一行；外层标签不会在后续明细行中重复显示；每个组均以单独的小计行结束，例如 `West Total`。
- **`PivotField.showInCompactForm`**
  - 这是一个可读写的布尔属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当该属性为 `true` 时，嵌套字段的标签与外层字段的标签显示在同一列中。
  - 将其设置为 `false` 会使嵌套字段拥有独立的一列，从而生成非紧凑的大纲形式。
  - 紧凑形式是大纲布局的一种子模式。因此，只有在 `showInOutlineForm` 保持为 `true` 时，`showInCompactForm` 才会影响呈现效果。
- **`PivotField.showSubtotalAtTop`**
  - 这是一个可读写的布尔属性。
  - 在新创建的数据透视表中，其默认值为 `true`。
  - 当其值为 `true` 时，外层项的小计显示在该组顶部、外层项自身所在的行中。
  - 将其设置为 `false` 会将小计置于该组明细行之后的单独一行中，该行的标签由项名称后跟单词 `Total` 组成，例如 `West Total`。

{{% alert color="primary" %}}
这三个属性会相互影响。仅当 `showInOutlineForm` 为 `true` 时，`showInCompactForm` 才会影响呈现效果。当 `showInOutlineForm = false` 时，无论 `showSubtotalAtTop` 的值如何，生成的表格布局都会在各组下方显示小计行。
{{% /alert %}}

将这些属性应用于外层行字段，即其下包含嵌套字段项的字段。更改属性后，调用 `pivotTable.calculateData()`，使呈现的数据透视表区域反映新布局。属性值存储在数据透视表定义中，保存并重新加载工作簿后仍然保留。
Aspose.Cells 还提供以下无需参数的快捷方法，可应用于整个数据透视表：
- `PivotTable.showInCompactForm()` 为所有行字段同时启用大纲形式和紧凑形式。
- `PivotTable.showInOutlineForm()` 为所有行字段启用大纲形式并关闭紧凑形式。
- `PivotTable.showInTabularForm()` 为所有行字段同时关闭大纲形式和紧凑形式。
`showInTabularForm()` 是 `PivotTable` 方法。对于单个字段，将该字段的 `showInOutlineForm` 属性设置为 `false` 即可切换到表格布局。

## **可能的用法场景**
- **减少水平宽度：** 在大纲形式下，包含多个嵌套行字段的报告会变宽，因为每个字段都占用一列。紧凑形式将行标签保留在同一列中，从而节省水平空间。
- **生成表格形式的列表：** 某些阅读者更倾向于以下列表形式：每个组以并排显示的外层标签和第一个内层项开始，随后列出其余明细行，最后以单独的小计行结束。关闭大纲布局即可生成此结果。
- **创建会计风格报表：** 会计报表可能需要将每个小计放在其所在组的明细行之后。将 `showSubtotalAtTop` 设置为 `false` 可将每个小计移至组底部。

## **在单独列中显示嵌套标签**
`PivotField.showInCompactForm` 控制嵌套字段的标签是否与外层字段的标签共用同一列。通过 Aspose.Cells 创建的数据透视表初始采用紧凑形式。
1. 创建示例工作簿和数据透视表。
2. 将 `region` 和 `quarter` 依次添加到行区域，将 `sales` 添加到数据区域，然后调用 `calculateData()`。
3. 从呈现的单元格中读取默认紧凑布局。
4. 将 `pivotTable.rowFields.get(0)` 的 `showInCompactForm` 设置为 `false`，然后再次调用 `calculateData()`。
5. 读取大纲布局，并将工作簿保存为 `outputPivotFieldOutlineForm.xlsx`。
更改前，布局如下：
- `E2` 包含 `Row Labels`。
- `E4` 包含 `Q1`。
- `F3` 包含 `60`。
- 季度标签与区域标签共用 E 列，而值位于 F 列。
- 呈现的数据透视区域占用 `E2:F12`。
将 `showInCompactForm` 设置为 `false` 后，嵌套标签会移至独立列，而大纲布局仍保持启用。此时布局如下：
- `F2` 包含 `quarter`。
- `F4` 包含 `Q1`。
- `G3` 包含 `60`。
- 嵌套标签现在位于 F 列，而值位于 G 列。
- 呈现的数据透视区域扩展为 `E2:G12`。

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById('runExample').addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
                console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                regionField.showInCompactForm = false;
                pivotTable.calculateData();
                console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
                console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q1
                console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 60
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldOutlineForm.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **关闭大纲布局**
`PivotField.showInOutlineForm` 控制字段是否使用大纲布局。将其设置为 `false` 会关闭该布局并生成表格布局：
- 第一个嵌套项与外层标签共用一行。
- 该组后续明细行中不会重复显示外层标签。
- 每个组均以单独的小计行结束。
- 当 `showInOutlineForm` 为 `false` 时，`showInCompactForm` 不起作用，因此示例保留其默认值。
1. 从头创建相同的示例数据透视表。
2. 将 `pivotTable.rowFields.get(0)` 的 `showInOutlineForm` 设置为 `false`，然后调用 `calculateData()`。
3. 从呈现的单元格中读取表格布局。
4. 将工作簿保存为 `outputPivotFieldTabularLayout.xlsx`。
表格布局占用 `E2:G12`。其表头为：`E2` 中的 `Row Labels`、`F2` 中的 `quarter` 以及 `G2` 中的 `Sum of sales`。
`West` 组占据第 3–5 行：
- `E3` 为 `West`，`F3` 为 `Q1`，`G3` 为 `40`。
- `F4` 为 `Q2`，`G4` 为 `20`。第 4 行中不包含区域标签。
- `E5` 为 `West Total`，`G5` 为 `60`。
`East` 组占据第 6–8 行：
- `E6` 为 `East`，`F6` 为 `Q1`，`G6` 为 `10`。
- `F7` 为 `Q2`，`G7` 为 `60`。
- `E8` 为 `East Total`，`G8` 为 `70`。
`North` 组占据第 9–11 行：
- `E9` 为 `North`，`F9` 为 `Q1`，`G9` 为 `30`。
- `F10` 为 `Q2`，`G10` 为 `50`。
- `E11` 为 `North Total`，`G11` 为 `80`。
`E12` 为 `Grand Total`，`G12` 为 `210`。在此布局中，无论 `showSubtotalAtTop` 的值如何，每个组下方都会显示单独的小计行。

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById('runExample').addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.showInOutlineForm = false;
                pivotTable.calculateData();
                const outputLines = [];
                const printCell = (address) => {
                    const line = address + ": " + worksheet.cells.get(address).stringValue;
                    outputLines.push(line);
                    console.log(line);
                };
                printCell("E2"); // This prints: E2: Row Labels
                printCell("F2"); // This prints: F2: quarter
                printCell("G2"); // This prints: G2: Sum of sales
                printCell("E3"); // This prints: E3: West
                printCell("F3"); // This prints: F3: Q1
                printCell("G3"); // This prints: G3: 40
                printCell("F4"); // This prints: F4: Q2
                printCell("G4"); // This prints: G4: 20
                printCell("E5"); // This prints: E5: West Total
                printCell("G5"); // This prints: G5: 60
                printCell("E6"); // This prints: E6: East
                printCell("F6"); // This prints: F6: Q1
                printCell("G6"); // This prints: G6: 10
                printCell("F7"); // This prints: F7: Q2
                printCell("G7"); // This prints: G7: 60
                printCell("E8"); // This prints: E8: East Total
                printCell("G8"); // This prints: G8: 70
                printCell("E9"); // This prints: E9: North
                printCell("F9"); // This prints: F9: Q1
                printCell("G9"); // This prints: G9: 30
                printCell("F10"); // This prints: F10: Q2
                printCell("G10"); // This prints: G10: 50
                printCell("E11"); // This prints: E11: North Total
                printCell("G11"); // This prints: G11: 80
                printCell("E12"); // This prints: E12: Grand Total
                printCell("G12"); // This prints: G12: 210
                const result = document.getElementById('result');
                result.textContent = '';
                const pre = document.createElement('pre');
                pre.style.whiteSpace = 'pre-wrap';
                pre.textContent = outputLines.join('\n');
                result.appendChild(pre);
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldTabularLayout.xlsx";
                downloadLink.style.display = "block";
                const doneMessage = document.createElement('p');
                doneMessage.style.color = "green";
                doneMessage.textContent = "Done! Click the download link to get the result file.";
                result.appendChild(doneMessage);
            });
        });
    </script>
</html>
```

## **在明细行下方显示小计**
`PivotField.showSubtotalAtTop` 控制外层项小计的位置。在默认紧凑布局中，该属性为 `true`，区域的小计显示在该组顶部、区域自身所在的行中。当该属性为 `false` 时，区域行保留标签但不包含值，随后是明细行，最后由单独的一行（例如 `West Total`）结束该组。
1. 从头创建示例数据透视表并调用 `calculateData()`。
2. 输出 `regionField.showSubtotalAtTop` 并读取 `F3`，以显示默认的顶部小计布局。
3. 将 `regionField.showSubtotalAtTop` 设置为 `false`，然后再次调用 `calculateData()`。
4. 读取新布局，并将工作簿保存为 `outputPivotFieldSubtotalsAtBottom.xlsx`。
5. 重新加载保存的工作簿，再次获取 `rowFields.get(0)`，并读取 `showSubtotalAtTop`，以表明该设置存储在数据透视表中。
更改前，数据透视区域占用 `E2:F12`：
- `E3` 为 `West`，`F3` 为 `60`。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `East`。
更改后，数据透视区域占用 `E2:F15`：
- `E3` 仍为 `West`，但 `F3` 为空。
- `E4` 为 `Q1`，`F4` 为 `40`。
- `E5` 为 `Q2`，`F5` 为 `20`。
- `E6` 为 `West Total`，`F6` 为 `60`。
- `East` 组占据第 7–10 行，并以第 10 行的 `East Total` 和 `70` 结束。
- `North` 组占据第 11–14 行，并以第 14 行的 `North Total` 和 `80` 结束。
- `E15` 为 `Grand Total`，`F15` 为 `210`。
单独的小计行位于每个组的底部。由于三个区域组各自新增一行独立的小计，数据透视区域的高度增加了三行。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Pivot Field Subtotals at Bottom Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Pivot Field Subtotals at Bottom Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                const { Workbook, SaveFormat } = AsposeCells;
                document.getElementById("runExample").addEventListener("click", async () => {
                    const workbook = new Workbook();
                    const worksheet = workbook.worksheets.get(0);
                    worksheet.cells.get("A1").value = "region";
                    worksheet.cells.get("B1").value = "quarter";
                    worksheet.cells.get("C1").value = "sales";
                    worksheet.cells.get("A2").value = "West";
                    worksheet.cells.get("B2").value = "Q1";
                    worksheet.cells.get("C2").value = 40;
                    worksheet.cells.get("A3").value = "East";
                    worksheet.cells.get("B3").value = "Q1";
                    worksheet.cells.get("C3").value = 10;
                    worksheet.cells.get("A4").value = "West";
                    worksheet.cells.get("B4").value = "Q2";
                    worksheet.cells.get("C4").value = 20;
                    worksheet.cells.get("A5").value = "East";
                    worksheet.cells.get("B5").value = "Q2";
                    worksheet.cells.get("C5").value = 60;
                    worksheet.cells.get("A6").value = "North";
                    worksheet.cells.get("B6").value = "Q1";
                    worksheet.cells.get("C6").value = 30;
                    worksheet.cells.get("A7").value = "North";
                    worksheet.cells.get("B7").value = "Q2";
                    worksheet.cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: True
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
                    regionField.showSubtotalAtTop = false;
                    pivotTable.calculateData();
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: False
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    const f3 = worksheet.cells.get("F3").stringValue;
                    console.log("F3 is empty: " + (f3 === "" ? "True" : "False")); // This prints: F3 is empty: True
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
                    console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
                    console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
                    const f7 = worksheet.cells.get("F7").stringValue;
                    console.log("F7 is empty: " + (f7 === "" ? "True" : "False")); // This prints: F7 is empty: True
                    console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
                    console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
                    console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
                    console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
                    console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
                    console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
                    console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
                    const f11 = worksheet.cells.get("F11").stringValue;
                    console.log("F11 is empty: " + (f11 === "" ? "True" : "False")); // This prints: F11 is empty: True
                    console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
                    console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
                    console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
                    console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
                    console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
                    console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
                    console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
                    console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    const blob = new Blob([outputData]);
                    const downloadLink = document.getElementById("downloadLink");
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputPivotFieldSubtotalsAtBottom.xlsx";
                    downloadLink.style.display = "block";
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                    const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                    const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop after reload: " + (reloadedRegionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop after reload: False
                    document.getElementById("result").innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
                });
            });
        </script>
    </body>
</html>
```

## **相关文章**
- [自动排序数据透视字段](/cells/zh/javascript-cpp/auto-sort-pivot-field/)
- [手动排序数据透视字段](/cells/zh/javascript-cpp/manual-sort-pivot-field/)
- [展开和折叠数据透视字段项目](/cells/zh/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [在数据透视表中对数据透视字段进行分组](/cells/zh/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项目的离散分组](/cells/zh/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}