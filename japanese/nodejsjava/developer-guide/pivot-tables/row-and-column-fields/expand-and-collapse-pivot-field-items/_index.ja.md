---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for Node.js via Java を使用して、Excel ピボットテーブルのピボットフィールド項目を展開または折りたたむ方法、ピボットフィールド全体の詳細を管理する方法、および展開/折りたたみ用ドリルボタンを制御する方法を学習します。
keywords: Aspose.Cells, Node.js via Java, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つ `PivotTable` は、アウトラインを表示します。外側の `category` フィールドと内側の `product` フィールドを含むアウトラインでは、各 `category` 項目の下に対応する `product` 項目が表示されます。
Aspose.Cells は、このアウトラインを管理するための 3 つの独立したコントロールを提供します。
- `PivotItem.setDetailHidden(Boolean)` は、個々のピボット項目の展開または折りたたみ状態を制御します。
- `PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.setShowDrill(Boolean)` は、行ラベル領域に展開および折りたたみ用の `+` と `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示状態は独立しています。`pivotTable.setShowDrill(false)` を呼び出すとドリルボタンは非表示になりますが、ピボット項目自体を展開または折りたたむことはありません。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は引数を取らないメソッドであり、対象とする `PivotField` インスタンス上で呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行領域に `category` と `product` などの 2 つ以上のフィールドを含む `PivotTable` は、各外側の `category` 項目の下に内側の `product` 項目を表示します。
- 大規模なアウトラインは読み取り 어려くなる場合があります。選択した項目を折りたたむと、必要に応じて該当する項目を展開しながら、サマリーを先に確認できるレポートになります。
- Aspose.Cells は、`PivotItem.setDetailHidden(Boolean)` による項目単位の制御、`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` によるフィールド全体の制御、および `PivotTable.setShowDrill(Boolean)` によるドリルボタンの表示制御をサポートしています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.setDetailHidden(Boolean)` は、個々のピボット項目の詳細が非表示であるかどうかを制御します。項目を折りたたんで内側の行フィールドによる行を非表示にするには、`true` を渡します。項目を展開してその行を再び表示するには、`false` を渡します。
サンプルのアウトラインでは、外側の行フィールドに `category`、内側の行フィールドに `product` を使用します。`PivotItemCollection` の文字列アクセサーを使用して `fruit` 項目を取得します（例: `field.getPivotItems().get("fruit")`）。
次の手順で個々の項目を制御します。
1. `sheet.getPivotTables().add("=A1:C6", 1, 4)` でサンプルの `PivotTable` を作成し、返された `PivotTable` をそのまま使用します。
2. `category` を先に行領域に追加し、その後 `product` を行領域に追加します。`amount` をデータ領域に追加します。
3. `PivotTable` の行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.getPivotItems().get("fruit").setDetailHidden(true)` を呼び出し、`fruit` 項目のみを折りたたみます。
5. `pivotTable.calculateData()` を呼び出し、表示されている `PivotTable` のレイアウトを更新します。
6. `field.getPivotItems().get("fruit").isDetailHidden()` を再度呼び出し、値が `true` であることを確認します。
7. `workbook.save("outputExpandCollapsePivotItem.xlsx")` を使用してワークブックを保存します。
後から同じ項目を展開するには、その項目に対して `setDetailHidden(false)` を呼び出し、再度 `pivotTable.calculateData()` を呼び出します。
`fruit` を折りたたむ前の想定されるレイアウトは次のとおりです。
- `fruit` の小計は `105` であり、`apple` は `50`、`banana` は `30`、`cherry` は `25` と表示されます。
- `vegetable` の小計は `60` であり、`carrot` は `20`、`potato` は `40` と表示されます。
- `Grand Total` は `165` です。
`fruit` のみを折りたたんだ後は次のようになります。
- `fruit` の子行は非表示になり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` のままです。

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.hideAllDetails()` は、選択したフィールド内のすべての項目を折りたたみます。一方、`PivotField.showAllDetails()` は、そのフィールド内で以前に折りたたんだすべての項目を展開します。両メソッドは引数を取りません。
この操作を外側の `category` フィールドに適用すると、各 `category` の下にある内側の `product` の詳細に影響します。各操作の後に `pivotTable.calculateData()` を呼び出して、表示レイアウトを更新します。
次の手順でフィールド全体を制御します。
1. 同じサンプルの `PivotTable` を作成し、`category` と `product` をこの順序で行領域に、`amount` をデータ領域に追加します。
2. 行フィールドコレクションから `category` の `PivotField` を取得します。
3. `categoryField.hideAllDetails()` を引数なしで呼び出します。
4. `pivotTable.calculateData()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` のみが残ることを確認します。
6. `categoryField.showAllDetails()` を引数なしで呼び出します。
7. 再度 `pivotTable.calculateData()` を呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. `workbook.save("outputExpandCollapsePivotField.xlsx")` を使用してワークブックを保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.getShowDrill()` と `PivotTable.setShowDrill(Boolean)` は、既定値が `true` の単純な `Boolean` プロパティのアクセサです。Excel のピボットテーブルオプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`pivotTable.setShowDrill(false)` を呼び出すと、行ラベルの横にある `+` と `-` のドリルボタンを非表示にできます。このプロパティは `PivotTable` 定義に `showDrill` 属性として保存され、ワークブックを保存して再度読み込んだ後も保持されます。
`getShowDrill()` はボタンの表示状態のみを制御します。どのピボット項目が展開されているか、または折りたたまれているかは変更しません。`getEnableDrilldown()` と `setEnableDrilldown(Boolean)` とは混同しないでください。これらは、アウトラインの展開コントロールを表示する機能ではなく、ダブルクリックによるソース行へのドリルスルーを制御します。
次の手順でボタンを非表示にし、設定が保持されることを確認します。
1. 同じサンプルの `PivotTable` を作成し、`category` と `product` をこの順序で行領域に、`amount` をデータ領域に追加します。
2. 新しく作成した `PivotTable` に対して `pivotTable.getShowDrill()` が `true` を返すことを確認します。
3. `EnableDrilldown` の設定を変更せずに `pivotTable.setShowDrill(false)` を呼び出します。
4. `pivotTable.calculateData()` を呼び出し、`PivotTable` のレイアウトを更新します。
5. `workbook.save("outputShowDrillButtons.xlsx")` を使用してワークブックを保存します。
6. 保存したワークブックを再度開き、最初のワークシートにある最初の `PivotTable` を検査して、`getShowDrill()` が `false` を返すことを確認します。
`+` と `-` のボタンは行ラベルの横に表示されなくなります。ピボット項目は既存の展開状態を保持します。サンプルでは項目を明示的に折りたたんでいないため、既定の展開状態が維持されます。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-java/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件を表示またはフィルターする](/cells/ja/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}