---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле сводной таблицы Excel по меткам, по общим итогам поля данных или по значениям выбранной строки или столбца, а также как считывать параметры автоматической сортировки с помощью Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, сводная таблица, автоматическая сортировка, PivotField, sortBy, SortOrder, getSortSetting, общий итог, JavaScript, сводная таблица Excel
type: docs
weight: 110
url: /ru/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию поле сводной таблицы сохраняет элементы в исходном порядке. Aspose.Cells может автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.sortBy`, которые соответствуют параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.sortBy(SortOrder)` сортирует элементы по их подписям, то есть выполняет сортировку по меткам.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` сортирует элементы по значениям поля данных. Передайте `null` в качестве аргумента `cellName`, чтобы ранжировать элементы по общим итогам, или передайте имя ячейки в столбце или строке значений, чтобы ранжировать элементы только по выбранному столбцу или строке.
- `PivotField.getSortSetting()` считывает примененную конфигурацию автоматической сортировки в виде объекта `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` — это индексируемый с нуля индекс поля данных, значения которого используются для ранжирования элементов, поэтому `0` ссылается на первое поле в области данных, а `1` — на второе. В `SortOrder` определены `ASCENDING`, `DESCENDING` и `NATURAL`, причем `NATURAL` сохраняет элементы в исходном порядке.
После применения сортировки вызовите `pivotTable.calculateData()`, чтобы новая последовательность элементов была отражена в отображаемой области сводной таблицы. Коллекция `getPivotItems()` поля сохраняет исходный порядок; переупорядочиваются только отображаемые строки и столбцы, поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` и `PivotField.getNonAutoSortDefault()` являются устаревшими. Двухаргументная перегрузка `sortBy(SortOrder, int)` и четырехаргументная перегрузка `sortBy(SortOrder, int, PivotLineType, String)` также устарели. Используйте методы `sortBy` с одним и тремя аргументами вместе с `PivotField.getSortSetting()`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, сложно просматривать. Сортировка поля строки по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- Отчет о продажах лучше воспринимается, когда лидирующие показатели находятся в начале. Сортировка поля строки по общим итогам поля данных в порядке убывания перемещает элемент с наибольшим итогом наверх.
- Когда сводная таблица размещает поле в области столбцов, требуемое ранжирование часто относится только к одной строке, например к показателям отдельного квартала или региона. Сортировка по выбранной строке или столбцу ранжирует элементы по значениям этой конкретной строки или столбца, а не по общим итогам.
- Рабочий процесс, который повторно открывает сохраненные рабочие книги, может проверить существующую конфигурацию автоматической сортировки с помощью `PivotField.getSortSetting()`, не применяя сортировку повторно.

## **Сортировка по меткам**
`PivotField.sortBy(SortOrder)` сортирует элементы поля сводной таблицы по их подписям. Если метод применен к полю строки, после вызова `pivotTable.calculateData()` метки строк отображаются в алфавитном порядке по возрастанию.
Исходные данные содержат три региона в неалфавитном порядке: `West`, `East` и `North`. В качестве единственного поля данных используется столбец `sales`.
Используйте следующую последовательность для сортировки поля строки по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.getPivotTables().add("=A1:C7", 1, 4)` и используйте возвращенный объект `PivotTable` непосредственно.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Один раз вызовите `pivotTable.calculateData()`, чтобы сформировалось тело сводной таблицы.
4. Вызовите `regionField.sortBy(SortOrder.ASCENDING)` для поля строки.
5. Снова вызовите `pivotTable.calculateData()` и считывайте отображаемые метки строк.
6. Сохраните рабочую книгу как `outputAutoSortByLabel.xlsx`.
Порядок отображаемых строк изменяется с исходного порядка `West`, `East`, `North` на показанный ниже алфавитный порядок.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Если для поля уже настроена автоматическая сортировка по значениям, вызов `sortBy(SortOrder)` с одним аргументом изменяет только направление этой конфигурации, но не переключает поле обратно на сортировку по меткам. Чтобы определить активный режим, проверьте `PivotField.getSortSetting().getIsSortByLabels()`.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ранжирует элементы поля сводной таблицы по значениям поля данных, а не по их подписям. Если `cellName` имеет значение `null`, элементы ранжируются по общим итогам поля данных, указанного параметром `fieldSortedBy`.
Исходные данные дают следующие итоги по регионам: `West` — `60`, `East` — `70` и `North` — `80`. Поэтому сортировка по общим итогам в порядке убывания перемещает `North` наверх.
Используйте следующую последовательность для сортировки поля строки по общим итогам:
1. Создайте тот же образец сводной таблицы, разместив `region` в области строк, а `sales` — в качестве единственного поля данных.
2. Один раз вызовите `pivotTable.calculateData()`, чтобы сформировалось тело сводной таблицы.
3. Вызовите `regionField.sortBy(SortOrder.DESCENDING, 0, null)`, чтобы ранжировать регионы по общим итогам поля данных с индексом `0`.
4. Снова вызовите `pivotTable.calculateData()` и считывайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortByGrandTotal.xlsx`.
Порядок отображаемых строк изменяется с порядка `West`, `East`, `North` на показанный ниже порядок ранжирования.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Сортировка по выбранной строке или столбцу**
Та же перегрузка с тремя аргументами ранжирует элементы по значениям одного выбранного столбца или строки, если `cellName` указывает на ячейку в этом столбце или строке. Для поля строки подходит любая ячейка столбца значений — ячейка в теле сводной таблицы, ячейка общего итога или ячейка заголовка столбца, — поскольку Aspose.Cells определяет, к какому столбцу относится ячейка. Для поля столбца аналогично можно указать любую ячейку строки значений. В примерах используется ячейка общего итога. Ячейка за пределами столбцов значений, например ячейка метки строки или ячейка вне области сводной таблицы, приводит к исключению `IllegalArgumentException`.
В этом примере поле `quarter` размещено в области столбцов. Отображаемая сводная таблица начинается с ячейки `E2`, поэтому заголовки кварталов находятся в строке `3`, строки регионов занимают строки с 4-й по 6-ю, а строкой общего итога является строка `7`. В столбце `G` находятся значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Используйте следующую последовательность для сортировки поля строки по выбранному столбцу:
1. Создайте образец сводной таблицы, разместив `region` в области строк, `quarter` в области столбцов, а `sales` в области данных.
2. Один раз вызовите `pivotTable.calculateData()`, чтобы сформировалось тело сводной таблицы.
3. Вызовите `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")`, чтобы ранжировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.calculateData()` и считывайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortBySelectedColumn.xlsx`.
Значения `Q2` по регионам составляют: `East` — `60`, `North` — `50` и `West` — `20`, поэтому сортировка по убыванию дает показанный ниже порядок.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Поле столбца сортируется таким же образом, однако выбранная ячейка определяет строку. Столбец общего итога — `H`, а строка `West` находится в строке `4`, поэтому `H4` является ячейкой общего итога строки `West`. В строке `West` значение `Q1` равно `40`, а `Q2` — `20`, поэтому сортировка по этой строке в порядке убывания размещает `Q1` перед `Q2`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Получение параметров автоматической сортировки**
`PivotField.getSortSetting()` возвращает конфигурацию автоматической сортировки, примененную к полю в настоящий момент, в виде объекта `PivotFieldSortSetting`. Ее методы позволяют определить, как выполняется сортировка поля:
- `getSortType()` возвращает направление сортировки: `0` для `SortOrder.ASCENDING`, `1` для `SortOrder.DESCENDING` и `2` для `SortOrder.NATURAL`, при котором элементы сохраняют исходный порядок. Для нового поля возвращается `2`.
- `isSortByLabels()` возвращает `true`, если элементы сортируются по их подписям.
- `getSortBy()` возвращает индексируемый с нуля индекс поля данных, значения которого используются для ранжирования элементов, или `-1`, если поле сортируется по меткам.
- `getCell()` возвращает имя ячейки, определяющей выбранный столбец или строку значений, либо `null` для сортировки по меткам и общим итогам.
- `getLineTypeSortedBy()` возвращает `2` (`PivotLineType.GRAND_TOTAL`), если элементы ранжируются по общим итогам, и `0` (`PivotLineType.REGULAR`), если по выбранной строке или столбцу. Для сортировки по меткам также возвращается `2`, поэтому для различения режимов используется `isSortByLabels()`.
- `isSimpleSort()` возвращает `true` для нового поля и остается равным `true` после применения методов `sortBy`.
Конфигурация хранится вместе со сводной таблицей и сохраняется при сохранении и повторной загрузке рабочей книги.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/nodejs-java/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}