---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for Python via .NET を使用して、Excel ピボットテーブルのピボットフィールド項目を展開または折りたたむ方法、フィールド全体の詳細を管理する方法、展開/折りたたみ用ドリルボタンを制御する方法を学びます。
keywords: Aspose.Cells, Python via .NET, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, show_drill, is_detail_hidden, Python, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つピボットテーブルは、アウトラインを表示します。外側の `category` フィールドと内側の `product` フィールドを含むアウトラインでは、各カテゴリ項目の下に、それぞれに対応する製品項目が表示されます。
Aspose.Cells は、このアウトラインを管理するための 3 つの独立したコントロールを提供します。
- `PivotItem.is_detail_hidden` は、個々のピボット項目の展開状態または折りたたみ状態を制御します。
- `PivotField.show_all_details()` と `PivotField.hide_all_details()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.show_drill` は、行ラベル領域に展開および折りたたみ用の `+` と `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示可否は、それぞれ独立して制御されます。`show_drill` を `false` に設定するとドリルボタンは非表示になりますが、ピボット項目を展開または折りたたむことはありません。

{{% alert color="primary" %}}
`PivotField.show_all_details()` と `PivotField.hide_all_details()` は引数を持たないメソッドであり、対象の `PivotField` インスタンス上で呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- `category` と `product` などの 2 つ以上のフィールドを行領域に含むピボットテーブルでは、外側のカテゴリ項目ごとに、その下に対応する内側の製品項目が表示されます。
- 大きなアウトラインは、全体を把握しにくくなる場合があります。選択した項目を折りたたむことで、要約を優先したレポートを作成しながら、必要な項目を展開できます。
- Aspose.Cells は、`PivotItem.is_detail_hidden` による項目単位の制御、`PivotField.show_all_details()` と `PivotField.hide_all_details()` によるフィールド全体の制御、および `PivotTable.show_drill` によるドリルボタンの表示制御機能を備えています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.is_detail_hidden` は設定できるブール型プロパティです。`true` に設定すると項目を折りたたみ、内側の行フィールドに対応する行を非表示にします。`false` に設定すると項目を展開し、これらの行を再び表示します。
サンプルのアウトラインでは、外側の行フィールドとして `category`、内側の行フィールドとして `product` を使用します。`PivotItemCollection` の文字列インデクサー（例: `field.pivot_items["fruit"]`）から `fruit` 項目を取得します。
個々の項目を制御するには、次の順序で操作します。
1. `sheet.pivot_tables.add("=A1:C6", 1, 4)` でサンプルのピボットテーブルを作成し、返された `PivotTable` を直接使用します。
2. 最初に行領域に `category` を追加し、その後 `product` を追加します。データ領域には `amount` を追加します。
3. ピボットテーブルの行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.pivot_items["fruit"].is_detail_hidden` を `true` に設定し、`fruit` 項目のみを折りたたみます。
5. `pivot_table.calculate_data()` を呼び出し、レンダリングされたピボットテーブルのレイアウトを更新します。
6. `field.pivot_items["fruit"].is_detail_hidden` を再び読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
後で同じ項目を展開するには、その `is_detail_hidden` プロパティを `false` に設定し、`pivot_table.calculate_data()` をもう一度呼び出します。
`fruit` を折りたたむ前の想定レイアウトは次のとおりです。
- `fruit` の小計は `105` であり、`apple` は `50`、`banana` は `30`、`cherry` は `25` と表示されます。
- `vegetable` の小計は `60` であり、`carrot` は `20`、`potato` は `40` と表示されます。
- `Grand Total` は `165` です。
`fruit` のみを折りたたんだ後：
- `fruit` の子行は非表示になり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は `165` のままです。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.hide_all_details()` は、選択したフィールド内のすべての項目を折りたたみます。一方、`PivotField.show_all_details()` は、そのフィールド内で以前に折りたたまれた項目をすべて展開します。両方のメソッドは引数を取りません。
この操作を外側の `category` フィールドに適用すると、各カテゴリの下にある内側の `product` の詳細にも影響します。各操作の後に `pivot_table.calculate_data()` を呼び出して、レンダリングされたレイアウトを更新します。
フィールド全体を制御するには、次の順序で操作します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で追加し、データ領域に `amount` を追加します。
2. 行フィールドコレクションから `category` の `PivotField` を取得します。
3. `category_field.hide_all_details()` を引数なしで呼び出します。
4. `pivot_table.calculate_data()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` だけが残ることを確認します。
6. `category_field.show_all_details()` を引数なしで呼び出します。
7. `pivot_table.calculate_data()` をもう一度呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.show_drill` は、既定値が `true` のブール型プロパティです。Excel のピボットテーブルオプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`show_drill` を `false` に設定すると、行ラベルの横にある `+` と `-` のドリルボタンが非表示になります。このプロパティはピボットテーブル定義内の `showDrill` 属性として保存され、ワークブックを保存して再読み込みしても維持されます。
`show_drill` はボタンの表示可否のみを制御します。ピボット項目の展開状態または折りたたみ状態は変更しません。`enable_drilldown` とは混同しないでください。`enable_drilldown` は、アウトラインの展開コントロールの表示ではなく、ソース行へのダブルクリックによるドリルスルーを制御します。
ボタンを非表示にし、設定が保持されることを確認するには、次の順序で操作します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で追加し、データ領域に `amount` を追加します。
2. 新しいピボットテーブルの `show_drill` の値が `true` であることを確認します。
3. `enable_drilldown` を変更せずに、`pivot_table.show_drill` を `false` に設定します。
4. `pivot_table.calculate_data()` を呼び出し、ピボットテーブルのレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを開き、最初のワークシートにある最初のピボットテーブルを調べて、`show_drill` が `false` のままであることを確認します。
`+` と `-` のボタンは行ラベルの横に表示されません。ピボット項目は既存の展開・折りたたみ状態を維持します。サンプルでは項目を明示的に折りたたんでいないため、既定で展開されたアウトラインは展開されたままになります。

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/python-net/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-net/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件を表示またはフィルター](/cells/ja/python-net/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}