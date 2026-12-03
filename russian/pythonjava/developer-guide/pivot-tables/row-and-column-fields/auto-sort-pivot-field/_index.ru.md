---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически отсортировать поле сводной таблицы Excel по меткам, по итоговым значениям поля данных или по значениям выбранной строки или столбца, а также как получить параметры автосортировки с помощью Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Python via Java, сводная таблица, автосортировка, PivotField, sortBy, SortOrderType, getSortSetting, итоговые значения, Python, сводная таблица Excel
type: docs
weight: 110
url: /ru/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию поле сводной таблицы сохраняет элементы в исходном порядке. Aspose.Cells может автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.sortBy`, которые соответствуют параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.sortBy(SortOrderType)` сортирует элементы по их подписям, то есть выполняет сортировку по меткам.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` сортирует элементы по значениям поля данных. Передайте `None` в качестве аргумента `cellName`, чтобы ранжировать элементы по итоговым значениям, либо передайте имя ячейки внутри столбца или строки значений, чтобы ранжировать элементы только по выбранному столбцу или строке.
- `PivotField.getSortSetting()` считывает примененную конфигурацию автосортировки и возвращает объект `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` — это нумеруемый с нуля индекс поля данных, значения которого ранжируют элементы, поэтому `0` соответствует первому полю в области данных, а `1` — второму. `SortOrderType` предоставляет значения `ASCENDING`, `DESCENDING` и `NATURAL`, причем `NATURAL` сохраняет элементы в исходном порядке.
После применения сортировки вызовите `PivotTable.calculateData()`, чтобы отображаемая область PivotTable отражала новый порядок элементов. Коллекция `PivotField.getPivotItems()` самого поля сохраняет исходный порядок; переупорядочиваются только отображаемые строки и столбцы, поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` и `PivotField.getNonAutoSortDefault()` устарели. Двухаргументная перегрузка `sortBy(SortOrderType, int)` и четырехаргументная перегрузка `sortBy(SortOrderType, int, PivotLineType, String)` также устарели. Вместо них используйте одноаргументную и трехаргументную версии `sortBy` вместе с `PivotField.getSortSetting()`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, трудно просматривать. Сортировка поля строк по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- Отчет о продажах лучше всего читается, когда лидеры находятся в начале. Сортировка поля строк по итоговым значениям поля данных по убыванию перемещает наверх наибольшую сумму.
- Когда сводная таблица размещает поле в области столбцов, рейтинг часто важен только для одной строки, например для показателей отдельного квартала или региона. Сортировка по выбранной строке или столбцу ранжирует элементы по значениям этой конкретной строки или столбца, а не по итоговым значениям.
- Рабочий процесс, который повторно открывает сохраненные рабочие книги, может проверять существующую конфигурацию автосортировки с помощью `PivotField.getSortSetting()`, не применяя сортировку повторно.

## **Сортировка по меткам**
`PivotField.sortBy(SortOrderType)` сортирует элементы поля сводной таблицы по их подписям. При применении к полю строк метки строк выводятся в алфавитном порядке по возрастанию после вызова `PivotTable.calculateData()`.
В образце данных есть три региона в неалфавитном исходном порядке: `West`, `East` и `North`. Столбец `sales` — единственное поле данных.
Используйте следующую последовательность, чтобы отсортировать поле строк по меткам:
1. Создайте образец PivotTable с помощью `worksheet.getPivotTables().add("=A1:C7", 1, 4)` и используйте возвращенный объект `PivotTable` напрямую.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Один раз вызовите `pivotTable.calculateData()`, чтобы тело сводной таблицы было сформировано.
4. Вызовите `regionField.sortBy(SortOrderType.ASCENDING)` для поля строк.
5. Снова вызовите `pivotTable.calculateData()` и считайте отображаемые метки строк.
6. Сохраните книгу как `outputAutoSortByLabel.xlsx`.
Порядок отображаемых строк меняется с исходного порядка `West`, `East`, `North` на алфавитный порядок, показанный ниже.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Если в поле уже задана конфигурация автосортировки по значениям, вызов одноаргументного `sortBy(SortOrderType)` изменяет только направление этой конфигурации и не возвращает поле к сортировке по меткам. Чтобы проверить активный режим, используйте `PivotField.getSortSetting().isSortByLabels()`.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` ранжирует элементы поля сводной таблицы по значениям поля данных, а не по их подписям. Когда `cellName` равно `None`, элементы ранжируются по итоговым значениям поля данных, определяемого параметром `fieldSortedBy`.
В образце данных итоговые значения по регионам равны `60` для `West`, `70` для `East` и `80` для `North`. Поэтому сортировка по итоговым значениям по убыванию перемещает `North` наверх.
Используйте следующую последовательность, чтобы отсортировать поле строк по итоговым значениям:
1. Создайте тот же образец PivotTable, разместив `region` в области строк, а `sales` — как единственное поле данных.
2. Один раз вызовите `pivotTable.calculateData()`, чтобы тело сводной таблицы было сформировано.
3. Вызовите `regionField.sortBy(SortOrderType.DESCENDING, 0, None)`, чтобы поле данных с индексом `0` ранжировало регионы по их итоговым значениям.
4. Снова вызовите `pivotTable.calculateData()` и считайте отображаемые метки строк.
5. Сохраните книгу как `outputAutoSortByGrandTotal.xlsx`.
Порядок отображаемых строк меняется с `West`, `East`, `North` на приведенный ниже рейтинг.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Сортировка по выбранной строке или столбцу**
Та же трехаргументная перегрузка ранжирует элементы по значениям одного выбранного столбца или строки, если `cellName` задает ячейку внутри этого столбца или строки. Для поля строк подходит любая ячейка столбца значений: ячейка тела таблицы, ячейка итогов или ячейка заголовка столбца, поскольку Aspose.Cells определяет столбец по ячейке; аналогично для строки значений в случае поля столбцов. В примерах используется ячейка итогов. Ячейка за пределами столбцов значений, например ячейка метки строки или ячейка вне области сводной таблицы, приводит к исключению `IllegalArgumentException`.
Теперь в образце `quarter` размещено в области столбцов. Отображаемая сводная таблица начинается с ячейки `E2`, поэтому заголовки кварталов находятся в строке `3`, строки регионов занимают строки `4`—`6`, а строка итогов — строка `7`. Столбец `G` содержит значения `Q2`, поэтому `G7` является ячейкой итогов столбца `Q2`.
Используйте следующую последовательность, чтобы отсортировать поле строк по выбранному столбцу:
1. Создайте образец PivotTable, разместив `region` в области строк, `quarter` в области столбцов, а `sales` — в области данных.
2. Один раз вызовите `pivotTable.calculateData()`, чтобы тело сводной таблицы было сформировано.
3. Вызовите `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")`, чтобы ранжировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.calculateData()` и считайте отображаемые метки строк.
5. Сохраните книгу как `outputAutoSortBySelectedColumn.xlsx`.
Значения `Q2` составляют `60` для `East`, `50` для `North` и `20` для `West`, поэтому сортировка по убыванию дает порядок, показанный ниже.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Поле столбца сортируется таким же образом, но выбранная ячейка определяет строку. Итоговый столбец — `H`, а строка `West` — строка `4`, поэтому `H4` является ячейкой итогов строки `West`. В строке `West` значение `Q1` равно `40`, а `Q2` — `20`, поэтому сортировка этой строки по убыванию помещает `Q1` перед `Q2`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Получение параметров автоматической сортировки**
`PivotField.getSortSetting()` возвращает конфигурацию автосортировки, примененную к полю, в виде объекта `PivotFieldSortSetting`. Его члены сообщают, как выполняется сортировка поля:
- `getSortType()` возвращает направление `SortOrderType`, например `ASCENDING` или `DESCENDING`. Для нового поля возвращается `NATURAL`, которое сохраняет элементы в исходном порядке.
- `isSortByLabels()` возвращает `True`, когда элементы сортируются по их подписям.
- `getSortBy()` возвращает нумеруемый с нуля индекс поля данных, значения которого ранжируют элементы, или `-1`, если поле сортируется по меткам.
- `getCell()` возвращает имя ячейки, определяющей выбранный столбец или строку значений, либо `None` для сортировок по меткам и итоговым значениям.
- `getLineTypeSortedBy()` возвращает `PivotLineType.GRAND_TOTAL`, когда элементы ранжируются по итоговым значениям, и `PivotLineType.REGULAR`, когда они ранжируются по выбранной строке или столбцу. Сортировка по меткам также сообщает `PivotLineType.GRAND_TOTAL`, поэтому именно `isSortByLabels()` позволяет различать эти режимы.
- `isSimpleSort()` возвращает `True` для нового поля и остается равным `True` после применения методов `sortBy`.
Конфигурация хранится вместе с PivotTable и сохраняется при сохранении и повторной загрузке рабочей книги.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/python-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-java/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/python-java/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}