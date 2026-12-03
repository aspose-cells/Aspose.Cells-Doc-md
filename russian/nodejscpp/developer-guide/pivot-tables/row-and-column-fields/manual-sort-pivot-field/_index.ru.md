---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Ручная сортировка элементов поля сводной таблицы в Aspose.Cells for Node.js via C++ с использованием относительных перемещений, абсолютных позиций, обмена элементами и перемещений внутри родительского узла.
keywords: Aspose.Cells, Node.js via C++, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ru/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля сводной таблицы в любое положение. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for Node.js via C++ 26.11 предоставляет несколько современных API для установки ручного порядка элементов:
- `PivotItem.move(int offset)` перемещает элемент вверх или вниз на относительное количество позиций.
- `PivotItem.position` получает или задает нулевую позицию элемента в пределах его поля.
- `PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементы поля доступны через коллекцию `getPivotItems()` поля. Например, `productField.getPivotItems().get("cherry")` возвращает элемент `cherry` поля `product`.
Ручный порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов сводной таблицы. Отображаемые строки сводной таблицы показывают новый порядок после вызова `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.positionInSameParentNode` устарел. Используйте `pivotTable.moveItem(PivotFieldType, string[], bool, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.move(int offset, bool isSameParent)` устарел. Используйте текущий одноаргументный `PivotItem.move(int)` для всех остальных перемещений и `pivotTable.moveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.index` устарел. Используйте `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` устарел. Используйте `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета удобно читать в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчет должен следовать фиксированной последовательности компании, такой как территории продаж или месяцы в финансовом году.
- Только один элемент находится не на месте, например новый элемент, который должен быть в начале или в конце, и переместить его эффективнее, чем сортировать всё поле.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.move(int offset)` изменяет позицию элемента относительно его текущего положения:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на месте.
- Если смещение приводит к выходу за границы первой или последней позиции, элемент останавливается на границе без выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример — самостоятельная полная программа, которая воссоздаёт исходные данные, создаёт собственную рабочую книгу и сводную таблицу и не зависит от других примеров.
| Строка | Столбец A | Столбец B | Столбец C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Выполните следующие шаги для перемещения элементов на относительный смещение:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими тестовыми данными.
2. Создайте сводную таблицу напрямую, присвоив результат `worksheet.getPivotTables().add("=A1:C6", 1, 4)` переменной `PivotTable`.
3. С помощью `addFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем вызовите `pivotTable.calculateData()`.
4. Получите поле `product` через `pivotTable.getRowFields().get(0)`.
5. Переместите `cherry` в начало с помощью `productField.getPivotItems().get("cherry").move(-4)`.
6. Переместите `banana` вниз на две позиции с помощью `productField.getPivotItems().get("banana").move(2)`.
7. Снова вызовите `pivotTable.calculateData()` и прочитайте отображённые подписи строк из диапазона сводной таблицы.
8. Выведите отображённые подписи и `productField.getPivotItems().get("banana").position`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов: `cherry apple carrot potato banana`. Нулевая позиция `banana` равна `4`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Установка абсолютной позиции элемента**
`PivotItem.position` — это целочисленное свойство с доступом get/set, представляющее нулевую позицию элемента среди всех элементов его поля. Присвоение позиции перемещает элемент в указанное место, а элементы между старой и новой позициями смещаются на один.
Значение меньше `0` рассматривается как первая позиция. Значение, превышающее последнюю допустимую позицию, считается последней позицией.
`PivotField.getItems()` перечисляет подписи элементов в их текущем порядке. `PivotField.getOriginalItems()` сохраняет порядок исходных данных, позволяя сравнивать текущую и оригинальную последовательности.
Выполните следующие шаги для установки абсолютных позиций элементов:
1. Создайте рабочую книгу, заполните общие тестовые данные и создайте сводную таблицу.
2. С помощью `addFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем выполните расчёт сводной таблицы.
3. Получите поле `product` и jego элемент `cherry`.
4. Прочитайте и выведите начальную позицию `cherry`, которая равна `4`.
5. Выполните `cherry.setPosition(0)`.
6. Выполните `productField.getPivotItems().get("apple").position = 4`.
7. Вызовите `pivotTable.calculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите окончательную позицию `cherry`.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а окончательная позиция `cherry` — `0`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Обмен двух элементов**
`PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента одним вызовом. Это единственная перегрузка `swapItem`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальных исходных данных. Индекс, выходящий за пределы коллекции, вызывает обычный `Error`. Указание одинакового индекса дважды оставляет порядок без изменений.
Выполните следующие шаги для обмена элементами сводной таблицы:
1. Создайте рабочую книгу, заполните общие тестовые данные и создайте сводную таблицу с `product` в области строк и `amount` в области данных.
2. Выполните расчёт сводной таблицы и получите `productField.getPivotItems()` как `PivotItemCollection`.
3. Обменяйте позиции `0` и `4` с помощью `productField.getPivotItems().swapItem(0, 4)`.
4. Обменяйте позиции `1` и `3` с помощью `productField.getPivotItems().swapItem(1, 3)`.
5. Вызовите `pivotTable.calculateData()` и прочитайте отображённые подписи строк.
6. Выведите отображённые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Окончательный отображаемый порядок: `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строк или столбцов, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому над ним. `PivotItem.move` и `PivotItem.position` учитывают позиции по всему полю, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и принимает значение `AsposeCells.PivotFieldType.Row` или `AsposeCells.PivotFieldType.Column`.
- `nodes` — путь из подписей элементов от внешнего элемента до перемещаемого.
- Путь, например `fruit`, `cherry`, идентифицирует `cherry` внутри узла `fruit`.
- Путь, содержащий одну подпись, адресует элемент внешнего поля.
- При `absolute = true` параметр `offset` задаёт целевую позицию внутри узла: `0` — первая позиция, отрицательное значение — последняя позиция, значение, превышающее количество siblings, останавливается на последней позиции.
- При `absolute = false` параметр `offset` задаёт относительное количество позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первой или последней sibling останавливаются на соответствующей границе.
- Если путь не идентифицирует элемент указанного поля, порядок остаётся без изменений.
`pivotTable.moveItem` — единственная перегрузка данного метода.
Выполните следующие шаги для переупорядочения элементов во вложенных узлах строк:
1. Создайте рабочую книгу и заполните общие тестовые данные в диапазоне `A1:C6`.
2. Создайте сводную таблицу с помощью `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. С помощью `addFieldToArea` добавьте `category`, затем `product` в область строк, и добавьте `amount` в область данных.
4. Вызовите `pivotTable.calculateData()`.
5. Переместите `cherry` в первую позицию внутри узла `fruit` с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Переместите `potato` вверх на одну позицию внутри узла `vegetable` с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Переместите внешний узел `vegetable` сам по себе в начало с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Вызовите `pivotTable.calculateData()` и прочитайте отображённые подписи строк.
9. Выведите отображённые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите эту рабочую книгу с помощью `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Получите перезагруженную сводную таблицу, вызовите `calculateData()`, снова прочитайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и повторной загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Ручной порядок применяется, пока поле не сортируется автоматически. Вызов `PivotField.sortBy(SortOrder.Ascending)` или `PivotField.sortBy(SortOrder.Descending)` переопределяет ручной порядок. Вызов `PivotField.sortBy(SortOrder.Natural)` возвращает ручной порядок.
Поле столбцов использует те же вызовы `pivotTable.moveItem`, что и поля строк. Например, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` перемещает `Q2` перед предшествующим элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/nodejs-cpp/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-cpp/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}