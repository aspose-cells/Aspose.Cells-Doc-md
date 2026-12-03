---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле сводной таблицы Excel по меткам, по общим итогам поля данных или по значениям выбранной строки или столбца, а также как считывать параметры автосортировки с помощью Aspose.Cells for C++.
keywords: Aspose.Cells for C++, Сводная таблица, автосортировка, PivotField, SortBy, SortOrder, SortSetting, общие итоги, C++, Сводная таблица Excel
type: docs
weight: 110
url: /ru/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию поле сводной таблицы сохраняет исходный порядок своих элементов. Aspose.Cells может автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.SortBy`, которые соответствуют параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.SortBy(SortOrder::Ascending)` сортирует элементы по их подписям, то есть выполняет сортировку по меткам.
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` сортирует элементы по значениям поля данных. Передайте `nullptr` в качестве аргумента `cellName`, чтобы ранжировать элементы по общим итогам, либо передайте имя ячейки внутри столбца или строки значений, чтобы ранжировать элементы только по выбранному столбцу или строке.
- `PivotField.GetSortSetting()` возвращает примененную конфигурацию автосортировки в виде объекта `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` задает индекс поля данных (начиная с нуля), значения которого используются для ранжирования элементов. Следовательно, `0` обозначает первое поле в области данных, а `1` — второе. `SortOrder` поддерживает значения `SortOrder::Ascending`, `SortOrder::Descending` и `SortOrder::Natural`, причем `Natural` сохраняет исходный порядок элементов.
После применения сортировки вызовите `PivotTable.CalculateData()`, чтобы отображаемая область сводной таблицы отражала новый порядок элементов. Коллекция `PivotField.GetPivotItems()` самого поля сохраняет исходный порядок; переупорядочиваются только отображаемые строки и столбцы, поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`, `PivotField.IsAscendSort()`, `PivotField.GetAutoSortField()` и `PivotField.GetNonAutoSortDefault()` устарели. Двухаргументная перегрузка `SortBy(SortOrder, int)` и четырехаргументная перегрузка `SortBy(SortOrder, int, PivotLineType, String)` также устарели. Используйте одноаргументную и трехаргументную перегрузки `SortBy` вместе с `PivotField.GetSortSetting()`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, трудно просматривать. Сортировка поля строки по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- Отчет о продажах удобнее читать, когда самые высокие показатели находятся в начале. Сортировка поля строки по общим итогам поля данных в порядке убывания перемещает наибольший итог наверх.
- Когда сводная таблица размещает поле в области столбцов, часто требуется ранжирование только по одной строке, например по показателям одного квартала или одного региона. Сортировка по выбранной строке или столбцу ранжирует элементы по значениям этой конкретной строки или столбца, а не по общим итогам.
- Рабочий процесс, в котором повторно открываются сохраненные рабочие книги, позволяет проверить существующую конфигурацию автосортировки с помощью `PivotField.GetSortSetting()` без повторного применения сортировки.

## **Сортировка по меткам**
`PivotField.SortBy(SortOrder::Ascending)` сортирует элементы поля сводной таблицы по их подписям. При применении к полю строки после вызова `PivotTable.CalculateData()` метки строк отображаются по возрастанию в алфавитном порядке.
Исходные данные содержат три региона, перечисленные в неалфавитном порядке: `West`, `East` и `North`. Столбец `sales` — единственное поле данных.
Используйте следующую последовательность для сортировки поля строки по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` и используйте возвращенный объект `PivotTable`.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Вызовите `pivotTable.CalculateData()` один раз, чтобы сформировать тело сводной таблицы.
4. Вызовите `regionField.SortBy(SortOrder::Ascending)` для поля строки.
5. Снова вызовите `pivotTable.CalculateData()` и считывайте отображаемые метки строк.
6. Сохраните рабочую книгу как `outputAutoSortByLabel.xlsx`.
В отображаемых строках порядок `West`, `East`, `North` сменяется алфавитным порядком, показанным ниже.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Если в поле уже применена конфигурация автосортировки по значениям, вызов `SortBy(SortOrder)` с одним аргументом изменяет только направление этой конфигурации; он не переключает поле обратно на сортировку по меткам. Проверьте `PivotField.GetSortSetting().GetIsSortByLabels()`, чтобы подтвердить, какой режим активен.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ранжирует элементы поля сводной таблицы по значениям поля данных вместо подписей элементов. Если `cellName` имеет значение `nullptr`, элементы ранжируются по общим итогам поля данных, указанного параметром `fieldSortedBy`.
Исходные данные дают следующие итоги по регионам: `West` — `60`, `East` — `70`, `North` — `80`. Поэтому сортировка по общим итогам в порядке убывания перемещает `North` наверх.
Используйте следующую последовательность для сортировки поля строки по общим итогам:
1. Создайте такой же образец сводной таблицы, добавив `region` в область строк, а `sales` — как единственное поле данных.
2. Вызовите `pivotTable.CalculateData()` один раз, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.SortBy(SortOrder::Descending, 0, nullptr)`, чтобы использовать поле данных с индексом `0` для ранжирования регионов по общим итогам.
4. Снова вызовите `pivotTable.CalculateData()` и считывайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortByGrandTotal.xlsx`.
Порядок отображаемых строк `West`, `East`, `North` сменяется рейтингом, показанным ниже.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Сортировка по выбранной строке или столбцу**
Та же трехаргументная перегрузка ранжирует элементы по значениям одного выбранного столбца или строки, если `cellName` указывает на ячейку внутри этого столбца или строки. Для поля строки подходит любая ячейка столбца значений — ячейка тела, ячейка общего итога или ячейка заголовка столбца, поскольку Aspose.Cells определяет столбец по этой ячейке; аналогичное правило действует для строки значений, если поле размещено в области столбцов. В примерах используется ячейка общего итога. Ячейка за пределами столбцов значений, например ячейка метки строки или ячейка за пределами области сводной таблицы, приводит к исключению `ArgumentOutOfRangeException`.
В этом примере поле `quarter` размещается в области столбцов. Верхняя левая ячейка отображаемой сводной таблицы — `E2`, поэтому заголовки кварталов находятся в строке `3`, строки регионов занимают строки с `4` по `6`, а строка общего итога находится в строке `7`. Столбец `G` содержит значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Используйте следующую последовательность для сортировки поля строки по выбранному столбцу:
1. Создайте образец сводной таблицы, добавив `region` в область строк, `quarter` в область столбцов, а `sales` — в область данных.
2. Вызовите `pivotTable.CalculateData()` один раз, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.SortBy(SortOrder::Descending, 0, "G7")`, чтобы ранжировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.CalculateData()` и считывайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortBySelectedColumn.xlsx`.
Значения `Q2` для регионов: `East` — `60`, `North` — `50`, `West` — `20`, поэтому сортировка по убыванию дает следующий порядок.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

Поле столбца сортируется таким же образом, но выбранная ячейка определяет строку. Столбец общего итога — `H`, а строка `West` находится в строке `4`, поэтому `H4` является ячейкой общего итога строки `West`. В строке `West` значение `Q1` равно `40`, а `Q2` — `20`, поэтому сортировка по этой строке в порядке убывания располагает `Q1` перед `Q2`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Получение параметров автоматической сортировки**
`PivotField.GetSortSetting()` возвращает текущую конфигурацию автосортировки, примененную к полю, в виде объекта `PivotFieldSortSetting`. Его члены показывают, как выполняется сортировка поля:
- `GetSortType()` возвращает значение `SortOrder`, определяющее направление сортировки, например `SortOrder::Ascending` или `SortOrder::Descending`. Для нового поля возвращается `SortOrder::Natural`, который сохраняет элементы в исходном порядке.
- `GetIsSortByLabels()` возвращает `true`, если элементы сортируются по их подписям.
- `GetSortBy()` возвращает индекс поля данных (с нуля), по значениям которого ранжируются элементы, или `-1`, если поле сортируется по меткам.
- `GetCell()` возвращает имя ячейки, определяющей выбранный столбец или строку значений, либо `nullptr` для сортировки по меткам и по общим итогам.
- `GetLineTypeSortedBy()` возвращает `PivotLineType::GrandTotal`, если элементы ранжируются по общим итогам, и `PivotLineType::Regular`, если по выбранной строке или столбцу. Для сортировки по меткам также возвращается `PivotLineType::GrandTotal`, поэтому для различения этих режимов следует использовать `GetIsSortByLabels()`.
- `GetIsSimpleSort()` возвращает `true` для нового поля и остается `true` после применения методов `SortBy`.
Конфигурация хранится вместе со сводной таблицей и сохраняется при сохранении и повторной загрузке рабочей книги.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/cpp/group-pivot-fields-in-the-pivot-table/)
- [Дискретная группировка элементов поля сводной таблицы](/cells/ru/cpp/discrete-group-pivot-fields/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/cpp/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}