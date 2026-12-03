---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы поля сводной таблицы Excel, управлять деталями всего поля сводной таблицы и контролировать кнопки разворачивания/сворачивания с помощью Aspose.Cells for Java.
keywords: Aspose.Cells, Java, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, showDrill, isDetailHidden, сводная таблица Excel
type: docs
weight: 100
url: /ru/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображается в виде иерархической структуры. Если в ней есть внешнее поле `category` и внутреннее поле `product`, под каждым элементом категории отображаются соответствующие вложенные элементы продуктов.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.isDetailHidden()` и `PivotItem.setDetailHidden(boolean)` управляют состоянием отдельного элемента сводной таблицы: развернут он или свернут.
- `PivotField.showAllDetails()` и `PivotField.hideAllDetails()` управляют деталями всех элементов поля.
- `PivotTable.getShowDrill()` и `PivotTable.setShowDrill(boolean)` управляют отображением кнопок разворачивания `+` и сворачивания `-` в области меток строк.
Состояние элементов и видимость кнопок регулируются независимо. Вызов `pivotTable.setShowDrill(false)` скрывает кнопки разворачивания/сворачивания, но не разворачивает и не сворачивает элементы сводной таблицы.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` и `PivotField.hideAllDetails()` являются методами без параметров, которые необходимо вызывать на требуемом экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая два или более полей в области строк, например `category` и `product`, отображает каждый внешний элемент категории вместе с соответствующими внутренними элементами продуктов под ним.
- Большие иерархические структуры могут быть сложно просматривать. Свертывание выбранных элементов позволяет сначала отобразить сводные данные, сохраняя возможность развернуть нужные элементы.
- Aspose.Cells поддерживает управление на уровне элементов с помощью `PivotItem.isDetailHidden()` и `PivotItem.setDetailHidden(boolean)`, управление всем полем с помощью `PivotField.showAllDetails()` и `PivotField.hideAllDetails()`, а также управление видимостью кнопок разворачивания/сворачивания с помощью `PivotTable.getShowDrill()` и `PivotTable.setShowDrill(boolean)`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.isDetailHidden()` возвращает состояние элемента: развернут он или свернут, а `PivotItem.setDetailHidden(boolean)` изменяет его. Установите значение `true`, чтобы свернуть элемент и скрыть строки, которые формирует внутреннее поле строк. Установите значение `false`, чтобы развернуть элемент и снова отобразить эти строки.
В примере `category` используется как внешнее поле строк, а `product` — как внутреннее поле строк. Получите элемент `fruit` с помощью строкового индексатора `PivotItemCollection`, например `field.getPivotItems().get("fruit")`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте образец сводной таблицы с помощью `sheet.getPivotTables().add("=A1:C6", 1, 4)` и непосредственно используйте возвращенный объект `PivotTable`.
2. Сначала добавьте `category` в область строк, затем добавьте `product` в область строк. Добавьте `amount` в область данных.
3. Получите поле `category` типа `PivotField` из коллекции полей строк сводной таблицы.
4. Вызовите `field.getPivotItems().get("fruit").setDetailHidden(true)`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.calculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова получите значение `field.getPivotItems().get("fruit").isDetailHidden()` и убедитесь, что оно равно `true`.
7. Сохраните книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы позже развернуть тот же элемент, вызовите `field.getPivotItems().get("fruit").setDetailHidden(false)` и еще раз вызовите `pivotTable.calculateData()`.
Ожидаемая структура до сворачивания `fruit` имеет следующий вид:
- Для `fruit` отображается промежуточный итог `105`, а также `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- Для `vegetable` отображается промежуточный итог `60`, а также `carrot` со значением `20` и `potato` со значением `40`.
- Итог `Grand Total` равен `165`.
После сворачивания только `fruit`:
- Дочерние строки `fruit` скрыты, а в строке `fruit` отображается `105`.
- `vegetable` остается развернутым и отображает `60`, при этом `carrot` показывает `20`, а `potato` — `40`.
- Итог `Grand Total` остается равным `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.hideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.showAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Примените операцию к внешнему полю `category`, чтобы затронуть внутренние детали `product` под каждой категорией. После каждой операции вызывайте `pivotTable.calculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же образец сводной таблицы, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Получите поле `category` типа `PivotField` из коллекции полей строк.
3. Вызовите `categoryField.hideAllDetails()` без аргументов.
4. Вызовите `pivotTable.calculateData()`.
5. Убедитесь, что остались только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.showAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.calculateData()`.
8. Убедитесь, что полная структура восстановлена.
9. Сохраните книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная структура содержит `fruit` со значением `105`, `apple` — `50`, `banana` — `30`, `cherry` — `25`, `vegetable` — `60`, `carrot` — `20`, `potato` — `40` и `Grand Total` — `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.getShowDrill()` возвращает настройку видимости кнопок разворачивания/сворачивания, значение которой по умолчанию равно `true`. Она соответствует параметру Excel **«Показывать кнопки разворачивания/сворачивания»** в окне «Параметры сводной таблицы».
Вызовите `pivotTable.setShowDrill(false)`, чтобы скрыть кнопки разворачивания `+` и сворачивания `-` рядом с метками строк. Настройка сохраняется в определении сводной таблицы как атрибут `showDrill` и остается после сохранения и повторной загрузки книги.
Эта настройка управляет только видимостью кнопок. Она не определяет, какие элементы сводной таблицы развернуты, а какие свернуты. Не путайте ее с `PivotTable.getEnableDrilldown()` и `PivotTable.setEnableDrilldown(boolean)`, которые управляют детализацией до исходных строк при двойном щелчке, а не отображением средств разворачивания структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение настройки:
1. Создайте тот же образец сводной таблицы, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Убедитесь, что `pivotTable.getShowDrill()` возвращает `true` для новой сводной таблицы.
3. Вызовите `pivotTable.setShowDrill(false)`, не изменяя `pivotTable.getEnableDrilldown()`.
4. Вызовите `pivotTable.calculateData()`, чтобы обновить структуру сводной таблицы.
5. Сохраните книгу как `outputShowDrillButtons.xlsx`.
6. Повторно откройте сохраненную книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что `pivotTable.getShowDrill()` возвращает `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют прежнее состояние: развернуты или свернуты. Поскольку в примере ни один элемент явно не свернут, структура по умолчанию остается развернутой.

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
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/java/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/java/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}