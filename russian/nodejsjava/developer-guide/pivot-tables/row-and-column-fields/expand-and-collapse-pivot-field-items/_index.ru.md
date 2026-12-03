---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы полей сводной таблицы Excel, управлять деталями всего поля сводной таблицы и контролировать отображение кнопок разворачивания и сворачивания с помощью Aspose.Cells for Node.js через Java.
keywords: Aspose.Cells, Node.js через Java, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, сводная таблица Excel
type: docs
weight: 100
url: /ru/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает иерархическую структуру. В структуре, содержащей внешнее поле `category` и внутреннее поле `product`, каждая категория содержит под собой соответствующие элементы `product`.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.setDetailHidden(Boolean)` управляет состоянием развернутости или свернутости отдельного элемента сводной таблицы.
- `PivotField.showAllDetails()` и `PivotField.hideAllDetails()` управляют отображением деталей всех элементов поля.
- `PivotTable.setShowDrill(Boolean)` управляет отображением кнопок разворачивания и сворачивания `+` и `-` в области ярлыков строк.
Состояние элементов и видимость кнопок являются независимыми аспектами. Вызов `pivotTable.setShowDrill(false)` скрывает кнопки разворачивания и сворачивания, но не изменяет состояние развернутости или свернутости элементов сводной таблицы.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` и `PivotField.hideAllDetails()` являются методами без параметров, которые необходимо вызывать для требуемого экземпляра `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая два или более поля в области строк, например `category` и `product`, отображает каждую внешнюю категорию из поля `category` вместе с соответствующими внутренними элементами из поля `product` под ней.
- Большие иерархические структуры могут затруднять просмотр. Свертывание выбранных элементов позволяет сформировать отчет, в котором сначала отображаются сводные данные, сохраняя возможность развернуть нужные элементы при необходимости.
- Aspose.Cells поддерживает управление отдельными элементами с помощью `PivotItem.setDetailHidden(Boolean)`, управление всем полем с помощью `PivotField.showAllDetails()` и `PivotField.hideAllDetails()`, а также управление видимостью кнопок разворачивания и сворачивания с помощью `PivotTable.setShowDrill(Boolean)`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.setDetailHidden(Boolean)` управляет состоянием скрытия деталей отдельного элемента сводной таблицы. Передайте `true`, чтобы свернуть элемент и скрыть строки, формируемые внутренним полем строк. Передайте `false`, чтобы развернуть элемент и снова отобразить эти строки.
В образце иерархической структуры внешним полем строк служит `category`, а внутренним — `product`. Получите элемент `fruit` с помощью строкового индексатора `PivotItemCollection`, например `field.getPivotItems().get("fruit")`.
Для управления отдельным элементом используйте следующую последовательность:
1. Создайте образец сводной таблицы с помощью `sheet.getPivotTables().add("=A1:C6", 1, 4)` и используйте возвращенный объект `PivotTable` напрямую.
2. Сначала добавьте `category` в область строк, затем `product`. Добавьте `amount` в область данных.
3. Получите объект `PivotField` для поля `category` из коллекции полей строк сводной таблицы.
4. Вызовите `field.getPivotItems().get("fruit").setDetailHidden(true)`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.calculateData()`, чтобы пересчитать данные и обновить отображаемую структуру сводной таблицы.
6. Снова вызовите `field.getPivotItems().get("fruit").isDetailHidden()` и убедитесь, что его значение равно `true`.
7. Сохраните рабочую книгу с помощью `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
Чтобы впоследствии развернуть этот же элемент, вызовите для него `setDetailHidden(false)` и повторно выполните `pivotTable.calculateData()`.
Ожидаемая структура до сворачивания `fruit` имеет следующий вид:
- `fruit` имеет промежуточный итог `105` и отображает `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- `vegetable` имеет промежуточный итог `60` и отображает `carrot` со значением `20` и `potato` со значением `40`.
- `Grand Total` равен `165`.
После сворачивания только `fruit`:
- Дочерние строки элемента `fruit` скрыты, а в строке `fruit` отображается `105`.
- Элемент `vegetable` остается развернутым и отображает `60`, при этом `carrot` показывает `20`, а `potato` — `40`.
- `Grand Total` по-прежнему равен `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.hideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.showAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода вызываются без аргументов.
Примените операцию к внешнему полю `category`, чтобы затронуть внутренние элементы `product`, отображаемые под каждой категорией. После каждой операции вызывайте `pivotTable.calculateData()`, чтобы обновить отображаемую структуру.
Для управления всем полем используйте следующую последовательность:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Получите объект `PivotField` поля `category` из коллекции полей строк.
3. Вызовите `categoryField.hideAllDetails()` без аргументов.
4. Вызовите `pivotTable.calculateData()`.
5. Убедитесь, что отображаются только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.showAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.calculateData()`.
8. Убедитесь, что полная иерархическая структура восстановлена.
9. Сохраните рабочую книгу с помощью `workbook.save("outputExpandCollapsePivotField.xlsx")`.
Восстановленная структура содержит `fruit` со значением `105`, `apple` со значением `50`, `banana` со значением `30`, `cherry` со значением `25`, `vegetable` со значением `60`, `carrot` со значением `20`, `potato` со значением `40` и `Grand Total` со значением `165`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.getShowDrill()` и `PivotTable.setShowDrill(Boolean)` обращаются к обычному свойству типа `Boolean`, значение которого по умолчанию равно `true`. Оно соответствует параметру **Показывать кнопки разворачивания и сворачивания** в разделе «Параметры сводной таблицы».
Вызовите `pivotTable.setShowDrill(false)`, чтобы скрыть кнопки разворачивания и сворачивания `+` и `-` рядом с ярлыками строк. Это свойство сохраняется в определении сводной таблицы как атрибут `showDrill` и не изменяется при сохранении и повторной загрузке рабочей книги.
`getShowDrill()` управляет только видимостью кнопок. Он не изменяет состояние развернутости или свернутости элементов сводной таблицы. Не путайте его с `getEnableDrilldown()` и `setEnableDrilldown(Boolean)`, которые управляют доступом к исходным строкам по двойному щелчку, а не отображением элементов управления разворачиванием структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение параметра:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Убедитесь, что `pivotTable.getShowDrill()` возвращает `true` для новой сводной таблицы.
3. Вызовите `pivotTable.setShowDrill(false)`, не изменяя параметр `EnableDrilldown`.
4. Вызовите `pivotTable.calculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
5. Сохраните рабочую книгу с помощью `workbook.save("outputShowDrillButtons.xlsx")`.
6. Снова откройте сохраненную рабочую книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что `getShowDrill()` возвращает `false`.
Кнопки `+` и `-` больше не отображаются рядом с ярлыками строк. Элементы сводной таблицы сохраняют прежнее состояние развернутости или свернутости. Поскольку в примере ни один элемент явно не свернут, структура по умолчанию остается развернутой.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-java/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}