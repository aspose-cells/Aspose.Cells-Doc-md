---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле в сводной таблице Excel по меткам, по общим итогам поля данных или по значениям выбранной строки или столбца, а также как считывать параметры автоматической сортировки с помощью Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, сводная таблица, автоматическая сортировка, PivotField, sort_by, SortOrder, sort_setting, общие итоги, Python, сводная таблица Excel
type: docs
weight: 110
url: /ru/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию элементы поля сводной таблицы сохраняют исходный порядок. Aspose.Cells позволяет автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.sort_by`, которые соответствуют параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.sort_by(SortOrder)` сортирует элементы по их подписям, то есть по меткам.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` сортирует элементы по значениям поля данных. Передайте `None` в качестве аргумента `cell_name`, чтобы ранжировать элементы по общим итогам, либо укажите имя ячейки в столбце или строке значений, чтобы ранжировать элементы только по выбранному столбцу или строке.
- `PivotField.sort_setting` возвращает примененную конфигурацию автоматической сортировки в виде объекта `PivotFieldSortSetting`.
Аргумент `field_sorted_by` — это индекс поля данных (индексация начинается с нуля), по значениям которого ранжируются элементы. Следовательно, `0` соответствует первому полю в области данных, а `1` — второму. В перечислении `SortOrder` определены значения `ASCENDING`, `DESCENDING` и `NATURAL`, причем `NATURAL` сохраняет исходный порядок элементов.
После применения сортировки вызовите `pivot_table.calculate_data()`, чтобы отображаемая область сводной таблицы отражала новый порядок элементов. Коллекция `pivot_field.pivot_items` данного поля сохраняет исходный порядок; переупорядочиваются только отображаемые строки и столбцы, поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`PivotField.is_auto_sort`, `PivotField.is_ascend_sort`, `PivotField.auto_sort_field` и `PivotField.non_auto_sort_default` являются устаревшими. Перегрузка `sort_by(SortOrder, int)` с двумя аргументами и перегрузка `sort_by(SortOrder, int, PivotLineType, str)` с четырьмя аргументами также устарели. Используйте вместо них методы `sort_by` с одним и тремя аргументами вместе с `PivotField.sort_setting`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, трудно просматривать. Сортировка поля строк по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- Отчет о продажах удобнее воспринимать, когда лучшие показатели отображаются первыми. Сортировка поля строк по общим итогам поля данных по убыванию перемещает наибольший итог наверх.
- Когда сводная таблица размещает поле в области столбцов, часто требуется ранжирование только по одной строке, например по показателям отдельного квартала или региона. Сортировка по выбранной строке или столбцу ранжирует элементы по значениям этой конкретной строки или столбца, а не по общим итогам.
- Сценарий, в котором сохраненные рабочие книги открываются повторно, позволяет проверить имеющуюся конфигурацию автоматической сортировки через `PivotField.sort_setting` без повторного применения сортировки.

## **Сортировка по меткам**
`PivotField.sort_by(SortOrder)` сортирует элементы поля сводной таблицы по их подписям. При применении к полю строк после вызова `pivot_table.calculate_data()` метки строк отображаются в алфавитном порядке по возрастанию.
В исходных данных указаны три региона в неалфавитном порядке: `West`, `East` и `North`. Столбец `sales` является единственным полем данных.
Выполните следующие действия, чтобы отсортировать поле строк по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.pivot_tables.add("=A1:C7", 1, 4)` и используйте возвращенный объект `PivotTable` непосредственно.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Один раз вызовите `pivot_table.calculate_data()`, чтобы сформировалось тело сводной таблицы.
4. Вызовите `region_field.sort_by(SortOrder.ASCENDING)` для поля строк.
5. Снова вызовите `pivot_table.calculate_data()` и прочитайте отображаемые метки строк.
6. Сохраните рабочую книгу как `outputAutoSortByLabel.xlsx`.
Порядок отображаемых строк меняется с исходного `West`, `East`, `North` на алфавитный порядок, показанный ниже.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
Если для поля уже задана конфигурация автоматической сортировки по значениям, вызов `sort_by(SortOrder)` с одним аргументом изменяет только направление сортировки в этой конфигурации, но не переключает поле обратно на сортировку по меткам. Проверьте `PivotField.sort_setting.is_sort_by_labels`, чтобы подтвердить активный режим.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` ранжирует элементы поля сводной таблицы по значениям поля данных, а не по их подписям. Если `cell_name` имеет значение `None`, элементы ранжируются по общим итогам поля данных, заданного параметром `field_sorted_by`.
В примере данных общие итоги по регионам составляют: `West` — `60`, `East` — `70`, `North` — `80`. Поэтому сортировка по общим итогам по убыванию перемещает `North` наверх.
Выполните следующие действия, чтобы отсортировать поле строк по общим итогам:
1. Создайте тот же образец сводной таблицы, добавив `region` в область строк, а `sales` — как единственное поле данных.
2. Один раз вызовите `pivot_table.calculate_data()`, чтобы сформировалось тело сводной таблицы.
3. Вызовите `region_field.sort_by(SortOrder.DESCENDING, 0, None)`, чтобы отсортировать регионы по общим итогам поля данных с индексом `0`.
4. Снова вызовите `pivot_table.calculate_data()` и прочитайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortByGrandTotal.xlsx`.
Порядок отображаемых строк меняется с `West`, `East`, `North` на приведенный ниже рейтинг.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **Сортировка по выбранной строке или столбцу**
Та же перегрузка с тремя аргументами ранжирует элементы по значениям одного выбранного столбца или строки, если `cell_name` задает ячейку в пределах этого столбца или строки. Для поля строк подходит любая ячейка столбца значений: ячейка тела, ячейка общего итога или ячейка заголовка столбца, поскольку Aspose.Cells определяет, к какому столбцу относится ячейка. Аналогично для поля столбцов подходит любая ячейка строки значений. В приведенных ниже примерах используется ячейка общего итога. Ячейка за пределами столбцов значений, например ячейка метки строки или ячейка за пределами области сводной таблицы, приводит к возникновению `ArgumentOutOfRangeException`.
В этом примере `quarter` размещается в области столбцов. Сформированная сводная таблица начинается с ячейки `E2`, поэтому заголовки кварталов находятся в строке `3`, строки регионов занимают строки с `4` по `6`, а строка общего итога находится в строке `7`. В столбце `G` находятся значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Выполните следующие действия, чтобы отсортировать поле строк по выбранному столбцу:
1. Создайте образец сводной таблицы, добавив `region` в область строк, `quarter` в область столбцов и `sales` в область данных.
2. Один раз вызовите `pivot_table.calculate_data()`, чтобы сформировалось тело сводной таблицы.
3. Вызовите `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")`, чтобы ранжировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivot_table.calculate_data()` и прочитайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortBySelectedColumn.xlsx`.
Для `Q2` значения равны `60` для `East`, `50` для `North` и `20` для `West`, поэтому сортировка по убыванию дает порядок, показанный ниже.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

Поле столбцов сортируется аналогично, но выбранная ячейка в этом случае определяет строку. Столбец общего итога — это столбец `H`, а строка `West` — строка `4`, поэтому `H4` является ячейкой общего итога строки `West`. В строке `West` значение `Q1` равно `40`, а `Q2` — `20`, поэтому сортировка по этой строке по убыванию размещает `Q1` перед `Q2`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **Получение параметров автоматической сортировки**
`PivotField.sort_setting` возвращает конфигурацию автоматической сортировки, примененную к полю в данный момент, в виде объекта `PivotFieldSortSetting`. Ее члены показывают, как сортируется поле:
- `sort_type` возвращает направление сортировки `SortOrder`, например `SortOrder.ASCENDING` или `SortOrder.DESCENDING`. Для нового поля возвращается `SortOrder.NATURAL`, сохраняющий исходный порядок элементов.
- `is_sort_by_labels` возвращает `True`, если элементы сортируются по их подписям.
- `sort_by` возвращает индекс поля данных (индексация начинается с нуля), по значениям которого ранжируются элементы, или `-1`, если поле сортируется по меткам.
- `cell` возвращает имя ячейки, определяющей выбранный столбец или строку значений, либо `None` для сортировки по меткам и общим итогам.
- `line_type_sorted_by` возвращает `PivotLineType.GRAND_TOTAL`, когда элементы ранжируются по общим итогам, и `PivotLineType.REGULAR`, когда они ранжируются по выбранной строке или столбцу. При сортировке по меткам также возвращается `PivotLineType.GRAND_TOTAL`, поэтому режимы различаются с помощью `is_sort_by_labels`.
- `is_simple_sort` возвращает `True` для нового поля и сохраняет значение `True` после применения методов `sort_by`.
При выводе члены, значения которых являются перечислениями, отображаются как целые числа: `SortOrder.ASCENDING` — `0`, `SortOrder.DESCENDING` — `1`, `SortOrder.NATURAL` — `2`, `PivotLineType.REGULAR` — `0`, `PivotLineType.SUBTOTAL` — `1`, `PivotLineType.GRAND_TOTAL` — `2`. Выведенные в примере ниже числа соответствуют этим константам.
Конфигурация сохраняется вместе со сводной таблицей и остается после сохранения и повторной загрузки рабочей книги.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/python-net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-net/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/python-net/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}