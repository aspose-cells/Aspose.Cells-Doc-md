---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как разворачивать или сворачивать элементы поля сводной таблицы Excel, управлять деталями всего поля сводной таблицы и контролировать отображение кнопок разворачивания/сворачивания с помощью Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, сводная таблица, разворачивание, сворачивание, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, сводная таблица Excel
type: docs
weight: 100
url: /ru/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
Сводная таблица с несколькими полями в области строк отображает иерархическую структуру. В иерархической структуре, содержащей внешнее поле `category` и внутреннее поле `product`, каждый элемент поля `category` содержит под собой соответствующие элементы поля `product`.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.IsDetailHidden` управляет состоянием развернутости или свернутости отдельного элемента сводной таблицы.
- `PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()` управляют деталями всех элементов поля.
- `PivotTable.ShowDrill` управляет отображением кнопок разворачивания и сворачивания `+` и `-` в области меток строк.
Состояние элементов и видимость кнопок — независимые аспекты. Присвоение `ShowDrill` значения `false` скрывает кнопки разворачивания и сворачивания, но не разворачивает и не сворачивает элементы сводной таблицы.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()` являются методами без параметров, которые необходимо вызывать на требуемом экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводная таблица, содержащая в области строк два или более полей, например `category` и `product`, отображает каждый внешний элемент поля `category`, а под ним — соответствующие внутренние элементы поля `product`.
- При большом количестве элементов иерархическую структуру может быть сложно просматривать. Сворачивание выбранных элементов создает отчет с акцентом на сводных показателях, но позволяет пользователям при необходимости разворачивать нужные элементы.
- Aspose.Cells поддерживает управление на уровне элементов через `PivotItem.IsDetailHidden`, на уровне всего поля через `PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()`, а также управление видимостью кнопок разворачивания и сворачивания через `PivotTable.ShowDrill`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.IsDetailHidden` — логическое свойство, значение которого можно задать. Присвойте ему значение `true`, чтобы свернуть элемент и скрыть строки, которые добавляет внутреннее поле строк. Присвойте ему значение `false`, чтобы развернуть элемент и снова отобразить эти строки.
В примере иерархической структуры `category` используется как внешнее поле строк, а `product` — как внутреннее поле строк. Получите элемент `fruit` с помощью строкового индексатора коллекции `PivotItemCollection`, например `field.PivotItems["fruit"]`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте образец сводной таблицы с помощью `sheet.PivotTables.Add("=A1:C6", 1, 4)` и используйте возвращаемый объект `PivotTable` напрямую.
2. Сначала добавьте `category` в область строк, а затем `product`. Добавьте `amount` в область данных.
3. Получите объект `PivotField` поля `category` из коллекции полей строк сводной таблицы.
4. Присвойте `field.PivotItems["fruit"].IsDetailHidden` значение `true`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова прочитайте `field.PivotItems["fruit"].IsDetailHidden` и убедитесь, что его значение равно `true`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы позже развернуть тот же элемент, задайте его свойству `IsDetailHidden` значение `false` и снова вызовите `pivotTable.CalculateData()`.
Ожидаемая структура до сворачивания `fruit` имеет следующий вид:
- Для `fruit` отображается промежуточный итог `105`, а также `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- Для `vegetable` отображается промежуточный итог `60`, а также `carrot` со значением `20` и `potato` со значением `40`.
- `Grand Total` имеет значение `165`.
После сворачивания только `fruit`:
- Дочерние строки `fruit` скрыты, а в строке `fruit` отображается `105`.
- `vegetable` остается развернутым и отображает `60`, при этом `carrot` показывает `20`, а `potato` — `40`.
- `Grand Total` сохраняет значение `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.HideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.ShowAllDetails()` разворачивает все ранее свернутые элементы этого поля. Оба метода не принимают аргументов.
Примените эту операцию к внешнему полю `category`, чтобы были затронуты внутренние элементы поля `product` под каждой категорией. После каждой операции вызывайте `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Получите объект `PivotField` поля `category` из коллекции полей строк.
3. Вызовите `categoryField.HideAllDetails()` без аргументов.
4. Вызовите `pivotTable.CalculateData()`.
5. Убедитесь, что остались только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.ShowAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.CalculateData()`.
8. Убедитесь, что полная иерархическая структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная структура содержит `fruit` с промежуточным итогом `105`, `apple` со значением `50`, `banana` со значением `30`, `cherry` со значением `25`, `vegetable` с промежуточным итогом `60`, `carrot` со значением `20`, `potato` со значением `40` и `Grand Total` со значением `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.ShowDrill` — логическое свойство, значение по умолчанию которого равно `true`. Оно соответствует параметру Excel **«Показывать кнопки разворачивания/сворачивания»** в окне **«Параметры сводной таблицы»**.
Присвойте `ShowDrill` значение `false`, чтобы скрыть кнопки разворачивания и сворачивания `+` и `-` рядом с метками строк. Свойство хранится в определении сводной таблицы как атрибут `showDrill`; его значение сохраняется при сохранении и повторной загрузке рабочей книги.
`ShowDrill` управляет только видимостью кнопок. Он не изменяет состояние развернутости или свернутости элементов сводной таблицы. Не путайте его с `EnableDrilldown`, который управляет возможностью перехода к исходным строкам при двойном щелчке, а не отображением средств управления разворачиванием структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение параметра:
1. Создайте тот же образец сводной таблицы, разместив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Убедитесь, что значение `ShowDrill` у новой сводной таблицы равно `true`.
3. Присвойте `pivotTable.ShowDrill` значение `false`, не изменяя `EnableDrilldown`.
4. Вызовите `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Повторно откройте сохраненную рабочую книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что значение `ShowDrill` по-прежнему равно `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют текущее состояние развернутости или свернутости. Поскольку в примере ни один элемент явно не свернут, структура, развернутая по умолчанию, остается развернутой.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/net/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/net/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/net/top-10-show-or-filter-in-pivot-table/)
- [Обновление сводной таблицы](/cells/ru/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}