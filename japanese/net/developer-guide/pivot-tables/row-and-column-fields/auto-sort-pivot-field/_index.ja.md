---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel のピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Aspose.Cells for .NET を使用して自動並べ替えの設定を読み取る方法 알아보세요。
keywords: Aspose.Cells, .NET, ピボットテーブル, 自動並べ替え, PivotField, SortBy, SortOrder, SortSetting, 総合計, C#, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順を維持します。Aspose.Cells は、`PivotField.SortBy` メソッドによってピボットフィールドの項目を自動並べ替えできます。これらのメソッドは Excel PivotTable の **AutoSort** オプションに対応しています。
- `PivotField.SortBy(SortOrder)` は、各項目のキャプションに基づいて項目を並べ替えます。これはラベル並べ替えです。
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` は、データフィールドの値に基づいて項目を並べ替えます。`cellName` 引数に `null` を指定すると、項目を総合計に基づいて順位付けできます。また、値列または値行内のセル名を指定すると、選択した列または行だけに基づいて項目を順位付けできます。
- `PivotField.SortSetting` は、適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`fieldSortedBy` 引数は、値を順位付けに使用するデータフィールドのゼロベースインデックスです。したがって、`0` はデータ領域の最初のフィールド、`1` は 2 番目のフィールドを参照します。`SortOrder` には `Ascending`、`Descending`、`Natural` があり、`Natural` は項目をソース順のまま維持します。
並べ替えを適用した後、`PivotTable.CalculateData()` を呼び出すと、表示された PivotTable 領域に新しい項目順序が反映されます。フィールド自体の `PivotItems` コレクションはソース順を維持します。再配置されるのは表示された行と列だけなので、以下の例ではピボット領域のセルを読み取っています。

{{% alert color="primary" %}}
`PivotField.IsAutoSort`、`PivotField.IsAscendSort`、`PivotField.AutoSortField`、`PivotField.NonAutoSortDefault` は非推奨です。引数が 2 つの `SortBy(SortOrder, int)` オーバーロードと、引数が 4 つの `SortBy(SortOrder, int, PivotLineType, string)` オーバーロードも非推奨です。代わりに、引数が 1 つの `SortBy` メソッド、引数が 3 つの `SortBy` メソッド、および `PivotField.SortSetting` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順に地域を一覧表示する PivotTable は読み取りにくくなります。行フィールドをラベルのアルファベット順で並べ替えると、安定した予測可能な順序になります。
- 売上レポートでは、成績が最良の項目を先頭で表示すると読みやすくなります。行フィールドをデータフィールドの総合計に基づいて降順で並べ替えると、合計が最大の項目が上位に移動します。
- PivotTable でフィールドを列領域に配置した場合、関心のある順位付けが特定の 1 行だけを対象とする場合が多くあります。たとえば、単一の四半期や地域ごとの数値がその例です。選択した行または列に基づいて並べ替えると、総合計ではなく、その特定の行または列の値に基づいて項目を順位付けできます。
- 保存済みのワークブックを再度開くワークフローでは、`PivotField.SortSetting` を使用することで、既存の自動並べ替え設定を検証できます。並べ替えを再適用する必要はありません。

## **ラベルによる並べ替え**
`PivotField.SortBy(SortOrder)` は、ピボットフィールドの各項目をキャプションに基づいて並べ替えます。行フィールドに適用すると、`PivotTable.CalculateData()` の呼び出し後、行ラベルがアルファベット昇順で表示されます。
サンプルデータには、アルファベット順ではないソース順で 3 つの地域 `West`、`East`、`North` が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルで並べ替えます。
1. `worksheet.PivotTables.Add("=A1:C7", 1, 4)` でサンプルの PivotTable を作成し、返された `PivotTable` を直接使用します。
2. `region` を行領域、`sales` をデータ領域に追加します。
3. ピボットの本体領域を作成するため、`pivotTable.CalculateData()` を 1 回呼び出します。
4. 行フィールドに対して `regionField.SortBy(SortOrder.Ascending)` を呼び出します。
5. もう一度 `pivotTable.CalculateData()` を呼び出し、表示された行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
表示された行は、ソース順の `West`、`East`、`North` から、以下に示すアルファベット順に変更されます。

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
フィールドにすでに値に基づく自動並べ替え設定が適用されている場合、引数が 1 つの `SortBy(SortOrder)` の呼び出しでは、その設定の方向だけが変わります。フィールドがラベル並べ替えに戻すわけではありません。現在の並べ替え方式を確認するには、`PivotField.SortSetting.IsSortByLabels` をチェックしてください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` は、ピボットフィールドの項目をキャプションではなく、データフィールドの値に基づいて順位付けします。`cellName` が `null` の場合、`fieldSortedBy` で指定されたデータフィールドの総合計に基づいて項目を順位付けします。
サンプルデータの地域合計は、`West` が `60`、`East` が `70`、`North` が `80` です。そのため、総合計による降順の並べ替えでは `North` が上位に移動します。
次の手順で、行フィールドを総合計で並べ替えます。
1. `region` を行領域、`sales` を唯一のデータフィールドとして、同じサンプルの PivotTable を作成します。
2. ピボットの本体領域を作成するため、`pivotTable.CalculateData()` を 1 回呼び出します。
3. インデックス `0` のデータフィールドに基づいて地域を総合計で順位付けするよう、`regionField.SortBy(SortOrder.Descending, 0, null)` を呼び出します。
4. もう一度 `pivotTable.CalculateData()` を呼び出し、表示された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
表示された行は、`West`、`East`、`North` から、以下の順位に変更されます。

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **選択した行または列による並べ替え**
同じ 3 引数のオーバーロードでは、`cellName` に選択した列または行内のセルを指定することで、その 1 列または 1 行の値に基づいて項目を順位付けできます。行フィールドの場合、値列内の任意のセルが有効です。本体セル、総合計セル、列ヘッダーセルのいずれでも、Aspose.Cells はそのセルから列を特定するためです。列フィールドに対する値行についても同様です。例では総合計セルを使用しています。行ラベルセルやピボット領域の外にあるセルなど、値列以外のセルを指定すると、`ArgumentOutOfRangeException` がスローされます。
サンプルでは `quarter` を列領域に配置します。表示されたピボットはセル `E2` から始まるため、四半期ヘッダーは行 `3` に配置され、地域行は行 `4` から `6` を占め、総合計行は行 `7` になります。列 `G` には `Q2` の値が格納されるため、`G7` は `Q2` 列の総合計セルです。
次の手順で、行フィールドを選択した列で並べ替えます。
1. `region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置して、サンプルの PivotTable を作成します。
2. ピボットの本体領域を作成するため、`pivotTable.CalculateData()` を 1 回呼び出します。
3. `Q2` 列の値に基づいて地域を順位付けするよう、`regionField.SortBy(SortOrder.Descending, 0, "G7")` を呼び出します。
4. もう一度 `pivotTable.CalculateData()` を呼び出し、表示された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は `East` が `60`、`North` が `50`、`West` が `20` なので、降順の並べ替えにより次の順序になります。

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
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

列フィールドも同様に並べ替えられますが、選択するセルが行を指定します。総合計列は列 `H`、`West` 行は行 `4` なので、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` が `40`、`Q2` が `20` の値があるため、この行の値に基づく降順の並べ替えでは `Q1` が `Q2` より前に配置されます。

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
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **自動並べ替え設定の取得**
`PivotField.SortSetting` は、フィールドに現在適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして返します。そのメンバーがフィールドの並べ替え方法を報告します。
- `SortType` は、`Ascending` や `Descending` などの `SortOrder` の方向を返します。新しいフィールドでは `Natural` が返され、項目はソース順を維持します。
- `IsSortByLabels` は、項目がキャプションに基づいて並べ替えられる場合に `true` を返します。
- `SortBy` は、値を順位付けに使用するデータフィールドのゼロベースインデックスを返します。フィールドがラベルに基づいて並べ替えられる場合は `-1` を返します。
- `Cell` は、選択した値列または行を識別するセル名を返します。ラベル並べ替えおよび総合計並べ替えの場合は `null` を返します。
- `LineTypeSortedBy` は、項目が総合計に基づいて順位付けされる場合は `GrandTotal`、選択した行または列に基づいて順位付けされる場合は `Regular` を返します。ラベル並べ替えでも `GrandTotal` が返されるため、各方式を区別するには `IsSortByLabels` を使用します。
- `IsSimpleSort` は、新しいフィールドでは `true` を返し、`SortBy` メソッドの適用後も `true` のままです。
この設定は PivotTable に保存され、ワークブックを保存して再読み込みしても維持されます。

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/net/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件を表示またはフィルター](/cells/ja/net/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}