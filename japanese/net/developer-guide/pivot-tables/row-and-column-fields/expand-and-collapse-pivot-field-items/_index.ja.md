---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for .NET を使用して、Excel ピボットテーブルのピボットフィールド項目の展開または折りたたみ、ピボットフィールド全体の詳細の管理、展開/折りたたみ用のドリルボタンの制御について学習します。
keywords: Aspose.Cells, .NET, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つピボットテーブルは、アウトラインを表示します。アウトラインに外側の `category` フィールドと内側の `product` フィールドが含まれる場合、各カテゴリ項目の下に対応する製品項目が表示されます。
Aspose.Cells は、このアウトラインを管理するための 3 つの独立した制御機能を提供します。
- `PivotItem.IsDetailHidden` は、個々のピボット項目の展開または折りたたみ状態を制御します。
- `PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.ShowDrill` は、行ラベル領域に展開/折りたたみ用の `+` と `-` ボタンを表示するかを制御します。
項目の状態とボタンの表示状態は別の機能です。`ShowDrill` を `false` に設定するとドリルボタンは非表示になりますが、どのピボット項目も展開または折りたたまれません。

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` は引数を必要としないメソッドであり、対象の `PivotField` インスタンスで呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行領域に `category` や `product` などの 2 つ以上のフィールドを含むピボットテーブルは、外側の各カテゴリ項目の下に、その項目に対応する内側の製品項目を表示します。
- 大規模なアウトラインでは、内容の把握が難しくなる場合があります。選択した項目を折りたたむと要約を主体としたレポートになり、ユーザーは必要に応じて該当する項目を展開できます。
- Aspose.Cells は、`PivotItem.IsDetailHidden` による項目単位の制御、`PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` によるフィールド全体に対する制御、および `PivotTable.ShowDrill` によるドリルボタンの表示制御をサポートしています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.IsDetailHidden` は設定できる真偽値プロパティです。`true` に設定すると項目を折りたたみ、内側の行フィールドに属する行を非表示にします。`false` に設定すると項目を展開し、それらの行を再表示します。
サンプルのアウトラインでは、`category` を外側の行フィールド、`product` を内側の行フィールドとして使用します。`PivotItemCollection` の文字列インデクサーを使って `fruit` 項目を取得します。たとえば、`field.PivotItems["fruit"]` のように取得できます。
個々の項目を制御するには、次の手順で操作します。
1. サンプルのピボットテーブルを `sheet.PivotTables.Add("=A1:C6", 1, 4)` で作成し、返された `PivotTable` をそのまま使用します。
2. 最初に行領域へ `category` を、次に行領域へ `product` を追加します。データ領域には `amount` を追加します。
3. ピボットテーブルの行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.PivotItems["fruit"].IsDetailHidden` を `true` に設定し、`fruit` 項目のみを折りたたみます。
5. `pivotTable.CalculateData()` を呼び出し、表示されているピボットテーブルのレイアウトを更新します。
6. `field.PivotItems["fruit"].IsDetailHidden` を再度読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
後で同じ項目を展開するには、その `IsDetailHidden` プロパティを `false` に設定し、`pivotTable.CalculateData()` を再度呼び出します。
`fruit` を折りたたむ前のレイアウトは次のとおりです。
- `fruit` の小計は `105` であり、`apple` は `50`、`banana` は `30`、`cherry` は `25` を表示します。
- `vegetable` の小計は `60` であり、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` です。
`fruit` のみを折りたたんだ後、次のように表示されます。
- `fruit` の子行は非表示となり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` のままです。

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.HideAllDetails()` は、選択したフィールドのすべての項目を折りたたんだ状態にします。`PivotField.ShowAllDetails()` は、そのフィールドで以前に折りたたまれていたすべての項目を展開します。両方のメソッドは引数を必要としません。
この操作を外側の `category` フィールドに適用することで、各カテゴリの下にある内側の `product` の詳細を制御します。各操作の後に `pivotTable.CalculateData()` を呼び出して、表示レイアウトを更新します。
フィールド全体を制御するには、次の手順で操作します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で追加し、`amount` をデータ領域に追加します。
2. 行フィールドコレクションから `category` の `PivotField` を取得します。
3. `categoryField.HideAllDetails()` を引数なしで呼び出します。
4. `pivotTable.CalculateData()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` のみが残ることを確認します。
6. `categoryField.ShowAllDetails()` を引数なしで呼び出します。
7. `pivotTable.CalculateData()` を再度呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.ShowDrill` は、既定値が `true` の単純な真偽値プロパティです。Excel のピボットテーブルオプションにある **「展開/折りたたみボタンを表示」** オプションに対応します。
`ShowDrill` を `false` に設定すると、行ラベルの横にある `+` と `-` のドリルボタンが非表示になります。このプロパティはピボットテーブルの定義に `showDrill` 属性として保存され、ワークブックを保存して再度読み込んでも維持されます。
`ShowDrill` はボタンの表示状態のみを制御します。展開または折りたたみ済みのピボット項目の状態は変更しません。`EnableDrilldown` は、アウトラインの展開コントロールの表示ではなく、ソース行へのダブルクリックによるドリルスルーを制御します。`ShowDrill` とは混同しないでください。
ボタンを非表示にし、設定が保持されることを確認するには、次の手順で操作します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で追加し、`amount` をデータ領域に追加します。
2. 新しいピボットテーブルの `ShowDrill` 値が `true` であることを確認します。
3. `EnableDrilldown` を変更せずに、`pivotTable.ShowDrill` を `false` に設定します。
4. `pivotTable.CalculateData()` を呼び出し、ピボットテーブルのレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを再度開き、最初のワークシートにある最初のピボットテーブルを調べ、`ShowDrill` が `false` のままであることを確認します。
`+` と `-` のボタンは行ラベルの横に表示されなくなります。ピボット項目は現在の展開状態を保持します。サンプルでは項目を明示的に折りたたんでいないため、デフォルトで展開されたアウトラインはそのまま展開されています。

```csharp
using System;
using System.IO;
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
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/net/discrete-group-pivot-fields/)
- [ピボットテーブルの上位 10 件の表示またはフィルター](/cells/ja/net/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}