---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как с помощью Aspose.Cells for Python via .NET изменить компоновку вложенных полей строк сводной таблицы, использовать иерархическую, компактную и табличную формы и настраивать промежуточные итоги.
keywords: Aspose.Cells, Python via .NET, сводная таблица, поле сводной таблицы, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, иерархическая форма, компактная форма, табличная форма, промежуточные итоги
type: docs
weight: 130
url: /ru/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Если два или более полей помещены в область строк сводной таблицы, например `region` над `quarter`, элементы внутреннего поля располагаются под элементами внешнего поля. Значения по умолчанию и отображаемые результаты на этой странице проверены в Aspose.Cells for Python via .NET 26.11.
Aspose.Cells управляет этим вложением с помощью трех свойств типа `bool` внешнего поля `PivotField`, доступных для чтения и записи. Эти свойства соответствуют следующим флажкам на вкладке **Компоновка и печать** в диалоговом окне настроек полей Excel:
- `show_in_outline_form`: **Отображать подписи элементов в иерархической форме**
- `show_in_compact_form`: **Отображать подписи следующего поля в том же столбце (компактная форма)**
- `show_subtotal_at_top`: **Отображать промежуточные итоги вверху группы**
- **`PivotField.show_in_outline_form`**
  - Это свойство типа `bool`, доступное для чтения и записи.
  - У новой сводной таблицы его значение по умолчанию равно `true`.
  - Если его значение изменить на `false`, иерархическая компоновка отключается и применяется табличная компоновка.
  - В табличной компоновке первый элемент вложенного поля располагается в одной строке с внешней подписью, внешняя подпись не повторяется в последующих строках детализации, а каждая группа завершается отдельной строкой промежуточного итога, например `West Total`.
- **`PivotField.show_in_compact_form`**
  - Это свойство типа `bool`, доступное для чтения и записи.
  - У новой сводной таблицы его значение по умолчанию равно `true`.
  - Пока значение свойства равно `true`, подписи вложенного поля отображаются в том же столбце, что и подписи внешнего поля.
  - Если его значение изменить на `false`, вложенному полю выделяется отдельный столбец, в результате чего применяется некомпактная иерархическая форма.
  - Компактная форма является подрежимом иерархической компоновки. Поэтому `show_in_compact_form` влияет на отображение только тогда, когда `show_in_outline_form` имеет значение `true`.
- **`PivotField.show_subtotal_at_top`**
  - Это свойство типа `bool`, доступное для чтения и записи.
  - У новой сводной таблицы его значение по умолчанию равно `true`.
  - Когда его значение равно `true`, промежуточный итог для внешнего элемента отображается в строке самого элемента в начале группы.
  - Если его значение изменить на `false`, промежуточный итог располагается после строк детализации группы в отдельной строке, подпись которой состоит из названия элемента и слова `Total`, например `West Total`.

{{% alert color="primary" %}}
Эти три свойства взаимодействуют. `show_in_compact_form` влияет на отображение только тогда, когда `show_in_outline_form` имеет значение `true`, а табличная компоновка, созданная с помощью `show_in_outline_form = false`, всегда отображает строки промежуточных итогов ниже соответствующих групп независимо от значения `show_subtotal_at_top`.
{{% /alert %}}

Применяйте эти свойства к внешнему полю строки, в элементах которого размещается вложенное поле. После изменения свойства вызовите `pivot_table.calculate_data()`, чтобы отображаемый диапазон сводной таблицы отражал новую компоновку. Значения свойств сохраняются в определении сводной таблицы и остаются после сохранения и повторной загрузки рабочей книги.
Aspose.Cells также предоставляет следующие методы без параметров, действующие на всю таблицу:
- `pivot_table.show_in_compact_form()` устанавливает `show_in_outline_form` и `show_in_compact_form` в значение `true` для каждого поля строки.
- `pivot_table.show_in_outline_form()` устанавливает `show_in_outline_form` в значение `true`, а `show_in_compact_form` — в значение `false` для каждого поля строки.
- `pivot_table.show_in_tabular_form()` устанавливает оба свойства в значение `false` для каждого поля строки.
`show_in_tabular_form()` — метод класса `PivotTable`. Чтобы применить табличную компоновку к отдельному полю, установите его свойство `show_in_outline_form` в значение `false`.

## **Возможные сценарии использования**
- **Уменьшение горизонтальной ширины:** отчет с несколькими вложенными полями строк в иерархической форме становится шире, поскольку каждому полю соответствует отдельный столбец. Компактная форма сохраняет подписи строк в одном столбце и экономит горизонтальное пространство.
- **Формирование табличного перечня:** некоторым пользователям удобнее использовать перечень, в котором каждая группа начинается с внешней подписи и первого элемента вложенного поля, расположенных рядом; далее следуют остальные строки детализации, а затем отдельная строка промежуточного итога. Отключение иерархической компоновки позволяет получить такой результат.
- **Создание отчетов в бухгалтерском стиле:** бухгалтерскому отчету может потребоваться, чтобы каждый промежуточный итог располагался после строк детализации своей группы. Установка `show_subtotal_at_top` в значение `false` перемещает каждый промежуточный итог в конец соответствующей группы.

## **Отображение вложенных подписей в отдельном столбце**
`PivotField.show_in_compact_form` определяет, занимают ли подписи вложенного поля тот же столбец, что и подписи внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально использует компактную форму.
1. Создайте образец рабочей книги и сводной таблицы.
2. Добавьте `region`, а затем `quarter` в область строк, добавьте `sales` в область данных и вызовите `pivot_table.calculate_data()`.
3. Считайте из отображаемых ячеек стандартную компактную компоновку.
4. Установите `show_in_compact_form` в значение `false` для `pivot_table.row_fields[0]`, затем снова вызовите `pivot_table.calculate_data()`.
5. Считайте иерархическую компоновку из отображаемых ячеек и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения компоновка выглядит следующим образом:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Подпись квартала находится в столбце E вместе с подписями регионов, а значения занимают столбец F.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После установки `show_in_compact_form` в значение `false` вложенные подписи перемещаются в собственный столбец, при этом иерархическая компоновка остается включенной. Компоновка выглядит следующим образом:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные подписи теперь занимают столбец F, а значения — столбец G.
- Отображаемая область сводной таблицы увеличивается до `E2:G12`.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **Отключение иерархической компоновки**
`PivotField.show_in_outline_form` определяет, использует ли поле иерархическую компоновку. Установка этого свойства в значение `false` отключает иерархическую компоновку и применяет табличную компоновку:
- Первый элемент вложенного поля располагается в одной строке с внешней подписью.
- Внешняя подпись не повторяется в последующих строках детализации группы.
- Каждая группа завершается отдельной строкой промежуточного итога.
- `show_in_compact_form` не влияет на отображение, пока `show_in_outline_form` равно `false`, поэтому в примере значение `show_in_compact_form` остается равным значению по умолчанию.
1. Создайте тот же образец сводной таблицы с нуля.
2. Установите `show_in_outline_form` в значение `false` для `pivot_table.row_fields[0]` и вызовите `pivot_table.calculate_data()`.
3. Считайте табличную компоновку из отображаемых ячеек.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличная компоновка занимает `E2:G12`. Ее заголовки: `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа West занимает строки 3–5:
- `E3` содержит `West`, `F3` — `Q1`, а `G3` — `40`.
- `F4` содержит `Q2`, а `G4` — `20`. Подпись региона отсутствует в строке 4.
- `E5` содержит `West Total`, а `G5` — `60`.
Группа East занимает строки 6–8:
- `E6` содержит `East`, `F6` — `Q1`, а `G6` — `10`.
- `F7` содержит `Q2`, а `G7` — `60`.
- `E8` содержит `East Total`, а `G8` — `70`.
Группа North занимает строки 9–11:
- `E9` содержит `North`, `F9` — `Q1`, а `G9` — `30`.
- `F10` содержит `Q2`, а `G10` — `50`.
- `E11` содержит `North Total`, а `G11` — `80`.
`E12` содержит `Grand Total`, а `G12` — `210`. В этой компоновке отдельные строки промежуточных итогов всегда отображаются ниже соответствующих групп независимо от значения `show_subtotal_at_top`.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **Отображение промежуточных итогов под строками детализации**
`PivotField.show_subtotal_at_top` определяет положение промежуточного итога внешнего элемента. В стандартной компактной компоновке значение этого свойства равно `true`, и промежуточный итог региона отображается в строке самого региона в начале группы. Когда значение свойства равно `false`, строка региона сохраняет подпись, но не содержит значения, за ней следуют строки детализации, а группа завершается отдельной строкой, например `West Total`.
1. Создайте образец сводной таблицы с нуля и вызовите `pivot_table.calculate_data()`.
2. Выведите `region_field.show_subtotal_at_top` и проверьте содержимое `F3`, чтобы показать стандартную компоновку с промежуточными итогами вверху.
3. Установите `region_field.show_subtotal_at_top` в значение `false` и снова вызовите `pivot_table.calculate_data()`.
4. Считайте новую компоновку из отображаемых ячеек и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, снова получите `pivot_table.row_fields[0]` и считайте значение `show_subtotal_at_top`, чтобы показать, что настройка сохранена в сводной таблице.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` содержит `West`, а `F3` — `60`.
- `E4` содержит `Q1`, а `F4` — `40`.
- `E5` содержит `Q2`, а `F5` — `20`.
- `E6` содержит `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- `E3` по-прежнему содержит `West`, но в `F3` отсутствует значение.
- `E4` содержит `Q1`, а `F4` — `40`.
- `E5` содержит `Q2`, а `F5` — `20`.
- `E6` содержит `West Total`, а `F6` — `60`.
- Группа East занимает строки 7–10 и завершается в строке 10 подписью `East Total` и значением `70`.
- Группа North занимает строки 11–14 и завершается в строке 14 подписью `North Total` и значением `80`.
- `E15` содержит `Grand Total`, а `F15` — `210`.
Отдельные строки промежуточных итогов располагаются в конце каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку промежуточного итога.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/python-net/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/python-net/manual-sort-pivot-field/)
- [Разворачивание и сворачивание элементов поля сводной таблицы](/cells/ru/python-net/expand-and-collapse-pivot-field-items/)
- [Группировка полей сводной таблицы](/cells/ru/python-net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}