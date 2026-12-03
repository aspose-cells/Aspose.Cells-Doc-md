---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы полей сводной таблицы Excel, управлять отображением деталей для всего поля, а также настраивать видимость кнопок разворачивания/сворачивания с помощью Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python через .NET, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, show_drill, is_detail_hidden, Python, сводная таблица Excel
type: docs
weight: 100
url: /ru/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает иерархическую структуру. Если в ней есть внешнее поле `category` и внутреннее поле `product`, каждый элемент категории `category` содержит под собой соответствующие элементы поля `product`.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.is_detail_hidden` управляет состоянием развернутости или свернутости отдельного элемента сводной таблицы.
- `PivotField.show_all_details()` и `PivotField.hide_all_details()` управляют отображением деталей всех элементов поля.
- `PivotTable.show_drill` управляет отображением кнопок разворачивания и сворачивания `+` и `-` в области меток строк.
Состояние элементов и видимость кнопок — независимые настройки. Установка `show_drill` в `false` скрывает кнопки разворачивания и сворачивания, но не разворачивает и не сворачивает ни один элемент сводной таблицы.

{{% alert color="primary" %}}
`PivotField.show_all_details()` и `PivotField.hide_all_details()` являются методами без параметров, которые необходимо вызывать для нужного экземпляра `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая два или более поля в области строк, например `category` и `product`, отображает каждый внешний элемент категории, а под ним — соответствующие внутренние элементы поля `product`.
- Объемные иерархические структуры могут быть сложны для просмотра. Свертывание выбранных элементов формирует отчет, в котором сначала отображаются итоги, при этом пользователи могут при необходимости развернуть соответствующие элементы.
- Aspose.Cells поддерживает управление на уровне элементов с помощью `PivotItem.is_detail_hidden`, управление на уровне поля с помощью `PivotField.show_all_details()` и `PivotField.hide_all_details()`, а также управление видимостью кнопок разворачивания и сворачивания с помощью `PivotTable.show_drill`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.is_detail_hidden` — логическое свойство, значение которого можно задавать. Установите его равным `true`, чтобы свернуть элемент и скрыть строки, формируемые внутренним полем строк. Установите его равным `false`, чтобы развернуть элемент и снова отобразить эти строки.
В демонстрационной структуре внешним полем строк является `category`, а внутренним — `product`. Получите элемент `fruit` с помощью строкового индексатора `PivotItemCollection`, например `field.pivot_items["fruit"]`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте демонстрационную сводную таблицу с помощью `sheet.pivot_tables.add("=A1:C6", 1, 4)` и используйте возвращенный объект `PivotTable` непосредственно.
2. Сначала добавьте `category` в область строк, а затем `product`. Добавьте `amount` в область данных.
3. Получите объект `PivotField` для поля `category` из коллекции полей строк сводной таблицы.
4. Установите `field.pivot_items["fruit"].is_detail_hidden` равным `true`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivot_table.calculate_data()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова прочитайте значение `field.pivot_items["fruit"].is_detail_hidden` и убедитесь, что оно равно `true`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы позже развернуть этот же элемент, присвойте свойству `is_detail_hidden` значение `false` и снова вызовите `pivot_table.calculate_data()`.
Ожидаемая структура до сворачивания `fruit` имеет следующий вид:
- `fruit` имеет промежуточный итог `105` и отображает `apple` с `50`, `banana` с `30` и `cherry` с `25`.
- `vegetable` имеет промежуточный итог `60` и отображает `carrot` с `20` и `potato` с `40`.
- Значение `Grand Total` равно `165`.
После сворачивания только `fruit`:
- Строки с дочерними элементами `fruit` скрыты, а в строке `fruit` отображается `105`.
- `vegetable` остается развернутым и отображает `60`; для `carrot` отображается `20`, а для `potato` — `40`.
- Значение `Grand Total` остается равным `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.hide_all_details()` сворачивает все элементы выбранного поля, а `PivotField.show_all_details()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Примените эту операцию к внешнему полю `category`, чтобы затронуть внутренние элементы `product` под каждой категорией. После каждой операции вызывайте `pivot_table.calculate_data()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте ту же демонстрационную сводную таблицу, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Получите объект `PivotField` для поля `category` из коллекции полей строк.
3. Вызовите `category_field.hide_all_details()` без аргументов.
4. Вызовите `pivot_table.calculate_data()`.
5. Убедитесь, что отображаются только `fruit` с `105`, `vegetable` с `60` и `Grand Total` с `165`.
6. Вызовите `category_field.show_all_details()` без аргументов.
7. Снова вызовите `pivot_table.calculate_data()`.
8. Убедитесь, что полная структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная структура содержит `fruit` с `105`, `apple` с `50`, `banana` с `30`, `cherry` с `25`, `vegetable` с `60`, `carrot` с `20`, `potato` с `40` и `Grand Total` с `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.show_drill` — простое логическое свойство со значением по умолчанию `true`. Оно соответствует параметру Excel **Показать кнопки разворачивания/сворачивания** в окне **Параметры сводной таблицы**.
Установите `show_drill` в `false`, чтобы скрыть кнопки разворачивания и сворачивания `+` и `-` рядом с метками строк. Свойство хранится в определении сводной таблицы как атрибут `showDrill` и сохраняется при сохранении и повторной загрузке рабочей книги.
`show_drill` управляет только видимостью кнопок и не изменяет состояние развернутости или свернутости элементов сводной таблицы. Не путайте его с `enable_drilldown`, который управляет переходом к исходным строкам двойным щелчком, а не отображением элементов управления разворачиванием структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение настройки:
1. Создайте ту же демонстрационную сводную таблицу, добавив `category` и `product` в область строк в указанном порядке, а `amount` — в область данных.
2. Убедитесь, что значение `show_drill` новой сводной таблицы равно `true`.
3. Установите `pivot_table.show_drill` в `false`, не изменяя `enable_drilldown`.
4. Вызовите `pivot_table.calculate_data()`, чтобы обновить структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Повторно откройте сохраненную рабочую книгу, проверьте первую сводную таблицу, расположенную на первом рабочем листе, и убедитесь, что `show_drill` по-прежнему имеет значение `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Свернутость или развернутость элементов сводной таблицы сохраняется. Поскольку в примере ни один элемент явно не свернут, структура по умолчанию остается развернутой.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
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
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/python-net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-net/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/python-net/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}