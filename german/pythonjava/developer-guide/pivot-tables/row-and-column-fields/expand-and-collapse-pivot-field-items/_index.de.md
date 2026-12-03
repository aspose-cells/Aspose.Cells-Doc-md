---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Drilldown-Schaltflächen zum Erweitern und Reduzieren mit Aspose.Cells for Python via Java steuern.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, PivotTable, erweitern, reduzieren, PivotItem, PivotField, showDrill, isDetailHidden, Python, Excel-PivotTable
type: docs
weight: 100
url: /de/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren Feld `category` und einem inneren Feld `product` sind jedem Kategorieeintrag die entsprechenden Produkteinträge untergeordnet.
Aspose.Cells stellt drei unabhängige Steuerungsmöglichkeiten zur Verwaltung dieser Gliederung bereit:
- `PivotItem.isDetailHidden()` und `PivotItem.setDetailHidden()` steuern den Erweiterungs- bzw. Reduzierungsstatus eines einzelnen Pivot-Eintrags.
- `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` steuern die Details aller Einträge eines Feldes.
- `PivotTable.getShowDrill()` und `PivotTable.setShowDrill()` steuern, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Zeilenbeschriftungsbereich angezeigt werden.
Der Status der Einträge und die Sichtbarkeit der Schaltflächen sind voneinander unabhängig. Wird der Wert für die Drilldown-Schaltflächen auf `False` gesetzt, werden die Schaltflächen ausgeblendet, ohne dass Pivot-Einträge erweitert oder reduziert werden.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sind parameterlose Methoden und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die zwei oder mehr Felder im Zeilenbereich enthält, beispielsweise `category` und `product`, zeigt unter jedem äußeren Kategorieeintrag die zugehörigen inneren Produkteinträge an.
- Große Gliederungen können schwer zu übersichten sein. Das Reduzieren ausgewählter Einträge erzeugt einen Bericht, in dem die Zusammenfassungen im Vordergrund stehen, und ermöglicht Benutzern, die relevanten Einträge bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung einzelner Einträge mithilfe von `PivotItem.isDetailHidden()` und `PivotItem.setDetailHidden()`, die Steuerung eines gesamten Feldes mithilfe von `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sowie die Sichtbarkeit der Drilldown-Schaltflächen mithilfe von `PivotTable.getShowDrill()` und `PivotTable.setShowDrill()`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.isDetailHidden()` gibt an, ob ein einzelner Pivot-Eintrag erweitert oder reduziert ist, und `PivotItem.setDetailHidden()` aktualisiert dessen Status. Übergeben Sie `True`, um einen Eintrag zu reduzieren und die vom inneren Zeilenfeld bereitgestellten Zeilen auszublenden. Übergeben Sie `False`, um den Eintrag zu erweitern und diese Zeilen wieder anzuzeigen.
Die Beispielgliederung verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie den Eintrag `fruit` über die `PivotItemCollection` ab, beispielsweise mit `field.getPivotItems().get("fruit")`.
Verwenden Sie die folgende Reihenfolge, um einen einzelnen Eintrag zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.getPivotTables().add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst zum Zeilenbereich und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus der Zeilenfeldsammlung der `PivotTable` ab.
4. Rufen Sie `field.getPivotItems().get("fruit").setDetailHidden(True)` auf, um ausschließlich den Eintrag `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.calculateData()` auf, um das dargestellte Layout der PivotTable zu aktualisieren.
6. Rufen Sie `field.getPivotItems().get("fruit").isDetailHidden()` erneut auf und überprüfen Sie, dass der Wert `True` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Um denselben Eintrag später zu erweitern, rufen Sie `field.getPivotItems().get("fruit").setDetailHidden(False)` und anschließend erneut `pivotTable.calculateData()` auf.
Das erwartete Layout vor dem Reduzieren von `fruit` lautet:
- `fruit` hat eine Zwischensumme von `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat eine Zwischensumme von `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nach dem Reduzieren von ausschließlich `fruit`:
- Die untergeordneten Zeilen zu `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`, wobei `carrot` den Wert `20` und `potato` den Wert `40` anzeigen.
- `Grand Total` bleibt bei `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.hideAllDetails()` reduziert alle Einträge des ausgewählten Feldes, während `PivotField.showAllDetails()` alle zuvor in diesem Feld reduzierten Einträge erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie den Vorgang auf das äußere Feld `category` an. Dadurch werden die Details des inneren Felds `product`, die unterhalb der einzelnen Kategorien angezeigt werden, ein- bzw. ausgeblendet. Rufen Sie nach jedem Vorgang `pivotTable.calculateData()` auf, um das dargestellte Layout der PivotTable zu aktualisieren.
Verwenden Sie die folgende Reihenfolge, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus der Zeilenfeldsammlung ab.
3. Rufen Sie `categoryField.hideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` vorhanden sind.
6. Rufen Sie `categoryField.showAllDetails()` ohne Argumente auf.
7. Rufen Sie `pivotTable.calculateData()` erneut auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt ist.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable` stellt die Einstellung für die Drilldown-Schaltflächen über `getShowDrill()` und `setShowDrill()` als einfachen booleschen Wert bereit; der Standardwert ist `True`. Sie entspricht der Option **Schaltflächen zum Erweitern/Reduzieren anzeigen** in den PivotTable-Optionen.
Rufen Sie `pivotTable.setShowDrill(False)` auf, um die Drilldown-Schaltflächen `+` und `-` neben den Zeilenbeschriftungen auszublenden. Die Einstellung wird in der `PivotTable`-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Die Einstellung für die Drilldown-Schaltflächen steuert ausschließlich deren Sichtbarkeit. Sie ändert nicht, welche Pivot-Einträge erweitert oder reduziert sind. Verwechseln Sie sie nicht mit `PivotTable.getEnableDrilldown()` und `PivotTable.setEnableDrilldown()`, die das Drilldown per Doppelklick zu den Quellzeilen steuern und nicht die Anzeige der Schaltflächen zum Erweitern und Reduzieren der Gliederung.
Verwenden Sie die folgende Reihenfolge, um die Schaltflächen auszublenden und die Speicherung der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Bestätigen Sie, dass `pivotTable.getShowDrill()` für die neue `PivotTable` `True` zurückgibt.
3. Rufen Sie `pivotTable.setShowDrill(False)` auf, ohne die Drilldown-Einstellung zu ändern, die durch `getEnableDrilldown()` und `setEnableDrilldown()` gesteuert wird.
4. Rufen Sie `pivotTable.calculateData()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, prüfen Sie die erste `PivotTable` auf dem ersten Arbeitsblatt und bestätigen Sie, dass `pivotTable.getShowDrill()` weiterhin `False` zurückgibt.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Einträge behalten ihren vorhandenen Erweiterungsstatus. Da im Beispiel keine Einträge ausdrücklich reduziert werden, bleibt die standardmäßig erweiterte Gliederung unverändert.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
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
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-java/discrete-group-pivot-fields/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/python-java/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}