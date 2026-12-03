---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie mit Aspose.Cells for Python über .NET ein Pivot-Feld in einer PivotTable in Excel automatisch nach Bezeichnungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte sortieren und wie Sie die Einstellungen der automatischen Sortierung zurücklesen.
keywords: Aspose.Cells, Python über .NET, PivotTable, automatische Sortierung, PivotField, sort_by, SortOrder, sort_setting, Gesamtsumme, Python, Excel-PivotTable
type: docs
weight: 110
url: /de/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.sort_by` automatisch sortieren. Diese Methoden entsprechen den **AutoSort**-Optionen einer PivotTable in Excel:
- `PivotField.sort_by(SortOrder)` sortiert die Elemente nach ihren Beschriftungen. Dies entspricht der Sortierung nach Bezeichnungen.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `None` als Argument `cell_name`, um die Elemente nach Gesamtsummen zu ordnen, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertespalte oder Wertzeile, um die Elemente ausschließlich nach der ausgewählten Spalte oder Zeile zu ordnen.
- `PivotField.sort_setting` liest die angewendete Konfiguration der automatischen Sortierung als Objekt `PivotFieldSortSetting` zurück.
Das Argument `field_sorted_by` ist der nullbasierte Index des Datenfelds, dessen Werte die Elemente einordnen. `0` verweist somit auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` stellt `ASCENDING`, `DESCENDING` und `NATURAL` bereit, wobei `NATURAL` die Elemente in ihrer Quellreihenfolge belässt.
Nachdem eine Sortierung angewendet wurde, rufen Sie `pivot_table.calculate_data()` auf, damit der dargestellte Bereich der PivotTable die neue Elementreihenfolge widerspiegelt. Die Sammlung `pivot_field.pivot_items` des betreffenden Feldes selbst behält die Quellreihenfolge bei. Nur die dargestellten Zeilen und Spalten werden neu geordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des Pivot-Bereichs aus.

{{% alert color="primary" %}}
`PivotField.is_auto_sort`, `PivotField.is_ascend_sort`, `PivotField.auto_sort_field` und `PivotField.non_auto_sort_default` sind veraltet. Die Überladung `sort_by(SortOrder, int)` mit zwei Argumenten und die Überladung `sort_by(SortOrder, int, PivotLineType, str)` mit vier Argumenten sind ebenfalls veraltet. Verwenden Sie stattdessen die `sort_by`-Methoden mit einem beziehungsweise drei Argumenten zusammen mit `PivotField.sort_setting`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in der Quellreihenfolge auflistet, ist schwer übersichtlich. Das alphabetische Sortieren des Zeilenfelds nach Bezeichnungen ergibt eine stabile, vorhersehbare Reihenfolge.
- Ein Verkaufsbericht ist am aussagekräftigsten, wenn die leistungsstärksten Einträge zuerst erscheinen. Das Sortieren eines Zeilenfelds in absteigender Reihenfolge nach den Gesamtsummen eines Datenfelds bringt die höchste Summe an die Spitze.
- Wenn eine PivotTable ein Feld im Spaltenbereich platziert, bezieht sich die relevante Rangfolge oft nur auf eine Zeile, etwa auf die Werte eines einzelnen Quartals oder einer einzelnen Region. Das Sortieren nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser bestimmten Zeile oder Spalte statt nach den Gesamtsummen.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann eine vorhandene Konfiguration der automatischen Sortierung über `PivotField.sort_setting` überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.sort_by(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Nachdem die Methode auf ein Zeilenfeld angewendet und `pivot_table.calculate_data()` aufgerufen wurde, werden die Zeilenbezeichnungen in aufsteigender alphabetischer Reihenfolge angezeigt.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Bezeichnungen zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.pivot_tables.add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivot_table.calculate_data()` einmal auf, damit der Pivot-Bereich vorhanden ist.
4. Rufen Sie `region_field.sort_by(SortOrder.ASCENDING)` für das Zeilenfeld auf.
5. Rufen Sie `pivot_table.calculate_data()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die dargestellten Zeilen wechseln von der Quellreihenfolge `West`, `East`, `North` zur nachstehenden alphabetischen Reihenfolge.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
Wenn das Feld bereits eine wertbasierte Konfiguration der automatischen Sortierung enthält, ändert der Aufruf von `sort_by(SortOrder)` mit einem Argument lediglich die Richtung dieser Konfiguration. Das Feld wird dadurch nicht wieder auf die Sortierung nach Bezeichnungen umgestellt. Prüfen Sie `PivotField.sort_setting.is_sort_by_labels`, um den aktiven Modus festzustellen.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` ordnet die Elemente eines Pivot-Felds nach den Werten eines Datenfelds anstatt nach ihren Beschriftungen. Wenn `cell_name` `None` ist, werden die Elemente nach den Gesamtsummen des durch `field_sorted_by` identifizierten Datenfelds eingeordnet.
Die Beispieldaten ergeben die regionalen Gesamtsummen `West` mit `60`, `East` mit `70` und `North` mit `80`. Eine Sortierung in absteigender Reihenfolge nach Gesamtsummen bringt `North` daher an die Spitze.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einzigem Datenfeld.
2. Rufen Sie `pivot_table.calculate_data()` einmal auf, damit der Pivot-Bereich vorhanden ist.
3. Rufen Sie `region_field.sort_by(SortOrder.DESCENDING, 0, None)` auf, damit das Datenfeld mit dem Index `0` die Regionen nach ihren Gesamtsummen einordnet.
4. Rufen Sie `pivot_table.calculate_data()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die dargestellten Zeilen wechseln von `West`, `East`, `North` zur nachstehenden Rangfolge.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten ordnet die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cell_name` eine Zelle innerhalb dieser Spalte oder Zeile benennt. Für ein Zeilenfeld kann jede Zelle der Wertespalte verwendet werden, unabhängig davon, ob es sich um eine Zelle im PivotTable-Körper, die Gesamtsumme-Zelle oder die Spaltenüberschriftszelle handelt, da Aspose.Cells die Zelle ihrer Spalte zuordnet. Dasselbe gilt für eine Wertzeile bei einem Spaltenfeld. Die Beispiele verwenden die Gesamtsumme-Zelle. Eine Zelle außerhalb der Wertespalten, etwa eine Zeilenbezeichnungszelle oder eine Zelle außerhalb des Pivot-Bereichs, löst `ArgumentOutOfRangeException` aus.
Das Beispiel ordnet `quarter` nun dem Spaltenbereich zu. Die dargestellte PivotTable beginnt bei der Zelle `E2`. Daher liegen die Quartalsüberschriften in Zeile `3`, die Regionszeilen in den Zeilen `4` bis `6` und die Gesamtsummenzeile in Zeile `7`. Spalte `G` enthält die `Q2`-Werte, sodass `G7` die Gesamtsumme-Zelle der Spalte `Q2` ist.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivot_table.calculate_data()` einmal auf, damit der Pivot-Bereich vorhanden ist.
3. Rufen Sie `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` einzuordnen.
4. Rufen Sie `pivot_table.calculate_data()` erneut auf und lesen Sie die dargestellten Zeilenbezeichnungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte betragen `60` für `East`, `50` für `North` und `20` für `West`. Eine Sortierung in absteigender Reihenfolge ergibt daher die nachstehende Reihenfolge.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

Ein Spaltenfeld wird auf dieselbe Weise sortiert, wobei die ausgewählte Zelle eine Zeile bezeichnet. Die Gesamtsummenspalte ist die Spalte `H`, und die Zeile `West` ist die Zeile `4`; daher ist `H4` die Gesamtsumme-Zelle der Zeile `West`. Die Zeile `West` enthält `Q1` mit `40` und `Q2` mit `20`, sodass bei einer Sortierung in absteigender Reihenfolge nach dieser Zeile `Q1` vor `Q2` angezeigt wird.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.sort_setting` gibt die aktuell auf das Feld angewendete Konfiguration der automatischen Sortierung als Objekt `PivotFieldSortSetting` zurück. Seine Member geben an, wie das Feld sortiert:
- `sort_type` gibt die SortOrder-Richtung zurück, beispielsweise `SortOrder.ASCENDING` oder `SortOrder.DESCENDING`. Ein neues Feld gibt `SortOrder.NATURAL` zurück; die Elemente bleiben in diesem Fall in ihrer Quellreihenfolge.
- `is_sort_by_labels` gibt `True` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `sort_by` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Elemente einordnen, oder `-1`, wenn das Feld nach Bezeichnungen sortiert.
- `cell` gibt den Namen der Zelle zurück, die die ausgewählte Wertespalte oder Wertzeile bezeichnet, oder `None` für Sortierungen nach Bezeichnungen und Gesamtsummen.
- `line_type_sorted_by` gibt `PivotLineType.GRAND_TOTAL` zurück, wenn die Elemente nach Gesamtsummen eingeordnet werden, und `PivotLineType.REGULAR`, wenn sie nach einer ausgewählten Zeile oder Spalte eingeordnet werden. Eine Sortierung nach Bezeichnungen gibt ebenfalls `PivotLineType.GRAND_TOTAL` zurück. Daher unterscheidet `is_sort_by_labels` die einzelnen Modi.
- `is_simple_sort` gibt für ein neues Feld `True` zurück und bleibt nach dem Anwenden der `sort_by`-Methoden `True`.
Bei der Ausgabe geben die Member mit Enum-Werten ihre ganzzahligen Werte zurück: `SortOrder.ASCENDING` ist `0`, `SortOrder.DESCENDING` ist `1`, `SortOrder.NATURAL` ist `2`, `PivotLineType.REGULAR` ist `0`, `PivotLineType.SUBTOTAL` ist `1` und `PivotLineType.GRAND_TOTAL` ist `2`. Die im folgenden Beispiel ausgegebenen Zahlen entsprechen diesen Konstanten.
Die Konfiguration wird mit der PivotTable gespeichert und bleibt nach dem Speichern und erneuten Laden der Arbeitsmappe erhalten.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-net/discrete-group-pivot-fields/)
- [Top 10 in einer PivotTable anzeigen oder filtern](/cells/de/python-net/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}