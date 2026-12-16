---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как изменить макеты вложенных полей строк сводной таблицы в Aspose.Cells for Java, используя структурную, компактную и табличную формы, а также настраиваемое размещение подытогов сводной таблицы.
keywords: Aspose.Cells, Aspose.Cells for Java, сводная таблица, поле сводной таблицы, showInOutlineForm, showInCompactForm, showSubtotalAtTop, структурная форма, компактная форма, табличная форма, подытоги
type: docs
weight: 130
url: /ru/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Если два или более поля размещены в области строк сводной таблицы, например `region` с вложенным полем `quarter`, элементы внутреннего поля располагаются внутри элементов внешнего поля. Значения по умолчанию и отображаемые результаты, показанные на этой странице, проверены в Aspose.Cells for Java 26.11.
Aspose.Cells управляет таким вложением с помощью трех доступных для чтения и записи свойств типа `boolean` внешнего `PivotField`. В Java эти свойства доступны через методы получения и установки значений. Эти свойства соответствуют следующим параметрам на вкладке **Макет и печать** в диалоговом окне **Параметры поля** Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Отображать метки элементов в структурной форме**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Отображать метки следующего поля в том же столбце (компактная форма)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Отображать подытоги в верхней части группы**
- **`PivotField.getShowInOutlineForm()` и `PivotField.setShowInOutlineForm(boolean)`**
  - Это доступное для чтения и записи свойство типа `boolean`.
  - Для новой сводной таблицы его значение по умолчанию равно `true`.
  - Установка значения `false` отключает структурный макет и формирует табличный макет.
  - В табличном макете первый вложенный элемент располагается в одной строке с внешней меткой, внешняя метка не повторяется в последующих строках с детализацией, а каждая группа завершается отдельной строкой подытога, например `West Total`.
- **`PivotField.getShowInCompactForm()` и `PivotField.setShowInCompactForm(boolean)`**
  - Это доступное для чтения и записи свойство типа `boolean`.
  - Для новой сводной таблицы его значение по умолчанию равно `true`.
  - Пока значение свойства равно `true`, метки вложенного поля отображаются в том же столбце, что и метки внешнего поля.
  - Установка значения `false` выделяет для вложенного поля отдельный столбец, формируя некомпактную структурную форму.
  - Компактная форма является подрежимом структурного макета. Поэтому `getShowInCompactForm()` влияет на отображение только когда `getShowInOutlineForm()` возвращает `true`.
- **`PivotField.getShowSubtotalAtTop()` и `PivotField.setShowSubtotalAtTop(boolean)`**
  - Это доступное для чтения и записи свойство типа `boolean`.
  - Для новой сводной таблицы его значение по умолчанию равно `true`.
  - Когда значение свойства равно `true`, подытог элемента внешнего поля отображается в строке самого элемента в верхней части его группы.
  - Установка значения `false` помещает подытог в отдельную строку после строк с детализацией группы; подпись этой строки состоит из имени элемента и слова `Total`, например `West Total`.

{{% alert color="primary" %}}
Эти три свойства работают совместно. `getShowInCompactForm()` влияет на отображение только когда `getShowInOutlineForm()` возвращает `true`, а табличный макет, сформированный с помощью `setShowInOutlineForm(false)`, отображает строки подытогов под соответствующими группами независимо от того, какое значение возвращает `getShowSubtotalAtTop()`.
{{% /alert %}}

Примените эти свойства к внешнему полю строк, то есть к полю, элементы которого включают вложенное поле. После изменения свойства вызовите `PivotTable.calculateData()`, чтобы в отображаемом диапазоне сводной таблицы отражался новый макет. Значения свойств сохраняются в определении сводной таблицы и остаются после сохранения и повторной загрузки рабочей книги.
Aspose.Cells также предоставляет следующие сокращенные методы без параметров, применяемые ко всей таблице:
- `PivotTable.showInCompactForm()` включает структурную и компактную формы для каждого поля строк.
- `PivotTable.showInOutlineForm()` включает структурную форму и отключает компактную форму для каждого поля строк.
- `PivotTable.showInTabularForm()` отключает обе формы для каждого поля строк.
`showInTabularForm()` является методом `PivotTable`. Для одного поля табличный макет можно задать вызовом `setShowInOutlineForm(false)` для этого поля.

## **Возможные сценарии применения**
- **Сокращение ширины отчета:** Отчет с несколькими вложенными полями строк становится широким в структурной форме, поскольку каждому полю соответствует отдельный столбец. Компактная форма сохраняет метки строк в одном столбце и экономит пространство по горизонтали.
- **Формирование табличного списка:** Некоторым читателям удобнее список, в котором каждая группа начинается с внешней метки и первого внутреннего элемента, расположенных рядом, а затем включает оставшиеся строки с детализацией и завершается отдельной строкой подытога. Отключение структурного макета формирует такой результат.
- **Создание отчетов в бухгалтерском стиле:** В бухгалтерском отчете может потребоваться, чтобы каждый подытог располагался после строк с детализацией своей группы. Вызов `setShowSubtotalAtTop(false)` перемещает каждый подытог в нижнюю часть группы.

## **Отображение вложенных меток в отдельном столбце**
`PivotField.getShowInCompactForm()` и `PivotField.setShowInCompactForm(boolean)` определяют, отображаются ли метки вложенного поля в том же столбце, что и метки внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально использует компактную форму.
1. Создайте образец рабочей книги и сводной таблицы.
2. Добавьте `region`, а затем `quarter` в область строк, добавьте `sales` в область данных и вызовите `calculateData()`.
3. Получите макет компактной формы по умолчанию по значениям отображенных ячеек.
4. Вызовите `setShowInCompactForm(false)` для `pivotTable.getRowFields().get(0)`, затем снова вызовите `calculateData()`.
5. Получите структурный макет и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет имеет следующий вид:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Метка квартала располагается в столбце E вместе с метками регионов, а значения занимают столбец F.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После вызова `setShowInCompactForm(false)` вложенные метки перемещаются в отдельный столбец, при этом структурный макет остается включенным. Полученный макет имеет следующий вид:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Теперь вложенные метки занимают столбец F, а значения — столбец G.
- Отображаемая область сводной таблицы расширяется до `E2:G12`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Отключение структурного макета**
`PivotField.getShowInOutlineForm()` и `PivotField.setShowInOutlineForm(boolean)` определяют, использует ли поле структурный макет. Установка значения `false` отключает этот макет и формирует табличное расположение:
- Первый вложенный элемент располагается в одной строке с внешней меткой.
- Внешняя метка не повторяется в последующих строках группы с детализацией.
- Каждая группа завершается отдельной строкой подытога.
- `getShowInCompactForm()` не оказывает влияния, пока `getShowInOutlineForm()` возвращает `false`, поэтому в примере значение этого свойства остается по умолчанию.
1. Создайте с нуля тот же образец сводной таблицы.
2. Вызовите `setShowInOutlineForm(false)` для `pivotTable.getRowFields().get(0)` и вызовите `calculateData()`.
3. Получите табличный макет по значениям отображенных ячеек.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. Его заголовки: `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа `West` занимает строки 3–5:
- `E3` содержит `West`, `F3` — `Q1`, а `G3` — `40`.
- `F4` содержит `Q2`, а `G4` — `20`. Метка региона отсутствует в строке 4.
- `E5` содержит `West Total`, а `G5` — `60`.
Группа `East` занимает строки 6–8:
- `E6` содержит `East`, `F6` — `Q1`, а `G6` — `10`.
- `F7` содержит `Q2`, а `G7` — `60`.
- `E8` содержит `East Total`, а `G8` — `70`.
Группа `North` занимает строки 9–11:
- `E9` содержит `North`, `F9` — `Q1`, а `G9` — `30`.
- `F10` содержит `Q2`, а `G10` — `50`.
- `E11` содержит `North Total`, а `G11` — `80`.
`E12` содержит `Grand Total`, а `G12` — `210`. В этом макете отдельные строки подытогов располагаются под соответствующими группами независимо от того, какое значение возвращает `getShowSubtotalAtTop()`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Отображение подытогов под строками с детализацией**
`PivotField.getShowSubtotalAtTop()` и `PivotField.setShowSubtotalAtTop(boolean)` определяют положение подытога элемента внешнего поля. По умолчанию в компактной форме это свойство имеет значение `true`, и подытог региона отображается в строке самого региона в верхней части группы. Когда значение свойства равно `false`, строка региона сохраняет метку, но не содержит значения, далее идут строки с детализацией, а отдельная строка, например `West Total`, завершает группу.
1. Создайте образец сводной таблицы с нуля и вызовите `calculateData()`.
2. Выведите значение, возвращаемое `regionField.getShowSubtotalAtTop()`, и значение ячейки `F3`, чтобы показать стандартный макет с подытогами в верхней части групп.
3. Вызовите `setShowSubtotalAtTop(false)` для `regionField` и снова вызовите `calculateData()`.
4. Получите новый макет и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, повторно получите `pivotTable.getRowFields().get(0)` и вызовите `getShowSubtotalAtTop()`, чтобы показать, что параметр сохраняется в определении сводной таблицы.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` содержит `West`, а `F3` — `60`.
- `E4` содержит `Q1`, а `F4` — `40`.
- `E5` содержит `Q2`, а `F5` — `20`.
- `E6` содержит `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- `E3` по-прежнему содержит `West`, но ячейка `F3` пуста.
- `E4` содержит `Q1`, а `F4` — `40`.
- `E5` содержит `Q2`, а `F5` — `20`.
- `E6` содержит `West Total`, а `F6` — `60`.
- Группа `East` занимает строки 7–10 и заканчивается строкой `East Total` со значением `70` в строке 10.
- Группа `North` занимает строки 11–14 и заканчивается строкой `North Total` со значением `80` в строке 14.
- `E15` содержит `Grand Total`, а `F15` — `210`.
Отдельные строки подытогов располагаются в нижней части каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку подытога.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/java/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/java/manual-sort-pivot-field/)
- [Разворачивание и сворачивание элементов поля сводной таблицы](/cells/ru/java/expand-and-collapse-pivot-field-items/)
- [Группировка полей сводной таблицы](/cells/ru/java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}