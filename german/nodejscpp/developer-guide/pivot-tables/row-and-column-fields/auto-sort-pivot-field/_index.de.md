---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable automatisch nach Beschriftungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte sortieren und wie Sie die Einstellungen für die automatische Sortierung mithilfe von Aspose.Cells for Node.js via C++ abrufen.
keywords: Aspose.Cells, Node.js via C++, PivotTable, automatische Sortierung, PivotField, sortBy, SortOrder, PivotFieldSortSetting, Gesamtsumme, JavaScript, Excel-PivotTable
type: docs
weight: 110
url: /de/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.sortBy` automatisch sortieren. Diese Methoden entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `PivotField.sortBy(SortOrder)` sortiert die Elemente nach ihren Beschriftungen, also nach der Beschriftungssortierung.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `null` als Argument `cellName`, um die Elemente nach den Gesamtsummen zu sortieren, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertespalte oder Wertzeile, um sie nur nach der ausgewählten Spalte oder Zeile zu sortieren.
- `PivotField.getSortSetting()` liest die angewendete Konfiguration für die automatische Sortierung als Objekt `PivotFieldSortSetting` zurück.
Das Argument `fieldSortedBy` ist der Index auf Basis null des Datenfelds, dessen Werte für die Sortierreihenfolge der Elemente maßgeblich sind. Dabei verweist `0` auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` stellt `Ascending`, `Descending` und `Natural` bereit, wobei `Natural` die Elemente in ihrer Quellreihenfolge belässt.
Nach dem Anwenden einer Sortierung rufen Sie `pivotTable.calculateData()` auf, damit der dargestellte Bereich der PivotTable die neue Elementreihenfolge widerspiegelt. Die Sammlung `pivotField.getPivotItems()` des Feldes selbst behält die Quellreihenfolge; nur die dargestellten Zeilen und Spalten werden neu geordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField` und `PivotField.nonAutoSortDefault` sind veraltet. Auch die Überladung `sortBy(SortOrder, number)` mit zwei Argumenten und die Überladung `sortBy(SortOrder, number, PivotLineType, string)` mit vier Argumenten sind veraltet. Verwenden Sie stattdessen die `sortBy`-Methoden mit einem bzw. drei Argumenten zusammen mit `PivotField.getSortSetting()`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in der Quellreihenfolge auflistet, lässt sich schwer überblicken. Das alphabetische Sortieren des Zeilenfelds nach Beschriftungen erzeugt eine stabile, vorhersehbare Reihenfolge.
- Ein Vertriebsbericht ist am aussagekräftigsten, wenn die höchsten Werte zuerst erscheinen. Das absteigende Sortieren eines Zeilenfelds nach den Gesamtsummen eines Datenfelds platziert die höchste Gesamtsumme oben.
- Wenn eine PivotTable ein Feld in den Spaltenbereich einfügt, bezieht sich die relevante Rangfolge häufig nur auf eine Zeile, etwa auf die Werte eines einzelnen Quartals oder einer einzelnen Region. Das Sortieren nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte und nicht nach den Gesamtsummen.
- Ein Arbeitsablauf, der gespeicherte Arbeitsmappen erneut öffnet, kann eine vorhandene Konfiguration für die automatische Sortierung über `PivotField.getSortSetting()` überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.sortBy(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Wenn dies auf ein Zeilenfeld angewendet wird, erscheinen die Zeilenbeschriftungen nach dem Aufruf von `pivotTable.calculateData()` in aufsteigender alphabetischer Reihenfolge.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Beschriftungen zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.getPivotTables().add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der Inhalt der PivotTable berechnet ist.
4. Rufen Sie `regionField.sortBy(SortOrder.Ascending)` für das Zeilenfeld auf.
5. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
6. Speichern Sie die Arbeitsmappe unter `outputAutoSortByLabel.xlsx`.
Die dargestellten Zeilen ändern sich von der Quellreihenfolge `West`, `East`, `North` in die nachstehende alphabetische Reihenfolge.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Wenn für das Feld bereits eine wertbasierte Konfiguration für die automatische Sortierung vorhanden ist, ändert der Aufruf `PivotField.sortBy(SortOrder)` mit einem Argument nur die Richtung dieser Konfiguration; er stellt das Feld nicht wieder auf Beschriftungssortierung um. Prüfen Sie mit `PivotField.getSortSetting().getIsSortByLabels()`, um den aktiven Modus zu bestätigen.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` ordnet die Elemente eines Pivot-Felds nach den Werten eines Datenfelds und nicht nach ihren Beschriftungen. Wenn `cellName` `null` ist, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` bezeichneten Datenfelds eingeordnet.
Für die Regionen ergeben sich aus den Beispieldaten die Gesamtsummen `West` mit `60`, `East` mit `70` und `North` mit `80`. Eine absteigende Sortierung nach Gesamtsummen platziert daher `North` oben.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einziges Datenfeld.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der Inhalt der PivotTable berechnet ist.
3. Rufen Sie `regionField.sortBy(SortOrder.Descending, 0, null)` auf, damit das Datenfeld mit Index `0` die Regionen nach ihren Gesamtsummen einordnet.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe unter `outputAutoSortByGrandTotal.xlsx`.
Die dargestellten Zeilen ändern sich von `West`, `East`, `North` in die nachstehende Rangfolge.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten sortiert die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle innerhalb dieser Spalte oder Zeile benennt. Bei einem Zeilenfeld kann jede Zelle der Wertespalte verwendet werden, beispielsweise eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Spaltenüberschriftszelle, da Aspose.Cells die zugehörige Spalte anhand der Zelle ermittelt. Bei einem Spaltenfeld gilt Entsprechendes für eine Wertzeile. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertespalten, etwa eine Zeilenbeschriftungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, löst einen Bereichsfehler aus.
Im Beispiel wird `quarter` nun dem Spaltenbereich hinzugefügt. Der dargestellte Bereich der PivotTable beginnt bei der Zelle `E2`; daher befinden sich die Quartalsüberschriften in Zeile `3`, die Regionszeilen belegen die Zeilen `4` bis `6`, und die Gesamtsummenzeile ist Zeile `7`. Spalte `G` enthält die `Q2`-Werte, sodass `G7` die Gesamtsummenzelle der Spalte `Q2` ist.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der Inhalt der PivotTable berechnet ist.
3. Rufen Sie `regionField.sortBy(SortOrder.Descending, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` zu sortieren.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe unter `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte betragen `60` für `East`, `50` für `North` und `20` für `West`; eine absteigende Sortierung ergibt daher die nachstehende Reihenfolge.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Ein Spaltenfeld wird auf dieselbe Weise sortiert, mit dem Unterschied, dass die ausgewählte Zelle eine Zeile bezeichnet. Die Gesamtsummenspalte ist Spalte `H`, und die Zeile `West` ist Zeile `4`; daher ist `H4` die Gesamtsummenzelle der Zeile `West`. Die Zeile `West` enthält `Q1` mit `40` und `Q2` mit `20`, sodass eine absteigende Sortierung nach dieser Zeile `Q1` vor `Q2` anordnet.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Einstellungen der automatischen Sortierung abrufen**
Die Eigenschaft `sortSetting` eines Pivot-Felds, die auch über die Methode `getSortSetting()` abrufbar ist, gibt die aktuell auf das Feld angewendete Konfiguration für die automatische Sortierung als Objekt `PivotFieldSortSetting` zurück. Die Member des Objekts geben an, wie das Feld sortiert wird:
- `sortType` gibt die Sortierrichtung zurück: `0` für `Ascending`, `1` für `Descending` und `2` für `Natural`, wobei `Natural` die Elemente in ihrer Quellreihenfolge belässt. Ein neues Feld gibt `2` zurück.
- `isSortByLabels` gibt `true` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `sortBy` gibt den Index auf Basis null des Datenfelds zurück, dessen Werte die Sortierreihenfolge der Elemente bestimmen, oder `-1`, wenn das Feld nach Beschriftungen sortiert wird.
- `cell` gibt den Namen der Zelle zurück, die die ausgewählte Wertespalte oder Wertzeile bezeichnet, oder eine leere Zeichenkette (`""`) für Beschriftungs- und Gesamtsummensortierungen. Daher ergibt die Prüfung `cell == null` unten `false`.
- `lineTypeSortedBy` gibt `2` (`GrandTotal`) zurück, wenn die Elemente nach Gesamtsummen eingeordnet werden, und `0` (`Regular`), wenn sie nach einer ausgewählten Zeile oder Spalte eingeordnet werden. Auch eine Beschriftungssortierung gibt `2` zurück, daher unterscheidet `isSortByLabels` die Modi.
- `isSimpleSort` gibt für ein neues Feld `true` zurück und bleibt auch nach dem Anwenden der `sortBy`-Methoden `true`.
Die Konfiguration wird in der PivotTable gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-cpp/discrete-group-pivot-fields/)
- [Top 10 in einer PivotTable anzeigen oder filtern](/cells/de/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}