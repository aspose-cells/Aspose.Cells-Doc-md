---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Excel ピボットテーブルのピボットフィールド項目の展開または折りたたみ、フィールド全体の詳細管理、および展開/折りたたみ用ドリルボタンの制御について、Aspose.Cells for JavaScript via C++で学習します。
keywords: Aspose.Cells, JavaScript via C++, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つピボットテーブルは、アウトラインを表示します。外側の `category` フィールドと内側の `product` フィールドを含むアウトラインでは、各カテゴリ項目に対応する製品項目がその下に表示されます。
Aspose.Cells には、このアウトラインを管理するための 3 つの独立した制御機能が提供されています。
- `PivotItem.isDetailHidden` は、個々のピボット項目が展開されているか、折りたたまれているかを制御します。
- `PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.showDrill` は、行ラベル領域に展開および折りたたみ用の `+` ボタンと `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示可否は独立しています。`showDrill` を `false` に設定すると、ドリルボタンは非表示になりますが、ピボット項目自体は展開も折りたたみもされません。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は引数なしメソッドであり、対象とする `PivotField` インスタンス上で呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行領域に `category` と `product` などの 2 つ以上のフィールドを含むピボットテーブルでは、外側の各カテゴリ項目の下に内側の製品項目が表示されます。
- 大規模なアウトラインは読み取りにくくなる場合があります。選択した項目を折りたたむことで、要約を前面に出したレポートを作成し、ユーザーが必要に応じて該当する項目を展開できます。
- Aspose.Cells は、`PivotItem.isDetailHidden` による項目単位の制御、`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` によるフィールド全体の制御、`PivotTable.showDrill` によるドリルボタンの表示可否の制御を提供します。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.isDetailHidden` は設定可能なブール型プロパティです。`true` に設定すると項目を折りたたみ、内側の行フィールドによって追加される行を非表示にします。`false` に設定すると項目を展開し、該当する行を再び表示します。
サンプルのアウトラインでは、`category` を外側の行フィールド、`product` を内側の行フィールドとして使用します。ピボット項目コレクションから `fruit` 項目を取得します（例: `field.getPivotItems().get("fruit")`）。
次の順序で個々の項目を制御します。
1. `sheet.getPivotTables().add("=A1:C6", 1, 4)` を使用してサンプルのピボットテーブルを作成し、返された `PivotTable` を直接使用します。
2. 最初に行領域へ `category` を追加し、次に行領域へ `product` を追加します。データ領域には `amount` を追加します。
3. ピボットテーブルの行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.getPivotItems().get("fruit").isDetailHidden` を `true` に設定し、`fruit` 項目だけを折りたたみます。
5. `pivotTable.calculateData()` を呼び出して、描画されるピボットテーブルのレイアウトを更新します。
6. `field.getPivotItems().get("fruit").isDetailHidden` を再度読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
後で同じ項目を展開するには、`isDetailHidden` プロパティを `false` に設定し、`pivotTable.calculateData()` をもう一度呼び出します。
`fruit` を折りたたむ前の予想レイアウトは次のとおりです。
- `fruit` の小計は `105` であり、`apple` は `50`、`banana` は `30`、`cherry` は `25` と表示されます。
- `vegetable` の小計は `60` であり、`carrot` は `20`、`potato` は `40` と表示されます。
- `Grand Total` は `165` です。
`fruit` 項目だけを折りたたんだ後は次のようになります。
- `fruit` の子行は非表示になり、`fruit` の行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` のままです。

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

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.hideAllDetails()` は、選択したフィールド内のすべての項目を折りたたみます。`PivotField.showAllDetails()` は、そのフィールド内で以前に折りたたまれたすべての項目を展開します。両方のメソッドは引数を取りません。
この操作を外側の `category` フィールドに適用すると、各カテゴリの下にある内側の `product` の詳細が対象になります。操作のたびに `pivotTable.calculateData()` を呼び出して、描画されるレイアウトを更新します。
次の順序でフィールド全体を制御します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で配置し、データ領域に `amount` を配置します。
2. 行フィールドコレクションから `category` の `PivotField` を取得します。
3. 引数なしで `categoryField.hideAllDetails()` を呼び出します。
4. `pivotTable.calculateData()` を呼び出します。
5. `fruit`（`105`）、`vegetable`（`60`）、`Grand Total`（`165`）のみが残ることを確認します。
6. 引数なしで `categoryField.showAllDetails()` を呼び出します。
7. `pivotTable.calculateData()` をもう一度呼び出します。
8. 完全なアウトラインが復元されることを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit`（`105`）、`apple`（`50`）、`banana`（`30`）、`cherry`（`25`）、`vegetable`（`60`）、`carrot`（`20`）、`potato`（`40`）、および `Grand Total`（`165`）が含まれます。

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

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.showDrill` は、既定値が `true` の単純なブール型プロパティです。Excel の PivotTable オプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`showDrill` を `false` に設定すると、行ラベルの横にある `+` と `-` のドリルボタンが非表示になります。このプロパティはピボットテーブルの定義内の `showDrill` 属性として保存され、ワークブックを保存して再読み込みした後も保持されます。
`showDrill` はボタンの表示可否のみを制御します。どのピボット項目が展開されているか、折りたたまれているかには影響しません。`enableDrilldown` とは混同しないでください。`enableDrilldown` は、アウトラインの展開コントロールの表示ではなく、ダブルクリックによるソース行へのドリルスルーを制御します。
次の順序でボタンを非表示にし、設定が保持されることを確認します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で配置し、データ領域に `amount` を配置します。
2. 新しいピボットテーブルの `showDrill` 値が `true` であることを確認します。
3. `enableDrilldown` を変更せずに、`pivotTable.showDrill` を `false` に設定します。
4. `pivotTable.calculateData()` を呼び出して、ピボットテーブルのレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを再読み込みし、最初のワークシートにある最初のピボットテーブルを調べて、`showDrill` が `false` のままであることを確認します。
`+` と `-` のボタンは行ラベルの横に表示されなくなります。ピボット項目は既存の展開状態を保持します。サンプルでは項目を明示的に折りたたんでいないため、アウトラインは初期状態の展開状態を保ちます。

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

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/javascript-cpp/discrete-group-pivot-fields/)
- [ピボットテーブルでトップ 10 を表示またはフィルターする](/cells/ja/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルを更新する](/cells/ja/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}