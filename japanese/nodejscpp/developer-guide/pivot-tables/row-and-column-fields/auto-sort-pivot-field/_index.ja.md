---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel ピボットテーブルでピボットフィールドをラベル、データフィールドの総合計、または選択した行や列の値に基づいて自動並べ替えし、Aspose.Cells for Node.js via C++ で自動並べ替えの設定を読み取る方法を学びます。
keywords: Aspose.Cells, Node.js via C++, ピボットテーブル, 自動並べ替え, PivotField, sortBy, SortOrder, PivotFieldSortSetting, 総合計, JavaScript, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順に保たれます。Aspose.Cells は、Excel ピボットテーブルの **AutoSort** オプションに対応する `PivotField.sortBy` メソッドによって、ピボットフィールドの項目を自動的に並べ替えできます。
- `PivotField.sortBy(SortOrder)` は、項目をキャプションに基づいて並べ替えます。これはラベルによる並べ替えです。
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` は、項目をデータフィールドの値に基づいて並べ替えます。`cellName` 引数に `null` を指定すると、項目を総合計に基づいて順位付けします。また、値列または値行内のセル名を指定すると、選択した列または行のみに基づいて順位付けします。
- `PivotField.getSortSetting()` は、適用されている自動並べ替え設定を読み取り、`PivotFieldSortSetting` オブジェクトとして返します。
`fieldSortedBy` 引数は、項目の順位付けに使用するデータフィールドの 0 から始まるインデックスです。したがって、`0` はデータ領域の最初のフィールド、`1` は 2 番目のフィールドを表します。`SortOrder` には `Ascending`、`Descending`、`Natural` が用意されており、`Natural` は項目をソース順に保ちます。
並べ替えを適用した後、`pivotTable.calculateData()` を呼び出します。これにより、描画されたピボットテーブル領域に新しい項目順序が反映されます。フィールド自体の `pivotField.getPivotItems()` コレクションはソース順を維持します。並べ替えられるのは描画された行と列のみです。そのため、以下の例ではピボットテーブル領域の描画されたセルを読み取ります。

{{% alert color="primary" %}}
`PivotField.isAutoSort`、`PivotField.isAscendSort`、`PivotField.autoSortField`、`PivotField.nonAutoSortDefault` は非推奨です。2 引数の `sortBy(SortOrder, number)` オーバーロードと、4 引数の `sortBy(SortOrder, number, PivotLineType, string)` オーバーロードも非推奨です。代わりに、1 引数版と 3 引数版の `sortBy` メソッドを `PivotField.getSortSetting()` と併せて使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順で地域を一覧表示するピボットテーブルは、読み取りにくいものです。行フィールドをラベルに基づいてアルファベット順に並べ替えると、順序が安定し、予測可能になります。
- 営業レポートでは、成績が最良の項目を先頭に表示すると読みやすくなります。行フィールドをデータフィールドの総合計に基づいて降順で並べ替えると、合計が最大の項目が上位に移動します。
- ピボットテーブルがフィールドを列領域に配置した場合、関心のある順位付けが特定の 1 行の値に基づくことがよくあります。たとえば、単一四半期や単一地域の数値がその例です。選択した行または列に基づいて並べ替えると、総合計ではなく、その特定の行または列の値によって項目を順位付けできます。
- 保存済みワークブックを再度開くワークフローでは、並べ替えを再適用する必要はありません。`PivotField.getSortSetting()` を介して、既存の自動並べ替え設定を検証できます。

## **ラベルによる並べ替え**
`PivotField.sortBy(SortOrder)` は、ピボットフィールドの項目をキャプションに基づいて並べ替えます。行フィールドに適用すると、`pivotTable.calculateData()` の呼び出し後、行ラベルがアルファベット昇順で表示されます。
サンプルデータには、ソース順がアルファベット順と異なる 3 つの地域 `West`、`East`、`North` が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルに基づいて並べ替えます。
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` を使用してサンプルピボットテーブルを作成し、返された `PivotTable` をそのまま使用します。
2. `region` を行領域、`sales` をデータ領域に追加します。
3. `pivotTable.calculateData()` を 1 回呼び出し、ピボットテーブルのデータを生成します。
4. 行フィールドに対して `regionField.sortBy(SortOrder.Ascending)` を呼び出します。
5. `pivotTable.calculateData()` を再度呼び出し、描画された行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
描画された行は、ソース順の `West`、`East`、`North` から、以下に示すアルファベット順に変わります。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
フィールドにすでに値に基づく自動並べ替え設定が適用されている場合、1 引数の `sortBy(SortOrder)` 呼び出しでは、その設定の方向のみが変更されます。フィールドがラベルによる並べ替えに戻ることはありません。`PivotField.getSortSetting().getIsSortByLabels()` を確認して、現在のモードを確認してください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` は、ピボットフィールドの項目をキャプションではなく、データフィールドの値に基づいて順位付けします。`cellName` が `null` の場合、項目は `fieldSortedBy` で識別されるデータフィールドの総合計に基づいて順位付けされます。
サンプルデータでは、各地域の総合計は `West` が `60`、`East` が `70`、`North` が `80` です。そのため、総合計に基づく降順の並べ替えでは `North` が上位に移動します。
次の手順で、行フィールドを総合計に基づいて並べ替えます。
1. 同じサンプルピボットテーブルを作成し、`region` を行領域、`sales` を唯一のデータフィールドとして配置します。
2. `pivotTable.calculateData()` を 1 回呼び出し、ピボットテーブルのデータを生成します。
3. `regionField.sortBy(SortOrder.Descending, 0, null)` を呼び出し、インデックス `0` のデータフィールドを使って地域を総合計に基づいて順位付けします。
4. `pivotTable.calculateData()` を再度呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
描画された行は、`West`、`East`、`North` から、以下の順位に変わります。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **選択した行または列による並べ替え**
同じ 3 引数のオーバーロードでは、`cellName` に選択した列または行内のセルを指定することで、項目をその 1 列または 1 行の値に基づいて順位付けできます。行フィールドの場合、値列内の任意のセル（データ本体のセル、総合計セル、列ヘッダーセルなど）を使用できます。いずれも Aspose.Cells がセルを対応する列として解決するためです。列フィールドの場合も、値行内の任意のセルを同様に使用できます。以下の例では総合計セルを使用します。値列の外側にあるセル（行ラベルセルやピボットテーブル領域外のセルなど）を指定すると、範囲外のエラーが発生します。
サンプルでは `quarter` を列領域に配置します。生成されたピボットテーブルは `E2` セルから開始します。そのため、四半期のヘッダーは 3 行目に配置され、地域の行は 4 行目から 6 行目まで、総合計行は 7 行目になります。列 `G` には `Q2` の値が格納されるため、`G7` は `Q2` 列の総合計セルです。
次の手順で、行フィールドを選択した列に基づいて並べ替えます。
1. サンプルピボットテーブルを作成し、`region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置します。
2. `pivotTable.calculateData()` を 1 回呼び出し、ピボットテーブルのデータを生成します。
3. `regionField.sortBy(SortOrder.Descending, 0, "G7")` を呼び出し、`Q2` 列の値を使って地域を順位付けします。
4. `pivotTable.calculateData()` を再度呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` 列の値は `East` が `60`、`North` が `50`、`West` が `20` であるため、降順の並べ替えでは次の順序になります。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

列フィールドも同様に並べ替えられますが、選択したセルが行を特定する点が異なります。総合計列は列 `H` にあり、`West` の行は行 `4` にあるため、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` の値として `40`、`Q2` の値として `20` が格納されているため、この行に基づく降順の並べ替えでは `Q1` が `Q2` より前に配置されます。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **自動並べ替え設定の取得**
ピボットフィールドの `sortSetting` プロパティ（`getSortSetting()` メソッドでも公開）は、そのフィールドに現在適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして返します。そのメンバーは、フィールドの並べ替え方法を示します。
- `sortType` は並べ替え方向を返します。`Ascending` が `0`、`Descending` が `1`、`Natural` が `2` であり、`Natural` は項目をソース順に保ちます。新しいフィールドでは `2` が返されます。
- `isSortByLabels` は、項目をキャプションに基づいて並べ替える場合に `true` を返します。
- `sortBy` は、項目を順位付けするデータフィールドの 0 から始まるインデックスを返します。フィールドがラベルに基づいて並べ替えられる場合は `-1` を返します。
- `cell` は、選択した値列または行を識別するセル名を返します。ラベルによる並べ替えと総合計による並べ替えでは空文字列（`""`）を返すため、以下の `cell == null` 判定は `false` を出力します。
- `lineTypeSortedBy` は、項目を総合計に基づいて順位付けする場合に `2`（`GrandTotal`）、選択した行または列に基づいて順位付けする場合に `0`（`Regular`）を返します。ラベルによる並べ替えも `2` を返すため、モードを区別するには `isSortByLabels` を使用します。
- `isSimpleSort` は、新しいフィールドでは `true` を返し、`sortBy` メソッドの適用後も `true` のままです。
この設定はピボットテーブルに格納され、ワークブックを保存して再読み込みしても維持されます。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-cpp/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件を表示または絞り込み](/cells/ja/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}