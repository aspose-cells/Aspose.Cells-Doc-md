---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: アウトライン形式、コンパクト形式、表形式、および設定可能なピボットテーブルの小計を利用して、Aspose.Cells for .NET でネストされた PivotTable の行フィールドレイアウトを変更する方法を学びます。
keywords: Aspose.Cells, .NET, ピボットテーブル, ピボットフィールド, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
PivotTable の行領域に 2 つ以上のフィールド（例: 外側の `region` と内側の `quarter`）を配置すると、内側のフィールドの項目が外側のフィールドの項目の下にネストされます。このページで示す既定値と表示結果は、Aspose.Cells for .NET 26.11 で確認しました。
Aspose.Cells は、外側の `PivotField` の 3 つの読み取り/書き込み可能な `bool` プロパティを通じて、このネストを制御します。これらのプロパティは、Excel のフィールド設定ダイアログにある「レイアウトと印刷」タブの次のオプションに対応します。
- `ShowInOutlineForm`: **項目ラベルをアウトライン形式で表示**
- `ShowInCompactForm`: **次のフィールドのラベルを同じ列に表示（コンパクト形式）**
- `ShowSubtotalAtTop`: **小計をグループの上部に表示**
- **`PivotField.ShowInOutlineForm`**
  - 読み取り/書き込み可能な `bool` プロパティです。
  - 新規作成した PivotTable での既定値は `true` です。
  - `false` に設定すると、アウトラインレイアウトが無効になり、表形式レイアウトになります。
  - 表形式レイアウトでは、最初のネストされた項目が外側ラベルと同じ行を占め、以降の詳細行では外側ラベルが繰り返されず、各グループの末尾には `West Total` のような個別の小計行が表示されます。
- **`PivotField.ShowInCompactForm`**
  - 読み取り/書き込み可能な `bool` プロパティです。
  - 新規作成した PivotTable での既定値は `true` です。
  - このプロパティが `true` の場合、ネストされたフィールドのラベルは外側フィールドのラベルと同じ列に表示されます。
  - `false` に設定すると、ネストされたフィールドに独自の列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトラインレイアウトのサブモードです。したがって、`ShowInOutlineForm` が `true` の場合にのみ、`ShowInCompactForm` が表示に影響します。
- **`PivotField.ShowSubtotalAtTop`**
  - 読み取り/書き込み可能な `bool` プロパティです。
  - 新規作成した PivotTable での既定値は `true` です。
  - `true` の場合、外側の項目の小計は、その項目自身の行にグループの先頭として表示されます。
  - `false` に設定すると、小計はグループの詳細行の後の個別の行に表示されます。その行のラベルは、`West Total` のように項目名の後に `Total` を連結した形式になります。

{{% alert color="primary" %}}
3 つのプロパティは連携します。`ShowInOutlineForm` が `true` の場合にのみ `ShowInCompactForm` が表示に影響し、`ShowInOutlineForm = false` によって生成される表形式レイアウトでは、`ShowSubtotalAtTop` の値に関係なく、各グループの下部に小計行が表示されます。
{{% /alert %}}

これらのプロパティは、内側のフィールドを項目に含む外側の行フィールドに適用します。プロパティを変更した後は `PivotTable.CalculateData()` を呼び出し、表示された PivotTable の範囲に新しいレイアウトが反映されるようにします。プロパティ値は PivotTable の定義に保存され、ワークブックを保存して再読み込みしても保持されます。
Aspose.Cells は、PivotTable 全体に対する次のパラメータなしのショートカットも提供します。
- `PivotTable.ShowInCompactForm()` は、すべての行フィールドの `ShowInOutlineForm` と `ShowInCompactForm` を `true` に設定します。
- `PivotTable.ShowInOutlineForm()` は、すべての行フィールドの `ShowInOutlineForm` を `true`、`ShowInCompactForm` を `false` に設定します。
- `PivotTable.ShowInTabularForm()` は、すべての行フィールドの両方のプロパティを `false` に設定します。
`ShowInTabularForm()` は `PivotTable` のメソッドです。単一フィールドの表形式レイアウトは、そのフィールドの `ShowInOutlineForm` プロパティを `false` に設定することで実現できます。

## **考えられる使用シナリオ**
- **水平方向の幅の削減:** 複数のネストされた行フィールドを含むレポートは、アウトライン形式では各フィールドが 1 列を占めるため、横幅が大きくなります。コンパクト形式では行ラベルが 1 列にまとめられ、水平方向のスペースを節約できます。
- **表形式一覧の作成:** 一部の利用者は、各グループで外側ラベルと最初の内側項目が横に並んで始まり、残りの詳細行が続き、最後に個別の小計行が付く一覧を好みます。アウトラインレイアウトを無効にすると、この形式になります。
- **会計様式のレポートの作成:** 会計レポートでは、各小計を各グループの詳細行の後に配置する必要がある場合があります。`ShowSubtotalAtTop` を `false` に設定すると、各小計がグループの末尾に移動します。

## **ネストされたラベルを別の列に表示**
`PivotField.ShowInCompactForm` は、ネストされたフィールドのラベルを外側フィールドと同じ列に配置するかどうかを制御します。Aspose.Cells で作成した PivotTable は、コンパクト形式で開始されます。
1. サンプルワークブックと PivotTable を作成します。
2. `region`、続いて `quarter` を行領域に追加し、`sales` をデータ領域に追加してから `CalculateData()` を呼び出します。
3. 表示されたセルから既定のコンパクトレイアウトを読み取ります。
4. `pivotTable.RowFields[0]` の `ShowInCompactForm` を `false` に設定し、再度 `CalculateData()` を呼び出します。
5. アウトラインレイアウトを読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` の値は `Row Labels` です。
- `E4` の値は `Q1` です。
- `F3` の値は `60` です。
- 四半期ラベルは地域ラベルと E 列を共有し、値は F 列にあります。
- 表示されたピボット領域は `E2:F12` を占めます。
`ShowInCompactForm` を `false` に設定すると、ネストされたラベルは独自の列に移動し、アウトラインレイアウトは有効なままになります。レイアウトは次のようになります。
- `F2` の値は `quarter` です。
- `F4` の値は `Q1` です。
- `G3` の値は `60` です。
- ネストされたラベルは F 列に表示され、値は G 列にあります。
- 表示されたピボット領域は `E2:G12` に広がります。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **アウトラインレイアウトを無効にする**
`PivotField.ShowInOutlineForm` は、フィールドがアウトラインレイアウトを使用するかどうかを制御します。`false` に設定すると、そのレイアウトが無効になり、表形式になります。
- 最初のネストされた項目が、外側ラベルと同じ行を占めます。
- グループ内の詳細行では、外側ラベルは繰り返されません。
- 各グループの末尾に個別の小計行が表示されます。
- `ShowInOutlineForm` が `false` の場合は `ShowInCompactForm` の設定が表示に影響しないため、この例では既定値のままにします。
1. 同じサンプルの PivotTable を新規作成します。
2. `pivotTable.RowFields[0]` の `ShowInOutlineForm` を `false` に設定し、`CalculateData()` を呼び出します。
3. 表示されたセルから表形式レイアウトを読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式レイアウトは `E2:G12` を占めます。ヘッダーは `E2` が `Row Labels`、`F2` が `quarter`、`G2` が `Sum of sales` です。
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
`E12` の値は `Grand Total`、`G12` の値は `210` です。このレイアウトでは、`ShowSubtotalAtTop` の値に関係なく、各グループの下部に個別の小計行が表示されます。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **小計を詳細行の下に表示**
`PivotField.ShowSubtotalAtTop` は、外側の項目の小計の表示位置を制御します。既定のコンパクトレイアウトでは、このプロパティは `true` であり、各地域の小計はその地域名の行にグループの先頭として表示されます。このプロパティが `false` の場合、地域名を表示する行には値が表示されず、その後に詳細行が続きます。`West Total` のような個別の行がグループの末尾に配置されます。
1. サンプルの PivotTable を新規作成し、`CalculateData()` を呼び出します。
2. `regionField.ShowSubtotalAtTop` を出力し、`F3` を読み取って、既定の小計が上部に配置されたレイアウトを確認します。
3. `regionField.ShowSubtotalAtTop` を `false` に設定し、再度 `CalculateData()` を呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込み、`RowFields[0]` を再度取得して `ShowSubtotalAtTop` を読み取ります。これにより、この設定が PivotTable に保存されていることを確認できます。
変更前のピボット領域は `E2:F12` を占めます。
- `E3` の値は `West`、`F3` の値は `60` です。
- `E4` の値は `Q1`、`F4` の値は `40` です。
- `E5` の値は `Q2`、`F5` の値は `20` です。
- `E6` の値は `East` です。
変更後のピボット領域は `E2:F15` を占めます。
- `E3` は `West` のままですが、`F3` は空です。
- `E4` の値は `Q1`、`F4` の値は `40` です。
- `E5` の値は `Q2`、`F5` の値は `20` です。
- `E6` の値は `West Total`、`F6` の値は `60` です。
- East グループは 7～10 行目を占め、10 行目は `East Total`、値は `70` です。
- North グループは 11～14 行目を占め、14 行目は `North Total`、値は `80` です。
- `E15` の値は `Grand Total`、`F15` の値は `210` です。
各グループの下部に個別の小計行が配置されます。3 つの地域グループそれぞれに個別の小計行が追加されるため、ピボット領域は 3 行高くなります。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/net/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/net/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/net/expand-and-collapse-pivot-field-items/)
- [ピボットテーブルでのピボットフィールドのグループ化](/cells/ja/net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}