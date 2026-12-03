---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Sortieren Sie PivotTable-Feldelemente manuell in Aspose.Cells for C++ mithilfe relativer Verschiebungen, absoluter Positionen, Elementtauschs und Verschiebungen innerhalb des übergeordneten Knotens.
keywords: Aspose.Cells, C++, PivotTable, Pivot-Feld, manuelles Sortieren, Pivot-Elemente, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /de/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines PivotTable-Feldes per Drag-and-Drop an jede gewünschte Position zu verschieben. Die daraus resultierende benutzerdefinierte Reihenfolge kann sowohl von der Reihenfolge der Quelldaten als auch von einer alphabetischen Reihenfolge abweichen.
Aspose.Cells for C++ 26.11 bietet mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge:
- `PivotItem.Move(int32_t offset)` verschiebt ein Element relativ um eine bestimmte Anzahl von Positionen nach oben oder unten.
- `PivotItem.GetPosition()` und `PivotItem.SetPosition(int32_t)` lesen bzw. schreiben die nullbasierte Position eines Elements innerhalb seines Feldes.
- `PivotItemCollection.SwapItem(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen aus.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind.
Feldelemente werden über die `PivotItems`-Sammlung des Feldes abgerufen. Beispiel: `productField.GetPivotItems().Get(u"cherry")` liefert das Element **cherry** des Feldes **product**.
Eine manuelle Reihenfolge wird beibehalten, solange das Feld nicht automatisch sortiert wird. Das Ändern der Elementreihenfolge aktualisiert die Elementsammlung der PivotTable. Nach dem Aufruf von `PivotTable.CalculateData()` werden die dargestellten PivotTable-Zeilen in der neuen Reihenfolge angezeigt.

{{% alert color="primary" %}}
Die folgenden Member sind veraltet und dürfen in neuem Code nicht verwendet werden:
- `PivotItem.GetPositionInSameParentNode()` ist veraltet. Verwenden Sie `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.Move(int32_t offset, bool isSameParent)` ist veraltet. Verwenden Sie die aktuelle ein-Argument-Version `PivotItem.Move(int32_t)` für alle anderen Verschiebungen und `PivotTable.MoveItem(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.GetIndex()` ist veraltet. Verwenden Sie `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` ist veraltet. Verwenden Sie `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftlichen Reihenfolge wie **Hoch, Mittel, Niedrig** gelesen, die weder alphabetisch noch in der Reihenfolge der Quelldaten steht.
- Ein Bericht muss einer festen Unternehmensreihenfolge folgen, etwa Vertriebsgebieten oder Monaten in Jahresabschlussreihenfolge.
- Nur ein Element ist fehlplatziert, z. B. ein neues Element, das am Anfang oder am Ende stehen soll; das Verschieben dieses Elements ist effizienter als das Sortieren des gesamten Feldes.
- Zwei Felder sind im Zeilenbereich verschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer der äußeren Gruppen eine andere Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.Move(int32_t offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Versatz verschiebt das Element nach oben.
- Ein positiver Versatz verschiebt das Element nach unten.
- Ein Versatz von `0` lässt das Element an seiner aktuellen Position.
- Wenn ein Versatz das Element über die erste oder letzte Position hinaus bewegen würde, stoppt das Element an dieser Grenze, anstatt eine Ausnahme zu werfen.
Alle Beispiele verwenden die folgenden Quelldaten. Jedes Beispiel ist ein eigenständiges vollständiges Programm, das `Aspose.Cells.h` einbindet, den Namensraum `Aspose::Cells` verwendet, die Quelldaten reproduziert, seine eigene Arbeitsmappe und PivotTable erzeugt und nicht von einem anderen Beispiel abhängt.
| Zeile | Spalte A | Spalte B | Spalte C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Verwenden Sie die folgenden Schritte, um Elemente um einen relativen Versatz zu verschieben:
1. Erstellen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den Beispieldaten.
2. Erzeugen Sie eine PivotTable direkt, indem Sie das Ergebnis von `worksheet.PivotTables.Add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Verwenden Sie `AddFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und rufen Sie anschließend `PivotTable.CalculateData()` auf.
4. Holen Sie das `product`-Feld über `pivotTable.GetRowFields().Get(0)`.
5. Verschieben Sie `cherry` nach oben mit `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Verschieben Sie `banana` um zwei Positionen nach unten mit `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Rufen Sie erneut `PivotTable.CalculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen sowie `productField.GetPivotItems().Get(u"banana").GetPosition()` aus.
9. Speichern Sie die Arbeitsmappe unter `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge lautet `cherry apple carrot potato banana`. Die nullbasierte Position von `banana` ist `4`.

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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Absolute Position eines Elements festlegen**
`PivotItem.GetPosition()` und `PivotItem.SetPosition(int32_t)` lesen bzw. schreiben die nullbasierte Position eines Elements unter allen Elementen seines Feldes. Das Setzen einer Position verschiebt das Element an diese Position, und die Elemente zwischen alter und neuer Position rücken um eins nach.
Ein Wert unter `0` wird als erste Position behandelt. Ein Wert jenseits der letzten gültigen Position wird als letzte Position behandelt.
`PivotField.Items` listet die Elementbeschriftungen in ihrer aktuellen Reihenfolge auf. `PivotField.OriginalItems` bewahrt die Reihenfolge der Quelldaten, sodass aktuelle und ursprüngliche Sequenzen verglichen werden können.
Verwenden Sie die folgenden Schritte, um absolute Elementpositionen zu setzen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten und erzeugen Sie die PivotTable.
2. Verwenden Sie `AddFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die PivotTable.
3. Holen Sie das `product`-Feld und dessen Element `cherry`.
4. Lesen und geben Sie die anfängliche Position von `cherry` aus, die `4` beträgt.
5. Verschieben Sie `cherry` an die erste Position mit `cherry.SetPosition(0)`.
6. Verschieben Sie `apple` an die letzte Position mit `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Rufen Sie `PivotTable.CalculateData()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellreihenfolge aus.
9. Geben Sie die endgültige Position von `cherry` aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge ist `cherry banana carrot potato apple`. Die ursprüngliche Quellreihenfolge bleibt `apple banana carrot potato cherry`, und die endgültige Position von `cherry` ist `0`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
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
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Zwei Elemente tauschen**
`PivotItemCollection.SwapItem(int index1, int index2)` tauscht in einem Aufruf zwei Elemente aus. Es ist die einzige Überladung von `SwapItem`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indizes in den ursprünglichen Quelldaten. Ein Index außerhalb der Sammlung führt zu einer Aspose-Ausnahme, die nicht von `std::exception` abgeleitet ist. Wird derselbe Index zweimal angegeben, bleibt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um PivotTable-Elemente zu tauschen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten und erzeugen Sie die PivotTable mit `product` im Zeilenbereich und `amount` im Datenbereich.
2. Berechnen Sie die PivotTable und erhalten Sie `productField.GetPivotItems()` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4`.
4. Tauschen Sie die Positionen `1` und `3`.
5. Rufen Sie `PivotTable.CalculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe unter `outputManualSortBySwap.xlsx`.
Die endgültige dargestellte Reihenfolge lautet `cherry potato carrot banana apple`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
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
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zum übergeordneten Element, das über ihm angezeigt wird. `PivotItem.Move(int32_t)` und `PivotItem.GetPosition()` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Dadurch kann ein relativer Versatz von `1` Elemente überspringen, die zu einem anderen Knoten gehören.
Verwenden Sie `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`, um Elemente innerhalb eines übergeordneten Knotens zu ordnen:
- `region` identifiziert den Feldbereich und ist entweder `PivotFieldType::Row` oder `PivotFieldType::Column`.
- `nodes` ist der Pfad von Elementbeschriftungen vom äußeren Element bis zum zu verschiebenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert `cherry` innerhalb des Knotens `fruit`.
- Ein Pfad mit einer Beschriftung adressiert ein Element des äußeren Feldes.
- Ist `absolute` `true`, gibt `offset` die Zielposition innerhalb des Knotens an: `0` ist die erste Position, ein negativer Wert die letzte Position, und ein Wert jenseits des letzten Geschwisterelements stoppt an letzter Position.
- Ist `absolute` `false`, gibt `offset` eine relative Anzahl von Positionen an. Ein negativer Wert verschiebt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Versatz oder eine Zielposition jenseits des ersten bzw. letzten Geschwisterelements stoppt an dieser Grenze.
- Wenn der Pfad kein Element des angegebenen Feldes identifiziert, bleibt die Reihenfolge unverändert.
`PivotTable.MoveItem` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilen-Feld-Knoten neu zu ordnen:
1. Erstellen Sie die Arbeitsmappe und füllen Sie die gemeinsamen Beispieldaten in `A1:C6`.
2. Erzeugen Sie die PivotTable mit `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Verwenden Sie `AddFieldToArea`, um zuerst `category` und dann `product` zum Zeilenbereich hinzuzufügen und `amount` zum Datenbereich.
4. Rufen Sie `PivotTable.CalculateData()` auf.
5. Verschieben Sie `cherry` an die erste Position innerhalb des Knotens `fruit` mit `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Verschieben Sie `potato` um eine Position nach oben innerhalb des Knotens `vegetable` mit `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Verschieben Sie den äußeren Knoten `vegetable` selbst an die Spitze mit `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Rufen Sie `PivotTable.CalculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortInNode.xlsx`.
11. Laden Sie diese Arbeitsmappe erneut mit `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Holen Sie die geladene PivotTable, rufen Sie `CalculateData()` auf, lesen Sie die Beschriftungen erneut und geben Sie sie aus, um zu demonstrieren, dass die manuelle Reihenfolge das Speichern und erneute Laden übersteht.
Die dargestellte Beschriftungssequenz vor und nach dem Neuladen lautet `vegetable potato carrot fruit cherry apple banana`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Der Aufruf von `PivotField.SortBy(SortOrder::Ascending)` oder `PivotField.SortBy(SortOrder::Descending)` überschreibt die manuelle Reihenfolge. Der Aufruf von `PivotField.SortBy(SortOrder::Natural)` stellt die manuelle Reihenfolge wieder her.
Spaltenfelder verwenden dieselben `PivotTable.MoveItem`-Aufrufe wie Zeilenfelder. Beispiel: `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` verschiebt `Q2` vor das vorherige Element.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/cpp/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/cpp/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}