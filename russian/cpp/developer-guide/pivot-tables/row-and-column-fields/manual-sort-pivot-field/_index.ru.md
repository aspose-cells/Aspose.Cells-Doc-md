---
title: Ручная сортировка поля сводной таблицы
linktitle: Ручная сортировка поля сводной таблицы
description: Вручную сортировать элементы поля PivotTable в Aspose.Cells for C++ с использованием относительных перемещений, абсолютных позиций, обменов элементами и перемещений в пределах родительского узла.
keywords: Aspose.Cells, C++, сводная таблица, поле сводной таблицы, ручная сортировка, элементы сводной таблицы, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /ru/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Microsoft Excel позволяет пользователям перетаскивать элементы поля PivotTable в любое положение. Полученный пользовательский порядок может отличаться как от порядка исходных данных, так и от алфавитного порядка.
Aspose.Cells for C++ 26.11 предоставляет несколько актуальных API для установки ручного порядка элементов:
- `PivotItem.Move(int32_t offset)` перемещает элемент вверх или вниз на относительное количество позиций.
- `PivotItem.GetPosition()` и `PivotItem.SetPosition(int32_t)` читают и записывают нулевую позицию элемента в его поле.
- `PivotItemCollection.SwapItem(int index1, int index2)` меняет местами два элемента их текущих позиций.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` перемещает элемент внутри его родительского узла, когда несколько полей вложены в область строк или колонок.
Элементы поля доступны через коллекцию `PivotItems` поля. Например, `productField.GetPivotItems().Get(u"cherry")` возвращает элемент `cherry` поля `product`.
Ручной порядок сохраняется, пока поле не сортируется автоматически. Изменение порядка элементов обновляет коллекцию элементов PivotTable. После вызова `PivotTable.CalculateData()` отображаемые строки PivotTable отображают новый порядок.

{{% alert color="primary" %}}
Следующие члены устарели и не должны использоваться в новом коде:
- `PivotItem.GetPositionInSameParentNode()` устарел. Используйте `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` для перемещения элемента внутри его родительского узла.
- `PivotItem.Move(int32_t offset, bool isSameParent)` устарел. Используйте текущий метод с одним параметром `PivotItem.Move(int32_t)` для всех остальных перемещений и `PivotTable.MoveItem(...)` для перемещений внутри родительского узла.
- `PivotItem.GetIndex()` устарел. Используйте `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` устарел. Используйте `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Возможные сценарии использования**
- Поле статуса или приоритета лучше читается в бизнес-порядке, например **Высокий, Средний, Низкий**, который не является ни алфавитным, ни порядком исходных данных.
- Отчет должен следовать фиксированной последовательности компании, например территориям продаж или месяцам в финансовом году.
- Ошибочно размещён только один элемент, например новый элемент, который должен стоять в начале или в конце, и перемещение этого элемента эффективнее, чем сортировка всего поля.
- Два поля вложены в область строк, и элементы внутреннего поля требуют отдельного порядка внутри одной из внешних групп.

## **Перемещение элемента на относительное смещение**
`PivotItem.Move(int32_t offset)` изменяет позицию элемента относительно его текущего положения:
- Отрицательное смещение перемещает элемент вверх.
- Положительное смещение перемещает элемент вниз.
- Смещение `0` оставляет элемент на месте.
- Если смещение попыталось бы переместить элемент за первую или последнюю позицию, элемент останавливается у границы вместо выброса исключения.
Все примеры используют следующие исходные данные. Каждый пример представляет собой самостоятельную полную программу, включающую `Aspose.Cells.h`, использующую единственное пространство имён `Aspose::Cells`, воссоздающую исходные данные, создающую собственную рабочую книгу и PivotTable и не зависящую от других примеров.
| Строка | Столбец A | Столбец B | Столбец C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Выполните следующие шаги для перемещения элементов с относительным смещением:
1. Создайте рабочую книгу и заполните ячейки `A1:C6` общими образцовыми данными.
2. Создайте PivotTable напрямую, присвоив результат `worksheet.PivotTables.Add("=A1:C6", 1, 4)` переменной типа `PivotTable`.
3. С помощью `AddFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем вызовите `PivotTable.CalculateData()`.
4. Получите поле `product` через `pivotTable.GetRowFields().Get(0)`.
5. Переместите `cherry` в начало с помощью `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Переместите `banana` вниз на две позиции с помощью `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Снова вызовите `PivotTable.CalculateData()` и прочитайте отображаемые подписи строк из диапазона PivotTable.
8. Выведите отображаемые подписи и `productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. Сохраните рабочую книгу как `outputManualSortByMove.xlsx`.
Отображаемый порядок элементов: `cherry apple carrot potato banana`. Нулевая позиция `banana` — `4`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Установка абсолютной позиции элемента**
`PivotItem.GetPosition()` и `PivotItem.SetPosition(int32_t)` читают и записывают нулевую позицию элемента среди всех элементов его поля. Установка позиции перемещает элемент в указанное место, а элементы между старой и новой позицией сдвигаются на один.
Значение меньше `0` считается первой позицией. Значение, превышающее последнюю допустимую позицию, считается последней позицией.
`PivotField.Items` перечисляет подписи элементов в их текущем порядке. `PivotField.OriginalItems` сохраняет порядок исходных данных, позволяя сравнивать текущие и оригинальные последовательности.
Выполните следующие шаги для установки абсолютных позиций элементов:
1. Создайте рабочую книгу, заполните общие образцовые данные и создайте PivotTable.
2. С помощью `AddFieldToArea` добавьте `product` в область строк и `amount` в область данных, затем вычислите PivotTable.
3. Получите поле `product` и его элемент `cherry`.
4. Прочитайте и выведите начальную позицию `cherry`, которая равна `4`.
5. Переместите `cherry` в первую позицию с помощью `cherry.SetPosition(0)`.
6. Переместите `apple` в последнюю позицию с помощью `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Вызовите `PivotTable.CalculateData()`.
8. Выведите текущий порядок элементов и оригинальный порядок исходных данных.
9. Выведите окончательную позицию `cherry`.
10. Сохраните рабочую книгу как `outputManualSortByPosition.xlsx`.
Текущий порядок элементов: `cherry banana carrot potato apple`. Оригинальный порядок исходных данных остаётся `apple banana carrot potato cherry`, а окончательная позиция `cherry` — `0`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Обмен двух элементов**
`PivotItemCollection.SwapItem(int index1, int index2)` меняет местами два элемента за один вызов. Это единственная перегрузка `SwapItem`.
Оба аргумента — нулевые позиции в текущем порядке поля. Они не относятся к индексам в оригинальных исходных данных. Индекс за пределами коллекции вызывает исключение Aspose, не наследующее `std::exception`. Передача одинакового индекса дважды оставляет порядок неизменным.
Выполните следующие шаги для обмена элементами PivotTable:
1. Создайте рабочую книгу, заполните общие образцовые данные и создайте PivotTable с `product` в области строк и `amount` в области данных.
2. Вычислите PivotTable и получите `productField.GetPivotItems()` как `PivotItemCollection`.
3. Обменяйте позиции `0` и `4`.
4. Обменяйте позиции `1` и `3`.
5. Вызовите `PivotTable.CalculateData()` и прочитайте отображаемые подписи строк.
6. Выведите отображаемые подписи.
7. Сохраните рабочую книгу как `outputManualSortBySwap.xlsx`.
Окончательный отображаемый порядок: `cherry potato carrot banana apple`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Перемещение элемента внутри его родительского узла**
Когда несколько полей вложены в область строк или колонок, каждый элемент внутреннего поля принадлежит родительскому элементу, отображаемому выше него. `PivotItem.Move(int32_t)` и `PivotItem.GetPosition()` учитывают позиции по всему полю, независимо от родительского узла. Поэтому относительное смещение `1` может пропустить элементы, принадлежащие другому узлу.
Используйте `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` для упорядочения элементов внутри родительского узла:
- `region` определяет область поля и принимает значение `PivotFieldType::Row` или `PivotFieldType::Column`.
- `nodes` — путь подписи элементов от внешнего элемента до перемещаемого.
- Путь `fruit`, `cherry` идентифицирует `cherry` внутри узла `fruit`.
- Путь, содержащий одну подпись, адресует элемент внешнего поля.
- При `absolute` = `true` параметр `offset` задаёт целевую позицию внутри узла: `0` — первая позиция, отрицательное значение — последняя позиция, значение, превышающее количество соседних элементов, останавливается на последней позиции.
- При `absolute` = `false` параметр `offset` задаёт относительное количество позиций. Отрицательное значение перемещает элемент вверх.
- Элемент никогда не покидает свой родительский узел.
- Смещение или целевая позиция за пределами первого или последнего соседа останавливаются у границы.
- Если путь не идентифицирует элемент указанного поля, порядок остаётся без изменений.
`PivotTable.MoveItem` является единственной перегрузкой данного метода.
Выполните следующие шаги для переупорядочивания элементов внутри вложенных узлов поля строк:
1. Создайте рабочую книгу и заполните общие образцовые данные в `A1:C6`.
2. Создайте PivotTable с помощью `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. С помощью `AddFieldToArea` добавьте `category`, затем `product` в область строк, а `amount` — в область данных.
4. Вызовите `PivotTable.CalculateData()`.
5. Переместите `cherry` в первую позицию внутри узла `fruit` с помощью `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Переместите `potato` вверх на одну позицию внутри узла `vegetable` с помощью `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Переместите сам внешний узел `vegetable` наверх с помощью `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Вызовите `PivotTable.CalculateData()` и прочитайте отображаемые подписи строк.
9. Выведите отображаемые подписи.
10. Сохраните рабочую книгу как `outputManualSortInNode.xlsx`.
11. Перезагрузите эту книгу командой `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Получите загруженный PivotTable, вызовите `CalculateData()`, снова прочитайте подписи и выведите их, чтобы продемонстрировать, что ручной порядок сохраняется после сохранения и повторной загрузки.
Отображаемая последовательность подписей до и после перезагрузки: `vegetable potato carrot fruit cherry apple banana`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Ручной порядок действует, пока поле не сортируется автоматически. Вызов `PivotField.SortBy(SortOrder::Ascending)` или `PivotField.SortBy(SortOrder::Descending)` переопределяет ручной порядок. Вызов `PivotField.SortBy(SortOrder::Natural)` возвращает ручной порядок.
Колонковые поля используют те же вызовы `PivotTable.MoveItem`, что и строковые. Например, `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` перемещает `Q2` перед предыдущим элементом.
{{% /alert %}}

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/cpp/auto-sort-pivot-field/)
- [Группировка полей сводной таблицы](/cells/ru/cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/cpp/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}