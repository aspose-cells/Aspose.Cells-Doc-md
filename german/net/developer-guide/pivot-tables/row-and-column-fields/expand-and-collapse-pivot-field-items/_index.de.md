---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Schaltflächen zum Erweitern und Reduzieren mit Aspose.Cells for .NET steuern.
keywords: Aspose.Cells, .NET, PivotTable, erweitern, reduzieren, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, Excel-PivotTable
type: docs
weight: 100
url: /de/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren `category`-Feld und einem inneren `product`-Feld werden unter jedem Kategorieelement die entsprechenden Produktelemente angezeigt.
Aspose.Cells bietet drei unabhängige Möglichkeiten, diese Gliederung zu verwalten:
- `PivotItem.IsDetailHidden` steuert den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` steuern die Anzeige der Details aller Elemente eines Felds.
- `PivotTable.ShowDrill` steuert, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Bereich der Zeilenbeschriftungen angezeigt werden.
Der Erweiterungsstatus der Elemente und die Sichtbarkeit der Schaltflächen sind voneinander unabhängig. Wenn Sie `ShowDrill` auf `false` setzen, werden die Schaltflächen ausgeblendet; der Erweiterungsstatus der Pivot-Elemente ändert sich jedoch nicht.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` sind parameterlose Methoden und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable mit zwei oder mehr Feldern im Zeilenbereich, beispielsweise `category` und `product`, zeigt jedes äußere Kategorieelement zusammen mit den darunter liegenden inneren Produktelementen an.
- Große Gliederungen können schwer zu überblicken sein. Das Reduzieren ausgewählter Elemente erzeugt einen Bericht, in dem die Zusammenfassung im Vordergrund steht, und ermöglicht es Benutzern, die relevanten Elemente bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.IsDetailHidden`, die feldweite Steuerung durch `PivotField.ShowAllDetails()` und `PivotField.HideAllDetails()` sowie die Steuerung der Sichtbarkeit der Schaltflächen durch `PivotTable.ShowDrill`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.IsDetailHidden` ist eine boolesche Eigenschaft, deren Wert Sie festlegen können. Setzen Sie den Wert auf `true`, um ein Element zu reduzieren und die durch das innere Zeilenfeld hinzugefügten Zeilen auszublenden. Setzen Sie den Wert auf `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Die Beispielgliederung verwendet `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld. Rufen Sie das Element `fruit` über den Zeichenkettenindexer der `PivotItemCollection` ab, beispielsweise `field.PivotItems["fruit"]`.
Verwenden Sie die folgende Sequenz, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.PivotTables.Add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst zum Zeilenbereich und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField`-Objekt für `category` aus der Zeilenfeldsammlung der PivotTable ab.
4. Setzen Sie `field.PivotItems["fruit"].IsDetailHidden` auf `true`, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.CalculateData()` auf, um das dargestellte Layout der PivotTable neu zu berechnen.
6. Lesen Sie `field.PivotItems["fruit"].IsDetailHidden` erneut aus und überprüfen Sie, ob der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Um dasselbe Element später zu erweitern, setzen Sie seine Eigenschaft `IsDetailHidden` auf `false` und rufen Sie erneut `pivotTable.CalculateData()` auf.
Das erwartete Layout vor dem Reduzieren von `fruit` lautet:
- `fruit` hat die Zwischensumme `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat die Zwischensumme `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nachdem nur `fruit` reduziert wurde:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60` sowie `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` bleibt bei `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.HideAllDetails()` reduziert alle Elemente im ausgewählten Feld, während `PivotField.ShowAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden werden ohne Argumente aufgerufen.
Wenden Sie den Vorgang auf das äußere `category`-Feld an, damit die Details des inneren `product`-Felds unterhalb jeder Kategorie ebenfalls betroffen sind. Rufen Sie nach jedem Vorgang `pivotTable.CalculateData()` auf, um das dargestellte Layout neu zu berechnen.
Verwenden Sie die folgende Sequenz, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Rufen Sie das `PivotField`-Objekt für `category` aus der Zeilenfeldsammlung der PivotTable ab.
3. Rufen Sie `categoryField.HideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.CalculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` angezeigt werden.
6. Rufen Sie `categoryField.ShowAllDetails()` ohne Argumente auf.
7. Rufen Sie erneut `pivotTable.CalculateData()` auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt ist.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.ShowDrill` ist eine einfache boolesche Eigenschaft mit dem Standardwert `true`. Sie entspricht der Option **Schaltflächen zum Erweitern und Reduzieren anzeigen** in den PivotTable-Optionen.
Setzen Sie `ShowDrill` auf `false`, um die Schaltflächen `+` und `-` zum Erweitern und Reduzieren neben den Zeilenbeschriftungen auszublenden. Die Eigenschaft wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt nach dem Speichern und erneuten Laden der Arbeitsmappe erhalten.
`ShowDrill` steuert ausschließlich die Sichtbarkeit der Schaltflächen. Die Eigenschaft ändert nicht, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie sie nicht mit `EnableDrilldown`: `EnableDrilldown` steuert den Drilldown durch Doppelklick zu den Quellzeilen und nicht die Anzeige der Schaltflächen zum Erweitern und Reduzieren der Gliederung.
Verwenden Sie die folgende Sequenz, um die Schaltflächen auszublenden und zu überprüfen, ob die Einstellung gespeichert wurde:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und `amount` im Datenbereich.
2. Bestätigen Sie, dass der Wert `ShowDrill` der neuen PivotTable `true` ist.
3. Setzen Sie `pivotTable.ShowDrill` auf `false`, ohne `EnableDrilldown` zu ändern.
4. Rufen Sie `pivotTable.CalculateData()` auf, um das Layout der PivotTable neu zu berechnen.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, überprüfen Sie die erste PivotTable im ersten Arbeitsblatt und stellen Sie sicher, dass `ShowDrill` weiterhin `false` ist.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren vorhandenen Erweiterungsstatus. Da das Beispiel keine Elemente ausdrücklich reduziert, bleibt die standardmäßig erweiterte Gliederung erweitert.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/net/discrete-group-pivot-fields/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/net/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}