---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Manuelle Sortierung von PivotTable-Feldelementen in Aspose.Cells for Python via Java mithilfe relativer Verschiebungen, absoluter Positionen, Elementaustausch und Bewegungen innerhalb des übergeordneten Knotens.
keywords: Aspose.Cells, Python via Java, Pivot-Tabelle, Pivot-Feld, manuelle Sortierung, Pivot-Elemente, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /de/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines PivotTable-Feldes per Drag-&-Drop an jede Position zu verschieben. Die daraus resultierende benutzerdefinierte Reihenfolge kann sowohl von der Reihenfolge der Quelldaten als auch von einer alphabetischen Reihenfolge abweichen.
Aspose.Cells for Python via Java 26.11 bietet mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge:
- `PivotItem.move(int offset)` verschiebt ein Element nach oben oder unten um eine relative Anzahl von Positionen.
- `PivotItem.getPosition()` gibt die nullbasierte Position eines Elements innerhalb seines Feldes zurück; `PivotItem.setPosition(int)` legt die Position fest.
- `PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen aus.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind.
Feldelemente werden über die `getPivotItems()`-Sammlung des Feldes abgerufen. Zum Beispiel gibt `product_field.getPivotItems().get("cherry")` das Element **cherry** des Feldes **product** zurück.
Eine manuelle Reihenfolge wird beibehalten, solange das Feld nicht automatisch sortiert wird. Das Ändern der Elementreihenfolge aktualisiert die Elementsammlung der PivotTable. Die dargestellten PivotTable-Zeilen zeigen die neue Reihenfolge an, nachdem `pivot_table.calculateData()` aufgerufen wurde.

{{% alert color="primary" %}}
Die folgenden Member sind veraltet und dürfen nicht für neuen Code verwendet werden:
- `PivotItem.getPositionInSameParentNode()` ist veraltet. Verwenden Sie `pivot_table.moveItem(PivotFieldType, list, boolean, int)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.move(int offset, boolean isSameParent)` ist veraltet. Nutzen Sie das aktuelle einargumentige `PivotItem.move(int)` für alle anderen Verschiebungen und `pivot_table.moveItem(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.getIndex()` ist veraltet. Verwenden Sie `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` ist veraltet. Verwenden Sie `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftsbezogenen Reihenfolge wie **Hoch, Mittel, Niedrig** angezeigt, die weder alphabetisch noch in der Reihenfolge der Quelldaten liegt.
- Ein Bericht muss einer festen Unternehmensreihenfolge folgen, etwa Vertriebsgebieten oder Monaten in der Geschäftsjahresreihenfolge.
- Nur ein Element ist fehlplatziert, z. B. ein neues Element, das oben oder am Ende stehen soll, und das Verschieben dieses Elements ist effizienter als das Sortieren des gesamten Feldes.
- Zwei Felder sind im Zeilenbereich verschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer der äußeren Gruppen eine andere Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.move(int offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Versatz verschiebt das Element nach oben.
- Ein positiver Versatz verschiebt das Element nach unten.
- Ein Versatz von `0` lässt das Element an seiner aktuellen Position.
- Wenn ein Versatz das Element über die erste oder letzte Position hinaus bewegen würde, stoppt das Element an dieser Grenze, anstatt eine Ausnahme auszulösen.
Alle Beispiele verwenden die folgenden Quelldaten. Jedes Beispiel ist ein eigenständiges komplettes Programm, das `jpype` und `asposecells` importiert, die API-Klassen aus `asposecells.api` lädt, die Quelldaten neu erzeugt, seine eigene Arbeitsmappe und PivotTable erstellt und nicht von einem anderen Beispiel abhängt.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Verwenden Sie die folgenden Schritte, um Elemente um einen relativen Versatz zu verschieben:
1. Erstellen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den üblichen Beispieldaten.
2. Erzeugen Sie eine PivotTable direkt, indem Sie das Ergebnis von `worksheet.getPivotTables().add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Verwenden Sie `addFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und rufen Sie anschließend `pivot_table.calculateData()` auf.
4. Holen Sie das `product`-Feld über `pivot_table.getRowFields().get(0)`.
5. Verschieben Sie **cherry** nach oben mit `product_field.getPivotItems().get("cherry").move(-4)`.
6. Verschieben Sie **banana** um zwei Positionen nach unten mit `product_field.getPivotItems().get("banana").move(2)`.
7. Rufen Sie erneut `pivot_table.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen und `product_field.getPivotItems().get("banana").getPosition()` aus.
9. Speichern Sie die Arbeitsmappe als `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge ist `cherry apple carrot potato banana`. Die nullbasierte Position von **banana** ist `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Absolute Position eines Elements festlegen**
`PivotItem.getPosition()` liest und `PivotItem.setPosition(int)` schreibt die nullbasierte Position eines Elements unter allen Elementen seines Feldes. Das Festlegen einer Position verschiebt das Element an diese Position, wobei die Elemente zwischen der alten und neuen Position um eins verschoben werden.
Ein Wert kleiner als `0` wird als erste Position interpretiert. Ein Wert jenseits der letzten gültigen Position wird als letzte Position behandelt.
`PivotField.getItems()` listet die Elementbeschriftungen in ihrer aktuellen Reihenfolge auf. `PivotField.getOriginalItems()` bewahrt die Reihenfolge der Quelldaten, sodass die aktuelle und die ursprüngliche Sequenz verglichen werden können.
Verwenden Sie die folgenden Schritte, um absolute Elementpositionen festzulegen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die üblichen Beispieldaten und erzeugen Sie die PivotTable.
2. Verwenden Sie `addFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die PivotTable.
3. Holen Sie das `product`-Feld und sein **cherry**-Element.
4. **Lesen** Sie und geben Sie die anfängliche Position von **cherry** aus, die `4` ist.
5. Setzen Sie `cherry` mit `cherry.setPosition(0)` auf die erste Position.
6. Setzen Sie `apple` auf die letzte Position mit `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Rufen Sie `pivot_table.calculateData()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellenreihenfolge aus.
9. Geben Sie die endgültige Position von **cherry** aus.
10. Speichern Sie die Arbeitsmappe als `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge ist `cherry banana carrot potato apple`. Die ursprüngliche Quellenreihenfolge bleibt `apple banana carrot potato cherry` und die endgültige Position von **cherry** ist `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **Zwei Elemente tauschen**
`PivotItemCollection.swapItem(int index1, int index2)` tauscht in einem Aufruf zwei Elemente aus. Es ist die einzige Überladung von `swapItem`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indizes in den ursprünglichen Quelldaten. Ein Index außerhalb der Sammlung löst eine `java.lang.IndexOutOfBoundsException` aus. Wird derselbe Index zweimal angegeben, bleibt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um PivotTable-Elemente zu tauschen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die üblichen Beispieldaten und erzeugen Sie die PivotTable mit `product` im Zeilenbereich und `amount` im Datenbereich.
2. Berechnen Sie die PivotTable und holen Sie `product_field.getPivotItems()` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4` mit `product_field.getPivotItems().swapItem(0, 4)`.
4. Tauschen Sie die Positionen `1` und `3` mit `product_field.getPivotItems().swapItem(1, 3)`.
5. Rufen Sie `pivot_table.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe als `outputManualSortBySwap.xlsx`.
Die endgültige dargestellte Reihenfolge ist `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zum übergeordneten Element, das darüber angezeigt wird. `PivotItem.move` und `PivotItem.setPosition` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Folglich kann ein relativer Versatz von `1` Elemente eines anderen Knotens überspringen.
Verwenden Sie `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)`, um Elemente innerhalb eines übergeordneten Knotens zu ordnen:
- `region` identifiziert den Feldbereich und ist entweder `PivotFieldType.ROW` oder `PivotFieldType.COLUMN`.
- `nodes` ist der Pfad von Elementbeschriftungen vom äußeren Element bis zu dem zu verschiebenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert **cherry** innerhalb des **fruit**-Knotens.
- Ein Pfad, der nur eine Beschriftung enthält, adressiert ein Element des äußeren Feldes.
- Wenn `absolute` auf `true` gesetzt ist, ist `offset` die Zielposition innerhalb des Knotens: `0` ist die erste Position, ein negativer Wert ist die letzte Position, und ein Wert jenseits des letzten Geschwisterelements stoppt an der letzten Position.
- Wenn `absolute` auf `false` gesetzt ist, ist `offset` eine relative Positionszahl. Ein negativer Wert verschiebt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Versatz oder eine Zielposition jenseits des ersten bzw. letzten Geschwisterelements stoppt an dieser Grenze.
- Falls der Pfad kein Element des angegebenen Feldes identifiziert, bleibt die Reihenfolge unverändert.
`pivot_table.moveItem` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilenfeld-Knoten neu zu ordnen:
1. Erstellen Sie die Arbeitsmappe und füllen Sie die üblichen Beispieldaten in `A1:C6`.
2. Erzeugen Sie die PivotTable mit `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Verwenden Sie `addFieldToArea`, um `category` und anschließend `product` zum Zeilenbereich hinzuzufügen, und fügen Sie `amount` zum Datenbereich hinzu.
4. Rufen Sie `pivot_table.calculateData()` auf.
5. Verschieben Sie **cherry** in die erste Position innerhalb des **fruit**-Knotens mit `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Verschieben Sie **potato** um eine Position nach oben innerhalb des **vegetable**-Knotens mit `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Verschieben Sie den äußeren **vegetable**-Knoten selbst nach oben mit `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Rufen Sie `pivot_table.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe als `outputManualSortInNode.xlsx`.
11. Laden Sie diese Arbeitsmappe erneut mit `Workbook("outputManualSortInNode.xlsx")`.
12. Holen Sie die neu geladene PivotTable, rufen Sie `calculateData()` auf, lesen Sie die Beschriftungen erneut und geben Sie sie aus, um zu zeigen, dass die manuelle Reihenfolge das Speichern und erneute Laden übersteht.
Die dargestellte Beschriftungssequenz vor und nach dem Laden ist `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Der Aufruf von `PivotField.sortBy(SortOrder.ASCENDING)` oder `PivotField.sortBy(SortOrder.DESCENDING)` überschreibt die manuelle Reihenfolge. Der Aufruf von `PivotField.sortBy(SortOrder.NATURAL)` stellt die manuelle Reihenfolge wieder her.
Spaltenfelder verwenden dieselben `pivot_table.moveItem`-Aufrufe wie Zeilenfelder. Zum Beispiel verschiebt `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` **Q2** vor das vorausgehende Element.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/python-java/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-java/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}