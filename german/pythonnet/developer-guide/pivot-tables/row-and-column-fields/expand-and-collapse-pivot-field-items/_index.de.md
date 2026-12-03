---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie Elemente von Pivot-Feldern in einer Excel-Pivot-Tabelle erweitern oder reduzieren, Details für ein gesamtes Pivot-Feld verwalten und die Schaltflächen zum Erweitern und Reduzieren mit Aspose.Cells for Python via .NET steuern.
keywords: Aspose.Cells, Python via .NET, PivotTable, erweitern, reduzieren, PivotItem, PivotField, show_drill, is_detail_hidden, Python, Excel-PivotTable
type: docs
weight: 100
url: /de/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld enthält jedes Kategorieelement die entsprechenden Produktelemente darunter.
Aspose.Cells bietet drei separate Steuerelemente zur Verwaltung dieser Gliederung:
- `PivotItem.is_detail_hidden` steuert den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.show_all_details()` und `PivotField.hide_all_details()` steuern die Details aller Elemente eines Feldes.
- `PivotTable.show_drill` steuert, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Bereich der Zeilenbeschriftungen angezeigt werden.
Der Zustand eines Elements und die Sichtbarkeit der Schaltflächen sind voneinander unabhängig. Wenn `show_drill` auf `false` gesetzt wird, werden die Schaltflächen zum Erweitern und Reduzieren ausgeblendet; Pivot-Elemente werden jedoch weder erweitert noch reduziert.

{{% alert color="primary" %}}
`PivotField.show_all_details()` und `PivotField.hide_all_details()` sind Methoden ohne Parameter und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die zwei oder mehr Felder im Zeilenbereich enthält, etwa `category` und `product`, zeigt jedes äußere Kategorieelement mit den darunterliegenden inneren Produktelementen an.
- Große Gliederungen können schwer zu überblicken sein. Durch das Reduzieren ausgewählter Elemente entsteht ein Bericht, der zunächst nur die Zusammenfassung anzeigt und den Benutzern ermöglicht, die relevanten Elemente bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung auf Elementebene über `PivotItem.is_detail_hidden`, die Steuerung auf Feldebene über `PivotField.show_all_details()` und `PivotField.hide_all_details()` sowie die Sichtbarkeit der Schaltflächen zum Erweitern und Reduzieren über `PivotTable.show_drill`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.is_detail_hidden` ist eine setzbare boolesche Eigenschaft. Setzen Sie sie auf `true`, um ein Element zu reduzieren und die Zeilen auszublenden, die vom inneren Zeilenfeld beigesteuert werden. Setzen Sie sie auf `false`, um das Element zu erweitern und diese Zeilen erneut anzuzeigen.
Die Beispielgliederung verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das Element `fruit` über den String-Indexer der `PivotItemCollection` ab, beispielsweise `field.pivot_items["fruit"]`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.pivot_tables.add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst zum Zeilenbereich und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder der PivotTable ab.
4. Setzen Sie `field.pivot_items["fruit"].is_detail_hidden` auf `true`, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivot_table.calculate_data()` auf, um das dargestellte Layout der PivotTable zu aktualisieren.
6. Lesen Sie `field.pivot_items["fruit"].is_detail_hidden` erneut aus und überprüfen Sie, dass der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Setzen Sie die Eigenschaft `is_detail_hidden` anschließend auf `false` und rufen Sie erneut `pivot_table.calculate_data()` auf, um dasselbe Element zu erweitern.
Die erwartete Gliederung vor dem Reduzieren von `fruit` lautet:
- `fruit` weist eine Zwischensumme von `105` auf und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` weist eine Zwischensumme von `60` auf und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nachdem nur `fruit` reduziert wurde:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`; `carrot` wird mit `20` und `potato` mit `40` angezeigt.
- `Grand Total` bleibt bei `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.hide_all_details()` reduziert alle Elemente des ausgewählten Feldes, während `PivotField.show_all_details()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie den Vorgang auf das äußere Feld `category` an, damit die Details des inneren Feldes `product` unterhalb jeder Kategorie reduziert beziehungsweise erweitert werden. Rufen Sie nach jedem Vorgang `pivot_table.calculate_data()` auf, um das dargestellte Layout zu aktualisieren.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder ab.
3. Rufen Sie `category_field.hide_all_details()` ohne Argumente auf.
4. Rufen Sie `pivot_table.calculate_data()` auf.
5. Überprüfen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` angezeigt werden.
6. Rufen Sie `category_field.show_all_details()` ohne Argumente auf.
7. Rufen Sie erneut `pivot_table.calculate_data()` auf.
8. Überprüfen Sie, dass die vollständige Gliederung wiederhergestellt wurde.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.show_drill` ist eine einfache boolesche Eigenschaft mit dem Standardwert `true`. Dies entspricht der Option **Schaltflächen zum Erweitern/Reduzieren anzeigen** in den PivotTable-Optionen von Excel.
Setzen Sie `show_drill` auf `false`, um die Schaltflächen `+` und `-` zum Erweitern und Reduzieren neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt nach dem Speichern und erneuten Laden der Arbeitsmappe erhalten.
`show_drill` steuert ausschließlich die Sichtbarkeit der Schaltflächen. Die Eigenschaft ändert nicht, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie `show_drill` nicht mit `enable_drilldown`. Die Eigenschaft `enable_drilldown` steuert das Drilldown per Doppelklick zu den Quellzeilen, nicht jedoch die Anzeige der Gliederungssteuerelemente zum Erweitern und Reduzieren.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und zu überprüfen, ob die Einstellung beibehalten wird:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Bestätigen Sie, dass der Wert `show_drill` der neuen PivotTable `true` ist.
3. Setzen Sie `pivot_table.show_drill` auf `false`, ohne `enable_drilldown` zu ändern.
4. Rufen Sie `pivot_table.calculate_data()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, überprüfen Sie die erste PivotTable im ersten Arbeitsblatt und bestätigen Sie, dass `show_drill` weiterhin `false` ist.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren bisherigen Erweiterungszustand. Da im Beispiel keine Elemente ausdrücklich reduziert werden, bleibt die standardmäßig erweiterte Gliederung unverändert.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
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
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-net/discrete-group-pivot-fields/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/python-net/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}