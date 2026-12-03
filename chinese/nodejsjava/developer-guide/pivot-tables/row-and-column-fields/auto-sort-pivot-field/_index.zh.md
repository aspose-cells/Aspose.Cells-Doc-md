---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何使用 Aspose.Cells for Node.js via Java 在 Excel 数据透视表中按标签、数据字段的总计或选定行或列的值自动排序数据透视字段，以及如何读回自动排序设置。
keywords: Aspose.Cells, Node.js via Java, 数据透视表, 自动排序, PivotField, sortBy, SortOrder, getSortSetting, 总计, JavaScript, Excel 数据透视表
type: docs
weight: 110
url: /zh/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段按源顺序排列其项。Aspose.Cells 可通过 `PivotField.sortBy` 方法自动对数据透视字段的项进行排序；这些方法对应于 Excel 数据透视表中的 **AutoSort** 选项：
- `PivotField.sortBy(SortOrder)` 按项标题排序，即标签排序。
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` 按数据字段的值对项进行排名。将 `null` 作为 `cellName` 参数传入，可按总计对项进行排名；也可以传入值列或值行中单元格的名称，仅按所选列或行对项进行排名。
- `PivotField.getSortSetting()` 以 `PivotFieldSortSetting` 对象的形式读回已应用的自动排序配置。
`fieldSortedBy` 参数是用于对项进行排名的数据字段的零基索引，因此 `0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 提供 `ASCENDING`、`DESCENDING` 和 `NATURAL`，其中 `NATURAL` 会使项保持源顺序。
应用排序后，调用 `pivotTable.calculateData()`，使呈现的数据透视表区域反映新的项顺序。字段自身的 `getPivotItems()` 集合仍保持源顺序；只有呈现的行和列会重新排序，因此以下示例读取数据透视表区域中呈现的单元格。

{{% alert color="primary" %}}
`PivotField.isAutoSort()`、`PivotField.isAscendSort()`、`PivotField.getAutoSortField()` 和 `PivotField.getNonAutoSortDefault()` 已弃用。双参数 `sortBy(SortOrder, int)` 重载和四参数 `sortBy(SortOrder, int, PivotLineType, String)` 重载也已弃用。请改用单参数和三参数 `sortBy` 方法，并结合 `PivotField.getSortSetting()`。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出地区的数据透视表难以浏览。按标签对行字段进行字母排序，可以得到稳定、可预测的顺序。
- 当表现最佳的项排在最前面时，销售报告最易于阅读。按数据字段的总计对行字段进行降序排序，会将总计最高的项移至顶部。
- 当数据透视表将字段放在列区域时，需要关注的排名通常只与某一行有关，例如单个季度或单个地区的数值。按选定行或列排序，会根据该特定行或列的值对项进行排名，而不是按总计排序。
- 重新打开已保存工作簿的工作流可以通过 `PivotField.getSortSetting()` 验证现有的自动排序配置，无需重新应用排序。

## **按标签排序**
`PivotField.sortBy(SortOrder)` 根据项标题对数据透视字段的项进行排序。应用于行字段时，调用 `pivotTable.calculateData()` 后，行标签按字母升序显示。
示例数据包含三个地区，其源顺序并非按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.getPivotTables().add("=A1:C7", 1, 4)` 创建示例 `PivotTable`，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.calculateData()`，以便生成数据透视表主体。
4. 对行字段调用 `regionField.sortBy(SortOrder.ASCENDING)`。
5. 再次调用 `pivotTable.calculateData()` 并读取呈现的行标签。
6. 将工作簿另存为 `outputAutoSortByLabel.xlsx`。
呈现的行从源顺序 `West`、`East`、`North` 变为如下字母顺序。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
如果该字段已包含基于值的自动排序配置，单参数 `sortBy(SortOrder)` 调用只会更改该配置的排序方向；不会将字段切回标签排序。检查 `PivotField.getSortSetting().getIsSortByLabels()` 以确认当前使用的模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` 根据数据字段的值（而不是项标题）对数据透视字段的项进行排名。当 `cellName` 为 `null` 时，项按 `fieldSortedBy` 所标识的数据字段的总计进行排名。
示例数据得出的地区总计为：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计降序排序会将 `North` 移至顶部。
使用以下步骤按总计对行字段进行排序：
1. 创建相同的示例 `PivotTable`，将 `region` 放在行区域，并将 `sales` 作为唯一的数据字段。
2. 调用一次 `pivotTable.calculateData()`，以便生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.DESCENDING, 0, null)`，使索引为 `0` 的数据字段按总计对各地区进行排名。
4. 再次调用 `pivotTable.calculateData()` 并读取呈现的行标签。
5. 将工作簿另存为 `outputAutoSortByGrandTotal.xlsx`。
呈现的行从 `West`、`East`、`North` 变为以下排名顺序。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **按选定的行或列排序**
当 `cellName` 指定某个选定列或行中的单元格时，同一三参数重载会根据该列或行的值对项进行排名。对于行字段，值列中的任意单元格都适用，无论是主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会将该单元格解析到其所属列；对于列字段的值行也是如此。示例使用总计单元格。位于值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格）会引发 `IllegalArgumentException`。
本示例将 `quarter` 放在列区域。已呈现的数据透视表的起始单元格为 `E2`，因此季度标题位于第 `3` 行，地区行位于第 `4` 至 `6` 行，总计行位于第 `7` 行。第 `G` 列包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定列对行字段进行排序：
1. 创建示例 `PivotTable`，将 `region` 放在行区域，将 `quarter` 放在列区域，并将 `sales` 放在数据区域。
2. 调用一次 `pivotTable.calculateData()`，以便生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")`，按 `Q2` 列的值对各地区进行排名。
4. 再次调用 `pivotTable.calculateData()` 并读取呈现的行标签。
5. 将工作簿另存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 列的值为：`East` 为 `60`，`North` 为 `50`，`West` 为 `20`，因此降序排序会得到以下顺序。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

列字段的排序方式相同，只是选定单元格标识的是行。总计列为第 `H` 列，`West` 行为第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中的值为 `Q1`：`40` 和 `Q2`：`20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **获取自动排序设置**
`PivotField.getSortSetting()` 以 `PivotFieldSortSetting` 对象的形式返回当前应用于该字段的自动排序配置。其方法会报告该字段的排序方式：
- `getSortType()` 返回排序方向：`0` 表示 `SortOrder.ASCENDING`，`1` 表示 `SortOrder.DESCENDING`，`2` 表示 `SortOrder.NATURAL`，后者会使项保持源顺序。新字段返回 `2`。
- `isSortByLabels()` 在项按其标题排序时返回 `true`。
- `getSortBy()` 返回对项进行排名的数据字段的零基索引；如果字段按标签排序，则返回 `-1`。
- `getCell()` 返回标识选定值列或行的单元格名称；对于标签排序和总计排序，返回 `null`。
- `getLineTypeSortedBy()` 在项按总计排名时返回 `2`（`PivotLineType.GRAND_TOTAL`），在项按选定行或列排名时返回 `0`（`PivotLineType.REGULAR`）。标签排序也返回 `2`，因此需使用 `isSortByLabels()` 区分这些模式。
- `isSimpleSort()` 对新字段返回 `true`，并且在应用 `sortBy` 方法后仍保持 `true`。
该配置随 `PivotTable` 一起存储，保存并重新加载工作簿后仍然保留。

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **相关文章**
- [在数据透视表中对数据透视字段进行分组](/cells/zh/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/nodejs-java/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}