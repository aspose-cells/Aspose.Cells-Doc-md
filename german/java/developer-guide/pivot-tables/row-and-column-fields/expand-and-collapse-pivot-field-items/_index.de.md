---
title: Pivot-Feldelemente erweitern und reduzieren
linktitle: Erweitern und Reduzieren
description: Erfahren Sie, wie Sie mit Aspose.Cells for Java Pivot-Feldelemente in einer Excel-Pivot-Tabelle erweitern oder reduzieren, die Details eines gesamten Pivot-Felds verwalten und die Drilldown-Schaltflächen zum Erweitern/Reduzieren steuern.
keywords: Aspose.Cells, Java, PivotTable, erweitern, reduzieren, PivotItem, PivotField, showDrill, isDetailHidden, Excel-PivotTable
type: docs
weight: 100
url: /de/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Eine PivotTable mit mehreren Feldern im Zeilenbereich zeigt eine Gliederung an. In einer Gliederung mit einem äußeren Feld `category` und einem inneren Feld `product` enthält jedes Kategorieelement die zugehörigen Produktelemente darunter.
Aspose.Cells bietet drei getrennte Steuerelemente zur Verwaltung dieser Gliederung:
- `PivotItem.isDetailHidden()` und `PivotItem.setDetailHidden(boolean)` steuern den erweiterten oder reduzierten Zustand eines einzelnen Pivot-Elements.
- `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` steuern die Details aller Elemente eines Felds.
- `PivotTable.getShowDrill()` und `PivotTable.setShowDrill(boolean)` steuern, ob die Schaltflächen `+` und `-` zum Erweitern und Reduzieren im Zeilenbeschriftungsbereich angezeigt werden.
Der Zustand der Elemente und die Sichtbarkeit der Schaltflächen sind getrennte Aspekte. Der Aufruf von `pivotTable.setShowDrill(false)` verbirgt die Drilldown-Schaltflächen, erweitert oder reduziert jedoch keine Pivot-Elemente.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sind Methoden ohne Parameter und müssen auf der vorgesehenen `PivotField`-Instanz aufgerufen werden.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Eine PivotTable mit zwei oder mehr Feldern im Zeilenbereich, etwa `category` und `product`, zeigt jedes äußere Kategorieelement mit den zugehörigen inneren Produktelementen darunter an.
- Große Gliederungen können schwer zu überblicken sein. Das Reduzieren ausgewählter Elemente erzeugt einen Bericht, in dem Zusammenfassungen im Vordergrund stehen, und ermöglicht es Benutzern, die relevanten Elemente bei Bedarf zu erweitern.
- Aspose.Cells unterstützt die Steuerung auf Elementebene durch `PivotItem.isDetailHidden()` und `PivotItem.setDetailHidden(boolean)`, die feldweite Steuerung durch `PivotField.showAllDetails()` und `PivotField.hideAllDetails()` sowie die Sichtbarkeit der Drilldown-Schaltflächen durch `PivotTable.getShowDrill()` und `PivotTable.setShowDrill(boolean)`.

## **Ein einzelnes Pivot-Element erweitern oder reduzieren**
`PivotItem.isDetailHidden()` gibt den erweiterten oder reduzierten Zustand des Elements zurück, während `PivotItem.setDetailHidden(boolean)` ihn ändert. Setzen Sie den Wert auf `true`, um ein Element zu reduzieren und die durch das innere Zeilenfeld beigesteuerten Zeilen auszublenden. Setzen Sie ihn auf `false`, um das Element zu erweitern und diese Zeilen wieder anzuzeigen.
Im Beispiel wird `category` als äußeres Zeilenfeld und `product` als inneres Zeilenfeld verwendet. Rufen Sie das Element `fruit` über den String-Indexer von `PivotItemCollection` ab, beispielsweise `field.getPivotItems().get("fruit")`.
Verwenden Sie die folgende Abfolge, um ein einzelnes Element zu steuern:
1. Erstellen Sie die Beispiel-PivotTable mit `sheet.getPivotTables().add("=A1:C6", 1, 4)` und verwenden Sie die zurückgegebene `PivotTable` direkt.
2. Fügen Sie `category` zuerst und `product` danach zum Zeilenbereich hinzu. Fügen Sie `amount` zum Datenbereich hinzu.
3. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder der PivotTable ab.
4. Rufen Sie `field.getPivotItems().get("fruit").setDetailHidden(true)` auf, um nur das Element `fruit` zu reduzieren.
5. Rufen Sie `pivotTable.calculateData()` auf, um das gerenderte Layout der PivotTable zu aktualisieren.
6. Lesen Sie `field.getPivotItems().get("fruit").isDetailHidden()` erneut und überprüfen Sie, dass der Wert `true` ist.
7. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotItem.xlsx`.
Um dasselbe Element später zu erweitern, rufen Sie `field.getPivotItems().get("fruit").setDetailHidden(false)` auf und rufen Sie erneut `pivotTable.calculateData()` auf.
Das erwartete Layout vor dem Reduzieren von `fruit` lautet:
- `fruit` hat eine Zwischensumme von `105` und zeigt `apple` mit `50`, `banana` mit `30` und `cherry` mit `25`.
- `vegetable` hat eine Zwischensumme von `60` und zeigt `carrot` mit `20` und `potato` mit `40`.
- `Grand Total` beträgt `165`.
Nach dem Reduzieren von ausschließlich `fruit`:
- Die untergeordneten Zeilen von `fruit` sind ausgeblendet, und die Zeile `fruit` zeigt `105`.
- `vegetable` bleibt erweitert und zeigt `60`, wobei `carrot` `20` und `potato` `40` angezeigt werden.
- `Grand Total` bleibt bei `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Ein gesamtes Pivot-Feld erweitern oder reduzieren**
`PivotField.hideAllDetails()` reduziert alle Elemente im ausgewählten Feld, während `PivotField.showAllDetails()` alle zuvor in diesem Feld reduzierten Elemente erweitert. Beide Methoden akzeptieren keine Argumente.
Wenden Sie den Vorgang auf das äußere Feld `category` an, sodass die Details des inneren Felds `product` unter jeder Kategorie von der Operation betroffen sind. Rufen Sie nach jedem Vorgang `pivotTable.calculateData()` auf, um das gerenderte Layout zu aktualisieren.
Verwenden Sie die folgende Abfolge, um ein gesamtes Feld zu steuern:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und mit `amount` im Datenbereich.
2. Rufen Sie das `PivotField` für `category` aus der Sammlung der Zeilenfelder ab.
3. Rufen Sie `categoryField.hideAllDetails()` ohne Argumente auf.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Bestätigen Sie, dass nur `fruit` mit `105`, `vegetable` mit `60` und `Grand Total` mit `165` angezeigt werden.
6. Rufen Sie `categoryField.showAllDetails()` ohne Argumente auf.
7. Rufen Sie `pivotTable.calculateData()` erneut auf.
8. Bestätigen Sie, dass die vollständige Gliederung wiederhergestellt ist.
9. Speichern Sie die Arbeitsmappe als `outputExpandCollapsePivotField.xlsx`.
Die wiederhergestellte Gliederung enthält `fruit` mit `105`, `apple` mit `50`, `banana` mit `30`, `cherry` mit `25`, `vegetable` mit `60`, `carrot` mit `20`, `potato` mit `40` und `Grand Total` mit `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Schaltflächen zum Erweitern und Reduzieren anzeigen oder ausblenden**
`PivotTable.getShowDrill()` gibt die Einstellung zur Sichtbarkeit der Drilldown-Schaltflächen zurück, die standardmäßig `true` ist. Sie entspricht der Option **Schaltflächen zum Erweitern/Reduzieren anzeigen** in den PivotTable-Optionen von Excel.
Rufen Sie `pivotTable.setShowDrill(false)` auf, um die Drilldown-Schaltflächen `+` und `-` neben den Zeilenbeschriftungen auszublenden. Die Einstellung wird in der PivotTable-Definition als Attribut `showDrill` gespeichert und bleibt beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Die Einstellung der Drilldown-Schaltflächen steuert ausschließlich deren Sichtbarkeit. Sie ändert nicht, welche Pivot-Elemente erweitert oder reduziert sind. Verwechseln Sie sie nicht mit `PivotTable.getEnableDrilldown()` und `PivotTable.setEnableDrilldown(boolean)`, die den Drilldown per Doppelklick zu den Quellzeilen steuern, nicht jedoch die Anzeige der Schaltflächen zum Erweitern und Reduzieren der Gliederung.
Verwenden Sie die folgende Abfolge, um die Schaltflächen auszublenden und die Beibehaltung der Einstellung zu überprüfen:
1. Erstellen Sie dieselbe Beispiel-PivotTable mit `category` und `product` in dieser Reihenfolge im Zeilenbereich und mit `amount` im Datenbereich.
2. Bestätigen Sie, dass `pivotTable.getShowDrill()` für die neue PivotTable `true` zurückgibt.
3. Rufen Sie `pivotTable.setShowDrill(false)` auf, ohne `pivotTable.getEnableDrilldown()` zu ändern.
4. Rufen Sie `pivotTable.calculateData()` auf, um das Layout der PivotTable zu aktualisieren.
5. Speichern Sie die Arbeitsmappe als `outputShowDrillButtons.xlsx`.
6. Öffnen Sie die gespeicherte Arbeitsmappe erneut, rufen Sie die erste PivotTable auf dem ersten Arbeitsblatt ab und überprüfen Sie, dass `pivotTable.getShowDrill()` `false` zurückgibt.
Die Schaltflächen `+` und `-` werden nicht mehr neben den Zeilenbeschriftungen angezeigt. Die Pivot-Elemente behalten ihren aktuellen Erweiterungszustand. Da im Beispiel keine Elemente ausdrücklich reduziert werden, bleibt die Gliederung standardmäßig erweitert.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Verwandte Artikel**
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/java/discrete-group-pivot-fields/)
- [Top 10 in der PivotTable anzeigen oder filtern](/cells/de/java/top-10-show-or-filter-in-pivot-table/)
- [PivotTable aktualisieren](/cells/de/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}