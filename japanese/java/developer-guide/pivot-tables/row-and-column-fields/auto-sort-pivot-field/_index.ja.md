---
title: ピボットフィールドの自動並べ替え
linktitle: ピボットフィールドの自動並べ替え
description: Excel のピボットテーブルで、ラベル、データフィールドの総合計、または選択した行または列の値に基づいてピボットフィールドを自動並べ替えする方法と、Aspose.Cells for Java で自動並べ替え設定を読み取る方法を示します。
keywords: Aspose.Cells, Java, ピボットテーブル, 自動並べ替え, PivotField, sortBy, SortOrder, SortSetting, 総合計, Excel ピボットテーブル
type: docs
weight: 110
url: /ja/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **はじめに**
既定では、ピボットフィールドの項目はソース順に保持されます。`PivotField.sortBy` メソッドを使用すると、Excel のピボットテーブルの **AutoSort** オプションに対応する形で、項目の自動並べ替えを実行できます。
- `PivotField.sortBy(SortOrder)` は、項目のキャプションに基づいて並べ替えます。これはラベルによる並べ替えです。
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` は、データフィールドの値に基づいて項目を並べ替えます。`cellName` 引数に `null` を渡すと、項目を総合計で順位付けできます。また、値列または値行内のセル名を渡すと、選択した列または行の値だけに基づいて項目を順位付けできます。
- `PivotField.getSortSetting()` は、適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして読み取ります。
`fieldSortedBy` 引数は、項目を順位付けするデータフィールドの 0 開始のインデックスです。したがって、`0` はデータ領域の 1 番目のフィールド、`1` は 2 番目のフィールドを参照します。`SortOrder` には `ASCENDING`、`DESCENDING`、`NATURAL` があり、`NATURAL` は項目をソース順に保持します。
並べ替えを適用した後、`PivotTable.calculateData()` を呼び出すと、描画されるピボットテーブル領域に新しい項目順序が反映されます。フィールド自体の `PivotField.getPivotItems()` コレクションはソース順を保持します。ピボットテーブル領域の描画結果における行と列だけが並べ替えられるため、以下の例ではピボットテーブル領域の描画セルを読み取っています。

{{% alert color="primary" %}}
`PivotField.isAutoSort()`、`PivotField.isAscendSort()`、`PivotField.getAutoSortField()`、`PivotField.getNonAutoSortDefault()` は非推奨です。2 つの引数を取る `sortBy(SortOrder, int)` オーバーロードと、4 つの引数を取る `sortBy(SortOrder, int, PivotLineType, String)` オーバーロードも非推奨です。代わりに、1 つの引数を取る `sortBy` メソッドと 3 つの引数を取る `sortBy` メソッドを `PivotField.getSortSetting()` と併用してください。
{{% /alert %}}

## **考えられる使用シナリオ**
- 地域をソース順に表示するピボットテーブルは読み取りにくい場合があります。行フィールドをラベルに基づいてアルファベット順に並べ替えると、安定的で予測可能な順序になります。
- 売上レポートでは、成績が最も高い項目を先頭にした方が読みやすくなります。行フィールドをデータフィールドの総合計の降順で並べ替えると、合計値が最大の項目が先頭になります。
- ピボットテーブルでフィールドを列領域に配置した場合、注目すべき順位は、単一四半期や単一地域など、特定の 1 行に対応することがよくあります。選択した行または列による並べ替えでは、総合計ではなく、その特定の行または列の値に基づいて項目を順位付けできます。
- 保存済みワークブックを再度開くワークフローでは、並べ替えを再適用することなく、`PivotField.getSortSetting()` を使用して既存の自動並べ替え設定を確認できます。

## **ラベルによる並べ替え**
`PivotField.sortBy(SortOrder)` は、ピボットフィールドの項目をキャプションに基づいて並べ替えます。行フィールドに適用すると、`PivotTable.calculateData()` を呼び出した後、行ラベルがアルファベット順（昇順）に表示されます。
サンプルデータには、アルファベット順ではないソース順で 3 つの地域 `West`、`East`、`North` が含まれています。`sales` 列が唯一のデータフィールドです。
次の手順で、行フィールドをラベルに基づいて並べ替えます。
1. `worksheet.getPivotTables().add("=A1:C7", 1, 4)` を使用してサンプルのピボットテーブルを作成し、返された `PivotTable` をそのまま使用します。
2. 行領域に `region` を、データ領域に `sales` を追加します。
3. ピボットのデータ部分が生成されるように、`pivotTable.calculateData()` を 1 回呼び出します。
4. 行フィールドの `regionField` で `regionField.sortBy(SortOrder.ASCENDING)` を呼び出します。
5. もう一度 `pivotTable.calculateData()` を呼び出し、描画された行ラベルを読み取ります。
6. ワークブックを `outputAutoSortByLabel.xlsx` として保存します。
描画される行は、ソース順の `West`、`East`、`North` から、以下に示すアルファベット順に変更されます。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
フィールドに値に基づく自動並べ替え設定がすでに適用されている場合、1 つの引数を取る `sortBy(SortOrder)` の呼び出しでは、その設定の並べ替え方向だけを変更します。フィールドをラベルによる並べ替えに戻すわけではありません。`PivotField.getSortSetting().getIsSortByLabels()` を確認して、有効なモードを判断してください。
{{% /alert %}}

## **データフィールドの総合計による並べ替え**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` は、キャプションではなく、データフィールドの値に基づいてピボットフィールドの項目を順位付けします。`cellName` が `null` の場合、`fieldSortedBy` で指定されたデータフィールドの総合計に基づいて項目が順位付けされます。
サンプルデータの地域合計は、`West` が `60`、`East` が `70`、`North` が `80` です。そのため、総合計の降順並べ替えでは `North` が先頭になります。
次の手順で、行フィールドを総合計に基づいて並べ替えます。
1. `region` を行領域に、`sales` を唯一のデータフィールドとして配置した同じサンプルのピボットテーブルを作成します。
2. ピボットのデータ部分が生成されるように、`pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrder.DESCENDING, 0, null)` を呼び出し、インデックス `0` のデータフィールドの総合計に基づいて地域を順位付けします。
4. もう一度 `pivotTable.calculateData()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortByGrandTotal.xlsx` として保存します。
描画される行は、`West`、`East`、`North` から、以下の順位に変更されます。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **選択した行または列による並べ替え**
3 つの引数を取る同じオーバーロードは、`cellName` に値列または値行内のセルが指定されている場合、その指定した列または行の値に基づいて項目を順位付けします。行フィールドの場合、値列内の任意のセル (ピボットのデータ部分、総合計セル、列ヘッダーセルなど) を使用できます。Aspose.Cells が指定されたセルを対応する列として解析するためです。列フィールドの値行についても同様です。以下の例では、総合計セルを使用します。行ラベルセルやピボットテーブル領域外など、値列の領域外にあるセルを指定すると、`IllegalArgumentException` がスローされます。
サンプルのピボットテーブルでは `quarter` を列領域に配置しています。描画されるピボットテーブルはセル `E2` から始まるため、四半期ヘッダーは行 `3` に配置され、地域の行は `4` から `6` まで、総合計の行は `7` になります。列 `G` には `Q2` の値が格納されるため、`G7` は `Q2` 列の総合計セルです。
次の手順で、行フィールドを選択した列に基づいて並べ替えます。
1. `region` を行領域、`quarter` を列領域、`sales` をデータ領域に配置したサンプルのピボットテーブルを作成します。
2. ピボットのデータ部分が生成されるように、`pivotTable.calculateData()` を 1 回呼び出します。
3. `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` を呼び出し、`Q2` 列の値に基づいて地域を順位付けします。
4. もう一度 `pivotTable.calculateData()` を呼び出し、描画された行ラベルを読み取ります。
5. ワークブックを `outputAutoSortBySelectedColumn.xlsx` として保存します。
`Q2` の値は `East` が `60`、`North` が `50`、`West` が `20` であるため、降順並べ替えによって次の順序になります。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

列フィールドも同様に並べ替えできますが、選択したセルが行を特定する点が異なります。総合計の列は列 `H`、`West` の行は行 `4` にあるため、`H4` は `West` 行の総合計セルです。`West` 行には `Q1` が `40`、`Q2` が `20` 格納されているため、この行の値に基づいて降順で並べ替えると `Q1` が `Q2` より前に配置されます。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **自動並べ替え設定の取得**
`PivotField.getSortSetting()` は、フィールドに現在適用されている自動並べ替え設定を `PivotFieldSortSetting` オブジェクトとして返します。そのメンバーは、フィールドの並べ替え方法を示します。
- `getSortType()` は、`ASCENDING` や `DESCENDING` などの `SortOrder` の並べ替え方向を返します。新規に作成したフィールドは `NATURAL` を示し、項目をソース順に保持します。
- `isSortByLabels()` は、項目をキャプションに基づいて並べ替える場合に `true` を返します。
- `getSortBy()` は、項目を順位付けするデータフィールドの 0 開始のインデックスを返します。フィールドをラベルに基づいて並べ替える場合は `-1` を返します。
- `getCell()` は、選択した値列または行を特定するセル名を返します。ラベル並べ替えや総合計並べ替えの場合は `null` を返します。
- `getLineTypeSortedBy()` は、項目を総合計で順位付けする場合に `GRAND_TOTAL` を、選択した行または列で順位付けする場合に `REGULAR` を返します。ラベル並べ替えも `GRAND_TOTAL` を返すため、各並べ替えモードを区別するには `getIsSortByLabels()` を使用します。
- `isSimpleSort()` は、新しいフィールドでは `true` を返し、`sortBy` メソッドを適用した後も `true` のままです。
Java では、列挙型に対応するゲッターは基となる整数定数を返します。`SortOrder.ASCENDING` は `0`、`DESCENDING` は `1`、`NATURAL` は `2` であり、`PivotLineType.REGULAR` は `0`、`SUBTOTAL` は `1`、`GRAND_TOTAL` は `2` です。以下の例で出力される数値は、これらの定数に対応します。
この設定はピボットテーブルに保存され、ワークブックを保存して再読み込みしても保持されます。

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **関連記事**
- [ピボットテーブルでピボットフィールドをグループ化する](/cells/ja/java/group-pivot-fields-in-the-pivot-table/)
- [ピボットフィールド項目の個別グループ化](/cells/ja/java/discrete-group-pivot-fields/)
- [ピボットテーブルでトップ 10 の表示またはフィルター](/cells/ja/java/top-10-show-or-filter-in-pivot-table/)
- [ピボットフィールド項目の展開と折りたたみ](/cells/ja/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}