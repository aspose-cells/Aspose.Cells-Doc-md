---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Manuelles Sortieren von PivotTable-Feldelementen in Aspose.Cells for Node.js via C++ mithilfe relativer Verschiebungen, absoluter Positionen, Elementtausch und Bewegungen im übergeordneten Knoten.
keywords: Aspose.Cells, Node.js via C++, PivotTable, PivotField, manuelle Sortierung, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /de/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines PivotTable-Feldes per Drag-&-Drop an beliebige Positionen zu verschieben. Die dadurch entstehende benutzerdefinierte Reihenfolge kann sowohl von der Quell-Daten-Reihenfolge als auch von einer alphabetischen Reihenfolge abweichen.
Aspose.Cells for Node.js via C++ 26.11 stellt mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge bereit:
- `PivotItem.move(int offset)` verschiebt ein Element um eine relative Anzahl von Positionen nach oben oder unten.
- `PivotItem.position` gibt die nullbasierte Position eines Elements innerhalb seines Feldes zurück oder legt sie fest.
- `PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen aus.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich geschachtelt sind.
Feldelemente werden über die `getPivotItems()`-Sammlung des Feldes abgerufen. Beispiel: `productField.getPivotItems().get("cherry")` liefert das `cherry`-Element des `product`-Feldes.
Eine manuelle Reihenfolge wird beibehalten, solange das Feld nicht automatisch sortiert wird. Das Ändern der Elementreihenfolge aktualisiert die Elementsammlung der PivotTable. Die dargestellten PivotTable-Zeilen zeigen die neue Reihenfolge nach Aufruf von `pivotTable.calculateData()` an.

{{% alert color="primary" %}}
Die folgenden Mitglieder sind veraltet und dürfen für neuen Code nicht mehr verwendet werden:
- `PivotItem.positionInSameParentNode` ist veraltet. Verwenden Sie `pivotTable.moveItem(PivotFieldType, string[], bool, int)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.move(int offset, bool isSameParent)` ist veraltet. Verwenden Sie die aktuelle ein-Argument-Methode `PivotItem.move(int)` für alle anderen Verschiebungen und `pivotTable.moveItem(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.index` ist veraltet. Verwenden Sie `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` ist veraltet. Verwenden Sie `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftlichen Reihenfolge wie **Hoch, Mittel, Niedrig** angezeigt, die weder alphabetisch noch in der Quell-Daten-Reihenfolge liegt.
- Ein Bericht muss einer festen Unternehmensreihenfolge folgen, beispielsweise Vertriebsgebieten oder Monaten im Geschäftsjahres-Verlauf.
- Nur ein Element ist fehlplatziert, etwa ein neues Element, das am Anfang oder Ende eingefügt werden soll; das Verschieben dieses einen Elements ist effizienter als das komplette Feld zu sortieren.
- Zwei Felder sind im Zeilenbereich geschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer der äußeren Gruppen eine andere Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.move(int offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Versatz bewegt das Element nach oben.
- Ein positiver Versatz bewegt das Element nach unten.
- Ein Versatz von `0` lässt das Element an seiner aktuellen Position.
- Wenn ein Versatz das Element über die erste oder letzte Position hinaus bewegen würde, stoppt das Element an dieser Grenze, ohne dass eine Ausnahme ausgelöst wird.
Alle Beispiele verwenden die folgenden Quelldaten. Jedes Beispiel ist ein eigenständiges, vollständiges Programm, das die Quelldaten neu erzeugt, eine eigene Arbeitsmappe und PivotTable erstellt und nicht von einem anderen Beispiel abhängt.
| Zeile | Spalte A | Spalte B | Spalte C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Führen Sie die folgenden Schritte aus, um Elemente um einen relativen Versatz zu verschieben:
1. Erstellen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den gemeinsamen Beispieldaten.
2. Erzeugen Sie eine PivotTable direkt, indem Sie das Ergebnis von `worksheet.getPivotTables().add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Verwenden Sie `addFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und rufen Sie anschließend `pivotTable.calculateData()` auf.
4. Holen Sie das `product`-Feld über `pivotTable.getRowFields().get(0)`.
5. Verschieben Sie `cherry` an die Spitze mit `productField.getPivotItems().get("cherry").move(-4)`.
6. Verschieben Sie `banana` um zwei Positionen nach unten mit `productField.getPivotItems().get("banana").move(2)`.
7. Rufen Sie erneut `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen und `productField.getPivotItems().get("banana").position` aus.
9. Speichern Sie die Arbeitsmappe unter `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge lautet `cherry apple carrot potato banana`. Die nullbasierte Position von `banana` ist `4`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Absolute Position eines Elements festlegen**
`PivotItem.position` ist eine nullbasierte, les-/schreibbare Ganzzahl-Eigenschaft, die die Position eines Elements unter allen Elementen seines Feldes repräsentiert. Das Zuweisen einer Position verschiebt das Element an diese Position, während die Elemente zwischen alter und neuer Position um eins verschoben werden.
Ein Wert kleiner als `0` wird als erste Position interpretiert. Ein Wert, der die letzte gültige Position überschreitet, wird als letzte Position behandelt.
`PivotField.getItems()` listet die Elementbeschriftungen in ihrer aktuellen Reihenfolge auf. `PivotField.getOriginalItems()` bewahrt die Quell-Daten-Reihenfolge und ermöglicht den Vergleich von aktueller und ursprünglicher Sequenz.
Verwenden Sie die folgenden Schritte, um absolute Elementpositionen zu setzen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten und erzeugen Sie die PivotTable.
2. Verwenden Sie `addFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die PivotTable.
3. Holen Sie das `product`-Feld und sein `cherry`-Element.
4. Lesen und geben Sie die Anfangsposition von `cherry` aus, die `4` ist.
5. Weisen Sie `cherry.setPosition(0)` zu.
6. Setzen Sie `productField.getPivotItems().get("apple").position = 4`.
7. Rufen Sie `pivotTable.calculateData()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellreihenfolge aus.
9. Geben Sie die Endposition von `cherry` aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge ist `cherry banana carrot potato apple`. Die ursprüngliche Quellreihenfolge bleibt `apple banana carrot potato cherry`, und die Endposition von `cherry` ist `0`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Zwei Elemente tauschen**
`PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente in einem Aufruf aus. Es ist die einzige Überladung von `swapItem`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indizes der ursprünglichen Quelldaten. Ein Index außerhalb der Sammlung führt zu einem einfachen `Error`. Wird derselbe Index zweimal angegeben, bleibt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um PivotTable-Elemente zu tauschen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten und erzeugen Sie die PivotTable mit `product` im Zeilenbereich und `amount` im Datenbereich.
2. Berechnen Sie die PivotTable und erhalten Sie `productField.getPivotItems()` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4` mit `productField.getPivotItems().swapItem(0, 4)`.
4. Tauschen Sie die Positionen `1` und `3` mit `productField.getPivotItems().swapItem(1, 3)`.
5. Rufen Sie `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe unter `outputManualSortBySwap.xlsx`.
Die endgültige dargestellte Reihenfolge lautet `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zu dem übergeordneten Element, das darüber angezeigt wird. `PivotItem.move` und `PivotItem.position` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Deshalb kann ein relativer Versatz von `1` Elemente überspringen, die zu einem anderen Knoten gehören.
Verwenden Sie `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)`, um Elemente innerhalb eines übergeordneten Knotens zu ordnen:
- `region` identifiziert den Feldbereich und ist entweder `AsposeCells.PivotFieldType.Row` oder `AsposeCells.PivotFieldType.Column`.
- `nodes` ist der Pfad von Elementbeschriftungen vom äußeren Element bis zu dem zu bewegenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert `cherry` innerhalb des `fruit`-Knotens.
- Ein Pfad mit einer einzigen Beschriftung adressiert ein Element des äußeren Feldes.
- Ist `absolute` `true`, gibt `offset` die Zielposition innerhalb des Knotens an: `0` ist die erste Position, ein negativer Wert die letzte Position, ein Wert jenseits des letzten Geschwisterelements stoppt an der letzten Position.
- Ist `absolute` `false`, gibt `offset` eine relative Positionszahl an. Ein negativer Wert bewegt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Versatz oder Zielposition jenseits des ersten oder letzten Geschwisterelements stoppt an dieser Grenze.
- Wenn der Pfad kein Element des angegebenen Feldes identifiziert, bleibt die Reihenfolge unverändert.
`pivotTable.moveItem` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilenfeld-Knoten neu zu ordnen:
1. Erstellen Sie die Arbeitsmappe und füllen Sie die gemeinsamen Beispieldaten in `A1:C6`.
2. Erzeugen Sie die PivotTable mit `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Verwenden Sie `addFieldToArea`, um zunächst `category` und dann `product` zum Zeilenbereich hinzuzufügen sowie `amount` zum Datenbereich.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Verschieben Sie `cherry` in die erste Position innerhalb des `fruit`-Knotens mit `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Verschieben Sie `potato` um eine Position nach oben innerhalb des `vegetable`-Knotens mit `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Verschieben Sie den äußeren `vegetable`-Knoten selbst an die Spitze mit `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Rufen Sie `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortInNode.xlsx`.
11. Laden Sie diese Arbeitsmappe erneut mit `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Holen Sie die neu geladene PivotTable, rufen `calculateData()` auf, lesen die Beschriftungen erneut und geben sie aus, um zu demonstrieren, dass die manuelle Reihenfolge das Speichern und erneute Laden übersteht.
Die dargestellte Beschriftungssequenz vor und nach dem Neuladen lautet `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Der Aufruf von `PivotField.sortBy(SortOrder.Ascending)` oder `PivotField.sortBy(SortOrder.Descending)` überschreibt die manuelle Reihenfolge. Der Aufruf von `PivotField.sortBy(SortOrder.Natural)` stellt die manuelle Reihenfolge wieder her.
Spaltenfelder verwenden dieselben `pivotTable.moveItem`-Aufrufe wie Zeilenfelder. Zum Beispiel verschiebt `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` das Element `Q2` vor das vorherige Element.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/nodejs-cpp/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-cpp/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}