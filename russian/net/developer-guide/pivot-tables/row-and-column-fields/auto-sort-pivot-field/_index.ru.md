---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле сводной таблицы Excel по меткам, по общим итогам поля данных или по значениям выбранной строки или столбца, а также как считывать параметры автоматической сортировки с помощью Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, сводная таблица, автоматическая сортировка, PivotField, SortBy, SortOrder, SortSetting, общие итоги, C#, сводная таблица Excel
type: docs
weight: 110
url: /ru/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию поле сводной таблицы сохраняет исходный порядок элементов. Aspose.Cells может автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.SortBy`, которые соответствуют параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.SortBy(SortOrder)` сортирует элементы по их подписям, то есть выполняет сортировку по меткам.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` сортирует элементы по значениям поля данных. Передайте `null` в качестве аргумента `cellName`, чтобы ранжировать элементы по общим итогам, или передайте имя ячейки внутри столбца или строки значений, чтобы ранжировать элементы только по выбранному столбцу или строке.
- `PivotField.SortSetting` считывает примененную конфигурацию автоматической сортировки и возвращает ее в виде объекта `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` — это индекс поля данных (с нуля), по значениям которого ранжируются элементы. Значение `0` соответствует первому полю в области данных, а `1` — второму. `SortOrder` предусматривает значения `Ascending`, `Descending` и `Natural`; `Natural` сохраняет исходный порядок элементов.
После применения сортировки вызовите `PivotTable.CalculateData()`, чтобы отображаемая область сводной таблицы отражала новый порядок элементов. Коллекция `PivotItems` самого поля сохраняет исходный порядок; переупорядочиваются только отображаемые строки и столбцы, поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` и `PivotField.NonAutoSortDefault` объявлены устаревшими. Перегрузка `SortBy(SortOrder, int)` с двумя аргументами и перегрузка `SortBy(SortOrder, int, PivotLineType, string)` с четырьмя аргументами также объявлены устаревшими. Используйте вместо них методы `SortBy` с одним и тремя аргументами вместе с `PivotField.SortSetting`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, неудобно просматривать. Сортировка поля строк по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- С отчетом о продажах удобнее работать, когда лучшие показатели находятся в начале. Сортировка поля строк по общим итогам поля данных в порядке убывания помещает наивысший итог наверх.
- Если `PivotTable` размещает поле в области столбцов, часто требуется ранжирование только по одной строке, например по показателям отдельного квартала или региона. Сортировка по выбранной строке или столбцу ранжирует элементы по значениям этой конкретной строки или столбца, а не по общим итогам.
- Рабочий процесс повторного открытия сохраненных рабочих книг позволяет проверить существующую конфигурацию автоматической сортировки через `PivotField.SortSetting`, не применяя сортировку повторно.

## **Сортировка по меткам**
`PivotField.SortBy(SortOrder)` сортирует элементы поля сводной таблицы по их подписям. После применения к полю строк и вызова `PivotTable.CalculateData()` метки строк отображаются в возрастающем алфавитном порядке.
Исходные данные содержат три региона в неалфавитном порядке: `West`, `East` и `North`. Столбец `sales` является единственным полем данных.
Используйте следующую последовательность для сортировки поля строк по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.PivotTables.Add("=A1:C7", 1, 4)` и используйте возвращенный объект `PivotTable` непосредственно.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Один раз вызовите `pivotTable.CalculateData()`, чтобы сформировалось тело сводной таблицы.
4. Вызовите `regionField.SortBy(SortOrder.Ascending)` для поля строк.
5. Снова вызовите `pivotTable.CalculateData()` и считайте отображаемые метки строк.
6. Сохраните рабочую книгу как `outputAutoSortByLabel.xlsx`.
Порядок отображаемых строк изменяется с исходного порядка `West`, `East`, `North` на алфавитный порядок, показанный ниже.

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Если поле уже содержит конфигурацию автоматической сортировки по значениям, вызов `SortBy(SortOrder)` с одним аргументом изменяет только направление этой конфигурации, но не возвращает поле к сортировке по меткам. Проверьте `PivotField.SortSetting.IsSortByLabels`, чтобы подтвердить, какой режим активен.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` ранжирует элементы поля сводной таблицы по значениям поля данных, а не по подписям элементов. Если `cellName` равен `null`, элементы ранжируются по общим итогам поля данных, индекс которого задан параметром `fieldSortedBy`.
Итоги по регионам в примере данных: `West` — `60`, `East` — `70`, `North` — `80`. Поэтому сортировка по общим итогам в порядке убывания перемещает `North` наверх.
Используйте следующую последовательность для сортировки поля строк по общим итогам:
1. Создайте тот же образец `PivotTable`, добавив `region` в область строк, а `sales` — в качестве единственного поля данных.
2. Один раз вызовите `pivotTable.CalculateData()`, чтобы сформировалось тело сводной таблицы.
3. Вызовите `regionField.SortBy(SortOrder.Descending, 0, null)`, чтобы ранжировать регионы по общим итогам поля данных с индексом `0`.
4. Снова вызовите `pivotTable.CalculateData()` и считайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortByGrandTotal.xlsx`.
Исходный порядок отображаемых строк `West`, `East`, `North` меняется на приведенный ниже рейтинг.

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **Сортировка по выбранной строке или столбцу**
Та же перегрузка с тремя аргументами ранжирует элементы по значениям одного выбранного столбца или строки, если `cellName` указывает на ячейку внутри этого столбца или строки. Для поля строк подходит любая ячейка столбца значений: ячейка тела, ячейка общего итога или ячейка заголовка столбца, поскольку Aspose.Cells определяет соответствующий столбец по этой ячейке. Аналогично для поля столбцов подходит любая ячейка строки значений. В примерах используется ячейка общего итога. Ячейка за пределами столбцов значений, например ячейка метки строки или ячейка вне области сводной таблицы, вызывает исключение `ArgumentOutOfRangeException`.
Теперь в примере `quarter` размещается в области столбцов. Начало отображаемой сводной таблицы — ячейка `E2`, поэтому заголовки кварталов расположены в строке `3`, строки регионов занимают строки с `4` по `6`, а строка общего итога находится в строке `7`. Столбец `G` содержит значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Используйте следующую последовательность для сортировки поля строк по выбранному столбцу:
1. Создайте образец `PivotTable`, добавив `region` в область строк, `quarter` в область столбцов, а `sales` в область данных.
2. Один раз вызовите `pivotTable.CalculateData()`, чтобы сформировалось тело сводной таблицы.
3. Вызовите `regionField.SortBy(SortOrder.Descending, 0, "G7")`, чтобы ранжировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.CalculateData()` и считайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortBySelectedColumn.xlsx`.
Значения столбца `Q2`: `East` — `60`, `North` — `50`, `West` — `20`, поэтому сортировка в порядке убывания формирует приведенный ниже порядок.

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
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

Поле столбцов сортируется аналогично, но выбранная ячейка определяет строку. Столбец общего итога — `H`, а строка `West` — `4`, поэтому `H4` является ячейкой общего итога строки `West`. Строка `West` содержит `Q1` со значением `40` и `Q2` со значением `20`, поэтому сортировка по этой строке в порядке убывания размещает `Q1` перед `Q2`.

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
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **Получение параметров автоматической сортировки**
`PivotField.SortSetting` возвращает конфигурацию автоматической сортировки, примененную к полю, в виде объекта `PivotFieldSortSetting`. Его члены показывают, как выполняется сортировка поля:
- `SortType` возвращает направление сортировки, заданное `SortOrder`, например `Ascending` или `Descending`. Для нового поля возвращается `Natural`, при котором элементы сохраняют исходный порядок.
- `IsSortByLabels` возвращает `true`, если элементы сортируются по подписям.
- `SortBy` возвращает индекс поля данных (с нуля), по значениям которого ранжируются элементы, или `-1`, если поле сортируется по меткам.
- `Cell` возвращает имя ячейки, указывающей на выбранный столбец или строку значений, либо `null` для сортировки по меткам и общим итогам.
- `LineTypeSortedBy` возвращает `GrandTotal`, когда элементы ранжируются по общим итогам, и `Regular`, когда они ранжируются по выбранной строке или столбцу. При сортировке по меткам также возвращается `GrandTotal`, поэтому для различения режимов используйте `IsSortByLabels`.
- `IsSimpleSort` возвращает `true` для нового поля и остается `true` после применения методов `SortBy`.
Конфигурация хранится вместе с `PivotTable` и сохраняется при сохранении и повторной загрузке рабочей книги.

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/net/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/net/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}