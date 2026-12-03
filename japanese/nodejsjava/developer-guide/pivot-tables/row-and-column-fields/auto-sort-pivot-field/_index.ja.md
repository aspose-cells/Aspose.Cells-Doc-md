---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel のピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Java 経由で Aspose.Cells for Node.js を使用して自動並べ替え設定を読み取る方法を学びます。
keywords: Aspose.Cells, Node.js（Java 経由）, ピボットテーブル, 自動並べ替え, PivotField, sortBy, SortOrder, getSortSetting, 総合計, JavaScript, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順を保持します。`Aspose.Cells` は、Excel の `PivotTable` にある **AutoSort** オプションに対応する `PivotField.sortBy` メソッドを通じて、ピボットフィールドの項目を自動的に並べ替えることができます。
- `PivotField.sortBy(SortOrder)` は、項目をキャプションに基づいて並べ替えます。これはラベルによる並べ替えです。
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` は、データフィールドの値に基づいて項目を並べ替えます。`cellName` 引数に `null` を渡すと、項目をデータフィールドの総合計で順位付けできます。また、値列または値行内のセル名を渡すと、選択した列または行の値のみに基づいて項目を順位付けできます。
- `PivotField.getSortSetting()` は、適用されている自動並べ替え設定を読み取り、`PivotFieldSortSetting` オブジェクトとして返します。
`fieldSortedBy` 引数は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスです。したがって、`0` はデータ領域の最初のフィールド、`1` は 2 番目のフィールドを示します。`SortOrder` は `ASCENDING`、`DESCENDING`、`NATURAL` を定義し、`NATURAL` は項目をソース順のまま保持します。
並べ替えを適用した後、`pivotTable.calculateData()` を呼び出して、レンダリングされた `PivotTable` 領域に新しい項目順序が反映されるようにします。フィールド自体の `getPivotItems()` コレクションはソース順を保持します。再配置されるのはレンダリングされた行と列のみです。そのため、以下の例ではピボット領域にレンダリングされたセルを読み取ります。

{{% alert color="primary" %}}
`PivotField.isAutoSort()`、`PivotField.isAscendSort()`、`PivotField.getAutoSortField()`、`PivotField.getNonAutoSortDefault()` は非推奨です。2 引数版 `sortBy(SortOrder, int)` オーバーロードと 4 引数版 `sortBy(SortOrder, int, PivotLineType, String)` オーバーロードも非推奨です。代わりに、1 引数版および 3 引数版の `sortBy` メソッドを `PivotField.getSortSetting()` と併用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順で地域を一覧表示する `PivotTable` は、読み取りにくくなります。行フィールドをラベルに基づいてアルファベット順に並べ替えると、順序が安定し、予測しやすくなります。
- 営業レポートでは、営業成績が最良の項目を先頭にすると読みやすくなります。データフィールドの総合計に基づいて行フィールドを降順で並べ替えると、合計が最大の項目が先頭に移ります。
- `PivotTable` がフィールドを列領域に配置した場合、注目したい順位付けの対象が、特定の四半期や地域などの 1 つの行だけになることがよくあります。選択した行または列で並べ替えると、項目は総合計ではなく、その特定の行または列の値に基づいて順位付けされます。
- 保存したワークブックを再度開く処理フローでは、`PivotField.getSortSetting()` を使用して、既存の自動並べ替え設定を任意の並べ替えを再適用せずに確認できます。

## **ラベルによる並べ替え**
`PivotField.sortBy(SortOrder)` は、ピボットフィールドの項目をキャプションに基づいて並べ替えます。行フィールドに適用し、`pivotTable.calculateData()` を呼び出すと、行ラベルはアルファベット昇順で表示されます。
サンプルデータには、アルファベット順ではないソース順で 3 つの地域 `West`、`East`、`North` が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルで並べ替えます。
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` でサンプルの `PivotTable` を作成し、返された `PivotTable` をそのまま使用します。
2. `region` を行領域、`sales` をデータ領域に追加します。
3. ピボットのデータ部分が存在するように `pivotTable.calculateData()` を 1 回呼び出します。
4. 行フィールドに対して `regionField.sortBy(SortOrder.ASCENDING)` を呼び出します。
5. もう一度 `pivotTable.calculateData()` を呼び出し、レンダリングされた行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
レンダリングされた行は、ソース順の `West`、`East`、`North` から、以下に示すアルファベット順に変更されます。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
フィールドに値に基づく自動並べ替え設定がすでに適用されている場合、1 引数版 `sortBy(SortOrder)` の呼び出しはその設定の方向だけを変更します。フィールドをラベルによる並べ替えに戻すわけではありません。現在の並べ替えモードを確認するには、`PivotField.getSortSetting().getIsSortByLabels()` を確認します。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` は、キャプションではなく、データフィールドの値に基づいてピボットフィールドの項目を順位付けします。`cellName` が `null` の場合、項目は `fieldSortedBy` で指定されたデータフィールドの総合計で順位付けされます。
サンプルデータの地域合計は、`West` が `60`、`East` が `70`、`North` が `80` です。したがって、総合計による降順の並べ替えでは `North` が先頭になります。
次の手順で、行フィールドを総合計で並べ替えます。
1. 同じサンプルの `PivotTable` を作成し、`region` を行領域、`sales` を唯一のデータフィールドにします。
2. ピボットのデータ部分が存在するように `pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrder.DESCENDING, 0, null)` を呼び出し、データフィールド（インデックス `0`）の総合計に基づいて地域を順位付けします。
4. もう一度 `pivotTable.calculateData()` を呼び出し、レンダリングされた行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
レンダリングされた行は、`West`、`East`、`North` から以下の順位に変更されます。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **選択した行または列による並べ替え**
同じ 3 引数版オーバーロードでは、`cellName` に列または行内のセル名を指定すると、項目をその選択した列または行の値に基づいて順位付けできます。値列内の任意のセル（データ部分のセル、総合計セル、列ヘッダーセルのいずれか）は、行フィールドの並べ替え対象として指定できます。`Aspose.Cells` がそのセルが属する列として解決するためです。列フィールドで値行を指定する場合も同様です。以下の例では総合計セルを使用しています。値列に含まれないセル（行ラベルセルやピボット領域外のセルなど）を指定すると、`IllegalArgumentException` がスローされます。
サンプルでは、今度は `quarter` を列領域に配置します。レンダリングされたピボットは `E2` セルから始まるため、四半期ヘッダーは `3` 行目、地域行は `4` 行から `6` 行までを占め、総合計行は `7` 行目です。列 `G` には `Q2` の値が入り、`G7` は `Q2` 列の総合計セルになります。
次の手順で、行フィールドを選択した列で並べ替えます。
1. `region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置したサンプルの `PivotTable` を作成します。
2. ピボットのデータ部分が存在するように `pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. もう一度 `pivotTable.calculateData()` を呼び出し、レンダリングされた行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は、`East` が `60`、`North` が `50`、`West` が `20` であるため、降順の並べ替えでは次の順序になります。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

列フィールドも同様に並べ替えられますが、選択したセルが行を指す点が異なります。総合計列は列 `H` で、`West` の行は行 `4` なので、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` が `40`、`Q2` が `20` が入っているため、この行の値による降順の並べ替えでは `Q1` が `Q2` より前に配置されます。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **自動並べ替え設定の取得**
`PivotField.getSortSetting()` は、フィールドに現在適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして返します。各メソッドは、フィールドの並べ替え方法を示します。
- `getSortType()` は並べ替え方向を返します。`SortOrder.ASCENDING` の場合は `0`、`SortOrder.DESCENDING` の場合は `1`、`SortOrder.NATURAL` の場合は `2` です。`NATURAL` は項目をソース順のまま保持します。新しいフィールドでは `2` が返されます。
- `isSortByLabels()` は、項目がキャプションに基づいて並べ替えられる場合に `true` を返します。
- `getSortBy()` は、項目を順位付けするデータフィールドの 0 始まりのインデックスを返します。フィールドがラベルに基づいて並べ替えられる場合は `-1` を返します。
- `getCell()` は、選択した値列または行を指定するセル名を返します。ラベルによる並べ替えや総合計による並べ替えの場合は `null` を返します。
- `getLineTypeSortedBy()` は、項目を総合計で順位付けする場合は `2`（`PivotLineType.GRAND_TOTAL`）、選択した行または列で順位付けする場合は `0`（`PivotLineType.REGULAR`）を返します。ラベルによる並べ替えも `2` を返すため、モードを区別するには `isSortByLabels()` を使用します。
- `isSimpleSort()` は、新しいフィールドでは `true` を返し、`sortBy` メソッドの適用後も `true` のままです。
この設定は `PivotTable` に保存され、ワークブックを保存して再読み込みしても維持されます。

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-java/discrete-group-pivot-fields/)
- [ピボットテーブルでトップ 10 の表示またはフィルター](/cells/ja/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}