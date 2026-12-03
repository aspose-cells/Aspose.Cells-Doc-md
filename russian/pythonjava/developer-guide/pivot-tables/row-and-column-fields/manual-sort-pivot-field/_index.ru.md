---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Вручную сортировать элементы поля сводной таблицы в Aspose.Cells for Python via Java, используя относительные перемещения, абсолютные позиции, обмен элементами и перемещения в узле-родителе.
keywords: Aspose.Cells, Python via Java, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /ru/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля сводной таблицы в произвольное положение. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for Python via Java 26.11 предоставляет несколько текущих API для установления ручного порядка элементов:
- `PivotItem.move(int offset)` перемещает элемент вверх или вниз на относительное количество позиций.
- `PivotItem.getPosition()` возвращает нулевую позицию элемента в его поле; `PivotItem.setPosition(int)` задаёт положение.
- `PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементы поля доступны через коллекцию `getPivotItems()` поля. Например, `product_field.getPivotItems().get("cherry")` возвращает элемент **cherry** поля **product**.
Ручной порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов сводной таблицы. Отображаемые строки сводной таблицы показывают новый порядок после вызова `pivot_table.calculateData()`.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.getPositionInSameParentNode()` устарел. Используйте `pivot_table.moveItem(PivotFieldType, list, boolean, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.move(int offset, boolean isSameParent)` устарел. Используйте текущий однопараметрический `PivotItem.move(int)` для всех остальных перемещений и `pivot_table.moveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.getIndex()` устарел. Используйте `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` устарел. Используйте `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше отображается в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчёт должен следовать фиксированной последовательности компании, например территориям продаж или месяцам в финансовом году.
- Только один элемент находится не на месте, например новый элемент, который должен быть в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.move(int offset)` изменяет позицию элемента относительно его текущей позиции:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на его текущей позиции.
- Если смещение переместило бы элемент за первое или последнее положение, элемент останавливается на этой границе вместо выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример — это самостоятельная полная программа, которая импортирует `jpype` и `asposecells`, получает классы API из `asposecells.api`, воссоздаёт исходные данные, создаёт собственную рабочую книгу и сводную таблицу и не зависит от других примеров.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Используйте следующие шаги для перемещения элементов на относительное смещение:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими примерными данными.
2. Создайте сводную таблицу напрямую, присвоив результат `worksheet.getPivotTables().add("=A1:C6", 1, 4)` переменной типа `PivotTable`.
3. Вызовите `addFieldToArea`, чтобы добавить `product` в область строк и `amount` в область данных, затем вызовите `pivot_table.calculateData()`.
4. Получите поле `product` через `pivot_table.getRowFields().get(0)`.
5. Переместите **cherry** в начало с помощью `product_field.getPivotItems().get("cherry").move(-4)`.
6. Переместите **banana** вниз на две позиции с помощью `product_field.getPivotItems().get("banana").move(2)`.
7. Снова вызовите `pivot_table.calculateData()` и прочитайте отображаемые подписи строк из диапазона сводной таблицы.
8. Выведите отображаемые подписи и `product_field.getPivotItems().get("banana").getPosition()`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов: `cherry apple carrot potato banana`. Нулевая позиция **banana** — `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Установка абсолютной позиции элемента**
`PivotItem.getPosition()` читает, а `PivotItem.setPosition(int)` записывает нулевую позицию элемента среди всех элементов его поля. Установка позиции перемещает элемент в эту позицию, а элементы между старой и новой позицией сдвигаются на одну.
Значение ниже `0` рассматривается как первое положение. Значение, превышающее последнее допустимое положение, рассматривается как последнее положение.
`PivotField.getItems()` перечисляет подписи элементов в их текущем порядке. `PivotField.getOriginalItems()` сохраняет порядок исходных данных, позволяя сравнивать текущую и оригинальную последовательности.
Используйте следующие шаги для установки абсолютных позиций элементов:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте сводную таблицу.
2. Вызовите `addFieldToArea`, чтобы добавить `product` в область строк и `amount` в область данных, затем вычислите сводную таблицу.
3. Получите поле `product` и его элемент **cherry**.
4. Прочитайте и выведите начальную позицию **cherry**, которая равна `4`.
5. Установите `cherry` в первое положение с помощью `cherry.setPosition(0)`.
6. Установите `apple` в последнее положение с помощью `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Вызовите `pivot_table.calculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите конечную позицию **cherry**.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а конечная позиция **cherry** — `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **Обмен двух элементов**
`PivotItemCollection.swapItem(int index1, int index2)` меняет местами два элемента одним вызовом. Это единственный перегруженный вариант `swapItem`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальных исходных данных. Индекс за пределами коллекции вызывает `java.lang.IndexOutOfBoundsException`. Указание одного и того же индекса дважды оставляет порядок неизменным.
Используйте следующие шаги для обмена элементами сводной таблицы:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте сводную таблицу с `product` в области строк и `amount` в области данных.
2. Вычислите сводную таблицу и получите `product_field.getPivotItems()` как `PivotItemCollection`.
3. Обменяйте позиции `0` и `4` с помощью `product_field.getPivotItems().swapItem(0, 4)`.
4. Обменяйте позиции `1` и `3` с помощью `product_field.getPivotItems().swapItem(1, 3)`.
5. Вызовите `pivot_table.calculateData()` и прочитайте отображаемые подписи строк.
6. Выведите отображаемые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Конечный отображаемый порядок: `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строк или столбцов, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому над ним. `PivotItem.move` и `PivotItem.setPosition` считают позиции по всем элементам поля, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы другого узла.
Используйте `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и может быть `PivotFieldType.ROW` или `PivotFieldType.COLUMN`.
- `nodes` — путь названий элементов от внешнего элемента до перемещаемого элемента.
- Путь, например `fruit`, `cherry`, определяет **cherry** внутри узла **fruit**.
- Путь, содержащий одну подпись, обращается к элементу внешнего поля.
- Когда `absolute` равно `true`, `offset` задаёт целевую позицию внутри узла: `0` — первое положение, отрицательное значение — последнее положение, а значение, превышающее количество соседних элементов, останавливается на последнем положении.
- Когда `absolute` равно `false`, `offset` представляет собой относительное число позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первого или последнего соседнего элемента останавливается на этой границе.
- Если путь не определяет элемент указанного поля, порядок остаётся неизменным.
`pivot_table.moveItem` — единственный перегруженный вариант этого метода.
Используйте следующие шаги для переупорядочения элементов внутри вложенных узлов полей строк:
1. Создайте рабочую книгу и заполните общими примерными данными в `A1:C6`.
2. Создайте сводную таблицу с помощью `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Вызовите `addFieldToArea`, чтобы добавить `category`, затем `product` в область строк и добавить `amount` в область данных.
4. Вызовите `pivot_table.calculateData()`.
5.LEМент ? (пункт 5) ?? (оставлено без изменения)
5. Переместите **cherry** в первое положение внутри узла **fruit** с помощью `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Переместите **potato** вверх на одну позицию внутри узла **vegetable** с помощью `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Переместите внешний узел **vegetable** в начало с помощью `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Вызовите `pivot_table.calculateData()` и прочитайте отображаемые подписи строк.
9. Выведите отображаемые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите эту рабочую книгу с помощью `Workbook("outputManualSortInNode.xlsx")`.
12. Получите перезагруженную сводную таблицу, вызовите `calculateData()`, снова прочитайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Ручной порядок применяется, пока поле не сортируется автоматически. Вызов `PivotField.sortBy(SortOrder.ASCENDING)` или `PivotField.sortBy(SortOrder.DESCENDING)` переопределяет ручной порядок. Вызов `PivotField.sortBy(SortOrder.NATURAL)` возвращает ручной порядок.
Столбцовые поля используют те же вызовы `pivot_table.moveItem`, что и строковые поля. Например, `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` перемещает **Q2** перед предшествующим ему элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/python-java/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/python-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-java/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}