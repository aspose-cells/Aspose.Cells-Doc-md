---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: Aspose.Cells for JavaScript via C++ で、入れ子になったピボットテーブルの行フィールドのレイアウトをアウトライン形式、コンパクト形式、表形式で変更し、ピボットテーブルの小計位置を設定する方法を学びます。
keywords: Aspose.Cells, JavaScript via C++, ピボットテーブル, ピボットフィールド, showInOutlineForm, showInCompactForm, showSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
2 つ以上のフィールドをピボットテーブルの行領域に配置した場合（`region` の下に `quarter` を配置する例のように）、内側のフィールドの項目は外側のフィールドの項目の下にネストされます。このページで示している既定値と表示結果は、Aspose.Cells for JavaScript via C++ 26.11 を使用して検証されました。
Aspose.Cells は、外側の `PivotField` の 3 つの読み書き可能な Boolean 型プロパティによって、このネストを制御します。これらのプロパティは、Excel の「フィールドの設定」ダイアログの **「レイアウトと印刷」** タブにある次の各オプションに対応します。
- `showInOutlineForm`: **項目ラベルをアウトライン形式で表示**
- `showInCompactForm`: **次のフィールドのラベルを同じ列に表示（コンパクト形式）**
- `showSubtotalAtTop`: **グループの上部に小計を表示**
- **`PivotField.showInOutlineForm`**
  - 読み書き可能な Boolean 型プロパティです。
  - 新規作成したピボットテーブルでの既定値は `true` です。
  - `false` に設定すると、アウトラインレイアウトが無効になり、表形式レイアウトになります。
  - 表形式レイアウトでは、最初のネストされた項目が外側のラベルと同じ行に位置します。後続の詳細行には外側のラベルが繰り返されず、各グループは `West Total` のような独立した小計行で終わります。
- **`PivotField.showInCompactForm`**
  - 読み書き可能な Boolean 型プロパティです。
  - 新規作成したピボットテーブルでの既定値は `true` です。
  - `showInCompactForm` が `true` の場合、ネストされたフィールドのラベルは外側のフィールドのラベルと同じ列に表示されます。
  - `false` に設定すると、ネストされたフィールドに専用の列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトラインレイアウトのサブモードです。したがって、`showInOutlineForm` が `true` の場合のみ、`showInCompactForm` が表示結果に影響します。
- **`PivotField.showSubtotalAtTop`**
  - 読み書き可能な Boolean 型プロパティです。
  - 新規作成したピボットテーブルでの既定値は `true` です。
  - `true` の場合、外側の項目の小計は、その項目の行に表示され、グループの先頭に位置します。
  - `false` に設定すると、小計はグループの詳細行の後の独立した行に配置されます。この行のラベルは、項目名の後に `Total` を付けたもの（例: `West Total`）になります。

{{% alert color="primary" %}}
この 3 つのプロパティは互いに影響します。`showInCompactForm` は `showInOutlineForm` が `true` の場合のみ表示結果に影響します。また、`showInOutlineForm = false` によって生成される表形式レイアウトでは、`showSubtotalAtTop` の値にかかわらず、小計行が各グループの下に表示されます。
{{% /alert %}}

これらのプロパティは、外側の行フィールド（つまり、その項目の下にネストされたフィールドが表示されるフィールド）に適用します。プロパティを変更したら、レンダリングされるピボットテーブルの範囲に新しいレイアウトが反映されるように `pivotTable.calculateData()` を呼び出します。プロパティ値はピボットテーブルの定義に保存され、ワークブックを保存して再度読み込んでも保持されます。
Aspose.Cells は、ピボットテーブル全体に対する次の引数なしのショートカットメソッドも提供します。
- `PivotTable.showInCompactForm()` は、すべての行フィールドについてアウトライン形式とコンパクト形式を有効にします。
- `PivotTable.showInOutlineForm()` は、すべての行フィールドについてアウトライン形式を有効にし、コンパクト形式を無効にします。
- `PivotTable.showInTabularForm()` は、すべての行フィールドについてアウトライン形式とコンパクト形式の両方を無効にします。
`showInTabularForm()` は `PivotTable` のメソッドです。単一のフィールドを表形式にするには、そのフィールドの `showInOutlineForm` プロパティを `false` に設定します。

## **考えられる使用シナリオ**
- **水平幅を削減する:** 複数のネストされた行フィールドを持つレポートは、アウトライン形式では各フィールドが 1 列を占めるため幅広くなります。コンパクト形式では、行ラベルを 1 列にまとめて水平方向のスペースを節約できます。
- **表形式の一覧を生成する:** 一部の読み手は、各グループの先頭で外側のラベルと最初の内側の項目が横に並び、残りの詳細行が続き、末尾に独立した小計行がある一覧を好みます。アウトラインレイアウトを無効にすると、この形式になります。
- **会計スタイルレポートを作成する:** 会計レポートでは、各小計をグループの詳細行の後に置く必要があります。`showSubtotalAtTop` を `false` に設定すると、各小計がグループの下端に移動します。

## **ネストされたラベルを別の列に表示**
`PivotField.showInCompactForm` は、ネストされたフィールドのラベルが外側のフィールドと同じ列に表示されるかどうかを制御します。Aspose.Cells で作成したピボットテーブルは、コンパクト形式から始まります。
1. サンプルのワークブックとピボットテーブルを作成します。
2. `region` の後に `quarter` を行領域に追加し、`sales` をデータ領域に追加してから `calculateData()` を呼び出します。
3. 表示されたセルから既定のコンパクトレイアウトを読み取ります。
4. `pivotTable.rowFields.get(0)` の `showInCompactForm` を `false` に設定し、再度 `calculateData()` を呼び出します。
5. アウトラインレイアウトを読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` には `Row Labels` が表示されます。
- `E4` には `Q1` が表示されます。
- `F3` には `60` が表示されます。
- 四半期のラベルは地域ラベルと同じ E 列にあり、値は F 列にあります。
- 表示されたピボット領域は `E2:F12` を占めます。
`showInCompactForm` を `false` に設定すると、ネストされたラベルが専用列に移動し、アウトラインレイアウトは有効なままです。このときのレイアウトは次のとおりです。
- `F2` には `quarter` が表示されます。
- `F4` には `Q1` が表示されます。
- `G3` には `60` が表示されます。
- ネストされたラベルは F 列にあり、値は G 列にあります。
- 表示されたピボット領域は `E2:G12` まで広がります。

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

## **アウトラインレイアウトを無効にする**
`PivotField.showInOutlineForm` は、フィールドがアウトラインレイアウトを使用するかどうかを制御します。`false` に設定すると、このレイアウトが無効になり、表形式レイアウトになります。
- 最初のネストされた項目が外側のラベルと同じ行に位置します。
- そのグループの後続詳細行には外側のラベルが繰り返されません。
- 各グループは独立した小計行で終わります。
- `showInOutlineForm` が `false` の間、`showInCompactForm` は効果を持たないため、この例では既定値のままにします。
1. 同じサンプルのピボットテーブルを最初から作成します。
2. `pivotTable.rowFields.get(0)` の `showInOutlineForm` を `false` に設定し、`calculateData()` を呼び出します。
3. 表示されたセルから表形式レイアウトを読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式レイアウトは `E2:G12` を占めます。ヘッダーは `E2` の `Row Labels`、`F2` の `quarter`、`G2` の `Sum of sales` です。
`West` グループは 3～5 行目に配置されます。
- `E3` は `West`、`F3` は `Q1`、`G3` は `40` です。
- `F4` は `Q2`、`G4` は `20` です。4 行目には地域ラベルがありません。
- `E5` は `West Total`、`G5` は `60` です。
`East` グループは 6～8 行目に配置されます。
- `E6` は `East`、`F6` は `Q1`、`G6` は `10` です。
- `F7` は `Q2`、`G7` は `60` です。
- `E8` は `East Total`、`G8` は `70` です。
`North` グループは 9～11 行目に配置されます。
- `E9` は `North`、`F9` は `Q1`、`G9` は `30` です。
- `F10` は `Q2`、`G10` は `50` です。
- `E11` は `North Total`、`G11` は `80` です。
`E12` は `Grand Total`、`G12` は `210` です。このレイアウトでは、`showSubtotalAtTop` の値にかかわらず、各グループの下に独立した小計行が表示されます。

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

## **小計を詳細行の下に表示**
`PivotField.showSubtotalAtTop` は、外側の項目の小計の位置を制御します。既定のコンパクトレイアウトでは、このプロパティは `true` であり、各地域の小計は地域の行に表示され、グループの先頭に位置します。プロパティが `false` の場合、地域の行はラベルを維持しますが値は持ちません。その後、詳細行が続き、独立した行（例: `West Total`）がグループを閉じます。
1. サンプルのピボットテーブルを新規作成し、`calculateData()` を呼び出します。
2. `regionField.showSubtotalAtTop` を出力し、`F3` を読み取って、既定の上部小計レイアウトを確認します。
3. `regionField.showSubtotalAtTop` を `false` に設定し、再度 `calculateData()` を呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再度読み込み、`rowFields.get(0)` を再度取得して、`showSubtotalAtTop` を読み取ります。これにより、設定がピボットテーブルに保存されていることが示されます。
変更前のピボット領域は `E2:F12` を占めます。
- `E3` は `West`、`F3` は `60` です。
- `E4` は `Q1`、`F4` は `40` です。
- `E5` は `Q2`、`F5` は `20` です。
- `E6` は `East` です。
変更後のピボット領域は `E2:F15` を占めます。
- `E3` は `West` のままですが、`F3` は空です。
- `E4` は `Q1` で、`F4` は `40` です。
- `E5` は `Q2` で、`F5` は `20` です。
- `E6` は `West Total` で、`F6` は `60` です。
- `East` グループは 7～10 行目に配置され、10 行目の `East Total` と `70` で終わります。
- `North` グループは 11～14 行目に配置され、14 行目の `North Total` と `80` で終わります。
- `E15` は `Grand Total`、`F15` は `210` です。
独立した小計行は、各グループの末尾に置かれます。3 つの地域グループそれぞれに独立した小計行が 1 行ずつ追加されるため、ピボット領域は 3 行高くなります。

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

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/javascript-cpp/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/javascript-cpp/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [ピボットテーブル内のピボットフィールドのグループ化](/cells/ja/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の離散グループ化](/cells/ja/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}