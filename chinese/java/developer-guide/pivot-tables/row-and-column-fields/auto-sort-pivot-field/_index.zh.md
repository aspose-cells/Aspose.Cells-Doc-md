---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何使用 Aspose.Cells for Java 在 Excel 数据透视表中按标签、数据字段的总计值或选定行或列的值自动排序数据透视字段，以及如何读取自动排序设置。
keywords: Aspose.Cells, Java, 数据透视表, 自动排序, PivotField, sortBy, SortOrder, SortSetting, 总计值, Excel 数据透视表
type: docs
weight: 110
url: /zh/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段中的各项按源顺序排列。Aspose.Cells 可通过 `PivotField.sortBy` 方法自动对数据透视字段中的各项进行排序，这些方法对应 Excel `PivotTable` 的 **AutoSort** 选项：
- `PivotField.sortBy(SortOrder)` 按各项的标题排序，即按标签排序。
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` 根据数据字段的值对各项进行排序。将 `null` 作为 `cellName` 参数传入，可按总计值对各项进行排名；也可以传入值列或值行中单元格的名称，仅按所选列或行对各项进行排名。
- `PivotField.getSortSetting()` 以 `PivotFieldSortSetting` 对象的形式返回已应用的自动排序配置。
`fieldSortedBy` 参数是一个从零开始的数据字段索引，指向用于对各项进行排名的数据字段。因此，`0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 包含 `ASCENDING`、`DESCENDING` 和 `NATURAL` 三种值，其中 `NATURAL` 会使各项保持源顺序。
应用排序后，请调用 `PivotTable.calculateData()`，以使呈现的 `PivotTable` 区域反映各项的新顺序。字段自身的 `PivotField.getPivotItems()` 集合仍保持源顺序；只有呈现的行和列会重新排序，因此以下示例读取数据透视表区域中呈现的单元格。

{{% alert color="primary" %}}
`PivotField.isAutoSort()`、`PivotField.isAscendSort()`、`PivotField.getAutoSortField()` 和 `PivotField.getNonAutoSortDefault()` 已弃用。双参数 `sortBy(SortOrder, int)` 重载和四参数 `sortBy(SortOrder, int, PivotLineType, String)` 重载也已弃用。请改用单参数和三参数 `sortBy` 方法，并结合 `PivotField.getSortSetting()` 使用。
{{% /alert %}}

## **可能的使用场景**
- 如果 `PivotTable` 按源顺序列出区域，往往难以浏览。按标签以字母顺序对行字段进行排序，可以获得稳定、可预测的顺序。
- 销售报告在业绩最佳的项排在最前时最易于阅读。按数据字段的总计值以降序排列行字段，会将总计值最高的项移到顶部。
- 当 `PivotTable` 将字段放在列区域时，通常只需关注某一行的排名，例如单个季度或单个区域的数值。按选定的行或列排序，会根据该特定行或列的值对各项进行排名，而不是根据总计值。
- 重新打开已保存工作簿的工作流可以通过 `PivotField.getSortSetting()` 验证现有的自动排序配置，而无需重新应用排序。

## **按标签排序**
`PivotField.sortBy(SortOrder)` 根据数据透视字段中各项的标题进行排序。应用于行字段时，调用 `PivotTable.calculateData()` 后，行标签将按字母升序显示。
示例数据包含三个区域，其源顺序并非按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.getPivotTables().add("=A1:C7", 1, 4)` 创建示例 `PivotTable`，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
4. 对该行字段调用 `regionField.sortBy(SortOrder.ASCENDING)`。
5. 再次调用 `pivotTable.calculateData()` 并读取呈现的行标签。
6. 将工作簿保存为 `outputAutoSortByLabel.xlsx`。
呈现的行将从源顺序 `West`、`East`、`North` 变为如下所示的字母顺序。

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
如果字段已经具有基于值的自动排序配置，单参数 `sortBy(SortOrder)` 调用只会更改该配置的方向，不会将字段切换回按标签排序。请检查 `PivotField.getSortSetting().getIsSortByLabels()`，以确认当前启用的模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` 根据数据字段的值（而非各项的标题）对数据透视字段中的各项进行排名。当 `cellName` 为 `null` 时，将根据 `fieldSortedBy` 所标识的数据字段的总计值对各项进行排名。
按示例数据计算得出的区域总计值为：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计值降序排序会将 `North` 移到顶部。
使用以下步骤按总计值对行字段进行排序：
1. 创建相同的示例 `PivotTable`，其中 `region` 位于行区域，`sales` 是唯一的数据字段。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.DESCENDING, 0, null)`，按索引为 `0` 的数据字段的总计值对各区域进行排名。
4. 再次调用 `pivotTable.calculateData()` 并读取呈现的行标签。
5. 将工作簿保存为 `outputAutoSortByGrandTotal.xlsx`。
呈现的行将从 `West`、`East`、`North` 变为如下排名。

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

## **按选定的行或列排序**
同一个三参数重载在 `cellName` 指定选定列或行中的某个单元格时，会根据该选定列或行的值对各项进行排名。对于行字段，可以使用值列中的任意单元格进行排序，无论该单元格是主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会将该单元格解析为对应列；对于列字段，同样可以使用值行中的任意单元格。示例使用总计单元格。位于值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格）会抛出 `IllegalArgumentException`。
本例将 `quarter` 放在列区域。呈现的数据透视表区域起始于单元格 `E2`，因此季度标题位于第 `3` 行，区域行占用第 `4` 至 `6` 行，总计行是第 `7` 行。`G` 列包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定的列对行字段进行排序：
1. 创建示例 `PivotTable`，其中 `region` 位于行区域，`quarter` 位于列区域，`sales` 位于数据区域。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")`，按 `Q2` 列的值对各区域进行排名。
4. 再次调用 `pivotTable.calculateData()` 并读取呈现的行标签。
5. 将工作簿保存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 列中的值分别为 `East`：`60`、`North`：`50` 和 `West`：`20`，因此按降序排序后顺序如下。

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

列字段的排序方式相同，只是此时选定单元格标识的是行。总计列是 `H` 列，`West` 位于第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中，`Q1` 的值为 `40`，`Q2` 的值为 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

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

## **获取自动排序设置**
`PivotField.getSortSetting()` 以 `PivotFieldSortSetting` 对象的形式返回当前应用于字段的自动排序配置。其成员说明字段的排序方式：
- `getSortType()` 返回 `SortOrder` 排序方向，例如 `ASCENDING` 或 `DESCENDING`。对于新字段，该方法返回 `NATURAL`，表示各项保持源顺序。
- `isSortByLabels()` 在按各项标题排序时返回 `true`。
- `getSortBy()` 返回用于根据其值对各项进行排名的数据字段索引（从零开始），或者在字段按标签排序时返回 `-1`。
- `getCell()` 返回标识选定值列或行的单元格名称，或者在按标签排序和按总计值排序时返回 `null`。
- `getLineTypeSortedBy()` 在按总计值对各项进行排名时返回 `GRAND_TOTAL`，在按选定的行或列进行排名时返回 `REGULAR`。按标签排序时也会返回 `GRAND_TOTAL`，因此应使用 `getIsSortByLabels()` 成员区分这些模式。
- `isSimpleSort()` 对新字段返回 `true`，并在应用 `sortBy` 方法后仍保持为 `true`。
在 Java 中，返回枚举值的方法会返回底层整数常量：`SortOrder.ASCENDING` 为 `0`，`DESCENDING` 为 `1`，`NATURAL` 为 `2`；`PivotLineType.REGULAR` 为 `0`，`SUBTOTAL` 为 `1`，`GRAND_TOTAL` 为 `2`。下方示例中打印的数字对应这些常量。
该配置随 `PivotTable` 一起存储，并在保存和重新加载工作簿后仍然保留。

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

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/java/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/java/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}