---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for Go via C++ を使用して、Excel ピボットテーブルのピボットフィールド項目の展開または折りたたみ方法、ピボットフィールド全体の詳細の管理方法、および展開/折りたたみ用のドリルボタンの制御方法を学びます。
keywords: Aspose.Cells, Aspose.Cells for Go via C++, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つ `PivotTable` はアウトラインを表示します。外側の `category` フィールドと内側の `product` フィールドからなるアウトラインでは、各 `category` 項目に対応する `product` 項目がその下に表示されます。
`Aspose.Cells` は、このアウトラインを管理するための 3 つの独立した制御機能を提供します。
- `PivotItem.IsDetailHidden` は、個々のピボット項目の展開状態または折りたたみ状態を制御します。
- `PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.ShowDrill` は、行ラベル領域に展開・折りたたみ用の `+` および `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示状態は別々の機能です。`ShowDrill` を `false` に設定するとドリルボタンは非表示になりますが、ピボット項目の展開状態や折りたたみ状態は変更されません。

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` は引数を取らないメソッドであり、対象の `PivotField` インスタンスに対して呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行領域に 2 つ以上のフィールド（`category` と `product` など）を含む `PivotTable` は、各外側の `category` 項目の下に内側の `product` 項目を表示します。
- 大規模なアウトラインは確認しにくくなる場合があります。選択した項目を折りたたむと、要約を優先したレポートになります。また、必要に応じてユーザーが該当する項目を展開できます。
- `Aspose.Cells` は、`PivotItem.IsDetailHidden` による項目単位の制御、`PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` によるフィールド全体の制御、および `PivotTable.ShowDrill` によるドリルボタンの表示制御に対応しています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.IsDetailHidden` は、値を設定できる `bool` プロパティです。`true` に設定すると項目を折りたたみ、内側の行フィールドに対応する行を非表示にします。`false` に設定すると項目を展開し、その行を再び表示します。
サンプルのアウトラインでは、外側の行フィールドに `category`、内側の行フィールドに `product` を使用します。`fruit` 項目は `PivotItemCollection` から取得できます（例: `field.PivotItems["fruit"]`）。
個々の項目を制御するには、次の順序で操作します。
1. `sheet.PivotTables.Add("=A1:C6", 1, 4)` でサンプルの `PivotTable` を作成し、返された `PivotTable` をそのまま使用します。
2. `category` を最初に行領域へ追加し、次いで `product` を行領域へ追加します。`amount` をデータ領域に追加します。
3. `PivotTable` の行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.PivotItems["fruit"].IsDetailHidden` を `true` に設定し、`fruit` 項目だけを折りたたみます。
5. `pivotTable.CalculateData()` を呼び出して、`PivotTable` の表示レイアウトを更新します。
6. `field.PivotItems["fruit"].IsDetailHidden` を再度読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
同じ項目を後から展開するには、`IsDetailHidden` プロパティを `false` に設定し、もう一度 `pivotTable.CalculateData()` を呼び出します。
`fruit` を折りたたむ前の予想レイアウトは次のとおりです。
- `fruit` の小計は `105` で、内訳として `apple` に `50`、`banana` に `30`、`cherry` に `25` が表示されます。
- `vegetable` の小計は `60` で、内訳として `carrot` に `20`、`potato` に `40` が表示されます。
- `Grand Total` は `165` です。
`fruit` だけを折りたたんだ後、次のような表示になります。
- `fruit` の子行は非表示となり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` に `20`、`potato` に `40` を表示します。
- `Grand Total` は `165` のままです。

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.HideAllDetails()` は、選択したフィールド内のすべての項目を折りたたみます。`PivotField.ShowAllDetails()` は、そのフィールド内で以前に折りたたまれたすべての項目を展開します。両方のメソッドは引数を必要としません。
この操作を外側の `category` フィールドに適用すると、各 `category` の下にある内側の `product` 項目の詳細に影響します。操作のたびに `pivotTable.CalculateData()` を呼び出して、表示レイアウトを更新します。
フィールド全体を制御するには、次の順序で操作します。
1. 同じサンプルの `PivotTable` を作成し、行領域に `category` と `product` の順で配置して、`amount` をデータ領域に追加します。
2. 行フィールドコレクションから `category` の `PivotField` を取得します。
3. `categoryField.HideAllDetails()` を引数なしで呼び出します。
4. `pivotTable.CalculateData()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` だけが残ることを確認します。
6. `categoryField.ShowAllDetails()` を引数なしで呼び出します。
7. もう一度 `pivotTable.CalculateData()` を呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.ShowDrill` は、既定値が `true` の通常の `bool` プロパティです。Excel のピボットテーブルオプションにある **展開/折りたたみボタンを表示** に対応します。
`ShowDrill` を `false` に設定すると、行ラベル横の `+` および `-` ドリルボタンが非表示になります。このプロパティは `PivotTable` 定義内の `showDrill` 属性として保存され、ワークブックを保存して再度読み込んでも維持されます。
`ShowDrill` はボタンの表示状態のみを制御し、どのピボット項目が展開されているか、または折りたたまれているかには影響しません。`EnableDrilldown` とは混同しないでください。`EnableDrilldown` は、アウトラインの展開コントロールの表示ではなく、ダブルクリックによるソース行へのドリルスルーを制御します。
ボタンを非表示にして設定が保持されることを確認するには、次の順序で操作します。
1. 同じサンプルの `PivotTable` を作成し、行領域に `category` と `product` の順で配置して、`amount` をデータ領域に追加します。
2. 新しい `PivotTable` の `ShowDrill` の値が `true` であることを確認します。
3. `EnableDrilldown` を変更せずに `pivotTable.ShowDrill` を `false` に設定します。
4. `pivotTable.CalculateData()` を呼び出して、`PivotTable` のレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを再読み込みし、最初のワークシートにある最初の `PivotTable` を確認して、`ShowDrill` が `false` のままであることを検証します。
`+` および `-` ボタンは行ラベル横に表示されなくなります。ピボット項目は既存の展開状態を維持します。サンプルでは項目を明示的に折りたたんでいないため、既定の展開済みアウトラインはそのまま展開された状態になります。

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
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットテーブルで上位 10 件を表示またはフィルター処理する](/cells/ja/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}