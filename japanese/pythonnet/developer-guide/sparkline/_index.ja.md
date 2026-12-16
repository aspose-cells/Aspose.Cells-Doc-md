---
title: Aspose.Cells for Python via .NET のスパークライン
linktitle: スパークライン
description: Aspose.Cells は、スプレッドシートファイルを扱うための Python ライブラリで、ワークシートセル内に配置されるミニチュアグラフであるスパークラインの作成をサポートしています。本記事では、Aspose.Cells ライブラリを使用して、折れ線、縦棒、勝敗のスパークラインを追加およびカスタマイズする方法を説明します。
keywords: Aspose.Cells, Python ライブラリ, スプレッドシート, スパークライン, 折れ線スパークライン, 縦棒スパークライン, 勝敗スパークライン, SparklineGroup, SparklineType
type: docs
weight: 195
url: /ja/python-net/creating-sparklines/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

{{% alert color="primary" %}}
Aspose.Cells は、ワークシートセル内のスパークライン作成をサポートしています。スパークラインは単一セルに収まるミニチュアグラフであり、データ傾向を素早く視覚的に表現します。Aspose.Cells は折れ線、縦棒、勝敗のスパークラインをサポートしており、それぞれ色、線の太さ、高値/安値のポイント、マーカーについてカスタマイズできます。
{{% /alert %}}

## **はじめに**
スパークラインはセル内に収まる小さなグラフで、データの行や列の隣に完全なグラフのスペースを取らずに素早く傾向を表示したい場合に便利です。Excel は **折れ線**、**縦棒**、**勝敗** の 3 種類のスパークラインをサポートしています。Aspose.Cells も、`aspose.cells.charts` 名前空間にある `SparklineGroup` および `SparklineGroupCollection` API を通じてこの機能を提供します。
Aspose.Cells では、追加するすべてのスパークラインが `worksheet.sparkline_groups.add(...)` を通じて作成され、新しく追加されたグループのインデックスを返します。グループ自体は `worksheet.sparkline_groups[index]` で取得します。そのオブジェクトを使用して、スパークラインの種類、データ範囲、配置先セル、および線の色、線の太さ、マーカー、高値/安値のインジケーターなどの視覚的プロパティを設定できます。
本記事では、Aspose.Cells でサポートされている 3 種類のスパークライン (**折れ線**、**縦棒**、**勝敗**) それぞれを順に解説し、追加方法、色のカスタマイズ方法、結果として得られるワークブックの保存方法を紹介します。

## **折れ線スパークライン**
折れ線スパークラインは、系列のデータポイントを結ぶ連続した線を描画するため、時系列の傾向を示すのに最も自然な選択肢です。Aspose.Cells では、`sparkline_groups.add` メソッドに `SparklineType.LINE` を渡すことで折れ線スパークラインを作成します。
1. 新しい `Workbook` を作成し、最初のワークシートにアクセスします。
2. 視覚化したい値を含むソースデータの行 (たとえば 1 行目の A 列から E 列) を入力します。
3. スパークラインが描画される配置先セルを記述する `CellArea` を作成します。
4. `worksheet.sparkline_groups.add(SparklineType.LINE, "A1:E1", False, dest)` を呼び出します。3 番目の引数 `False` は、データ範囲が横方向 (行) であり、縦方向 (列) ではないことを Aspose.Cells に伝えます。
5. 必要に応じて返された `SparklineGroup` をカスタマイズします。折れ線スパークラインの場合は、`group.series_color`（`workbook.create_cells_color()` で作成した `CellsColor` を指定します）で線の色を設定し、`group.line_weight` で線の太さを調整し、高値/安値ポイントのマーカーを切り替えられます。
6. ワークブックを保存します。
次の例では、ワークブックを作成し、セル A1 から E1 に値 5、-3、8、-2、6 を書き込み、これらの値をトレースする折れ線スパークラインをセル F1 に追加します。また、線の色を赤にカスタマイズし、高値と安値のポイントに対するマーカーを有効化します。

```python
import aspose.cells as ac
from aspose.cells.charts import SparklineType
from aspose.pydrawing import Color
# Step 1: Create a Workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
# Step 2: Write sample values 5, -3, 8, -2, 6 into cells A1:E1
cells.get("A1").put_value(5)
cells.get("B1").put_value(-3)
cells.get("C1").put_value(8)
cells.get("D1").put_value(-2)
cells.get("E1").put_value(6)
# Step 3: Build a CellArea pointing to destination cell F1
dest = ac.CellArea()
dest.start_column = 5   # column F (0-indexed)
dest.end_column = 5
dest.start_row = 0      # row 1 (0-indexed)
dest.end_row = 0
# Step 4: Add a Line sparkline from A1:E1 into F1
# sparkline_groups.add returns the index of the newly added group
index = worksheet.sparkline_groups.add(SparklineType.LINE, "A1:E1", False, dest)
group = worksheet.sparkline_groups[index]
# Step 5: Create a red CellsColor and assign it to the sparkline line color
red = workbook.create_cells_color()
red.color = Color.red
group.series_color = red
# Step 6: Enable high-point and low-point markers
group.show_high_point = True
group.show_low_point = True
# Step 7: Save the workbook
workbook.save("output_line.xlsx")
```

## **縦棒スパークライン**
縦棒スパークラインは、各データポイントを縦棒としてレンダリングします。このため、大きさが意味を持つデータ (たとえば月次の売上高やカウント) に適しています。Aspose.Cells では、`sparkline_groups.add` メソッドに `SparklineType.COLUMN` を渡すことで縦棒スパークラインを作成します。
手順は折れ線スパークラインの例と同様です。
1. 新しい `Workbook` を作成し、最初のワークシートにアクセスします。
2. 視覚化したい値を含むソースデータの行 (たとえば 1 行目の A 列から E 列) を入力します。
3. スパークラインが描画される配置先セルを記述する `CellArea` を作成します。
4. `worksheet.sparkline_groups.add(SparklineType.COLUMN, "A1:E1", False, dest)` を呼び出します。
5. 必要に応じて結果として得られる `SparklineGroup` をカスタマイズします。たとえば、`group.type` を設定して種類を確認したり、棒の色を調整したりします。
6. ワークブックを別の出力ファイルに保存し、折れ線スパークラインの例を上書きしないようにします。
次の例では、A1:E1 に値 5、-3、8、-2、6 を書き込み、F1 に縦棒スパークラインをレンダリングします。負の値は下向きの棒として、正の値は上向きの棒として描画されるため、正と負の寄与を一目で簡単に識別できます。

```python
import aspose.cells as ac
from aspose.cells.charts import SparklineType
# Step 1: Create a Workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Step 2: Write sample values into A1:E1
values = [5, -3, 8, -2, 6]
for i in range(len(values)):
    worksheet.cells.get(0, i).put_value(values[i])
# Step 3: Build a CellArea pointing to F1 (column index 5, row index 0)
dest = ac.CellArea()
dest.start_column = 5
dest.end_column = 5
dest.start_row = 0
dest.end_row = 0
# Step 4: Add a Column sparkline to the destination cell
idx = worksheet.sparkline_groups.add(
    SparklineType.COLUMN, "A1:E1", False, dest)
group = worksheet.sparkline_groups[idx]
# Step 5: Confirm the sparkline type by reading group.type
print("Sparkline Type added: " + str(group.type))
# Step 6: Save the workbook
workbook.save("output_column.xlsx")
print("Workbook saved as output_column.xlsx")
```

## **勝敗スパークライン**
勝敗スパークラインは、縦棒スパークラインの特殊なバリエーションで、2 つの結果のみを表示するように設計されています。正の値は「上」バー (勝ち) として描画され、ゼロまたは負の値は「下」バー (負け) として描画されます。勝敗スパークラインは、一連の勝ち負け、合否結果、または時系列での任意の二項結果の視覚化によく使用されます。
Aspose.Cells では、`sparkline_groups.add` メソッドに `SparklineType.STACKED` を渡すことで勝敗スパークラインを作成します。(名前とは異なりますが、`SparklineType.STACKED` は勝敗レンダリングを要求するために使用される列挙値です。)
1. 新しい `Workbook` を作成し、最初のワークシートにアクセスします。
2. ソース範囲を入力します。勝敗スパークラインでは、すべての値が勝ちまたは負けとして扱われるため、値の大きさは重要ではなく、符号のみが重要です。正の値は上バーになり、非正の値は下バーになります。
3. 配置先セルを記述する `CellArea` を作成します。
4. `worksheet.sparkline_groups.add(SparklineType.STACKED, "A1:E1", False, dest)` を呼び出します。
5. 必要に応じて返された `SparklineGroup` をカスタマイズします。たとえば、勝ちバーと負けバーのアクセントカラーを設定します。
6. 3 つの例すべてがディスク上に共存できるように、ワークブックを別のファイル名で保存します。

```python
import aspose.cells as ac
from aspose.cells.charts import SparklineType
from aspose.pydrawing import Color
# Step 1: Create a Workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "WinLoss"
# Step 2: Populate sample data in row 1: A1=5, B1=-3, C1=8, D1=-2, E1=6
worksheet.cells.get("A1").put_value(5)
worksheet.cells.get("B1").put_value(-3)
worksheet.cells.get("C1").put_value(8)
worksheet.cells.get("D1").put_value(-2)
worksheet.cells.get("E1").put_value(6)
# Step 3: Build a CellArea pointing to F1 (column 5, row 0)
dest = ac.CellArea()
dest.start_column = 5   # F
dest.end_column = 5
dest.start_row = 0      # row 1
dest.end_row = 0
# Step 4: Add a Win/Loss sparkline (SparklineType.STACKED)
group_index = worksheet.sparkline_groups.add(
    SparklineType.STACKED,
    "A1:E1",
    False,
    dest)
group = worksheet.sparkline_groups[group_index]
# Step 5: Customize the sparkline group
# Enable high-point and low-point markers
group.show_high_point = True
group.show_low_point = True
group.show_negative_points = True
# Set the high-point color to green
high_color = workbook.create_cells_color()
high_color.color = Color.green
group.high_point_color = high_color
# Set the low-point color to red
low_color = workbook.create_cells_color()
low_color.color = Color.red
group.low_point_color = low_color
# Set the negative-point color to orange
neg_color = workbook.create_cells_color()
neg_color.color = Color.orange
group.negative_points_color = neg_color
# Set the default series color (used for positive bars)
series_color = workbook.create_cells_color()
series_color.color = Color.steel_blue
group.series_color = series_color
# Step 6: Save the workbook
workbook.save("output_winloss.xlsx")
print("Workbook saved successfully: output_winloss.xlsx")
```

## **3 種類のスパークラインの組み合わせ**
次の統合例では、単一のワークブックを作成し、1 行目に値 5、-3、8、-2、6 を入力してから、セル F1、F2、F3 に 3 つのスパークライン グループ (各種類 1 つずつ) を追加し、結果のファイルで 3 種類のスパークライン スタイルすべてを一度に示します。

```python
import aspose.cells as ac
from aspose.cells.charts import SparklineType
from aspose.pydrawing import Color
# Step 1: Create a Workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Step 2: Populate sample data in row 1 (A1:E1)
worksheet.cells.get("A1").put_value(5)
worksheet.cells.get("B1").put_value(-3)
worksheet.cells.get("C1").put_value(8)
worksheet.cells.get("D1").put_value(-2)
worksheet.cells.get("E1").put_value(6)
# Step 3: Add a Line sparkline group at F1
line_area = ac.CellArea()
line_area.start_column = 5
line_area.end_column = 5
line_area.start_row = 0
line_area.end_row = 0
line_idx = worksheet.sparkline_groups.add(SparklineType.LINE, "A1:E1", False, line_area)
line_group = worksheet.sparkline_groups[line_idx]
# Customize the line sparkline color via CellsColor
line_color = workbook.create_cells_color()
line_color.color = Color.blue
line_group.series_color = line_color
# Step 4: Add a Column sparkline group at F2
column_area = ac.CellArea()
column_area.start_column = 5
column_area.end_column = 5
column_area.start_row = 1
column_area.end_row = 1
column_idx = worksheet.sparkline_groups.add(SparklineType.COLUMN, "A1:E1", False, column_area)
column_group = worksheet.sparkline_groups[column_idx]
# Customize the column sparkline series color
column_color = workbook.create_cells_color()
column_color.color = Color.green
column_group.series_color = column_color
# Step 5: Add a Win/Loss (Stacked) sparkline group at F3
stacked_area = ac.CellArea()
stacked_area.start_column = 5
stacked_area.end_column = 5
stacked_area.start_row = 2
stacked_area.end_row = 2
stacked_idx = worksheet.sparkline_groups.add(SparklineType.STACKED, "A1:E1", False, stacked_area)
stacked_group = worksheet.sparkline_groups[stacked_idx]
# Customize the win/loss sparkline series color
stacked_color = workbook.create_cells_color()
stacked_color.color = Color.dark_orange
stacked_group.series_color = stacked_color
# Step 6: Save the workbook
workbook.save("output_all.xlsx")
```

## **スパークラインの外観をカスタマイズする**
`SparklineGroup` が作成され `worksheet.sparkline_groups` に追加されたら、ワークブックを保存する前にその視覚的プロパティのいくつかを読み取ったり変更したりできます。最も一般的にカスタマイズされるプロパティは次のとおりです。
- **`group.type`** — `SparklineType` (Line、Column、または Stacked)。グループ追加時に設定されますが、読み戻して確認できます。
- **`group.series_color`** — 系列の色。`workbook.create_cells_color()` で作成された `CellsColor` として表されます。折れ線スパークラインの線の色を設定するために使用するプロパティです。
- **`group.line_weight`** — ポイント単位での線の太さ。値が大きいほど太い線になります。
- **高値/安値のポイントマーカー** — 最高および最低のデータポイントに小さなマーカー表示をオンにするフラグ。極端な値を強調するのに役立ちます。
- **最初/最後/負のポイントマーカー** — 最初、最後、負のデータポイントに対するマーカーを切り替えるフラグ。
色を変更するには、常に `CellsColor` インスタンスを作成し、関連するプロパティに割り当ててください。スパークラインの色プロパティは `aspose.cells` の `CellsColor` 型を期待しており、生のカラー値を直接割り当てないでください。`sparkline_groups.add` メソッドは新しく追加されたグループのインデックスを返すため、カスタマイズする前に `worksheet.sparkline_groups[index]` でグループを取得してください。

{{< app/cells/assistant language="python-net" >}}