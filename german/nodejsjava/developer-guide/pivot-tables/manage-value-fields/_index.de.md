---
title: Wertfelder in Pivot-Tabellen mit Aspose.Cells for Node.js via Java verwalten
description: Erfahren Sie, wie Sie Basisfelder zum Datenbereich einer PivotTable hinzufügen, die Zusammenfassungsfunktion mit PivotField.Function ändern und ein Wertfeld in Aspose.Cells for Node.js via Java auf die Zeilen- oder Spaltenachse abbilden.
linktitle: Wertfelder
keywords: Aspose.Cells, Node.js via Java, PivotTable, Wertfeld, PivotField, PivotField.Function, Datenfeld, PivotTable.ValuesField, Summe, Durchschnitt
type: docs
weight: 230
url: /de/nodejs-java/manage-value-fields/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Hinzufügen eines Felds zum Datenbereich
Das Hinzufügen eines Basisfelds zum Daten- (Wert-)bereich ist der erste Schritt, um festzulegen, wie eine PivotTable die Quelldaten aggregiert. Aspose.Cells stellt `PivotTable.addFieldToArea(PivotFieldType, string)` bereit. Diese Überladung akzeptiert die Konstante `PivotFieldType.DATA` und den Namen der Quellspalte. Sobald ein Feld zum Datenbereich hinzugefügt wurde, stellt die API es über die Sammlung `PivotTable.getDataFields()` bereit. Die Felder werden dabei in der Reihenfolge aufgeführt, in der sie hinzugefügt wurden. Standardmäßig wird eine numerische Quellspalte mit `ConsolidationFunction.SUM` aggregiert; für nicht numerische Spalten wird standardmäßig `COUNT` verwendet.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## Ändern der Zusammenfassungsfunktion
Sobald sich ein Feld im Datenbereich befindet, stellt Aspose.Cells es über das `PivotField`-Objekt in der Sammlung `PivotTable.getDataFields()` bereit. Jedes `PivotField` besitzt eine `Function`-Einstellung vom Typ `ConsolidationFunction`. Sie wird mit `getFunction()` gelesen und mit `setFunction(...)` geschrieben und steuert die Aggregatfunktion, die auf die zugrunde liegenden Werte des Felds angewendet wird. `ConsolidationFunction` ist ein Enum mit den Mitgliedern `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` und `VARP`. Die ersten sechs decken die überwiegende Mehrheit der Anwendungsfälle in der Praxis ab, während die letzten vier statistische Aggregate für die Varianzanalyse nützlich sind.

{{% alert color="primary" %}}
Das Ändern von `Function` wirkt sich nur auf die Aggregatfunktion aus; die Quellspalte und die Zeilen- und Spaltenstruktur der PivotTable werden nicht verändert. Um die Aggregatfunktion eines vorhandenen Datenfelds zu ändern, rufen Sie `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)` und anschließend `pivotTable.calculateData()` auf, um die PivotTable neu zu rendern.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.COUNT);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## Wertfelder auf die Zeilen- oder Spaltenachse abbilden
Wenn eine PivotTable zwei oder mehr Datenfelder enthält, stellt Aspose.Cells ein zusätzliches virtuelles Feld mit dem Namen `PivotTable.getValuesField()` bereit. Dieses virtuelle Feld stellt das Aggregat jedes Datenfelds dar, das im Datenbereich liegt. Sie können es als Basis-Pivotfeld in den Zeilen- oder Spaltenbereich ziehen und so mehrere Kennzahlen nebeneinander anordnen.

{{% alert color="primary" %}}
`PivotTable.getValuesField()` funktioniert nicht, wenn keine oder nur ein Wertfeld vorhanden ist.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.COUNT);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="nodejs-java" >}}