---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Manuelle Sortierung von PivotTable-Feldelementen in Aspose.Cells for .NET mittels relativer Verschiebungen, absoluter Positionen, Elementtausch und Verschiebungen innerhalb von übergeordneten Knoten.
keywords: Aspose.Cells, .NET, Pivot-Tabelle, Pivot-Feld, manuelle Sortierung, Pivot-Elemente, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /de/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines PivotTable-Feldes per Drag & Drop an jede beliebige Position zu verschieben. Die resultierende benutzerdefinierte Reihenfolge kann sowohl von der Reihenfolge der Quelldaten als auch von einer alphabetischen Reihenfolge abweichen.
Aspose.Cells for .NET 26.11 bietet mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge:
- `PivotItem.Move(int offset)` verschiebt ein Element nach oben oder unten um eine relative Anzahl von Positionen.
- `PivotItem.Position` erhält oder setzt die nullbasierte Position eines Elements innerhalb seines Feldes.
- `PivotItemCollection.SwapItem(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen aus.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind.
Auf die Feldelemente wird über die `PivotItems`-Sammlung des Feldes zugegriffen. Beispielsweise gibt `productField.PivotItems["cherry"]` das Element `cherry` des Feldes `product` zurück.
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Durch Ändern der Elementreihenfolge wird die Elementsammlung der PivotTable aktualisiert. Die dargestellten PivotTable-Zeilen zeigen die neue Reihenfolge an, nachdem `PivotTable.CalculateData()` aufgerufen wurde.

{{% alert color="primary" %}}
Die folgenden Member sind veraltet und dürfen für neuen Code nicht verwendet werden:
- `PivotItem.PositionInSameParentNode` ist veraltet. Verwenden Sie `PivotTable.MoveItem(PivotFieldType, string[], bool, int)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.Move(int offset, bool isSameParent)` ist veraltet. Verwenden Sie die aktuelle Ein-Argument-Überladung `PivotItem.Move(int)` für alle anderen Verschiebungen und `PivotTable.MoveItem(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.Index` ist veraltet. Verwenden Sie `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` ist veraltet. Verwenden Sie `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftlichen Reihenfolge wie **Hoch, Mittel, Niedrig** gelesen, die weder alphabetisch noch in der Reihenfolge der Quelldaten liegt.
- Ein Bericht muss einer festen Unternehmensreihenfolge folgen, beispielsweise Vertriebsgebieten oder Monaten in der Reihenfolge des Geschäftsjahres.
- Nur ein Element ist fehl am Platz, z. B. ein neues Element, das am Anfang oder Ende stehen soll, und das Verschieben dieses Elements ist effizienter als das Sortieren des gesamten Feldes.
- Zwei Felder sind im Zeilenbereich verschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer der äußeren Gruppen eine andere Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.Move(int offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Versatz verschiebt das Element nach oben.
- Ein positiver Versatz verschiebt das Element nach unten.
- Ein Versatz von `0` lässt das Element an seiner aktuellen Position.
- Wenn ein Versatz das Element über die erste oder letzte Position hinaus bewegen würde, bleibt das Element an dieser Grenze stehen, anstatt eine Ausnahme zu werfen.
Alle Beispiele verwenden die folgenden Quelldaten. Jedes Beispiel ist ein eigenständiges vollständiges Programm, das die Namespaces `System`, `Aspose.Cells` und `Aspose.Cells.Pivot` verwendet, die Quelldaten neu erstellt, seine eigene Arbeitsmappe und PivotTable erzeugt und nicht von einem anderen Beispiel abhängt.
| Zeile | Spalte A | Spalte B | Spalte C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Verwenden Sie die folgenden Schritte, um Elemente um einen relativen Versatz zu verschieben:
1. Erstellen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den gemeinsamen Beispieldaten.
2. Erstellen Sie eine PivotTable direkt, indem Sie das Ergebnis von `worksheet.PivotTables.Add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Verwenden Sie `AddFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und rufen Sie anschließend `PivotTable.CalculateData()` auf.
4. Rufen Sie das `product`-Feld über `pivotTable.RowFields[0]` ab.
5. Verschieben Sie `cherry` nach oben mit `productField.PivotItems["cherry"].Move(-4)`.
6. Verschieben Sie `banana` um zwei Positionen nach unten mit `productField.PivotItems["banana"].Move(2)`.
7. Rufen Sie erneut `PivotTable.CalculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen und `productField.PivotItems["banana"].Position` aus.
9. Speichern Sie die Arbeitsmappe als `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge ist `cherry apple carrot potato banana`. Die nullbasierte Position von `banana` ist `4`.

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Absolute Position eines Elements festlegen**
`PivotItem.Position` ist eine nullbasierte Integer-Eigenschaft (Lesen/Schreiben), die die Position eines Elements unter allen Elementen seines Feldes darstellt. Das Zuweisen einer Position verschiebt das Element an diese Position, und die Elemente zwischen der alten und neuen Position werden um eins verschoben.
Ein Wert unter `0` wird als erste Position behandelt. Ein Wert jenseits der letzten gültigen Position wird als letzte Position behandelt.
`PivotField.Items` listet die Elementbeschriftungen in ihrer aktuellen Reihenfolge auf. `PivotField.OriginalItems` bewahrt die Reihenfolge der Quelldaten, sodass die aktuelle und die ursprüngliche Sequenz verglichen werden können.
Verwenden Sie die folgenden Schritte, um absolute Elementpositionen festzulegen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten aus und erstellen Sie die PivotTable.
2. Verwenden Sie `AddFieldToArea`, um `product` zum Zeilenbereich und `amount` zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die PivotTable.
3. Rufen Sie das `product`-Feld und sein `cherry`-Element ab.
4. Lesen und geben Sie die Anfangsposition von `cherry` aus, die `4` ist.
5. Weisen Sie `cherry.Position = 0` zu.
6. Weisen Sie `productField.PivotItems["apple"].Position = 4` zu.
7. Rufen Sie `PivotTable.CalculateData()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellreihenfolge aus.
9. Geben Sie die finale Position von `cherry` aus.
10. Speichern Sie die Arbeitsmappe als `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge ist `cherry banana carrot potato apple`. Die ursprüngliche Quellreihenfolge bleibt `apple banana carrot potato cherry` und die finale Position von `cherry` ist `0`.

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **Zwei Elemente tauschen**
`PivotItemCollection.SwapItem(int index1, int index2)` tauscht zwei Elemente in einem Aufruf aus. Es ist die einzige Überladung von `SwapItem`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indexe der ursprünglichen Quelldaten. Ein Index außerhalb der Sammlung führt zu einer `ArgumentOutOfRangeException`. Wird derselbe Index zweimal angegeben, bleibt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um PivotTable-Elemente zu tauschen:
1. Erstellen Sie die Arbeitsmappe, füllen Sie die gemeinsamen Beispieldaten aus und erstellen Sie die PivotTable mit `product` im Zeilenbereich und `amount` im Datenbereich.
2. Berechnen Sie die PivotTable und erhalten Sie `productField.PivotItems` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4`.
4. Tauschen Sie die Positionen `1` und `3`.
5. Rufen Sie `PivotTable.CalculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe als `outputManualSortBySwap.xlsx`.
Die endgültige dargestellte Reihenfolge ist `cherry potato carrot banana apple`.

```csharp
using System;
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
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zum übergeordneten Element, das darüber angezeigt wird. `PivotItem.Move` und `PivotItem.Position` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Folglich kann ein relativer Versatz von `1` Elemente überspringen, die zu einem anderen Knoten gehören.
Verwenden Sie `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)`, um Elemente innerhalb eines übergeordneten Knotens zu ordnen:
- `region` identifiziert den Feldbereich und ist entweder `PivotFieldType.Row` oder `PivotFieldType.Column`.
- `nodes` ist der Pfad der Elementbeschriftungen vom äußeren Element bis zu dem zu verschiebenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert `cherry` im Knoten `fruit`.
- Ein Pfad, der nur eine Beschriftung enthält, adressiert ein Element des äußeren Feldes.
- Wenn `absolute` `true` ist, ist `offset` die Zielposition innerhalb des Knotens: `0` ist die erste Position, ein negativer Wert ist die letzte Position, und ein Wert jenseits des letzten Geschwisterelements bleibt an der letzten Position.
- Wenn `absolute` `false` ist, ist `offset` eine relative Anzahl von Positionen. Ein negativer Wert verschiebt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Versatz oder eine Zielposition jenseits des ersten oder letzten Geschwisterelements bleibt an dieser Grenze.
- Wenn der Pfad kein Element des angegebenen Feldes identifiziert, bleibt die Reihenfolge unverändert.
`PivotTable.MoveItem` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilenfeld-Knoten neu anzuordnen:
1. Erstellen Sie die Arbeitsmappe und füllen Sie die gemeinsamen Beispieldaten in `A1:C6` aus.
2. Erstellen Sie die PivotTable mit `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Verwenden Sie `AddFieldToArea`, um `category` und anschließend `product` zum Zeilenbereich hinzuzufügen, und fügen Sie `amount` zum Datenbereich hinzu.
4. Rufen Sie `PivotTable.CalculateData()` auf.
5. Verschieben Sie `cherry` in die erste Position innerhalb des Knotens `fruit` mit `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Verschieben Sie `potato` um eine Position nach oben innerhalb des Knotens `vegetable` mit `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Verschieben Sie den äußeren Knoten `vegetable` selbst an die Spitze mit `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Rufen Sie `PivotTable.CalculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe als `outputManualSortInNode.xlsx`.
11. Laden Sie diese Arbeitsmappe erneut mit `new Workbook("outputManualSortInNode.xlsx")`.
12. Rufen Sie die erneut geladene PivotTable ab, rufen Sie `CalculateData()` auf, lesen Sie die Beschriftungen erneut und geben Sie sie aus, um zu demonstrieren, dass die manuelle Reihenfolge das Speichern und erneute Laden übersteht.
Die dargestellte Beschriftungssequenz vor und nach dem Neuladen ist `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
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
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Der Aufruf von `PivotField.SortBy(SortOrder.Ascending)` oder `PivotField.SortBy(SortOrder.Descending)` überschreibt die manuelle Reihenfolge. Der Aufruf von `PivotField.SortBy(SortOrder.Natural)` schaltet zurück zur manuellen Reihenfolge.
Spaltenfelder verwenden die gleichen `PivotTable.MoveItem`-Aufrufe wie Zeilenfelder. Beispielsweise verschiebt `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` `Q2` vor das Element, das ihm vorausgeht.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/net/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/net/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}