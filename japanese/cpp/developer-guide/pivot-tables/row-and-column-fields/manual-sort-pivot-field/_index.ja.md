---
title: ピボットフィールドの手動ソート
linktitle: ピボットフィールドの手動ソート
description: Aspose.Cells for C++ を使用して、相対移動、絶対位置、項目の入れ替え、親ノードの移動により、PivotTable フィールド項目を手動で並べ替えます。
keywords: Aspose.Cells, C++, ピボットテーブル, ピボットフィールド, 手動ソート, ピボット項目, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ja/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
Microsoft Excel は、ユーザーが PivotTable フィールドの項目を任意の位置にドラッグできるようにします。結果として得られるカスタム順序は、ソース順やアルファベット順序のいずれとも異なる場合があります。
Aspose.Cells for C++ 26.11 は、手動で項目の順序を設定するためのいくつかの現在の API を提供します。
- `PivotItem.Move(int32_t offset)` は、項目を相対的な位置数だけ上下に移動します。
- `PivotItem.GetPosition()` と `PivotItem.SetPosition(int32_t)` は、フィールド内の項目のゼロベース位置を読み書きします。
- `PivotItemCollection.SwapItem(int index1, int index2)` は、現在の位置にある 2 つの項目を入れ替えます。
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` は、行または列エリアに複数のフィールドが入れ子になっている場合に、親ノード内で項目を移動します。
フィールドの項目は、そのフィールドの `PivotItems` コレクションを介してアクセスします。たとえば、`productField.GetPivotItems().Get(u"cherry")` は、`product` フィールドの `cherry` 項目を返します。
フィールドが自動的にソートされていない間は、手動の順序が尊重されます。項目の順序を変更すると、PivotTable の項目コレクションが更新されます。`PivotTable.CalculateData()` を呼び出すと、表示された PivotTable の行に新しい順序が表示されます。

{{% alert color="primary" %}}
以下のメンバーは廃止予定であり、新規コードでは使用してはいけません。
- `PivotItem.GetPositionInSameParentNode()` は廃止されています。親ノード内で項目を移動するには `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` を使用してください。
- `PivotItem.Move(int32_t offset, bool isSameParent)` は廃止されています。その他のすべての移動には現在の 1 引数版 `PivotItem.Move(int32_t)` を使用し、親ノード内の移動には `PivotTable.MoveItem(...)` を使用してください。
- `PivotItem.GetIndex()` は廃止されています。`PivotItem.GetPosition()` を使用してください。
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` は廃止されています。`PivotItemCollection.SwapItem` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ステータスや優先度フィールドは、**高、中、低** のような業務上の順序で表示するのが最適で、アルファベット順でもソース順でもありません。
- レポートは、販売エリアや会計年度順の月など、固定された会社独自の順序に従う必要があります。
- 1 つだけ項目の位置がずれている場合（例: 先頭または末尾に入れるべき新しい項目）には、その項目だけを移動する方がフィールド全体をソートするよりも効率的です。
- 行エリアに 2 つのフィールドが入れ子になっており、内部フィールドの項目は外部グループのうちの 1 つ内で別の順序が必要です。

## **相対オフセットで項目を移動する**
`PivotItem.Move(int32_t offset)` は、項目を現在位置からの相対位置で変更します。
- 負のオフセットは項目を上に移動させます。
- 正のオフセットは項目を下に移動させます。
- `0` のオフセットは項目を現在位置のままにします。
- オフセットが最初または最後の位置を超える場合、例外をスローせずにその境界で停止します。
すべての例は以下のサンプルデータを使用します。各例は、`Aspose.Cells.h` をインクルードし、単一の `Aspose::Cells` 名前空間を使用し、サンプルデータを再作成し、独自のワークブックと PivotTable を作成する、独立した完全なプログラムです。他の例に依存しません。
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
相対オフセットで項目を移動する手順:
1. ワークブックを作成し、共通のサンプルデータでセル `A1:C6` を入力します。
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` の結果を `PivotTable` 変数に代入して、直接 PivotTable を作成します。
3. `AddFieldToArea` を使用して `product` を行エリアに、`amount` をデータエリアに追加し、`PivotTable.CalculateData()` を呼び出します。
4. `pivotTable.GetRowFields().Get(0)` で製品フィールドを取得します。
5. `productField.GetPivotItems().Get(u"cherry").Move(-4)` で `cherry` を先頭に移動します。
6. `productField.GetPivotItems().Get(u"banana").Move(2)` で `banana` を下方向に 2 つ位置移動します。
7. 再度 `PivotTable.CalculateData()` を呼び出し、PivotTable の範囲から表示された行ラベルを取得します。
8. 表示されたラベルと `productField.GetPivotItems().Get(u"banana").GetPosition()` を出力します。
9. ワークブックを `outputManualSortByMove.xlsx` として保存します。
表示された項目順序は `cherry apple carrot potato banana` です。`banana` のゼロベース位置は `4` です。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **項目の絶対位置を設定する**
`PivotItem.GetPosition()` と `PivotItem.SetPosition(int32_t)` は、フィールド内のすべての項目の中で項目のゼロベース位置を読み書きします。位置を設定すると、その位置に項目が移動し、古い位置と新しい位置の間にある項目は 1 つずつシフトします。
`0` 未満の値は最初の位置として扱われます。最後の有効位置を超える値は最後の位置として扱われます。
`PivotField.Items` は現在の順序で項目キャプションを一覧表示します。`PivotField.OriginalItems` はソース順を保持し、現在の順序と元の順序を比較できるようにします。
絶対項目位置を設定する手順:
1. ワークブックを作成し、共通のサンプルデータを入力し、PivotTable を作成します。
2. `AddFieldToArea` を使用して `product` を行エリアに、`amount` をデータエリアに追加し、PivotTable を計算します。
3. 製品フィールドとその `cherry` 項目を取得します。
4. `cherry` の初期位置（`4`）を読み取り、出力します。
5. `cherry.SetPosition(0)` で `cherry` を先頭に移動します。
6. `productField.GetPivotItems().Get(u"apple").SetPosition(4)` で `apple` を最後の位置に移動します。
7. `PivotTable.CalculateData()` を呼び出します。
8. 現在の項目順序と元のソース順を出力します。
9. `cherry` の最終位置を出力します。
10. ワークブックを `outputManualSortByPosition.xlsx` として保存します。
現在の項目順序は `cherry banana carrot potato apple` です。元のソース順は `apple banana carrot potato cherry` のままで、`cherry` の最終位置は `0` です。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **2 つの項目を入れ替える**
`PivotItemCollection.SwapItem(int index1, int index2)` は、1 回の呼び出しで 2 つの項目を入れ替えます。`SwapItem` の唯一のオーバーロードです。
両方の引数はフィールドの現在の順序におけるゼロベース位置です。元のソースデータのインデックスを指すものではありません。コレクション外のインデックスは `std::exception` から派生しない Aspose 例外をスローします。同じインデックスを 2 回指定すると順序は変わりません。
PivotTable の項目を入れ替える手順:
1. ワークブックを作成し、共通のサンプルデータを入力し、行エリアに `product`、データエリアに `amount` を配置した PivotTable を作成します。
2. PivotTable を計算し、`productField.GetPivotItems()` を `PivotItemCollection` として取得します。
3. 位置 `0` と `4` を入れ替えます。
4. 位置 `1` と `3` を入れ替えます。
5. `PivotTable.CalculateData()` を呼び出し、表示された行ラベルを取得します。
6. 表示されたラベルを出力します。
7. ワークブックを `outputManualSortBySwap.xlsx` として保存します。
最終的な表示順序は `cherry potato carrot banana apple` です。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **親ノード内で項目を移動する**
行または列エリアに複数のフィールドが入れ子になっている場合、内部フィールドの各項目はその上に表示される親項目に属します。`PivotItem.Move(int32_t)` と `PivotItem.GetPosition()` は、親ノードに関係なく、フィールド内のすべての項目をまたいで位置を数えるため、`1` の相対オフセットは別ノードに属する項目を飛び越えることがあります。
`PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` を使用して、親ノード内で項目の順序を設定します。
- `region` はフィールド領域を識別し、`PivotFieldType::Row` または `PivotFieldType::Column` のいずれかです。
- `nodes` は外側の項目から移動対象の項目までの項目キャプションのパスです。
- `fruit`, `cherry` のようなパスは、`fruit` ノード内の `cherry` を指し示します。
- 1 つのキャプションだけのパスは、外側フィールドの項目を指定します。
- `absolute` が `true` の場合、`offset` はノード内の目標位置を示します：`0` が最初の位置、負の値は最後の位置、最後の兄弟ノードを超える値は最後の位置で止まります。
- `absolute` が `false` の場合、`offset` は相対的な位置数です。負の値は項目を上に移動させます。
- 項目は決して親ノードを離れません。
- オフセットまたは目標位置が最初または最後の兄弟ノードを超える場合、その境界で止まります。
- パスが指定されたフィールドの項目を識別できない場合、順序は変更されません。
`PivotTable.MoveItem` はこのメソッドの唯一のオーバーロードです。
親ノード内で入れ子の行フィールド項目を並べ替える手順:
1. ワークブックを作成し、`A1:C6` に共通のサンプルデータを入力します。
2. `worksheet.PivotTables.Add("=A1:C6", 1, 4)` で PivotTable を作成します。
3. `AddFieldToArea` を使用して、`category` と続いて `product` を行エリアに追加し、`amount` をデータエリアに追加します。
4. `PivotTable.CalculateData()` を呼び出します。
5. `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` を使用して、`fruit` ノード内で `cherry` を最初の位置に移動します。
6. `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)` を使用して、`vegetable` ノード内で `potato` を 1 つ上に移動します。
7. `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)` を使用して、`vegetable` の外側ノード自体を先頭に移動します。
8. `PivotTable.CalculateData()` を呼び出し、表示された行ラベルを取得します。
9. 表示されたラベルを出力します。
10. ワークブックを `outputManualSortInNode.xlsx` として保存します。
11. `Workbook workbook("outputManualSortInNode.xlsx")` でそのワークブックを再読み込みします。
12. 再読込んだ PivotTable を取得し、`CalculateData()` を呼び出し、ラベルを再度取得して出力し、手動順序が保存と再読み込みで保持されることを示します。
表示されたラベルシーケンスは再読み込み前後とも `vegetable potato carrot fruit cherry apple banana` です。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
フィールドが自動的にソートされていない間は、手動順序が適用されます。`PivotField.SortBy(SortOrder::Ascending)` または `PivotField.SortBy(SortOrder::Descending)` を呼び出すと、手動順序が上書きされます。`PivotField.SortBy(SortOrder::Natural)` を呼び出すと、手動順序に戻ります。
列フィールドも行フィールドと同様に `PivotTable.MoveItem` 呼び出しを使用します。たとえば、`PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` は `Q2` を直前の項目の前に移動します。
{{% /alert %}}

## **関連記事**
- [ピボットフィールドの自動並べ替え](/cells/ja/cpp/auto-sort-pivot-field/)
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/cpp/discrete-group-pivot-fields/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}