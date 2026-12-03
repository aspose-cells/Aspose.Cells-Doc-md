---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for Python via Java を使用して、Excel ピボットテーブルのピボットフィールド項目の展開または折りたたみ、フィールド全体の詳細管理、展開/折りたたみドリルボタンの制御方法を学びます。
keywords: Aspose.Cells, Aspose.Cells for Python via Java, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, showDrill, isDetailHidden, Python, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つピボットテーブルは、アウトラインとして表示されます。外側の `category` フィールドと内側の `product` フィールドを含むアウトラインでは、各カテゴリ項目の下に対応する製品項目が表示されます。
このアウトラインを管理するために、Aspose.Cells は次の 3 つの独立したコントロールを提供しています。
- `PivotItem.isDetailHidden()` と `PivotItem.setDetailHidden()` は、個々のピボット項目が展開されているか、折りたたまれているかを制御します。
- `PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は、フィールド内のすべての項目の詳細状態を制御します。
- `PivotTable.getShowDrill()` と `PivotTable.setShowDrill()` は、行ラベル領域に展開・折りたたみ用の `+` および `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示は、それぞれ独立しています。ドリルボタンの値を `False` に設定すると、ドリルボタンは非表示になりますが、どのピボット項目も展開または折りたたみされません。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は引数を取らないメソッドであり、対象の `PivotField` インスタンスで呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行領域に `category` と `product` などの 2 つ以上のフィールドを含むピボットテーブルでは、各カテゴリ項目の下に内側のフィールドに属する製品項目が表示されます。
- 大きなアウトラインでは、項目の確認が困難になる場合があります。選択した項目を折りたたむと、必要に応じて該当する項目を展開できる要約重視のレポートになります。
- Aspose.Cells は、`PivotItem.isDetailHidden()` と `PivotItem.setDetailHidden()` による項目単位の制御、`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` によるフィールド全体の制御、および `PivotTable.getShowDrill()` と `PivotTable.setShowDrill()` によるドリルボタンの表示制御に対応しています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.isDetailHidden()` は個々のピボット項目が展開されているか、折りたたまれているかを報告し、`PivotItem.setDetailHidden()` はその状態を更新します。項目を折りたたみ、内側の行フィールドに属する行を非表示にするには `True` を指定します。項目を展開してこれらの行を再表示するには `False` を指定します。
サンプルでは、`category` を外側の行フィールド、`product` を内側の行フィールドとして使用します。`fruit` 項目は `PivotItemCollection` から取得できます（例: `field.getPivotItems().get("fruit")`）。
次の手順で個々の項目を制御できます。
1. サンプルのピボットテーブルを `sheet.getPivotTables().add("=A1:C6", 1, 4)` で作成し、返された `PivotTable` をそのまま使用します。
2. `category` を最初に行領域に追加し、次に `product` を行領域に追加します。`amount` をデータ領域に追加します。
3. ピボットテーブルの行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.getPivotItems().get("fruit").setDetailHidden(True)` を呼び出して、`fruit` 項目だけを折りたたみます。
5. `pivotTable.calculateData()` を呼び出して、描画されるピボットテーブルのレイアウトを更新します。
6. `field.getPivotItems().get("fruit").isDetailHidden()` をもう一度呼び出し、値が `True` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
同じ項目を後から展開するには、`field.getPivotItems().get("fruit").setDetailHidden(False)` を呼び出してから、`pivotTable.calculateData()` をもう一度呼び出します。
`fruit` を折りたたむ前のレイアウトは次のとおりです。
- `fruit` の小計は `105` となり、`apple` に `50`、`banana` に `30`、`cherry` に `25` を表示します。
- `vegetable` の小計は `60` となり、`carrot` に `20`、`potato` に `40` を表示します。
- `Grand Total` は `165` です。
`fruit` だけを折りたたむと、次のようになります。
- `fruit` の子行は非表示になり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` に `20`、`potato` に `40` を表示します。
- `Grand Total` は `165` のままです。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.hideAllDetails()` は、選択したフィールド内のすべての項目を折りたたみます。`PivotField.showAllDetails()` は、そのフィールド内で折りたたまれている項目をすべて展開します。いずれも引数を取りません。
この操作を外側の `category` フィールドに適用すると、各カテゴリの下にある内側の `product` の詳細状態が変わります。操作のたびに `pivotTable.calculateData()` を呼び出して、描画されるレイアウトを更新します。
次の手順でフィールド全体を制御できます。
1. 同じサンプルのピボットテーブルを作成します。行領域にはこの順序で `category` と `product` を配置し、データ領域には `amount` を配置します。
2. 行フィールドコレクションから `category` の `PivotField` を取得します。
3. `categoryField.hideAllDetails()` を引数なしで呼び出します。
4. `pivotTable.calculateData()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` だけが残ることを確認します。
6. `categoryField.showAllDetails()` を引数なしで呼び出します。
7. `pivotTable.calculateData()` をもう一度呼び出します。
8. 完全なアウトラインが復元されることを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable` は、`getShowDrill()` と `setShowDrill()` を通じて、ドリルボタンの設定を通常のブール値として公開します。デフォルト値は `True` です。これは、Excel の PivotTable オプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`pivotTable.setShowDrill(False)` を呼び出すと、行ラベルの横にある `+` および `-` のドリルボタンが非表示になります。この設定は PivotTable 定義の `showDrill` 属性として保存され、ワークブックを保存して再度読み込んでも保持されます。
ドリルボタンの設定は、ボタンの表示のみを制御します。どのピボット項目が展開されているか、折りたたまれているかは変更しません。これは、アウトラインの展開コントロールの表示ではなく、ソース行へのダブルクリックによるドリルスルーを制御する `PivotTable.getEnableDrilldown()` と `PivotTable.setEnableDrilldown()` とは区別してください。
次の手順で、ボタンを非表示にして設定が保持されることを確認します。
1. 同じサンプルのピボットテーブルを作成します。行領域にはこの順序で `category` と `product` を配置し、データ領域には `amount` を配置します。
2. 新しい PivotTable で `pivotTable.getShowDrill()` が `True` を返すことを確認します。
3. `pivotTable.setShowDrill(False)` を呼び出します。このとき、`getEnableDrilldown()` と `setEnableDrilldown()` によって公開されるドリルスルー設定は変更しません。
4. `pivotTable.calculateData()` を呼び出して、PivotTable のレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを開き直し、最初のワークシートにある最初の PivotTable を調べて、`pivotTable.getShowDrill()` が引き続き `False` を返すことを確認します。
`+` および `-` のボタンは行ラベルの横に表示されなくなります。ピボット項目は既存の展開状態を保持します。サンプルでは項目を明示的に折りたたんでいないため、既定の展開状態は維持されます。

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/python-java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/python-java/discrete-group-pivot-fields/)
- [ピボットテーブルでのトップ 10 の表示またはフィルター](/cells/ja/python-java/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}