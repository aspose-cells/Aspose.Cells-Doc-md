---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как изменять макеты вложенных полей строк сводной таблицы в Aspose.Cells for Node.js via Java с помощью иерархической формы, компактной формы, табличной формы и настраиваемых параметров промежуточных итогов сводной таблицы.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, сводная таблица, поле сводной таблицы, showInOutlineForm, showInCompactForm, showSubtotalAtTop, иерархическая форма, компактная форма, табличная форма, промежуточные итоги
type: docs
weight: 130
url: /ru/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Когда в область строк сводной таблицы помещаются два или более полей, например `region` над `quarter`, элементы внутреннего поля располагаются внутри элементов внешнего поля. Значения по умолчанию и отображаемые результаты на этой странице проверены с помощью Aspose.Cells for Node.js via Java 26.11.
Aspose.Cells управляет этим вложением с помощью трех доступных для чтения и записи параметров типа `Boolean` внешнего поля `PivotField`, которые предоставляются через аксессоры JavaBean. Эти параметры соответствуют следующим настройкам на вкладке **Макет и печать** в диалоговом окне **Параметры поля** в Excel:
- Иерархическая форма (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **Отображать метки элементов в иерархической форме**
- Компактная форма (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **Отображать метки из следующего поля в том же столбце (компактная форма)**
- Положение промежуточного итога (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **Отображать промежуточные итоги вверху группы**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Это доступный для чтения и записи параметр типа `Boolean`.
  - Его значение по умолчанию — `true` для вновь созданной сводной таблицы.
  - Если задать для него `false`, иерархическая форма отключается и создается табличный макет.
  - В табличном макете первый вложенный элемент размещается в одной строке с меткой внешнего поля, метка внешнего поля не повторяется в последующих строках с подробными данными, а каждая группа заканчивается отдельной строкой промежуточного итога, например `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Это доступный для чтения и записи параметр типа `Boolean`.
  - Его значение по умолчанию — `true` для вновь созданной сводной таблицы.
  - Пока значение параметра равно `true`, метки вложенного поля отображаются в том же столбце, что и метки внешнего поля.
  - Если задать `false`, вложенному полю выделяется отдельный столбец, в результате чего получается некомпактная иерархическая форма.
  - Компактная форма является подрежимом иерархического макета. Поэтому `setShowInCompactForm(Boolean)` влияет на отображение только тогда, когда `getShowInOutlineForm()` возвращает `true`.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Это доступный для чтения и записи параметр типа `Boolean`.
  - Его значение по умолчанию — `true` для вновь созданной сводной таблицы.
  - Если параметр равен `true`, промежуточный итог внешнего элемента отображается в собственной строке этого элемента вверху группы.
  - Если задать `false`, промежуточный итог размещается после строк группы с подробными данными в отдельной строке с меткой, состоящей из имени элемента и слова `Total`, например `West Total`.

{{% alert color="primary" %}}
Эти три параметра взаимодействуют. `setShowInCompactForm(Boolean)` влияет на отображение только тогда, когда `getShowInOutlineForm()` возвращает `true`, а табличный макет, созданный `setShowInOutlineForm(false)`, всегда отображает строки промежуточных итогов под соответствующими группами независимо от значения, возвращаемого `getShowSubtotalAtTop()`.
{{% /alert %}}

Примените эти параметры к внешнему полю строки, то есть к полю, элементы которого содержат вложенное поле. После изменения параметра вызовите `pivotTable.calculateData()`, чтобы в отображаемом диапазоне сводной таблицы был применен новый макет. Значения параметров сохраняются в определении сводной таблицы и не сбрасываются при сохранении и повторной загрузке рабочей книги.
Aspose.Cells также предоставляет следующие вспомогательные методы для всей таблицы, не принимающие аргументов:
- `PivotTable.showInCompactForm()` включает иерархическую и компактную формы для каждого поля строки.
- `PivotTable.showInOutlineForm()` включает иерархическую форму и отключает компактную форму для каждого поля строки.
- `PivotTable.showInTabularForm()` отключает иерархическую и компактную формы для каждого поля строки.
`showInTabularForm()` является методом `PivotTable`. Для отдельного поля табличный макет можно включить вызовом `setShowInOutlineForm(false)` для этого поля.

## **Возможные сценарии использования**
- **Уменьшение горизонтальной ширины:** Отчет с несколькими вложенными полями строк становится широким в иерархической форме, поскольку каждое поле занимает отдельный столбец. Компактная форма сохраняет метки строк в одном столбце и экономит горизонтальное пространство.
- **Подготовка табличного перечня:** Некоторые пользователи предпочитают перечень, в котором каждая группа начинается с метки внешнего поля и первого внутреннего элемента, размещенных рядом, продолжается оставшимися строками с подробными данными и заканчивается отдельной строкой промежуточного итога. Отключение иерархического макета создает такой результат.
- **Создание отчетов в бухгалтерском стиле:** В бухгалтерском отчете может потребоваться размещать каждый промежуточный итог после строк с подробными данными соответствующей группы. Вызов `setShowSubtotalAtTop(false)` перемещает каждый промежуточный итог в конец группы.

## **Отображение вложенных меток в отдельном столбце**
`PivotField.getShowInCompactForm()` и `PivotField.setShowInCompactForm(Boolean)` определяют, отображаются ли метки вложенного поля в том же столбце, что и метки внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально отображается в компактной форме.
1. Создайте образец рабочей книги и сводной таблицы.
2. Добавьте `region`, а затем `quarter` в область строк, `sales` — в область данных и вызовите `pivotTable.calculateData()`.
3. Получите компактный макет по умолчанию из отображенных ячеек.
4. Вызовите `setShowInCompactForm(false)` для `pivotTable.getRowFields().get(0)`, затем снова вызовите `pivotTable.calculateData()`.
5. Получите иерархический макет и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет имеет следующий вид:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Метка `quarter` располагается в столбце E вместе с метками `region`, а значения — в столбце F.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После вызова `setShowInCompactForm(false)` вложенные метки перемещаются в отдельный столбец, при этом иерархический макет остается включенным. Теперь макет имеет следующий вид:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные метки теперь занимают столбец F, а значения — в столбце G.
- Отображаемая область сводной таблицы расширяется до `E2:G12`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Отключение иерархического макета**
`PivotField.getShowInOutlineForm()` и `PivotField.setShowInOutlineForm(Boolean)` определяют, использует ли поле иерархический макет. Если задать значение `false`, этот макет отключается и создается табличное расположение:
- Первый вложенный элемент размещается в одной строке с меткой внешнего поля.
- Метка внешнего поля не повторяется в последующих строках группы с подробными данными.
- Каждая группа заканчивается отдельной строкой промежуточного итога.
- `getShowInCompactForm()` не действует, пока `getShowInOutlineForm()` возвращает `false`, поэтому в примере его значение по умолчанию не изменяется.
1. Создайте с нуля тот же образец сводной таблицы.
2. Вызовите `setShowInOutlineForm(false)` для `pivotTable.getRowFields().get(0)` и вызовите `pivotTable.calculateData()`.
3. Получите табличный макет из отображенных ячеек.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. В `E2` находится `Row Labels`, в `F2` — `quarter`, а в `G2` — `Sum of sales`.
Группа `West` занимает строки 3–5:
- `E3` — `West`, `F3` — `Q1`, `G3` — `40`.
- `F4` — `Q2`, `G4` — `20`. В строке 4 метка региона отсутствует.
- `E5` — `West Total`, `G5` — `60`.
Группа `East` занимает строки 6–8:
- `E6` — `East`, `F6` — `Q1`, `G6` — `10`.
- `F7` — `Q2`, `G7` — `60`.
- `E8` — `East Total`, `G8` — `70`.
Группа `North` занимает строки 9–11:
- `E9` — `North`, `F9` — `Q1`, `G9` — `30`.
- `F10` — `Q2`, `G10` — `50`.
- `E11` — `North Total`, `G11` — `80`.
`E12` — `Grand Total`, `G12` — `210`. В этом макете отдельные строки промежуточных итогов располагаются под соответствующими группами независимо от значения, возвращаемого `getShowSubtotalAtTop()`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Отображение промежуточных итогов под строками с подробными данными**
`PivotField.getShowSubtotalAtTop()` и `PivotField.setShowSubtotalAtTop(Boolean)` определяют положение промежуточного итога внешнего элемента. В компактном макете по умолчанию `getShowSubtotalAtTop()` возвращает `true`, а промежуточный итог региона отображается в собственной строке региона вверху группы. При вызове `setShowSubtotalAtTop(false)` строка региона сохраняет метку, но не содержит значения; за ней следуют строки с подробными данными, а отдельная строка, например `West Total`, завершает группу.
1. Создайте образец сводной таблицы с нуля и вызовите `pivotTable.calculateData()`.
2. Выведите `regionField.getShowSubtotalAtTop()` и прочитайте значение `F3`, чтобы показать макет по умолчанию с промежуточными итогами вверху.
3. Вызовите `regionField.setShowSubtotalAtTop(false)` и снова вызовите `pivotTable.calculateData()`.
4. Получите новый макет и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, снова получите `pivotTable.getRowFields().get(0)` и вызовите `getShowSubtotalAtTop()`, чтобы показать, что параметр сохранен в определении сводной таблицы.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` — `West`, `F3` — `60`.
- `E4` — `Q1`, `F4` — `40`.
- `E5` — `Q2`, `F5` — `20`.
- `E6` — `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- `E3` остается `West`, но ячейка `F3` пуста.
- `E4` — `Q1`, `F4` — `40`.
- `E5` — `Q2`, `F5` — `20`.
- `E6` — `West Total`, `F6` — `60`.
- Группа `East` занимает строки 7–10 и заканчивается в строке 10 значениями `East Total` и `70`.
- Группа `North` занимает строки 11–14 и заканчивается в строке 14 значениями `North Total` и `80`.
- `E15` — `Grand Total`, `F15` — `210`.
Отдельные строки промежуточных итогов располагаются внизу каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку промежуточного итога.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/nodejs-java/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/nodejs-java/manual-sort-pivot-field/)
- [Разворачивание и сворачивание элементов поля сводной таблицы](/cells/ru/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Группировка полей сводной таблицы](/cells/ru/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}