---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable nach Bezeichnungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte automatisch sortieren und wie Sie die Einstellungen der automatischen Sortierung mit Aspose.Cells for C++ zurücklesen.
keywords: Aspose.Cells for C++, PivotTable, automatische Sortierung, PivotField, SortBy, SortOrder, SortSetting, Gesamtsumme, C++, Excel-PivotTable
type: docs
weight: 110
url: /de/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.SortBy` automatisch sortieren. Die Methoden entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `PivotField.SortBy(SortOrder::Ascending)` sortiert die Elemente nach ihren Beschriftungen. Dies entspricht der Sortierung nach Bezeichnungen.
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `nullptr` als `cellName`-Argument, um die Elemente nach Gesamtsummen zu ordnen, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertespalte oder Wertzeile, um die Elemente ausschließlich nach der ausgewählten Spalte oder Zeile zu ordnen.
- `PivotField.GetSortSetting()` liest die angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte die Reihenfolge der Elemente bestimmen. `0` verweist somit auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` bietet `SortOrder::Ascending`, `SortOrder::Descending` und `SortOrder::Natural`, wobei `Natural` die Elemente in ihrer Quellreihenfolge belässt.
Nachdem eine Sortierung angewendet wurde, rufen Sie `PivotTable.CalculateData()` auf, damit sich die neue Elementreihenfolge im dargestellten PivotTable-Bereich niederschlägt. Die Sammlung `PivotField.GetPivotItems()` des Feldes selbst behält die Quellreihenfolge; nur die dargestellten Zeilen und Spalten werden neu angeordnet. Daher lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`, `PivotField.IsAscendSort()`, `PivotField.GetAutoSortField()` und `PivotField.GetNonAutoSortDefault()` sind veraltet. Die Überladung `SortBy(SortOrder, int)` mit zwei Argumenten und die Überladung `SortBy(SortOrder, int, PivotLineType, String)` mit vier Argumenten sind ebenfalls veraltet. Verwenden Sie stattdessen die Methoden `SortBy` mit einem beziehungsweise drei Argumenten zusammen mit `PivotField.GetSortSetting()`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in der Quellreihenfolge auflistet, ist schwer übersichtlich. Das alphabetische Sortieren des Zeilenfelds nach Bezeichnungen führt zu einer stabilen, vorhersehbaren Reihenfolge.
- Ein Vertriebsbericht ist am aussagekräftigsten, wenn die stärksten Leistungen zuerst erscheinen. Die Sortierung eines Zeilenfelds nach den Gesamtsummen eines Datenfelds in absteigender Reihenfolge bringt die höchste Summe an die Spitze.
- Wenn eine PivotTable ein Feld in den Spaltenbereich platziert, bezieht sich die relevante Rangfolge häufig nur auf eine einzelne Zeile, etwa auf die Zahlenwerte eines einzelnen Quartals oder einer einzelnen Region. Die Sortierung nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte und nicht nach den Gesamtsummen.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann eine bestehende Konfiguration der automatischen Sortierung über `PivotField.GetSortSetting()` überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.SortBy(SortOrder::Ascending)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Bei Anwendung auf ein Zeilenfeld werden die Zeilenbezeichnungen nach dem Aufruf von `PivotTable.CalculateData()` in alphabetisch aufsteigender Reihenfolge angezeigt.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Bezeichnungen zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable durch Aufruf von `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der PivotTable-Bereich vorhanden ist.
4. Rufen Sie `regionField.SortBy(SortOrder::Ascending)` für das Zeilenfeld auf.
5. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die dargestellten Zeilen ändern sich von der Quellreihenfolge `West`, `East`, `North` in die unten gezeigte alphabetische Reihenfolge.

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
Wenn das Feld bereits eine wertbasierte Konfiguration der automatischen Sortierung aufweist, ändert der Aufruf `SortBy(SortOrder)` mit einem Argument ausschließlich die Richtung dieser Konfiguration; er führt das Feld nicht zur Sortierung nach Bezeichnungen zurück. Prüfen Sie mit `PivotField.GetSortSetting().GetIsSortByLabels()`, welcher Modus aktiv ist.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sortiert die Elemente eines Pivot-Felds nach den Werten eines Datenfelds und nicht nach ihren Beschriftungen. Wenn `cellName` `nullptr` ist, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` identifizierten Datenfelds sortiert.
Die Gesamtsummen in den Beispieldaten betragen für `West` `60`, für `East` `70` und für `North` `80`. Eine absteigende Sortierung nach den Gesamtsummen bringt `North` daher an die Spitze.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach den Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einziges Datenfeld.
2. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.SortBy(SortOrder::Descending, 0, nullptr)` auf, damit das Datenfeld mit Index `0` die Regionen nach ihren Gesamtsummen sortiert.
4. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die dargestellten Zeilen ändern sich von `West`, `East`, `North` in die unten gezeigte Rangfolge.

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

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten sortiert die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle innerhalb dieser Spalte oder Zeile benennt. Für ein Zeilenfeld ist jede Zelle der Wertespalte geeignet, ob es sich um eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Spaltenkopfzelle handelt, da Aspose.Cells die Zelle ihrer Spalte zuordnet. Dasselbe gilt für eine Wertzeile bei einem Spaltenfeld. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertespalten, etwa eine Zeilenbezeichnungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, löst `ArgumentOutOfRangeException` aus.
Das Beispiel platziert `quarter` nun im Spaltenbereich. Der dargestellte PivotTable-Bereich beginnt an der Zelle `E2`. Daher befinden sich die Quartalsüberschriften in Zeile `3`, die Regionszeilen belegen die Zeilen `4` bis `6`, und die Gesamtsummenzeile ist Zeile `7`. Die Spalte `G` enthält die `Q2`-Werte, wodurch `G7` zur Gesamtsummenzelle der Spalte `Q2` wird.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.SortBy(SortOrder::Descending, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` zu sortieren.
4. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte betragen `60` für `East`, `50` für `North` und `20` für `West`, sodass eine absteigende Sortierung die unten gezeigte Reihenfolge ergibt.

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

Ein Spaltenfeld wird auf dieselbe Weise sortiert, wobei die ausgewählte Zelle eine Zeile kennzeichnet. Die Gesamtsummenspalte ist die Spalte `H`, und die Zeile `West` ist die Zeile `4`, sodass `H4` die Gesamtsummenzelle der Zeile `West` ist. Die Zeile `West` enthält `Q1` mit `40` und `Q2` mit `20`, sodass eine absteigende Sortierung nach dieser Zeile `Q1` vor `Q2` platziert.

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

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.GetSortSetting()` gibt die derzeit auf das Feld angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück. Mit den Membern dieses Objekts lässt sich abfragen, wie das Feld sortiert:
- `GetSortType()` gibt die `SortOrder`-Richtung zurück, etwa `SortOrder::Ascending` oder `SortOrder::Descending`. Bei einem neuen Feld wird `SortOrder::Natural` zurückgegeben. Diese Option behält die Elemente in ihrer Quellreihenfolge.
- `GetIsSortByLabels()` gibt `true` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `GetSortBy()` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Reihenfolge der Elemente bestimmen, oder `-1`, wenn das Feld nach Bezeichnungen sortiert.
- `GetCell()` gibt den Namen der Zelle zurück, die die ausgewählte Wertespalte oder Wertzeile kennzeichnet, oder `nullptr` für Sortierungen nach Bezeichnungen und nach Gesamtsummen.
- `GetLineTypeSortedBy()` gibt `PivotLineType::GrandTotal` zurück, wenn die Elemente nach Gesamtsummen sortiert werden, und `PivotLineType::Regular`, wenn sie nach einer ausgewählten Zeile oder Spalte sortiert werden. Auch eine Sortierung nach Bezeichnungen gibt `PivotLineType::GrandTotal` zurück. `GetIsSortByLabels()` ist daher das Member, mit dem sich die Modi unterscheiden lassen.
- `GetIsSimpleSort()` gibt für ein neues Feld `true` zurück und bleibt `true`, nachdem die Methoden `SortBy` angewendet wurden.
Die Konfiguration wird in der PivotTable gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.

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

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/cpp/discrete-group-pivot-fields/)
- [Top 10 in einer PivotTable anzeigen oder filtern](/cells/de/cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}