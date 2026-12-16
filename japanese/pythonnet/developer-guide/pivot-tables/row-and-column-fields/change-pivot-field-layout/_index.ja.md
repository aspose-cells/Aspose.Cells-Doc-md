---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: Aspose.Cells for Python via .NET を使用して、入れ子になった PivotTable の行フィールドのレイアウト変更について、アウトライン形式、コンパクト形式、表形式、およびピボットテーブルの小計の構成方法を学びます。
keywords: Aspose.Cells, Python via .NET, ピボットテーブル, ピボットフィールド, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
2 つ以上のフィールドを PivotTable の行領域に配置した場合、たとえば `region` の下位（内側）に `quarter` を配置すると、内側のフィールドの項目は外側のフィールドの項目の下にネストされます。このページで示している既定値と表示結果は、Aspose.Cells for Python via .NET 26.11 で確認しました。
Aspose.Cells は、外側の `PivotField` の読み取りおよび書き込み可能な 3 つの `bool` プロパティでこのネストを制御します。これらのプロパティは、Excel のフィールド設定ダイアログの **[レイアウトと印刷]** タブにある次のオプションに対応します。
- `show_in_outline_form`: **項目ラベルをアウトライン形式で表示**
- `show_in_compact_form`: **同じ列に次のフィールドのラベルを表示（コンパクト形式）**
- `show_subtotal_at_top`: **グループの上部に小計を表示**
- **`PivotField.show_in_outline_form`**
  - 読み取りおよび書き込み可能な `bool` プロパティです。
  - 新規に作成した PivotTable での既定値は `true` です。
  - `false` に設定すると、アウトラインレイアウトが無効になり、表形式レイアウトが生成されます。
  - 表形式レイアウトでは、最初のネストされた項目が外側ラベルと同じ行を占め、外側ラベルは後続の詳細行には繰り返されず、各グループは `West Total` のような個別の小計行で終わります。
- **`PivotField.show_in_compact_form`**
  - 読み取りおよび書き込み可能な `bool` プロパティです。
  - 新規に作成した PivotTable での既定値は `true` です。
  - このプロパティが `true` の場合、ネストされたフィールドのラベルは、外側のフィールドのラベルと同じ列に表示されます。
  - `false` に設定すると、ネストされたフィールドに独立した列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトラインレイアウトの一種です。したがって、`show_in_outline_form` が `true` の場合のみ、`show_in_compact_form` がレンダリングに影響します。
- **`PivotField.show_subtotal_at_top`**
  - 読み取りおよび書き込み可能な `bool` プロパティです。
  - 新規に作成した PivotTable での既定値は `true` です。
  - `true` の場合、外側の項目の小計は、その項目の行に、グループの先頭として表示されます。
  - `false` に設定すると、小計はグループの詳細行の後に個別の行として配置され、その行のラベルは `West Total` のように項目名に `Total` を付けたものになります。

{{% alert color="primary" %}}
3 つのプロパティは互いに作用します。`show_in_compact_form` は `show_in_outline_form` が `true` の場合のみレンダリングに影響し、`show_in_outline_form = false` で生成される表形式レイアウトでは、`show_subtotal_at_top` の値にかかわらず、各グループの下に小計行が表示されます。
{{% /alert %}}

これらのプロパティは、内側のフィールドを含む項目を持つ外側の行フィールドに適用します。プロパティを変更した後、`pivot_table.calculate_data()` を呼び出すと、レンダリングされる PivotTable の範囲に新しいレイアウトが反映されます。プロパティ値は PivotTable 定義に格納され、ワークブックを保存して再読み込みしても保持されます。
Aspose.Cells は、PivotTable 全体に適用できる次の引数なしのショートカットも提供します。
- `pivot_table.show_in_compact_form()` は、すべての行フィールドの `show_in_outline_form` と `show_in_compact_form` を `true` に設定します。
- `pivot_table.show_in_outline_form()` は、すべての行フィールドで `show_in_outline_form` を `true`、`show_in_compact_form` を `false` に設定します。
- `pivot_table.show_in_tabular_form()` は、すべての行フィールドで両方のプロパティを `false` に設定します。
`show_in_tabular_form()` は `PivotTable` のメソッドです。単一のフィールドについては、そのフィールドの `show_in_outline_form` プロパティを `false` に設定すると表形式レイアウトになります。

## **考えられる使用シナリオ**
- **水平幅の削減:** 複数のネストされた行フィールドを持つレポートは、各フィールドが列を占めるため、アウトライン形式では幅が広くなります。コンパクト形式では行ラベルを 1 列にまとめ、水平方向の空間を節約できます。
- **表形式の一覧の作成:** 一部の利用者は、各グループについて、外側ラベルと最初の内側の項目を同じ行に配置し、残りの詳細行が続く一覧を望みます。各グループは個別の小計行で終わります。アウトラインレイアウトを無効にすると、この形式になります。
- **会計レポートの作成:** 会計レポートでは、各小計をそのグループの詳細行の後に配置する必要がある場合があります。`show_subtotal_at_top` を `false` にすると、各小計がグループの下端に移動します。

## **ネストされたラベルを別の列に表示**
`PivotField.show_in_compact_form` は、ネストされたフィールドのラベルを外側のフィールドと同じ列に配置するかどうかを制御します。Aspose.Cells で作成した PivotTable は、コンパクト形式で開始します。
1. サンプルワークブックと PivotTable を作成します。
2. `region`、続いて `quarter` を行領域に追加し、`sales` をデータ領域に追加して、`pivot_table.calculate_data()` を呼び出します。
3. 表示されたセルから既定のコンパクトレイアウトを読み取ります。
4. `pivot_table.row_fields[0]` の `show_in_compact_form` を `false` に設定し、再度 `pivot_table.calculate_data()` を呼び出します。
5. アウトラインレイアウトを読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` の値は `Row Labels` です。
- `E4` の値は `Q1` です。
- `F3` の値は `60` です。
- 四半期のラベルは地域ラベルと同じ E 列にあり、値は F 列にあります。
- 表示されたピボット領域は `E2:F12` を占めます。
`show_in_compact_form` を `false` に設定すると、アウトラインレイアウトは有効なまま、ネストされたラベルが独立した列に移動します。変更後のレイアウトは次のとおりです。
- `F2` の値は `quarter` です。
- `F4` の値は `Q1` です。
- `G3` の値は `60` です。
- ネストされたラベルは F 列を占め、値は G 列にあります。
- 表示されたピボット領域は `E2:G12` に広がります。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **アウトラインレイアウトを無効にする**
`PivotField.show_in_outline_form` は、フィールドがアウトラインレイアウトを使用するかどうかを制御します。`false` に設定すると、そのレイアウトが無効になり、表形式の配置が生成されます。
- 最初のネストされた項目は外側ラベルと同じ行を占めます。
- 外側ラベルは、そのグループの後続の詳細行には繰り返されません。
- 各グループは個別の小計行で終わります。
- `show_in_outline_form` が `false` の場合、`show_in_compact_form` は効果がないため、この例では既定値のままにします。
1. 同じサンプルの PivotTable を新規に作成します。
2. `pivot_table.row_fields[0]` の `show_in_outline_form` を `false` に設定し、`pivot_table.calculate_data()` を呼び出します。
3. 表示されたセルから表形式レイアウトを読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式レイアウトは `E2:G12` を占めます。ヘッダーは、`E2` の `Row Labels`、`F2` の `quarter`、および `G2` の `Sum of sales` です。
West グループは 3～5 行目を占めます。
- `E3` の値は `West`、`F3` の値は `Q1`、`G3` の値は `40` です。
- `F4` の値は `Q2`、`G4` の値は `20` です。4 行目には地域ラベルがありません。
- `E5` の値は `West Total`、`G5` の値は `60` です。
East グループは 6～8 行目を占めます。
- `E6` の値は `East`、`F6` の値は `Q1`、`G6` の値は `10` です。
- `F7` の値は `Q2`、`G7` の値は `60` です。
- `E8` の値は `East Total`、`G8` の値は `70` です。
North グループは 9～11 行目を占めます。
- `E9` の値は `North`、`F9` の値は `Q1`、`G9` の値は `30` です。
- `F10` の値は `Q2`、`G10` の値は `50` です。
- `E11` の値は `North Total`、`G11` の値は `80` です。
`E12` の値は `Grand Total`、`G12` の値は `210` です。このレイアウトでは、`show_subtotal_at_top` の値にかかわらず、各グループの下に個別の小計行が表示されます。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **小計を詳細行の下に表示**
`PivotField.show_subtotal_at_top` は、外側の項目の小計の表示位置を制御します。既定のコンパクトレイアウトでは、このプロパティは `true` であり、地域の小計は地域自身の行に、グループの先頭として表示されます。このプロパティが `false` の場合、地域行はラベルを保持しますが、値は持ちません。その後の詳細行に続いて、`West Total` のような個別の行がグループを閉じます。
1. サンプルの PivotTable を新規に作成し、`pivot_table.calculate_data()` を呼び出します。
2. `region_field.show_subtotal_at_top` を出力し、`F3` を読み取って、既定の上部小計レイアウトを示します。
3. `region_field.show_subtotal_at_top` を `false` に設定し、再度 `pivot_table.calculate_data()` を呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込みし、`pivot_table.row_fields[0]` を再び取得して `show_subtotal_at_top` を読み取り、PivotTable 定義に設定が格納されていることを示します。
変更前のピボット領域は `E2:F12` を占めます。
- `E3` の値は `West`、`F3` の値は `60` です。
- `E4` の値は `Q1`、`F4` の値は `40` です。
- `E5` の値は `Q2`、`F5` の値は `20` です。
- `E6` の値は `East` です。
変更後のピボット領域は `E2:F15` を占めます。
- `E3` は `West` のままですが、`F3` は空です。
- `E4` の値は `Q1` で、`F4` には `40` があります。
- `E5` の値は `Q2` で、`F5` には `20` があります。
- `E6` の値は `West Total` で、`F6` には `60` があります。
- East グループは 7～10 行目を占め、10 行目の `East Total` と `70` で終わります。
- North グループは 11～14 行目を占め、14 行目の `North Total` と `80` で終わります。
- `E15` の値は `Grand Total`、`F15` の値は `210` です。
個別の小計行は、すべてのグループの下部にあります。3 つの地域グループそれぞれに個別の小計行が追加されるため、ピボット領域は 3 行高くなります。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/python-net/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/python-net/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/python-net/expand-and-collapse-pivot-field-items/)
- [ピボットテーブルでのピボットフィールドのグループ化](/cells/ja/python-net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の離散グループ化](/cells/ja/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}