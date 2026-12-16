---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: 入れ子になったピボットテーブルの行フィールドレイアウトを、アウトライン形式、コンパクト形式、表形式、および構成可能なピボットテーブルの小計設定を使って変更する方法を Aspose.Cells for Node.js via Java で学びます。
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, ピボットテーブル, ピボットフィールド, showInOutlineForm, showInCompactForm, showSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
ピボットテーブルの行領域に 2 つ以上のフィールドを配置した場合（たとえば `region` の下に `quarter` を配置した場合）、内側のフィールドの項目は、外側のフィールドの項目の下にネストされます。このページに記載する既定値と表示結果は、Aspose.Cells for Node.js via Java 26.11 で確認済みです。
Aspose.Cells はこのネストを、外側の `PivotField` に用意された 3 つの読み取り可能かつ書き込み可能な `Boolean` 設定で制御します。これらの設定は JavaBean アクセサーを介して公開され、Excel のフィールド設定ダイアログの **レイアウトと印刷** タブにある次のオプションに対応します。
- アウトライン形式 (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **アウトライン形式で項目ラベルを表示**
- コンパクト形式 (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **同じ列に次のフィールドのラベルを表示（コンパクト形式）**
- 小計の位置 (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **グループの先頭に小計を表示**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - これは読み取り可能かつ書き込み可能な `Boolean` 設定です。
  - 新規作成したピボットテーブルでの既定値は `true` です。
  - `false` に設定すると、アウトライン形式が無効になり、表形式レイアウトになります。
  - 表形式レイアウトでは、最初のネストされた項目が外側のラベルと同じ行に配置されます。後続の詳細行には外側のラベルが繰り返されず、各グループは `West Total` のような独立した小計行で終了します。
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - これは読み取り可能かつ書き込み可能な `Boolean` 設定です。
  - 新規作成したピボットテーブルでの既定値は `true` です。
  - この設定が `true` の場合、ネストされたフィールドのラベルは、外側のフィールドのラベルと同じ列に表示されます。
  - `false` に設定すると、ネストされたフィールドに専用の列が割り当てられ、コンパクト形式を無効にしたアウトライン形式になります。
  - コンパクト形式はアウトライン形式のサブモードです。したがって、`setShowInCompactForm(Boolean)` は、`getShowInOutlineForm()` が `true` を返す場合にのみレンダリングに影響します。
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - これは読み取り可能かつ書き込み可能な `Boolean` 設定です。
  - 新規作成したピボットテーブルでの既定値は `true` です。
  - `true` の場合、外側の項目の小計は、その項目の行に、グループの先頭として表示されます。
  - `false` に設定すると、小計はグループの詳細行の後の独立した行に配置されます。その行のラベルは、項目名に `Total` を加えた `West Total` のようなラベルになります。

{{% alert color="primary" %}}
これらの 3 つの設定は互いに影響します。`setShowInCompactForm(Boolean)` は、`getShowInOutlineForm()` が `true` を返す場合にのみレンダリングに影響します。また、`setShowInOutlineForm(false)` で生成される表形式レイアウトでは、`getShowSubtotalAtTop()` の戻り値にかかわらず、各グループの下部に小計行が表示されます。
{{% /alert %}}

これらの設定は、項目にネストされたフィールドを含む外側の行フィールドに適用します。設定を変更した後、`pivotTable.calculateData()` を呼び出すと、レンダリングされるピボットテーブルの範囲に新しいレイアウトが反映されます。設定値はピボットテーブルの定義に格納され、ワークブックを保存して再読み込みしても保持されます。
Aspose.Cells は、表全体に対する次の引数なしショートカットも提供します。
- `PivotTable.showInCompactForm()` は、すべての行フィールドでアウトライン形式とコンパクト形式を有効にします。
- `PivotTable.showInOutlineForm()` は、すべての行フィールドでアウトライン形式を有効にし、コンパクト形式を無効にします。
- `PivotTable.showInTabularForm()` は、すべての行フィールドでアウトライン形式とコンパクト形式の両方を無効にします。
`showInTabularForm()` は `PivotTable` のメソッドです。単一のフィールドで表形式レイアウトにするには、そのフィールドに対して `setShowInOutlineForm(false)` を呼び出します。

## **利用シナリオ**
- **水平幅の削減:** 複数のネストされた行フィールドを持つレポートは、各フィールドが列を占めるため、アウトライン形式では幅広くなります。コンパクト形式では行ラベルを 1 列にまとめ、水平方向のスペースを節約できます。
- **表形式の一覧の作成:** 各グループの先頭で外側のラベルと最初の内側の項目を横並びに表示し、その後に残りの詳細行を続けて、独立した小計行で終わる一覧を好むユーザーもいます。アウトライン形式を無効にすると、この表示になります。
- **会計形式のレポートの作成:** 会計レポートでは、各小計をグループの詳細行の後に配置する必要がある場合があります。`setShowSubtotalAtTop(false)` を呼び出すと、各小計がグループの末尾に移動します。

## **ネストされたラベルを別の列に表示**
`PivotField.getShowInCompactForm()` と `PivotField.setShowInCompactForm(Boolean)` は、ネストされたフィールドのラベルを外側のフィールドと同じ列に配置するかどうかを制御します。Aspose.Cells で作成したピボットテーブルは、コンパクト形式で開始されます。
1. サンプルワークブックとピボットテーブルを作成します。
2. `region`、続いて `quarter` を行領域に追加し、`sales` をデータ領域に追加して、`pivotTable.calculateData()` を呼び出します。
3. 表示されたセルから既定のコンパクト形式を読み取ります。
4. `pivotTable.getRowFields().get(0)` に対して `setShowInCompactForm(false)` を呼び出し、その後で `pivotTable.calculateData()` をもう一度呼び出します。
5. アウトライン形式を読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` の値は `Row Labels` です。
- `E4` の値は `Q1` です。
- `F3` の値は `60` です。
- `quarter` のラベルは列 E を `region` ラベルと共有し、値は列 F を占めます。
- 表示されたピボット領域は `E2:F12` を占めます。
`setShowInCompactForm(false)` を呼び出すと、ネストされたラベルは独自の列に移動し、アウトライン形式は有効なままです。レイアウトは次のようになります。
- `F2` の値は `quarter` です。
- `F4` の値は `Q1` です。
- `G3` の値は `60` です。
- ネストされたラベルは列 F を占め、値は列 G を占めます。
- 表示されたピボット領域は `E2:G12` に広がります。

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **アウトライン形式を無効にする**
`PivotField.getShowInOutlineForm()` と `PivotField.setShowInOutlineForm(Boolean)` は、フィールドがアウトライン形式を使用するかどうかを制御します。`false` に設定すると、この形式が無効になり、表形式の配置になります。
- 最初のネストされた項目は外側のラベルと同じ行を共有します。
- 外側のラベルはグループの後続の詳細行では繰り返されません。
- 各グループは独立した小計行で終了します。
- `getShowInOutlineForm()` が `false` の場合、`getShowInCompactForm()` は無効であるため、この例では既定値のままにしています。
1. 同じ構成のサンプルピボットテーブルを新規作成します。
2. `pivotTable.getRowFields().get(0)` に対して `setShowInOutlineForm(false)` を呼び出し、`pivotTable.calculateData()` を呼び出します。
3. 表示されたセルから表形式レイアウトを読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式レイアウトは `E2:G12` を占めます。ヘッダーは `E2` が `Row Labels`、`F2` が `quarter`、`G2` が `Sum of sales` です。
`West` グループは 3 行目から 5 行目まで配置されます。
- `E3` は `West`、`F3` は `Q1`、`G3` は `40` です。
- `F4` は `Q2`、`G4` は `20` です。4 行目には `region` ラベルがありません。
- `E5` は `West Total`、`G5` は `60` です。
`East` グループは 6 行目から 8 行目まで配置されます。
- `E6` は `East`、`F6` は `Q1`、`G6` は `10` です。
- `F7` は `Q2`、`G7` は `60` です。
- `E8` は `East Total`、`G8` は `70` です。
`North` グループは 9 行目から 11 行目まで配置されます。
- `E9` は `North`、`F9` は `Q1`、`G9` は `30` です。
- `F10` は `Q2`、`G10` は `50` です。
- `E11` は `North Total`、`G11` は `80` です。
`E12` は `Grand Total`、`G12` は `210` です。このレイアウトでは、`getShowSubtotalAtTop()` の戻り値にかかわらず、各グループの下部に個別の小計行が表示されます。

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **小計を詳細行の下に表示**
`PivotField.getShowSubtotalAtTop()` と `PivotField.setShowSubtotalAtTop(Boolean)` は、外側の項目の小計の位置を制御します。既定のコンパクト形式では、`getShowSubtotalAtTop()` が `true` を返し、その地域の小計は、グループ先頭の地域自身の行に表示されます。`setShowSubtotalAtTop(false)` を呼び出すと、地域行はラベルを保持しますが値は空になり、その後に詳細行が続き、`West Total` のような独立した行でグループが終了します。
1. サンプルピボットテーブルを新規作成し、`pivotTable.calculateData()` を呼び出します。
2. `regionField.getShowSubtotalAtTop()` を出力し、`F3` を読み取ることで、既定の先頭小計レイアウトを確認します。
3. `regionField.setShowSubtotalAtTop(false)` を呼び出し、その後で `pivotTable.calculateData()` をもう一度呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込みし、`pivotTable.getRowFields().get(0)` を再び取得してから `getShowSubtotalAtTop()` を呼び出すことで、設定がピボットテーブルに格納されていることを確認します。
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
- `East` グループは 7 行目から 10 行目まで配置され、10 行目には `East Total` と `70` が表示されて終了します。
- `North` グループは 11 行目から 14 行目まで配置され、14 行目には `North Total` と `80` が表示されて終了します。
- `E15` は `Grand Total`、`F15` は `210` です。
個別の小計行は各グループの下部にあります。3 つの地域グループそれぞれに個別の小計行が追加されるため、ピボット領域は 3 行高くなります。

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/nodejs-java/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/nodejs-java/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/nodejs-java/expand-and-collapse-pivot-field-items/)
- [ピボットテーブル内でピボットフィールドをグループ化](/cells/ja/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の離散グループ化](/cells/ja/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}