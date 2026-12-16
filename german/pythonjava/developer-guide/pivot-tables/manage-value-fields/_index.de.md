---
title: Wertfelder in Pivot-Tabellen mit Aspose.Cells for Python via Java verwalten
description: Erfahren Sie, wie Sie mit Aspose.Cells for Python via Java Basisfelder zum Datenbereich einer PivotTable hinzufügen, die Zusammenfassungsfunktion mithilfe von PivotField.Function ändern und das Wertfeld auf der Zeilen- oder Spaltenachse platzieren.
linktitle: Wertfelder
keywords: Aspose.Cells, Python via Java, PivotTable, Wertfeld, PivotField, PivotField.Function, Datenfeld, PivotTable.ValuesField, Summe, Durchschnitt
type: docs
weight: 230
url: /de/python-java/manage-value-fields/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Hinzufügen eines Felds zum Datenbereich
Das Hinzufügen eines Basisfelds zum Datenbereich (Wertbereich) ist der erste Schritt, um festzulegen, wie eine PivotTable die Quelldaten aggregiert. Aspose.Cells stellt mit `PivotTable.addFieldToArea(PivotFieldType, str)` eine Überladung bereit, die die Konstante `PivotFieldType.DATA` und den Namen der Quellspalte akzeptiert. Nachdem ein Feld zum Datenbereich hinzugefügt wurde, ist es in der Sammlung `PivotTable.getDataFields()` in der Reihenfolge verfügbar, in der die Felder hinzugefügt wurden. Standardmäßig wird eine numerische Quellspalte mit `ConsolidationFunction.SUM` aggregiert, während für eine nicht numerische Spalte standardmäßig `COUNT` verwendet wird.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.calculateData()
workbook.save("output_drag.xlsx")
jpype.shutdownJVM()
```

## Ändern der Zusammenfassungsfunktion
Sobald ein Feld im Datenbereich vorhanden ist, stellt Aspose.Cells es über das `PivotField`-Objekt in der Sammlung `PivotTable.getDataFields()` bereit. Jedes `PivotField` verfügt über eine `Function`-Einstellung vom Typ `ConsolidationFunction`, die mit `getFunction()` gelesen und mit `setFunction(...)` gesetzt werden kann. Diese Einstellung steuert die Aggregation der zugrunde liegenden Werte des Felds. `ConsolidationFunction` ist ein Enum mit den Mitgliedern `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` und `VARP`. Die ersten sechs decken den überwiegenden Teil der Anwendungsfälle in der Praxis ab, während die letzten vier statistische Aggregate für die Varianzanalyse darstellen.

{{% alert color="primary" %}}
Die Änderung von `Function` wirkt sich nur auf den Aggregatwert aus; die Quellspalte sowie die Zeilen- und Spaltenstruktur der PivotTable bleiben unverändert. Um die Aggregationsfunktion eines vorhandenen Datenfelds zu ändern, rufen Sie `pivot_table.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` und anschließend `pivot_table.calculateData()` auf, um die PivotTable neu zu rendern.
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.calculateData()
workbook.save("output_function.xlsx")
jpype.shutdownJVM()
```

## Platzieren von Wertfeldern auf der Zeilen- oder Spaltenachse
Wenn eine PivotTable zwei oder mehr Datenfelder enthält, stellt Aspose.Cells das zusätzliche virtuelle Feld `PivotTable.getValuesField()` bereit. Dieses virtuelle Feld stellt die Aggregation aller Datenfelder dar, die sich im Datenbereich befinden. Sie können es als Basisfeld der PivotTable in den Zeilen- oder Spaltenbereich ziehen. Dies ist hilfreich, um mehrere Kennzahlen nebeneinander anzuordnen.

{{% alert color="primary" %}}
`PivotTable.getValuesField()` funktioniert nicht, wenn kein oder nur ein Wertfeld vorhanden ist.
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.addFieldToArea(PivotFieldType.COLUMN, pivot_table.getValuesField())
pivot_table.calculateData()
workbook.save("output_plot.xlsx")
jpype.shutdownJVM()
```

{{< app/cells/assistant language="python" >}}