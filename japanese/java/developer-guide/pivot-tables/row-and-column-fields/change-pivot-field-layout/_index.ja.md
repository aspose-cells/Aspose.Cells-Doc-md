---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: Aspose.Cells for Java を使用して、入れ子になったピボットテーブルの行フィールドのレイアウトを、アウトライン形式、コンパクト形式、表形式、および構成可能な小計設定で変更する方法を学びます。
keywords: Aspose.Cells, Aspose.Cells for Java, ピボットテーブル, ピボットフィールド, showInOutlineForm, showInCompactForm, showSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
ピボットテーブルの行領域に 2 つ以上のフィールド（例: `region` の下に `quarter`）を配置すると、内側のフィールドの項目が外側のフィールドの項目の下にネストされます。このページに記載している既定値と描画結果は、Aspose.Cells for Java 26.11 で検証しています。
Aspose.Cells は、この入れ子関係を外側の `PivotField` にある 3 つの読み書き可能な `boolean` プロパティで制御します。Java では、これらのプロパティは getter および setter メソッドから取得または設定できます。これらは Excel の「フィールドの設定」ダイアログにある「レイアウトと印刷」タブの次のオプションに対応します。
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **アウトライン形式で項目ラベルを表示**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **同じ列に次のフィールドのラベルを表示（コンパクト形式）**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **グループの先頭に小計を表示**
- **`PivotField.getShowInOutlineForm()` および `PivotField.setShowInOutlineForm(boolean)`**
  - 読み書き可能な `boolean` プロパティです。
  - 新規に作成したピボットテーブルでの既定値は `true` です。
  - `false` に設定すると、アウトライン形式が無効になり、表形式が適用されます。
  - 表形式では、最初のネストした項目が外側ラベルと同じ行を使用します。外側ラベルは後続の詳細行には繰り返されず、各グループは `West Total` のような独立した小計行で終了します。
- **`PivotField.getShowInCompactForm()` および `PivotField.setShowInCompactForm(boolean)`**
  - 読み書き可能な `boolean` プロパティです。
  - 新規に作成したピボットテーブルでの既定値は `true` です。
  - `true` の場合、ネストしたフィールドのラベルは外側のフィールドのラベルと同じ列に表示されます。
  - `false` に設定すると、ネストしたフィールドに独自の列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトライン形式のサブモードです。そのため、`getShowInCompactForm()` は `getShowInOutlineForm()` が `true` を返す場合にのみ描画に影響します。
- **`PivotField.getShowSubtotalAtTop()` および `PivotField.setShowSubtotalAtTop(boolean)`**
  - 読み書き可能な `boolean` プロパティです。
  - 新規に作成したピボットテーブルでの既定値は `true` です。
  - `true` の場合、外側項目の小計は、その項目のグループにおける先頭行に表示されます。
  - `false` に設定すると、グループの詳細行の後ろにある独立した行に小計が配置されます。この行のラベルは、`West Total` のように項目名に `Total` を付けたものです。

{{% alert color="primary" %}}
3 つのプロパティは互いに影響します。`getShowInCompactForm()` は `getShowInOutlineForm()` が `true` を返す場合にのみ描画に影響します。また、`setShowInOutlineForm(false)` で生成される表形式では、`getShowSubtotalAtTop()` の戻り値にかかわらず、小計行が各グループの下に表示されます。
{{% /alert %}}

これらのプロパティは、内側のフィールドの項目をまとめている外側の行フィールドに適用します。プロパティを変更した後、`PivotTable.calculateData()` を呼び出すと、描画されるピボットテーブルの範囲に新しいレイアウトが反映されます。これらのプロパティ値はピボットテーブルの定義に保存され、ワークブックを保存して再読み込みしても維持されます。
Aspose.Cells は、ピボットテーブル全体に対する次の引数なしショートカットも提供します。
- `PivotTable.showInCompactForm()` は、すべての行フィールドについてアウトライン形式とコンパクト形式を有効にします。
- `PivotTable.showInOutlineForm()` は、すべての行フィールドについてアウトライン形式を有効にし、コンパクト形式を無効にします。
- `PivotTable.showInTabularForm()` は、すべての行フィールドについてアウトライン形式とコンパクト形式の両方を無効にします。
`showInTabularForm()` は `PivotTable` のメソッドです。個々のフィールドを表形式にするには、そのフィールドに対して `setShowInOutlineForm(false)` を呼び出します。

## **考えられる使用シナリオ**
- **横方向の幅の削減:** 複数のネストした行フィールドを持つレポートは、アウトライン形式では各フィールドが列を占めるため、横方向に広くなります。コンパクト形式では行ラベルが 1 列にまとまるため、横方向の空間を節約できます。
- **表形式の一覧の作成:** 各グループについて、外側ラベルと最初の内側項目を同じ行に並べ、その後に残りの詳細行を配置し、独立した小計行で終わる一覧を好む読み手がいます。アウトライン形式を無効にすると、この形式になります。
- **会計レポートの作成:** 会計レポートでは、各小計をそのグループの詳細行の後に配置する必要がある場合があります。`setShowSubtotalAtTop(false)` を呼び出すと、各小計がグループの末尾に移動します。

## **ネストしたラベルを別の列に表示**
`PivotField.getShowInCompactForm()` および `PivotField.setShowInCompactForm(boolean)` は、ネストしたフィールドのラベルと外側のフィールドのラベルを同じ列に表示するかどうかを制御します。Aspose.Cells で作成したピボットテーブルは、コンパクト形式で開始します。
1. サンプルのワークブックとピボットテーブルを作成します。
2. `region`、続いて `quarter` を行領域に追加し、`sales` をデータ領域に追加してから `calculateData()` を呼び出します。
3. 描画されたセルから既定のコンパクト形式を読み取ります。
4. `pivotTable.getRowFields().get(0)` に対して `setShowInCompactForm(false)` を呼び出し、その後 `calculateData()` をもう一度呼び出します。
5. アウトライン形式を読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` の値は `Row Labels` です。
- `E4` の値は `Q1` です。
- `F3` の値は `60` です。
- 四半期のラベルは地域ラベルと同じ列 E に配置され、値は列 F に配置されます。
- 描画されたピボット領域は `E2:F12` を占めます。
`setShowInCompactForm(false)` を適用すると、ネストしたラベルは独自の列に移動し、アウトライン形式は有効なままです。変更後のレイアウトは次のとおりです。
- `F2` の値は `quarter` です。
- `F4` の値は `Q1` です。
- `G3` の値は `60` です。
- ネストしたラベルは列 F を占め、値は列 G を占めます。
- 描画されたピボット領域は `E2:G12` に広がります。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **アウトライン形式を無効化**
`PivotField.getShowInOutlineForm()` および `PivotField.setShowInOutlineForm(boolean)` は、フィールドがアウトライン形式を採用するかどうかを制御します。`false` に設定すると、この形式が無効になり、表形式が適用されます。
- 最初のネストした項目は、外側ラベルと同じ行を使用します。
- グループ内の後続の詳細行には、外側ラベルは表示されません。
- 各グループは独立した小計行で終了します。
- `getShowInOutlineForm()` が `false` の場合、`getShowInCompactForm()` は表示に影響しないため、この例では既定値のままにします。
1. 同じサンプルのピボットテーブルを新規作成します。
2. `pivotTable.getRowFields().get(0)` に対して `setShowInOutlineForm(false)` を呼び出し、`calculateData()` を呼び出します。
3. 描画されたセルから表形式を読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式は `E2:G12` を占めます。ヘッダーは `E2` が `Row Labels`、`F2` が `quarter`、`G2` が `Sum of sales` です。
`West` グループは 3～5 行目を占めます。
- `E3` の値は `West`、`F3` の値は `Q1`、`G3` の値は `40` です。
- `F4` の値は `Q2`、`G4` の値は `20` です。4 行目には地域ラベルがありません。
- `E5` の値は `West Total`、`G5` の値は `60` です。
`East` グループは 6～8 行目を占めます。
- `E6` の値は `East`、`F6` の値は `Q1`、`G6` の値は `10` です。
- `F7` の値は `Q2`、`G7` の値は `60` です。
- `E8` の値は `East Total`、`G8` の値は `70` です。
`North` グループは 9～11 行目を占めます。
- `E9` の値は `North`、`F9` の値は `Q1`、`G9` の値は `30` です。
- `F10` の値は `Q2`、`G10` の値は `50` です。
- `E11` の値は `North Total`、`G11` の値は `80` です。
`E12` の値は `Grand Total`、`G12` の値は `210` です。このレイアウトでは、`getShowSubtotalAtTop()` の戻り値にかかわらず、各グループの下に独立した小計行が表示されます。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **小計を詳細行の下に表示**
`PivotField.getShowSubtotalAtTop()` および `PivotField.setShowSubtotalAtTop(boolean)` は、外側項目の小計の表示位置を制御します。既定のコンパクト形式では、このプロパティは `true` であり、各地域の小計は、その地域のグループ先頭にある地域ラベル行に表示されます。プロパティが `false` の場合、地域行はラベルを保持しますが値を持ちません。詳細行が続き、`West Total` のような独立した行がグループを閉じます。
1. サンプルのピボットテーブルを新規作成し、`calculateData()` を呼び出します。
2. `regionField.getShowSubtotalAtTop()` の戻り値を出力し、`F3` を読み取って、既定の配置（上端に小計を表示）を確認します。
3. `regionField` に対して `setShowSubtotalAtTop(false)` を呼び出し、`calculateData()` をもう一度呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込みし、`pivotTable.getRowFields().get(0)` を再び取得して `getShowSubtotalAtTop()` を呼び出すことで、設定がピボットテーブルに保存されていることを確認します。
変更前、ピボット領域は `E2:F12` を占めます。
- `E3` の値は `West`、`F3` の値は `60` です。
- `E4` の値は `Q1`、`F4` の値は `40` です。
- `E5` の値は `Q2`、`F5` の値は `20` です。
- `E6` の値は `East` です。
変更後、ピボット領域は `E2:F15` を占めます。
- `E3` の値は `West` のままで、`F3` は空です。
- `E4` の値は `Q1`、`F4` の値は `40` です。
- `E5` の値は `Q2`、`F5` の値は `20` です。
- `E6` の値は `West Total`、`F6` の値は `60` です。
- `East` グループは 7～10 行目を占め、10 行目の `East Total` と `70` で終了します。
- `North` グループは 11～14 行目を占め、14 行目の `North Total` と `80` で終了します。
- `E15` の値は `Grand Total`、`F15` の値は `210` です。
独立した小計行は、すべてのグループの末尾に表示されます。3 つの地域グループそれぞれに独立した小計行が追加されるため、ピボット領域は 3 行分縦に長くなります。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/java/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/java/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/java/expand-and-collapse-pivot-field-items/)
- [ピボットテーブルでのピボットフィールドのグループ化](/cells/ja/java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の離散グループ化](/cells/ja/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}