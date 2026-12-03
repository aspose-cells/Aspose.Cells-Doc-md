---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable nach Beschriftungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte automatisch sortieren und wie Sie die Einstellungen der automatischen Sortierung mithilfe von Aspose.Cells for Node.js (über Java) zurücklesen.
keywords: Aspose.Cells, Node.js über Java, PivotTable, automatische Sortierung, PivotField, sortBy, SortOrder, getSortSetting, Gesamtsumme, JavaScript, Excel-PivotTable
type: docs
weight: 110
url: /de/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.sortBy` automatisch sortieren, die den Optionen **AutoSort** einer Excel-PivotTable entsprechen:
- `PivotField.sortBy(SortOrder)` sortiert die Elemente nach ihren Beschriftungen. Dies entspricht der Sortierung nach Beschriftungen.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `null` als Wert des Arguments `cellName`, um die Elemente nach Gesamtsummen zu ordnen, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertespalte oder Wertzeile, um sie ausschließlich nach den Werten der ausgewählten Spalte oder Zeile zu ordnen.
- `PivotField.getSortSetting()` liest die angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte die Rangfolge der Elemente bestimmen. `0` verweist auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` stellt `ASCENDING`, `DESCENDING` und `NATURAL` bereit, wobei `NATURAL` die Elemente in ihrer Quellreihenfolge belässt.
Nachdem eine Sortierung angewendet wurde, rufen Sie `pivotTable.calculateData()` auf, damit der angezeigte PivotTable-Bereich die neue Elementreihenfolge widerspiegelt. Die Sammlung `getPivotItems()` des Feldes selbst behält die Quellreihenfolge bei; nur die angezeigten Zeilen und Spalten werden neu geordnet. Daher lesen die folgenden Beispiele die angezeigten Zellen des PivotTable-Bereichs aus.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` und `PivotField.getNonAutoSortDefault()` sind veraltet. Die Überladung `sortBy(SortOrder, int)` mit zwei Argumenten und die Überladung `sortBy(SortOrder, int, PivotLineType, String)` mit vier Argumenten sind ebenfalls veraltet. Verwenden Sie stattdessen die Methoden `sortBy` mit einem beziehungsweise drei Argumenten zusammen mit `PivotField.getSortSetting()`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, in der Regionen in der Quellreihenfolge aufgeführt werden, ist schwer zu überblicken. Das alphabetische Sortieren des Zeilenfelds nach Beschriftungen erzeugt eine stabile und vorhersehbare Reihenfolge.
- Ein Verkaufsbericht ist am besten lesbar, wenn die leistungsstärksten Elemente zuerst erscheinen. Die absteigende Sortierung eines Zeilenfelds nach den Gesamtsummen eines Datenfelds bringt den höchsten Gesamtwert an die Spitze.
- Wenn ein Feld im Spaltenbereich einer PivotTable platziert wird, bezieht sich die relevante Rangfolge häufig nur auf eine Zeile, etwa auf die Zahlen eines einzelnen Quartals oder einer einzelnen Region. Beim Sortieren nach einer ausgewählten Zeile oder Spalte werden die Elemente nach den Werten dieser konkreten Zeile oder Spalte statt nach den Gesamtsummen geordnet.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann über `PivotField.getSortSetting()` eine vorhandene Konfiguration der automatischen Sortierung überprüfen, ohne die Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.sortBy(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Wird die Methode auf ein Zeilenfeld angewendet, erscheinen die Zeilenbeschriftungen nach dem Aufruf von `pivotTable.calculateData()` in aufsteigender alphabetischer Reihenfolge.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Beschriftungen zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.getPivotTables().add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie einmal `pivotTable.calculateData()` auf, damit der Inhalt der PivotTable verfügbar ist.
4. Rufen Sie für das Zeilenfeld `regionField.sortBy(SortOrder.ASCENDING)` auf.
5. Rufen Sie erneut `pivotTable.calculateData()` auf und lesen Sie die angezeigten Zeilenbeschriftungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die angezeigten Zeilen ändern sich von der Quellreihenfolge `West`, `East`, `North` zu der unten dargestellten alphabetischen Reihenfolge.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Wenn das Feld bereits eine wertbasierte Konfiguration für die automatische Sortierung enthält, ändert der Aufruf `sortBy(SortOrder)` mit einem Argument nur die Sortierrichtung dieser Konfiguration; er schaltet das Feld nicht auf die Sortierung nach Beschriftungen zurück. Prüfen Sie `PivotField.getSortSetting().getIsSortByLabels()`, um den aktiven Modus zu bestätigen.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sortiert die Elemente eines Pivot-Felds nach den Werten eines Datenfelds anstatt nach ihren Beschriftungen. Wenn `cellName` `null` ist, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` angegebenen Datenfelds geordnet.
Für die Regionen ergeben sich die Gesamtsummen `West` mit `60`, `East` mit `70` und `North` mit `80`. Eine absteigende Sortierung nach Gesamtsummen bringt daher `North` an die Spitze.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einziges Datenfeld.
2. Rufen Sie einmal `pivotTable.calculateData()` auf, damit der Inhalt der PivotTable verfügbar ist.
3. Rufen Sie `regionField.sortBy(SortOrder.DESCENDING, 0, null)` auf, damit die Regionen anhand der Gesamtsummen des Datenfelds mit Index `0` geordnet werden.
4. Rufen Sie erneut `pivotTable.calculateData()` auf und lesen Sie die angezeigten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die angezeigten Zeilen ändern sich von `West`, `East`, `North` zu der unten dargestellten Rangfolge.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Die gleiche Überladung mit drei Argumenten sortiert die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle innerhalb dieser Spalte oder Zeile benennt. Für ein Zeilenfeld kann jede Zelle der Wertespalte verwendet werden – unabhängig davon, ob es sich um eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Spaltenkopfzelle handelt –, da Aspose.Cells die Zelle der zugehörigen Spalte zuordnet. Für eine Wertzeile bei einem Spaltenfeld gilt Entsprechendes. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertespalten, etwa eine Zeilenbeschriftungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, löst `IllegalArgumentException` aus.
Die Beispiel-PivotTable verwendet nun `quarter` im Spaltenbereich. Der angezeigte PivotTable-Bereich beginnt bei der Zelle `E2`; die Quartalsüberschriften befinden sich somit in Zeile `3`, die Regionszeilen belegen die Zeilen `4` bis `6`, und die Gesamtsummenzeile ist Zeile `7`. Spalte `G` enthält die `Q2`-Werte, sodass `G7` die Gesamtsummenzelle der Spalte `Q2` ist.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie einmal `pivotTable.calculateData()` auf, damit der Inhalt der PivotTable verfügbar ist.
3. Rufen Sie `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` zu ordnen.
4. Rufen Sie erneut `pivotTable.calculateData()` auf und lesen Sie die angezeigten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte betragen `60` für `East`, `50` für `North` und `20` für `West`; eine absteigende Sortierung ergibt daher die unten dargestellte Reihenfolge.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Ein Spaltenfeld wird genauso sortiert, wobei die ausgewählte Zelle eine Zeile bezeichnet. Die Gesamtsummenspalte ist Spalte `H`, und die Zeile `West` befindet sich in Zeile `4`; daher ist `H4` die Gesamtsummenzelle der Zeile `West`. Die Zeile `West` enthält für `Q1` den Wert `40` und für `Q2` den Wert `20`. Eine absteigende Sortierung nach dieser Zeile ordnet daher `Q1` vor `Q2` ein.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.getSortSetting()` gibt die derzeit auf das Feld angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück. Die Methoden des Objekts geben an, wie das Feld sortiert wird:
- `getSortType()` gibt die Sortierrichtung zurück: `0` für `SortOrder.ASCENDING`, `1` für `SortOrder.DESCENDING` und `2` für `SortOrder.NATURAL`, wobei `NATURAL` die Elemente in ihrer Quellreihenfolge belässt. Bei einem neuen Feld gibt die Methode `2` zurück.
- `isSortByLabels()` gibt `true` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `getSortBy()` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Rangfolge der Elemente bestimmen, oder `-1`, wenn das Feld nach Beschriftungen sortiert.
- `getCell()` gibt den Namen der Zelle zurück, die die ausgewählte Wertespalte oder Wertzeile bezeichnet, oder `null` für Sortierungen nach Beschriftungen und Gesamtsummen.
- `getLineTypeSortedBy()` gibt `2` (`PivotLineType.GRAND_TOTAL`) zurück, wenn die Elemente nach Gesamtsummen geordnet werden, und `0` (`PivotLineType.REGULAR`), wenn sie nach einer ausgewählten Zeile oder Spalte geordnet werden. Eine Sortierung nach Beschriftungen meldet ebenfalls `2`; daher unterscheidet `isSortByLabels()` die Modi.
- `isSimpleSort()` gibt für ein neues Feld `true` zurück und bleibt nach der Anwendung der Methoden `sortBy` ebenfalls `true`.
Die Konfiguration wird zusammen mit der PivotTable gespeichert und bleibt nach dem Speichern und erneuten Laden der Arbeitsmappe erhalten.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-java/discrete-group-pivot-fields/)
- [Top 10 in PivotTable anzeigen oder filtern](/cells/de/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}