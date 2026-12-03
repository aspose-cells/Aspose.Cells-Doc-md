---
title: 自动排序数据透视字段
linktitle: 自动排序数据透视字段
description: 了解如何在 Excel 数据透视表中按标签、按数据字段的总计值或按选定行或列的值自动排序数据透视字段，并了解如何通过 Aspose.Cells for Node.js via C++ 读取自动排序设置。
keywords: Aspose.Cells, Node.js via C++, 数据透视表, 自动排序, PivotField, sortBy, SortOrder, PivotFieldSortSetting, 总计, JavaScript, Excel 数据透视表
type: docs
weight: 110
url: /zh/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
默认情况下，数据透视字段的项保持源顺序。Aspose.Cells 可通过 `PivotField.sortBy` 方法自动排序数据透视字段的项，这些方法对应 Excel 数据透视表的 **自动排序** 选项：
- `PivotField.sortBy(SortOrder)` 根据各项的标题进行排序，即按标签排序。
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` 根据数据字段的值对项进行排名。将 `null` 作为 `cellName` 参数传入，以按总计值对项进行排名；或者传入值列或值行内单元格的名称，以仅按该选定列或行对项进行排名。
- `PivotField.getSortSetting()` 读取已应用的自动排序配置，并以 `PivotFieldSortSetting` 对象返回。
`fieldSortedBy` 参数是一个从零开始的数据字段索引，该数据字段的值用于对项进行排名，因此 `0` 表示数据区域中的第一个字段，`1` 表示第二个字段。`SortOrder` 提供 `Ascending`、`Descending` 和 `Natural`，其中 `Natural` 会使项保持源顺序。
应用排序后，调用 `pivotTable.calculateData()`，以使呈现的数据透视表区域反映新的项顺序。字段自身的 `pivotField.getPivotItems()` 集合仍保持源顺序；仅呈现的行和列会重新排序，因此以下示例读取的是数据透视表区域中呈现的单元格。

{{% alert color="primary" %}}
`PivotField.isAutoSort`、`PivotField.isAscendSort`、`PivotField.autoSortField` 和 `PivotField.nonAutoSortDefault` 已弃用。双参数 `sortBy(SortOrder, number)` 重载和四参数 `sortBy(SortOrder, number, PivotLineType, string)` 重载也已弃用。请改用单参数和三参数的 `sortBy` 方法，并结合 `PivotField.getSortSetting()` 使用。
{{% /alert %}}

## **可能的使用场景**
- 按源顺序列出各区域的数据透视表不便于浏览。按标签以字母顺序对行字段进行排序，可以得到稳定、可预测的顺序。
- 当表现最佳的项排在最前面时，销售报告最易于阅读。按数据字段的总计值对行字段进行降序排序，会将最高总计值移至顶部。
- 当数据透视表将字段放在列区域时，通常只需关注某一行的排名，例如单个季度或单个区域的数值。按选定行或列排序会根据该特定行或列的值对项进行排名，而不是根据总计值。
- 重新打开已保存工作簿的工作流可以通过 `PivotField.getSortSetting()` 验证现有的自动排序配置，而无需重新应用排序。

## **按标签排序**
`PivotField.sortBy(SortOrder)` 根据数据透视字段中各项的标题进行排序。应用于行字段时，调用 `pivotTable.calculateData()` 后，行标签按字母升序显示。
示例数据包含三个区域，其源顺序并非按字母顺序排列：`West`、`East` 和 `North`。`sales` 列是唯一的数据字段。
使用以下步骤按标签对行字段进行排序：
1. 使用 `worksheet.getPivotTables().add("=A1:C7", 1, 4)` 创建示例数据透视表，并直接使用返回的 `PivotTable`。
2. 将 `region` 添加到行区域，并将 `sales` 添加到数据区域。
3. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
4. 对行字段调用 `regionField.sortBy(SortOrder.Ascending)`。
5. 再次调用 `pivotTable.calculateData()`，并读取呈现的行标签。
6. 将工作簿保存为 `outputAutoSortByLabel.xlsx`。
呈现的行将从源顺序 `West`、`East`、`North` 变为如下字母顺序。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
如果该字段已具有基于值的自动排序配置，调用单参数 `sortBy(SortOrder)` 只会更改该配置的排序方向，并不会将字段切换回按标签排序。请检查 `PivotField.getSortSetting().getIsSortByLabels()`，以确认当前使用的模式。
{{% /alert %}}

## **按数据字段的总计排序**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` 根据数据字段的值而非标题对数据透视字段的项进行排名。当 `cellName` 为 `null` 时，项按 `fieldSortedBy` 所标识数据字段的总计值进行排名。
根据示例数据，各区域总计值如下：`West` 为 `60`，`East` 为 `70`，`North` 为 `80`。因此，按总计值降序排序会将 `North` 移至顶部。
使用以下步骤按总计值对行字段进行排序：
1. 创建相同的示例数据透视表，将 `region` 放在行区域中，并将 `sales` 作为唯一的数据字段。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.Descending, 0, null)`，使用索引为 `0` 的数据字段的总计值对各区域进行排名。
4. 再次调用 `pivotTable.calculateData()`，并读取呈现的行标签。
5. 将工作簿保存为 `outputAutoSortByGrandTotal.xlsx`。
呈现的行将从 `West`、`East`、`North` 变为以下排名顺序。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **按选定的行或列排序**
当 `cellName` 指定选定列或行中的单元格时，同一个三参数重载会根据该列或行的值对项进行排名。对于行字段，可以使用值列中的任意单元格，无论是主体单元格、总计单元格还是列标题单元格，因为 Aspose.Cells 会将该单元格解析到其所在列；对于列字段的值行也同理。示例使用总计单元格。值列之外的单元格（例如行标签单元格或数据透视表区域之外的单元格）会引发超出范围的错误。
本示例将 `quarter` 放在列区域中。呈现的数据透视表起始单元格为 `E2`，因此季度标题位于第 `3` 行，区域所在行是第 `4` 至 `6` 行，总计位于第 `7` 行。`G` 列包含 `Q2` 值，因此 `G7` 是 `Q2` 列的总计单元格。
使用以下步骤按选定列对行字段进行排序：
1. 创建示例数据透视表，将 `region` 放在行区域中，将 `quarter` 放在列区域中，并将 `sales` 放在数据区域中。
2. 调用一次 `pivotTable.calculateData()`，以生成数据透视表主体。
3. 调用 `regionField.sortBy(SortOrder.Descending, 0, "G7")`，按 `Q2` 列的值对区域进行排名。
4. 再次调用 `pivotTable.calculateData()`，并读取呈现的行标签。
5. 将工作簿保存为 `outputAutoSortBySelectedColumn.xlsx`。
`Q2` 的值如下：`East` 为 `60`，`North` 为 `50`，`West` 为 `20`，因此降序排序会生成如下顺序。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

列字段的排序方式相同，只是选定单元格标识的是某一行。总计列是 `H` 列，`West` 行是第 `4` 行，因此 `H4` 是 `West` 行的总计单元格。`West` 行中，`Q1` 的值为 `40`，`Q2` 的值为 `20`，因此按该行降序排序会将 `Q1` 排在 `Q2` 之前。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **获取自动排序设置**
数据透视字段的 `sortSetting` 属性（也可通过 `getSortSetting()` 方法获取）返回当前应用于该字段的自动排序配置，返回类型为 `PivotFieldSortSetting`。其成员说明了该字段的排序方式：
- `sortType` 返回排序方向：`0` 表示 `Ascending`，`1` 表示 `Descending`，`2` 表示使项保持源顺序的 `Natural`。新字段返回 `2`。
- 当项按其标题排序时，`isSortByLabels` 返回 `true`。
- `sortBy` 返回用于对项进行排名的数据字段的从零开始索引；当字段按标签排序时返回 `-1`。
- `cell` 返回用于标识选定值列或行的单元格名称；对于标签排序和总计排序，返回空字符串（`""`），因此下面的 `cell == null` 检查会输出 `false`。
- 当项按总计值排名时，`lineTypeSortedBy` 返回 `2`（`GrandTotal`）；当项按选定行或列排名时，返回 `0`（`Regular`）。标签排序同样返回 `2`，因此应通过 `isSortByLabels` 区分这些模式。
- 对于新字段，`isSimpleSort` 返回 `true`，并且在应用 `sortBy` 方法后仍保持为 `true`。
该配置与数据透视表一并存储，在保存并重新加载工作簿后仍然保留。

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **相关文章**
- [对数据透视表中的数据透视字段进行分组](/cells/zh/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/nodejs-cpp/discrete-group-pivot-fields/)
- [在数据透视表中显示或筛选前 10 项](/cells/zh/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [展开和折叠数据透视字段项](/cells/zh/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}