---
title: 手动排序数据透视字段
linktitle: 手动排序数据透视字段
description: 在 Aspose.Cells for JavaScript via C++ 中手动排序数据透视字段项，使用相对移动、绝对位置、项交换以及父节点移动。
keywords: Aspose.Cells, JavaScript via C++, 数据透视表, 数据透视字段, 手动排序, 数据透视项, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /zh/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **简介**
Microsoft Excel 允许用户将数据透视字段的项拖动至任意位置。得到的自定义顺序可能既不同于源数据的顺序，也不同于字母顺序。
Aspose.Cells for JavaScript via C++ 26.11 提供了多种当前 API 用于建立手动项顺序：
- `PivotItem.move(int offset)` 通过相对位置的偏移量将项向上或向下移动。
- `PivotItem.position` 获取或设置项在其字段内的零基位置。
- `PivotItemCollection.swapItem(int index1, int index2)` 交换两个项在当前的位置。
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` 在行或列区域的多个字段嵌套时，将项在其父节点内移动。
字段项通过字段的 `pivotItems` 集合访问。例如，`productField.pivotItems.get("cherry")` 返回 `product` 字段的 `cherry` 项。
只要字段未自动排序，手动顺序即被保留。更改项顺序会更新数据透视表的项集合。调用 `pivotTable.calculateData()` 后，呈现出的数据透视表行会显示新顺序。

{{% alert color="primary" %}}
以下成员已废弃，不能在新代码中使用：
- `PivotItem.positionInSameParentNode` 已废弃。请使用 `pivotTable.moveItem(PivotFieldType, string[], bool, int)` 在父节点内移动项。
- `PivotItem.move(int offset, bool isSameParent)` 已废弃。请使用单参数的 `PivotItem.move(int)` 完成所有其他移动，使用 `pivotTable.moveItem(...)` 完成在父节点内的移动。
- `PivotItem.index` 已废弃。请使用 `PivotItem.position`。
- `PivotItemCollection.changeitemsOrder(int, int)` 已废弃。请使用 `PivotItemCollection.swapItem`。
{{% /alert %}}

## **可能的使用场景**
- 状态或优先级字段在业务顺序（例如 **高、中、低**）下阅读最佳，该顺序既不是字母顺序也不是源数据顺序。
- 报表必须遵循固定的公司顺序，如销售地区或财年月份顺序。
- 仅有一个项位置错误，例如新项应位于顶部或末尾，移动该项比对整个字段排序更高效。
- 两个字段嵌套在行区域，内部字段的项需要在外部某个组内部拥有不同的顺序。

## **通过相对偏移移动项**
`PivotItem.move(int offset)` 根据相对于当前所在位置的偏移量改变项的位置：
- 负偏移向上移动项。
- 正偏移向下移动项。
- `0` 偏移保持项在原位置。
- 如果偏移会将项移动超出首位或末位，项将在该边界停止，而不会抛出异常。
所有示例均使用以下源数据。每个示例都是一个独立的完整程序，使用 Aspose.Cells for JavaScript via C++ 库，重新创建源数据，创建自己的工作簿和数据透视表，且不依赖其他示例。
| 行 | 列 A | 列 B | 列 C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
使用以下步骤按相对偏移移动项：
1. 创建工作簿并将单元格 `A1:C6` 填入上述示例数据。
2. 直接通过 `ws.pivotTables.add("=A1:C6", 1, 4)` 的返回值创建一个 `PivotTable` 变量。
3. 使用 `addFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后调用 `pivotTable.calculateData()`。
4. 通过 `pivotTable.rowFields.get(0)` 获取 `product` 字段。
5. 使用 `productField.pivotItems.get("cherry").move(-4)` 将 `cherry` 移动到顶部。
6. 使用 `productField.pivotItems.get("banana").move(2)` 将 `banana` 向下移动两个位置。
7. 再次调用 `pivotTable.calculateData()`，并从数据透视表区域读取呈现后的行标签。
8. 打印呈现的标签以及 `productField.pivotItems.get("banana").position`。
9. 将工作簿保存为 `outputManualSortByMove.xlsx`。
呈现后的项顺序为 `cherry apple carrot potato banana`。`banana` 的零基位置为 `4`。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Move Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Move Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using move - a negative offset moves the item up
                const productField = pivotTable.rowFields.get(0);
                productField.pivotItems.get("cherry").move(-4);
                productField.pivotItems.get("banana").move(2);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                const bananaPos = productField.pivotItems.get("banana").position;
                console.log(trimmedLabels); // This prints: cherry apple carrot potato banana
                console.log(bananaPos); // This prints: 4
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                    <p>Banana position: ${bananaPos}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByMove.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **设置项的绝对位置**
`PivotItem.position` 是一个零基的整数属性，可获取或设置项在其字段中所有项中的位置。给定一个位置会将项移动到该位置，旧位置与新位置之间的项会各自移动一个位置。
小于 `0` 的值视为第一位。超出最后有效位置的值视为最后一位。
`PivotField.Items` 和 `PivotField.OriginalItems` 未通过 JavaScript via C++ 的 WebAssembly 绑定进行填充。当前项顺序直接从字段的 `pivotItems` 集合读取：遍历 `pivotItems.count` 项并获取每个 `pivotItems.get(i).name`。若要将当前顺序与源数据顺序进行比较，请在第一次手动移动前捕获这些名称。
使用以下步骤设置绝对项位置：
1. 创建工作簿，填充通用示例数据，并创建数据透视表。
2. 使用 `addFieldToArea` 将 `product` 添加到行区域，将 `amount` 添加到数据区域，然后计算数据透视表。
3. 获取 `product` 字段及其 `cherry` 项。
4. 读取并打印 `cherry` 的初始位置，结果为 `4`。
5. 赋值 `cherry.position = 0`。
6. 赋值 `productField.pivotItems.get("apple").position = 4`。
7. 调用 `pivotTable.calculateData()`。
8. 打印当前项顺序以及原始源顺序。
9. 打印 `cherry` 的最终位置。
10. 将工作簿保存为 `outputManualSortByPosition.xlsx`。
当前项顺序为 `cherry banana carrot potato apple`。原始源顺序仍为 `apple banana carrot potato cherry`，`cherry` 的最终位置为 `0`。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Position Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Position Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const productField = pivotTable.rowFields.get(0);
                // The item captions in their current order - the collection itself
                // is reordered by a manual sort
                const order = () => {
                    const names = [];
                    for (let i = 0; i < productField.pivotItems.count; i++) {
                        names.push(productField.pivotItems.get(i).name);
                    }
                    return names.join(" ");
                };
                const originalOrder = order();
                const cherry = productField.pivotItems.get("cherry");
                console.log(cherry.position); // This prints: 4
                // Manual reordering by setting the positions
                cherry.position = 0;
                productField.pivotItems.get("apple").position = 4;
                pivotTable.calculateData();
                const newOrder = order();
                console.log(newOrder); // This prints: cherry banana carrot potato apple
                console.log(originalOrder); // This prints: apple banana carrot potato cherry
                console.log(cherry.position); // This prints: 0
                document.getElementById('result').innerHTML = `
                    <p>Current item order: ${newOrder}</p>
                    <p>Original source order: ${originalOrder}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByPosition.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **交换两个项**
`PivotItemCollection.swapItem(int index1, int index2)` 在一次调用中交换两个项。它是 `SwapItem` 唯一的重载。
两个参数都是字段当前顺序中的零基位置。它们不指向原始源数据中的索引。超出集合范围的索引会导致普通 `Error`。提供相同索引两次会保持顺序不变。
使用以下步骤交换数据透视项：
1. 创建工作簿，填充通用示例数据，并创建包含行区域 `product` 和数据区域 `amount` 的数据透视表。
2. 计算数据透视表并获取 `productField.pivotItems`，其类型为 `PivotItemCollection`。
3. 交换位置 `0` 与 `4`。
4. 交换位置 `1` 与 `3`。
5. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
6. 打印呈现的标签。
7. 将工作簿保存为 `outputManualSortBySwap.xlsx`。
最终呈现顺序为 `cherry potato carrot banana apple`。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Swap Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Swap Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using swapItem - the arguments are positions in the
                // current order of the field
                const productField = pivotTable.rowFields.get(0);
                const items = productField.pivotItems;
                items.swapItem(0, 4);
                items.swapItem(1, 3);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                console.log(trimmedLabels); // This prints: cherry potato carrot banana apple
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortBySwap.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **在父节点内部移动项**
当多个字段嵌套在行或列区域时，内部字段的每个项都隶属于显示在其上方的父项。`PivotItem.move` 与 `PivotItem.position` 计数跨越字段所有项的位次，无论父节点如何。因此，偏移量为 `1` 可能会跳过属于另一个节点的项。
使用 `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` 可在父节点内部对项进行排序：
- `region` 标识字段所在区域，可为 `AsposeCells.PivotFieldType.Row` 或 `AsposeCells.PivotFieldType.Column`。
- `nodes` 是从外部项到被移动项的标题路径。
- 例如路径 `fruit`, `cherry` 标识位于 `fruit` 节点下的 `cherry` 项。
- 包含单个标题的路径定位外部字段的项。
- 当 `absolute` 为 `true` 时，`offset` 表示在节点内的目标位置：`0` 为首位，负值表示最后位，超出最后同级项则停在最后。
- 当 `absolute` 为 `false` 时，`offset` 为相对位移数，负值向上移动。
- 项永远不会离开其父节点。
- 超出首位或末位的偏移或目标位置会在该边界停止。
- 若路径未能定位到指定字段的项，顺序保持不变。
`pivotTable.moveItem` 是此方法唯一的重载。
使用以下步骤在嵌套的行字段节点中重新排序项：
1. 创建工作簿并在 `A1:C6` 填入通用示例数据。
2. 使用 `ws.pivotTables.add("=A1:C6", 1, 4)` 创建数据透视表。
3. 使用 `addFieldToArea` 将 `category` 与 `product` 依次添加到行区域，并将 `amount` 添加到数据区域。
4. 调用 `pivotTable.calculateData()`。
5. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)` 将 `cherry` 移动到 `fruit` 节点内部的首位。
6. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)` 将 `potato` 在 `vegetable` 节点内上移一个位置。
7. 使用 `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)` 将外层的 `vegetable` 节点本身移动到顶部。
8. 调用 `pivotTable.calculateData()` 并读取呈现的行标签。
9. 打印呈现的标签。
10. 将工作簿保存为 `outputManualSortInNode.xlsx`。
11. 使用 `new Workbook(outputData)` 重新加载保存的字节，获取重新加载的工作簿。
12. 通过 `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)` 获取重新加载的数据透视表，调用 `calculateData()`，再次读取标签并打印，以演示手动顺序在保存与重新加载后仍然保留。
重新加载前后的呈现标签序列为 `vegetable potato carrot fruit cherry apple banana`。

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort In Node Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort In Node Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table - the product field is nested under the
                // category field
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual item moves within the row field hierarchy
                pivotTable.moveItem(PivotFieldType.Row, ["fruit", "cherry"], true, 0);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable", "potato"], false, -1);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable"], true, 0);
                pivotTable.calculateData();
                // Read the rendered row labels
                const t = pivotTable.tableRange1;
                let labels = "";
                for (let row = t.startRow + 1; row < t.endRow; row++) {
                    labels += cells.get(row, t.startColumn).stringValue + " ";
                }
                console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${labels.trim()}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortInNode.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
                // Reload the saved data and verify that the ordering persisted
                const reloadedWorkbook = new Workbook(outputData);
                const reloadedPivot = reloadedWorkbook.worksheets.get(0).pivotTables.get(0);
                reloadedPivot.calculateData();
                const rt = reloadedPivot.tableRange1;
                let reloadedLabels = "";
                for (let row = rt.startRow + 1; row < rt.endRow; row++) {
                    reloadedLabels += reloadedWorkbook.worksheets.get(0).cells.get(row, rt.startColumn).stringValue + " ";
                }
                console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML += `
                    <p>Labels after reload: ${reloadedLabels.trim()}</p>
                `;
            });
        </script>
    </body>
</html>
```

{{% alert color="primary" %}}
手动顺序仅在字段未自动排序时生效。调用 `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` 或 `PivotField.sortBy(AsposeCells.SortOrder.Descending)` 会覆盖手动顺序。调用 `PivotField.sortBy(AsposeCells.SortOrder.Natural)` 则切换回手动顺序。
列字段使用与行字段相同的 `pivotTable.moveItem` 调用。例如，`pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` 将 `Q2` 移动到其前面的项之前。
{{% /alert %}}

## **相关文章**
- [自动排序数据透视字段](/cells/zh/javascript-cpp/auto-sort-pivot-field/)
- [在数据透视表中分组数据透视字段](/cells/zh/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [数据透视字段项的离散分组](/cells/zh/javascript-cpp/discrete-group-pivot-fields/)
- [展开和折叠数据透视字段项](/cells/zh/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}