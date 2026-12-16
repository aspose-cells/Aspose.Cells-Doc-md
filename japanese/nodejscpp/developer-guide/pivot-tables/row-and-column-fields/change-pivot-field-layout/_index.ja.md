---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: Aspose.Cells for Node.js via C++ で、アウトライン形式、コンパクト形式、表形式、および設定可能な小計表示を利用して、入れ子になったピボットテーブルの行フィールドのレイアウトを変更する方法を学びます。
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, ピボットテーブル, ピボットフィールド, showInOutlineForm, showInCompactForm, showSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
2つ以上のフィールドを PivotTable の行領域に配置した場合、たとえば `region` を `quarter` より外側（上位）に配置すると、内側のフィールドの項目は、外側のフィールドの項目の下にネストされます。このページで示す既定値と表示結果は、Aspose.Cells for Node.js via C++ 26.11 で検証しています。
Aspose.Cells は、外側の `PivotField` にある3つの読み書き可能な Boolean プロパティを使用して、この入れ子構造を制御します。これらのプロパティは、Excel の「フィールドの設定」ダイアログの「レイアウトと印刷」タブにある次のオプションに対応します。
- `showInOutlineForm`: **項目ラベルをアウトライン形式で表示**
- `showInCompactForm`: **同じ列に次のフィールドのラベルを表示（コンパクト形式）**
- `showSubtotalAtTop`: **グループの先頭に小計を表示**
- **`PivotField.showInOutlineForm`**
  - 読み書き可能な `Boolean` プロパティです。
  - 新規作成した PivotTable での既定値は `true` です。
  - `false` に設定すると、アウトライン形式が無効になり、表形式になります。
  - 表形式では、最初のネストされた項目が外側のラベルと同じ行に置かれ、後続の詳細行では外側のラベルが繰り返されず、各グループは `West Total` のような個別の小計行で終了します。
- **`PivotField.showInCompactForm`**
  - 読み書き可能な `Boolean` プロパティです。
  - 新規作成した PivotTable での既定値は `true` です。
  - このプロパティが `true` の間、ネストされたフィールドのラベルは外側フィールドのラベルと同じ列に表示されます。
  - `false` に設定すると、ネストされたフィールドに専用の列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトライン形式のサブモードです。したがって、`showInOutlineForm` が `true` の間だけ、`showInCompactForm` が表示に影響します。
- **`PivotField.showSubtotalAtTop`**
  - 読み書き可能な `Boolean` プロパティです。
  - 新規作成した PivotTable での既定値は `true` です。
  - `true` の場合、外側の項目の小計は、その項目自身の行（グループの先頭）に表示されます。
  - `false` に設定すると、小計はグループの詳細行の後に個別の行として配置され、項目名に `Total` を付けた `West Total` のような行に表示されます。

{{% alert color="primary" %}}
この3つのプロパティは相互に影響します。`showInCompactForm` は、`showInOutlineForm` が `true` の場合のみ表示に影響します。また、`showInOutlineForm = false` で生成される表形式では、`showSubtotalAtTop` の値に関係なく、各グループの下側に小計行が表示されます。
{{% /alert %}}

これらのプロパティは、内側のフィールドがネストされる外側の行フィールドに適用します。プロパティを変更した後、`pivotTable.calculateData()` を呼び出し、表示された PivotTable の範囲に新しいレイアウトが反映されるようにします。プロパティ値は PivotTable の定義に保存されるため、ワークブックを保存して再読み込みしても保持されます。
Aspose.Cells は、ピボットテーブル全体に対する次の引数なしのショートカットも提供します。
- `pivotTable.showInCompactForm()` は、すべての行フィールドの `showInOutlineForm` と `showInCompactForm` を `true` に設定します。
- `pivotTable.showInOutlineForm()` は、すべての行フィールドの `showInOutlineForm` を `true`、`showInCompactForm` を `false` に設定します。
- `pivotTable.showInTabularForm()` は、すべての行フィールドで両方のプロパティを `false` に設定します。
`showInTabularForm()` は `PivotTable` のメソッドです。1つのフィールドを表形式にするには、そのフィールドの `showInOutlineForm` プロパティを `false` に設定します。

## **利用シナリオ**
- **水平方向の幅の削減:** 複数のネストされた行フィールドを持つレポートは、各フィールドが列を占めるため、アウトライン形式では幅広くなります。コンパクト形式では行ラベルを1列にまとめられるため、水平方向のスペースを節約できます。
- **表形式の一覧の作成:** 外側ラベルと最初の内側項目を横並びで開始し、残りの詳細行に続き、個別の小計行で終わる一覧を好むユーザー向けの形式です。アウトライン形式を無効にすると、この形式になります。
- **会計レポートの作成:** 会計レポートでは、各小計をそのグループの詳細行の後に配置する必要がある場合があります。`showSubtotalAtTop` を `false` に設定すると、各小計がグループの下端に移動します。

## **ネストされたラベルを別の列に表示**
`PivotField.showInCompactForm` は、ネストされたフィールドのラベルと外側フィールドのラベルを同じ列に配置するかどうかを制御します。Aspose.Cells で作成した PivotTable は、コンパクト形式で開始します。
1. サンプルワークブックと PivotTable を作成します。
2. `region`、続いて `quarter` を行領域に追加し、`sales` をデータ領域に追加して、`calculateData()` を呼び出します。
3. 表示されたセルから既定のコンパクト形式を読み取ります。
4. `pivotTable.rowFields.get(0)` の `showInCompactForm` を `false` に設定し、もう一度 `calculateData()` を呼び出します。
5. アウトライン形式を読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` の値は `Row Labels` です。
- `E4` の値は `Q1` です。
- `F3` の値は `60` です。
- 四半期のラベルは地域ラベルと同じ列 E に表示され、値は列 F に配置されます。
- 表示されたピボット領域は `E2:F12` を占めます。
`showInCompactForm` を `false` に設定すると、アウトライン形式は有効なまま、ネストされたラベルが専用の列に移動します。変更後のレイアウトは次のとおりです。
- `F2` の値は `quarter` です。
- `F4` の値は `Q1` です。
- `G3` の値は `60` です。
- ネストされたラベルは列 F に配置され、値は列 G に配置されます。
- 表示されたピボット領域は `E2:G12` に広がります。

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **アウトライン形式を無効にする**
`PivotField.showInOutlineForm` は、フィールドがアウトライン形式を使用するかどうかを制御します。`false` に設定すると、この形式が無効になり、表形式になります。
- 最初のネストされた項目は外側のラベルと同じ行に置かれます。
- 外側のラベルは、グループ内の後続の詳細行では繰り返されません。
- 各グループは個別の小計行で終了します。
- `showInOutlineForm` が `false` の場合、`showInCompactForm` は影響しないため、この例では既定値のままにします。
1. 同じサンプルの PivotTable を新規作成します。
2. `pivotTable.rowFields.get(0)` の `showInOutlineForm` を `false` に設定し、`calculateData()` を呼び出します。
3. 表示されたセルから表形式を読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式は `E2:G12` を占めます。ヘッダーは、`E2` が `Row Labels`、`F2` が `quarter`、`G2` が `Sum of sales` です。
West グループは3～5行目を占めます。
- `E3` は `West`、`F3` は `Q1`、`G3` は `40` です。
- `F4` は `Q2`、`G4` は `20` です。4行目には地域ラベルがありません。
- `E5` は `West Total`、`G5` は `60` です。
East グループは6～8行目を占めます。
- `E6` は `East`、`F6` は `Q1`、`G6` は `10` です。
- `F7` は `Q2`、`G7` は `60` です。
- `E8` は `East Total`、`G8` は `70` です。
North グループは9～11行目を占めます。
- `E9` は `North`、`F9` は `Q1`、`G9` は `30` です。
- `F10` は `Q2`、`G10` は `50` です。
- `E11` は `North Total`、`G11` は `80` です。
`E12` は `Grand Total`、`G12` は `210` です。このレイアウトでは、`showSubtotalAtTop` の値に関係なく、各グループの下側に個別の小計行が表示されます。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **詳細行の下に小計を表示する**
`PivotField.showSubtotalAtTop` は、外側の項目の小計の位置を制御します。既定のコンパクト形式では、このプロパティは `true` であり、地域の小計は、その地域自身の行（グループの先頭）に表示されます。プロパティが `false` の場合、地域行にはラベルが残りますが値は表示されません。その後に詳細行が続き、`West Total` のような個別の行でグループが終了します。
1. サンプルの PivotTable を新規作成し、`calculateData()` を呼び出します。
2. `regionField.showSubtotalAtTop` を出力し、`F3` を読み取って、既定の先頭小計レイアウトを確認します。
3. `regionField.showSubtotalAtTop` を `false` に設定し、もう一度 `calculateData()` を呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込み、`rowFields.get(0)` を再度取得して `showSubtotalAtTop` を読み取り、この設定が PivotTable の定義に保存されていることを示します。
変更前のピボット領域は `E2:F12` を占めます。
- `E3` は `West`、`F3` は `60` です。
- `E4` は `Q1`、`F4` は `40` です。
- `E5` は `Q2`、`F5` は `20` です。
- `E6` は `East` です。
変更後のピボット領域は `E2:F15` を占めます。
- `E3` は `West` のままですが、`F3` は空です。
- `E4` は `Q1`、`F4` は `40` です。
- `E5` は `Q2`、`F5` は `20` です。
- `E6` は `West Total`、`F6` は `60` です。
- East グループは7～10行目を占め、10行目の `East Total` と `70` で終了します。
- North グループは11～14行目を占め、14行目の `North Total` と `80` で終了します。
- `E15` は `Grand Total`、`F15` は `210` です。
個別の小計行は、すべてのグループの下端に表示されます。3つの地域グループそれぞれに個別の小計行が追加されるため、ピボット領域は3行分高くなります。

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/nodejs-cpp/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/nodejs-cpp/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [ピボットテーブル内でピボットフィールドをグループ化](/cells/ja/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}