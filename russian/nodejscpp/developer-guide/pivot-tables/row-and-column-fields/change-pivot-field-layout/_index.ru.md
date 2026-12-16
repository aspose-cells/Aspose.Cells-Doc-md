---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как с помощью Aspose.Cells for Node.js via C++ изменять макеты вложенных полей строк сводной таблицы, применять иерархическую, компактную и табличную формы и настраивать подытоги сводной таблицы.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, сводная таблица, поле сводной таблицы, showInOutlineForm, showInCompactForm, showSubtotalAtTop, иерархическая форма, компактная форма, табличная форма, подытоги
type: docs
weight: 130
url: /ru/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Когда два или более поля размещаются в области строк сводной таблицы, например `region` над `quarter`, элементы внутреннего поля располагаются под элементами внешнего поля. Значения по умолчанию и результаты отображения, показанные на этой странице, проверены с помощью Aspose.Cells for Node.js via C++ 26.11.
Aspose.Cells управляет такой вложенностью с помощью трех доступных для чтения и записи свойств типа `Boolean` внешнего поля `PivotField`. Эти свойства соответствуют следующим параметрам на вкладке **Макет и печать** в диалоговом окне параметров поля Excel:
- `showInOutlineForm`: **Показывать метки элементов в иерархической форме**
- `showInCompactForm`: **Отображать метки следующего поля в том же столбце (компактная форма)**
- `showSubtotalAtTop`: **Показывать подытоги в верхней части группы**
- **`PivotField.showInOutlineForm`**
  - Это свойство типа `Boolean`, доступное для чтения и записи.
  - У вновь созданной сводной таблицы значение этого свойства по умолчанию равно `true`.
  - Установка значения `false` отключает иерархический макет и формирует табличный макет.
  - В табличном макете первый вложенный элемент располагается в одной строке с внешней меткой, внешняя метка не повторяется в последующих строках детализации, а каждая группа заканчивается отдельной строкой подытога, например `West Total`.
- **`PivotField.showInCompactForm`**
  - Это свойство типа `Boolean`, доступное для чтения и записи.
  - У вновь созданной сводной таблицы значение этого свойства по умолчанию равно `true`.
  - Пока значение свойства равно `true`, метки вложенного поля отображаются в том же столбце, что и метки внешнего поля.
  - Установка значения `false` выделяет для вложенного поля отдельный столбец, формируя некомпактную иерархическую форму.
  - Компактная форма является подрежимом иерархического макета. Поэтому `showInCompactForm` влияет только на отображение, пока `showInOutlineForm` остается `true`.
- **`PivotField.showSubtotalAtTop`**
  - Это свойство типа `Boolean`, доступное для чтения и записи.
  - У вновь созданной сводной таблицы значение этого свойства по умолчанию равно `true`.
  - Когда оно равно `true`, подытог внешнего элемента отображается в строке самого элемента в верхней части группы.
  - Установка значения `false` помещает подытог после строк детализации группы в отдельную строку с меткой, состоящей из имени элемента и слова `Total`, например `West Total`.

{{% alert color="primary" %}}
Эти три свойства взаимодействуют. `showInCompactForm` влияет на отображение только при `showInOutlineForm = true`, а в табличном макете, создаваемом при `showInOutlineForm = false`, строки подытогов всегда располагаются под соответствующими группами независимо от значения `showSubtotalAtTop`.
{{% /alert %}}

Примените эти свойства к внешнему полю строки, элементы которого включают вложенное поле. После изменения свойства вызовите `pivotTable.calculateData()`, чтобы новый макет отражался в отображаемом диапазоне сводной таблицы. Значения свойств сохраняются в определении сводной таблицы и остаются действительными после сохранения и повторной загрузки рабочей книги.
Aspose.Cells также предоставляет следующие методы без параметров для настройки макета всей сводной таблицы:
- `pivotTable.showInCompactForm()` устанавливает для каждого поля строки значение `true` в свойствах `showInOutlineForm` и `showInCompactForm`.
- `pivotTable.showInOutlineForm()` устанавливает для каждого поля строки значение `true` в свойстве `showInOutlineForm` и значение `false` в свойстве `showInCompactForm`.
- `pivotTable.showInTabularForm()` устанавливает для каждого поля строки значение `false` в свойствах `showInOutlineForm` и `showInCompactForm`.
`showInTabularForm()` является методом `PivotTable`. Чтобы применить табличный макет к отдельному полю, установите его свойство `showInOutlineForm` в `false`.

## **Возможные сценарии использования**
- **Уменьшение горизонтальной ширины:** В иерархической форме отчет с несколькими вложенными полями строк становится широким, поскольку каждое поле занимает отдельный столбец. Компактная форма позволяет сохранить метки строк в одном столбце и сэкономить горизонтальное пространство.
- **Создание табличного списка:** Некоторые пользователи предпочитают список, в котором каждая группа начинается с внешней метки и первого внутреннего элемента, расположенных рядом, продолжается остальными строками детализации и завершается отдельной строкой подытога. Отключение иерархического макета создает такой результат.
- **Создание отчетов в бухгалтерском стиле:** В бухгалтерском отчете может потребоваться размещение каждого подытога после строк детализации своей группы. Установка для `showSubtotalAtTop` значения `false` перемещает каждый подытог в нижнюю часть группы.

## **Отображение вложенных меток в отдельном столбце**
`PivotField.showInCompactForm` определяет, располагаются ли метки вложенного поля в том же столбце, что и метки внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально использует компактную форму.
1. Создайте образцовую рабочую книгу и сводную таблицу.
2. Добавьте `region`, а затем `quarter` в область строк, `sales` в область данных и вызовите `calculateData()`.
3. Считайте отображаемые ячейки, чтобы получить компактный макет по умолчанию.
4. Установите `showInCompactForm` в `false` для `pivotTable.rowFields.get(0)`, затем снова вызовите `calculateData()`.
5. Считайте отображаемые ячейки, чтобы получить иерархический макет, и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет имеет следующий вид:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Метка квартала находится в столбце `E` вместе с метками регионов, а значения занимают столбец `F`.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После установки `showInCompactForm` в `false` вложенные метки перемещаются в отдельный столбец, при этом иерархический макет остается включенным. Макет имеет следующий вид:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные метки теперь занимают столбец `F`, а значения занимают столбец `G`.
- Отображаемая область сводной таблицы занимает `E2:G12`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Отключение иерархического макета**
`PivotField.showInOutlineForm` определяет, применяется ли к полю иерархический макет. Установка этого свойства в `false` отключает его и формирует табличное расположение:
- Первый вложенный элемент располагается в одной строке с внешней меткой.
- Внешняя метка не повторяется в последующих строках детализации группы.
- Каждая группа заканчивается отдельной строкой подытога.
- `showInCompactForm` не влияет на макет, пока `showInOutlineForm` имеет значение `false`, поэтому в примере значение `showInCompactForm` остается равным значению по умолчанию.
1. Создайте с нуля ту же образцовую сводную таблицу.
2. Установите `showInOutlineForm` в `false` для `pivotTable.rowFields.get(0)` и вызовите `calculateData()`.
3. Считайте отображаемые ячейки, чтобы получить табличный макет.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. Заголовки макета — `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа `West` занимает строки 3–5:
- `E3` — `West`, `F3` — `Q1`, `G3` — `40`.
- `F4` — `Q2`, `G4` — `20`. Метка региона отсутствует в строке 4.
- `E5` — `West Total`, `G5` — `60`.
Группа `East` занимает строки 6–8:
- `E6` — `East`, `F6` — `Q1`, `G6` — `10`.
- `F7` — `Q2`, `G7` — `60`.
- `E8` — `East Total`, `G8` — `70`.
Группа `North` занимает строки 9–11:
- `E9` — `North`, `F9` — `Q1`, `G9` — `30`.
- `F10` — `Q2`, `G10` — `50`.
- `E11` — `North Total`, `G11` — `80`.
`E12` — `Grand Total`, `G12` — `210`. В этом макете отдельные строки подытогов всегда располагаются под соответствующими группами независимо от значения `showSubtotalAtTop`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Отображение подытогов под строками детализации**
`PivotField.showSubtotalAtTop` определяет положение подытога внешнего элемента. По умолчанию в компактном макете это свойство равно `true`, и подытог региона отображается в строке этого региона в верхней части группы. Когда свойство равно `false`, строка региона сохраняет метку, но не содержит значения, за ней следуют строки детализации, а группа завершается отдельной строкой, например `West Total`.
1. Создайте образцовую сводную таблицу с нуля и вызовите `calculateData()`.
2. Выведите `regionField.showSubtotalAtTop` и прочитайте `F3`, чтобы показать макет по умолчанию с подытогами в верхней части.
3. Установите `regionField.showSubtotalAtTop` в `false` и снова вызовите `calculateData()`.
4. Прочитайте новый макет и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, повторно получите `rowFields.get(0)` и прочитайте `showSubtotalAtTop`, чтобы показать, что эта настройка сохранена в сводной таблице.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` — `West`, `F3` — `60`.
- `E4` — `Q1`, `F4` — `40`.
- `E5` — `Q2`, `F5` — `20`.
- `E6` — `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- `E3` по-прежнему содержит `West`, но ячейка `F3` пуста.
- `E4` — `Q1`, а в `F4` находится `40`.
- `E5` — `Q2`, а в `F5` находится `20`.
- `E6` — `West Total`, а в `F6` находится `60`.
- Группа `East` занимает строки 7–10 и заканчивается строкой `East Total`; в строке 10 указано значение `70`.
- Группа `North` занимает строки 11–14 и заканчивается строкой `North Total`; в строке 14 указано значение `80`.
- `E15` — `Grand Total`, `F15` — `210`.
Отдельные строки подытогов располагаются в нижней части каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку подытога.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/nodejs-cpp/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/nodejs-cpp/manual-sort-pivot-field/)
- [Разворачивание и сворачивание элементов поля сводной таблицы](/cells/ru/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Группировка полей в сводной таблице](/cells/ru/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}