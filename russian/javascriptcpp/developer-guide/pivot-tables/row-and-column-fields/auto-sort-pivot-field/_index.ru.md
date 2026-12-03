---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле в сводной таблице Excel по меткам, общим итогам поля данных или значениям выбранной строки или столбца, а также как считывать параметры автосортировки с помощью Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript через C++, сводная таблица, автосортировка, PivotField, sortBy, SortOrder, sortSetting, общий итог, JavaScript, сводная таблица Excel
type: docs
weight: 110
url: /ru/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию поле сводной таблицы сохраняет исходный порядок своих элементов. Aspose.Cells может автоматически сортировать элементы поля сводной таблицы с помощью методов `pivotField.sortBy`, которые соответствуют параметрам **автосортировки** сводной таблицы Excel:
- `pivotField.sortBy(SortOrder)` сортирует элементы по их подписям, то есть выполняет сортировку по меткам.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` сортирует элементы по значениям поля данных. Передайте `null` в качестве аргумента `cellName`, чтобы ранжировать элементы по общим итогам, либо передайте имя ячейки в столбце или строке значений, чтобы ранжировать элементы только по выбранному столбцу или строке.
- `pivotField.sortSetting` позволяет получить примененную конфигурацию автосортировки в виде объекта `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` — это индекс поля данных (с нуля), значения которого используются для ранжирования элементов. Следовательно, `0` обозначает первое поле в области данных, а `1` — второе. `SortOrder` поддерживает значения `Ascending`, `Descending` и `Natural`, причем `Natural` сохраняет исходный порядок элементов.
После применения сортировки вызовите `pivotTable.calculateData()`, чтобы отображаемая область сводной таблицы отражала новый порядок элементов. Коллекция элементов поля сводной таблицы сохраняет исходный порядок; переупорядочиваются только отображаемые строки и столбцы, поэтому в примерах ниже читаются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` и `pivotField.nonAutoSortDefault` являются устаревшими. Вариант `sortBy(SortOrder, number)` с двумя аргументами и вариант `sortBy(SortOrder, number, PivotLineType, cellName)` с четырьмя аргументами также устарели. Вместо них используйте варианты `sortBy` с одним и тремя аргументами вместе с `pivotField.sortSetting`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, неудобно просматривать. Сортировка поля строк по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- Отчет о продажах удобнее читать, когда лучшие показатели находятся в начале. Сортировка поля строк по общим итогам поля данных в порядке убывания перемещает наибольший итог наверх.
- Если сводная таблица размещает поле в области столбцов, часто требуется ранжирование только по одной строке, например по показателям отдельного квартала или региона. Сортировка по выбранной строке или столбцу упорядочивает элементы по значениям этой строки или столбца, а не по общим итогам.
- Рабочий процесс, в котором повторно открываются сохраненные рабочие книги, позволяет проверить существующую конфигурацию автосортировки с помощью `pivotField.sortSetting` без повторного применения сортировки.

## **Сортировка по меткам**
`pivotField.sortBy(SortOrder)` сортирует элементы поля сводной таблицы по их подписям. Для поля строк после вызова `pivotTable.calculateData()` метки строк отображаются в возрастающем алфавитном порядке.
Исходные данные примера содержат три региона в неалфавитном порядке: `West`, `East` и `North`. Столбец `sales` является единственным полем данных.
Используйте следующую последовательность для сортировки поля строк по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.getPivotTables().add("=A1:C7", 1, 4)` и используйте возвращенный объект `pivotTable` непосредственно.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Вызовите `pivotTable.calculateData()` один раз, чтобы сформировать тело сводной таблицы.
4. Вызовите `regionField.sortBy(SortOrder.Ascending)` для поля строк.
5. Снова вызовите `pivotTable.calculateData()` и прочитайте отображаемые метки строк.
6. Сохраните рабочую книгу в файл `outputAutoSortByLabel.xlsx`.
Последовательность отображаемых строк изменяется с `West`, `East`, `North` на алфавитную, показанную ниже.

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
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.sortBy(AsposeCells.SortOrder.Ascending);
                pivotTable.calculateData();
                // The rendered row labels follow the sorted captions.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += worksheet.cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                labels = labels.trim();
                console.log(labels); // This prints: East North West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByLabel.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">' + labels + '</p>' +
                    '<p>Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

{{% alert color="primary" %}}
Если поле уже содержит конфигурацию автосортировки по значениям, вызов `sortBy(SortOrder)` с одним аргументом изменяет только направление этой конфигурации и не переключает поле обратно на сортировку по меткам. Проверьте `pivotField.sortSetting.isSortByLabels`, чтобы подтвердить текущий режим.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` ранжирует элементы поля сводной таблицы по значениям поля данных, а не по их подписям. Если `cellName` равен `null`, элементы ранжируются по общим итогам поля данных, указанного параметром `fieldSortedBy`.
При обработке исходных данных примера получаются следующие итоги по регионам: `West` — `60`, `East` — `70`, `North` — `80`. Поэтому сортировка по общим итогам в порядке убывания перемещает `North` наверх.
Используйте следующую последовательность для сортировки поля строк по общим итогам:
1. Создайте тот же образец сводной таблицы с `region` в области строк и `sales` как единственным полем данных.
2. Вызовите `pivotTable.calculateData()` один раз, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.sortBy(SortOrder.Descending, 0, null)`, чтобы отсортировать регионы по общим итогам поля данных с индексом `0`.
4. Снова вызовите `pivotTable.calculateData()` и прочитайте отображаемые метки строк.
5. Сохраните рабочую книгу в файл `outputAutoSortByGrandTotal.xlsx`.
Последовательность отображаемых строк изменяется с `West`, `East`, `North` на порядок, показанный ниже.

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
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                // fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
                regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                pivotTable.calculateData();
                // North totals 80, East totals 70, and West totals 60.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                const sortedLabels = labels.trim();
                console.log(sortedLabels); // This prints: North East West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByGrandTotal.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    `<p>Regions sorted by descending grand total: <strong>${sortedLabels}</strong></p>` +
                    '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Сортировка по выбранной строке или столбцу**
Тот же вариант `sortBy` с тремя аргументами ранжирует элементы по значениям одного выбранного столбца или строки, если `cellName` задает ячейку в этом столбце или строке. Для поля строк подходит любая ячейка столбца значений: ячейка тела, ячейка общего итога или ячейка заголовка столбца, поскольку Aspose.Cells определяет, к какому столбцу относится ячейка. Для поля столбцов аналогично подходит любая ячейка строки значений. В примерах используется ячейка общего итога. Ячейка за пределами столбцов значений, например ячейка метки строки или ячейка вне области сводной таблицы, вызывает ошибку выхода аргумента за допустимый диапазон.
Теперь в примере поле `quarter` размещено в области столбцов. Отображаемая сводная таблица начинается с ячейки `E2`, поэтому заголовки кварталов расположены в строке `3`, строки регионов занимают строки с `4` по `6`, а строка общего итога — строка `7`. Столбец `G` содержит значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Используйте следующую последовательность для сортировки поля строк по выбранному столбцу:
1. Создайте образец сводной таблицы с `region` в области строк, `quarter` в области столбцов и `sales` в области данных.
2. Вызовите `pivotTable.calculateData()` один раз, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.sortBy(SortOrder.Descending, 0, "G7")`, чтобы отсортировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.calculateData()` и прочитайте отображаемые метки строк.
5. Сохраните рабочую книгу в файл `outputAutoSortBySelectedColumn.xlsx`.
Значения `Q2` распределены следующим образом: `East` — `60`, `North` — `50`, `West` — `20`, поэтому сортировка в порядке убывания дает порядок, показанный ниже.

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
        });
        document.getElementById('runExample').addEventListener('click', async () => {
            const workbook = new Workbook();
            const worksheet = workbook.worksheets.get(0);
            const cells = worksheet.cells;
            cells.get("A1").value = "region";
            cells.get("B1").value = "quarter";
            cells.get("C1").value = "sales";
            cells.get("A2").value = "West";
            cells.get("B2").value = "Q1";
            cells.get("C2").value = 40;
            cells.get("A3").value = "East";
            cells.get("B3").value = "Q1";
            cells.get("C3").value = 10;
            cells.get("A4").value = "West";
            cells.get("B4").value = "Q2";
            cells.get("C4").value = 20;
            cells.get("A5").value = "East";
            cells.get("B5").value = "Q2";
            cells.get("C5").value = 60;
            cells.get("A6").value = "North";
            cells.get("B6").value = "Q1";
            cells.get("C6").value = 30;
            cells.get("A7").value = "North";
            cells.get("B7").value = "Q2";
            cells.get("C7").value = 50;
            const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
            pivotTable.calculateData();
            const regionField = pivotTable.rowFields.get(0);
            // G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
            regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
            pivotTable.calculateData();
            // East has 60, North has 50, and West has 20 in the Q2 column.
            let labels = "";
            const tableRange = pivotTable.tableRange1;
            for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
                labels += cells.get(row, tableRange.startColumn).stringValue + " ";
            }
            labels = labels.trim();
            console.log(labels); // This prints: East North West
            document.getElementById('result').textContent = labels;
            const outputData = workbook.save(SaveFormat.Xlsx);
            const blob = new Blob([outputData]);
            const downloadLink = document.getElementById('downloadLink');
            downloadLink.href = URL.createObjectURL(blob);
            downloadLink.download = "outputAutoSortBySelectedColumn.xlsx";
            downloadLink.style.display = "block";
            document.getElementById('result').innerHTML +=
                '<p style="color: green;">Done! Click the download link to get the result file.</p>';
        });
    </script>
</html>
```

Поле столбца сортируется таким же образом, однако выбранная ячейка задает строку. Столбец общего итога — `H`, а строка `West` — `4`, поэтому `H4` является ячейкой общего итога строки `West`. В строке `West` значение `Q1` равно `40`, а `Q2` — `20`, поэтому сортировка по этой строке в порядке убывания располагает `Q1` перед `Q2`.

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
            document.getElementById("runExample").addEventListener("click", () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const quarterField = pivotTable.columnFields.get(0);
                // H4 is the grand-total cell of the West row, so quarters rank by West values.
                quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
                pivotTable.calculateData();
                // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
                let headers = "";
                const tableRange = pivotTable.tableRange1;
                const headerRow = tableRange.startRow + 1;
                for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
                    headers += worksheet.cells.get(headerRow, col).stringValue + " ";
                }
                const printedHeaders = headers.trim();
                console.log(printedHeaders); // This prints: Q1 Q2 Grand Total
                document.getElementById("result").innerHTML =
                    "<p>" + printedHeaders + "</p>" +
                    "<p style=\"color: green;\">Done! Click the download link to get the result file.</p>";
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortBySelectedRow.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</html>
```

## **Получение параметров автоматической сортировки**
`pivotField.sortSetting` возвращает текущую конфигурацию автосортировки, примененную к полю, в виде объекта `PivotFieldSortSetting`. Его члены описывают способ сортировки поля:
- `sortType` возвращает направление сортировки: `0` для `Ascending`, `1` для `Descending` и `2` для `Natural`, причем `Natural` сохраняет исходный порядок элементов. Для нового поля возвращается `2`.
- `isSortByLabels` возвращает `1`, если элементы сортируются по своим подписям, и `0` в противном случае.
- `sortBy` возвращает индекс поля данных (с нуля), значения которого используются для ранжирования элементов, или `-1`, если поле сортируется по меткам.
- `cell` возвращает имя ячейки, определяющей выбранный столбец или строку значений, либо пустую строку при сортировке по меткам и по общим итогам. `JSON.stringify(cell)` выводит `""`, как показано в примере ниже.
- `lineTypeSortedBy` возвращает `2` (`GrandTotal`), если элементы ранжируются по общим итогам, и `0` (`Regular`), если они ранжируются по выбранной строке или столбцу. При сортировке по меткам также возвращается `2`, поэтому для различения режимов используется свойство `isSortByLabels`.
- `isSimpleSort` возвращает `1` для нового поля и остается равным `1` после применения методов `sortBy`.
Конфигурация хранится вместе со сводной таблицей и сохраняется при записи и повторной загрузке рабочей книги.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title>Aspose.Cells PivotTable Auto Sort Example</title>
    </head>
    <body>
        <h1>Aspose.Cells PivotTable Auto Sort Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                document.getElementById("runExample").addEventListener("click", async () => {
                    const workbook = new Workbook();
                    const worksheet = workbook.worksheets.get(0);
                    const cells = worksheet.cells;
                    cells.get("A1").value = "region";
                    cells.get("B1").value = "quarter";
                    cells.get("C1").value = "sales";
                    cells.get("A2").value = "West";
                    cells.get("B2").value = "Q1";
                    cells.get("C2").value = 40;
                    cells.get("A3").value = "East";
                    cells.get("B3").value = "Q1";
                    cells.get("C3").value = 10;
                    cells.get("A4").value = "West";
                    cells.get("B4").value = "Q2";
                    cells.get("C4").value = 20;
                    cells.get("A5").value = "East";
                    cells.get("B5").value = "Q2";
                    cells.get("C5").value = 60;
                    cells.get("A6").value = "North";
                    cells.get("B6").value = "Q1";
                    cells.get("C6").value = 30;
                    cells.get("A7").value = "North";
                    cells.get("B7").value = "Q2";
                    cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                    pivotTable.calculateData();
                    const setting = regionField.sortSetting;
                    console.log(setting.sortType); // This prints: 1
                    console.log(setting.isSortByLabels); // This prints: 0
                    console.log(setting.sortBy); // This prints: 0
                    console.log(JSON.stringify(setting.cell)); // This prints: ""
                    console.log(setting.lineTypeSortedBy); // This prints: 2
                    console.log(setting.isSimpleSort); // This prints: 1
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    // The auto sort configuration survives saving and reloading the workbook.
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedSetting = reloadedWorkbook.worksheets
                        .get(0)
                        .pivotTables.get(0)
                        .rowFields.get(0)
                        .sortSetting;
                    console.log(reloadedSetting.sortType); // This prints: 1
                    const downloadLink = document.getElementById("downloadLink");
                    const blob = new Blob([outputData], {
                        type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                    });
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputAutoSortSettings.xlsx";
                    downloadLink.style.display = "block";
                    const details = [
                        `setting.sortType = ${setting.sortType}`,
                        `setting.isSortByLabels = ${setting.isSortByLabels}`,
                        `setting.sortBy = ${setting.sortBy}`,
                        `setting.cell = ${JSON.stringify(setting.cell)}`,
                        `setting.lineTypeSortedBy = ${setting.lineTypeSortedBy}`,
                        `setting.isSimpleSort = ${setting.isSimpleSort}`,
                        `reloadedSetting.sortType = ${reloadedSetting.sortType}`
                    ].join("\n");
                    document.getElementById("result").innerHTML =
                        '<p style="color: green;">Done! Click the download link to get the result file.</p>' +
                        '<pre style="white-space: pre-wrap;"></pre>';
                    document.querySelector("#result pre").textContent = details;
                });
            });
        </script>
    </body>
</html>
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/javascript-cpp/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}