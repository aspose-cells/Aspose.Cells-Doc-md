---
title: Группировка полей сводной таблицы
linktitle: Группировка полей сводной таблицы
description: Узнайте, как группировать поля строк и столбцов сводной таблицы по временным периодам (месяцы, кварталы) и числовым диапазонам с помощью PivotField.Group и PivotFieldGroupOptions в Aspose.Cells for .NET.
keywords: Aspose.Cells, сводная таблица, группировка полей сводной таблицы, PivotField.Group, PivotFieldGroupOptions, группировка по датам, группировка чисел, месяцы, кварталы, числовой диапазон, C#
type: docs
weight: 80
url: /ru/net/group-pivot-fields-in-the-pivot-table/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Возможные сценарии использования**
- Группировка полей сводной таблицы полезна, когда поле строки или столбца сводной таблицы содержит множество различных значений, например поле даты с сотнями дат или числовое поле с большим количеством разрозненных значений. Группировка объединяет эти значения в осмысленные разделы: даты — в месяцы, кварталы и годы, а числа — в диапазоны, такие как 0-1, 2-3, 4-5. Это делает большую сводную таблицу компактной и более удобной для анализа. Aspose.Cells предоставляет эту возможность через метод `PivotField.Group()` (автоматическая группировка по типу данных) и `PivotField.Group(PivotFieldGroupOptions)` (пользовательские параметры группировки).
- Группировка по датам объединяет отдельные даты в более крупные периоды, такие как дни, месяцы, кварталы и годы, и формирует временную иерархию (например, «Годы», «Кварталы», «Месяцы»). Тенденции во времени становятся видны с первого взгляда, и каждый уровень периода становится отдельным полем сводной таблицы в области строк или столбцов сводной таблицы.
- Группировка доступна только для полей, размещённых в области СТРОК или СТОЛБЦОВ сводной таблицы. Поле данных (значения) нельзя сгруппировать напрямую. Чтобы сгруппировать такое поле, необходимо сначала добавить его в область строк или столбцов сводной таблицы.

## **Автоматическая группировка полей сводной таблицы**
Перегрузка `PivotField.Group()` без параметров анализирует тип данных поля и группирует его автоматически. Поле, содержащее только даты (и пустые значения), группируется по месяцам. Поле, содержащее только числа (и пустые значения), группируется в числовые диапазоны с использованием автоматического интервала.

```csharp
using Aspose.Cells.Pivot;
// Load the sample workbook
Workbook wb = new Workbook("sampleGroupPivotFieldsInPivotTable.xlsx");
// Access the second worksheet and its pivot table
PivotTable pt = wb.Worksheets[1].PivotTables[0];
// Group the first row field automatically.
// The field contains dates, so it is grouped by months.
PivotField field = pt.RowFields[0];
field.Group();
// Calculate the pivot table data and save the output file
pt.CalculateData();
wb.Save("outputAutoGroupPivotField.xlsx");
```

## **Группировка полей сводной таблицы с пользовательскими параметрами**
Класс `PivotFieldGroupOptions` предоставляет пользовательскую конфигурацию группировки. Для полей дат задайте `StartDate`, `EndDate` и `GroupTypes`. Для числовых полей задайте `StartNumber`, `EndNumber` и `Interval`. Свойство `NewPivotField` управляет тем, создаёт ли группировка новые поля сводной таблицы рядом с исходным (см. раздел «Примечание» в конце этой статьи).

### **Группировка поля даты по месяцам и кварталам**
Следующий пример группирует поле строки с датами образца сводной таблицы по месяцам и кварталам в пределах начальной и конечной даты. Код загружает [образец Excel-файла](sampleGroupPivotFieldsInPivotTable.xlsx), выполняет группировку, вычисляет данные сводной таблицы и сохраняет сгруппированный результат. На снимке экрана показан результат: поле строки с датами теперь сгруппировано по кварталам и месяцам.
Обратите внимание, что порядок значений в `options.GroupTypes` игнорируется. Независимо от того, в каком порядке перечислены типы групп, сгруппированные поля всегда отображаются от самого крупного периода к самому мелкому: годы, кварталы, месяцы, дни, часы, минуты, секунды. В этом примере месяцы перечислены перед кварталами в `options.GroupTypes`, однако кварталы отображаются как внешний уровень, а месяцы — как внутренний.

```csharp
using Aspose.Cells.Pivot;
// Load the sample workbook
Workbook wb = new Workbook("sampleGroupPivotFieldsInPivotTable.xlsx");
// Access the second worksheet and its pivot table
PivotTable pt = wb.Worksheets[1].PivotTables[0];
// Group the first row field (a date field) by months and quarters
PivotFieldGroupOptions options = new PivotFieldGroupOptions();
options.StartDate = new DateTime(2008, 1, 1);
options.EndDate = new DateTime(2008, 9, 5);
options.GroupTypes = new PivotGroupByType[] { PivotGroupByType.Months, PivotGroupByType.Quarters };
pt.RowFields[0].Group(options);
// Calculate the pivot table data and save the output file
pt.CalculateData();
wb.Save("outputGroupPivotFieldsInPivotTable.xlsx");
```

![Сводная таблица, сгруппированная по месяцам и кварталам](group-pivot-fields-in-the-pivot-table_1.png)

### **Группировка числового поля в диапазоны**
`FieldTwo` образца сводной таблицы изначально является полем данных (значения). Поскольку группировать можно только поля строк или столбцов, код сначала вызывает `PivotTable.AddFieldToArea(PivotFieldType.Row, "FieldTwo")`, чтобы переместить `FieldTwo` в область строк, обновляет сводную таблицу, а затем группирует числовое поле в диапазоны 0-1, 2-3 и 4-5, используя `StartNumber = 0`, `EndNumber = 5` и `Interval = 2`.

```csharp
using Aspose.Cells.Pivot;
// Load the sample workbook
Workbook wb = new Workbook("sampleGroupPivotFieldsInPivotTable.xlsx");
// Access the second worksheet and its pivot table
PivotTable pt = wb.Worksheets[1].PivotTables[0];
// FieldTwo is a data field: move it to the row area first,
// because only row/column fields can be grouped
pt.AddFieldToArea(PivotFieldType.Row, "FieldTwo");
pt.CalculateData();
// Group the numeric field into the ranges 0-1, 2-3, 4-5
PivotFieldGroupOptions options = new PivotFieldGroupOptions();
options.StartNumber = 0;
options.EndNumber = 5;
options.Interval = 2;
pt.RowFields[1].Group(options);
// Calculate the pivot table data and save the output file
pt.CalculateData();
wb.Save("outputNumberGroupPivotField.xlsx");
```

## **Примечание**

{{% alert color="primary" %}}
- Перегрузки метода `PivotField.GroupBy()` устарели и удалены из API. `PivotField.Group()` и `PivotField.Group(PivotFieldGroupOptions)` являются их заменой.
- В Microsoft Excel при группировке числового поля исходное поле сводной таблицы ЗАМЕНЯЕТСЯ сгруппированными диапазонами, тогда как при группировке поля даты создаются НОВЫЕ поля сводной таблицы (по одному для каждого уровня группы, например «Кварталы» и «Месяцы») рядом с исходным полем. Начиная с Aspose.Cells 26.10 методы `PivotField.Group()` следуют тому же поведению, что и Excel. Свойство `PivotFieldGroupOptions.NewPivotField` существует для совместимости со старыми версиями: по умолчанию оно имеет значение false для числовой группировки и true для группировки по дате и времени; установите его в значение false, если требуется, чтобы при группировке по дате исходное поле сводной таблицы заменялось, а не создавались новые поля.
- Свойство `PivotFieldGroupOptions.Interval` действует только для числовой группировки и для группировки дат по дням (например, группировка дат в 7-дневные периоды); оно игнорируется при группировке дат по месяцам, кварталам или годам.
{{% /alert %}}

## **Связанные статьи**
- [Добавление полей строк и столбцов в сводную таблицу](/cells/ru/net/pivot-table-add-row-and-column-fields/)
- [Фильтрация сводных таблиц по метке или значению](/cells/ru/net/filter-by-label-or-value-of-pivot-table/)
- [Добавление поля страницы в сводную таблицу](/cells/ru/net/add-page-field-in-pivot-table/)
- [Применение стиля к сводной таблице](/cells/ru/net/apply-style-to-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/net/refresh-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/net/discrete-group-pivot-fields/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}