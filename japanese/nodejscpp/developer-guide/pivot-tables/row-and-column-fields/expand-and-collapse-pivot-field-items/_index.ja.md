---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for Node.js via C++ を使用して、Excel ピボットテーブルのピボットフィールド項目を展開または折りたたむ方法、ピボットフィールド全体の詳細を管理する方法、および展開/折りたたみ用のドリルボタンを制御する方法を学びます。
keywords: Aspose.Cells, Node.js via C++, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つピボットテーブルは、アウトラインを表示します。外側の `category` フィールドと内側の `product` フィールドを含むアウトラインでは、各カテゴリ項目の下に対応する製品項目が表示されます。
Aspose.Cells は、このアウトラインを管理するための 3 つの独立した制御機能を提供します。
- `PivotItem.isDetailHidden` と `PivotItem.setIsDetailHidden(value)` は、個々のピボット項目の展開状態または折りたたみ状態を制御します。
- `PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.getShowDrill()` と `PivotTable.setShowDrill(value)` は、行ラベル領域に展開および折りたたみ用の `+` と `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示は独立した設定です。`pivotTable.setShowDrill(false)` を呼び出すとドリルボタンは非表示になりますが、どのピボット項目も展開または折りたたまれません。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は引数を必要としないメソッドであり、対象とする `PivotField` インスタンスに対して呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行領域に `category` と `product` などの 2 つ以上のフィールドを含むピボットテーブルは、外側の各カテゴリ項目の下に内側の製品項目を表示します。
- 大規模なアウトラインは読み取りにくくなる場合があります。選択した項目を折りたたむと、要約を優先して確認できるレポートになり、ユーザーは必要に応じて該当する項目を展開できます。
- Aspose.Cells は、`PivotItem.isDetailHidden` と `PivotItem.setIsDetailHidden(value)` による項目単位の制御、`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` によるフィールド全体の制御、および `PivotTable.getShowDrill()` と `PivotTable.setShowDrill(value)` によるドリルボタンの表示制御をサポートしています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.isDetailHidden` と `PivotItem.setIsDetailHidden(value)` を使用すると、個々のピボット項目が展開されているか、折りたたまれているかを制御できます。値を `true` に設定すると項目が折りたたまれ、内側の行フィールドに対応する行が非表示になります。`false` に設定すると項目が展開され、これらの行が再び表示されます。
サンプルのアウトラインでは、外側の行フィールドとして `category`、内側の行フィールドとして `product` を使用します。`PivotItemCollection` の文字列アクセサーを使用すると、`field.getPivotItems().get("fruit")` のように `fruit` 項目を取得できます。
個々の項目を制御するには、次の順序で操作します。
1. `sheet.getPivotTables().add("=A1:C6", 1, 4)` を使用してサンプルのピボットテーブルを作成し、返された PivotTable をそのまま使用します。
2. まず `category` を行領域に追加し、次に `product` を行領域に追加します。`amount` をデータ領域に追加します。
3. `pivotTable.getRowFields()` から `category` の `PivotField` を取得します。
4. `field.getPivotItems().get("fruit").setIsDetailHidden(true)` を呼び出し、`fruit` 項目のみを折りたたみます。
5. `pivotTable.calculateData()` を呼び出し、描画されるピボットテーブルのレイアウトを更新します。
6. `field.getPivotItems().get("fruit").isDetailHidden` を再度読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
同じ項目を後で展開するには、`field.getPivotItems().get("fruit").setIsDetailHidden(false)` を呼び出し、再度 `pivotTable.calculateData()` を呼び出します。
`fruit` を折りたたむ前の期待されるレイアウトは次のとおりです。
- `fruit` の小計は `105` で、`apple` は `50`、`banana` は `30`、`cherry` は `25` を表示します。
- `vegetable` の小計は `60` で、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` です。
`fruit` のみを折りたたんだ後は次のようになります。
- `fruit` の子行は非表示になり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` のままです。

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.hideAllDetails()` は、選択したフィールド内のすべての項目を折りたたみます。`PivotField.showAllDetails()` は、そのフィールド内で以前に折りたたまれた項目をすべて展開します。両方のメソッドは引数を必要としません。
この操作は外側の `category` フィールドに適用します。これにより、各カテゴリの下にある内側の `product` の詳細が展開または折りたたまれます。各操作の後に `pivotTable.calculateData()` を呼び出して、描画されたレイアウトを更新します。
フィールド全体を制御するには、次の順序で操作します。
1. 同じサンプルのピボットテーブルを作成し、行領域には `category` と `product` の順、数据領域には `amount` を配置します。
2. `pivotTable.getRowFields()` から `category` の `PivotField` を取得します。
3. 引数なしで `categoryField.hideAllDetails()` を呼び出します。
4. `pivotTable.calculateData()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` だけが残ることを確認します。
6. 引数なしで `categoryField.showAllDetails()` を呼び出します。
7. 再度 `pivotTable.calculateData()` を呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.getShowDrill()` は、既定値が `true` のブール値を返し、`PivotTable.setShowDrill(value)` で変更できます。この設定は、Excel のピボットテーブルオプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`pivotTable.setShowDrill(false)` を呼び出すと、行ラベルの横にある `+` と `-` のドリルボタンが非表示になります。このプロパティは PivotTable の定義内で `showDrill` 属性として保存され、ワークブックを保存して再読み込みした後でも維持されます。
ドリルボタンの表示設定が制御するのは、ボタンの表示のみです。どのピボット項目が展開されているか、折りたたまれているかは変更しません。`PivotTable.getEnableDrilldown()` と `PivotTable.setEnableDrilldown(value)` とは混同しないでください。これらは、アウトラインの展開コントロールの表示ではなく、ソース行へのダブルクリックによるドリルスルーを制御します。
ボタンを非表示にして設定が保持されることを確認するには、次の順序で操作します。
1. 同じサンプルのピボットテーブルを作成し、行領域には `category` と `product` の順、データ領域には `amount` を配置します。
2. 新しいピボットテーブルの `pivotTable.getShowDrill()` の値が `true` であることを確認します。
3. `pivotTable.getEnableDrilldown()` が返す値を変更せずに `pivotTable.setShowDrill(false)` を呼び出します。
4. `pivotTable.calculateData()` を呼び出し、ピボットテーブルのレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを再度開き、最初のワークシートの最初の PivotTable を検査して、`pivotTable.getShowDrill()` が `false` のままであることを確認します。
`+` と `-` のボタンは行ラベルの横に表示されなくなります。ピボット項目は既存の展開状態を維持します。サンプルでは項目を明示的に折りたたんでいないため、アウトラインはデフォルトの展開状態のままです。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-cpp/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件を表示またはフィルター処理](/cells/ja/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}