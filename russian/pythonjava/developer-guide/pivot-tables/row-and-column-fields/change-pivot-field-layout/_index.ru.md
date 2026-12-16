---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как изменить макеты вложенных полей строк сводных таблиц в Aspose.Cells for Python via Java, используя форму контура, компактную форму, табличную форму и настраиваемое размещение промежуточных итогов сводной таблицы.
keywords: Aspose.Cells, Python via Java, сводная таблица, поле сводной таблицы, showInOutlineForm, showInCompactForm, showSubtotalAtTop, форма контура, компактная форма, табличная форма, промежуточные итоги
type: docs
weight: 130
url: /ru/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Когда два или более полей размещаются в области строк сводной таблицы, например `region` над `quarter`, элементы внутреннего поля отображаются как вложенные элементы внешнего поля. Значения по умолчанию и результаты отображения, приведенные на этой странице, проверены с использованием Aspose.Cells for Python via Java 26.11.
Aspose.Cells управляет этим вложением с помощью трех свойств типа `boolean` внешнего `PivotField`, доступных для чтения и записи. Эти свойства соответствуют следующим параметрам на вкладке **Макет и печать** в диалоговом окне «Параметры поля» Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **Отображать подписи элементов в форме контура**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **Отображать подписи следующего поля в том же столбце (компактная форма)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **Отображать промежуточные итоги в начале группы**
- **`PivotField.getShowInOutlineForm()` и `PivotField.setShowInOutlineForm(...)`**
  - Это методы получения и задания значения типа `boolean`.
  - По умолчанию у только что созданной сводной таблицы значение `getShowInOutlineForm()` равно `true`.
  - Вызов `setShowInOutlineForm(false)` отключает макет контура и формирует табличный макет.
  - В табличном макете первый вложенный элемент располагается в одной строке с внешней подписью, внешняя подпись не повторяется в последующих строках детализации, а каждая группа завершается отдельной строкой промежуточного итога, например `West Total`.
- **`PivotField.getShowInCompactForm()` и `PivotField.setShowInCompactForm(...)`**
  - Это методы получения и задания значения типа `boolean`.
  - По умолчанию у только что созданной сводной таблицы значение `getShowInCompactForm()` равно `true`.
  - Пока значение свойства равно `true`, подписи вложенного поля отображаются в том же столбце, что и подписи внешнего поля.
  - Вызов `setShowInCompactForm(false)` выделяет вложенному полю отдельный столбец и формирует некомпактную форму контура.
  - Компактная форма является подрежимом макета контура. Поэтому `getShowInCompactForm()` влияет на отображение, только пока `getShowInOutlineForm()` имеет значение `true`.
- **`PivotField.getShowSubtotalAtTop()` и `PivotField.setShowSubtotalAtTop(...)`**
  - Это методы получения и задания значения типа `boolean`.
  - По умолчанию у только что созданной сводной таблицы значение `getShowSubtotalAtTop()` равно `true`.
  - Когда оно равно `true`, промежуточный итог внешнего элемента отображается в строке самого элемента в начале группы.
  - Вызов `setShowSubtotalAtTop(false)` помещает промежуточный итог после строк детализации группы в отдельную строку с подписью, состоящей из имени элемента и слова `Total`, например `West Total`.

{{% alert color="primary" %}}
Все три свойства взаимодействуют друг с другом. `getShowInCompactForm()` влияет на отображение, только когда значение `getShowInOutlineForm()` равно `true`, а табличный макет, созданный с помощью `setShowInOutlineForm(false)`, всегда размещает строки промежуточных итогов под соответствующими группами независимо от значения `getShowSubtotalAtTop()`.
{{% /alert %}}

Применяйте эти свойства к внешнему полю строки, под элементами которого отображается вложенное поле. После изменения свойства вызовите `PivotTable.calculateData()`, чтобы отображаемый диапазон сводной таблицы отражал новый макет. Значения свойств хранятся в определении сводной таблицы и сохраняются при сохранении и повторной загрузке рабочей книги.
Aspose.Cells также предоставляет следующие методы без параметров, действующие на всю сводную таблицу:
- `PivotTable.showInCompactForm()` включает форму контура и компактную форму для каждого поля строки.
- `PivotTable.showInOutlineForm()` включает форму контура и отключает компактную форму для каждого поля строки.
- `PivotTable.showInTabularForm()` отключает форму контура и компактную форму для каждого поля строки.
`showInTabularForm()` является методом `PivotTable`. Чтобы применить табличный макет к одному полю, вызовите `setShowInOutlineForm(false)` для этого поля.

## **Возможные сценарии использования**
- **Уменьшение горизонтальной ширины:** Отчет с несколькими вложенными полями строк становится широким в форме контура, поскольку каждому полю соответствует отдельный столбец. Компактная форма сохраняет подписи строк в одном столбце и сокращает горизонтальную ширину.
- **Формирование табличного списка:** Некоторые пользователи предпочитают список, в котором каждая группа начинается с внешней подписи и первого внутреннего элемента, расположенных рядом, после которых следуют остальные строки детализации, а завершается группа отдельной строкой промежуточного итога. Отключение макета контура обеспечивает такой результат.
- **Создание отчетов в бухгалтерском стиле:** В бухгалтерском отчете может потребоваться разместить каждый промежуточный итог после строк детализации соответствующей группы. Вызов `setShowSubtotalAtTop(false)` перемещает каждый промежуточный итог в конец группы.

## **Отображение вложенных подписей в отдельном столбце**
`PivotField.getShowInCompactForm()` управляет тем, располагаются ли подписи вложенного поля в столбце внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально имеет компактную форму.
1. Создайте образец рабочей книги и сводной таблицы.
2. Добавьте `region`, а затем `quarter` в область строк, добавьте `sales` в область данных и вызовите `calculateData()`.
3. Прочитайте стандартный компактный макет по отображаемым ячейкам.
4. Вызовите `setShowInCompactForm(false)` для `pivotTable.getRowFields().get(0)`, а затем снова вызовите `calculateData()`.
5. Прочитайте макет контура по отображаемым ячейкам и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет выглядит следующим образом:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Подпись квартала располагается в столбце E вместе с подписями регионов, а значения занимают столбец F.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После вызова `setShowInCompactForm(false)` вложенные подписи перемещаются в отдельный столбец, а макет контура остается включенным. Полученный макет выглядит следующим образом:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные подписи теперь занимают столбец F, а значения занимают столбец G.
- Отображаемая область сводной таблицы увеличивается до `E2:G12`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **Отключение макета контура**
`PivotField.getShowInOutlineForm()` управляет тем, использует ли поле макет контура. Вызов `setShowInOutlineForm(false)` отключает этот макет и формирует табличное расположение:
- Первый вложенный элемент располагается в одной строке с внешней подписью.
- Внешняя подпись не повторяется в последующих строках детализации группы.
- Каждая группа завершается отдельной строкой промежуточного итога.
- `getShowInCompactForm()` не влияет на отображение, пока `getShowInOutlineForm()` равно `false`, поэтому в примере значение этого свойства не изменяется.
1. Создайте тот же образец сводной таблицы с нуля.
2. Вызовите `setShowInOutlineForm(false)` для `pivotTable.getRowFields().get(0)` и вызовите `calculateData()`.
3. Прочитайте табличный макет по отображаемым ячейкам.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. Заголовки макета: `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа `West` занимает строки 3–5:
- `E3` содержит `West`, `F3` содержит `Q1`, а `G3` содержит `40`.
- `F4` содержит `Q2`, а `G4` содержит `20`. Подпись региона отсутствует в строке 4.
- `E5` содержит `West Total`, а `G5` содержит `60`.
Группа `East` занимает строки 6–8:
- `E6` содержит `East`, `F6` содержит `Q1`, а `G6` содержит `10`.
- `F7` содержит `Q2`, а `G7` содержит `60`.
- `E8` содержит `East Total`, а `G8` содержит `70`.
Группа `North` занимает строки 9–11:
- `E9` содержит `North`, `F9` содержит `Q1`, а `G9` содержит `30`.
- `F10` содержит `Q2`, а `G10` содержит `50`.
- `E11` содержит `North Total`, а `G11` содержит `80`.
`E12` содержит `Grand Total`, а `G12` содержит `210`. В этом макете отдельные строки промежуточных итогов всегда располагаются под соответствующими группами независимо от значения `getShowSubtotalAtTop()`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **Отображение промежуточных итогов под строками детализации**
`PivotField.getShowSubtotalAtTop()` управляет положением промежуточного итога внешнего элемента. В компактном макете по умолчанию это свойство имеет значение `true`, и промежуточный итог региона отображается в строке самого региона в начале группы. Когда свойство имеет значение `false`, строка региона сохраняет подпись, но не содержит значения, за ней следуют строки детализации, а группа завершается отдельной строкой, например `West Total`.
1. Создайте образец сводной таблицы с нуля и вызовите `calculateData()`.
2. Выведите значение `regionField.getShowSubtotalAtTop()` и прочитайте `F3`, чтобы показать макет, в котором промежуточный итог по умолчанию располагается в начале группы.
3. Вызовите `setShowSubtotalAtTop(false)` для `regionField` и снова вызовите `calculateData()`.
4. Прочитайте новый макет и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, снова получите поле строки с помощью `getRowFields().get(0)` и прочитайте `getShowSubtotalAtTop()`, чтобы показать, что параметр сохранен в сводной таблице.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` содержит `West`, а `F3` содержит `60`.
- `E4` содержит `Q1`, а `F4` содержит `40`.
- `E5` содержит `Q2`, а `F5` содержит `20`.
- `E6` содержит `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- `E3` по-прежнему содержит `West`, но `F3` пуста.
- `E4` содержит `Q1`, а в `F4` находится `40`.
- `E5` содержит `Q2`, а в `F5` находится `20`.
- `E6` содержит `West Total`, а в `F6` находится `60`.
- Группа `East` занимает строки 7–10 и завершается записью `East Total` со значением `70` в строке 10.
- Группа `North` занимает строки 11–14 и завершается записью `North Total` со значением `80` в строке 14.
- `E15` содержит `Grand Total`, а `F15` содержит `210`.
Отдельные строки промежуточных итогов располагаются в конце каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку промежуточного итога.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/python-java/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/python-java/manual-sort-pivot-field/)
- [Развертывание и свертывание элементов поля сводной таблицы](/cells/ru/python-java/expand-and-collapse-pivot-field-items/)
- [Группировка полей в сводной таблице](/cells/ru/python-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}