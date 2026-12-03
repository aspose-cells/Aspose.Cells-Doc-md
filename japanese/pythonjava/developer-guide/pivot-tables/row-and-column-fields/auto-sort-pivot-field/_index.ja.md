---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel のピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Aspose.Cells for Python via Java を使用して自動並べ替えの設定を読み取る方法を学びます。
keywords: Aspose.Cells, Python via Java, ピボットテーブル, 自動並べ替え, PivotField, sortBy, SortOrderType, getSortSetting, 総合計, Python, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順のままです。Aspose.Cells を使用すると、Excel のピボットテーブルの **AutoSort** オプションに対応する `PivotField.sortBy` メソッドで、ピボットフィールドの項目を自動的に並べ替えられます。
- `PivotField.sortBy(SortOrderType)` は、各項目のキャプションに基づいて項目を並べ替えます。これはラベルによる並べ替えです。
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` は、データフィールドの値に基づいて項目を並べ替えます。`cellName` 引数に `None` を指定すると、総合計に基づいて項目を順位付けできます。また、値列または値行内のセル名を指定すると、選択した列または行の値のみに基づいて項目を順位付けできます。
- `PivotField.getSortSetting()` は、適用されている自動並べ替えの設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`fieldSortedBy` 引数は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスです。したがって、`0` はデータ領域の最初のフィールドを、`1` は 2 番目のフィールドを参照します。`SortOrderType` には `ASCENDING`、`DESCENDING`、`NATURAL` が用意されており、`NATURAL` は項目をソース順のまま維持します。
並べ替えを適用した後、`PivotTable.calculateData()` を呼び出すと、レンダリングされたピボットテーブル領域に新しい項目順序が反映されます。フィールド自体の `PivotField.getPivotItems()` コレクションはソース順を維持します。並べ替えられるのはレンダリングされた行と列のみです。そのため、以下の例ではピボット領域のレンダリングされたセルを読み取っています。

{{% alert color="primary" %}}
`PivotField.isAutoSort()`、`PivotField.isAscendSort()`、`PivotField.getAutoSortField()`、`PivotField.getNonAutoSortDefault()` は非推奨です。`sortBy(SortOrderType, int)` の 2 引数オーバーロードと、`sortBy(SortOrderType, int, PivotLineType, String)` の 4 引数オーバーロードも非推奨です。代わりに、1 引数版と 3 引数版の `sortBy` メソッドを `PivotField.getSortSetting()` と併用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順に地域を一覧表示するピボットテーブルは見にくいものです。行フィールドをラベルのアルファベット順に並べ替えると、安定した予測可能な順序になります。
- 営業レポートでは、最高の結果を収める項目を先頭に表示すると読みやすくなります。データフィールドの総合計に基づいて行フィールドを降順に並べ替えると、合計が最大の項目が先頭に来ます。
- ピボットテーブルの列領域にフィールドを配置した場合、順位付けの基準を特定の 1 行の値（例：特定の四半期や特定の地域の数値）に絞ることがよくあります。選択した行または列で並べ替えると、総合計ではなく、その特定の行または列の値によって項目が順位付けされます。
- 保存済みワークブックを再度開くワークフローでは、並べ替えを再適用せずに、`PivotField.getSortSetting()` で既存の自動並べ替え設定を確認できます。

## **ラベルによる並べ替え**
`PivotField.sortBy(SortOrderType)` は、各項目のキャプションに基づいてピボットフィールドの項目を並べ替えます。行フィールドに適用し、`PivotTable.calculateData()` を呼び出すと、行ラベルがアルファベットの昇順で表示されます。
サンプルデータには、アルファベット順ではないソース順で 3 つの地域 `West`、`East`、`North` が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルで並べ替えます。
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` でサンプルの PivotTable を作成し、返された `PivotTable` をそのまま使用します。
2. `region` を行領域、`sales` をデータ領域に追加します。
3. ピボットテーブルのデータ部分が生成されるように `pivotTable.calculateData()` を 1 回呼び出します。
4. 行フィールドに対して `regionField.sortBy(SortOrderType.ASCENDING)` を呼び出します。
5. もう一度 `pivotTable.calculateData()` を呼び出し、レンダリングされた行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
レンダリングされた行の順序は、ソース順の `West`、`East`、`North` から、次のアルファベット順に変わります。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
フィールドに値に基づく自動並べ替え設定がすでに指定されている場合、1 引数版の `sortBy(SortOrderType)` 呼び出しは、その設定の方向だけを変更します。フィールドをラベルによる並べ替えに戻すわけではありません。`PivotField.getSortSetting().isSortByLabels()` を確認して、現在のモードを判断してください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` は、キャプションではなく、データフィールドの値に基づいてピボットフィールドの項目を順位付けします。`cellName` が `None` の場合、項目は `fieldSortedBy` で識別されるデータフィールドの総合計によって順位付けされます。
サンプルデータでは、地域別の合計は `West` が `60`、`East` が `70`、`North` が `80` になります。したがって、総合計の降順で並べ替えると `North` が先頭に来ます。
次の手順で、行フィールドを総合計で並べ替えます。
1. 同じサンプルの PivotTable を作成し、`region` を行領域、`sales` を唯一のデータフィールドとして配置します。
2. ピボットテーブルのデータ部分が生成されるように `pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` を呼び出し、インデックス `0` のデータフィールドの総合計に基づいて地域を順位付けします。
4. もう一度 `pivotTable.calculateData()` を呼び出し、レンダリングされた行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
レンダリングされた行の順序は、`West`、`East`、`North` から、次の順位に変わります。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **選択した行または列による並べ替え**
同じ 3 引数オーバーロードは、`cellName` に特定の列または行内のセルが指定されている場合、その選択した列または行の値に基づいて項目を順位付けします。行フィールドの場合、値列内の任意のセルを使用できます。データ部分のセル、総合計セル、列ヘッダーセルのいずれでも指定できます。これは Aspose.Cells が指定したセルを列として解決するためです。列フィールドで値行を指定する場合も同様です。以下の例では総合計セルを使用します。行ラベルセルやピボット領域外のセルなど、値列の外側にあるセルを指定すると、`IllegalArgumentException` がスローされます。
サンプルのピボットテーブルはセル `E2` から開始します。そのため、四半期のヘッダーは行 `3` に配置され、地域の行は `4` から `6`、総合計行は `7` に配置されます。列 `G` には `Q2` の値が入るため、`G7` は `Q2` 列の総合計セルです。
次の手順で、行フィールドを選択した列で並べ替えます。
1. サンプルの PivotTable を作成し、`region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置します。
2. ピボットテーブルのデータ部分が生成されるように `pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. もう一度 `pivotTable.calculateData()` を呼び出し、レンダリングされた行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` 列の値は、`East` が `60`、`North` が `50`、`West` が `20` なので、降順に並べ替えると次の順序になります。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

列フィールドも同様に並べ替えられます。ただし、選択したセルは行を指定します。総合計列は列 `H`、`West` の行は行 `4` なので、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` が `40`、`Q2` が `20` が含まれるため、この行の値に基づいて降順に並べ替えると、`Q1` が `Q2` より前に配置されます。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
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
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **自動並べ替え設定の取得**
`PivotField.getSortSetting()` は、フィールドに現在適用されている自動並べ替えの設定を `PivotFieldSortSetting` オブジェクトとして返します。そのメンバーが、フィールドの並べ替え方法を示します。
- `getSortType()` は、`ASCENDING` や `DESCENDING` などの `SortOrderType` の方向を返します。新しいフィールドでは `NATURAL` が返され、項目はソース順のまま維持されます。
- `isSortByLabels()` は、項目をキャプションに基づいて並べ替える場合に `True` を返します。
- `getSortBy()` は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスを返します。フィールドがラベルで並べ替えられる場合は `-1` を返します。
- `getCell()` は、選択した値列または値行を指定するセル名を返します。ラベルによる並べ替えや総合計による並べ替えでは `None` を返します。
- `getLineTypeSortedBy()` は、項目が総合計によって順位付けられる場合は `PivotLineType.GRAND_TOTAL`、選択した行または列によって順位付けられる場合は `PivotLineType.REGULAR` を返します。ラベルによる並べ替えでも `PivotLineType.GRAND_TOTAL` になるため、各モードを区別するには `isSortByLabels()` を確認します。
- `isSimpleSort()` は、新しいフィールドでは `True` を返し、`sortBy` メソッドを適用した後も `True` のままです。
この設定はピボットテーブルに格納され、ワークブックを保存して再読み込みしても維持されます。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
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
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/python-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-java/discrete-group-pivot-fields/)
- [ピボットテーブルでトップ 10 の表示またはフィルター](/cells/ja/python-java/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}