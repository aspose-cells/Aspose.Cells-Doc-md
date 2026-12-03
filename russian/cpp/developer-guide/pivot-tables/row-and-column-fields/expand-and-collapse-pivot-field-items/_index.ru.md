---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы полей сводной таблицы Excel, управлять деталями всех элементов поля и отображением кнопок разворачивания/сворачивания с помощью Aspose.Cells for C++.
keywords: Aspose.Cells, C++, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, ShowDrill, IsDetailHidden, сводная таблица Excel
type: docs
weight: 100
url: /ru/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает структуру. В структуре, содержащей внешнее поле `category` и внутреннее поле `product`, под каждым элементом категории находятся соответствующие элементы продуктов.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.GetIsDetailHidden()` и `PivotItem.SetIsDetailHidden(bool)` управляют состоянием отдельного элемента сводной таблицы: развернут он или свернут.
- `PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()` управляют деталями всех элементов поля.
- `PivotTable.GetShowDrill()` и `PivotTable.SetShowDrill(bool)` управляют отображением кнопок `+` и `-` для разворачивания и сворачивания в области меток строк.
Состояние элементов и видимость кнопок являются независимыми характеристиками. Вызов `SetShowDrill(false)` скрывает кнопки `+` и `-`, но не изменяет состояние развернутости или свернутости элементов сводной таблицы.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()` являются методами без параметров и должны вызываться на требуемом экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица с двумя или более полями в области строк, например `category` и `product`, отображает каждый внешний элемент категории, под которым расположены внутренние элементы продуктов.
- Большие структуры могут затруднять просмотр. Сворачивание выбранных элементов создает отчет с акцентом на итоговых значениях, но при этом позволяет пользователям при необходимости разворачивать нужные элементы.
- Aspose.Cells поддерживает управление отдельными элементами с помощью `PivotItem.SetIsDetailHidden(bool)`, управление всем полем с помощью `PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()`, а также управление видимостью кнопок `+` и `-` для разворачивания и сворачивания с помощью `PivotTable.SetShowDrill(bool)`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.GetIsDetailHidden()` возвращает состояние элемента (развернут он или свернут), а `PivotItem.SetIsDetailHidden(bool)` изменяет это состояние. Установите значение `true`, чтобы свернуть элемент и скрыть строки, добавляемые внутренним полем строк. Установите значение `false`, чтобы развернуть элемент и снова отобразить эти строки.
В примере внешним полем строк служит `category`, а внутренним — `product`. Получите элемент `fruit` из коллекции `PivotItemCollection`, возвращаемой методом `PivotField.GetPivotItems()`, например, вызвав `field.GetPivotItems().Get("fruit")`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте образец сводной таблицы с помощью `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` и используйте возвращенный объект `PivotTable` напрямую.
2. Сначала добавьте `category` в область строк, а затем `product` в область строк. Добавьте `amount` в область данных.
3. Получите объект `PivotField` поля `category` из коллекции полей строк сводной таблицы с помощью `pivotTable.GetRowFields().Get("category")`.
4. Вызовите `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова прочитайте значение `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` и убедитесь, что оно равно `true`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы позже развернуть тот же элемент, вызовите `SetIsDetailHidden(false)` и повторно вызовите `pivotTable.CalculateData()`.
Ожидаемая структура до сворачивания `fruit`:
- `fruit` имеет промежуточный итог `105` и отображает `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- `vegetable` имеет промежуточный итог `60` и отображает `carrot` со значением `20` и `potato` со значением `40`.
- `Grand Total` равен `165`.
После сворачивания только `fruit`:
- Дочерние строки элемента `fruit` скрыты, а в строке `fruit` отображается `105`.
- Элемент `vegetable` остается развернутым и отображает `60`; при этом `carrot` отображает `20`, а `potato` — `40`.
- Значение `Grand Total` остается равным `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.HideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.ShowAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Примените операцию к внешнему полю `category`, чтобы затронуть внутренние детали `product` под каждой категорией. После каждой операции вызывайте `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Получите объект `PivotField` поля `category` из коллекции полей строк с помощью `pivotTable.GetRowFields().Get("category")`.
3. Вызовите `categoryField.HideAllDetails()` без аргументов.
4. Вызовите `pivotTable.CalculateData()`.
5. Убедитесь, что отображаются только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.ShowAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.CalculateData()`.
8. Убедитесь, что полная структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная структура содержит `fruit` со значением `105`, `apple` со значением `50`, `banana` со значением `30`, `cherry` со значением `25`, `vegetable` со значением `60`, `carrot` со значением `20`, `potato` со значением `40` и `Grand Total` со значением `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.GetShowDrill()` и `PivotTable.SetShowDrill(bool)` обеспечивают доступ к свойству типа `bool`, значение которого по умолчанию равно `true`. Оно соответствует параметру Excel **«Показывать кнопки разворачивания/сворачивания»** в окне «Параметры сводной таблицы».
Вызовите `SetShowDrill(false)`, чтобы скрыть расположенные рядом с метками строк кнопки `+` и `-`, предназначенные для разворачивания и сворачивания. Свойство хранится в определении PivotTable как атрибут `showDrill` и сохраняется при сохранении и повторной загрузке рабочей книги.
Свойство `ShowDrill` управляет только видимостью кнопок и не изменяет состояние элементов сводной таблицы (развернуты они или свернуты). Не путайте `ShowDrill` с `EnableDrilldown`, доступ к которому осуществляется через `PivotTable.GetEnableDrilldown()` и `PivotTable.SetEnableDrilldown(bool)`. Параметр `EnableDrilldown` управляет возможностью детализации до исходных строк при двойном щелчке, а не отображением элементов управления разворачиванием структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение параметра:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Убедитесь, что значение `GetShowDrill()` у новой сводной таблицы равно `true`.
3. Вызовите `pivotTable.SetShowDrill(false)`, не изменяя `EnableDrilldown`.
4. Вызовите `pivotTable.CalculateData()`, чтобы обновить структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Повторно откройте сохраненную рабочую книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что значение `GetShowDrill()` по-прежнему равно `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют прежнее состояние: развернуты они или свернуты. Поскольку в примере ни один элемент явно не свернут, структура, развернутая по умолчанию, остается развернутой.

```cpp
#include "Aspose.Cells.h"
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/cpp/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/cpp/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}