---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы полей сводной таблицы Excel, управлять отображением деталей для всего поля сводной таблицы и контролировать отображение кнопок разворачивания/сворачивания с помощью Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, сводная таблица Excel
type: docs
weight: 100
url: /ru/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает иерархическую структуру. В иерархии, содержащей внешнее поле `category` и внутреннее поле `product`, под каждым элементом категории отображаются соответствующие элементы продукта.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.isDetailHidden` и `PivotItem.setIsDetailHidden(value)` управляют состоянием развернутости или свернутости отдельного элемента сводной таблицы.
- `PivotField.showAllDetails()` и `PivotField.hideAllDetails()` управляют отображением деталей всех элементов поля.
- `PivotTable.getShowDrill()` и `PivotTable.setShowDrill(value)` управляют отображением кнопок разворачивания/сворачивания `+` и `-` в области меток строк.
Состояние элементов и видимость кнопок регулируются независимо. Вызов `pivotTable.setShowDrill(false)` скрывает кнопки разворачивания/сворачивания, но не разворачивает и не сворачивает элементы сводной таблицы.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` и `PivotField.hideAllDetails()` являются методами без параметров, и их необходимо вызывать на нужном экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая в области строк два или более полей, например `category` и `product`, отображает каждый внешний элемент категории с расположенными под ним соответствующими внутренними элементами продукта.
- Большие иерархические структуры могут быть трудными для просмотра. Свертывание выбранных элементов позволяет сформировать отчет, в котором сначала отображаются сводные значения, при этом пользователи могут развернуть нужные элементы по мере необходимости.
- Aspose.Cells поддерживает управление на уровне отдельных элементов с помощью `PivotItem.isDetailHidden` и `PivotItem.setIsDetailHidden(value)`, на уровне всего поля с помощью `PivotField.showAllDetails()` и `PivotField.hideAllDetails()`, а также управление видимостью кнопок разворачивания/сворачивания с помощью `PivotTable.getShowDrill()` и `PivotTable.setShowDrill(value)`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.isDetailHidden` и `PivotItem.setIsDetailHidden(value)` позволяют получить и изменить состояние развернутости или свернутости отдельного элемента сводной таблицы. Установите значение `true`, чтобы свернуть элемент и скрыть строки, добавляемые внутренним полем строк. Установите значение `false`, чтобы развернуть элемент и снова отобразить эти строки.
В примере внешним полем строк служит `category`, а внутренним — `product`. Получите элемент `fruit` из коллекции `PivotItemCollection` по строковому ключу, например `field.getPivotItems().get("fruit")`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте образец сводной таблицы с помощью `sheet.getPivotTables().add("=A1:C6", 1, 4)` и используйте возвращенный объект `PivotTable`.
2. Сначала добавьте `category` в область строк, а затем `product`. Добавьте `amount` в область данных.
3. Получите объект `PivotField` для `category` из `pivotTable.getRowFields()`.
4. Вызовите `field.getPivotItems().get("fruit").setIsDetailHidden(true)`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.calculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова прочитайте значение с помощью `field.getPivotItems().get("fruit").isDetailHidden` и убедитесь, что оно равно `true`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы позже развернуть тот же элемент, вызовите `field.getPivotItems().get("fruit").setIsDetailHidden(false)` и повторно вызовите `pivotTable.calculateData()`.
Ожидаемая структура до сворачивания `fruit` выглядит следующим образом:
- Для `fruit` отображаются промежуточный итог `105` и элементы `apple` со значением `50`, `banana` — `30` и `cherry` — `25`.
- Для `vegetable` отображаются промежуточный итог `60` и элементы `carrot` со значением `20` и `potato` — `40`.
- `Grand Total` равен `165`.
После сворачивания только `fruit`:
- Дочерние строки элемента `fruit` скрыты, а в строке `fruit` отображается `105`.
- `vegetable` остается развернутым и отображает `60`, а также `carrot` — `20` и `potato` — `40`.
- `Grand Total` по-прежнему равен `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.hideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.showAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Примените операцию к внешнему полю `category`, чтобы были затронуты внутренние элементы `product`, расположенные под каждой категорией. После каждой операции вызывайте `pivotTable.calculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же образец сводной таблицы, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Получите объект `PivotField` для `category` из `pivotTable.getRowFields()`.
3. Вызовите `categoryField.hideAllDetails()` без аргументов.
4. Вызовите `pivotTable.calculateData()`.
5. Убедитесь, что отображаются только `fruit` с `105`, `vegetable` с `60` и `Grand Total` с `165`.
6. Вызовите `categoryField.showAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.calculateData()`.
8. Убедитесь, что полная структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная структура содержит `fruit` со значением `105`, `apple` — `50`, `banana` — `30`, `cherry` — `25`, `vegetable` — `60`, `carrot` — `20`, `potato` — `40` и `Grand Total` — `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.getShowDrill()` возвращает логическое значение, по умолчанию равное `true`, а `PivotTable.setShowDrill(value)` изменяет его. Этот параметр соответствует параметру Excel **«Показывать кнопки разворачивания/сворачивания»** в окне «Параметры сводной таблицы».
Вызовите `pivotTable.setShowDrill(false)`, чтобы скрыть расположенные рядом с метками строк кнопки разворачивания/сворачивания `+` и `-`. Это свойство хранится в определении сводной таблицы в виде атрибута `showDrill` и сохраняется при сохранении и повторной загрузке рабочей книги.
Параметр отображения кнопок разворачивания/сворачивания управляет только их видимостью. Он не изменяет состояние элементов сводной таблицы. Не путайте его с `PivotTable.getEnableDrilldown()` и `PivotTable.setEnableDrilldown(value)`, которые управляют переходом к исходным строкам при двойном щелчке, а не отображением элементов управления разворачиванием структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить, что параметр сохраняется:
1. Создайте тот же образец сводной таблицы, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Убедитесь, что для новой сводной таблицы `pivotTable.getShowDrill()` возвращает `true`.
3. Вызовите `pivotTable.setShowDrill(false)`, не изменяя значение, возвращаемое `pivotTable.getEnableDrilldown()`.
4. Вызовите `pivotTable.calculateData()`, чтобы обновить структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Повторно откройте сохраненную рабочую книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что `pivotTable.getShowDrill()` по-прежнему возвращает `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют прежнее состояние разворачивания. Поскольку в примере ни один элемент явно не свернут, развернутая по умолчанию структура остается развернутой.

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
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-cpp/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}