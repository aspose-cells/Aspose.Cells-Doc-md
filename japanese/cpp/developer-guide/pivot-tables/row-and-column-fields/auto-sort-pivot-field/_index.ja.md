---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel のピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Aspose.Cells for C++ で自動並べ替えの設定を読み取る方法を確認します。
keywords: Aspose.Cells for C++, ピボットテーブル, 自動並べ替え, PivotField, SortBy, SortOrder, SortSetting, 総合計, C++, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順を維持します。Aspose.Cells は、`PivotField.SortBy` メソッドを通じてピボットフィールドの項目を自動並べ替えできます。これらのメソッドは、Excel ピボットテーブルの **AutoSort** オプションに対応します。
- `PivotField.SortBy(SortOrder::Ascending)` は、項目をキャプションに基づいて並べ替えます。これはラベルによる並べ替えです。
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` は、データフィールドの値に基づいて項目を並べ替えます。`cellName` 引数に `nullptr` を指定すると、総合計に基づいて項目を順位付けします。値列または値行内のセル名を指定すると、選択した列または行の値のみに基づいて項目を順位付けします。
- `PivotField.GetSortSetting()` は、適用されている自動並べ替えの設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`fieldSortedBy` 引数は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスです。したがって、`0` はデータ領域の最初のフィールド、`1` は 2 番目のフィールドを示します。`SortOrder` には、`SortOrder::Ascending`、`SortOrder::Descending`、`SortOrder::Natural` が用意されています。`Natural` は項目をソース順のまま維持します。
並べ替えを適用した後、`PivotTable.CalculateData()` を呼び出します。これにより、描画される `PivotTable` 領域に新しい項目順序が反映されます。フィールド自体の `PivotField.GetPivotItems()` コレクションはソース順を維持します。並べ替えられるのは描画される行と列のみです。そのため、以下の例ではピボット領域の描画されたセルを読み取ります。

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`、`PivotField.IsAscendSort()`、`PivotField.GetAutoSortField()`、`PivotField.GetNonAutoSortDefault()` は非推奨です。2 引数の `SortBy(SortOrder, int)` オーバーロードと、4 引数の `SortBy(SortOrder, int, PivotLineType, String)` オーバーロードも非推奨です。代わりに、1 引数および 3 引数の `SortBy` メソッドを `PivotField.GetSortSetting()` と併用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順に地域を一覧表示するピボットテーブルは、読み取りにくいことがあります。行フィールドをラベルに基づいてアルファベット順に並べ替えると、安定した予測可能な順序になります。
- 売上レポートでは、最も高い成績を収める項目を先頭に表示すると読みやすくなります。行フィールドをデータフィールドの総合計に基づいて降順に並べ替えると、合計値が最大の項目が上位に移動します。
- ピボットテーブルでフィールドを列領域に配置した場合、関心のある順位付けは、単一四半期や単一地域の数値など、特定の行の値だけに基づく場合が多くあります。選択した行または列で並べ替えると、総合計ではなく、その特定の行または列の値に基づいて項目を順位付けします。
- 保存済みワークブックを再度開くワークフローでは、並べ替えを再適用せずに、`PivotField.GetSortSetting()` を使用して既存の自動並べ替え設定を検証できます。

## **ラベルによる並べ替え**
`PivotField.SortBy(SortOrder::Ascending)` は、ピボットフィールドの項目をキャプションに基づいて並べ替えます。行フィールドに適用すると、`PivotTable.CalculateData()` を呼び出した後、行ラベルがアルファベット昇順で表示されます。
サンプルデータには、ソース順がアルファベット順ではない 3 つの地域 `West`、`East`、`North` が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルに基づいて並べ替えます。
1. `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` でサンプルのピボットテーブルを作成し、返された `PivotTable` をそのまま使用します。
2. `region` を行領域に、`sales` をデータ領域に追加します。
3. ピボットテーブルの本体が生成されるように `pivotTable.CalculateData()` を 1 回呼び出します。
4. 行フィールドに対して `regionField.SortBy(SortOrder::Ascending)` を呼び出します。
5. もう一度 `pivotTable.CalculateData()` を呼び出し、描画された行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
描画される行は、ソース順の `West`、`East`、`North` から、以下に示すアルファベット順に変わります。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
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
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
フィールドにすでに値を基準とする自動並べ替え設定が適用されている場合、1 引数の `SortBy(SortOrder)` 呼び出しではその設定の方向だけが変更され、フィールドがラベルによる並べ替えに戻ることはありません。現在のモードを確認するには、`PivotField.GetSortSetting().GetIsSortByLabels()` を使用します。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` は、各項目のキャプションではなく、データフィールドの値に基づいてピボットフィールドの項目を順位付けします。`cellName` が `nullptr` の場合、`fieldSortedBy` で指定されたデータフィールドの総合計に基づいて項目を順位付けします。
サンプルデータでは、地域合計は `West` が `60`、`East` が `70`、`North` が `80` です。したがって、総合計の降順で並べ替えると `North` が上位に移動します。
次の手順で、行フィールドを総合計に基づいて並べ替えます。
1. 同じサンプルのピボットテーブルを作成し、`region` を行領域に、`sales` を唯一のデータフィールドとして配置します。
2. ピボットテーブルの本体が生成されるように `pivotTable.CalculateData()` を 1 回呼び出します。
3. `regionField.SortBy(SortOrder::Descending, 0, nullptr)` を呼び出し、インデックス `0` のデータフィールドの総合計に基づいて地域を順位付けします。
4. もう一度 `pivotTable.CalculateData()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
描画される行は、`West`、`East`、`North` から、以下の順位に変わります。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **選択した行または列による並べ替え**
同じ 3 引数のオーバーロードは、`cellName` が列または行内のセルを指定する場合、その選択した列または行の値に基づいて項目を順位付けします。行フィールドの場合、値列内の任意のセル（本体セル、総合計のセル、列ヘッダーのセルなど）を使用できます。Aspose.Cells がそのセルを対応する列に解決するためです。列フィールドで値行を基準とする場合も同様です。以下の例では、総合計のセルを使用します。値列の外にあるセル（行ラベルセルやピボット領域外のセルなど）を指定すると、`ArgumentOutOfRangeException` がスローされます。
このサンプルでは `quarter` を列領域に配置しています。描画されるピボットテーブルはセル `E2` から始まるため、四半期のヘッダーは行 `3` に配置され、地域の行は行 `4` から `6` を占め、総合計の行は行 `7` になります。列 `G` には `Q2` の値があり、`G7` は `Q2` 列の総合計のセルです。
次の手順で、行フィールドを選択した列に基づいて並べ替えます。
1. `region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置して、サンプルのピボットテーブルを作成します。
2. ピボットテーブルの本体が生成されるように `pivotTable.CalculateData()` を 1 回呼び出します。
3. `regionField.SortBy(SortOrder::Descending, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. もう一度 `pivotTable.CalculateData()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は `East` が `60`、`North` が `50`、`West` が `20` であるため、降順に並べ替えると次の順序になります。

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
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

列フィールドも同様に並べ替えられますが、選択したセルが行を示す点が異なります。列 `H` は総合計の列であり、`West` の行は行 `4` なので、`H4` は `West` 行の総合計のセルです。`West` 行には `Q1` が `40`、`Q2` が `20` の値があるため、この行に基づいて降順に並べ替えると `Q1` が `Q2` より前に配置されます。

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
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **自動並べ替え設定の取得**
`PivotField.GetSortSetting()` は、フィールドに現在適用されている自動並べ替えの設定を `PivotFieldSortSetting` オブジェクトとして返します。各メンバーは、フィールドの並べ替え方法を示します。
- `GetSortType()` は、`SortOrder::Ascending` や `SortOrder::Descending` などの `SortOrder` による並べ替え方向を返します。新しいフィールドでは `SortOrder::Natural` が返され、項目はソース順を維持します。
- `GetIsSortByLabels()` は、項目をキャプションに基づいて並べ替える場合に `true` を返します。
- `GetSortBy()` は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスを返します。フィールドをラベルに基づいて並べ替える場合は `-1` を返します。
- `GetCell()` は、選択した値列または値行を特定するセル名を返します。ラベルによる並べ替えや総合計による並べ替えでは `nullptr` を返します。
- `GetLineTypeSortedBy()` は、項目を総合計に基づいて順位付けする場合 `PivotLineType::GrandTotal` を、選択した行または列に基づいて順位付けする場合 `PivotLineType::Regular` を返します。ラベルによる並べ替えでも `PivotLineType::GrandTotal` が返されるため、各モードを区別するには `GetIsSortByLabels()` を使用します。
- `GetIsSimpleSort()` は、新しいフィールドでは `true` を返し、`SortBy` メソッドを適用した後も `true` のままです。
この設定はピボットテーブルとともに保存され、ワークブックを保存して再読み込みした後にも保持されます。

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/cpp/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件を表示またはフィルター](/cells/ja/cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}