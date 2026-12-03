---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Ручная сортировка элементов поля PivotTable в Aspose.Cells for Java с помощью относительных перемещений, абсолютных позиций, обмена элементами и перемещений внутри родительского узла.
keywords: Aspose.Cells, Java, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /ru/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля PivotTable в произвольное положение. Получаемый пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for Java 26.11 предоставляет несколько текущих API для установки ручного порядка элементов:
- `PivotItem.move(int offset)` перемещает элемент вверх или вниз на относительное число позиций.
- `PivotItem.getPosition()` получает или `PivotItem.setPosition(int)` задает нулевую позицию элемента внутри его поля.
- `PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементы поля доступны через коллекцию `PivotItems` поля. Например, `productField.getPivotItems().get("cherry")` возвращает элемент `cherry` поля `product`.
Ручной порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов PivotTable. Отображаемые строки сводной таблицы показывают новый порядок после вызова `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.getPositionInSameParentNode()` устарел. Используйте `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.move(int offset, boolean isSameParent)` устарел. Используйте текущий однопараметрический `PivotItem.move(int)` для всех остальных перемещений и `PivotTable.moveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.getIndex()` устарел. Используйте `PivotItem.getPosition()`.
- `PivotItemCollection.changeitemsOrder(int, int)` устарел. Используйте `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше всего читается в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчет должен следовать фиксированной последовательности компании, например территориям продаж или месяцам в финансовом году.
- Только один элемент находится не на месте, например новый элемент, который должен быть в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.move(int offset)` изменяет позицию элемента относительно его текущего положения:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на его текущей позиции.
- Если смещение переместит элемент за первую или последнюю позицию, элемент останавливается на границе вместо выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример представляет собой самостоятельную полную программу, импортирующую `com.aspose.cells.*`, воссоздающую исходные данные, создающую свою рабочую книгу и PivotTable и не зависящую от другого примера.
| Строка | Столбец A | Столбец B | Столбец C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Выполните следующие шаги для перемещения элементов на относительное смещение:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими примерными данными.
2. Создайте PivotTable напрямую, присвоив результат `worksheet.getPivotTables().add("=A1:C6", 1, 4)` переменной типа `PivotTable`.
3. Вызовите `addFieldToArea`, чтобы добавить `product` в область строк и `amount` в область данных, затем вызовите `pivotTable.calculateData()`.
4. Получите поле `product` через `pivotTable.getRowFields().get(0)`.
5. Переместите `cherry` в начало с помощью `productField.getPivotItems().get("cherry").move(-4)`.
6. Переместите `banana` вниз на две позиции с помощью `productField.getPivotItems().get("banana").move(2)`.
7. Снова вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк из диапазона PivotTable.
8. Выведите отображаемые подписи и `productField.getPivotItems().get("banana").getPosition()`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов: `cherry apple carrot potato banana`. Нулевая позиция `banana` равна `4`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **Установка абсолютной позиции элемента**
`PivotItem.getPosition()` и `PivotItem.setPosition(int)` читают и задают нулевую позицию элемента среди всех элементов его поля. Установка позиции перемещает элемент в указанное место, а элементы между старой и новой позициями сдвигаются на один.
Значение меньше `0` считается первой позицией. Значение, превышающее последнюю допустимую позицию, считается последней позицией.
`PivotField.getItems()` перечисляет подписи элементов в их текущем порядке. `PivotField.getOriginalItems()` сохраняет порядок исходных данных, позволяя сравнивать текущую и оригинальную последовательности.
Выполните следующие шаги для установки абсолютных позиций элементов:
1. Создайте рабочую книгу, заполните общими примерными данными и создайте PivotTable.
2. Вызовите `addFieldToArea`, чтобы добавить `product` в область строк и `amount` в область данных, затем выполните расчёт PivotTable.
3. Получите поле `product` и его элемент `cherry`.
4. Прочитайте и выведите начальную позицию `cherry`, которая равна `4`.
5. Переместите `cherry` в первую позицию с помощью `cherry.setPosition(0)`.
6. Переместите `apple` в последнюю позицию с помощью `productField.getPivotItems().get("apple").setPosition(4)`.
7. Вызовите `pivotTable.calculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите конечную позицию `cherry`.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а конечная позиция `cherry` равна `0`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Обмен двух элементов**
`PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента за один вызов. Это единственная перегрузка `swapItem`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальных исходных данных. Индекс за пределами коллекции вызывает `java.lang.IndexOutOfBoundsException`. Указание одного и того же индекса дважды оставляет порядок без изменений.
Выполните следующие шаги для обмена элементами PivotTable:
1. Создайте рабочую книгу, заполните общими примерными данными и создайте PivotTable с `product` в области строк и `amount` в области данных.
2. Выполните расчёт PivotTable и получите `productField.getPivotItems()` в виде `PivotItemCollection`.
3. Обменяйте позиции `0` и `4`.
4. Обменяйте позиции `1` и `3`.
5. Вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк.
6. Выведите отображаемые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Итоговый отображаемый порядок: `cherry potato carrot banana apple`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **Перемещение элемента внутри его родительского узла**
Когда в области строк или столбцов вложено несколько полей, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому над ним. `PivotItem.move` и `PivotItem.getPosition()` считают позиции по всем элементам поля, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и может быть `PivotFieldType.ROW` или `PivotFieldType.COLUMN`.
- `nodes` — путь подписей элементов от внешнего элемента до перемещаемого элемента.
- Путь, например `fruit`, `cherry`, определяет `cherry` внутри узла `fruit`.
- Путь, содержащий одну подпись, указывает элемент внешнего поля.
- Если `absolute` равно `true`, `offset` задаёт целевую позицию внутри узла: `0` — первая позиция, отрицательное значение — последняя позиция, а значение, превышающее количество соседних элементов, останавливается на последней позиции.
- Если `absolute` равно `false`, `offset` задаёт относительное количество позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первой или последней соседней позиции останавливаются на границе.
- Если путь не определяет элемент указанного поля, порядок остаётся неизменным.
`pivotTable.moveItem` — единственная перегрузка этого метода.
Выполните следующие шаги для упорядочения элементов внутри вложенных узлов полей строк:
1. Создайте рабочую книгу и заполните общими примерными данными в `A1:C6`.
2. Создайте PivotTable с помощью `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Вызовите `addFieldToArea`, чтобы добавить `category`, затем `product` в область строк, и добавить `amount` в область данных.
4. Вызовите `pivotTable.calculateData()`.
5. Переместите `cherry` в первую позицию внутри узла `fruit` с помощью `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)`.
6. Переместите `potato` вверх на одну позицию внутри узла `vegetable` с помощью `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)`.
7. Переместите внешний узел `vegetable` в начало с помощью `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)`.
8. Вызовите `pivotTable.calculateData()` и прочитайте отображаемые подписи строк.
9. Выведите отображаемые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите эту рабочую книгу с помощью `new Workbook("outputManualSortInNode.xlsx")`.
12. Получите перезагруженную PivotTable, вызовите `calculateData()`, снова прочитайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и повторной загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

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
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Ручной порядок применяется, пока поле не сортируется автоматически. Вызов `PivotField.sortBy(SortOrder.ASCENDING)` или `PivotField.sortBy(SortOrder.DESCENDING)` переопределяет ручной порядок. Вызов `PivotField.sortBy(SortOrder.NATURAL)` возвращает ручной порядок. Поля столбцов используют те же вызовы `pivotTable.moveItem`, что и поля строк. Например, `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` перемещает `Q2` перед предшествующим элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/java/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/java/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}