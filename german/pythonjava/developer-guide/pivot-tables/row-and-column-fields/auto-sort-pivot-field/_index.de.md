---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable nach Beschriftungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte automatisch sortieren und wie Sie die Einstellungen der automatischen Sortierung mit Aspose.Cells for Python via Java zurücklesen.
keywords: Aspose.Cells, Python via Java, PivotTable, automatische Sortierung, PivotField, sortBy, SortOrderType, getSortSetting, Gesamtsumme, Python, Excel-PivotTable
type: docs
weight: 110
url: /de/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.sortBy` automatisch sortieren. Diese Methoden entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `PivotField.sortBy(SortOrderType)` sortiert die Elemente nach ihren Beschriftungen und entspricht damit der Sortierung nach Beschriftungen.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `None` als Wert des Arguments `cellName`, um die Elemente nach Gesamtsummen zu ordnen, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertespalte oder Wertereihe, um sie ausschließlich nach der ausgewählten Spalte oder Zeile zu ordnen.
- `PivotField.getSortSetting()` liest die angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte die Elemente einordnen. Dabei steht `0` für das erste Feld im Datenbereich und `1` für das zweite. `SortOrderType` stellt `ASCENDING`, `DESCENDING` und `NATURAL` bereit, wobei `NATURAL` die Elemente in ihrer Quellreihenfolge belässt.
Nachdem eine Sortierung angewendet wurde, rufen Sie `PivotTable.calculateData()` auf, damit der dargestellte PivotTable-Bereich die neue Elementreihenfolge widerspiegelt. Die Sammlung `PivotField.getPivotItems()` des Felds selbst behält die Quellreihenfolge bei. Nur die dargestellten Zeilen und Spalten werden neu geordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs aus.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` und `PivotField.getNonAutoSortDefault()` sind veraltet. Die Überladung `sortBy(SortOrderType, int)` mit zwei Argumenten und die Überladung `sortBy(SortOrderType, int, PivotLineType, String)` mit vier Argumenten sind ebenfalls veraltet. Verwenden Sie stattdessen die `sortBy`-Methoden mit einem bzw. drei Argumenten zusammen mit `PivotField.getSortSetting()`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, in der Regionen in Quellreihenfolge aufgeführt werden, ist schwer übersichtlich. Die Sortierung des Zeilenfelds alphabetisch nach Beschriftung ergibt eine stabile, vorhersehbare Reihenfolge.
- Ein Vertriebsbericht lässt sich am besten lesen, wenn die leistungsstärksten Einträge zuerst erscheinen. Die Sortierung eines Zeilenfelds in absteigender Reihenfolge nach den Gesamtsummen eines Datenfelds bringt die höchste Summe an die Spitze.
- Wenn ein Feld in den Spaltenbereich einer PivotTable aufgenommen wird, bezieht sich die relevante Rangfolge häufig nur auf eine Zeile, etwa auf die Zahlen eines einzelnen Quartals oder einer einzelnen Region. Die Sortierung nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte statt nach den Gesamtsummen.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann über `PivotField.getSortSetting()` eine vorhandene Konfiguration der automatischen Sortierung überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.sortBy(SortOrderType)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Wird die Methode auf ein Zeilenfeld angewendet, erscheinen die Zeilenbeschriftungen nach dem Aufruf von `PivotTable.calculateData()` in aufsteigender alphabetischer Reihenfolge.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` wird als einziges Datenfeld verwendet.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Beschriftung zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.getPivotTables().add("=A1:C7", 1, 4)` und verwenden Sie direkt die zurückgegebene `PivotTable`.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der PivotTable-Bereich aufgebaut ist.
4. Rufen Sie für das Zeilenfeld `regionField.sortBy(SortOrderType.ASCENDING)` auf.
5. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die Reihenfolge der dargestellten Zeilen ändert sich von der Quellreihenfolge `West`, `East`, `North` in die nachstehende alphabetische Reihenfolge.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Wenn für das Feld bereits eine wertbasierte Konfiguration der automatischen Sortierung vorhanden ist, ändert der Aufruf `sortBy(SortOrderType)` mit einem Argument ausschließlich die Sortierrichtung dieser Konfiguration. Er stellt das Feld nicht wieder auf die Sortierung nach Beschriftungen um. Prüfen Sie mit `PivotField.getSortSetting().isSortByLabels()`, welcher Modus aktiv ist.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` ordnet die Elemente eines Pivot-Felds nach den Werten eines Datenfelds statt nach ihren Beschriftungen. Wenn `cellName` den Wert `None` hat, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` bezeichneten Datenfelds eingeordnet.
Die Beispieldaten ergeben die Regionssummen `West` mit `60`, `East` mit `70` und `North` mit `80`. Eine Sortierung in absteigender Reihenfolge nach Gesamtsummen stellt daher `North` an die erste Stelle.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einzigem Datenfeld.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der PivotTable-Bereich aufgebaut ist.
3. Rufen Sie `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` auf, damit das Datenfeld mit Index `0` die Regionen nach ihren Gesamtsummen einordnet.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die Reihenfolge der dargestellten Zeilen ändert sich von `West`, `East`, `North` in die nachstehende Rangfolge.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten ordnet die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` den Namen einer Zelle in dieser Spalte oder Zeile angibt. Bei einem Zeilenfeld kann jede Zelle der Wertespalte verwendet werden, unabhängig davon, ob es sich um eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Spaltenüberschriftszelle handelt. Aspose.Cells ordnet die Zelle nämlich ihrer Spalte zu. Bei einem Spaltenfeld gilt Entsprechendes für eine Wertereihe. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertespalten, etwa eine Zeilenbeschriftungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, löst `IllegalArgumentException` aus.
Im Beispiel wird `quarter` nun dem Spaltenbereich hinzugefügt. Der dargestellte PivotTable-Bereich beginnt bei der Zelle `E2`. Daher befinden sich die Quartalsüberschriften in Zeile `3`, die Regionszeilen belegen die Zeilen `4` bis `6` und die Gesamtsummenzeile ist Zeile `7`. Spalte `G` enthält die `Q2`-Werte; daher ist `G7` die Gesamtsummenzelle der Spalte `Q2`.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der PivotTable-Bereich aufgebaut ist.
3. Rufen Sie `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` einzuordnen.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte sind `East` mit `60`, `North` mit `50` und `West` mit `20`, sodass eine Sortierung in absteigender Reihenfolge die nachstehende Reihenfolge ergibt.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Ein Spaltenfeld wird auf dieselbe Weise sortiert, wobei die ausgewählte Zelle eine Zeile bezeichnet. Die Gesamtsummenspalte ist Spalte `H`, und die Zeile `West` ist Zeile `4`. Daher ist `H4` die Gesamtsummenzelle der Zeile `West`. Die Zeile `West` enthält `Q1` mit `40` und `Q2` mit `20`, sodass eine Sortierung in absteigender Reihenfolge nach dieser Zeile `Q1` vor `Q2` anordnet.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.getSortSetting()` gibt die aktuell auf das Feld angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück. Über die Member des Objekts können Sie abfragen, wie das Feld sortiert wird:
- `getSortType()` gibt die Sortierrichtung als `SortOrderType` zurück, beispielsweise `ASCENDING` oder `DESCENDING`. Bei einem neuen Feld wird `NATURAL` zurückgegeben, sodass die Elemente in ihrer Quellreihenfolge bleiben.
- `isSortByLabels()` gibt `True` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `getSortBy()` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Elemente einordnen, oder `-1`, wenn das Feld nach Beschriftungen sortiert wird.
- `getCell()` gibt den Namen der Zelle zurück, die die ausgewählte Wertespalte oder Wertereihe bezeichnet, oder `None` für Sortierungen nach Beschriftungen und Gesamtsummen.
- `getLineTypeSortedBy()` gibt `PivotLineType.GRAND_TOTAL` zurück, wenn die Elemente nach Gesamtsummen eingeordnet werden, und `PivotLineType.REGULAR`, wenn sie nach einer ausgewählten Zeile oder Spalte eingeordnet werden. Auch eine Sortierung nach Beschriftungen wird als `PivotLineType.GRAND_TOTAL` gemeldet. Daher unterscheidet `isSortByLabels()` die einzelnen Modi.
- `isSimpleSort()` gibt für ein neues Feld `True` zurück und bleibt auch nach Anwendung der `sortBy`-Methoden `True`.
Die Konfiguration wird mit der PivotTable gespeichert und übersteht das Speichern und erneute Laden der Arbeitsmappe.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-java/discrete-group-pivot-fields/)
- [Top 10 in einer PivotTable anzeigen oder filtern](/cells/de/python-java/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}