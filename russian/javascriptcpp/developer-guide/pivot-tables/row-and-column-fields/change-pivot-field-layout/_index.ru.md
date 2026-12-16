---
title: Изменение макета поля сводной таблицы
linktitle: Изменение макета
description: Узнайте, как изменить макеты вложенных полей строк сводной таблицы в Aspose.Cells for JavaScript via C++, используя контурную форму, компактную форму, табличную форму и настраиваемые подытоги сводной таблицы.
keywords: Aspose.Cells, JavaScript via C++, сводная таблица, поле сводной таблицы, showInOutlineForm, showInCompactForm, showSubtotalAtTop, контурная форма, компактная форма, табличная форма, подытоги
type: docs
weight: 130
url: /ru/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Когда в область строк сводной таблицы помещены два или более полей, например `region` и `quarter`, где `quarter` вложен в `region`, элементы внутреннего поля располагаются вложенно под элементами внешнего поля. Значения по умолчанию и результаты отображения, показанные на этой странице, проверены с помощью Aspose.Cells for JavaScript via C++ 26.11.
Aspose.Cells управляет этим вложением с помощью трех логических свойств внешнего `PivotField`, доступных для чтения и записи. Эти свойства соответствуют следующим параметрам на вкладке **Макет и печать** в диалоговом окне **Параметры поля** Excel:
- `showInOutlineForm`: **Отображать метки элементов в контурной форме**
- `showInCompactForm`: **Отображать метки следующего поля в том же столбце (компактная форма)**
- `showSubtotalAtTop`: **Показывать подытоги в верхней части группы**
- **`PivotField.showInOutlineForm`**
  - Это свойство доступно для чтения и записи.
  - У новой сводной таблицы его значение по умолчанию равно `true`.
  - Установка значения `false` отключает контурный макет и формирует табличный макет.
  - В табличном макете первый вложенный элемент располагается в одной строке с внешней меткой, внешняя метка не повторяется в последующих строках детализации, а каждая группа заканчивается отдельной строкой подытога, например `West Total`.
- **`PivotField.showInCompactForm`**
  - Это свойство доступно для чтения и записи.
  - У новой сводной таблицы его значение по умолчанию равно `true`.
  - Пока это свойство имеет значение `true`, метки вложенного поля отображаются в том же столбце, что и метки внешнего поля.
  - Установка значения `false` выделяет для вложенного поля отдельный столбец, что создает некомпактную контурную форму.
  - Компактная форма является подрежимом контурного макета. Поэтому `showInCompactForm` влияет только на отображение, пока `showInOutlineForm` имеет значение `true`.
- **`PivotField.showSubtotalAtTop`**
  - Это свойство доступно для чтения и записи.
  - У новой сводной таблицы его значение по умолчанию равно `true`.
  - Если это свойство имеет значение `true`, подытог внешнего элемента отображается в собственной строке этого элемента в верхней части группы.
  - Установка значения `false` размещает подытог после строк детализации группы в отдельной строке с меткой, состоящей из имени элемента и слова `Total`, например `West Total`.

{{% alert color="primary" %}}
Эти три свойства взаимодействуют. `showInCompactForm` влияет только на отображение, пока `showInOutlineForm` имеет значение `true`, а в табличном макете, создаваемом при `showInOutlineForm = false`, строки подытогов всегда располагаются ниже своих групп независимо от значения `showSubtotalAtTop`.
{{% /alert %}}

Примените эти свойства к внешнему полю строк, то есть к полю, элементы которого содержат вложенное поле. После изменения свойства вызовите `pivotTable.calculateData()`, чтобы отображаемый диапазон сводной таблицы отражал новый макет. Значения свойств сохраняются в определении сводной таблицы и остаются действительными после сохранения и повторной загрузки рабочей книги.
Aspose.Cells также предоставляет следующие методы без параметров, действующие на всю сводную таблицу:
- `PivotTable.showInCompactForm()` включает контурную и компактную формы для каждого поля строк.
- `PivotTable.showInOutlineForm()` включает контурную форму и отключает компактную для каждого поля строк.
- `PivotTable.showInTabularForm()` отключает обе формы для каждого поля строк.
`showInTabularForm()` является методом `PivotTable`. Чтобы применить табличный макет к одному полю, задайте свойству `showInOutlineForm` этого поля значение `false`.

## **Возможные сценарии использования**
- **Уменьшение ширины по горизонтали:** отчет с несколькими вложенными полями строк расширяется в контурной форме, поскольку каждое поле занимает отдельный столбец. Компактная форма располагает метки строк в одном столбце и позволяет сократить занимаемое по горизонтали пространство.
- **Формирование табличного перечня:** некоторые пользователи предпочитают перечень, в котором каждая группа начинается с внешней метки и первого внутреннего элемента в одной строке, затем следуют остальные строки детализации, а заканчивается группа отдельной строкой подытога. Отключение контурного макета дает такой результат.
- **Создание отчетов в бухгалтерском стиле:** бухгалтерский отчет может требовать, чтобы каждый подытог располагался после строк детализации своей группы. Установка `showSubtotalAtTop` в `false` перемещает каждый подытог в конец группы.

## **Отображение вложенных меток в отдельном столбце**
`PivotField.showInCompactForm` определяет, располагаются ли метки вложенного поля в том же столбце, что и метки внешнего поля. Сводная таблица, созданная с помощью Aspose.Cells, изначально использует компактную форму.
1. Создайте образцовую рабочую книгу и сводную таблицу.
2. Добавьте `region`, а затем `quarter` в область строк, добавьте `sales` в область данных и вызовите `calculateData()`.
3. Прочитайте макет компактной формы по умолчанию из отображаемых ячеек.
4. Установите для `pivotTable.rowFields.get(0)` значение `showInCompactForm`, равное `false`, затем снова вызовите `calculateData()`.
5. Прочитайте контурный макет и сохраните рабочую книгу как `outputPivotFieldOutlineForm.xlsx`.
До изменения макет имеет следующий вид:
- `E2` содержит `Row Labels`.
- `E4` содержит `Q1`.
- `F3` содержит `60`.
- Метка квартала находится в столбце E вместе с метками регионов, а значения занимают столбец F.
- Отображаемая область сводной таблицы занимает `E2:F12`.
После установки для `showInCompactForm` значения `false` вложенные метки перемещаются в собственный столбец, а контурный макет остается включенным. Теперь макет имеет следующий вид:
- `F2` содержит `quarter`.
- `F4` содержит `Q1`.
- `G3` содержит `60`.
- Вложенные метки теперь занимают столбец F, а значения — столбец G.
- Отображаемая область сводной таблицы увеличивается до `E2:G12`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById('runExample').addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
                console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                regionField.showInCompactForm = false;
                pivotTable.calculateData();
                console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
                console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q1
                console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 60
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldOutlineForm.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Отключение контурного макета**
`PivotField.showInOutlineForm` определяет, применяет ли поле контурный макет. Установка этого свойства в `false` отключает такой макет и создает табличное расположение:
- Первый вложенный элемент располагается в одной строке с внешней меткой.
- Внешняя метка не повторяется в последующих строках детализации группы.
- Каждая группа заканчивается отдельной строкой подытога.
- `showInCompactForm` не действует, пока `showInOutlineForm` имеет значение `false`, поэтому в примере оно остается равным значению по умолчанию.
1. Создайте с нуля ту же образцовую сводную таблицу.
2. Установите `showInOutlineForm` в `false` для `pivotTable.rowFields.get(0)` и вызовите `calculateData()`.
3. Прочитайте табличный макет из отображаемых ячеек.
4. Сохраните рабочую книгу как `outputPivotFieldTabularLayout.xlsx`.
Табличный макет занимает `E2:G12`. Его заголовки — `Row Labels` в `E2`, `quarter` в `F2` и `Sum of sales` в `G2`.
Группа West занимает строки 3–5:
- `E3` содержит `West`, `F3` содержит `Q1`, а `G3` содержит `40`.
- `F4` содержит `Q2`, а `G4` содержит `20`. Метка региона отсутствует в строке 4.
- `E5` содержит `West Total`, а `G5` содержит `60`.
Группа East занимает строки 6–8:
- `E6` содержит `East`, `F6` содержит `Q1`, а `G6` содержит `10`.
- `F7` содержит `Q2`, а `G7` содержит `60`.
- `E8` содержит `East Total`, а `G8` содержит `70`.
Группа North занимает строки 9–11:
- `E9` содержит `North`, `F9` содержит `Q1`, а `G9` содержит `30`.
- `F10` содержит `Q2`, а `G10` содержит `50`.
- `E11` содержит `North Total`, а `G11` содержит `80`.
`E12` содержит `Grand Total`, а `G12` содержит `210`. В этом макете отдельные строки подытогов располагаются ниже своих групп независимо от значения `showSubtotalAtTop`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById('runExample').addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.showInOutlineForm = false;
                pivotTable.calculateData();
                const outputLines = [];
                const printCell = (address) => {
                    const line = address + ": " + worksheet.cells.get(address).stringValue;
                    outputLines.push(line);
                    console.log(line);
                };
                printCell("E2"); // This prints: E2: Row Labels
                printCell("F2"); // This prints: F2: quarter
                printCell("G2"); // This prints: G2: Sum of sales
                printCell("E3"); // This prints: E3: West
                printCell("F3"); // This prints: F3: Q1
                printCell("G3"); // This prints: G3: 40
                printCell("F4"); // This prints: F4: Q2
                printCell("G4"); // This prints: G4: 20
                printCell("E5"); // This prints: E5: West Total
                printCell("G5"); // This prints: G5: 60
                printCell("E6"); // This prints: E6: East
                printCell("F6"); // This prints: F6: Q1
                printCell("G6"); // This prints: G6: 10
                printCell("F7"); // This prints: F7: Q2
                printCell("G7"); // This prints: G7: 60
                printCell("E8"); // This prints: E8: East Total
                printCell("G8"); // This prints: G8: 70
                printCell("E9"); // This prints: E9: North
                printCell("F9"); // This prints: F9: Q1
                printCell("G9"); // This prints: G9: 30
                printCell("F10"); // This prints: F10: Q2
                printCell("G10"); // This prints: G10: 50
                printCell("E11"); // This prints: E11: North Total
                printCell("G11"); // This prints: G11: 80
                printCell("E12"); // This prints: E12: Grand Total
                printCell("G12"); // This prints: G12: 210
                const result = document.getElementById('result');
                result.textContent = '';
                const pre = document.createElement('pre');
                pre.style.whiteSpace = 'pre-wrap';
                pre.textContent = outputLines.join('\n');
                result.appendChild(pre);
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldTabularLayout.xlsx";
                downloadLink.style.display = "block";
                const doneMessage = document.createElement('p');
                doneMessage.style.color = "green";
                doneMessage.textContent = "Done! Click the download link to get the result file.";
                result.appendChild(doneMessage);
            });
        });
    </script>
</html>
```

## **Отображение подытогов под строками детализации**
`PivotField.showSubtotalAtTop` определяет положение подытога внешнего элемента. По умолчанию в компактном макете это свойство имеет значение `true`, и подытог региона отображается в строке самого региона в верхней части группы. Когда свойство имеет значение `false`, строка региона сохраняет метку, но не содержит значения, за ней следуют строки детализации, а группу завершает отдельная строка, например `West Total`.
1. Создайте образцовую сводную таблицу с нуля и вызовите `calculateData()`.
2. Выведите значение `regionField.showSubtotalAtTop` и прочитайте `F3`, чтобы показать макет по умолчанию с подытогами в верхней части групп.
3. Установите `regionField.showSubtotalAtTop` в `false` и снова вызовите `calculateData()`.
4. Прочитайте новый макет и сохраните рабочую книгу как `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Перезагрузите сохраненную рабочую книгу, повторно получите `rowFields.get(0)` и прочитайте `showSubtotalAtTop`, чтобы показать, что настройка хранится в сводной таблице.
До изменения область сводной таблицы занимает `E2:F12`:
- `E3` содержит `West`, а `F3` содержит `60`.
- `E4` содержит `Q1`, а `F4` содержит `40`.
- `E5` содержит `Q2`, а `F5` содержит `20`.
- `E6` содержит `East`.
После изменения область сводной таблицы занимает `E2:F15`:
- `E3` по-прежнему содержит `West`, но ячейка `F3` пуста.
- `E4` содержит `Q1`, а в `F4` находится `40`.
- `E5` содержит `Q2`, а в `F5` находится `20`.
- `E6` содержит `West Total`, а в `F6` находится `60`.
- Группа East занимает строки 7–10; в строке 10 находятся `East Total` и `70`.
- Группа North занимает строки 11–14; в строке 14 находятся `North Total` и `80`.
- `E15` содержит `Grand Total`, а `F15` содержит `210`.
Отдельные строки подытогов располагаются в нижней части каждой группы. Область сводной таблицы увеличивается на три строки, поскольку каждая из трех региональных групп получает отдельную строку подытога.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Pivot Field Subtotals at Bottom Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Pivot Field Subtotals at Bottom Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                const { Workbook, SaveFormat } = AsposeCells;
                document.getElementById("runExample").addEventListener("click", async () => {
                    const workbook = new Workbook();
                    const worksheet = workbook.worksheets.get(0);
                    worksheet.cells.get("A1").value = "region";
                    worksheet.cells.get("B1").value = "quarter";
                    worksheet.cells.get("C1").value = "sales";
                    worksheet.cells.get("A2").value = "West";
                    worksheet.cells.get("B2").value = "Q1";
                    worksheet.cells.get("C2").value = 40;
                    worksheet.cells.get("A3").value = "East";
                    worksheet.cells.get("B3").value = "Q1";
                    worksheet.cells.get("C3").value = 10;
                    worksheet.cells.get("A4").value = "West";
                    worksheet.cells.get("B4").value = "Q2";
                    worksheet.cells.get("C4").value = 20;
                    worksheet.cells.get("A5").value = "East";
                    worksheet.cells.get("B5").value = "Q2";
                    worksheet.cells.get("C5").value = 60;
                    worksheet.cells.get("A6").value = "North";
                    worksheet.cells.get("B6").value = "Q1";
                    worksheet.cells.get("C6").value = 30;
                    worksheet.cells.get("A7").value = "North";
                    worksheet.cells.get("B7").value = "Q2";
                    worksheet.cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: True
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
                    regionField.showSubtotalAtTop = false;
                    pivotTable.calculateData();
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: False
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    const f3 = worksheet.cells.get("F3").stringValue;
                    console.log("F3 is empty: " + (f3 === "" ? "True" : "False")); // This prints: F3 is empty: True
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
                    console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
                    console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
                    const f7 = worksheet.cells.get("F7").stringValue;
                    console.log("F7 is empty: " + (f7 === "" ? "True" : "False")); // This prints: F7 is empty: True
                    console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
                    console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
                    console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
                    console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
                    console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
                    console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
                    console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
                    const f11 = worksheet.cells.get("F11").stringValue;
                    console.log("F11 is empty: " + (f11 === "" ? "True" : "False")); // This prints: F11 is empty: True
                    console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
                    console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
                    console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
                    console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
                    console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
                    console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
                    console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
                    console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    const blob = new Blob([outputData]);
                    const downloadLink = document.getElementById("downloadLink");
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputPivotFieldSubtotalsAtBottom.xlsx";
                    downloadLink.style.display = "block";
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                    const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                    const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop after reload: " + (reloadedRegionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop after reload: False
                    document.getElementById("result").innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
                });
            });
        </script>
    </body>
</html>
```

## **Сопутствующие статьи**
- [Автоматическая сортировка поля сводной таблицы](/cells/ru/javascript-cpp/auto-sort-pivot-field/)
- [Ручная сортировка поля сводной таблицы](/cells/ru/javascript-cpp/manual-sort-pivot-field/)
- [Развертывание и свертывание элементов поля сводной таблицы](/cells/ru/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Группировка полей в сводной таблице](/cells/ru/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}