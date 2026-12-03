---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable automatisch nach Bezeichnungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte sortieren und wie Sie die automatischen Sortiereinstellungen mit Aspose.Cells for Java zurücklesen.
keywords: Aspose.Cells, Java, PivotTable, automatische Sortierung, PivotField, sortBy, SortOrder, SortSetting, Gesamtsumme, Excel-PivotTable
type: docs
weight: 110
url: /de/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.sortBy` automatisch sortieren. Diese Methoden entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `PivotField.sortBy(SortOrder)` sortiert die Elemente nach ihren Anzeigebeschriftungen und entspricht damit der Sortierung nach Bezeichnungen.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `null` als Argument `cellName`, um die Elemente nach den Gesamtsummen zu ordnen, oder übergeben Sie den Namen einer Zelle innerhalb einer Wertespalte oder Wertzeile, um die Elemente ausschließlich nach der ausgewählten Spalte oder Zeile zu ordnen.
- `PivotField.getSortSetting()` liest die angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte die Elemente ordnen. `0` verweist somit auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` stellt `ASCENDING`, `DESCENDING` und `NATURAL` bereit, wobei `NATURAL` die Elemente in ihrer Quellreihenfolge belässt.
Nachdem eine Sortierung angewendet wurde, rufen Sie `PivotTable.calculateData()` auf, damit der dargestellte PivotTable-Bereich die neue Elementreihenfolge widerspiegelt. Die Sammlung `PivotField.getPivotItems()` des Feldes selbst behält die Quellreihenfolge; nur die dargestellten Zeilen und Spalten werden neu angeordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs aus.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` und `PivotField.getNonAutoSortDefault()` sind als veraltet markiert. Auch die Überladung `sortBy(SortOrder, int)` mit zwei Argumenten und die Überladung `sortBy(SortOrder, int, PivotLineType, String)` mit vier Argumenten sind veraltet. Verwenden Sie stattdessen die Methoden `sortBy` mit einem beziehungsweise drei Argumenten zusammen mit `PivotField.getSortSetting()`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in der Quellreihenfolge auflistet, ist schwer übersichtlich. Die Sortierung des Zeilenfelds alphabetisch nach Bezeichnungen erzeugt eine stabile, vorhersehbare Reihenfolge.
- Ein Vertriebsbericht lässt sich am besten lesen, wenn die leistungsstärksten Einheiten zuerst erscheinen. Die absteigende Sortierung eines Zeilenfelds nach den Gesamtsummen eines Datenfelds bringt die höchste Summe an den Anfang.
- Wenn eine PivotTable ein Feld in den Spaltenbereich stellt, bezieht sich die relevante Rangfolge häufig nur auf eine Zeile, etwa auf die Zahlen eines einzelnen Quartals oder einer einzelnen Region. Die Sortierung nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte statt nach den Gesamtsummen.
- Ein Workflow, der gespeicherte Arbeitsmappen erneut öffnet, kann über `PivotField.getSortSetting()` eine vorhandene Konfiguration der automatischen Sortierung überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.sortBy(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Anzeigebeschriftungen. Wird die Methode auf ein Zeilenfeld angewendet, werden die Zeilenbeschriftungen nach dem Aufruf von `PivotTable.calculateData()` in aufsteigender alphabetischer Reihenfolge angezeigt.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Im Beispiel ist die Spalte `sales` das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Bezeichnungen zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.getPivotTables().add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` unmittelbar.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der PivotTable-Bereich vorhanden ist.
4. Rufen Sie `regionField.sortBy(SortOrder.ASCENDING)` für das Zeilenfeld auf.
5. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die dargestellten Zeilen ändern sich von der Quellreihenfolge `West`, `East`, `North` zu der unten gezeigten alphabetischen Reihenfolge.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Wenn das Feld bereits eine wertbasierte Konfiguration der automatischen Sortierung enthält, ändert der Aufruf `sortBy(SortOrder)` mit einem Argument nur die Sortierrichtung dieser Konfiguration; er schaltet das Feld nicht auf die Sortierung nach Bezeichnungen zurück. Prüfen Sie `PivotField.getSortSetting().getIsSortByLabels()`, um festzustellen, welcher Modus aktiv ist.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ordnet die Elemente eines Pivot-Felds nach den Werten eines Datenfelds anstatt nach ihren Anzeigebeschriftungen. Wenn `cellName` `null` ist, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` bezeichneten Datenfelds geordnet.
Die Beispieldaten ergeben folgende Gesamtsummen für die Regionen: `West` mit `60`, `East` mit `70` und `North` mit `80`. Eine absteigende Sortierung nach Gesamtsummen bringt daher `North` an den Anfang.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einziges Datenfeld.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.sortBy(SortOrder.DESCENDING, 0, null)` auf, damit das Datenfeld mit Index `0` die Regionen anhand ihrer Gesamtsummen ordnet.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die dargestellten Zeilen ändern sich von `West`, `East`, `North` zu der unten gezeigten Rangfolge.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten ordnet die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle in dieser Spalte beziehungsweise Zeile benennt. Für ein Zeilenfeld kann jede Zelle der Wertspalte verwendet werden, unabhängig davon, ob es sich um eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Spaltenüberschriftszelle handelt, da Aspose.Cells anhand der Zelle die zugehörige Spalte ermittelt; für ein Spaltenfeld gilt Entsprechendes für eine Wertzeile. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertspalten, etwa eine Zeilenbeschriftungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, löst `IllegalArgumentException` aus.
Das Beispiel ordnet `quarter` nun dem Spaltenbereich zu. Die dargestellte PivotTable beginnt bei der Zelle `E2`; daher befinden sich die Quartalsüberschriften in Zeile `3`, die Regionszeilen belegen die Zeilen `4` bis `6`, und die Gesamtsummenzeile ist Zeile `7`. Die Spalte `G` enthält die `Q2`-Werte. Daher ist `G7` die Gesamtsummenzelle der Spalte `Q2`.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.calculateData()` einmal auf, damit der PivotTable-Bereich vorhanden ist.
3. Rufen Sie `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` auf, damit die Regionen nach den Werten der Spalte `Q2` geordnet werden.
4. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte betragen `60` für `East`, `50` für `North` und `20` für `West`. Eine absteigende Sortierung führt daher zu der unten gezeigten Reihenfolge.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Ein Spaltenfeld wird genauso sortiert; dabei bezeichnet die ausgewählte Zelle eine Zeile. Die Gesamtsummenspalte ist die Spalte `H`, und die Zeile `West` ist Zeile `4`; daher ist `H4` die Gesamtsummenzelle der Zeile `West`. In der Zeile `West` liegen die Werte `Q1` mit `40` und `Q2` mit `20`; eine absteigende Sortierung nach dieser Zeile stellt daher `Q1` vor `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.getSortSetting()` gibt die derzeit auf das Feld angewendete Konfiguration der automatischen Sortierung als `PivotFieldSortSetting`-Objekt zurück. Die darin enthaltenen Member geben an, wie das Feld sortiert wird:
- `getSortType()` gibt die `SortOrder`-Richtung zurück, beispielsweise `ASCENDING` oder `DESCENDING`. Bei einem neuen Feld wird `NATURAL` zurückgegeben, wodurch die Elemente in ihrer Quellreihenfolge bleiben.
- `isSortByLabels()` gibt `true` zurück, wenn die Elemente nach ihren Anzeigebeschriftungen sortiert werden.
- `getSortBy()` gibt den nullbasierten Index des Datenfelds zurück, dessen Werte die Elemente ordnen, oder `-1`, wenn das Feld nach Bezeichnungen sortiert.
- `getCell()` gibt den Namen der Zelle zurück, die die ausgewählte Wertspalte oder Wertzeile bezeichnet, oder `null` für Sortierungen nach Bezeichnungen und Gesamtsummen.
- `getLineTypeSortedBy()` gibt `GRAND_TOTAL` zurück, wenn die Elemente nach Gesamtsummen geordnet werden, und `REGULAR`, wenn sie nach einer ausgewählten Zeile oder Spalte geordnet werden. Eine Sortierung nach Bezeichnungen meldet ebenfalls `GRAND_TOTAL`; daher unterscheidet `getIsSortByLabels()` die beiden Modi.
- `isSimpleSort()` gibt für ein neues Feld `true` zurück und bleibt auch nach Anwendung der Methoden `sortBy` `true`.
Unter Java geben Getter, die Enum-Werte zurückgeben, die zugrunde liegenden ganzzahligen Konstanten zurück: `SortOrder.ASCENDING` ist `0`, `DESCENDING` ist `1`, `NATURAL` ist `2`, und `PivotLineType.REGULAR` ist `0`, `SUBTOTAL` ist `1`, `GRAND_TOTAL` ist `2`. Die im folgenden Beispiel ausgegebenen Zahlen entsprechen diesen Konstanten.
Die Konfiguration ist Bestandteil der PivotTable und bleibt erhalten, wenn die Arbeitsmappe gespeichert und erneut geladen wird.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/java/discrete-group-pivot-fields/)
- [Top 10 in PivotTable anzeigen oder filtern](/cells/de/java/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}