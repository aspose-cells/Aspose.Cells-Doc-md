---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Manuelles Sortieren von PivotTable-Feldelementen in Aspose.Cells for Node.js via Java mithilfe relativer Verschiebungen, absoluter Positionen, Elementtausch und Verschiebungen innerhalb des übergeordneten Knotens.
keywords: Aspose.Cells, Node.js via Java, PivotTable, Pivot-Feld, manuelle Sortierung, Pivot-Elemente, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /de/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines Pivot-Felds per Drag & Drop an eine beliebige Position zu verschieben. Die daraus resultierende benutzerdefinierte Reihenfolge kann sowohl von der Reihenfolge der Quelldaten als auch von einer alphabetischen Reihenfolge abweichen.
Aspose.Cells for Node.js via Java 26.11 bietet mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge:
- `PivotItem.move(int offset)` verschiebt ein Element nach oben oder unten um eine relative Anzahl von Positionen.
- `PivotItem.getPosition` und `PivotItem.setPosition(int)` lesen bzw. setzen die nullbasierte Position eines Elements innerhalb seines Feldes.
- `PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen aus.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind.
Feldelemente werden über die `getPivotItems()`-Auflistung des Feldes abgerufen. Beispielsweise gibt `productField.getPivotItems().get("cherry")` das `cherry`-Element des `product`-Feldes zurück.
Eine manuelle Reihenfolge wird berücksichtigt, solange das Feld nicht automatisch sortiert wird. Das Ändern der Elementreihenfolge aktualisiert die Elemente-Auflistung der Pivot-Tabelle. Die dargestellten Zeilen der Pivot-Tabelle zeigen die neue Reihenfolge an, nachdem `pivotTable.calculateData()` aufgerufen wurde.

{{% alert color="primary" %}}
Die folgenden Mitglieder sind veraltet und dürfen in neuem Code nicht verwendet werden:
- `PivotItem.getPositionInSameParentNode` ist veraltet. Verwenden Sie `pivotTable.moveItem(PivotFieldType, String[], boolean, int)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.move(int offset, boolean isSameParent)` ist veraltet. Verwenden Sie die aktuelle ein-Argument-Methode `PivotItem.move(int)` für alle anderen Verschiebungen und `pivotTable.moveItem(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.getIndex` ist veraltet. Verwenden Sie `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` ist veraltet. Verwenden Sie `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftsspezifischen Reihenfolge wie **Hoch, Mittel, Niedrig** angezeigt, die weder alphabetisch noch in der Reihenfolge der Quelldaten liegt.
- Ein Bericht muss einer festen Unternehmensreihenfolge folgen, z. B. Vertriebsgebieten oder Monaten in der Reihenfolge des Geschäftsjahres.
- Nur ein Element ist fehl am Platz, etwa ein neues Element, das oben oder unten einsortiert werden muss; das Verschieben dieses Elements ist effizienter als das Sortieren des gesamten Feldes.
- Zwei Felder sind im Zeilenbereich verschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer der äußeren Gruppen eine andere Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.move(int offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Offset verschiebt das Element nach oben.
- Ein positiver Offset verschiebt das Element nach unten.
- Ein Offset von `0` lässt das Element an seiner aktuellen Position.
- Würde ein Offset das Element über die erste oder letzte Position hinaus verschieben, bleibt das Element an dieser Grenze stehen, anstatt eine Ausnahme zu werfen.
Alle Beispiele verwenden die folgenden Quelldaten. Jeder Abschnitt ist ein eigenständiges vollständiges Programm, das das `aspose.cells`-Paket verwendet, welches mit `require("aspose.cells")` geladen wird und die Aspose.Cells-API-Klassen im Paketworkspace bereitstellt, die Quelldaten neu erstellt, eine eigene Arbeitsmappe und Pivot-Tabelle erzeugt und nicht von einem anderen Beispiel abhängt.
| Zeile | Spalte A | Spalte B | Spalte C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Verwenden Sie die folgenden Schritte, um Elemente relativ zu verschieben:
1. Erstellen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den üblichen Beispieldaten.
2. Erzeugen Sie eine Pivot-Tabelle direkt, indem Sie das Ergebnis von `worksheet.getPivotTables().add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Verwenden Sie `addFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und rufen Sie anschließend `pivotTable.calculateData()` auf.
4. Rufen Sie das `product`-Feld über `pivotTable.getRowFields().get(0)` ab.
5. Verschieben Sie `cherry` an die Spitze mit `productField.getPivotItems().get("cherry").move(-4)`.
6. Verschieben Sie `banana` um zwei Positionen nach unten mit `productField.getPivotItems().get("banana").move(2)`.
7. Rufen Sie erneut `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen und `productField.getPivotItems().get("banana").getPosition()` aus.
9. Speichern Sie die Arbeitsmappe unter `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge ist `cherry apple carrot potato banana`. Die nullbasierte Position von `banana` ist `4`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Absolute Position eines Elements festlegen**
`PivotItem.getPosition` und `PivotItem.setPosition(int)` lesen bzw. schreiben eine nullbasierte Positions-Eigenschaft, die die Position eines Elements unter allen Elementen seines Feldes darstellt. Das Festlegen einer Position verschiebt das Element an diese Position, und die Elemente zwischen der alten und neuen Position verschieben sich um eins.
Ein Wert kleiner als `0` wird als erste Position behandelt. Ein Wert jenseits der letzten gültigen Position wird als letzte Position behandelt.
`PivotField.getItems()` listet die Elementbeschriftungen in ihrer aktuellen Reihenfolge auf. `PivotField.getOriginalItems()` bewahrt die Reihenfolge der Quelldaten, sodass der aktuelle und der ursprüngliche Ablauf verglichen werden können.
Verwenden Sie die folgenden Schritte, um absolute Positionen festzulegen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die üblichen Beispieldaten und erzeugen Sie die Pivot-Tabelle.
2. Verwenden Sie `addFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die Pivot-Tabelle.
3. Rufen Sie das `product`-Feld und dessen `cherry`-Element ab.
4. Lesen und geben Sie die anfängliche Position von `cherry` aus, die `4` ist.
5. Setzen Sie `cherry` mit `cherry.setPosition(0)` auf die erste Position.
6. Setzen Sie `apple` mit `productField.getPivotItems().get("apple").setPosition(4)` auf die letzte Position.
7. Rufen Sie `pivotTable.calculateData()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellreihenfolge aus.
9. Geben Sie die endgültige Position von `cherry` aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge ist `cherry banana carrot potato apple`. Die ursprüngliche Quellreihenfolge bleibt `apple banana carrot potato cherry`, und die endgültige Position von `cherry` ist `0`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **Zwei Elemente tauschen**
`PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente in einem Aufruf aus. Es ist die einzige Überladung von `SwapItem`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indexe der ursprünglichen Quelldaten. Ein Index außerhalb der Auflistung löst eine `java.lang.IndexOutOfBoundsException` aus. Die Angabe desselben Indexes zweimal lässt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um Pivot-Table-Elemente zu tauschen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die üblichen Beispieldaten und erzeugen Sie die Pivot-Tabelle mit `product` im Zeilenbereich und `amount` im Datenbereich.
2. Berechnen Sie die Pivot-Tabelle und erhalten Sie `productField.getPivotItems()` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4`.
4. Tauschen Sie die Positionen `1` und `3`.
5. Rufen Sie `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe unter `outputManualSortBySwap.xlsx`.
Die endgültige dargestellte Reihenfolge ist `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zum übergeordneten Element, das oberhalb angezeigt wird. `PivotItem.move` und `PivotItem.getPosition` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Folglich kann ein relativer Offset von `1` Elemente überspringen, die zu einem anderen Knoten gehören.
Verwenden Sie `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)`, um Elemente innerhalb eines Knotens zu sortieren:
- `region` identifiziert den Feldbereich und ist entweder `AsposeCells.PivotFieldType.ROW` oder `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` ist der Pfad der Elementbeschriftungen vom äußeren Element bis zu dem zu verschiebenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert `cherry` innerhalb des Knotens `fruit`.
- Ein Pfad, der nur eine Beschriftung enthält, adressiert ein Element des äußeren Feldes.
- Ist `absolute` `true`, ist `offset` die Zielposition innerhalb des Knotens: `0` ist die erste Position, ein negativer Wert ist die letzte Position, und ein Wert jenseits des letzten Geschwisterelements bleibt an der letzten Position.
- Ist `absolute` `false`, ist `offset` eine relative Positionsanzahl. Ein negativer Wert verschiebt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Offset oder eine Zielposition jenseits des ersten oder letzten Geschwisterelements bleibt an dieser Grenze.
- Wenn der Pfad kein Element des angegebenen Feldes identifiziert, bleibt die Reihenfolge unverändert.
`pivotTable.moveItem` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilenfeld-Knoten neu zu ordnen:
1. Erstellen Sie die Arbeitsmappe und füllen Sie die üblichen Beispieldaten in `A1:C6`.
2. Erzeugen Sie die Pivot-Tabelle mit `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Verwenden Sie `addFieldToArea`, um `category` und anschließend `product` zum Zeilenbereich hinzuzufügen, und fügen Sie `amount` zum Datenbereich hinzu.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Verschieben Sie `cherry` in die erste Position innerhalb des Knotens `fruit` mit `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Verschieben Sie `potato` um eine Position nach oben innerhalb des Knotens `vegetable` mit `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Verschieben Sie den äußeren Knoten `vegetable` selbst an die Spitze mit `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Rufen Sie `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortInNode.xlsx`.
11. Laden Sie diese Arbeitsmappe erneut mit `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Rufen Sie die neu geladene Pivot-Tabelle ab, rufen Sie `calculateData()` auf, lesen Sie die Beschriftungen erneut und geben Sie sie aus, um zu zeigen, dass die manuelle Reihenfolge das Speichern und erneute Laden überlebt.
Die dargestellte Beschriftungssequenz vor und nach dem Neuladen ist `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Der Aufruf von `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` oder `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` überschreibt die manuelle Reihenfolge. Der Aufruf von `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` schaltet zurück zur manuellen Reihenfolge.
Spaltenfelder verwenden dieselben `pivotTable.moveItem`-Aufrufe wie Zeilenfelder. Zum Beispiel verschiebt `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` `Q2` vor das vorausgehende Element.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/nodejs-java/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-java/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}