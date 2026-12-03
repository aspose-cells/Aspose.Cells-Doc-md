---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Ручная сортировка элементов поля PivotTable в Aspose.Cells for JavaScript via C++ с использованием относительных перемещений, абсолютных позиций, обмена элементами и перемещений внутри родительского узла
keywords: Aspose.Cells, JavaScript via C++, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ru/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля PivotTable в любую позицию. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for JavaScript via C++ 26.11 предоставляет несколько текущих API для создания ручного порядка элементов:
- `PivotItem.move(int offset)` перемещает элемент вверх или вниз на относительное количество позиций.
- `PivotItem.position` получает или задаёт нулевая-базовую позицию элемента в его поле.
- `PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементы поля доступны через коллекцию `pivotItems` самого поля. Например, `productField.pivotItems.get("cherry")` возвращает элемент `cherry` поля `product`.
Ручной порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов PivotTable. Отображаемые строки PivotTable показывают новый порядок после вызова `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.positionInSameParentNode` устарел. Используйте `pivotTable.moveItem(PivotFieldType, string[], bool, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.move(int offset, bool isSameParent)` устарел. Используйте одноаргументный `PivotItem.move(int)` для всех остальных перемещений и `pivotTable.moveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.index` устарел. Используйте `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` устарел. Используйте `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше читается в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчёт должен следовать фиксированной последовательности компании, такой как территории продаж или месяцы в финансовом году.
- Только один элемент находится не на месте, например новый элемент, который должен быть в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.move(int offset)` меняет позицию элемента относительно его текущего положения:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на месте.
- Если смещение выводит элемент за первую или последнюю позицию, элемент останавливается на границе вместо выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример — самостоятельная полная программа, использующая библиотеку Aspose.Cells for JavaScript via C++, создающая исходные данные, собственную рабочую книгу и PivotTable, не зависящую от других примеров.
| Строка | Столбец A | Столбец B | Столбец C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Используйте следующие шаги для перемещения элементов на относительное смещение:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими примерными данными.
2. Создайте PivotTable, сразу же присвоив результат `ws.pivotTables.add("=A1:C6", 1, 4)` переменной типа `PivotTable`.
3. С помощью `addFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем вызовите `pivotTable.calculateData()`.
4. Получите поле `product` через `pivotTable.rowFields.get(0)`.
5. Переместите `cherry` в начало с помощью `productField.pivotItems.get("cherry").move(-4)`.
6. Переместите `banana` вниз на две позиции с помощью `productField.pivotItems.get("banana").move(2)`.
7. Снова вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк из диапазона PivotTable.
8. Выведите отображаемые подписи и `productField.pivotItems.get("banana").position`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов будет `cherry apple carrot potato banana`. Нулевая позиция `banana` равна `4`.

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

## **Установка абсолютной позиции элемента**
`PivotItem.position` — целочисленное свойство с поддержкой чтения/записи, представляющее нулевую позицию элемента среди всех элементов его поля. Присвоение позиции перемещает элемент в эту позицию, а элементы между старой и новой позициями смещаются на один.
Значение меньше `0` рассматривается как первая позиция. Значение, превышающее последнюю допустимую позицию, рассматривается как последняя позиция.
`PivotField.Items` и `PivotField.OriginalItems` не заполняются привязкой WebAssembly JavaScript via C++. Текущий порядок элементов читается напрямую из коллекции `pivotItems` поля: перебирайте `pivotItems.count` элементов и берите `name` каждого `pivotItems.get(i)`. Чтобы сравнить текущий порядок с порядком исходных данных, зафиксируйте имена до первого ручного перемещения.
Выполните следующие шаги для установки абсолютных позиций элементов:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте PivotTable.
2. С помощью `addFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем рассчитайте PivotTable.
3. Получите поле `product` и его элемент `cherry`.
4. Считайте и выведите начальную позицию `cherry`, которая равна `4`.
5. Присвойте `cherry.position = 0`.
6. Присвойте `productField.pivotItems.get("apple").position = 4`.
7. Вызовите `pivotTable.calculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите конечную позицию `cherry`.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов будет `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а конечная позиция `cherry` равна `0`.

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

## **Обмен двух элементов**
`PivotItemCollection.swapItem(int index1, int index2)` меняет два элемента местами одним вызовом. Это единственная перегрузка `SwapItem`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальных исходных данных. Индекс за пределами коллекции вызывает обычный `Error`. Указание одного и того же индекса дважды оставляет порядок без изменений.
Выполните следующие шаги для обмена элементами PivotTable:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте PivotTable с `product` в области строк и `amount` в области данных.
2. Рассчитайте PivotTable и получите `productField.pivotItems` как `PivotItemCollection`.
3. Поменяйте местами позиции `0` и `4`.
4. Поменяйте местами позиции `1` и `3`.
5. Вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк.
6. Выведите отображаемые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Итоговый отображаемый порядок будет `cherry potato carrot banana apple`.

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

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строк или столбцов, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому над ним. `PivotItem.move` и `PivotItem.position` считают позиции через все элементы поля, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и может быть `AsposeCells.PivotFieldType.Row` или `AsposeCells.PivotFieldType.Column`.
- `nodes` — путь подписи элементов от внешнего элемента до перемещаемого элемента.
- Путь, например `fruit`, `cherry`, идентифицирует `cherry` внутри узла `fruit`.
- Путь, содержащий одну подпись, адресует элемент внешнего поля.
- Когда `absolute` равно `true`, `offset` — целевая позиция внутри узла: `0` — первая позиция, отрицательное значение — последняя позиция, значение за пределами последнего соседа останавливается на последней позиции.
- Когда `absolute` равно `false`, `offset` — относительное количество позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первого или последнего соседа останавливаются на границе.
- Если путь не идентифицирует элемент указанного поля, порядок остаётся без изменений.
`pivotTable.moveItem` — единственная перегрузка этого метода.
Выполните следующие шаги для переупорядочения элементов во вложенных узлах поля строк:
1. Создайте рабочую книгу и заполните её общими примерными данными в `A1:C6`.
2. Создайте PivotTable с помощью `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. С помощью `addFieldToArea` добавьте `category`, затем `product` в область строк, а `amount` — в область данных.
4. Вызовите `pivotTable.calculateData()`.
5. Переместите `cherry` в первую позицию внутри узла `fruit` с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Переместите `potato` вверх на одну позицию внутри узла `vegetable` с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Переместите внешний узел `vegetable` сам в начало с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк.
9. Выведите отображаемые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите сохранённые байты с помощью `new Workbook(outputData)`, чтобы получить перезагруженную рабочую книгу.
12. Получите перезагруженный PivotTable через `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, вызовите `calculateData()`, снова считайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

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
Ручной порядок применяется, пока поле не сортируется автоматически. Вызов `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` или `PivotField.sortBy(AsposeCells.SortOrder.Descending)` переопределяет ручной порядок. Вызов `PivotField.sortBy(AsposeCells.SortOrder.Natural)` возвращает ручной порядок.
Для полей столбцов используются те же вызовы `pivotTable.moveItem`, что и для полей строк. Например, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` перемещает `Q2` перед предшествующим элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/javascript-cpp/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/javascript-cpp/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}