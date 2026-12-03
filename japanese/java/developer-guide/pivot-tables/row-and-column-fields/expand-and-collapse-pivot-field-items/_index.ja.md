---
title: ピボットフィールド項目の展開と折りたたみ
linktitle: 展開と折りたたみ
description: Aspose.Cells for Java を使用して、Excel ピボットテーブルのピボットフィールド項目を展開または折りたたむ方法、フィールド全体の詳細を管理する方法、展開/折りたたみ用のドリルボタンを制御する方法を学びます。
keywords: Aspose.Cells, Java, ピボットテーブル, 展開, 折りたたみ, PivotItem, PivotField, showDrill, isDetailHidden, Excel ピボットテーブル
type: docs
weight: 100
url: /ja/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
行領域に複数のフィールドを持つピボットテーブルは、アウトラインを表示します。外側の `category` フィールドと内側の `product` フィールドを含むアウトラインでは、各カテゴリ項目の下に対応する製品項目が表示されます。
Aspose.Cells は、このアウトラインを管理するために 3 つの独立した制御方法を提供します。
- `PivotItem.isDetailHidden()` と `PivotItem.setDetailHidden(boolean)` は、個々のピボット項目の展開状態または折りたたみ状態を制御します。
- `PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は、フィールド内のすべての項目の詳細を制御します。
- `PivotTable.getShowDrill()` と `PivotTable.setShowDrill(boolean)` は、行ラベル領域に展開および折りたたみ用の `+` と `-` ボタンを表示するかどうかを制御します。
項目の状態とボタンの表示可否は、独立して管理されます。`pivotTable.setShowDrill(false)` を呼び出すとドリルボタンは非表示になりますが、どのピボット項目も展開または折りたたみされません。

{{% alert color="primary" %}}
`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` は引数なしのメソッドであり、対象の `PivotField` インスタンスに対して呼び出す必要があります。
{{% /alert %}}

## **考えられる使用シナリオ**
- `category` と `product` などの 2 つ以上のフィールドを行領域に含むピボットテーブルは、各カテゴリ項目の直下にある内側の製品項目とともに表示します。
- 大きなアウトラインは読み取りにくくなる場合があります。選択した項目を折りたたむことで、要約を優先するレポートを作成できます。その後は、必要に応じて該当する項目を展開できます。
- Aspose.Cells は、`PivotItem.isDetailHidden()` と `PivotItem.setDetailHidden(boolean)` による項目単位の制御、`PivotField.showAllDetails()` と `PivotField.hideAllDetails()` によるフィールド単位の制御、および `PivotTable.getShowDrill()` と `PivotTable.setShowDrill(boolean)` によるドリルボタンの表示制御をサポートしています。

## **単一のピボット項目を展開または折りたたむ**
`PivotItem.isDetailHidden()` は項目の展開状態または折りたたみ状態を返し、`PivotItem.setDetailHidden(boolean)` はその状態を変更します。値を `true` に設定すると項目が折りたたまれ、内側の行フィールドに対応する行が非表示になります。値を `false` に設定すると項目が展開され、それらの行が再び表示されます。
サンプルのアウトラインでは、外側の行フィールドとして `category`、内側の行フィールドとして `product` を使用します。`PivotItemCollection` の文字列インデクサーで `fruit` 項目を取得します。たとえば `field.getPivotItems().get("fruit")` のように指定します。
次の手順で個々の項目を制御します。
1. `sheet.getPivotTables().add("=A1:C6", 1, 4)` でサンプルのピボットテーブルを作成し、返された `PivotTable` をそのまま使用します。
2. 最初に行領域へ `category` を追加し、その後に行領域へ `product` を追加します。値領域には `amount` を追加します。
3. ピボットテーブルの行フィールドコレクションから、`category` に対応する `PivotField` を取得します。
4. `field.getPivotItems().get("fruit").setDetailHidden(true)` を呼び出し、`fruit` 項目のみを折りたたみます。
5. `pivotTable.calculateData()` を呼び出し、ピボットテーブルの表示レイアウトを更新します。
6. `field.getPivotItems().get("fruit").isDetailHidden()` をもう一度読み取り、値が `true` であることを確認します。
7. ワークブックを `outputExpandCollapsePivotItem.xlsx` として保存します。
後で同じ項目を展開するには、`field.getPivotItems().get("fruit").setDetailHidden(false)` を呼び出し、もう一度 `pivotTable.calculateData()` を呼び出します。
`fruit` を折りたたむ前の期待されるレイアウトは次のとおりです。
- `fruit` の小計は `105` であり、`apple` が `50`、`banana` が `30`、`cherry` が `25` で表示されます。
- `vegetable` の小計は `60` であり、`carrot` が `20`、`potato` が `40` で表示されます。
- `Grand Total` は `165` です。
`fruit` のみを折りたたんだ後は次のようになります。
- `fruit` の子行は非表示になり、`fruit` の行には `105` が表示されます。
- `vegetable` は展開されたままで `60` が表示され、`carrot` は `20`、`potato` は `40` で表示されます。
- `Grand Total` は `165` のままです。

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **ピボットフィールド全体を展開または折りたたむ**
`PivotField.hideAllDetails()` は、選択したフィールド内のすべての項目を折りたたみます。`PivotField.showAllDetails()` は、そのフィールド内で以前に折りたたまれたすべての項目を展開します。いずれのメソッドも引数を取りません。
この操作を外側の `category` フィールドに適用すると、各カテゴリの下にある内側の `product` フィールドの詳細に影響します。操作のたびに `pivotTable.calculateData()` を呼び出して、表示レイアウトを更新します。
次の手順でフィールド全体を制御します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で配置し、値領域に `amount` を配置します。
2. 行フィールドコレクションから、`category` に対応する `PivotField` を取得します。
3. 引数なしで `categoryField.hideAllDetails()` を呼び出します。
4. `pivotTable.calculateData()` を呼び出します。
5. `fruit` が `105`、`vegetable` が `60`、`Grand Total` が `165` の行だけが残ることを確認します。
6. 引数なしで `categoryField.showAllDetails()` を呼び出します。
7. もう一度 `pivotTable.calculateData()` を呼び出します。
8. 完全なアウトラインが復元されたことを確認します。
9. ワークブックを `outputExpandCollapsePivotField.xlsx` として保存します。
復元されたアウトラインには、`fruit` の `105`、`apple` の `50`、`banana` の `30`、`cherry` の `25`、`vegetable` の `60`、`carrot` の `20`、`potato` の `40`、および `Grand Total` の `165` が含まれます。

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **展開/折りたたみボタンの表示または非表示**
`PivotTable.getShowDrill()` はドリルボタンの表示設定値を返し、既定値は `true` です。これは、Excel のピボットテーブルオプションにある **展開/折りたたみボタンを表示** オプションに対応します。
`pivotTable.setShowDrill(false)` を呼び出すと、行ラベルの横にある `+` と `-` のドリルボタンが非表示になります。この設定はピボットテーブル定義の `showDrill` 属性として保存され、ワークブックを保存して再読み込みしても保持されます。
ドリルボタンの設定は、ボタンの表示可否のみを制御します。どのピボット項目が展開されているか、または折りたたまれているかは変更しません。`PivotTable.getEnableDrilldown()` と `PivotTable.setEnableDrilldown(boolean)` とは混同しないでください。これらは、アウトラインの展開コントロールの表示ではなく、ダブルクリックによるソース行へのドリルダウンを制御します。
次の手順でボタンを非表示にし、設定が保持されることを確認します。
1. 同じサンプルのピボットテーブルを作成し、行領域に `category` と `product` をその順序で配置し、値領域に `amount` を配置します。
2. 新しいピボットテーブルに対して `pivotTable.getShowDrill()` が `true` を返すことを確認します。
3. `pivotTable.getEnableDrilldown()` を変更せずに、`pivotTable.setShowDrill(false)` を呼び出します。
4. `pivotTable.calculateData()` を呼び出し、ピボットテーブルのレイアウトを更新します。
5. ワークブックを `outputShowDrillButtons.xlsx` として保存します。
6. 保存したワークブックを再読み込みし、最初のワークシートにある最初のピボットテーブルを調べます。`pivotTable.getShowDrill()` が `false` を返すことを確認します。
この状態では、行ラベルの横には `+` と `-` のボタンが表示されません。ピボット項目は既存の展開状態を維持します。サンプルでは項目を明示的に折りたたんでいないため、デフォルトで展開されているアウトラインは展開された状態のままです。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/java/discrete-group-pivot-fields/)
- [ピボットテーブルで上位 10 件の表示またはフィルター](/cells/ja/java/top-10-show-or-filter-in-pivot-table/)
- [ピボットテーブルの更新](/cells/ja/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}