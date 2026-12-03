---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel ピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Aspose.Cells for Python via .NET を使用して自動並べ替え設定を読み取る方法を学びます。
keywords: Aspose.Cells, Python via .NET, ピボットテーブル, 自動並べ替え, PivotField, sort_by, SortOrder, sort_setting, 総合計, Python, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順に維持されます。`PivotField.sort_by` メソッドは Excel PivotTable の **AutoSort** オプションに対応しており、Aspose.Cells を通じてピボットフィールドの項目を自動的に並べ替えできます。
- `PivotField.sort_by(SortOrder)` は、キャプションに基づいて項目を並べ替えます。これはラベルによる並べ替えです。
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` は、データフィールドの値に基づいて項目を並べ替えます。`cell_name` 引数に `None` を指定すると、項目を総合計で順位付けします。値列または値行にあるセル名を指定すると、選択した列または行の値のみに基づいて項目を順位付けします。
- `PivotField.sort_setting` は、適用された自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`field_sorted_by` 引数は、項目の順位付けに使用するデータフィールドのゼロベースインデックスです。したがって、`0` はデータ領域の 1 番目のフィールドを、`1` は 2 番目のフィールドを参照します。`SortOrder` は `ASCENDING`、`DESCENDING`、`NATURAL` を提供しており、`NATURAL` は項目をソース順に維持します。
並べ替えを適用した後、`pivot_table.calculate_data()` を呼び出すと、描画される PivotTable の領域に新しい項目順序が反映されます。フィールド自体の `pivot_field.pivot_items` コレクションはソース順を維持します。並べ替えられるのは描画された行と列のみであるため、以下の例ではピボット領域に表示されたセルを読み取ります。

{{% alert color="primary" %}}
`PivotField.is_auto_sort`、`PivotField.is_ascend_sort`、`PivotField.auto_sort_field`、`PivotField.non_auto_sort_default` は非推奨です。2 引数の `sort_by(SortOrder, int)` オーバーロードと 4 引数の `sort_by(SortOrder, int, PivotLineType, str)` オーバーロードも非推奨です。代わりに、1 引数および 3 引数の `sort_by` メソッドを `PivotField.sort_setting` と併せて使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順に地域を一覧表示する PivotTable は読み取りにくいものです。行フィールドをラベルに基づいてアルファベット順に並べ替えると、安定し、予測可能な順序になります。
- 売上レポートでは、売上実績が特に高い項目が先頭にあると読みやすくなります。行フィールドをデータフィールドの総合計で降順に並べ替えると、合計が最大の項目が先頭に移ります。
- PivotTable がフィールドを列領域に配置した場合、順位付けの対象が、1 つの四半期や 1 つの地域などの特定の 1 行だけになることがよくあります。選択した行または列で並べ替えると、総合計ではなく、その特定の行または列の値に基づいて項目が順位付けされます。
- 保存済みのワークブックを再度開くワークフローでは、並べ替えを再適用せずに `PivotField.sort_setting` を通じて既存の自動並べ替え設定を検証できます。

## **ラベルによる並べ替え**
`PivotField.sort_by(SortOrder)` は、ピボットフィールドの項目をキャプションに基づいて並べ替えます。行フィールドに適用すると、`pivot_table.calculate_data()` の呼び出し後に、行ラベルがアルファベット昇順で表示されます。
サンプルデータには、アルファベット順ではないソース順で 3 つの地域（`West`、`East`、`North`）が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルで並べ替えます。
1. サンプル PivotTable を `worksheet.pivot_tables.add("=A1:C7", 1, 4)` で作成し、返された `PivotTable` オブジェクトを直接使用します。
2. `region` を行領域に、`sales` をデータ領域に追加します。
3. ピボットテーブルのデータ部分が存在するように `pivot_table.calculate_data()` を 1 回呼び出します。
4. 行フィールドに対して `region_field.sort_by(SortOrder.ASCENDING)` を呼び出します。
5. もう一度 `pivot_table.calculate_data()` を呼び出し、描画された行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
描画された行は、ソース順の `West`、`East`、`North` から、以下に示すとおりアルファベット順に変わります。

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
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
フィールドに値に基づく自動並べ替え設定がすでに適用されている場合、1 引数の `sort_by(SortOrder)` 呼び出しは、その設定の方向のみを変更します。フィールドをラベルによる並べ替えに戻すものではありません。現在のモードを確認するには、`PivotField.sort_setting.is_sort_by_labels` を参照してください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` は、キャプションではなくデータフィールドの値に基づいてピボットフィールドの項目を順位付けします。`cell_name` が `None` の場合、項目は `field_sorted_by` で識別されるデータフィールドの総合計に基づいて順位付けされます。
サンプルデータでは、地域ごとの合計値は `West` が `60`、`East` が `70`、`North` が `80` となります。したがって、総合計の降順並べ替えでは `North` が先頭に来ます。
次の手順で、行フィールドを総合計で並べ替えます。
1. 同じサンプルデータで PivotTable を作成し、`region` を行領域に、`sales` を唯一のデータフィールドとして配置します。
2. ピボットテーブルのデータ部分が存在するように `pivot_table.calculate_data()` を 1 回呼び出します。
3. `region_field.sort_by(SortOrder.DESCENDING, 0, None)` を呼び出し、インデックス `0` のデータフィールドに基づいて地域を総合計で順位付けします。
4. もう一度 `pivot_table.calculate_data()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
描画された行は `West`、`East`、`North` から、以下の順位に変わります。

```python
import aspose.cells as ac
from aspose.cells import SortOrder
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
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **選択した行または列による並べ替え**
同じ 3 引数のオーバーロードは、`cell_name` がその列または行内のセルを指定する場合、指定した 1 列または 1 行の値に基づいて項目を順位付けします。行フィールドの場合、値列内の任意のセル（データセル、総合計セル、または列ヘッダーセルのいずれか）を使用できます。Aspose.Cells がセルをその列に解決するためです。列フィールドの場合も、値行について同様です。以下の例では総合計セルを使用します。値列に含まれないセル（行ラベルセルやピボット領域外のセルなど）を指定すると、`ArgumentOutOfRangeException` が発生します。
この例では、`quarter` を列領域に配置します。描画されるピボットテーブルはセル `E2` から始まるため、四半期のヘッダーは行 `3` に配置され、地域の行は行 `4` から `6` までを占め、グランドトタルの行は行 `7` になります。列 `G` には `Q2` の値が入り、`G7` が `Q2` 列の総合計セルになります。
次の手順で、行フィールドを選択した列で並べ替えます。
1. サンプルデータで PivotTable を作成し、`region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置します。
2. ピボットテーブルのデータ部分が存在するように `pivot_table.calculate_data()` を 1 回呼び出します。
3. `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. もう一度 `pivot_table.calculate_data()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は `East` が `60`、`North` が `50`、`West` が `20` なので、降順に並べ替えると、次のような順序になります。

```python
import aspose.cells as ac
from aspose.cells import SortOrder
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
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

列フィールドも同様に並べ替えられますが、選択したセルが行を指定する点が異なります。グランドトタルの列は列 `H`、`West` の行は行 `4` なので、`H4` が `West` 行の総合計セルになります。`West` 行には `Q1` が `40`、`Q2` が `20` が入っているため、この行に基づいて降順に並べ替えると `Q1` が `Q2` より前に配置されます。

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
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **自動並べ替え設定の取得**
`PivotField.sort_setting` は、フィールドに現在適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして返します。そのメンバーは、フィールドの並べ替え方法を示します。
- `sort_type` は、`SortOrder.ASCENDING` や `SortOrder.DESCENDING` などの並べ替え方向を返します。新しいフィールドは `SortOrder.NATURAL` を返し、項目をソース順に維持します。
- `is_sort_by_labels` は、項目がキャプションに基づいて並べ替えられる場合に `True` を返します。
- `sort_by` は、項目を順位付けするために使用するデータフィールドのゼロベースインデックスを返します。フィールドがラベルで並べ替えられる場合は `-1` を返します。
- `cell` は、選択した値列または行を指定するセル名を返します。ラベルによる並べ替えや総合計による並べ替えでは `None` を返します。
- `line_type_sorted_by` は、項目が総合計に基づいて順位付けされる場合には `PivotLineType.GRAND_TOTAL` を、選択した行または列の値に基づいて順位付けされる場合には `PivotLineType.REGULAR` を返します。ラベルによる並べ替えでも `PivotLineType.GRAND_TOTAL` が返されるため、`is_sort_by_labels` メンバーが各並べ替えモードを区別します。
- `is_simple_sort` は、新しいフィールドでは `True` を返し、`sort_by` メソッドの適用後も `True` のままです。
列挙型の値を持つメンバーを出力すると、整数値が表示されます。`SortOrder.ASCENDING` は `0`、`SortOrder.DESCENDING` は `1`、`SortOrder.NATURAL` は `2` であり、`PivotLineType.REGULAR` は `0`、`PivotLineType.SUBTOTAL` は `1`、`PivotLineType.GRAND_TOTAL` は `2` です。以下の例で出力される数値は、これらの定数に対応します。
この設定は PivotTable とともに保存され、ワークブックを保存して再度読み込んでも保持されます。

```python
import aspose.cells as ac
from aspose.cells import SortOrder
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
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/python-net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-net/discrete-group-pivot-fields/)
- [ピボットテーブルでのトップ 10 の表示またはフィルター処理](/cells/ja/python-net/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}