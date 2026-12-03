---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Drill-Schaltflächen zum Erweitern und Reduzieren mit Aspose.Cells for Node.js via C++ steuern.
keywords: Aspose.Cells, Node.js via C++, PivotTable, erweitern, reduzieren, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel-PivotTable
type: docs
weight: 100
url: /de/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld enthält jedes Kategorieelement die zugehörigen Produktelemente darunter.
Aspose.Cells bietet drei separate Steuerungsmöglichkeiten zur Verwaltung dieser Gliederung:
- `PivotItem.isDetailHidden` und `PivotItem.setIsDetailHidden(value)` steuern den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` steuern die Details aller Elemente eines Felds.
- `PivotTable.getShowDrill()` und `PivotTable.setShowDrill(value)` steuern, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Bereich der Zeilenbeschriftungen angezeigt werden.
Der Zustand der Elemente und die Sichtbarkeit der Schaltflächen sind voneinander unabhängig. Der Aufruf von `pivotTable.setShowDrill(false)` blendet die Drill-Schaltflächen aus, verändert jedoch nicht den Zustand der Pivot-Elemente.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sind parameterlose Methoden und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die zwei oder mehr Felder im Zeilenbereich enthält, etwa `category` und `product`, zeigt jedes äußere Kategorieelement mit den zugehörigen inneren Produktelementen darunter.
- Große Gliederungen können schwer zu überblicken sein. Das Reduzieren ausgewählter Elemente erzeugt einen Bericht, der zunächst Zusammenfassungen in den Vordergrund stellt, und ermöglicht es Benutzern, die relevanten Elemente bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.isDetailHidden` und `PivotItem.setIsDetailHidden(value)`, die Steuerung auf Feldebene durch `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sowie die Sichtbarkeit der Drill-Schaltflächen durch `PivotTable.getShowDrill()` und `PivotTable.setShowDrill(value)`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.isDetailHidden` und `PivotItem.setIsDetailHidden(value)` bieten Zugriff auf den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements. Setzen Sie den Wert auf `true`, um ein Element zu reduzieren und die durch das innere Zeilenfeld hinzugefügten Zeilen auszublenden. Setzen Sie ihn auf `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Das Beispiel verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das Element `fruit` mithilfe des Zeichenkettenzugriffs der `PivotItemCollection` ab, beispielsweise `field.getPivotItems().get("fruit")`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.getPivotTables().add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst zum Zeilenbereich und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus `pivotTable.getRowFields()` ab.
4. Rufen Sie `field.getPivotItems().get("fruit").setIsDetailHidden(true)` auf, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.calculateData()` auf, um das dargestellte Layout der PivotTable zu aktualisieren.
6. Lesen Sie `field.getPivotItems().get("fruit").isDetailHidden` erneut aus und überprüfen Sie, dass der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe unter `outputExpandCollapsePivotItem.xlsx`.
Um dasselbe Element später zu erweitern, rufen Sie `field.getPivotItems().get("fruit").setIsDetailHidden(false)` und anschließend erneut `pivotTable.calculateData()` auf.
Das erwartete Layout vor dem Reduzieren von `fruit` lautet:
- `fruit` hat eine Zwischensumme von `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat eine Zwischensumme von `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nachdem nur `fruit` reduziert wurde:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`; `carrot` zeigt `20` und `potato` zeigt `40`.
- `Grand Total` bleibt unverändert `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.hideAllDetails()` reduziert alle Elemente des ausgewählten Felds, während `PivotField.showAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie diesen Vorgang auf das äußere `category`-Feld an, sodass die Details des inneren `product`-Felds unterhalb jeder Kategorie ein- oder ausgeblendet werden. Rufen Sie nach jedem dieser Vorgänge `pivotTable.calculateData()` auf, um das dargestellte Layout zu aktualisieren.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus `pivotTable.getRowFields()` ab.
3. Rufen Sie `categoryField.hideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` angezeigt werden.
6. Rufen Sie `categoryField.showAllDetails()` ohne Argumente auf.
7. Rufen Sie `pivotTable.calculateData()` erneut auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt ist.
9. Speichern Sie die Arbeitsmappe unter `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.getShowDrill()` gibt einen booleschen Wert zurück, der standardmäßig `true` ist, und `PivotTable.setShowDrill(value)` ändert diesen Wert. Diese Einstellung entspricht der Option **Schaltflächen zum Erweitern und Reduzieren anzeigen** in den PivotTable-Optionen.
Rufen Sie `pivotTable.setShowDrill(false)` auf, um die Drill-Schaltflächen `+` und `-` neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Die Einstellung zur Anzeige der Drill-Schaltflächen steuert ausschließlich deren Sichtbarkeit. Sie ändert nicht, ob Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie sie nicht mit `PivotTable.getEnableDrilldown()` und `PivotTable.setEnableDrilldown(value)`, die das Drilldown per Doppelklick zu den Quellzeilen steuern und nicht die Anzeige der Steuerelemente zum Erweitern und Reduzieren der Gliederung.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und die Speicherung der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Überprüfen Sie, dass `pivotTable.getShowDrill()` bei der neuen PivotTable `true` zurückgibt.
3. Rufen Sie `pivotTable.setShowDrill(false)` auf, ohne den von `pivotTable.getEnableDrilldown()` zurückgegebenen Wert zu ändern.
4. Rufen Sie `pivotTable.calculateData()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe unter `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, rufen Sie die erste PivotTable auf dem ersten Arbeitsblatt ab und überprüfen Sie, dass `pivotTable.getShowDrill()` weiterhin `false` zurückgibt.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren bisherigen Zustand hinsichtlich Erweiterung und Reduzierung. Da im Beispiel keine Elemente ausdrücklich reduziert werden, bleibt die standardmäßig erweiterte Gliederung erweitert.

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
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-cpp/discrete-group-pivot-fields/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}