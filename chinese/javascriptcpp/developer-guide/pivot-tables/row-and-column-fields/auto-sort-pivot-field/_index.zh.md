---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何使用 Aspose.Cells for JavaScript via C++，按标签、数据字段总计或选定行或列的值，对 Excel 数据透视表中的数据透视字段进行自动排序，以及如何读取自动排序设置。
keywords: Aspose.Cells, JavaScript via C++, 数据透视表, 自动排序, PivotField, sortBy, SortOrder, sortSetting, 总计, JavaScript, Excel 数据透视表
type: docs
weight: 110
url: /zh/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段中的项按源顺序排列。Aspose.Cells 可通过 `pivotField.sortBy` 方法自动对数据透视字段中的项进行排序，这些方法对应于 Excel 数据透视表的 **AutoSort** 选项：
- `pivotField.sortBy(SortOrder)` 按各项的标题对项进行排序，即标签排序。
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` 按数据字段的值对项进行排序。将 `null` 作为 `cellName` 参数传入，以便按总计对项进行排名；也可传入值列或值行中单元格的名称，以便仅按所选列或行对项进行排名。
- `pivotField.sortSetting` 以 `PivotFieldSortSetting` 对象的形式返回已应用的自动排序配置。
`fieldSortedBy` 参数是数据字段的从零开始的索引，该字段的值用于对项进行排名。因此，`0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 提供 `Ascending`、`Descending` 和 `Natural`，其中 `Natural` 使项保持源顺序。
应用排序后，调用 `pivotTable.calculateData()`，以使渲染后的数据透视表区域反映新的项顺序。该字段的数据透视字段项集合仍保持源顺序；只有渲染后的行和列会重新排序。因此，下面的示例读取数据透视表区域中已渲染的单元格。

{{% alert color="primary" %}}
`pivotField.isAutoSort`、`pivotField.isAscendSort`、`pivotField.autoSortField` 和 `pivotField.nonAutoSortDefault` 已弃用。两个参数的 `sortBy(SortOrder, number)` 重载和四个参数的 `sortBy(SortOrder, number, PivotLineType, cellName)` 重载也已弃用。请改用单参数和三参数的 `sortBy` 方法，并结合 `pivotField.sortSetting` 使用。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出地区的数据透视表不便于浏览。按标签以字母顺序对行字段进行排序，可以得到稳定、可预测的排列顺序。
- 当销售业绩最佳者排在最前面时，销售报告最易于阅读。按数据字段的总计以降序排序行字段，会将最高总计移到顶部。
- 当数据透视表将字段放在列区域时，通常只需关注某一行的排名，例如某个季度或某个区域的数值。按所选行或列排序，会根据该行或列的值而不是总计对项进行排名。
- 重新打开已保存工作簿的工作流可以通过 `pivotField.sortSetting` 验证现有的自动排序配置，而无需重新应用排序。

## **按标签排序**
`pivotField.sortBy(SortOrder)` 按各项的标题对数据透视字段中的项进行排序。应用于行字段时，调用 `pivotTable.calculateData()` 后，行标签将按字母升序显示。
示例数据包含三个地区，它们的源顺序不是按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.getPivotTables().add("=A1:C7", 1, 4)` 创建示例数据透视表，并直接使用返回的 `pivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
4. 对行字段调用 `regionField.sortBy(SortOrder.Ascending)`。
5. 再次调用 `pivotTable.calculateData()` 并读取渲染后的行标签。
6. 将工作簿保存为 `outputAutoSortByLabel.xlsx`。
渲染后的行从源顺序 `West`、`East`、`North` 变为下面所示的字母顺序。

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
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.sortBy(AsposeCells.SortOrder.Ascending);
                pivotTable.calculateData();
                // The rendered row labels follow the sorted captions.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += worksheet.cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                labels = labels.trim();
                console.log(labels); // This prints: East North West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByLabel.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">' + labels + '</p>' +
                    '<p>Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

{{% alert color="primary" %}}
如果该字段已应用基于值的自动排序配置，则单参数 `sortBy(SortOrder)` 调用只会更改该配置的方向，不会将字段切换回标签排序。检查 `pivotField.sortSetting.isSortByLabels`，以确认当前使用的是哪种模式。
{{% /alert %}}

## **按数据字段的总计排序**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` 按数据字段的值（而非各项的标题）对数据透视字段中的项进行排名。当 `cellName` 为 `null` 时，根据 `fieldSortedBy` 标识的数据字段的总计对项进行排名。
示例数据中，`West` 的总计为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计降序排序会将 `North` 移至顶部。
使用以下步骤按总计对行字段进行排序：
1. 创建相同的示例数据透视表，其中 `region` 位于行区域，`sales` 是唯一的数据字段。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.Descending, 0, null)`，以使用索引为 `0` 的数据字段的总计对各地区进行排名。
4. 再次调用 `pivotTable.calculateData()` 并读取渲染后的行标签。
5. 将工作簿保存为 `outputAutoSortByGrandTotal.xlsx`。
渲染后的行从 `West`、`East`、`North` 变为以下排名。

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
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                // fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
                regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                pivotTable.calculateData();
                // North totals 80, East totals 70, and West totals 60.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                const sortedLabels = labels.trim();
                console.log(sortedLabels); // This prints: North East West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByGrandTotal.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    `<p>Regions sorted by descending grand total: <strong>${sortedLabels}</strong></p>` +
                    '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **按选定的行或列排序**
当 `cellName` 指定某个列或行中的单元格时，同一个三参数重载会根据所选列或行的值对项进行排名。对于行字段，可以选择值列中的任意单元格，无论它是主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会将该单元格解析到其所属列；对于列字段的值行也是如此。示例使用总计单元格。位于值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格）会引发参数超出范围的错误。
示例现在将 `quarter` 放在列区域。渲染后的数据透视表从单元格 `E2` 开始，因此，季度标题位于第 `3` 行，地区行位于第 `4` 至第 `6` 行，总计行位于第 `7` 行。列 `G` 包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定列对行字段进行排序：
1. 创建示例数据透视表，其中 `region` 位于行区域，`quarter` 位于列区域，`sales` 位于数据区域。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.Descending, 0, "G7")`，按 `Q2` 列的值对各地区进行排名。
4. 再次调用 `pivotTable.calculateData()` 并读取渲染后的行标签。
5. 将工作簿保存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 列中，`East` 的值为 `60`，`North` 为 `50`，`West` 为 `20`，因此按降序排序后的顺序如下。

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
        });
        document.getElementById('runExample').addEventListener('click', async () => {
            const workbook = new Workbook();
            const worksheet = workbook.worksheets.get(0);
            const cells = worksheet.cells;
            cells.get("A1").value = "region";
            cells.get("B1").value = "quarter";
            cells.get("C1").value = "sales";
            cells.get("A2").value = "West";
            cells.get("B2").value = "Q1";
            cells.get("C2").value = 40;
            cells.get("A3").value = "East";
            cells.get("B3").value = "Q1";
            cells.get("C3").value = 10;
            cells.get("A4").value = "West";
            cells.get("B4").value = "Q2";
            cells.get("C4").value = 20;
            cells.get("A5").value = "East";
            cells.get("B5").value = "Q2";
            cells.get("C5").value = 60;
            cells.get("A6").value = "North";
            cells.get("B6").value = "Q1";
            cells.get("C6").value = 30;
            cells.get("A7").value = "North";
            cells.get("B7").value = "Q2";
            cells.get("C7").value = 50;
            const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
            pivotTable.calculateData();
            const regionField = pivotTable.rowFields.get(0);
            // G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
            regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
            pivotTable.calculateData();
            // East has 60, North has 50, and West has 20 in the Q2 column.
            let labels = "";
            const tableRange = pivotTable.tableRange1;
            for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
                labels += cells.get(row, tableRange.startColumn).stringValue + " ";
            }
            labels = labels.trim();
            console.log(labels); // This prints: East North West
            document.getElementById('result').textContent = labels;
            const outputData = workbook.save(SaveFormat.Xlsx);
            const blob = new Blob([outputData]);
            const downloadLink = document.getElementById('downloadLink');
            downloadLink.href = URL.createObjectURL(blob);
            downloadLink.download = "outputAutoSortBySelectedColumn.xlsx";
            downloadLink.style.display = "block";
            document.getElementById('result').innerHTML +=
                '<p style="color: green;">Done! Click the download link to get the result file.</p>';
        });
    </script>
</html>
```

列字段的排序方式相同，但此时选定单元格用于标识行。总计列位于 `H` 列，第 `4` 行是 `West` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中，`Q1` 的值为 `40`，`Q2` 为 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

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
            document.getElementById("runExample").addEventListener("click", () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const quarterField = pivotTable.columnFields.get(0);
                // H4 is the grand-total cell of the West row, so quarters rank by West values.
                quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
                pivotTable.calculateData();
                // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
                let headers = "";
                const tableRange = pivotTable.tableRange1;
                const headerRow = tableRange.startRow + 1;
                for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
                    headers += worksheet.cells.get(headerRow, col).stringValue + " ";
                }
                const printedHeaders = headers.trim();
                console.log(printedHeaders); // This prints: Q1 Q2 Grand Total
                document.getElementById("result").innerHTML =
                    "<p>" + printedHeaders + "</p>" +
                    "<p style=\"color: green;\">Done! Click the download link to get the result file.</p>";
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortBySelectedRow.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</html>
```

## **获取自动排序设置**
`pivotField.sortSetting` 以 `PivotFieldSortSetting` 对象的形式返回当前应用于该字段的自动排序配置。其成员指示该字段的排序方式：
- `sortType` 返回排序方向：`0` 表示 `Ascending`，`1` 表示 `Descending`，`2` 表示 `Natural`，后者使项保持源顺序。新字段返回 `2`。
- `isSortByLabels` 在项按各项的标题排序时返回 `1`，否则返回 `0`。
- `sortBy` 返回用于对项进行排名的数据字段索引（从零开始）；当字段按标签排序时返回 `-1`。
- `cell` 返回标识所选值列或行的单元格名称；按标签排序和按总计排序时返回空字符串；`JSON.stringify(cell)` 会输出 `""`，如下例所示。
- `lineTypeSortedBy` 在项按总计排名时返回 `2`（`GrandTotal`），按所选行或列排名时返回 `0`（`Regular`）。按标签排序时也会返回 `2`，因此应通过 `isSortByLabels` 区分不同的排序模式。
- `isSimpleSort` 对新字段返回 `1`，应用 `sortBy` 方法后仍保持为 `1`。
配置随数据透视表一并存储，保存并重新加载工作簿后仍然保留。

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title>Aspose.Cells PivotTable Auto Sort Example</title>
    </head>
    <body>
        <h1>Aspose.Cells PivotTable Auto Sort Example</h1>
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
                    const worksheet = workbook.worksheets.get(0);
                    const cells = worksheet.cells;
                    cells.get("A1").value = "region";
                    cells.get("B1").value = "quarter";
                    cells.get("C1").value = "sales";
                    cells.get("A2").value = "West";
                    cells.get("B2").value = "Q1";
                    cells.get("C2").value = 40;
                    cells.get("A3").value = "East";
                    cells.get("B3").value = "Q1";
                    cells.get("C3").value = 10;
                    cells.get("A4").value = "West";
                    cells.get("B4").value = "Q2";
                    cells.get("C4").value = 20;
                    cells.get("A5").value = "East";
                    cells.get("B5").value = "Q2";
                    cells.get("C5").value = 60;
                    cells.get("A6").value = "North";
                    cells.get("B6").value = "Q1";
                    cells.get("C6").value = 30;
                    cells.get("A7").value = "North";
                    cells.get("B7").value = "Q2";
                    cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                    pivotTable.calculateData();
                    const setting = regionField.sortSetting;
                    console.log(setting.sortType); // This prints: 1
                    console.log(setting.isSortByLabels); // This prints: 0
                    console.log(setting.sortBy); // This prints: 0
                    console.log(JSON.stringify(setting.cell)); // This prints: ""
                    console.log(setting.lineTypeSortedBy); // This prints: 2
                    console.log(setting.isSimpleSort); // This prints: 1
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    // The auto sort configuration survives saving and reloading the workbook.
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedSetting = reloadedWorkbook.worksheets
                        .get(0)
                        .pivotTables.get(0)
                        .rowFields.get(0)
                        .sortSetting;
                    console.log(reloadedSetting.sortType); // This prints: 1
                    const downloadLink = document.getElementById("downloadLink");
                    const blob = new Blob([outputData], {
                        type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                    });
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputAutoSortSettings.xlsx";
                    downloadLink.style.display = "block";
                    const details = [
                        `setting.sortType = ${setting.sortType}`,
                        `setting.isSortByLabels = ${setting.isSortByLabels}`,
                        `setting.sortBy = ${setting.sortBy}`,
                        `setting.cell = ${JSON.stringify(setting.cell)}`,
                        `setting.lineTypeSortedBy = ${setting.lineTypeSortedBy}`,
                        `setting.isSimpleSort = ${setting.isSimpleSort}`,
                        `reloadedSetting.sortType = ${reloadedSetting.sortType}`
                    ].join("\n");
                    document.getElementById("result").innerHTML =
                        '<p style="color: green;">Done! Click the download link to get the result file.</p>' +
                        '<pre style="white-space: pre-wrap;"></pre>';
                    document.querySelector("#result pre").textContent = details;
                });
            });
        </script>
    </body>
</html>
```

## **相关文章**
- [在数据透视表中对数据透视字段进行分组](/cells/zh/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/javascript-cpp/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}