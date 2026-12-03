---
title: Pivot-Feld automatisch sortieren
linktitle: Pivot-Feld automatisch sortieren
description: Erfahren Sie, wie Sie ein Pivot-Feld in einer Excel-PivotTable automatisch nach Beschriftungen, nach den Gesamtsummen eines Datenfelds oder nach den Werten einer ausgewählten Zeile oder Spalte sortieren und wie Sie die Einstellungen der automatischen Sortierung mit Aspose.Cells for .NET zurücklesen.
keywords: Aspose.Cells, .NET, PivotTable, automatische Sortierung, PivotField, SortBy, SortOrder, SortSetting, Gesamtsumme, C#, Excel-PivotTable
type: docs
weight: 110
url: /de/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Standardmäßig behält ein Pivot-Feld seine Elemente in der Quellreihenfolge. Aspose.Cells kann die Elemente eines Pivot-Felds mithilfe der Methoden `PivotField.SortBy` automatisch sortieren. Diese Methoden entsprechen den **AutoSort**-Optionen einer Excel-PivotTable:
- `PivotField.SortBy(SortOrder)` sortiert die Elemente nach ihren Beschriftungen und entspricht damit der Sortierung nach Beschriftung.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` sortiert die Elemente nach den Werten eines Datenfelds. Übergeben Sie `null` als `cellName`-Argument, um die Elemente anhand der Gesamtsummen zu sortieren, oder übergeben Sie den Namen einer Zelle in einer Wertespalte oder Wertzeile, um sie ausschließlich nach der ausgewählten Spalte oder Zeile zu sortieren.
- `PivotField.SortSetting` liest die angewendete Konfiguration der automatischen Sortierung als Objekt `PivotFieldSortSetting` zurück.
Das Argument `fieldSortedBy` ist der nullbasierte Index des Datenfelds, dessen Werte zur Sortierung der Elemente herangezogen werden. `0` verweist dabei auf das erste Feld im Datenbereich und `1` auf das zweite. `SortOrder` bietet `Ascending`, `Descending` und `Natural`, wobei `Natural` dafür sorgt, dass die Elemente in ihrer Quellreihenfolge bleiben.
Nachdem eine Sortierung angewendet wurde, rufen Sie `PivotTable.CalculateData()` auf, damit der dargestellte Bereich der PivotTable die neue Elementreihenfolge widerspiegelt. Die `PivotItems`-Sammlung des Feldes selbst behält die Quellreihenfolge; nur die dargestellten Zeilen und Spalten werden neu geordnet. Aus diesem Grund lesen die folgenden Beispiele die dargestellten Zellen des PivotTable-Bereichs aus.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` und `PivotField.NonAutoSortDefault` sind als veraltet markiert. Die Überladung `SortBy(SortOrder, int)` mit zwei Argumenten und die Überladung `SortBy(SortOrder, int, PivotLineType, string)` mit vier Argumenten sind ebenfalls als veraltet markiert. Verwenden Sie stattdessen die Methoden `SortBy` mit einem beziehungsweise drei Argumenten in Verbindung mit `PivotField.SortSetting`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable, die Regionen in der Quellreihenfolge auflistet, ist schwer zu überblicken. Die alphabetische Sortierung des Zeilenfelds nach Beschriftung erzeugt eine stabile, vorhersehbare Reihenfolge.
- Ein Vertriebsbericht ist am besten lesbar, wenn die erfolgreichsten Einträge zuerst erscheinen. Die Sortierung eines Zeilenfelds in absteigender Reihenfolge nach den Gesamtsummen eines Datenfelds bringt die höchste Gesamtsumme an die Spitze.
- Wenn eine PivotTable ein Feld in den Spaltenbereich stellt, bezieht sich die relevante Rangfolge häufig nur auf eine einzelne Zeile, etwa auf die Werte eines Quartals oder einer Region. Die Sortierung nach einer ausgewählten Zeile oder Spalte ordnet die Elemente nach den Werten dieser speziellen Zeile oder Spalte und nicht nach den Gesamtsummen.
- Ein Arbeitsablauf, der gespeicherte Arbeitsmappen erneut öffnet, kann eine vorhandene Konfiguration der automatischen Sortierung über `PivotField.SortSetting` überprüfen, ohne eine Sortierung erneut anzuwenden.

## **Nach Beschriftung sortieren**
`PivotField.SortBy(SortOrder)` sortiert die Elemente eines Pivot-Felds nach ihren Beschriftungen. Wird dies auf ein Zeilenfeld angewendet, werden die Zeilenbeschriftungen nach dem Aufruf von `PivotTable.CalculateData()` in aufsteigender alphabetischer Reihenfolge angezeigt.
Die Beispieldaten enthalten drei Regionen in nicht alphabetischer Quellreihenfolge: `West`, `East` und `North`. Die Spalte `sales` ist das einzige Datenfeld.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Beschriftung zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `worksheet.PivotTables.Add("=A1:C7", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `region` zum Zeilenbereich und `sales` zum Datenbereich hinzu.
3. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der dargestellte Bereich der PivotTable vorhanden ist.
4. Rufen Sie für das Zeilenfeld `regionField.SortBy(SortOrder.Ascending)` auf.
5. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
6. Speichern Sie die Arbeitsmappe als `outputAutoSortByLabel.xlsx`.
Die Reihenfolge der dargestellten Zeilen ändert sich von `West`, `East`, `North` zu der nachstehenden alphabetischen Reihenfolge.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Wenn das Feld bereits eine wertbasierte Konfiguration der automatischen Sortierung aufweist, ändert der Aufruf `PivotField.SortBy(SortOrder)` lediglich deren Richtung. Er stellt das Feld nicht wieder auf die Sortierung nach Beschriftungen um. Prüfen Sie `PivotField.SortSetting.IsSortByLabels`, um den aktiven Modus zu bestätigen.
{{% /alert %}}

## **Nach Gesamtsummen eines Datenfelds sortieren**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` sortiert die Elemente eines Pivot-Felds anhand der Werte eines Datenfelds und nicht nach ihren Beschriftungen. Wenn `cellName` `null` ist, werden die Elemente nach den Gesamtsummen des durch `fieldSortedBy` angegebenen Datenfelds sortiert.
Die Beispieldaten ergeben die Gesamtsummen für die Regionen: `West` mit `60`, `East` mit `70` und `North` mit `80`. Eine absteigende Sortierung nach Gesamtsummen bringt `North` daher an die Spitze.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach Gesamtsummen zu sortieren:
1. Erstellen Sie erneut die Beispiel-PivotTable mit `region` im Zeilenbereich und `sales` als einzigem Datenfeld.
2. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der dargestellte Bereich der PivotTable vorhanden ist.
3. Rufen Sie `regionField.SortBy(SortOrder.Descending, 0, null)` auf, damit die Regionen anhand der Gesamtsummen des Datenfelds mit Index `0` sortiert werden.
4. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortByGrandTotal.xlsx`.
Die Reihenfolge der dargestellten Zeilen ändert sich von `West`, `East`, `North` zu der nachstehenden Rangfolge.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **Nach einer ausgewählten Zeile oder Spalte sortieren**
Dieselbe Überladung mit drei Argumenten sortiert die Elemente nach den Werten einer ausgewählten Spalte oder Zeile, wenn `cellName` eine Zelle in dieser Spalte oder Zeile benennt. Für ein Zeilenfeld kann jede Zelle der Wertespalte verwendet werden – eine Zelle im PivotTable-Körper, die Gesamtsummenzelle oder die Zelle mit der Spaltenüberschrift –, da Aspose.Cells die Zelle ihrer Spalte zuordnet. Für ein Spaltenfeld gilt Entsprechendes für eine Wertzeile. Die Beispiele verwenden die Gesamtsummenzelle. Eine Zelle außerhalb der Wertespalten, etwa eine Zeilenbeschriftungszelle oder eine Zelle außerhalb des PivotTable-Bereichs, löst `ArgumentOutOfRangeException` aus.
Das Beispiel ordnet `quarter` nun dem Spaltenbereich zu. Die dargestellte PivotTable beginnt bei der Zelle `E2`. Daher befinden sich die Quartalsüberschriften in Zeile `3`, die Regionszeilen in den Zeilen `4` bis `6` und die Gesamtsummenzeile in Zeile `7`. Spalte `G` enthält die `Q2`-Werte; daher ist `G7` die Gesamtsummenzelle der Spalte `Q2`.
Verwenden Sie die folgende Sequenz, um ein Zeilenfeld nach einer ausgewählten Spalte zu sortieren:
1. Erstellen Sie die Beispiel-PivotTable mit `region` im Zeilenbereich, `quarter` im Spaltenbereich und `sales` im Datenbereich.
2. Rufen Sie `pivotTable.CalculateData()` einmal auf, damit der dargestellte Bereich der PivotTable vorhanden ist.
3. Rufen Sie `regionField.SortBy(SortOrder.Descending, 0, "G7")` auf, um die Regionen nach den Werten der Spalte `Q2` zu sortieren.
4. Rufen Sie `pivotTable.CalculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus.
5. Speichern Sie die Arbeitsmappe als `outputAutoSortBySelectedColumn.xlsx`.
Die `Q2`-Werte lauten `East` mit `60`, `North` mit `50` und `West` mit `20`, sodass eine absteigende Sortierung die nachstehende Reihenfolge ergibt.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

Ein Spaltenfeld wird auf dieselbe Weise sortiert, wobei die ausgewählte Zelle eine Zeile bezeichnet. Die Gesamtsummenspalte ist Spalte `H`, und die Zeile `West` ist Zeile `4`; daher ist `H4` die Gesamtsummenzelle der Zeile `West`. Die Zeile `West` enthält `Q1` mit `40` und `Q2` mit `20`, sodass eine absteigende Sortierung nach dieser Zeile `Q1` vor `Q2` anordnet.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **Einstellungen der automatischen Sortierung abrufen**
`PivotField.SortSetting` gibt die aktuell auf das Feld angewendete Konfiguration der automatischen Sortierung als Objekt `PivotFieldSortSetting` zurück. Die folgenden Member geben an, wie das Feld sortiert wird:
- `SortType` gibt die `SortOrder`-Richtung zurück, etwa `Ascending` oder `Descending`. Ein neues Feld meldet `Natural`; dabei bleibt die Quellreihenfolge der Elemente erhalten.
- `IsSortByLabels` gibt `true` zurück, wenn die Elemente nach ihren Beschriftungen sortiert werden.
- `SortBy` gibt den nullbasierten Index des Datenfelds zurück, nach dessen Werten die Elemente sortiert werden, oder `-1`, wenn das Feld nach Beschriftungen sortiert ist.
- `Cell` gibt den Namen der Zelle zurück, die die ausgewählte Wertespalte oder Wertzeile kennzeichnet, oder `null` für Sortierungen nach Beschriftungen und Gesamtsummen.
- `LineTypeSortedBy` gibt `GrandTotal` zurück, wenn die Elemente nach Gesamtsummen sortiert werden, und `Regular`, wenn sie nach einer ausgewählten Zeile oder Spalte sortiert werden. Auch bei einer Sortierung nach Beschriftungen wird `GrandTotal` gemeldet; daher unterscheidet `IsSortByLabels` die beiden Modi.
- `IsSimpleSort` gibt für ein neues Feld `true` zurück. Dieser Wert bleibt auch nach Anwendung der Methoden `SortBy` `true`.
Die Konfiguration wird in der PivotTable gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/net/discrete-group-pivot-fields/)
- [Top 10 in einer PivotTable anzeigen oder filtern](/cells/de/net/top-10-show-or-filter-in-pivot-table/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}