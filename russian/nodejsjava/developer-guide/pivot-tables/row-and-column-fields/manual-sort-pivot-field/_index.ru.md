---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Ручная сортировка элементов поля PivotTable в Aspose.Cells for Node.js via Java с использованием относительных перемещений, абсолютных позиций, обменов элементами и перемещений внутри родительского узла.
keywords: Aspose.Cells, Node.js via Java, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ru/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля PivotTable в любую позицию. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for Node.js via Java 26.11 предоставляет несколько современных API для установки ручного порядка элементов:
- `PivotItem.move(int offset)` перемещает элемент вверх или вниз на относительное число позиций.
- `PivotItem.getPosition` и `PivotItem.setPosition(int)` получают и задают нулевую позицию элемента внутри его поля.
- `PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементами поля можно обращаться через коллекцию `getPivotItems()` самого поля. Например, `productField.getPivotItems().get("cherry")` возвращает элемент `cherry` поля `product`.
Ручной порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов PivotTable. Отображённые строки PivotTable показывают новый порядок после вызова `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.getPositionInSameParentNode` устарел. Используйте `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.move(int offset, boolean isSameParent)` устарел. Используйте однопараметрический `PivotItem.move(int)` для всех остальных перемещений и `pivotTable.moveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.getIndex` устарел. Используйте `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` устарел. Используйте `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше читается в бизнес-порядке **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- В отчёте необходимо следовать фиксированной корпоративной последовательности, например, территориальные подразделения продаж или месяцы в финансовом году.
- Смещён только один элемент, например новый элемент, который должен находиться в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.move(int offset)` меняет позицию элемента относительно его текущей позиции:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на месте.
- Если смещение выводит элемент за пределы первой или последней позиции, элемент останавливается на границе без выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример представляет собой самостоятельную полную программу, использующую пакет `aspose.cells`, загружаемый через `require("aspose.cells")`, где классы Aspose.Cells находятся в корне пакета, воссоздаёт исходные данные, создаёт собственную рабочую книгу и PivotTable и не зависит от других примеров.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Следуйте этим шагам для перемещения элементов на относительное смещение:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими примерными данными.
2. Создайте PivotTable, напрямую присвоив результат `worksheet.getPivotTables().add("=A1:C6", 1, 4)` переменной `PivotTable`.
3. С помощью `addFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем вызовите `pivotTable.calculateData()`.
4. Получите поле `product` через `pivotTable.getRowFields().get(0)`.
5. Переместите `cherry` в начало с помощью `productField.getPivotItems().get("cherry").move(-4)`.
6. Переместите `banana` вниз на две позиции с помощью `productField.getPivotItems().get("banana").move(2)`.
7. Снова вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк из диапазона PivotTable.
8. Выведите отображаемые подписи и `productField.getPivotItems().get("banana").getPosition()`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов: `cherry apple carrot potato banana`. Нулевая позиция элемента `banana` равна `4`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Установка абсолютной позиции элемента**
`PivotItem.getPosition` и `PivotItem.setPosition(int)` читают и записывают свойство позиции, представляющее нулевую позицию элемента среди всех элементов его поля. Установка позиции перемещает элемент в эту позицию, а элементы между старой и новой позициями смещаются на одну.
Значение меньше `0` рассматривается как первая позиция. Значение, превышающее последнюю допустимую позицию, рассматривается как последняя позиция.
`PivotField.getItems()` перечисляет подписи элементов в их текущем порядке. `PivotField.getOriginalItems()` сохраняет порядок исходных данных, позволяя сравнивать текущую и оригинальную последовательности.
Выполните следующие шаги, чтобы задать абсолютные позиции элементов:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте PivotTable.
2. С помощью `addFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем рассчитайте PivotTable.
3. Получите поле `product` и его элемент `cherry`.
4. Прочитайте и выведите исходную позицию `cherry`, которая равна `4`.
5. Установите `cherry` в первую позицию с помощью `cherry.setPosition(0)`.
6. Установите `apple` в последнюю позицию с помощью `productField.getPivotItems().get("apple").setPosition(4)`.
7. Вызовите `pivotTable.calculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите окончательную позицию `cherry`.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, окончательная позиция `cherry` — `0`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **Обмен двух элементов**
`PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента одним вызовом. Это единственная перегрузка метода `SwapItem`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальных исходных данных. Индекс за пределами коллекции приводит к `java.lang.IndexOutOfBoundsException`. Повторное указание одного и того же индекса оставляет порядок неизменным.
Выполните следующие шаги для обмена элементами PivotTable:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте PivotTable с `product` в области строк и `amount` в области данных.
2. Рассчитайте PivotTable и получите `productField.getPivotItems()` как `PivotItemCollection`.
3. Обменяйте позиции `0` и `4`.
4. Обменяйте позиции `1` и `3`.
5. Вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк.
6. Выведите отображаемые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Окончательный отображаемый порядок: `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строк или столбцов, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому выше него. `PivotItem.move` и `PivotItem.getPosition` считают позиции по всем элементам поля, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` для упорядочивания элементов внутри родительского узла:
- `region` определяет область поля и принимает значение `AsposeCells.PivotFieldType.ROW` или `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` — путь подписи элементов от внешнего элемента до перемещаемого.
- Путь, например `fruit`, `cherry`, указывает на `cherry` внутри узла `fruit`.
- Путь, содержащий одну подпись, адресует элемент внешнего поля.
- При `absolute = true` параметр `offset` задаёт целевую позицию внутри узла: `0` — первая позиция, отрицательное значение — последняя позиция, значение за пределами последнего соседа останавливается на последней позиции.
- При `absolute = false` параметр `offset` является относительным числом позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первого или последнего соседа останавливается на границе.
- Если путь не идентифицирует элемент указанного поля, порядок остаётся неизменным.
Метод `pivotTable.moveItem` — единственная перегрузка этого метода.
Выполните следующие шаги для переупорядочивания элементов внутри вложенных узлов строк:
1. Создайте рабочую книгу и заполните общие примерные данные в диапазоне `A1:C6`.
2. Создайте PivotTable с помощью `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. С помощью `addFieldToArea` добавьте `category`, затем `product` в область строк, и добавьте `amount` в область данных.
4. Вызовите `pivotTable.calculateData()`.
5. Переместите `cherry` в первую позицию внутри узла `fruit` с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Переместите `potato` вверх на одну позицию внутри узла `vegetable` с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Переместите внешний узел `vegetable` сам в начало с помощью `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк.
9. Выведите отображаемые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Загрузите эту книгу повторно с помощью `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Получите перезагруженную PivotTable, вызовите `calculateData()`, снова прочитайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и повторной загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Ручной порядок применяется, пока поле не сортируется автоматически. Вызов `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` или `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` переопределяет ручной порядок. Вызов `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` возвращает ручной порядок.
Для полей столбцов используются те же вызовы `pivotTable.moveItem`, что и для полей строк. Например, `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` перемещает `Q2` перед предыдущим элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/nodejs-java/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-java/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}