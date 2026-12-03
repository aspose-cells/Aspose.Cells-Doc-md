---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы полей сводной таблицы Excel, управлять отображением деталей всего поля сводной таблицы и настраивать отображение кнопок разворачивания/сворачивания с помощью Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, сводная таблица Excel
type: docs
weight: 100
url: /ru/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает иерархическую структуру. Если в ней есть внешнее поле `category` и внутреннее поле `product`, под каждым элементом категории отображаются соответствующие элементы продукта.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.isDetailHidden` управляет состоянием отдельного элемента сводной таблицы: развернут он или свернут.
- `PivotField.showAllDetails()` и `PivotField.hideAllDetails()` управляют отображением деталей всех элементов поля.
- `PivotTable.showDrill` определяет, отображаются ли кнопки разворачивания `+` и сворачивания `-` в области меток строк.
Состояние элементов и видимость кнопок — независимые аспекты. Если задать для `showDrill` значение `false`, кнопки разворачивания и сворачивания будут скрыты, но ни один элемент сводной таблицы не будет развернут или свернут.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` и `PivotField.hideAllDetails()` являются методами без параметров, поэтому их необходимо вызывать на нужном экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая два или более поля в области строк, например `category` и `product`, отображает каждый внешний элемент категории с соответствующими внутренними элементами продукта под ним.
- Большие иерархические структуры могут затруднять просмотр. Свертывание выбранных элементов позволяет сначала отображать сводные данные, а при необходимости пользователи могут развернуть нужные элементы.
- Aspose.Cells поддерживает управление на уровне элементов через `PivotItem.isDetailHidden`, на уровне поля через `PivotField.showAllDetails()` и `PivotField.hideAllDetails()`, а также видимость кнопок разворачивания и сворачивания через `PivotTable.showDrill`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.isDetailHidden` — логическое свойство, значение которого можно задавать. Установите для него значение `true`, чтобы свернуть элемент и скрыть строки, добавляемые внутренним полем строк. Установите значение `false`, чтобы развернуть элемент и снова отобразить эти строки.
В примере `category` используется как внешнее поле строк, а `product` — как внутреннее. Получите элемент `fruit` из коллекции элементов сводной таблицы, например с помощью `field.getPivotItems().get("fruit")`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте образец сводной таблицы с помощью `sheet.getPivotTables().add("=A1:C6", 1, 4)` и используйте возвращенный объект `PivotTable` напрямую.
2. Сначала добавьте `category` в область строк, а затем — `product`. Добавьте `amount` в область данных.
3. Получите поле `category` типа `PivotField` из коллекции полей строк сводной таблицы.
4. Установите для `field.getPivotItems().get("fruit").isDetailHidden` значение `true`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.calculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова прочитайте `field.getPivotItems().get("fruit").isDetailHidden` и убедитесь, что его значение равно `true`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы впоследствии развернуть тот же элемент, установите для его свойства `isDetailHidden` значение `false` и снова вызовите `pivotTable.calculateData()`.
Ожидаемая структура до сворачивания `fruit`:
- `fruit` имеет подытог `105` и отображает `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- `vegetable` имеет подытог `60` и отображает `carrot` со значением `20` и `potato` со значением `40`.
- `Grand Total` равен `165`.
После сворачивания только `fruit`:
- Дочерние строки `fruit` скрыты, а строка `fruit` отображает `105`.
- `vegetable` остается развернутым и отображает `60`, при этом `carrot` отображает `20`, а `potato` — `40`.
- `Grand Total` остается равным `165`.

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById("runExample").addEventListener("click", async () => {
                const { AsposeCells } = require("aspose.cells.js");
                const { Workbook, SaveFormat } = AsposeCells;
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const categoryField = pivotTable.rowFields.get(0);
                const fruitItem = categoryField.pivotItems.get("fruit");
                fruitItem.isDetailHidden = true;
                pivotTable.calculateData();
                // The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
                const isDetailHidden = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(isDetailHidden ? "True" : "False"); // This prints: True
                const outputData = workbook.save(SaveFormat.Xlsx);
                if (!outputData || outputData.byteLength === 0) {
                    throw new Error("The output workbook was not created.");
                }
                const blob = new Blob([outputData], {
                    type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                });
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotItem.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">The fruit pivot item is collapsed. Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.hideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.showAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Примените операцию к внешнему полю `category`, чтобы детали внутреннего поля `product` под каждой категорией были развернуты или свернуты. После каждой операции вызывайте `pivotTable.calculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Получите поле `category` типа `PivotField` из коллекции полей строк.
3. Вызовите `categoryField.hideAllDetails()` без аргументов.
4. Вызовите `pivotTable.calculateData()`.
5. Убедитесь, что остались только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.showAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.calculateData()`.
8. Убедитесь, что полная иерархическая структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
В восстановленной структуре отображаются `fruit` со значением `105`, `apple` со значением `50`, `banana` со значением `30`, `cherry` со значением `25`, `vegetable` со значением `60`, `carrot` со значением `20`, `potato` со значением `40` и `Grand Total` со значением `165`.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8" />
    <title>Aspose.Cells Example</title>
</head>
<body>
    <h1>Aspose.Cells Example</h1>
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
                const sheet = workbook.worksheets.get(0);
                const cells = sheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = sheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                const categoryField = pivotTable.rowFields.get(0);
                categoryField.hideAllDetails();
                pivotTable.calculateData();
                // Every category item is collapsed after HideAllDetails.
                const fruitHiddenAfterCollapse = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                const vegetableHiddenAfterCollapse = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                categoryField.showAllDetails();
                pivotTable.calculateData();
                // Every category item is expanded again after ShowAllDetails.
                const fruitHiddenAfterExpand = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                const vegetableHiddenAfterExpand = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                document.getElementById("result").innerHTML = `
                    <p style="color: green;">
                        fruit IsDetailHidden after collapse: ${fruitHiddenAfterCollapse ? "True" : "False"}<br />
                        vegetable IsDetailHidden after collapse: ${vegetableHiddenAfterCollapse ? "True" : "False"}<br />
                        fruit IsDetailHidden after expand: ${fruitHiddenAfterExpand ? "True" : "False"}<br />
                        vegetable IsDetailHidden after expand: ${vegetableHiddenAfterExpand ? "True" : "False"}
                    </p>
                    <p style="color: green;">Done! Click the download link to get the result file.</p>
                `;
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotField.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</body>
</html>
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.showDrill` — логическое свойство со значением по умолчанию `true`. Оно соответствует параметру **Показывать кнопки разворачивания/сворачивания** в разделе «Параметры сводной таблицы» Excel.
Установите для `showDrill` значение `false`, чтобы скрыть кнопки разворачивания `+` и сворачивания `-` рядом с метками строк. Свойство сохраняется в определении сводной таблицы как атрибут `showDrill` и сохраняется при повторной загрузке рабочей книги.
`showDrill` управляет только видимостью кнопок и не изменяет состояние развернутости или свернутости элементов сводной таблицы. Не путайте его с `enableDrilldown`, который управляет переходом к исходным строкам по двойному щелчку, а не отображением средств разворачивания и сворачивания иерархии.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение параметра:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Убедитесь, что значение `showDrill` новой сводной таблицы равно `true`.
3. Установите для `pivotTable.showDrill` значение `false`, не изменяя `enableDrilldown`.
4. Вызовите `pivotTable.calculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Снова откройте сохраненную рабочую книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что `showDrill` остается равным `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют прежнее состояние развернутости или свернутости. Поскольку в примере ни один элемент явно не сворачивается, исходная иерархическая структура по умолчанию остается развернутой.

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
        const runButton = document.getElementById('runExample');
        runButton.disabled = true;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            runButton.disabled = false;
            runButton.addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "category";
                worksheet.cells.get("B1").value = "product";
                worksheet.cells.get("C1").value = "amount";
                worksheet.cells.get("A2").value = "fruit";
                worksheet.cells.get("B2").value = "apple";
                worksheet.cells.get("C2").value = 50;
                worksheet.cells.get("A3").value = "fruit";
                worksheet.cells.get("B3").value = "banana";
                worksheet.cells.get("C3").value = 30;
                worksheet.cells.get("A4").value = "vegetable";
                worksheet.cells.get("B4").value = "carrot";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "vegetable";
                worksheet.cells.get("B5").value = "potato";
                worksheet.cells.get("C5").value = 40;
                worksheet.cells.get("A6").value = "fruit";
                worksheet.cells.get("B6").value = "cherry";
                worksheet.cells.get("C6").value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                // A new PivotTable shows the expand/collapse buttons by default.
                console.log(pivotTable.showDrill ? "True" : "False"); // This prints: True
                pivotTable.showDrill = false;
                pivotTable.calculateData();
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const reloadedWorkbook = new Workbook(new Uint8Array(await blob.arrayBuffer()));
                const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                // ShowDrill stays disabled after the workbook is saved and reloaded.
                console.log(reloadedPivotTable.showDrill ? "True" : "False"); // This prints: False
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputShowDrillButtons.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML =
                    '<p style="color: green;">Done! Drill buttons are disabled, and the setting was preserved after saving and reloading. Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/javascript-cpp/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}