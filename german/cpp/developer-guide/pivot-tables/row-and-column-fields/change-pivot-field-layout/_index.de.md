---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie die Layouts verschachtelter Zeilenfelder einer PivotTable mit Aspose.Cells for C++ mithilfe der Gliederungsform, der kompakten Form, der tabellarischen Form und konfigurierbarer PivotTable-Zwischensummen ändern.
keywords: Aspose.Cells, C++, PivotTable, Pivot-Feld, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, Gliederungsform, kompakte Form, tabellarische Form, Zwischensummen
type: docs
weight: 130
url: /de/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, etwa `region` über `quarter`, werden die Elemente des inneren Felds unter den Elementen des äußeren Felds verschachtelt. Die Standardwerte und die auf dieser Seite dargestellten Ergebnisse wurden mit Aspose.Cells for C++ 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung mithilfe von drei les- und schreibbaren `bool`-Einstellungen des äußeren `PivotField`. Diese Einstellungen entsprechen den folgenden Optionen auf der Registerkarte **Layout & Druck** im Dialogfeld **Feldeinstellungen** von Excel:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Elementbeschriftungen in Gliederungsform anzeigen**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Bezeichnungen des nächsten Felds in derselben Spalte anzeigen (kompakte Form)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Zwischensummen am Anfang der Gruppe anzeigen**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - Die Abrufmethode gibt den aktuellen `bool`-Wert zurück.
  - Der Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Der Aufruf von `SetShowInOutlineForm(false)` deaktiviert das Gliederungslayout und erzeugt das tabellarische Layout.
  - Im tabellarischen Layout belegt das erste verschachtelte Element dieselbe Zeile wie die äußere Beschriftung, die äußere Beschriftung wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile wie `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - Die Abrufmethode gibt den aktuellen `bool`-Wert zurück.
  - Der Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Solange `GetShowInCompactForm()` `true` zurückgibt, werden die Beschriftungen des verschachtelten Felds in derselben Spalte wie die Beschriftungen des äußeren Felds angezeigt.
  - Der Aufruf von `SetShowInCompactForm(false)` weist dem verschachtelten Feld eine eigene Spalte zu und erzeugt die nicht kompakte Gliederungsform.
  - Die kompakte Form ist ein Untermodus des Gliederungslayouts. Daher wirkt sich `GetShowInCompactForm()` nur auf die Darstellung aus, solange `GetShowInOutlineForm()` `true` zurückgibt.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - Die Abrufmethode gibt den aktuellen `bool`-Wert zurück.
  - Der Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn `GetShowSubtotalAtTop()` `true` zurückgibt, wird die Zwischensumme eines äußeren Elements in der eigenen Zeile dieses Elements am Anfang seiner Gruppe angezeigt.
  - Der Aufruf von `SetShowSubtotalAtTop(false)` positioniert die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile, die mit dem Elementnamen, gefolgt von `Total`, beschriftet ist, beispielsweise `West Total`.

{{% alert color="primary" %}}
Die drei Einstellungen wirken aufeinander ein. `GetShowInCompactForm()` wirkt sich nur auf die Darstellung aus, solange `GetShowInOutlineForm()` `true` zurückgibt. Das durch `SetShowInOutlineForm(false)` erzeugte tabellarische Layout zeigt die Zwischensummenzeilen unabhängig vom von `GetShowSubtotalAtTop()` zurückgegebenen Wert unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Einstellungen auf das äußere Zeilenfeld an, also auf das übergeordnete Feld, in dem das verschachtelte Feld enthalten ist. Nachdem Sie eine Einstellung geändert haben, rufen Sie `PivotTable.CalculateData()` auf, damit der dargestellte PivotTable-Bereich das neue Layout widerspiegelt. Die Einstellungswerte werden in der PivotTable-Definition gespeichert und bleiben beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells stellt außerdem die folgenden tabellenweiten Methoden ohne Parameter bereit:
- `PivotTable.ShowInCompactForm()` ruft in jedem Zeilenfeld `SetShowInOutlineForm(true)` und `SetShowInCompactForm(true)` auf.
- `PivotTable.ShowInOutlineForm()` ruft in jedem Zeilenfeld `SetShowInOutlineForm(true)` und `SetShowInCompactForm(false)` auf.
- `PivotTable.ShowInTabularForm()` ruft in jedem Zeilenfeld beide Methoden mit dem Wert `false` auf.
`ShowInTabularForm()` ist eine `PivotTable`-Methode. Für ein einzelnes Feld rufen Sie `SetShowInOutlineForm(false)` auf diesem Feld auf.

## **Mögliche Anwendungsfälle**
- **Horizontalen Platzbedarf reduzieren:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird in der Gliederungsform breit, da jedes Feld eine Spalte belegt. Die kompakte Form zeigt die Zeilenbeschriftungen in einer Spalte an und spart horizontalen Platz.
- **Tabellarische Auflistung erstellen:** Einige Leser bevorzugen eine Auflistung, in der jede Gruppe mit der äußeren Beschriftung und dem ersten inneren Element nebeneinander beginnt, mit den übrigen Detailzeilen fortgesetzt wird und mit einer separaten Zwischensummenzeile endet. Das Deaktivieren des Gliederungslayouts erzeugt dieses Ergebnis.
- **Buchhaltungsberichte erstellen:** In einem Buchhaltungsbericht kann es erforderlich sein, dass jede Zwischensumme den Detailzeilen ihrer Gruppe folgt. Der Aufruf von `SetShowSubtotalAtTop(false)` verschiebt jede Zwischensumme an das Ende der Gruppe.

## **Verschachtelte Beschriftungen in einer eigenen Spalte anzeigen**
`PivotField.GetShowInCompactForm()` steuert, ob die Beschriftungen des verschachtelten Felds die Spalte des äußeren Felds gemeinsam nutzen. Eine mit Aspose.Cells erstellte PivotTable beginnt in der kompakten Form.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `CalculateData()` auf.
3. Lesen Sie das kompakte Standardlayout aus den dargestellten Zellen.
4. Rufen Sie `SetShowInCompactForm(false)` für `pivotTable.GetRowFields().Get(0)` auf und rufen Sie anschließend `CalculateData()` erneut auf.
5. Lesen Sie das Gliederungslayout und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbeschriftung befindet sich in Spalte E, also in derselben Spalte wie die Regionsbeschriftungen, während die Werte Spalte F belegen.
- Der dargestellte PivotTable-Bereich umfasst `E2:F12`.
Nach dem Aufruf von `SetShowInCompactForm(false)` werden die verschachtelten Beschriftungen in eine eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Beschriftungen belegen nun Spalte F, während die Werte Spalte G belegen.
- Der dargestellte PivotTable-Bereich wächst auf `E2:G12`.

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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Gliederungslayout deaktivieren**
`PivotField.GetShowInOutlineForm()` steuert, ob das Feld das Gliederungslayout verwendet. Der Aufruf von `SetShowInOutlineForm(false)` deaktiviert dieses Layout und erzeugt eine tabellarische Anordnung:
- Das erste verschachtelte Element belegt dieselbe Zeile wie die äußere Beschriftung.
- Die äußere Beschriftung wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `GetShowInCompactForm()` hat keine Wirkung, solange `GetShowInOutlineForm()` `false` zurückgibt; daher lässt das Beispiel den Standardwert unverändert.
1. Erstellen Sie dieselbe PivotTable aus dem Beispiel von Grund auf.
2. Rufen Sie `SetShowInOutlineForm(false)` für `pivotTable.GetRowFields().Get(0)` auf und rufen Sie `CalculateData()` auf.
3. Lesen Sie das tabellarische Layout aus den dargestellten Zellen.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout umfasst `E2:G12`. Die Überschriften lauten `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe `West` belegt die Zeilen 3–5:
- `E3` ist `West`, `F3` ist `Q1` und `G3` ist `40`.
- `F4` ist `Q2` und `G4` ist `20`. Die Regionsbeschriftung fehlt in Zeile 4.
- `E5` ist `West Total` und `G5` ist `60`.
Die Gruppe `East` belegt die Zeilen 6–8:
- `E6` ist `East`, `F6` ist `Q1` und `G6` ist `10`.
- `F7` ist `Q2` und `G7` ist `60`.
- `E8` ist `East Total` und `G8` ist `70`.
Die Gruppe `North` belegt die Zeilen 9–11:
- `E9` ist `North`, `F9` ist `Q1` und `G9` ist `30`.
- `F10` ist `Q2` und `G10` ist `50`.
- `E11` ist `North Total` und `G11` ist `80`.
`E12` ist `Grand Total` und `G12` ist `210`. In diesem Layout erscheinen unabhängig davon, welchen Wert `GetShowSubtotalAtTop()` zurückgibt, separate Zwischensummenzeilen unterhalb der jeweiligen Gruppen.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.GetShowSubtotalAtTop()` steuert die Position der Zwischensumme eines äußeren Elements. Im kompakten Standardlayout gibt `GetShowSubtotalAtTop()` `true` zurück, und die Zwischensumme einer Region erscheint in der Regionszeile am Anfang der jeweiligen Gruppe. Wird `SetShowSubtotalAtTop(false)` aufgerufen, behält die Regionszeile ihre Beschriftung, enthält jedoch keinen Wert. Darauf folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable von Grund auf und rufen Sie `CalculateData()` auf.
2. Geben Sie `regionField.GetShowSubtotalAtTop()` aus und lesen Sie `F3`, um das Standardlayout mit Zwischensummen oben anzuzeigen.
3. Rufen Sie `regionField.SetShowSubtotalAtTop(false)` auf und rufen Sie anschließend `CalculateData()` erneut auf.
4. Lesen Sie das neue Layout und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie erneut `pivotTable.GetRowFields().Get(0)` ab und rufen Sie `GetShowSubtotalAtTop()` auf, um zu zeigen, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung umfasst der dargestellte PivotTable-Bereich `E2:F12`:
- `E3` ist `West` und `F3` ist `60`.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `East`.
Nach der Änderung umfasst der dargestellte PivotTable-Bereich `E2:F15`:
- `E3` bleibt `West`, `F3` ist jedoch leer.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `West Total` und `F6` ist `60`.
- Die Gruppe `East` belegt die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe `North` belegt die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` ist `Grand Total` und `F15` ist `210`.
Die separaten Zwischensummenzeilen befinden sich am Ende jeder Gruppe. Der dargestellte PivotTable-Bereich wächst um drei Zeilen, da jede der drei regionalen Gruppen eine separate Zwischensummenzeile erhält.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/cpp/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/cpp/manual-sort-pivot-field/)
- [Elemente eines Pivot-Felds erweitern und reduzieren](/cells/de/cpp/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/cpp/group-pivot-fields-in-the-pivot-table/)
- [Pivot-Feld-Elemente diskret gruppieren](/cells/de/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}