---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как в Aspose.Cells for C++ изменять макеты вложенных полей строк сводных таблиц с помощью структурного, сжатого и табличного видов, а также настраивать подытоги сводных таблиц.
keywords: Aspose.Cells, C++, сводная таблица, поле сводной таблицы, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, структурный вид, сжатый вид, табличный вид, подытоги
type: docs
weight: 130
url: /ru/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Когда два или более полей размещаются в области строк сводной таблицы, например `region` над `quarter`, элементы внутреннего поля вложены в элементы внешнего поля. Значения по умолчанию и отображаемые результаты, показанные на этой странице, проверены с помощью Aspose.Cells for C++ 26.11.
Aspose.Cells управляет вложенностью с помощью трех доступных для чтения и записи настроек типа `bool` внешнего поля `PivotField`. Эти настройки соответствуют следующим параметрам вкладки **Макет и печать** диалогового окна «Параметры поля» в Excel:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Отображать подписи элементов в структурном виде**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Отображать подписи следующего поля в том же столбце (сжатый вид)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Показывать подытоги в верхней части группы**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - Геттер возвращает текущее значение типа `bool`.
  - У новой сводной таблицы значение по умолчанию — `true`.
  - Вызов `SetShowInOutlineForm(false)` отключает структурный вид и формирует табличный вид.
  - В табличном виде первый вложенный элемент размещается в той же строке, что и подпись внешнего поля; подпись внешнего поля не повторяется в последующих строках с подробными данными, а каждая группа заканчивается отдельной строкой подытога, например `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - Геттер возвращает текущее значение типа `bool`.
  - У новой сводной таблицы значение по умолчанию — `true`.
  - Если `GetShowInCompactForm()` возвращает `true`, подписи вложенного поля отображаются в том же столбце, что и подписи внешнего поля.
  - Вызов `SetShowInCompactForm(false)` выделяет для вложенного поля отдельный столбец, в результате чего структурный вид перестает быть сжатым.
  - Сжатый вид является подрежимом структурного вида. Поэтому `GetShowInCompactForm()` влияет на отображение только тогда, когда `GetShowInOutlineForm()` возвращает `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - Геттер возвращает текущее значение типа `bool`.
  - У новой сводной таблицы значение по умолчанию — `true`.
  - Если `GetShowSubtotalAtTop()` возвращает `true`, подытог элемента внешнего поля отображается в строке самого элемента в верхней части группы.
  - Вызов `SetShowSubtotalAtTop(false)` размещает подытог после строк с подробными данными группы, в отдельной строке с подписью, образованной именем элемента и словом `Total`, например `West Total`.

{{% alert color="primary" %}}
Три настройки взаимодействуют. `GetShowInCompactForm()` влияет на отображение только тогда, когда `GetShowInOutlineForm()` возвращает `true`, а табличный макет, созданный вызовом `SetShowInOutlineForm(false)`, размещает строки подытогов под соответствующими группами независимо от того, какое значение возвращает `GetShowSubtotalAtTop()`.
{{% /alert %}}

Примените эти настройки к внешнему полю строки, то есть к полю, элементы которого содержат вложенное поле. После изменения настройки вызовите `PivotTable.CalculateData()`, чтобы отображаемый на листе диапазон сводной таблицы отражал новый макет. Значения настроек сохраняются в определении сводной таблицы и не изменяются при сохранении и повторной загрузке рабочей книги.
Aspose.Cells также предоставляет следующие методы без параметров для работы со всей сводной таблицей:
- `PivotTable.ShowInCompactForm()` вызывает `SetShowInOutlineForm(true)` и `SetShowInCompactForm(true)` для каждого поля, размещенного в области строк.
- `PivotTable.ShowInOutlineForm()` вызывает `SetShowInOutlineForm(true)` и `SetShowInCompactForm(false)` для каждого поля, размещенного в области строк.
- `PivotTable.ShowInTabularForm()` вызывает оба метода установки с аргументом `false` для каждого поля, размещенного в области строк.
`ShowInTabularForm()` является методом `PivotTable`. Чтобы применить табличный макет к одному полю, вызовите `SetShowInOutlineForm(false)` для этого поля.

## **Возможные сценарии использования**
- **Уменьшение горизонтальной ширины:** Отчет с несколькими вложенными полями строк становится широким в структурном виде, поскольку каждое поле занимает отдельный столбец. Сжатый вид сохраняет подписи строк в одном столбце и экономит горизонтальное пространство.
- **Формирование табличного списка:** Некоторые пользователи предпочитают списки, в которых каждая группа начинается с подписи внешнего поля и первого элемента внутреннего поля, расположенных рядом, продолжается оставшимися строками с подробными данными и заканчивается отдельной строкой подытога. Отключение структурного вида дает такой результат.
- **Создание бухгалтерских отчетов:** В бухгалтерском отчете может потребоваться, чтобы каждый подытог располагался после строк с подробными данными своей группы. Вызов `SetShowSubtotalAtTop(false)` перемещает каждый подытог в конец группы.

## **Отображение вложенных подписей в отдельном столбце**
`PivotField.GetShowInCompactForm()` определяет, располагаются ли подписи вложенного поля в одном столбце с подписями внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, по умолчанию использует сжатый вид.
1. Создайте образец рабочей книги со сводной таблицей.
2. Добавьте `region`, а затем `quarter` в область строк, добавьте `sales` в область данных и вызовите `CalculateData()`.
3. Считайте макет по умолчанию в сжатом виде по данным отображенных ячеек.
4. Вызовите `SetShowInCompactForm(false)` для поля, полученного с помощью `pivotTable.GetRowFields().Get(0)`, затем снова вызовите `CalculateData()`.
5. Считайте макет в структурном виде по данным отображенных ячеек и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет имеет следующий вид:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Подпись `quarter` располагается в столбце E вместе с подписями регионов, а значения занимают столбец F.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После вызова `SetShowInCompactForm(false)` вложенные подписи перемещаются в отдельный столбец, при этом структурный вид остается включенным. Получается следующий макет:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные подписи теперь занимают столбец F, а значения — столбец G.
- Отображаемая область сводной таблицы увеличивается до `E2:G12`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Отключение структурного вида**
`PivotField.GetShowInOutlineForm()` определяет, используется ли для поля структурный вид. Вызов `SetShowInOutlineForm(false)` отключает его и формирует табличный вид:
- Первый вложенный элемент размещается в той же строке, что и подпись внешнего поля.
- Подпись внешнего поля не повторяется в последующих строках с подробными данными группы.
- Каждая группа заканчивается отдельной строкой подытога.
- `GetShowInCompactForm()` не оказывает влияния, пока `GetShowInOutlineForm()` возвращает `false`, поэтому в примере для него сохранено значение по умолчанию.
1. Создайте с нуля тот же образец сводной таблицы.
2. Вызовите `SetShowInOutlineForm(false)` для поля, полученного с помощью `pivotTable.GetRowFields().Get(0)`, и вызовите `CalculateData()`.
3. Считайте табличный макет по данным отображенных ячеек.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. Его заголовки — `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа `West` занимает строки 3–5:
- `E3` содержит `West`, `F3` — `Q1`, а `G3` — `40`.
- `F4` содержит `Q2`, а `G4` — `20`. В строке 4 отсутствует подпись региона.
- `E5` содержит `West Total`, а `G5` — `60`.
Группа `East` занимает строки 6–8:
- `E6` содержит `East`, `F6` — `Q1`, а `G6` — `10`.
- `F7` содержит `Q2`, а `G7` — `60`.
- `E8` содержит `East Total`, а `G8` — `70`.
Группа `North` занимает строки 9–11:
- `E9` содержит `North`, `F9` — `Q1`, а `G9` — `30`.
- `F10` содержит `Q2`, а `G10` — `50`.
- `E11` содержит `North Total`, а `G11` — `80`.
`E12` содержит `Grand Total`, а `G12` — `210`. В этом макете отдельные строки подытогов располагаются под соответствующими группами независимо от того, какое значение возвращает `GetShowSubtotalAtTop()`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Отображение подытогов под строками с подробными данными**
`PivotField.GetShowSubtotalAtTop()` определяет положение подытога элемента внешнего поля. По умолчанию макет является сжатым: `GetShowSubtotalAtTop()` возвращает `true`, а подытог региона отображается в строке самого региона в верхней части группы. При вызове `SetShowSubtotalAtTop(false)` строка региона сохраняет подпись, но не содержит значения; за ней следуют строки с подробными данными, а группу завершает отдельная строка, например `West Total`.
1. Создайте с нуля образец сводной таблицы и вызовите `CalculateData()`.
2. Выведите значение `regionField.GetShowSubtotalAtTop()` и прочитайте содержимое `F3`, чтобы показать макет по умолчанию с подытогами в верхней части групп.
3. Вызовите `regionField.SetShowSubtotalAtTop(false)` и снова вызовите `CalculateData()`.
4. Считайте новый макет по данным отображенных ячеек и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, снова получите `pivotTable.GetRowFields().Get(0)` и вызовите `GetShowSubtotalAtTop()`, чтобы показать, что настройка сохранена в определении сводной таблицы.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` содержит `West`, а `F3` — `60`.
- `E4` содержит `Q1`, а `F4` — `40`.
- `E5` содержит `Q2`, а `F5` — `20`.
- `E6` содержит `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- В ячейке `E3` по-прежнему указано `West`, но ячейка `F3` пуста.
- `E4` содержит `Q1`, а `F4` — `40`.
- `E5` содержит `Q2`, а `F5` — `20`.
- `E6` содержит `West Total`, а `F6` — `60`.
- Группа `East` занимает строки 7–10 и заканчивается строкой `East Total`; значение `70` находится в строке 10.
- Группа `North` занимает строки 11–14 и заканчивается строкой `North Total`; значение `80` находится в строке 14.
- `E15` содержит `Grand Total`, а `F15` — `210`.
Отдельные строки подытогов располагаются в конце каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку подытога.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/cpp/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/cpp/manual-sort-pivot-field/)
- [Разворачивание и свертывание элементов поля сводной таблицы](/cells/ru/cpp/expand-and-collapse-pivot-field-items/)
- [Группировка полей в сводной таблице](/cells/ru/cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}