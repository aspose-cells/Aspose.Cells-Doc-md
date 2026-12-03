---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for JavaScript via C++ を使用して、相対的な移動、絶対位置、項目入れ替え、親ノード内の移動により PivotTable フィールド項目を手動でソートします。
keywords: Aspose.Cells, JavaScript via C++, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ja/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel では、ユーザーは PivotTable フィールドの項目を任意の位置にドラッグして並べ替えることができます。結果として得られるカスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for JavaScript via C++ 26.11 は、手動で項目の順序を設定するための複数の最新 API を提供しています:
- `PivotItem.move(int offset)` は、項目を相対的な位置数だけ上または下に移動します。
- `PivotItem.position` は、フィールド内の項目のゼロベース位置を取得または設定します。
- `PivotItemCollection.swapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を入れ替えます。
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` は、行または列エリアに複数のフィールドがネストされている場合に、項目を親ノード内で移動します。
フィールドの項目は、そのフィールドの `pivotItems` コレクションを通じてアクセスします。たとえば、`productField.pivotItems.get("cherry")` は `product` フィールドの `cherry` 項目を返します。
手動の順序は、フィールドが自動的にソートされていない間は尊重されます。項目順序を変更すると PivotTable の項目コレクションが更新されます。`pivotTable.calculateData()` を呼び出すと、表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止予定であり、新しいコードでは使用してはなりません。
- `PivotItem.positionInSameParentNode` は廃止予定です。項目を親ノード内で移動するには `pivotTable.moveItem(PivotFieldType, string[], bool, int)` を使用してください。
- `PivotItem.move(int offset, bool isSameParent)` は廃止予定です。その他の移動には現在の 1 引数版 `PivotItem.move(int)` を、親ノード内の移動には `pivotTable.moveItem(...)` を使用してください。
- `PivotItem.index` は廃止予定です。`PivotItem.position` を使用してください。
- `PivotItemCollection.changeitemsOrder(int, int)` は廃止予定です。`PivotItemCollection.swapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度のフィールドは、**高、中、低** のような業務順序で表示するのが最適であり、アルファベット順でもソース順でもありません。
- レポートは、販売エリアや会計年度順の月など、固定された社内順序に従う必要があります。
- 1 つの項目だけが誤って配置されている場合（例: 先頭または末尾に配置すべき新しい項目）、その項目を移動する方がフィールド全体をソートするより効率的です。
- 行エリアに 2 つのフィールドがネストされており、内部フィールドの項目が外部グループの中で異なる順序になる必要がある場合です。

## **相対オフセットで項目を移動する**
`PivotItem.move(int offset)` は、項目の位置を現在位置から相対的に変更します。
- 負のオフセットは項目を上に移動させます。
- 正のオフセットは項目を下に移動させます。
- `0` のオフセットは項目を現在位置のままにします。
- オフセットにより項目が最初または最後の位置を超える場合、例外をスローする代わりにその境界で停止します。
以下のサンプルデータをすべての例で使用します。各例は、Aspose.Cells for JavaScript via C++ ライブラリを使用し、サンプルデータを再作成し、独自のワークブックと PivotTable を作成する単独の完全なプログラムであり、他の例に依存しません。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
以下の手順で相対オフセットにより項目を移動します:
1. ワークブックを作成し、セル `A1:C6` に共通サンプルデータを入力します。
2. `ws.pivotTables.add(\"=A1:C6\", 1, 4)` の結果を `PivotTable` 変数に代入して、直接 PivotTable を作成します。
3. `addFieldToArea` を使用して `product` を行エリアに、`amount` をデータエリアに追加し、`pivotTable.calculateData()` を呼び出します。
4. `pivotTable.rowFields.get(0)` を使用して `product` フィールドを取得します。
5. `productField.pivotItems.get(\"cherry\").move(-4)` で `cherry` を先頭に移動します。
6. `productField.pivotItems.get(\"banana\").move(2)` で `banana` を下へ 2 つ移動します。
7. 再度 `pivotTable.calculateData()` を呼び出し、PivotTable の範囲から表示された行ラベルを読み取ります。
8. 表示されたラベルと `productField.pivotItems.get(\"banana\").position` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。`banana` のゼロベース位置は `4` です。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Move Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Move Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using move - a negative offset moves the item up
                const productField = pivotTable.rowFields.get(0);
                productField.pivotItems.get("cherry").move(-4);
                productField.pivotItems.get("banana").move(2);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                const bananaPos = productField.pivotItems.get("banana").position;
                console.log(trimmedLabels); // This prints: cherry apple carrot potato banana
                console.log(bananaPos); // This prints: 4
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                    <p>Banana position: ${bananaPos}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByMove.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **項目の絶対位置を設定する**
`PivotItem.position` は、ゼロベースの取得/設定可能な整数プロパティで、項目のフィールド内における位置を表します。位置を代入すると、その位置に項目が移動し、元の位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われます。最後の有効位置を超える値は最後の位置として扱われます。
`PivotField.Items` と `PivotField.OriginalItems` は JavaScript via C++ の WebAssembly バインディングでは初期化されません。現在の項目順序はフィールドの `pivotItems` コレクションから直接取得します：`pivotItems.count` 項目を反復し、各 `pivotItems.get(i)` の `name` を取得します。現在の順序とソース順序を比較するには、最初の手動移動の前に名前を取得しておきます。
以下の手順で項目の絶対位置を設定します:
1. ワークブックを作成し、共通サンプルデータを入力し、PivotTable を作成します。
2. `addFieldToArea` を使用して `product` を行エリアに、`amount` をデータエリアに追加し、PivotTable を計算します。
3. `product` フィールドとその `cherry` 項目を取得します。
4. `cherry` の初期位置（`4`）を読み取り、出力します。
5. `cherry.position = 0` を代入します。
6. `productField.pivotItems.get(\"apple\").position = 4` を代入します。
7. `pivotTable.calculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. `cherry` の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、`cherry` の最終位置は `0` です。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Position Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Position Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const productField = pivotTable.rowFields.get(0);
                // The item captions in their current order - the collection itself
                // is reordered by a manual sort
                const order = () => {
                    const names = [];
                    for (let i = 0; i < productField.pivotItems.count; i++) {
                        names.push(productField.pivotItems.get(i).name);
                    }
                    return names.join(" ");
                };
                const originalOrder = order();
                const cherry = productField.pivotItems.get("cherry");
                console.log(cherry.position); // This prints: 4
                // Manual reordering by setting the positions
                cherry.position = 0;
                productField.pivotItems.get("apple").position = 4;
                pivotTable.calculateData();
                const newOrder = order();
                console.log(newOrder); // This prints: cherry banana carrot potato apple
                console.log(originalOrder); // This prints: apple banana carrot potato cherry
                console.log(cherry.position); // This prints: 0
                document.getElementById('result').innerHTML = `
                    <p>Current item order: ${newOrder}</p>
                    <p>Original source order: ${originalOrder}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByPosition.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **2 つの項目を入れ替える**
`PivotItemCollection.swapItem(int index1, int index2)` は、一度の呼び出しで 2 つの項目を入れ替えます。`SwapItem` の唯一のオーバーロードです。
両方の引数はフィールドの現在の順序におけるゼロベース位置です。元のソースデータのインデックスを指すわけではありません。コレクション外のインデックスは単純な `Error` を発生させます。同じインデックスを 2 回指定すると順序は変わりません。
以下の手順で PivotTable の項目を入れ替えます:
1. ワークブックを作成し、共通サンプルデータを入力し、行エリアに `product`、データエリアに `amount` を設定した PivotTable を作成します。
2. PivotTable を計算し、`productField.pivotItems` を `PivotItemCollection` として取得します。
3. 位置 `0` と `4` を入れ替えます。
4. 位置 `1` と `3` を入れ替えます。
5. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを読み取ります。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Swap Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Swap Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using swapItem - the arguments are positions in the
                // current order of the field
                const productField = pivotTable.rowFields.get(0);
                const items = productField.pivotItems;
                items.swapItem(0, 4);
                items.swapItem(1, 3);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                console.log(trimmedLabels); // This prints: cherry potato carrot banana apple
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortBySwap.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **親ノード内で項目を移動する**
行または列エリアに複数のフィールドがネストされている場合、内部フィールドの各項目は上位に表示される親項目に属します。`PivotItem.move` と `PivotItem.position` は、親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えます。その結果、相対オフセット `1` は別のノードに属する項目をスキップすることがあります。
`pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` を使用して、ノード内の項目順序を設定します:
- `region` はフィールド領域を示し、`AsposeCells.PivotFieldType.Row` または `AsposeCells.PivotFieldType.Column` のいずれかです。
- `nodes` は、外側の項目から移動対象の項目までのキャプションのパスです。
- `fruit`, `cherry` のようなパスは、`fruit` ノード内の `cherry` を特定します。
- 1 つのキャプションだけのパスは、外側フィールドの項目を指します。
- `absolute` が `true` の場合、`offset` はノード内の目標位置を示します：`0` は最初の位置、負の値は最後の位置、最後の兄弟を超える値は最後の位置で停止します。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動させます。
- 項目は親ノードを離れません。
- オフセットまたは目標位置が最初または最後の兄弟を超える場合、その境界で停止します。
- パスが指定されたフィールドの項目を特定できない場合、順序は変更されません。
`pivotTable.moveItem` はこのメソッドの唯一のオーバーロードです。
以下の手順でネストされた行フィールドノード内の項目を再順序化します:
1. ワークブックを作成し、`A1:C6` に共通サンプルデータを入力します。
2. `ws.pivotTables.add(\"=A1:C6\", 1, 4)` で PivotTable を作成します。
3. `addFieldToArea` を使用して、行エリアに `category` と続いて `product` を追加し、データエリアに `amount` を追加します。
4. `pivotTable.calculateData()` を呼び出します。
5. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, [\"fruit\", \"cherry\"], true, 0)` を使用して、`fruit` ノード内で `cherry` を最初の位置に移動します。
6. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, [\"vegetable\", \"potato\"], false, -1)` を使用して、`vegetable` ノード内で `potato` を 1 つ上に移動します。
7. `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, [\"vegetable\"], true, 0)` を使用して、外側の `vegetable` ノード自体を先頭に移動します。
8. `pivotTable.calculateData()` を呼び出し、表示された行ラベルを読み取ります。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. 保存されたバイト列を `new Workbook(outputData)` で再読み込みし、再ロードされたワークブックを取得します。
12. `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)` で再ロードされた PivotTable を取得し、`calculateData()` を呼び出してラベルを再度読み取り、手動順序が保存と再読み込み後も保持されることを示すためにそれらを出力します。
再読み込み前後の表示ラベルシーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort In Node Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort In Node Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table - the product field is nested under the
                // category field
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual item moves within the row field hierarchy
                pivotTable.moveItem(PivotFieldType.Row, ["fruit", "cherry"], true, 0);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable", "potato"], false, -1);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable"], true, 0);
                pivotTable.calculateData();
                // Read the rendered row labels
                const t = pivotTable.tableRange1;
                let labels = "";
                for (let row = t.startRow + 1; row < t.endRow; row++) {
                    labels += cells.get(row, t.startColumn).stringValue + " ";
                }
                console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${labels.trim()}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortInNode.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
                // Reload the saved data and verify that the ordering persisted
                const reloadedWorkbook = new Workbook(outputData);
                const reloadedPivot = reloadedWorkbook.worksheets.get(0).pivotTables.get(0);
                reloadedPivot.calculateData();
                const rt = reloadedPivot.tableRange1;
                let reloadedLabels = "";
                for (let row = rt.startRow + 1; row < rt.endRow; row++) {
                    reloadedLabels += reloadedWorkbook.worksheets.get(0).cells.get(row, rt.startColumn).stringValue + " ";
                }
                console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML += `
                    <p>Labels after reload: ${reloadedLabels.trim()}</p>
                `;
            });
        </script>
    </body>
</html>
```

{{% alert color="primary" %}}
手動順序は、フィールドが自動的にソートされていない間に適用されます。`PivotField.sortBy(AsposeCells.SortOrder.Ascending)` または `PivotField.sortBy(AsposeCells.SortOrder.Descending)` を呼び出すと手動順序が上書きされます。`PivotField.sortBy(AsposeCells.SortOrder.Natural)` を呼び出すと手動順序に戻ります。
列フィールドも行フィールドと同様に `pivotTable.moveItem` を使用します。たとえば、`pivotTable.moveItem(AsposeCells.PivotFieldType.Column, [\"Q2\"], false, -1)` は `Q2` を前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/javascript-cpp/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/javascript-cpp/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}