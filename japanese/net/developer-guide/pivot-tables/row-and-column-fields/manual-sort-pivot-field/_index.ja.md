---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for .NET を使用して、相対的な移動、絶対位置、項目の入れ替え、親ノード内の移動により、PivotTable フィールド項目を手動で並べ替えます。
keywords: Aspose.Cells, .NET, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ja/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel では、PivotTable フィールドの項目をドラッグして任意の位置に配置できます。このカスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for .NET 26.11 は、手動で項目順序を設定するための最新の API をいくつか提供します。
- `PivotItem.Move(int offset)` は、項目を相対的な位置数だけ上下に移動します。
- `PivotItem.Position` は、項目のゼロベース位置を取得または設定します。
- `PivotItemCollection.SwapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を交換します。
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` は、行または列エリアに複数のフィールドが入れ子になっている場合に、親ノード内で項目を移動します。
フィールド項目はフィールドの `PivotItems` コレクションから取得します。例として、`productField.PivotItems["cherry"]` は `product` フィールドの `cherry` 項目を返します。
手動順序はフィールドが自動的にソートされていない間は保持されます。項目順序を変更すると PivotTable の項目コレクションが更新され、`PivotTable.CalculateData()` を呼び出した後に表示された PivotTable 行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止予定であり、新規コードでは使用しないでください。
- `PivotItem.PositionInSameParentNode` は廃止予定です。親ノード内で項目を移動するには `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` を使用してください。
- `PivotItem.Move(int offset, bool isSameParent)` は廃止予定です。その他の移動には現在の 1 引数版 `PivotItem.Move(int)` を、親ノード内の移動には `PivotTable.MoveItem(...)` を使用してください。
- `PivotItem.Index` は廃止予定です。`PivotItem.Position` を使用してください。
- `PivotItemCollection.ChangeitemsOrder` は廃止予定です。`PivotItemCollection.SwapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度フィールドを **高、中、低** のようなビジネス順序で表示したい場合（アルファベット順でもソース順でもない）。
- レポートが会社独自の固定シーケンス（例：販売エリアや会計年度の月順）に従う必要がある場合。
- 1 つだけ項目が誤った位置にある場合（例：先頭または末尾に配置すべき新しい項目）。フィールド全体をソートするよりもその項目だけを移動した方が効率的です。
- 行エリアに 2 つのフィールドが入れ子になっており、内側フィールドの項目が外側グループの中で別の順序を必要とする場合。

## **相対オフセットで項目を移動する**
`PivotItem.Move(int offset)` は、現在の位置から相対的に項目の位置を変更します。
- 負のオフセットは項目を上に移動します。
- 正のオフセットは項目を下に移動します。
- `0` のオフセットは項目をそのままにします。
- オフセットが最初または最後の位置を超える場合、例外はスローされずに境界で止まります。
以下のサンプルデータを使用します。各例は単独で実行可能な完全なプログラムで、`System`、`Aspose.Cells`、`Aspose.Cells.Pivot` 名前空間を使用し、サンプルデータを再作成し、独自のワークブックと PivotTable を作成します。他の例に依存しません。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
相対オフセットで項目を移動する手順:
1. ワークブックを作成し、セル `A1:C6` に上記サンプルデータを入力します。
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` の結果を `PivotTable` 変数に代入して PivotTable を直接作成します。
3. `AddFieldToArea` を使用して `product` を行エリアに、`amount` をデータエリアに追加し、`PivotTable.CalculateData()` を呼び出します。
4. `pivotTable.RowFields[0]` で `product` フィールドを取得します。
5. `productField.PivotItems["cherry"].Move(-4)` で `cherry` を最上位に移動します。
6. `productField.PivotItems["banana"].Move(2)` で `banana` を下方向に 2 つ移動します。
7. 再度 `PivotTable.CalculateData()` を呼び出し、PivotTable 範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `productField.PivotItems["banana"].Position` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。`banana` のゼロベース位置は `4` です。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **項目の絶対位置を設定する**
`PivotItem.Position` はゼロベースの整数プロパティで、フィールド内のすべての項目のうちの位置を取得または設定します。位置を代入するとその位置に項目が移動し、元の位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われます。最後の有効位置を超える値は最後の位置として扱われます。
`PivotField.Items` は現在の順序で項目のキャプションを一覧表示し、`PivotField.OriginalItems` はソース順を保持しているため、現在の順序と元の順序を比較できます。
絶対位置を設定する手順:
1. ワークブックを作成し、共通サンプルデータを入力して PivotTable を作成します。
2. `AddFieldToArea` を使用して `product` を行エリアに、`amount` をデータエリアに追加し、PivotTable を計算します。
3. `product` フィールドとその `cherry` 項目を取得します。
4. `cherry` の初期位置（`4`）を読み取り、出力します。
5. `cherry.Position = 0` を代入します。
6. `productField.PivotItems["apple"].Position = 4` を代入します。
7. `PivotTable.CalculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. `cherry` の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、`cherry` の最終位置は `0` です。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **2 つの項目を入れ替える**
`PivotItemCollection.SwapItem(int index1, int index2)` は、1 回の呼び出しで 2 つの項目を交換します。`SwapItem` の唯一のオーバーロードです。
両引数はフィールドの現在の順序におけるゼロベース位置です。元のソースデータのインデックスを指すわけではありません。コレクション外のインデックスは `ArgumentOutOfRangeException` をスローします。同じインデックスを 2 回指定すると順序は変更されません。
PivotTable 項目を入れ替える手順:
1. ワークブックを作成し、共通サンプルデータを入力し、`product` を行エリア、`amount` をデータエリアに配置した PivotTable を作成します。
2. PivotTable を計算し、`productField.PivotItems` を `PivotItemCollection` として取得します。
3. 位置 `0` と `4` を入れ替えます。
4. 位置 `1` と `3` を入れ替えます。
5. `PivotTable.CalculateData()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **親ノード内で項目を移動する**
行または列エリアに複数のフィールドが入れ子になっている場合、内側フィールドの各項目は上位に表示されている親項目に属します。`PivotItem.Move` と `PivotItem.Position` は、親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えるため、相対オフセット `1` は別のノードに属する項目をスキップする可能性があります。
`PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` を使用して、親ノード内で項目を並べ替えます。
- `region` はフィールドエリアを示し、`PivotFieldType.Row` または `PivotFieldType.Column` のいずれかです。
- `nodes` は外側項目から対象項目までのキャプションのパスです。
- `fruit`, `cherry` のようなパスは `fruit` ノード内の `cherry` を識別します。
- 1 つのキャプションだけのパスは外側フィールドの項目を対象にします。
- `absolute` が `true` の場合、`offset` はノード内のターゲット位置を示します：`0` が最初、負の値は最後、最後の兄弟を超える値は最後の位置で止まります。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動します。
- 項目は決して親ノードを離れません。
- オフセットまたはターゲット位置が最初または最後の兄弟を超えると、その境界で止まります。
- 指定されたフィールドに一致する項目がパスで特定できない場合、順序は変更されません。
`PivotTable.MoveItem` はこのメソッド唯一のオーバーロードです。
入れ子になった行フィールドノード内で項目を再配置する手順:
1. ワークブックを作成し、`A1:C6` に共通サンプルデータを入力します。
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `AddFieldToArea` を使用して `category` と `product` を順に行エリアに追加し、`amount` をデータエリアに追加します。
4. `PivotTable.CalculateData()` を呼び出します。
5. `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)` で `fruit` ノード内の `cherry` を最初の位置に移動します。
6. `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)` で `vegetable` ノード内の `potato` を 1 つ上に移動します。
7. `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)` で外側の `vegetable` ノード自体を最上位に移動します。
8. `PivotTable.CalculateData()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `new Workbook("outputManualSortInNode.xlsx")` でそのワークブックを再読み込みします。
12. 再読み込みした PivotTable を取得し、`CalculateData()` を呼び出してラベルを再度取得し、手動順序が保存と再読み込みで保持されていることを示すために出力します。
再読み込み前後の表示ラベルシーケンスは `vegetable potato carrot fruit cherry apple banana` です。

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
手動順序はフィールドが自動的にソートされていない間に適用されます。`PivotField.SortBy(SortOrder.Ascending)` または `PivotField.SortBy(SortOrder.Descending)` を呼び出すと手動順序は上書きされ、`PivotField.SortBy(SortOrder.Natural)` を呼び出すと手動順序に戻ります。
列フィールドも行フィールドと同様に `PivotTable.MoveItem` を使用します。例: `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` は `Q2` を直前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/net/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/net/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}