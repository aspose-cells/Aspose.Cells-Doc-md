---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie mit Aspose.Cells for C++ Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Schaltflächen zum Erweitern/Reduzieren steuern.
keywords: Aspose.Cells, C++, PivotTable, erweitern, reduzieren, PivotItem, PivotField, ShowDrill, IsDetailHidden, Excel-PivotTable
type: docs
weight: 100
url: /de/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld sind jedem Kategorieelement die zugehörigen Produktelemente untergeordnet.
Aspose.Cells stellt drei separate Steuerungsmöglichkeiten zur Verwaltung dieser Gliederung bereit:
- `PivotItem.GetIsDetailHidden()` und `PivotItem.SetIsDetailHidden(bool)` steuern den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` steuern die Details aller Elemente eines Felds.
- `PivotTable.GetShowDrill()` und `PivotTable.SetShowDrill(bool)` steuern, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Bereich der Zeilenbeschriftungen angezeigt werden.
Der Ausklappzustand der Elemente und die Sichtbarkeit der Schaltflächen sind voneinander unabhängig. Der Aufruf von `SetShowDrill(false)` blendet die Ausklappschaltflächen aus, ohne den Ausklappzustand der Pivot-Elemente zu ändern.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` sind parameterlose Methoden und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable mit zwei oder mehr Feldern im Zeilenbereich, beispielsweise `category` und `product`, zeigt zu jedem äußeren Kategorieelement die zugehörigen inneren Produktelemente darunter an.
- Umfangreiche Gliederungen können schwer zu überblicken sein. Das Reduzieren ausgewählter Elemente erzeugt einen Bericht, in dem die Zusammenfassungen im Vordergrund stehen, und ermöglicht es Benutzern, die relevanten Elemente bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.SetIsDetailHidden(bool)`, die feldweite Steuerung durch `PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` sowie die Steuerung der Sichtbarkeit der Ausklappschaltflächen durch `PivotTable.SetShowDrill(bool)`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.GetIsDetailHidden()` gibt den erweiterten oder reduzierten Zustand eines Elements zurück, und `PivotItem.SetIsDetailHidden(bool)` ändert diesen Zustand. Setzen Sie den Wert auf `true`, um ein Element zu reduzieren und die zugehörigen Zeilen des inneren Zeilenfelds auszublenden. Setzen Sie den Wert auf `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Die Beispielgliederung verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das `fruit`-Element aus der von `PivotField.GetPivotItems()` zurückgegebenen `PivotItemCollection` ab, beispielsweise mit `field.GetPivotItems().Get("fruit")`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie zuerst `category` und anschließend `product` zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` mit `pivotTable.GetRowFields().Get("category")` aus der Sammlung der Zeilenfelder der PivotTable ab.
4. Rufen Sie `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` auf, um ausschließlich das `fruit`-Element zu reduzieren.
5. Rufen Sie `pivotTable.CalculateData()` auf, um die dargestellte Gliederung der PivotTable zu aktualisieren.
6. Lesen Sie `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` erneut aus und überprüfen Sie, ob der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Um dasselbe Element später zu erweitern, rufen Sie `SetIsDetailHidden(false)` und anschließend erneut `pivotTable.CalculateData()` auf.
Die erwartete Gliederung vor dem Reduzieren von `fruit` lautet:
- `fruit` weist eine Zwischensumme von `105` auf und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` weist eine Zwischensumme von `60` auf und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nachdem nur `fruit` reduziert wurde:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`, wobei `carrot` mit `20` und `potato` mit `40` angezeigt werden.
- `Grand Total` bleibt bei `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.HideAllDetails()` reduziert alle Elemente des ausgewählten Felds, während `PivotField.ShowAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie den Vorgang auf das äußere Feld `category` an, damit die `product`-Details unterhalb jeder Kategorie ein- beziehungsweise ausgeblendet werden. Rufen Sie `pivotTable.CalculateData()` nach jedem Vorgang auf, um die dargestellte Gliederung zu aktualisieren.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich sowie `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` mit `pivotTable.GetRowFields().Get("category")` aus der Sammlung der Zeilenfelder ab.
3. Rufen Sie `categoryField.HideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.CalculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` angezeigt werden.
6. Rufen Sie `categoryField.ShowAllDetails()` ohne Argumente auf.
7. Rufen Sie `pivotTable.CalculateData()` erneut auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt ist.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.GetShowDrill()` und `PivotTable.SetShowDrill(bool)` greifen auf eine `bool`-Eigenschaft mit dem Standardwert `true` zu. Diese entspricht der Option **Ausklappschaltflächen anzeigen** in den PivotTable-Optionen von Excel.
Rufen Sie `SetShowDrill(false)` auf, um die Ausklappschaltflächen `+` und `-` neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
`ShowDrill` steuert ausschließlich die Sichtbarkeit der Schaltflächen und ändert nicht, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie die Eigenschaft nicht mit der Eigenschaft `EnableDrilldown`, die über `PivotTable.GetEnableDrilldown()` und `PivotTable.SetEnableDrilldown(bool)` gesteuert wird und den Drilldown durch Doppelklick zu den Quellzeilen steuert, nicht jedoch die Anzeige der Ausklappschaltflächen.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und die Speicherung der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich sowie `amount` im Datenbereich.
2. Bestätigen Sie, dass die neue PivotTable bei `GetShowDrill()` den Wert `true` zurückgibt.
3. Rufen Sie `pivotTable.SetShowDrill(false)` auf, ohne `EnableDrilldown` zu ändern.
4. Rufen Sie `pivotTable.CalculateData()` auf, um die dargestellte Gliederung der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, prüfen Sie die erste PivotTable im ersten Arbeitsblatt und verifizieren Sie, dass `GetShowDrill()` weiterhin `false` zurückgibt.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren vorhandenen Ausklappzustand. Da im Beispiel keine Elemente ausdrücklich reduziert werden, bleibt die standardmäßig erweiterte Gliederung erweitert.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/cpp/discrete-group-pivot-fields/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/cpp/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}