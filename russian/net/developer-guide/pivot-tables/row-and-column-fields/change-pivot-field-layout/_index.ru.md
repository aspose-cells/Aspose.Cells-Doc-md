---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как изменять макеты вложенных строковых полей сводной таблицы в Aspose.Cells for .NET с помощью структурированной, сжатой или табличной формы и настраивать расположение промежуточных итогов сводной таблицы.
keywords: Aspose.Cells, .NET, сводная таблица, поле сводной таблицы, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, структурированная форма, сжатая форма, табличная форма, промежуточные итоги
type: docs
weight: 130
url: /ru/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Когда в область строк сводной таблицы помещаются два или более полей, например `region` над `quarter`, элементы внутреннего поля располагаются под элементами внешнего поля. Значения по умолчанию и отображаемые результаты, показанные на этой странице, проверены с помощью Aspose.Cells for .NET 26.11.
Aspose.Cells управляет этим вложением с помощью трех свойств типа `bool` внешнего поля `PivotField`, доступных для чтения и записи. Эти свойства соответствуют следующим параметрам на вкладке **Макет и печать** в диалоговом окне настроек полей Excel:
- `ShowInOutlineForm`: **Отображение подписей элементов в структурированной форме**
- `ShowInCompactForm`: **Отображение подписей следующего поля в том же столбце (сжатая форма)**
- `ShowSubtotalAtTop`: **Отображение промежуточных итогов в начале группы**
- **`PivotField.ShowInOutlineForm`**
  - Это свойство типа `bool` с возможностью чтения и записи.
  - У только что созданной сводной таблицы значение по умолчанию — `true`.
  - Установка значения `false` отключает структурированный макет и формирует табличный макет.
  - В табличном макете первый вложенный элемент располагается в одной строке с внешней подписью, внешняя подпись не повторяется в последующих строках с детализацией, а каждая группа завершается отдельной строкой промежуточного итога, например `West Total`.
- **`PivotField.ShowInCompactForm`**
  - Это свойство типа `bool` с возможностью чтения и записи.
  - У только что созданной сводной таблицы значение по умолчанию — `true`.
  - Пока значение свойства равно `true`, подписи вложенного поля отображаются в том же столбце, что и подписи внешнего поля.
  - Установка значения `false` выделяет для вложенного поля отдельный столбец, формируя несжатый вариант структурированной формы.
  - Сжатая форма является подрежимом структурированного макета. Поэтому `ShowInCompactForm` влияет на отображение только пока `ShowInOutlineForm` имеет значение `true`.
- **`PivotField.ShowSubtotalAtTop`**
  - Это свойство типа `bool` с возможностью чтения и записи.
  - У только что созданной сводной таблицы значение по умолчанию — `true`.
  - Если значение свойства равно `true`, промежуточный итог внешнего элемента отображается в строке самого элемента в начале его группы.
  - Установка значения `false` помещает промежуточный итог после строк группы с детализацией в отдельную строку, содержащую имя элемента и слово `Total`, например `West Total`.

{{% alert color="primary" %}}
Эти три свойства взаимодействуют друг с другом. `ShowInCompactForm` влияет на отображение только пока `ShowInOutlineForm` имеет значение `true`, а табличный макет, формируемый при `ShowInOutlineForm = false`, всегда располагает строки промежуточных итогов под соответствующими группами независимо от значения `ShowSubtotalAtTop`.
{{% /alert %}}

Применяйте эти свойства к внешнему строковому полю, элементы которого группируют элементы вложенного поля. После изменения свойства вызовите `PivotTable.CalculateData()`, чтобы отображаемый диапазон сводной таблицы соответствовал новому макету. Значения свойств сохраняются в определении сводной таблицы и остаются после сохранения и повторной загрузки рабочей книги.
Aspose.Cells также предоставляет следующие методы без параметров, применяемые ко всей таблице:
- `PivotTable.ShowInCompactForm()` устанавливает `ShowInOutlineForm` и `ShowInCompactForm` в `true` для каждого строкового поля.
- `PivotTable.ShowInOutlineForm()` устанавливает `ShowInOutlineForm` в `true`, а `ShowInCompactForm` в `false` для каждого строкового поля.
- `PivotTable.ShowInTabularForm()` устанавливает оба свойства в `false` для каждого строкового поля.
`ShowInTabularForm()` является методом `PivotTable`. Для одного поля табличный макет включается установкой свойства `ShowInOutlineForm` этого поля в `false`.

## **Возможные сценарии использования**
- **Уменьшение горизонтальной ширины:** Отчет с несколькими вложенными строковыми полями становится широким в структурированной форме, поскольку каждое поле занимает отдельный столбец. Сжатая форма сохраняет подписи строк в одном столбце и экономит горизонтальное пространство.
- **Формирование табличного списка:** Некоторые пользователи предпочитают список, в котором каждая группа начинается с внешней подписи и первого внутреннего элемента, расположенных рядом, продолжается оставшимися строками с детализацией и завершается отдельной строкой промежуточного итога. Отключение структурированного макета дает такой результат.
- **Создание отчетов в бухгалтерском стиле:** Бухгалтерскому отчету может потребоваться, чтобы каждый промежуточный итог располагался после строк с детализацией своей группы. Установка `ShowSubtotalAtTop` в `false` перемещает каждый промежуточный итог в конец группы.

## **Отображение вложенных подписей в отдельном столбце**
`PivotField.ShowInCompactForm` определяет, отображаются ли подписи вложенного поля в том же столбце, что и подписи внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально отображается в сжатой форме.
1. Создайте образец рабочей книги и сводной таблицы.
2. Добавьте `region`, а затем `quarter` в область строк, добавьте `sales` в область данных и вызовите `CalculateData()`.
3. Прочитайте макет сжатой формы по умолчанию из отображаемых ячеек.
4. Установите `ShowInCompactForm` в `false` для `pivotTable.RowFields[0]`, затем снова вызовите `CalculateData()`.
5. Прочитайте структурированный макет и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет выглядит следующим образом:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Подпись поля `quarter` находится в столбце E вместе с подписями регионов, а значения занимают столбец F.
- Отображаемый диапазон сводной таблицы занимает `E2:F12`.
После установки `ShowInCompactForm` в `false` вложенные подписи перемещаются в отдельный столбец, при этом структурированный макет остается включенным. Макет выглядит следующим образом:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные подписи теперь занимают столбец F, а значения — столбец G.
- Отображаемый диапазон сводной таблицы увеличивается до `E2:G12`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Отключение структурированного макета**
`PivotField.ShowInOutlineForm` определяет, использует ли поле структурированный макет. Установка значения `false` отключает этот макет и формирует табличное расположение:
- Первый вложенный элемент располагается в одной строке с внешней подписью.
- Внешняя подпись не повторяется в последующих строках группы с детализацией.
- Каждая группа завершается отдельной строкой промежуточного итога.
- `ShowInCompactForm` не оказывает влияния, пока `ShowInOutlineForm` имеет значение `false`, поэтому в примере для него оставлено значение по умолчанию.
1. Создайте с нуля тот же образец сводной таблицы.
2. Установите `ShowInOutlineForm` в `false` для `pivotTable.RowFields[0]` и вызовите `CalculateData()`.
3. Прочитайте табличный макет из отображаемых ячеек.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. Его заголовки: `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа West занимает строки 3–5:
- В `E3` находится `West`, в `F3` — `Q1`, а в `G3` — `40`.
- В `F4` находится `Q2`, а в `G4` — `20`. Подпись региона в строке 4 отсутствует.
- В `E5` находится `West Total`, а в `G5` — `60`.
Группа East занимает строки 6–8:
- В `E6` находится `East`, в `F6` — `Q1`, а в `G6` — `10`.
- В `F7` находится `Q2`, а в `G7` — `60`.
- В `E8` находится `East Total`, а в `G8` — `70`.
Группа North занимает строки 9–11:
- В `E9` находится `North`, в `F9` — `Q1`, а в `G9` — `30`.
- В `F10` находится `Q2`, а в `G10` — `50`.
- В `E11` находится `North Total`, а в `G11` — `80`.
В `E12` находится `Grand Total`, а в `G12` — `210`. В этом макете отдельные строки промежуточных итогов всегда располагаются под соответствующими группами независимо от значения `ShowSubtotalAtTop`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Отображение промежуточных итогов под строками с детализацией**
`PivotField.ShowSubtotalAtTop` определяет положение промежуточного итога внешнего элемента. В макете сжатой формы по умолчанию значение свойства равно `true`, а промежуточный итог региона отображается в строке самого региона в начале его группы. Если значение свойства равно `false`, строка региона сохраняет подпись, но не содержит значения, за ней следуют строки с детализацией, а группа завершается отдельной строкой, например `West Total`.
1. Создайте образец сводной таблицы с нуля и вызовите `CalculateData()`.
2. Выведите `regionField.ShowSubtotalAtTop` и прочитайте `F3`, чтобы показать макет по умолчанию с промежуточными итогами в начале групп.
3. Установите `regionField.ShowSubtotalAtTop` в `false` и снова вызовите `CalculateData()`.
4. Прочитайте новый макет и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, снова получите `RowFields[0]` и прочитайте `ShowSubtotalAtTop`, чтобы показать, что настройка сохранена в определении сводной таблицы.
До изменения отображаемый диапазон сводной таблицы занимает `E2:F12`:
- В `E3` находится `West`, а в `F3` — `60`.
- В `E4` находится `Q1`, а в `F4` — `40`.
- В `E5` находится `Q2`, а в `F5` — `20`.
- В `E6` находится `East`.
После изменения отображаемый диапазон сводной таблицы занимает `E2:F15`:
- В `E3` по-прежнему находится `West`, но `F3` пуста.
- В `E4` находится `Q1`, а в `F4` — `40`.
- В `E5` находится `Q2`, а в `F5` — `20`.
- В `E6` находится `West Total`, а в `F6` — `60`.
- Группа East занимает строки 7–10 и завершается строкой `East Total` со значением `70` в строке 10.
- Группа North занимает строки 11–14 и завершается строкой `North Total` со значением `80` в строке 14.
- В `E15` находится `Grand Total`, а в `F15` — `210`.
Отдельные строки промежуточных итогов располагаются внизу каждой группы. Отображаемый диапазон сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку промежуточного итога.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/net/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/net/manual-sort-pivot-field/)
- [Разворачивание и сворачивание элементов поля сводной таблицы](/cells/ru/net/expand-and-collapse-pivot-field-items/)
- [Группировка полей в сводной таблице](/cells/ru/net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}