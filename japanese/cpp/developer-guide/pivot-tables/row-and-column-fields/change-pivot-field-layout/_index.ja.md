---
title: ピボットフィールドのレイアウトを変更
linktitle: レイアウトを変更
description: Aspose.Cells for C++ で、アウトライン形式、コンパクト形式、表形式、構成可能なピボットテーブルの小計を使用して、ネストされたピボットテーブルの行フィールドレイアウトを変更する方法を学びます。
keywords: Aspose.Cells, C++, ピボットテーブル, ピボットフィールド, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, アウトライン形式, コンパクト形式, 表形式, 小計
type: docs
weight: 130
url: /ja/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
ピボットテーブルの行領域に 2 つ以上のフィールドを追加すると（例: `region` の下に `quarter` を配置）、内側のフィールドの項目は、外側のフィールドの項目の下にネストされます。このページで示している既定値と描画結果は、Aspose.Cells for C++ 26.11 で確認しています。
Aspose.Cells は、外側の `PivotField` に用意された 3 つの読み取り可能で書き込み可能な `bool` 設定によって、このネストを制御します。これらの設定は、Excel の「フィールドの設定」ダイアログの「レイアウトと印刷」タブにある次のオプションに対応します。
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **アウトライン形式で項目ラベルを表示**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **次のフィールドのラベルを同じ列に表示（コンパクト形式）**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **グループの上部に小計を表示**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - ゲッターは現在の `bool` 値を返します。
  - 新規に作成したピボットテーブルでの既定値は `true` です。
  - `SetShowInOutlineForm(false)` を呼び出すと、アウトライン形式が無効になり、表形式になります。
  - 表形式では、最初のネスト項目と外側ラベルが同じ行に表示され、以降の詳細行では外側ラベルが繰り返されず、各グループの末尾には `West Total` などの独立した小計行が表示されます。
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - ゲッターは現在の `bool` 値を返します。
  - 新規に作成したピボットテーブルでの既定値は `true` です。
  - `GetShowInCompactForm()` が `true` を返す間、ネストされたフィールドのラベルは外側のフィールドのラベルと同じ列に表示されます。
  - `SetShowInCompactForm(false)` を呼び出すと、ネストされたフィールドに専用の列が割り当てられ、コンパクト形式ではないアウトライン形式になります。
  - コンパクト形式はアウトライン形式のサブモードです。したがって、`GetShowInOutlineForm()` が `true` を返す場合にのみ、`GetShowInCompactForm()` が描画に影響します。
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - ゲッターは現在の `bool` 値を返します。
  - 新規に作成したピボットテーブルでの既定値は `true` です。
  - `GetShowSubtotalAtTop()` が `true` を返す場合、外側の項目の小計は、その項目自体の行にグループの先頭として表示されます。
  - `SetShowSubtotalAtTop(false)` を呼び出すと、小計はグループの詳細行の後の独立した行に配置されます。その行のラベルは、`West Total` のように項目名と `Total` を組み合わせたものになります。

{{% alert color="primary" %}}
これらの設定は相互に影響します。`GetShowInCompactForm()` は `GetShowInOutlineForm()` が `true` を返す場合にのみ描画に影響します。また、`SetShowInOutlineForm(false)` で生成される表形式では、`GetShowSubtotalAtTop()` の戻り値にかかわらず、各グループの下に小計行が表示されます。
{{% /alert %}}

これらの設定は、項目の下にネストされたフィールドを持つ外側の行フィールドに適用します。設定を変更した後には `PivotTable.CalculateData()` を呼び出し、描画されるピボットテーブルの範囲に新しいレイアウトが反映されるようにします。設定値はピボットテーブルの定義に保存され、ワークブックを保存して再読み込みしても保持されます。
Aspose.Cells は、ピボットテーブル全体に対する次の引数なしのショートカットも提供します。
- `PivotTable.ShowInCompactForm()` は、すべての行フィールドで `SetShowInOutlineForm(true)` と `SetShowInCompactForm(true)` を呼び出します。
- `PivotTable.ShowInOutlineForm()` は、すべての行フィールドで `SetShowInOutlineForm(true)` と `SetShowInCompactForm(false)` を呼び出します。
- `PivotTable.ShowInTabularForm()` は、すべての行フィールドで `SetShowInOutlineForm(false)` と `SetShowInCompactForm(false)` を呼び出します。
`ShowInTabularForm()` は `PivotTable` のメソッドです。単一のフィールドに表形式を適用するには、そのフィールドで `SetShowInOutlineForm(false)` を呼び出します。

## **使用例**
- **水平方向の幅を削減する:** 複数のネストされた行フィールドを持つレポートは、各フィールドが列を使用するため、アウトライン形式では幅広くなります。コンパクト形式では行ラベルを 1 列にまとめ、水平方向の空間を節約できます。
- **表形式の一覧を作成する:** 各グループの先頭行に外側ラベルと最初の内側項目を並べ、続く詳細行の後に独立した小計行を配置する一覧です。アウトライン形式を無効にすると、この形式になります。
- **会計レポートを作成する:** 会計レポートでは、各小計をグループの詳細行の後に置く必要がある場合があります。`SetShowSubtotalAtTop(false)` を呼び出すと、各小計がグループの下部に移動します。

## **ネストされたラベルを別の列に表示する**
`PivotField.GetShowInCompactForm()` は、ネストされたフィールドのラベルを外側のフィールドと同じ列に配置するかどうかを制御します。Aspose.Cells で作成したピボットテーブルはコンパクト形式で開始します。
1. サンプルワークブックとピボットテーブルを作成します。
2. `region` と `quarter` の順に行領域に追加し、`sales` をデータ領域に追加して、`CalculateData()` を呼び出します。
3. 描画されたセルから既定のコンパクトレイアウトを読み取ります。
4. `pivotTable.GetRowFields().Get(0)` で `SetShowInCompactForm(false)` を呼び出し、その後 `CalculateData()` をもう一度呼び出します。
5. アウトライン形式を読み取り、ワークブックを `outputPivotFieldOutlineForm.xlsx` として保存します。
変更前のレイアウトは次のとおりです。
- `E2` には `Row Labels` が表示されます。
- `E4` には `Q1` が表示されます。
- `F3` には `60` が表示されます。
- 四半期のラベルは列 E に地域ラベルと表示され、値は列 F に表示されます。
- 描画されたピボットテーブル領域は `E2:F12` を占めます。
`SetShowInCompactForm(false)` を呼び出した後、ネストされたラベルは専用列に移動し、アウトライン形式は有効なままになります。変更後のレイアウトは次のとおりです。
- `F2` には `quarter` が表示されます。
- `F4` には `Q1` が表示されます。
- `G3` には `60` が表示されます。
- ネストされたラベルは列 F を占め、値は列 G を占めます。
- 描画されたピボットテーブル領域は `E2:G12` に拡大されます。

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **アウトライン形式を無効にする**
`PivotField.GetShowInOutlineForm()` は、フィールドがアウトライン形式を使用するかどうかを制御します。`SetShowInOutlineForm(false)` を呼び出すと、このレイアウトが無効になり、表形式に配置されます。
- 最初のネスト項目と外側ラベルが同じ行に表示されます。
- 外側ラベルは、グループ内の後続の詳細行では繰り返されません。
- 各グループの末尾には独立した小計行が表示されます。
- `GetShowInOutlineForm()` が `false` を返す間、`GetShowInCompactForm()` は効果がありません。したがって、この例では既定値のままにします。
1. 同じサンプルのピボットテーブルを新規に作成します。
2. `pivotTable.GetRowFields().Get(0)` で `SetShowInOutlineForm(false)` を呼び出し、`CalculateData()` を呼び出します。
3. 描画されたセルから表形式を読み取ります。
4. ワークブックを `outputPivotFieldTabularLayout.xlsx` として保存します。
表形式は `E2:G12` を占めます。ヘッダーは `E2` の `Row Labels`、`F2` の `quarter`、`G2` の `Sum of sales` です。
West グループは 3～5 行目を占めます。
- `E3` は `West`、`F3` は `Q1`、`G3` は `40` です。
- `F4` は `Q2`、`G4` は `20` です。4 行目には地域ラベルがありません。
- `E5` は `West Total`、`G5` は `60` です。
East グループは 6～8 行目を占めます。
- `E6` は `East`、`F6` は `Q1`、`G6` は `10` です。
- `F7` は `Q2`、`G7` は `60` です。
- `E8` は `East Total`、`G8` は `70` です。
North グループは 9～11 行目を占めます。
- `E9` は `North`、`F9` は `Q1`、`G9` は `30` です。
- `F10` は `Q2`、`G10` は `50` です。
- `E11` は `North Total`、`G11` は `80` です。
`E12` は `Grand Total`、`G12` は `210` です。このレイアウトでは、`GetShowSubtotalAtTop()` の戻り値にかかわらず、各グループの下に独立した小計行が表示されます。

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **小計を詳細行の下に表示する**
`PivotField.GetShowSubtotalAtTop()` は、外側の項目の小計を配置する位置を制御します。既定のコンパクトレイアウトでは `GetShowSubtotalAtTop()` が `true` を返すため、地域の小計は、その地域自体の行にグループの先頭として表示されます。`SetShowSubtotalAtTop(false)` を呼び出すと、地域の行にはラベルが残りますが値は表示されません。その後ろに詳細行が続き、`West Total` などの独立した行がグループを閉じます。
1. サンプルのピボットテーブルを新規に作成し、`CalculateData()` を呼び出します。
2. 既定で小計が上部に配置されるレイアウトを示すため、`regionField.GetShowSubtotalAtTop()` を出力し、`F3` の値を確認します。
3. `regionField.SetShowSubtotalAtTop(false)` を呼び出し、`CalculateData()` をもう一度呼び出します。
4. 新しいレイアウトを読み取り、ワークブックを `outputPivotFieldSubtotalsAtBottom.xlsx` として保存します。
5. 保存したワークブックを再読み込み、`pivotTable.GetRowFields().Get(0)` を再度取得して `GetShowSubtotalAtTop()` を呼び出し、設定がピボットテーブルの定義に保存されていることを示します。
変更前のピボットテーブル領域は `E2:F12` を占めます。
- `E3` は `West`、`F3` は `60` です。
- `E4` は `Q1`、`F4` は `40` です。
- `E5` は `Q2`、`F5` は `20` です。
- `E6` は `East` です。
変更後のピボットテーブル領域は `E2:F15` を占めます。
- `E3` は `West` のままですが、`F3` は空です。
- `E4` は `Q1` で、`F4` は `40` です。
- `E5` は `Q2` で、`F5` は `20` です。
- `E6` は `West Total` で、`F6` は `60` です。
- East グループは 7～10 行目を占め、10 行目の `East Total` と `70` で終了します。
- North グループは 11～14 行目を占め、14 行目の `North Total` と `80` で終了します。
- `E15` は `Grand Total`、`F15` は `210` です。
独立した小計行は、すべてのグループの下部に配置されます。3 つの地域グループそれぞれに独立した小計行が追加されるため、ピボットテーブル領域は 3 行高くなります。

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/cpp/auto-sort-pivot-field/)
- [ピボットフィールドの手動並べ替え](/cells/ja/cpp/manual-sort-pivot-field/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/cpp/expand-and-collapse-pivot-field-items/)
- [ピボットテーブル内でピボットフィールドをグループ化](/cells/ja/cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の離散グループ化](/cells/ja/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}