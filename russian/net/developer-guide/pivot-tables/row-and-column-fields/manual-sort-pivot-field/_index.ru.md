---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Ручная сортировка элементов поля PivotTable в Aspose.Cells for .NET с использованием относительных перемещений, абсолютных позиций, обменов элементами и перемещений внутри родительского узла.
keywords: Aspose.Cells, .NET, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ru/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля PivotTable в любое положение. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for .NET 26.11 предоставляет несколько актуальных API для задания ручного порядка элементов:
- `PivotItem.Move(int offset)` перемещает элемент вверх или вниз на относительное количество позиций.
- `PivotItem.Position` получает или задаёт нулевую позицию элемента в пределах его поля.
- `PivotItemCollection.SwapItem(int index1, int index2)` меняет местами два элемента в их текущих позициях.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или столбцов.
Элементами поля можно пользоваться через коллекцию `PivotItems` поля. Например, `productField.PivotItems["cherry"]` возвращает элемент `cherry` поля `product`.
Ручной порядок сохраняется, пока поле не будет автоматически отсортировано. Изменение порядка элементов обновляет коллекцию элементов PivotTable. Отображаемые строки PivotTable показывают новый порядок после вызова `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
Следующие члены помечены как устаревшие и не должны использоваться в новом коде:
- `PivotItem.PositionInSameParentNode` устарел. Используйте `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` для перемещения элемента внутри его родительского узла.
- `PivotItem.Move(int offset, bool isSameParent)` устарел. Используйте однопараметрический `PivotItem.Move(int)` для всех остальных перемещений и `PivotTable.MoveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.Index` устарел. Используйте `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` устарел. Используйте `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше читается в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчёт должен следовать фиксированной последовательности компании, такой как территории продаж или месяца в финансовом году.
- Только один элемент расположен неверно, например новый элемент, который должен быть в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют другого порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.Move(int offset)` изменяет позицию элемента относительно его текущего положения:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на месте.
- Если смещение выводит элемент за границы первой или последней позиции, элемент останавливается на границе без выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример – отдельная полностью рабочая программа, использующая пространства имён `System`, `Aspose.Cells` и `Aspose.Cells.Pivot`, создающую исходные данные, собственную рабочую книгу и PivotTable, без зависимости от другого примера.
| Строка | Столбец A | Столбец B | Столбец C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Выполните следующие шаги, чтобы переместить элементы на относительное смещение:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими демонстрационными данными.
2. Создайте PivotTable напрямую, присвоив результат `worksheet.PivotTables.Add("=A1:C6", 1, 4)` переменной типа `PivotTable`.
3. С помощью `AddFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем вызовите `PivotTable.CalculateData()`.
4. Получите поле `product` через `pivotTable.RowFields[0]`.
5. Переместите `cherry` в начало с помощью `productField.PivotItems["cherry"].Move(-4)`.
6. Переместите `banana` вниз на две позиции с помощью `productField.PivotItems["banana"].Move(2)`.
7. Снова вызовите `PivotTable.CalculateData()` и прочитайте отображаемые подписи строк из диапазона PivotTable.
8. Выведите отображаемые подписи и `productField.PivotItems["banana"].Position`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов: `cherry apple carrot potato banana`. Нулевая позиция `banana` равна `4`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Установка абсолютной позиции элемента**
`PivotItem.Position` – это целочисленное свойство с поддержкой чтения/записи, представляющее нулевую позицию элемента среди всех элементов его поля. Присвоение позиции перемещает элемент в указанное место, а элементы между старой и новой позицией сдвигаются на один.
Значение меньше `0` рассматривается как первая позиция. Значение больше последней допустимой позиции рассматривается как последняя позиция.
`PivotField.Items` перечисляет подписи элементов в их текущем порядке. `PivotField.OriginalItems` сохраняет порядок исходных данных, позволяя сравнивать текущую и исходную последовательности.
Выполните следующие шаги, чтобы задать абсолютные позиции элементов:
1. Создайте рабочую книгу, заполните общими демонстрационными данными и создайте PivotTable.
2. С помощью `AddFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем рассчитайте PivotTable.
3. Получите поле `product` и его элемент `cherry`.
4. Считайте и выведите начальную позицию `cherry`, которая равна `4`.
5. Присвойте `cherry.Position = 0`.
6. Присвойте `productField.PivotItems["apple"].Position = 4`.
7. Вызовите `PivotTable.CalculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите конечную позицию `cherry`.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а конечная позиция `cherry` – `0`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **Обмен двух элементов**
`PivotItemCollection.SwapItem(int index1, int index2)` меняет местами два элемента в одном вызове. Это единственная перегрузка `SwapItem`.
Оба аргумента – нулевые позиции в текущем порядке поля. Они не относятся к индексам в исходных данных. Индекс вне диапазона коллекции вызывает `ArgumentOutOfRangeException`. Указание одного и того же индекса дважды оставляет порядок неизменным.
Выполните следующие шаги, чтобы обменять элементы PivotTable:
1. Создайте рабочую книгу, заполните общие демонстрационные данные и создайте PivotTable с `product` в области строк и `amount` в области данных.
2. Рассчитайте PivotTable и получите `productField.PivotItems` как `PivotItemCollection`.
3. Обменяйте позиции `0` и `4`.
4. Обменяйте позиции `1` и `3`.
5. Вызовите `PivotTable.CalculateData()` и прочитайте отображаемые подписи строк.
6. Выведите отображаемые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Итоговый отображаемый порядок: `cherry potato carrot banana apple`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строк или столбцов, каждый элемент внутреннего поля принадлежит родительскому элементу, отображённому выше него. `PivotItem.Move` и `PivotItem.Position` учитывают позиции по всем элементам поля, независимо от родительского узла. Следовательно, относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и принимает значение `PivotFieldType.Row` или `PivotFieldType.Column`.
- `nodes` – путь подписи элементов от внешнего элемента до перемещаемого элемента.
- Путь вида `fruit`, `cherry` идентифицирует `cherry` внутри узла `fruit`.
- Путь, содержащий одну подпись, адресует элемент внешнего поля.
- Когда `absolute` равно `true`, `offset` задаёт целевую позицию внутри узла: `0` – первая позиция, отрицательное значение – последняя позиция, значение за пределами последнего соседа останавливается на последней позиции.
- Когда `absolute` равно `false`, `offset` задаёт относительное количество позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первых/последних соседей останавливается на границе.
- Если путь не идентифицирует элемент указанного поля, порядок остаётся неизменным.
`PivotTable.MoveItem` – единственная перегрузка данного метода.
Выполните следующие шаги, чтобы переупорядочить элементы во вложенных узлах строк:
1. Создайте рабочую книгу и заполните общие демонстрационные данные в `A1:C6`.
2. Создайте PivotTable с помощью `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. С помощью `AddFieldToArea` добавьте `category`, затем `product` в область строк, и добавьте `amount` в область данных.
4. Вызовите `PivotTable.CalculateData()`.
5. Переместите `cherry` в первую позицию внутри узла `fruit` с помощью `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Переместите `potato` вверх на одну позицию внутри узла `vegetable` с помощью `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Переместите внешний узел `vegetable` в начало с помощью `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Вызовите `PivotTable.CalculateData()` и прочитайте отображаемые подписи строк.
9. Выведите отображаемые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите эту книгу с помощью `new Workbook("outputManualSortInNode.xlsx")`.
12. Получите перезагруженную PivotTable, вызовите `CalculateData()`, снова считайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Ручной порядок применяется, пока поле не будет автоматически отсортировано. Вызов `PivotField.SortBy(SortOrder.Ascending)` или `PivotField.SortBy(SortOrder.Descending)` переопределяет ручной порядок. Вызов `PivotField.SortBy(SortOrder.Natural)` возвращает ручной порядок.
Для полей столбцов используются те же вызовы `PivotTable.MoveItem`, что и для строк. Например, `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` перемещает `Q2` перед предшествующим элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/net/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/net/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}