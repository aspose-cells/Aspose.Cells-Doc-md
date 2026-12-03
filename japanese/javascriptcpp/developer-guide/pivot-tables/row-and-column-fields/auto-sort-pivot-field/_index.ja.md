---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel のピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Aspose.Cells for JavaScript via C++ で自動並べ替えの設定を読み取る方法を学びます。
keywords: Aspose.Cells, JavaScript via C++, ピボットテーブル, 自動並べ替え, PivotField, sortBy, SortOrder, sortSetting, 総合計, JavaScript, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順に保持されます。Aspose.Cells では、Excel のピボットテーブルの **AutoSort** オプションに対応する `pivotField.sortBy` メソッドを使って、ピボットフィールドの項目を自動的に並べ替えできます。
- `pivotField.sortBy(SortOrder)` は、項目のキャプションに基づいて項目を並べ替えます。これはラベルによる並べ替えです。
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` は、データフィールドの値に基づいて項目を並べ替えます。`cellName` 引数に `null` を渡すと、項目を総合計の値に基づいて順位付けします。値列または値行内のセル名を渡すと、選択した列または行の値のみに基づいて順位付けします。
- `pivotField.sortSetting` は、適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`fieldSortedBy` 引数は、項目の順位付けに使用するデータフィールドのゼロベースインデックスです。つまり、`0` はデータ領域の最初のフィールド、`1` は 2 つ目のフィールドを参照します。`SortOrder` には `Ascending`、`Descending`、`Natural` があり、`Natural` は項目をソース順に保持します。
並べ替えを適用した後、`pivotTable.calculateData()` を呼び出して、レンダリングされたピボットテーブル領域が新しい項目順序を反映するようにします。フィールドのピボット項目コレクションはソース順を保持します。並べ替えられるのはレンダリングされた行と列のみです。そのため、以下の例ではピボット領域のレンダリングされたセルを読み取ります。

{{% alert color="primary" %}}
`pivotField.isAutoSort`、`pivotField.isAscendSort`、`pivotField.autoSortField`、`pivotField.nonAutoSortDefault` は非推奨です。2 引数の `sortBy(SortOrder, number)` オーバーロードと 4 引数の `sortBy(SortOrder, number, PivotLineType, cellName)` オーバーロードも非推奨です。代わりに、1 引数および 3 引数の `sortBy` メソッドを `pivotField.sortSetting` と併用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順で地域を一覧するピボットテーブルは、読み取りにくいものです。行フィールドをラベルに基づいてアルファベット順に並べ替えると、安定かつ予測可能な順序になります。
- 売上レポートでは、最も高い成果を記録している項目を先頭に表示すると読みやすくなります。データフィールドの総合計に基づいて行フィールドを降順で並べ替えると、合計が最大の項目が先頭に移ります。
- ピボットテーブルがフィールドを列領域に配置した場合、注目したい順位付けは、単一四半期や単一地域などの特定の 1 行だけに基づく場合がよくあります。選択した行または列で並べ替えると、総合計ではなく、その特定の行または列の値に基づいて項目を順位付けします。
- 保存済みのワークブックを再度開くワークフローでは、並べ替えを適用し直すことなく、`pivotField.sortSetting` を通じて既存の自動並べ替え設定を確認できます。

## **ラベルによる並べ替え**
`pivotField.sortBy(SortOrder)` は、ピボットフィールドの項目をキャプションに基づいて並べ替えます。行フィールドに適用すると、`pivotTable.calculateData()` の呼び出し後、行ラベルがアルファベット順（昇順）で表示されます。
サンプルデータには、ソース順が `West`、`East`、`North` である 3 つの地域が含まれます。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルで並べ替えます。
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` でサンプルのピボットテーブルを作成し、返された `pivotTable` を直接使用します。
2. `region` を行領域、`sales` をデータ領域に追加します。
3. ピボット領域の内容が生成されるように、`pivotTable.calculateData()` を 1 回呼び出します。
4. 行フィールドに対して `regionField.sortBy(SortOrder.Ascending)` を呼び出します。
5. `pivotTable.calculateData()` を再度呼び出し、レンダリングされた行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
レンダリングされた行は、ソース順の `West`、`East`、`North` から、以下のようなアルファベット順になります。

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
フィールドに値に基づく自動並べ替え設定がすでに適用されている場合、1 引数の `sortBy(SortOrder)` 呼び出しは、その設定の並べ替え方向のみを変更します。フィールドをラベルによる並べ替えに戻すことはありません。現在のモードを確認するには、`pivotField.sortSetting.isSortByLabels` を参照してください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` は、キャプションではなくデータフィールドの値に基づいて項目を順位付けします。`cellName` が `null` の場合、項目は `fieldSortedBy` で指定されたデータフィールドの総合計に基づいて順位付けされます。
サンプルデータでは、地域合計は `West` が `60`、`East` が `70`、`North` が `80` となります。そのため、総合計による降順の並べ替えでは `North` が先頭になります。
次の手順で、行フィールドを総合計で並べ替えます。
1. 前述と同じサンプルのピボットテーブルを作成し、`region` を行領域、`sales` を唯一のデータフィールドとして配置します。
2. ピボット領域の内容が生成されるように、`pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrder.Descending, 0, null)` を呼び出し、インデックス `0` のデータフィールドの総合計に基づいて地域を順位付けします。
4. `pivotTable.calculateData()` を再度呼び出し、レンダリングされた行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
レンダリングされた行は、`West`、`East`、`North` から、次の順位になります。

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

## **選択した行または列による並べ替え**
同じ 3 引数のオーバーロードでは、`cellName` に選択した列または行内のセルを指定すると、その 1 列または 1 行の値に基づいて項目を順位付けします。行フィールドの場合、値列内の任意のセルを使用できます。データ領域のセル、総合計セル、列ヘッダーセルのいずれでも構いません。Aspose.Cells が指定されたセルを所属する列に対応付けるためです。列フィールドの値行についても同様です。以下の例では総合計セルを使用します。行ラベルセルやピボット領域外など、値列外のセルを指定すると、引数が範囲外であるエラーが発生します。
サンプルでは、`quarter` を列領域に配置します。レンダリングされたピボットはセル `E2` から始まるため、四半期のヘッダーは行 `3` に、地域行は行 `4` から `6` に配置され、総合計行は行 `7` になります。列 `G` には `Q2` の値が入り、`G7` は `Q2` 列の総合計セルとなります。
次の手順で、行フィールドを選択した列で並べ替えます。
1. `region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置して、サンプルのピボットテーブルを作成します。
2. ピボット領域の内容が生成されるように、`pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrder.Descending, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. `pivotTable.calculateData()` を再度呼び出し、レンダリングされた行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は `East` が `60`、`North` が `50`、`West` が `20` なので、降順の並べ替えにより次の順序になります。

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

列フィールドも同様に並べ替えできますが、選択したセルは行を指定します。総合計列は列 `H`、`West` 行は行 `4` なので、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` が `40`、`Q2` が `20` のため、この行の値に基づいて降順で並べ替えると、`Q1` が `Q2` より前に配置されます。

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

## **自動並べ替え設定の取得**
`pivotField.sortSetting` は、フィールドに現在適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして返します。そのメンバーは、フィールドの並べ替え方法を示します。
- `sortType` は並べ替え方向を返します。`0` は `Ascending`、`1` は `Descending`、`2` は `Natural` を表し、`Natural` は項目をソース順に保持します。新規フィールドでは `2` が返されます。
- `isSortByLabels` は、項目をキャプションに基づいて並べ替える場合は `1`、それ以外の場合は `0` を返します。
- `sortBy` は、項目の順位付けに使用するデータフィールドのゼロベースインデックスを返します。フィールドをラベルに基づいて並べ替える場合は `-1` を返します。
- `cell` は、選択した値列または行を識別するセル名を返します。ラベルによる並べ替えや総合計による並べ替えでは空文字列を返します。以下の例に示すように、`JSON.stringify(cell)` は `""` を出力します。
- `lineTypeSortedBy` は、項目を総合計で順位付けする場合は `2`（`GrandTotal`）、選択した行または列で順位付けする場合は `0`（`Regular`）を返します。ラベルによる並べ替えでも `2` が返されるため、総合計による並べ替えとラベルによる並べ替えを区別するには、`isSortByLabels` メンバーを確認します。
- `isSimpleSort` は、新規フィールドでは `1` を返し、`sortBy` メソッドの適用後も `1` のままです。
この設定はピボットテーブルとともに保存され、ワークブックを保存して再読み込みした後にも保持されます。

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

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/javascript-cpp/discrete-group-pivot-fields/)
- [ピボットテーブルでの上位 10 件の表示またはフィルター処理](/cells/ja/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}