---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Manuelles Sortieren von PivotTable-Feldelementen in Aspose.Cells for Python via .NET mittels relativer Verschiebungen, absoluter Positionen, Elementtausch und Verschiebungen innerhalb des übergeordneten Knotens.
keywords: Aspose.Cells, Python via .NET, Pivot-Tabelle, Pivot-Feld, manuelle Sortierung, Pivot-Elemente, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /de/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines PivotTable-Feldes per Drag-&-Drop an beliebige Positionen zu verschieben. Die daraus resultierende benutzerdefinierte Reihenfolge kann sowohl von der Reihenfolge der Quelldaten als auch von einer alphabetischen Reihenfolge abweichen.
Aspose.Cells for Python via .NET 26.11 bietet mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge:
- `PivotItem.move(int offset)` verschiebt ein Element relativ um eine bestimmte Anzahl von Positionen nach oben oder unten.
- `PivotItem.position` gibt die nullbasierte Position eines Elements innerhalb seines Feldes zurück oder legt sie fest.
- `PivotItemCollection.swap_item(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen aus.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind.
Auf die Elemente eines Feldes wird über die `pivot_items`-Sammlung des Feldes zugegriffen. Beispielsweise liefert `product_field.pivot_items.get("cherry")` das **cherry**-Element des **product**-Feldes.
Eine manuelle Reihenfolge wird beibehalten, solange das Feld nicht automatisch sortiert wird. Durch Ändern der Elementreihenfolge wird die Elementsammlung der PivotTable aktualisiert. Die dargestellten PivotTable-Zeilen zeigen die neue Reihenfolge, nachdem `pivot_table.calculate_data()` aufgerufen wurde.

{{% alert color="primary" %}}
Die folgenden Mitglieder sind veraltet und dürfen nicht für neuen Code verwendet werden:
- `PivotItem.position_in_same_parent_node` ist veraltet. Verwenden Sie `PivotTable.move_item(PivotFieldType, list, bool, int)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.move(int offset, bool is_same_parent)` ist veraltet. Verwenden Sie die aktuelle ein-Argument-Methode `PivotItem.move(int)` für alle übrigen Verschiebungen und `PivotTable.move_item(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.index` ist veraltet. Verwenden Sie `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` ist veraltet. Verwenden Sie `PivotItemCollection.swap_item`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftsspezifischen Reihenfolge wie **Hoch, Mittel, Niedrig** gelesen, die weder alphabetisch noch in der Reihenfolge der Quelldaten liegt.
- Ein Bericht muss einer festen Unternehmenssequenz folgen, beispielsweise Vertriebsgebieten oder Monaten in der Geschäftsjahresreihenfolge.
- Nur ein Element ist fehl platziert, etwa ein neues Element, das oben oder am Ende stehen soll; das Verschieben dieses einzelnen Elements ist effizienter als das Sortieren des gesamten Feldes.
- Zwei Felder sind im Zeilenbereich verschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer äußeren Gruppe eine andere Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.move(int offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Versatz verschiebt das Element nach oben.
- Ein positiver Versatz verschiebt das Element nach unten.
- Ein Versatz von `0` lässt das Element an seiner aktuellen Position.
- Führt ein Versatz dazu, dass das Element über die erste oder letzte Position hinaus bewegt würde, bleibt das Element an dieser Grenze stehen, anstatt eine Ausnahme zu werfen.
Alle Beispiele verwenden die folgenden Quelldaten. Jedes Beispiel ist ein eigenständiges vollständiges Programm, das `aspose.cells` und `aspose.cells.pivot` importiert, die Quelldaten neu erstellt, eine eigene Arbeitsmappe und PivotTable erzeugt und nicht von einem anderen Beispiel abhängt.
| Zeile | Spalte A | Spalte B | Spalte C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Verwenden Sie die folgenden Schritte, um Elemente um einen relativen Versatz zu verschieben:
1. Erstellen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den gemeinsamen Beispieldaten.
2. Erzeugen Sie eine PivotTable direkt, indem Sie das Ergebnis von `worksheet.pivot_tables.add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Nutzen Sie `add_field_to_area`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und rufen Sie anschließend `pivot_table.calculate_data()` auf.
4. Greifen Sie über `pivot_table.row_fields[0]` auf das **`product`-Feld** zu.
5. Verschieben Sie **cherry** mit `product_field.pivot_items.get("cherry").move(-4)` an die Spitze.
6. Verschieben Sie **banana** um zwei Positionen nach unten mit `product_field.pivot_items.get("banana").move(2)`.
7. Rufen Sie erneut `pivot_table.calculate_data()` auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen sowie `product_field.pivot_items.get("banana").position` aus.
9. Speichern Sie die Arbeitsmappe unter `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge lautet `cherry apple carrot potato banana`. Die nullbasierte Position von **banana** ist `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Absolute Position eines Elements festlegen**
`PivotItem.position` ist eine nullbasierte Ganzzahl-Eigenschaft zum Lesen/Schreiben, die die Position eines Elements unter allen Elementen seines Feldes repräsentiert. Das Zuweisen einer Position verschiebt das Element an diese Position, wobei die Elemente zwischen alter und neuer Position jeweils um eins verschoben werden.
Ein Wert kleiner als `0` wird als erste Position interpretiert. Ein Wert, der hinter die letzte gültige Position hinausgeht, wird als letzte Position behandelt.
`PivotField.items` listet Elementbeschriftungen in ihrer aktuellen Reihenfolge auf. `PivotField.original_items` bewahrt die Reihenfolge der Quelldaten, sodass aktuelle und ursprüngliche Sequenzen verglichen werden können.
Verwenden Sie die folgenden Schritte, um absolute Positionen festzulegen:
1. Erzeugen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten und erstellen Sie die PivotTable.
2. Nutzen Sie `add_field_to_area`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die PivotTable.
3. Holen Sie das `product`-Feld und dessen **cherry**-Element.
4. Lesen und geben Sie die anfängliche Position von **cherry** aus, die `4` beträgt.
5. Setzen Sie `cherry.position = 0`.
6. Setzen Sie `product_field.pivot_items.get("apple").position = 4`.
7. Rufen Sie `pivot_table.calculate_data()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellreihenfolge aus.
9. Geben Sie die endgültige Position von **cherry** aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge lautet `cherry banana carrot potato apple`. Die ursprüngliche Quellreihenfolge bleibt `apple banana carrot potato cherry`, und die endgültige Position von **cherry** ist `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **Zwei Elemente tauschen**
`PivotItemCollection.swap_item(int index1, int index2)` tauscht zwei Elemente in einem Aufruf aus. Es ist die einzige Überladung von `swap_item`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indizes der ursprünglichen Quelldaten. Ein Index außerhalb der Sammlung löst einen `RuntimeError` aus. Wird derselbe Index zweimal angegeben, bleibt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um PivotTable-Elemente zu tauschen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten und erzeugen Sie die PivotTable mit `product` im Zeilenbereich und `amount` im Datenbereich.
2. Berechnen Sie die PivotTable und erhalten Sie `product_field.pivot_items` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4`.
4. Tauschen Sie die Positionen `1` und `3`.
5. Rufen Sie `pivot_table.calculate_data()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe unter `outputManualSortBySwap.xlsx`.
Die endgültige dargestellte Reihenfolge lautet `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zum übergeordneten Element, das darüber angezeigt wird. `PivotItem.move` und `PivotItem.position` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Deshalb kann ein relativer Versatz von `1` Elemente überspringen, die zu einem anderen Knoten gehören.
Verwenden Sie `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)`, um Elemente innerhalb eines übergeordneten Knotens zu ordnen:
- `region` identifiziert den Feldbereich und ist entweder `PivotFieldType.ROW` oder `PivotFieldType.COLUMN`.
- `nodes` ist der Pfad der Elementbeschriftungen vom äußeren Element bis zum zu verschiebenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert **cherry** innerhalb des **fruit**-Knotens.
- Ein Pfad, der nur eine Beschriftung enthält, adressiert ein Element des äußeren Feldes.
- Ist `absolute` `true`, gibt `offset` die Zielposition innerhalb des Knotens an: `0` ist die erste Position, ein negativer Wert die letzte Position, und ein Wert jenseits des letzten Geschwisterelements bleibt an letzter Stelle.
- Ist `absolute` `false`, gibt `offset` eine relative Positionsanzahl an. Ein negativer Wert verschiebt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Versatz oder Zielposition jenseits des ersten bzw. letzten Geschwisterelements stoppt an dieser Grenze.
- Wenn der Pfad kein Element des angegebenen Feldes identifiziert, bleibt die Reihenfolge unverändert.
`pivot_table.move_item` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilenfeld-Knoten neu zu ordnen:
1. Erstellen Sie die Arbeitsmappe und füllen Sie die gemeinsamen Beispieldaten in `A1:C6`.
2. Erzeugen Sie die PivotTable mit `worksheet.pivot_tables.add("=A1:C6", 1, 4)`.
3. Nutzen Sie `add_field_to_area`, um zunächst `category` und danach `product` zum Zeilenbereich hinzuzufügen sowie `amount` zum Datenbereich.
4. Rufen Sie `pivot_table.calculate_data()` auf.
5. Verschieben Sie **cherry** an die erste Position innerhalb des **fruit**-Knotens mit `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Verschieben Sie **potato** um eine Position nach oben innerhalb des **vegetable**-Knotens mit `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Verschieben Sie den äußeren **vegetable**-Knoten selbst an die Spitze mit `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Rufen Sie `pivot_table.calculate_data()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortInNode.xlsx`.
11. Laden Sie diese Arbeitsmappe mit `Workbook("outputManualSortInNode.xlsx")` erneut.
12. Holen Sie die geladene PivotTable, rufen Sie `calculate_data()` auf, lesen Sie die Beschriftungen erneut und geben Sie sie aus, um zu zeigen, dass die manuelle Reihenfolge das Speichern und erneute Laden übersteht.
Die dargestellte Beschriftungssequenz vor und nach dem Neuladen lautet `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Das Aufrufen von `PivotField.sort_by(SortOrder.ASCENDING)` oder `PivotField.sort_by(SortOrder.DESCENDING)` überschreibt die manuelle Reihenfolge. Das Aufrufen von `PivotField.sort_by(SortOrder.NATURAL)` stellt die manuelle Reihenfolge wieder her.
Spaltenfelder verwenden dieselben `pivot_table.move_item`-Aufrufe wie Zeilenfelder. Beispiel: `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` verschiebt **Q2** vor das vorherige Element.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/python-net/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-net/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}