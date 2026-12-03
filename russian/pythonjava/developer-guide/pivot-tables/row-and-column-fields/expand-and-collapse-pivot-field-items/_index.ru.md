---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы полей сводной таблицы Excel, управлять отображением подробных данных всех элементов поля и видимостью кнопок разворачивания/сворачивания с помощью Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, showDrill, isDetailHidden, Python, сводная таблица Excel
type: docs
weight: 100
url: /ru/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает иерархическую структуру. В иерархической структуре, содержащей внешнее поле `category` и внутреннее поле `product`, каждому элементу `category` соответствуют расположенные под ним элементы `product`.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.isDetailHidden()` и `PivotItem.setDetailHidden()` позволяют проверить и изменить состояние отдельного элемента сводной таблицы: развернут он или свернут.
- `PivotField.showAllDetails()` и `PivotField.hideAllDetails()` управляют отображением подробных данных всех элементов поля.
- `PivotTable.getShowDrill()` и `PivotTable.setShowDrill()` определяют, отображаются ли кнопки разворачивания/сворачивания `+` и `-` в области меток строк.
Состояние элементов и видимость кнопок регулируются независимо. Если задать параметру отображения кнопок разворачивания/сворачивания значение `False`, кнопки будут скрыты, но элементы сводной таблицы не будут развернуты или свернуты.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` и `PivotField.hideAllDetails()` являются методами без параметров, которые необходимо вызывать на нужном экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая два или более полей в области строк, например `category` и `product`, отображает каждый внешний элемент `category` с соответствующими внутренними элементами `product` под ним.
- При большом количестве элементов иерархическую структуру может быть трудно просматривать. Сворачивание выбранных элементов позволяет сформировать отчет, в котором на первом месте отображаются сводные данные, сохраняя возможность развернуть нужные элементы.
- Aspose.Cells поддерживает управление отдельными элементами с помощью `PivotItem.isDetailHidden()` и `PivotItem.setDetailHidden()`, целым полем с помощью `PivotField.showAllDetails()` и `PivotField.hideAllDetails()`, а также видимостью кнопок разворачивания/сворачивания с помощью `PivotTable.getShowDrill()` и `PivotTable.setShowDrill()`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.isDetailHidden()` сообщает, развернут или свернут отдельный элемент сводной таблицы, а `PivotItem.setDetailHidden()` изменяет его состояние. Передайте `True`, чтобы свернуть элемент и скрыть строки, добавляемые внутренним полем строк. Передайте `False`, чтобы развернуть элемент и снова отобразить эти строки.
В примере `category` используется как внешнее поле строк, а `product` — как внутреннее. Получите элемент `fruit` из коллекции `PivotItemCollection`, например с помощью `field.getPivotItems().get("fruit")`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте пример сводной таблицы с помощью `sheet.getPivotTables().add("=A1:C6", 1, 4)` и используйте возвращенный объект `PivotTable` напрямую.
2. Сначала добавьте `category` в область строк, затем добавьте `product` в область строк. Добавьте `amount` в область данных.
3. Получите объект `PivotField` для `category` из коллекции полей строк сводной таблицы.
4. Вызовите `field.getPivotItems().get("fruit").setDetailHidden(True)`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.calculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова вызовите `field.getPivotItems().get("fruit").isDetailHidden()` и убедитесь, что значение равно `True`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы впоследствии развернуть тот же элемент, вызовите `field.getPivotItems().get("fruit").setDetailHidden(False)` и повторно вызовите `pivotTable.calculateData()`.
Ожидаемая структура до сворачивания `fruit` выглядит следующим образом:
- `fruit` имеет промежуточный итог `105` и отображает `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- `vegetable` имеет промежуточный итог `60` и отображает `carrot` со значением `20` и `potato` со значением `40`.
- Значение `Grand Total` равно `165`.
После сворачивания только элемента `fruit`:
- Дочерние строки элемента `fruit` скрыты, а в строке `fruit` отображается значение `105`.
- `vegetable` остается развернутым и отображает `60`; для `carrot` отображается `20`, а для `potato` — `40`.
- Значение `Grand Total` по-прежнему равно `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.hideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.showAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Применяйте операцию к внешнему полю `category`, чтобы изменять состояние подробных данных внутреннего поля `product` под каждой категорией. После каждой операции вызывайте `pivotTable.calculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же пример сводной таблицы, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Получите объект `PivotField` для `category` из коллекции полей строк.
3. Вызовите `categoryField.hideAllDetails()` без аргументов.
4. Вызовите `pivotTable.calculateData()`.
5. Убедитесь, что отображаются только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.showAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.calculateData()`.
8. Убедитесь, что полная иерархическая структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная иерархическая структура содержит `fruit` со значением `105`, `apple` со значением `50`, `banana` со значением `30`, `cherry` со значением `25`, `vegetable` со значением `60`, `carrot` со значением `20`, `potato` со значением `40` и `Grand Total` со значением `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable` предоставляет параметр отображения кнопок разворачивания/сворачивания в виде обычного логического значения с помощью `getShowDrill()` и `setShowDrill()`. Значение по умолчанию — `True`. Параметр соответствует параметру Excel **«Показывать кнопки разворачивания/сворачивания»** в разделе «Параметры сводной таблицы».
Вызовите `pivotTable.setShowDrill(False)`, чтобы скрыть кнопки разворачивания/сворачивания `+` и `-` рядом с метками строк. Параметр сохраняется в определении сводной таблицы как атрибут `showDrill` и не изменяется при сохранении и повторной загрузке рабочей книги.
Параметр отображения кнопок разворачивания/сворачивания управляет только их видимостью. Он не изменяет, какие элементы сводной таблицы развернуты, а какие свернуты. Не путайте его с `PivotTable.getEnableDrilldown()` и `PivotTable.setEnableDrilldown()`, которые управляют переходом к исходным строкам двойным щелчком, а не отображением элементов управления разворачиванием иерархии.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение параметра:
1. Создайте тот же пример сводной таблицы, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Убедитесь, что `pivotTable.getShowDrill()` возвращает `True` для новой сводной таблицы.
3. Вызовите `pivotTable.setShowDrill(False)`, не изменяя параметр перехода к исходным данным двойным щелчком, доступный через `getEnableDrilldown()` и `setEnableDrilldown()`.
4. Вызовите `pivotTable.calculateData()`, чтобы обновить структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Снова откройте сохраненную рабочую книгу, получите первый объект `PivotTable` на первом рабочем листе и убедитесь, что `pivotTable.getShowDrill()` по-прежнему возвращает `False`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют прежнее состояние развернутости или свернутости. Поскольку в примере ни один элемент явно не свернут, развернутая по умолчанию иерархическая структура остается развернутой.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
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
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/python-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-java/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/python-java/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}