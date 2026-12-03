---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for C++ を使用して、Excel ピボットテーブルのピボットフィールド項目の展開または折りたたみ、ピボットフィールド全体の詳細管理、および展開/折りたたみドリルボタンの制御について学習します。
keywords: Aspose.Cells, C++, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, ShowDrill, IsDetailHidden, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行エリアに複数のフィールドを持つピボットテーブルは、アウトラインを表示します。アウトラインに外側の `category` フィールドと内側の `product` フィールドが含まれる場合、各 `category` 項目の下には、対応する `product` 項目が表示されます。
Aspose.Cells は、このアウトラインを管理するための 3 つの独立した機能を提供します。
- `PivotItem.GetIsDetailHidden()` と `PivotItem.SetIsDetailHidden(bool)` は、個々のピボット項目が展開されているか、折りたたまれているかを制御します。
- `PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.GetShowDrill()` と `PivotTable.SetShowDrill(bool)` は、行ラベル領域に展開および折りたたみ用の `+` と `-` ボタンを表示するかどうかを制御します。
ピボット項目の状態とボタンの表示可否は、それぞれ独立して管理されます。`SetShowDrill(false)` を呼び出すとドリルボタンは非表示になりますが、ピボット項目の展開または折りたたみ状態は変わりません。

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` はパラメータなしのメソッドであり、対象の `PivotField` インスタンスに対して呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- 行エリアに `category` や `product` などの 2 つ以上のフィールドを含むピボットテーブルでは、外側の各 `category` 項目の下に内側の `product` 項目が表示されます。
- 大規模なアウトラインでは、情報の把握が難しくなる場合があります。選択した項目を折りたたむことで、必要に応じて該当する項目を展開できる要約優先のレポートを作成できます。
- Aspose.Cells は、`PivotItem.SetIsDetailHidden(bool)` による項目単位の制御、`PivotField.ShowAllDetails()` と `PivotField.HideAllDetails()` によるフィールド単位の制御、および `PivotTable.SetShowDrill(bool)` によるドリルボタンの表示制御を備えています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.GetIsDetailHidden()` は、項目が展開されているか、折りたたまれているかを返し、`PivotItem.SetIsDetailHidden(bool)` はその状態を変更します。値を `true` に設定すると項目が折りたたまれ、内側の行フィールドによって追加される行が非表示になります。値を `false` に設定すると項目が展開され、これらの行が再び表示されます。
サンプルのアウトラインでは、外側の行フィールドとして `category`、内側の行フィールドとして `product` を使用します。`PivotField.GetPivotItems()` が返す `PivotItemCollection` を介して `fruit` 項目を取得します。たとえば `field.GetPivotItems().Get("fruit")` のように取得します。
以下の順序で個々の項目を制御します。
1. `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` でサンプルのピボットテーブルを作成し、返された PivotTable をそのまま使用します。
2. 行エリアに `category` を最初、`product` を 2 番目に追加します。`amount` をデータエリアに追加します。
3. `pivotTable.GetRowFields().Get("category")` を使用して、ピボットテーブルの行フィールドコレクションから `category` の `PivotField` を取得します。
4. `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` を呼び出し、`fruit` 項目だけを折りたたみます。
5. `pivotTable.CalculateData()` を呼び出し、描画されるピボットテーブルのレイアウトを更新します。
6. `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` を再度読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
同じ項目を後で展開するには、`SetIsDetailHidden(false)` を呼び出し、もう一度 `pivotTable.CalculateData()` を呼び出します。
`fruit` を折りたたむ前の期待されるレイアウトは次のとおりです。
- `fruit` の小計は `105` であり、`apple` は `50`、`banana` は `30`、`cherry` は `25` と表示されます。
- `vegetable` の小計は `60` であり、`carrot` は `20`、`potato` は `40` と表示されます。
- `Grand Total` は `165` です。
`fruit` だけを折りたたんだ後の状態は次のとおりです。
- `fruit` の子行は非表示になり、`fruit` 行には `105` が表示されます。
- `vegetable` は展開されたままで `60` を表示し、`carrot` は `20`、`potato` は `40` を表示します。
- `Grand Total` は引き続き `165` です。

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.HideAllDetails()` は指定したフィールド内のすべての項目を折りたたみ、`PivotField.ShowAllDetails()` はそのフィールド内で以前に折りたたまれていた項目をすべて展開します。いずれのメソッドも引数を必要としません。
この操作は外側の `category` フィールドに適用します。これにより、各 `category` の下にある内側の `product` の詳細が折りたたまれたり、展開されたりします。操作のたびに `pivotTable.CalculateData()` を呼び出して、描画されるレイアウトを更新します。
以下の順序でフィールド全体を制御します。
1. 同じサンプルのピボットテーブルを作成し、行エリアに `category` と `product` をこの順序で配置し、`amount` をデータエリアに配置します。
2. `pivotTable.GetRowFields().Get("category")` を使用して、行フィールドコレクションから `category` の `PivotField` を取得します。
3. 引数なしで `categoryField.HideAllDetails()` を呼び出します。
4. `pivotTable.CalculateData()` を呼び出します。
5. `fruit` の `105`、`vegetable` の `60`、`Grand Total` の `165` だけが残ることを確認します。
6. 引数なしで `categoryField.ShowAllDetails()` を呼び出します。
7. もう一度 `pivotTable.CalculateData()` を呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.GetShowDrill()` と `PivotTable.SetShowDrill(bool)` により、既定値が `true` である `bool` プロパティにアクセスできます。これは、Excel のピボットテーブルオプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`SetShowDrill(false)` を呼び出すと、行ラベルの横にある `+` と `-` のドリルボタンが非表示になります。このプロパティはピボットテーブルの定義の `showDrill` 属性として保存され、ワークブックを保存して再読み込みした後も保持されます。
`ShowDrill` はボタンの表示可否のみを制御し、どのピボット項目が展開されているか、または折りたたまれているかは変更しません。`EnableDrilldown` とは区別してください。`EnableDrilldown` は `PivotTable.GetEnableDrilldown()` と `PivotTable.SetEnableDrilldown(bool)` を介してアクセスします。このプロパティは、アウトラインの展開コントロールを表示するのではなく、ソース行へのダブルクリックによるドリルスルーを制御します。
以下の順序でボタンを非表示にし、設定が保持されることを確認します。
1. 同じサンプルのピボットテーブルを作成し、行エリアに `category` と `product` をこの順序で配置し、`amount` をデータエリアに配置します。
2. 新しいピボットテーブルの `GetShowDrill()` の値が `true` であることを確認します。
3. `EnableDrilldown` を変更せずに `pivotTable.SetShowDrill(false)` を呼び出します。
4. `pivotTable.CalculateData()` を呼び出し、ピボットテーブルのレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを開き、最初のワークシートにある最初のピボットテーブルを検査して、`GetShowDrill()` が引き続き `false` であることを確認します。
`+` と `-` のボタンは行ラベルの横に表示されなくなります。ピボット項目の現在の展開状態は保持されます。サンプルでは項目を明示的に折りたたんでいないため、アウトラインは既定どおり展開されたままになります。

```cpp
#include "Aspose.Cells.h"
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/cpp/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/cpp/discrete-group-pivot-fields/)
- [ピボットテーブルでのトップ 10 の表示またはフィルター](/cells/ja/cpp/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}