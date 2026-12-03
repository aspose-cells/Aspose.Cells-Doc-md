---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie mit Aspose.Cells for Node.js via Java Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Drilldown-Schaltflächen zum Erweitern und Reduzieren steuern.
keywords: Aspose.Cells, Node.js via Java, PivotTable, erweitern, reduzieren, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, Excel-PivotTable
type: docs
weight: 100
url: /de/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld werden unter jedem Kategorieelement die zugehörigen Produktelemente angezeigt.
Aspose.Cells bietet drei getrennte Steuerelemente für die Verwaltung dieser Gliederung:
- `PivotItem.setDetailHidden(Boolean)` steuert den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` steuern die Details aller Elemente eines Felds.
- `PivotTable.setShowDrill(Boolean)` steuert, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Zeilenbeschriftungsbereich angezeigt werden.
Der Zustand der Elemente und die Sichtbarkeit der Schaltflächen sind voneinander unabhängig. Der Aufruf von `pivotTable.setShowDrill(false)` blendet die Drilldown-Schaltflächen aus, erweitert oder reduziert jedoch keine Pivot-Elemente.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sind Methoden ohne Parameter und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die zwei oder mehr Felder im Zeilenbereich enthält, beispielsweise `category` und `product`, zeigt in jedem äußeren Kategorieelement die zugehörigen inneren Produktelemente an.
- Große Gliederungen können schwer zu überblicken sein. Durch das Reduzieren ausgewählter Elemente entsteht ein Bericht, der zunächst eine Zusammenfassung zeigt und Benutzern ermöglicht, die relevanten Elemente bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.setDetailHidden(Boolean)`, auf Feldebene durch `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sowie die Sichtbarkeit der Drilldown-Schaltflächen durch `PivotTable.setShowDrill(Boolean)`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.setDetailHidden(Boolean)` steuert, ob die Details eines einzelnen Pivot-Elements ausgeblendet sind. Übergeben Sie `true`, um ein Element zu reduzieren und die vom inneren Zeilenfeld beigesteuerten Zeilen auszublenden. Übergeben Sie `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Die Beispielgliederung verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das Element `fruit` über die Methode `get()` der `PivotItemCollection` mit einem Zeichenkettenargument ab, beispielsweise mit `field.getPivotItems().get("fruit")`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.getPivotTables().add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst zum Zeilenbereich und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder der PivotTable ab.
4. Rufen Sie `field.getPivotItems().get("fruit").setDetailHidden(true)` auf, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.calculateData()` auf, um das angezeigte Layout der PivotTable zu aktualisieren.
6. Rufen Sie `field.getPivotItems().get("fruit").isDetailHidden()` erneut auf und überprüfen Sie, dass der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe mit `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
Um dasselbe Element später zu erweitern, rufen Sie `setDetailHidden(false)` für das Element auf und anschließend erneut `pivotTable.calculateData()`.
Das erwartete Layout vor dem Reduzieren von `fruit` lautet:
- `fruit` hat eine Zwischensumme von `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat eine Zwischensumme von `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nachdem nur `fruit` reduziert wurde:
- Die Zeilen unter `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`; `carrot` wird mit `20` und `potato` mit `40` angezeigt.
- `Grand Total` bleibt bei `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.hideAllDetails()` reduziert alle Elemente des ausgewählten Felds, während `PivotField.showAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie den Vorgang auf das äußere Feld `category` an, damit die Details des inneren Felds `product` unterhalb jeder Kategorie reduziert bzw. erweitert werden. Rufen Sie nach jedem Vorgang `pivotTable.calculateData()` auf, um das angezeigte Layout zu aktualisieren.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder ab.
3. Rufen Sie `categoryField.hideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Überprüfen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` verbleiben.
6. Rufen Sie `categoryField.showAllDetails()` ohne Argumente auf.
7. Rufen Sie `pivotTable.calculateData()` erneut auf.
8. Überprüfen Sie, dass die vollständige Gliederung wiederhergestellt wurde.
9. Speichern Sie die Arbeitsmappe mit `workbook.save("outputExpandCollapsePivotField.xlsx")`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.getShowDrill()` und `PivotTable.setShowDrill(Boolean)` greifen auf eine einfache boolesche Eigenschaft zu, deren Standardwert `true` ist. Die Eigenschaft entspricht der Excel-Option **Schaltflächen zum Erweitern und Reduzieren anzeigen** in den PivotTable-Optionen.
Rufen Sie `pivotTable.setShowDrill(false)` auf, um die Drilldown-Schaltflächen `+` und `-` neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Die Sichtbarkeit der Schaltflächen wird ausschließlich durch die Einstellung `getShowDrill()` gesteuert. Sie hat keinen Einfluss darauf, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie diese Einstellung nicht mit `getEnableDrilldown()` und `setEnableDrilldown(Boolean)`, die das Drilldown per Doppelklick zu den Quellzeilen steuern und nicht die Anzeige der Steuerelemente zum Erweitern der Gliederung.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und die Beibehaltung der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Überprüfen Sie, dass `pivotTable.getShowDrill()` für die neue PivotTable `true` zurückgibt.
3. Rufen Sie `pivotTable.setShowDrill(false)` auf, ohne die Einstellung `EnableDrilldown` zu ändern.
4. Rufen Sie `pivotTable.calculateData()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe mit `workbook.save("outputShowDrillButtons.xlsx")`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, prüfen Sie die erste PivotTable im ersten Arbeitsblatt und vergewissern Sie sich, dass `getShowDrill()` `false` zurückgibt.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren bestehenden Ein-/Ausklappzustand. Da im Beispiel keine Elemente explizit reduziert werden, bleibt die Gliederung standardmäßig erweitert.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-java/discrete-group-pivot-fields/)
- [Top 10 in PivotTable anzeigen oder filtern](/cells/de/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}