---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Вручную сортировать элементы поля PivotTable в Aspose.Cells for Python via .NET с помощью относительных перемещений, абсолютных позиций, обменов элементами и перемещений внутри родительского узла.
keywords: Aspose.Cells, Python via .NET, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /ru/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля PivotTable в любое положение. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for Python via .NET 26.11 предоставляет несколько современных API для установки пользовательского порядка элементов:
- `PivotItem.move(int offset)` перемещает элемент вверх или вниз на относительное количество позиций.
- `PivotItem.position` получает или задает нулевую позицию элемента в его поле.
- `PivotItemCollection.swap_item(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементы поля доступны через коллекцию `pivot_items` поля. Например, `product_field.pivot_items.get("cherry")` возвращает элемент **cherry** поля **product**.
Пользовательский порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов PivotTable. Отображаемые строки PivotTable показывают новый порядок после вызова `pivot_table.calculate_data()`.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.position_in_same_parent_node` устарел. Используйте `PivotTable.move_item(PivotFieldType, list, bool, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.move(int offset, bool is_same_parent)` устарел. Используйте однопараметровый `PivotItem.move(int)` для всех остальных перемещений и `PivotTable.move_item(...)` для перемещений внутри родительского узла.
- `PivotItem.index` устарел. Используйте `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` устарел. Используйте `PivotItemCollection.swap_item`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше отображать в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчёт должен следовать фиксированной последовательности компании, такой как торговые территории или месяцы в порядке финансового года.
- Ошибочно расположен один элемент, например новый элемент, который должен быть в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.move(int offset)` изменяет позицию элемента относительно его текущей позиции:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на месте.
- Если смещение попыталось бы переместить элемент за пределы первой или последней позиции, элемент останавливается на границе без исключения.
Все примеры используют следующие исходные данные. Каждый пример — самостоятельная полная программа, импортирующая `aspose.cells` и `aspose.cells.pivot`, воссоздающая исходные данные, создающая собственную рабочую книгу и PivotTable и не зависящая от другого примера.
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
2. Создайте PivotTable напрямую, присвоив результат `worksheet.pivot_tables.add("=A1:C6", 1, 4)` переменной `PivotTable`.
3. С помощью `add_field_to_area` добавьте `product` в область строк и `amount` в область данных, затем вызовите `pivot_table.calculate_data()`.
4. Получите поле `product` через `pivot_table.row_fields[0]`.
5. Переместите **cherry** в начало с помощью `product_field.pivot_items.get("cherry").move(-4)`.
6. Переместите **banana** вниз на две позиции с помощью `product_field.pivot_items.get("banana").move(2)`.
7. Снова вызовите `pivot_table.calculate_data()` и прочитайте отображённые подписи строк из диапазона PivotTable.
8. Выведите отображённые подписи и `product_field.pivot_items.get("banana").position`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов будет `cherry apple carrot potato banana`. Нулевой индекс позиции **banana** равен `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Установка абсолютной позиции элемента**
`PivotItem.position` — это целочисленное свойство с доступом get/set, представляющее нулевую позицию элемента среди всех элементов его поля. Присвоение позиции перемещает элемент в указанное место, а элементы между старой и новой позицией сдвигаются на одну.
Значение меньше `0` рассматривается как первая позиция. Значение больше последней допустимой позиции считается последней позицией.
`PivotField.items` перечисляет подписи элементов в их текущем порядке. `PivotField.original_items` сохраняет порядок исходных данных, позволяя сравнивать текущую и оригинальную последовательности.
Выполните следующие шаги для установки абсолютных позиций элементов:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте PivotTable.
2. С помощью `add_field_to_area` добавьте `product` в область строк и `amount` в область данных, затем рассчитайте PivotTable.
3. Получите поле `product` и его элемент **cherry**.
4. Прочитайте и выведите начальную позицию **cherry**, которая равна `4`.
5. Присвойте `cherry.position = 0`.
6. Присвойте `product_field.pivot_items.get("apple").position = 4`.
7. Вызовите `pivot_table.calculate_data()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите окончательную позицию **cherry**.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а окончательная позиция **cherry** — `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **Обмен двух элементов**
`PivotItemCollection.swap_item(int index1, int index2)` меняет местами два элемента одним вызовом. Это единственная перегрузка `swap_item`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальном наборе данных. Индекс за пределами коллекции вызывает `RuntimeError`. Передача одного и того же индекса дважды оставляет порядок неизменным.
Выполните следующие шаги для обмена элементами PivotTable:
1. Создайте рабочую книгу, заполните её общими примерными данными и создайте PivotTable с `product` в области строк и `amount` в области данных.
2. Рассчитайте PivotTable и получите `product_field.pivot_items` как `PivotItemCollection`.
3. Поменяйте местами позиции `0` и `4`.
4. Поменяйте местами позиции `1` и `3`.
5. Вызовите `pivot_table.calculate_data()` и прочитайте отображённые подписи строк.
6. Выведите отображённые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Окончательный отображаемый порядок: `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строки или столбца, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому над ним. `PivotItem.move` и `PivotItem.position` считают позиции по всем элементам поля, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и принимает `PivotFieldType.ROW` или `PivotFieldType.COLUMN`.
- `nodes` — путь из подписей элементов от внешнего элемента до перемещаемого.
- Путь, например `fruit`, `cherry`, идентифицирует **cherry** внутри узла **fruit**.
- Путь, содержащий одну подпись, адресует элемент внешнего поля.
- Если `absolute` — `true`, `offset` — целевая позиция внутри узла: `0` — первая позиция, отрицательное значение — последняя позиция, значение за пределами последнего соседа останавливается на последней позиции.
- Если `absolute` — `false`, `offset` — относительное количество позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первого или последнего соседа останавливается на границе.
- Если путь не идентифицирует элемент указанного поля, порядок остаётся неизменным.
`pivot_table.move_item` является единственной перегрузкой данного метода.
Выполните следующие шаги для переупорядочивания элементов внутри вложенных узлов строк:
1. Создайте рабочую книгу и заполните общими примерными данными в `A1:C6`.
2. Создайте PivotTable с помощью `worksheet.pivot_tables.add("=A1:C6", 1, 4)`.
3. С помощью `add_field_to_area` добавьте `category`, а затем `product` в область строк, и добавьте `amount` в область данных.
4. Вызовите `pivot_table.calculate_data()`.
5. Переместите **cherry** в первую позицию внутри узла **fruit** с помощью `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Переместите **potato** вверх на одну позицию внутри узла **vegetable** с помощью `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Переместите внешний узел **vegetable** в начало с помощью `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Вызовите `pivot_table.calculate_data()` и прочитайте отображённые подписи строк.
9. Выведите отображённые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите эту книгу с помощью `Workbook("outputManualSortInNode.xlsx")`.
12. Получите перезагруженную PivotTable, вызовите `calculate_data()`, снова прочитайте подписи и выведите их, чтобы продемонстрировать, что пользовательский порядок сохраняется после сохранения и загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Ручный порядок действует, пока поле не сортируется автоматически. Вызов `PivotField.sort_by(SortOrder.ASCENDING)` или `PivotField.sort_by(SortOrder.DESCENDING)` переопределяет ручный порядок. Вызов `PivotField.sort_by(SortOrder.NATURAL)` возвращает ручный порядок.
Для полей столбцов используются те же вызовы `pivot_table.move_item`, что и для строк. Например, `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` перемещает **Q2** перед предшествующим ему элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/python-net/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/python-net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-net/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}