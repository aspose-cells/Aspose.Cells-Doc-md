---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: Aspose.Cells for Python via Java を使用して、入れ子になった PivotTable の行フィールドレイアウトを、アウトライン形式、コンパクト形式、表形式、および設定可能なピボットテーブルの小計に基づいて変更する方法を学びます。
keywords: Aspose.Cells, Python via Java, ピボットテーブル, ピボットフィールド, showInOutlineForm, showInCompactForm, showSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **導入**
PivotTable の行領域に 2 つ以上のフィールド（例: `region` の下に `quarter`）を配置すると、内側のフィールドの項目が外側のフィールドの項目にネストされます。このページに記載している既定値と描画結果は、Aspose.Cells for Python via Java 26.11 で確認しました。
Aspose.Cells は、このネストを、外側の `PivotField` の読み取り可能かつ書き込み可能な 3 つの `boolean` プロパティで制御します。これらのプロパティは、Excel のフィールド設定ダイアログにある **レイアウトと印刷** タブの次のオプションに対応します。
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **アウトライン形式で項目ラベルを表示**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **次のフィールドのラベルを同じ列に表示（コンパクト形式）**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **グループの先頭に小計を表示**
- **`PivotField.getShowInOutlineForm()` と `PivotField.setShowInOutlineForm(...)`**
  - これらは `boolean` 型のゲッターおよびセッターです。
  - 新規に作成した PivotTable では、`getShowInOutlineForm()` の既定値は `true` です。
  - `setShowInOutlineForm(false)` を呼び出すと、アウトライン形式が無効になり、表形式になります。
  - 表形式では、最初のネストされた項目が外側のラベルと同じ行にあり、後続の詳細行で外側のラベルが繰り返されることはなく、各グループは `West Total` などの独立した小計行で終了します。
- **`PivotField.getShowInCompactForm()` と `PivotField.setShowInCompactForm(...)`**
  - これらは `boolean` 型のゲッターおよびセッターです。
  - 新規に作成した PivotTable では、`getShowInCompactForm()` の既定値は `true` です。
  - このプロパティが `true` の場合、ネストされたフィールドのラベルは外側のフィールドのラベルと同じ列に表示されます。
  - `setShowInCompactForm(false)` を呼び出すと、ネストされたフィールドに独自の列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトライン形式の下位モードです。したがって、`getShowInCompactForm()` が描画に影響するのは、`getShowInOutlineForm()` が `true` の場合だけです。
- **`PivotField.getShowSubtotalAtTop()` と `PivotField.setShowSubtotalAtTop(...)`**
  - これらは `boolean` 型のゲッターおよびセッターです。
  - 新規に作成した PivotTable では、`getShowSubtotalAtTop()` の既定値は `true` です。
  - `true` の場合、外側の項目の小計は、その項目の行にグループの先頭として表示されます。
  - `setShowSubtotalAtTop(false)` を呼び出すと、小計はグループの詳細行の後に独立した行として配置されます。この行のラベルは、`West Total` のように項目名に `Total` を付けたものになります。

{{% alert color="primary" %}}
3 つのプロパティは互いに影響し合います。`getShowInCompactForm()` が描画に影響するのは `getShowInOutlineForm()` が `true` の場合だけです。また、`setShowInOutlineForm(false)` で生成される表形式では、`getShowSubtotalAtTop()` の値にかかわらず、各グループの下に小計行が表示されます。
{{% /alert %}}

これらのプロパティは、ネストされたフィールドを含む外側の行フィールドに適用します。プロパティを変更した後には `PivotTable.calculateData()` を呼び出し、描画される PivotTable の範囲に新しいレイアウトが反映されるようにします。プロパティ値は PivotTable の定義に格納され、ワークブックを保存して再読み込みした後も維持されます。
Aspose.Cells は、PivotTable 全体に対する次の引数なしのショートカットも提供します。
- `PivotTable.showInCompactForm()` は、すべての行フィールドでアウトライン形式とコンパクト形式を有効にします。
- `PivotTable.showInOutlineForm()` は、すべての行フィールドでアウトライン形式を有効にし、コンパクト形式を無効にします。
- `PivotTable.showInTabularForm()` は、すべての行フィールドでアウトライン形式とコンパクト形式の両方を無効にします。
`showInTabularForm()` は `PivotTable` のメソッドです。単一のフィールドについては、そのフィールドで `setShowInOutlineForm(false)` を呼び出すことで表形式にできます。

## **考えられる使用シナリオ**
- **水平方向の占有幅を削減する:** アウトライン形式では各フィールドが列を占めるため、ネストされた行フィールドを複数持つレポートが横方向に広がります。コンパクト形式では行ラベルを 1 列にまとめられるため、水平方向の空間を節約できます。
- **表形式の一覧を作成する:** 各グループの先頭行に外側のラベルと最初の内側の項目を並べて表示し、残りの詳細行を続けて、独立した小計行で締める一覧です。アウトライン形式を無効にすると、この形式になります。
- **会計レポートを作成する:** 会計レポートでは、各小計がグループの詳細行の後に続く必要がある場合があります。`setShowSubtotalAtTop(false)` を呼び出すと、各小計がグループの末尾に移動します。

## **ネストされたラベルを別の列に表示**
`PivotField.getShowInCompactForm()` は、ネストされたフィールドのラベルを外側のフィールドと同じ列に表示するかどうかを制御します。Aspose.Cells で作成した PivotTable の初期形式はコンパクト形式です。
1. サンプルワークブックと PivotTable を作成します。
2. `region`、続いて `quarter` を行領域に追加し、`sales` をデータ領域に追加して、`calculateData()` を呼び出します。
3. 描画されたセルから既定のコンパクトレイアウトを読み取ります。
4. `pivotTable.getRowFields().get(0)` の `setShowInCompactForm(false)` を呼び出し、その後で `calculateData()` を再度呼び出します。
5. アウトライン形式を読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` の値は `Row Labels` です。
- `E4` の値は `Q1` です。
- `F3` の値は `60` です。
- 四半期のラベルは地域ラベルと E 列を共有し、値は F 列を占めます。
- 描画されたピボット領域は `E2:F12` を占めます。
`setShowInCompactForm(false)` を呼び出すと、ネストされたラベルは独自の列に移動し、アウトライン形式は有効なままになります。その後のレイアウトは次のとおりです。
- `F2` の値は `quarter` です。
- `F4` の値は `Q1` です。
- `G3` の値は `60` です。
- ネストされたラベルは F 列を占め、値は G 列を占めます。
- 描画されたピボット領域は `E2:G12` に広がります。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **アウトライン形式を無効にする**
`PivotField.getShowInOutlineForm()` は、フィールドがアウトライン形式を使用するかどうかを制御します。`setShowInOutlineForm(false)` を呼び出すと、この形式が無効になり、表形式配置になります。
- 最初のネストされた項目は外側のラベルと同じ行にあります。
- 外側のラベルはグループ内の後続の詳細行では繰り返されません。
- 各グループは独立した小計行で終了します。
- `getShowInOutlineForm()` が `false` の間、`getShowInCompactForm()` は効果を持たないため、この例では `getShowInCompactForm()` を既定値のままにします。
1. 同じサンプルの PivotTable を新規に作成します。
2. `pivotTable.getRowFields().get(0)` の `setShowInOutlineForm(false)` を呼び出し、`calculateData()` を呼び出します。
3. 描画されたセルから表形式レイアウトを読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式レイアウトは `E2:G12` を占めます。ヘッダーは、`E2` の `Row Labels`、`F2` の `quarter`、`G2` の `Sum of sales` です。
`West` グループは 3～5 行目を占めます。
- `E3` は `West`、`F3` は `Q1`、`G3` は `40` です。
- `F4` は `Q2`、`G4` は `20` です。4 行目には地域ラベルがありません。
- `E5` は `West Total`、`G5` は `60` です。
`East` グループは 6～8 行目を占めます。
- `E6` は `East`、`F6` は `Q1`、`G6` は `10` です。
- `F7` は `Q2`、`G7` は `60` です。
- `E8` は `East Total`、`G8` は `70` です。
`North` グループは 9～11 行目を占めます。
- `E9` は `North`、`F9` は `Q1`、`G9` は `30` です。
- `F10` は `Q2`、`G10` は `50` です。
- `E11` は `North Total`、`G11` は `80` です。
`E12` は `Grand Total`、`G12` は `210` です。このレイアウトでは、`getShowSubtotalAtTop()` の値にかかわらず、各グループの下に独立した小計行が表示されます。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **小計を詳細行の下に表示**
`PivotField.getShowSubtotalAtTop()` は、外側の項目の小計位置を制御します。既定のコンパクトレイアウトでは、このプロパティは `true` であり、各地域の小計はグループの先頭にある地域自身の行に表示されます。プロパティが `false` の場合、地域行はラベルを保持しますが値は表示されず、その後の詳細行に続いて、`West Total` のような独立した行がグループを閉じます。
1. サンプルの PivotTable を新規に作成し、`calculateData()` を呼び出します。
2. `regionField.getShowSubtotalAtTop()` を出力し、`F3` を読み取って、既定の先頭小計レイアウトを表示します。
3. `regionField` の `setShowSubtotalAtTop(false)` を呼び出し、その後で `calculateData()` を再度呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込みし、`getRowFields().get(0)` を再度取得して `getShowSubtotalAtTop()` を読み取り、この設定が PivotTable に保存されていることを示します。
変更前、ピボット領域は `E2:F12` を占めます。
- `E3` は `West`、`F3` は `60` です。
- `E4` は `Q1`、`F4` は `40` です。
- `E5` は `Q2`、`F5` は `20` です。
- `E6` は `East` です。
変更後、ピボット領域は `E2:F15` を占めます。
- `E3` は `West` のままですが、`F3` は空です。
- `E4` は `Q1`、`F4` は `40` です。
- `E5` は `Q2`、`F5` は `20` です。
- `E6` は `West Total`、`F6` は `60` です。
- `East` グループは 7～10 行目を占め、10 行目の `East Total` と `70` で終了します。
- `North` グループは 11～14 行目を占め、14 行目の `North Total` と `80` で終了します。
- `E15` は `Grand Total`、`F15` は `210` です。
独立した小計行は各グループの下部にあります。3 つの地域グループそれぞれに独立した小計行が追加されるため、ピボット領域は 3 行高くなります。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/python-java/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/python-java/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/python-java/expand-and-collapse-pivot-field-items/)
- [ピボットテーブル内でピボットフィールドをグループ化する](/cells/ja/python-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}