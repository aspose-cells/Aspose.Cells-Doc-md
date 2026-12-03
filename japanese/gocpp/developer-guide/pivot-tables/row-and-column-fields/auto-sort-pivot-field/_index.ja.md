---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel ピボットテーブル内でピボットフィールドを、ラベル、データフィールドの総合計、または選択した行または列の値に基づいて自動ソートする方法と、Aspose.Cells for Go via C++ を使用して自動ソート設定を読み取る方法を学びます。
keywords: Aspose.Cells, Aspose.Cells for Go via C++, ピボットテーブル, 自動ソート, PivotField, SortBy, SortOrder, SortSetting, 総合計, C++, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドは項目をソース順に保持します。Aspose.Cells は、`PivotField.SortBy` メソッドを通じてピボットフィールドの項目を自動的にソートできます。これらのメソッドは、Excel ピボットテーブルの **AutoSort** オプションに対応します。
- `PivotField.SortBy(SortOrder)` は、各項目のキャプションに基づいて項目をソートします。これはラベルソートです。
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` は、データフィールドの値に基づいて項目をソートします。Go バインディングでは `cellName` に null を渡すことができず、空の場合も拒否されます。そのため、値列または値行内のセル名を渡し、選択した列または行の値に基づいて項目を順位付けします。以下の総合計の例では、データ列の総合計セルである `F6` に基づいて順位付けするため、総合計順になります。
- `PivotField.GetSortSetting()` は、適用された自動ソート設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`fieldSortedBy` 引数は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスです。したがって、`0` はデータエリア内の最初のフィールド、`1` は 2 番目のフィールドを参照します。`SortOrder` は `SortOrder_Ascending`、`SortOrder_Descending`、`SortOrder_Natural` を提供し、`SortOrder_Natural` は項目をソース順に保持します。
ソートを適用した後は、`PivotTable.CalculateData()` を呼び出します。これにより、描画される PivotTable の領域に新しい項目の順序が反映されます。フィールド自体の `GetPivotItems()` コレクションはソース順を保持します。並べ替えられるのは描画される行と列のみです。そのため、以下の例ではピボットエリアの描画されたセルを読み取ります。

{{% alert color="primary" %}}
非推奨の従来型自動ソートメンバー（`IsAutoSort`、`IsAscendSort`、`AutoSortField`、`NonAutoSortDefault`、および `PivotLineType` を取る `SortBy` オーバーロード）は、Go バインディングではまったくラップされていません。代わりに `SortBy_SortOrder`、`SortBy_SortOrder_Int_String`、`GetSortSetting()` を使用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- ソース順に地域を一覧表示するピボットテーブルは、表示内容をスキャンしにくくなります。行フィールドをラベルに基づいてアルファベット順にソートすると、安定した予測可能な順序になります。
- 売上レポートでは、最も高い売上を記録した対象を先頭に表示すると読みやすくなります。行フィールドをデータフィールドの総合計に基づいて降順でソートすると、合計値が最大の対象が先頭になります。
- ピボットテーブルがフィールドを列エリアに配置した場合、注目すべき順位は、単一の四半期や単一地域などの特定の行だけに対応する場合があります。選択した行または列でソートすると、総合計ではなく、その特定の行または列の値に基づいて項目を順位付けします。
- 保存したワークブックを再度開くワークフローでは、ソートを再適用せずに `PivotField.GetSortSetting()` を使用して、既存の自動ソート設定を確認できます。

## **ラベルによる並べ替え**
`PivotField.SortBy(SortOrder)` は、ピボットフィールドの各項目をキャプションに基づいてソートします。行フィールドに適用すると、`PivotTable.CalculateData()` の呼び出し後、行ラベルがアルファベット昇順で表示されます。
サンプルデータには、アルファベット順ではないソース順で 3 つの地域（`West`、`East`、`North`）が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルに基づいてソートします。
1. `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` を使用してサンプルの PivotTable を作成し、返された `PivotTable` を直接使用します。
2. `region` を行エリアに追加し、`sales` をデータエリアに追加します。
3. ピボットのデータ部分が存在するように `pivotTable.CalculateData()` を 1 回呼び出します。
4. 行フィールドに対して `regionField.SortBy_SortOrder(SortOrder_Ascending)` を呼び出します。
5. もう一度 `pivotTable.CalculateData()` を呼び出し、描画された行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
描画される行は、ソース順の `West`、`East`、`North` から `East`、`North`、`West` に変更されます。

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
フィールドにすでに値ベースの自動ソート設定が適用されている場合、1 引数の `SortBy_SortOrder` 呼び出しではその設定の方向だけが変更され、フィールドがラベルソートに戻ることはありません。有効なモードを確認するには、`PivotField.GetSortSetting().IsSortByLabels()` を確認してください。
{{% /alert %}}

{{% alert color="warning" %}}
**Go バインディングに関する注意 (v26.10)**：`SortBy_SortOrder` または `SortBy_SortOrder_Int_String` を通じて自動ソートを適用した後（前述のラベルソートと、以下の `F6`/`G7`/`H4` の例を含む）、ソート対象フィールドの最初の描画項目のキャプションが、ラベルではなく不正な文字列として断続的に表示される場合があります（約 50% の実行で観測され、不正な値が保存済みワークブックに保持されることもあります）。ソートによって生成される項目の順序は正しく、自動ソート設定にも影響しません。破損するのはこの 1 つの描画文字列のみです。そのため、このページの例では、保証された出力ではなく、期待される順序を文章で説明しています。描画されたキャプションが破損しているように見える場合は、例を再実行し、保存したワークブックを開き直してください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` は、ピボットフィールドの各項目をキャプションではなくデータフィールドの値に基づいて順位付けします。Go バインディングでは `cellName` に null を渡すことができず、空の場合も `Invalid cell name` エラーとして拒否されます。そのため、総合計による順位付けには、データ列の総合計セルである `F6` を使用します。唯一の値列の数値に基づいて地域を順位付けすると、総合計順とまったく同じ順序になります。
サンプルデータでは、地域ごとの合計は `West` が `60`、`East` が `70`、`North` が `80` です。したがって、総合計に基づいて降順でソートすると、`North` が先頭になります。
次の手順で、行フィールドを総合計に基づいてソートします。
1. 同じサンプルの PivotTable を作成し、`region` を行エリアに、`sales` を唯一のデータフィールドとして配置します。
2. ピボットのデータ部分が存在するように `pivotTable.CalculateData()` を 1 回呼び出します。
3. `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` を呼び出し、`sales` 列の総合計値に基づいて地域を順位付けします。
4. もう一度 `pivotTable.CalculateData()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
描画される行は、`West`、`East`、`North` から `North`、`East`、`West` に変更されます。

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **選択した行または列による並べ替え**
`cellName` が選択した列または行内のセルを指定する場合、同じ 3 引数のオーバーロードは、その列または行の値に基づいて項目を順位付けします。行フィールドの場合、値列内の任意のセル（データ部分のセル、総合計セル、または列ヘッダーセル）を使用できます。Aspose.Cells は、セルを対応する列に解決するためです。列フィールドの場合も、値行に対して同様に機能します。以下の例では総合計セルを使用します。値列の外側にあるセル（行ラベルセルやピボットエリア外のセルなど）を指定すると、バインディングは範囲外のエラーを返します。
このサンプルでは、`quarter` を列エリアに配置します。表示されたピボットテーブルはセル `E2` から始まるため、四半期のヘッダーは行 `3` に配置され、地域の行は行 `4` から `6` を占め、総合計行は行 `7` になります。列 `G` には `Q2` の値が配置されるため、`G7` は `Q2` 列の総合計セルです。
次の手順で、行フィールドを選択した列に基づいてソートします。
1. サンプルの PivotTable を作成し、`region` を行エリア、`quarter` を列エリア、`sales` をデータエリアに配置します。
2. ピボットのデータ部分が存在するように `pivotTable.CalculateData()` を 1 回呼び出します。
3. `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. もう一度 `pivotTable.CalculateData()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は `East` が `60`、`North` が `50`、`West` が `20` であるため、降順ソートでは `East`、`North`、`West` になります（描画キャプションについては前述の Go バインディングの注意を参照してください）。

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

列フィールドも同様にソートできますが、選択したセルが対象とする行を指定します。総合計列は列 `H`、`West` の行は行 `4` なので、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` が `40`、`Q2` が `20` のため、この行に基づく降順ソートでは `Q1` が `Q2` より前に配置されます。

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **自動並べ替え設定の取得**
`PivotField.GetSortSetting()` は、フィールドに現在適用されている自動ソート設定を `PivotFieldSortSetting` オブジェクトとして返します。各メンバーは、フィールドのソート方法を示します。
- `GetSortType()` はソート方向を返します。`SortOrder_Ascending` は `0`、`SortOrder_Descending` は `1`、`SortOrder_Natural` は `2` であり、`SortOrder_Natural` は項目をソース順に保持します。新規フィールドは `2` を返します。
- `IsSortByLabels()` は、項目をキャプションに基づいてソートする場合に `true` を返します。
- `GetSortBy()` は、項目の順位付けに使用するデータフィールドの 0 始まりのインデックスを返します。フィールドがラベルに基づいてソートされる場合は `-1` を返します。
- `GetCell()` は、選択した値列または行を特定するセル名を返します。このバインディングバージョンでは、セル名によるソートの後に不正な文字列を返します。そのため、以下の例では表示しません。
- `GetLineTypeSortedBy()` は、項目を総合計に基づいて順位付けする場合は `2`（`GrandTotal`）、選択した行または列に基づいて順位付けする場合は `0`（`Regular`）を返します。ラベルソートも `2` を返すため、モードを区別するには `IsSortByLabels()` を使用します。
- `IsSimpleSort()` は、新規フィールドでは `true` を返し、`SortBy` メソッドを適用した後も `true` のままです。
この設定は PivotTable に保存され、ワークブックを保存して再読み込みしても保持されます。

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットテーブルでのトップ 10 の表示またはフィルター](/cells/ja/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}