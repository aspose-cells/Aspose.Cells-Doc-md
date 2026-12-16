---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie in Aspose.Cells for Java verschachtelte Layouts für Zeilenfelder in PivotTables mithilfe der Gliederungsform, der Kompaktform, der Tabellenform und konfigurierbarer Zwischensummen für PivotTables ändern.
keywords: Aspose.Cells, Aspose.Cells for Java, PivotTable, Pivot-Feld, showInOutlineForm, showInCompactForm, showSubtotalAtTop, Gliederungsform, Kompaktform, Tabellenform, Zwischensummen
type: docs
weight: 130
url: /de/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, beispielsweise `region` und anschließend `quarter`, werden die Elemente des inneren Felds unter den Elementen des äußeren Felds verschachtelt. Die auf dieser Seite gezeigten Standardwerte und Darstellungsergebnisse wurden mit Aspose.Cells for Java 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung über drei les- und schreibbare `boolean`-Eigenschaften des äußeren `PivotField`. Java stellt diese Eigenschaften über Getter- und Setter-Methoden bereit. Diese Eigenschaften entsprechen den folgenden Optionen auf der Registerkarte **Layout & Druck** im Dialogfeld „Feldeinstellungen“ von Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Elementbeschriftungen in der Gliederungsform anzeigen**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Beschriftungen des nächsten Felds in derselben Spalte anzeigen (Kompaktform)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Zwischensummen am oberen Rand der Gruppe anzeigen**
- **`PivotField.getShowInOutlineForm()` und `PivotField.setShowInOutlineForm(boolean)`**
  - Dies ist eine les- und schreibbare `boolean`-Eigenschaft.
  - Der Standardwert dieser Eigenschaft ist bei einer neu erstellten `PivotTable` `true`.
  - Durch Setzen des Werts auf `false` wird das Gliederungslayout deaktiviert und das Tabellenlayout verwendet.
  - Im Tabellenlayout belegt das erste verschachtelte Element dieselbe Zeile wie die Beschriftung des äußeren Felds. Die Beschriftung des äußeren Felds wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile wie `West Total`.
- **`PivotField.getShowInCompactForm()` und `PivotField.setShowInCompactForm(boolean)`**
  - Dies ist eine les- und schreibbare `boolean`-Eigenschaft.
  - Der Standardwert dieser Eigenschaft ist bei einer neu erstellten `PivotTable` `true`.
  - Während der Wert der Eigenschaft `true` ist, werden die Beschriftungen des verschachtelten Felds in derselben Spalte wie die Beschriftungen des äußeren Felds angezeigt.
  - Durch Setzen des Werts auf `false` erhält das verschachtelte Feld eine eigene Spalte, wodurch die nicht kompakte Gliederungsform entsteht.
  - Die Kompaktform ist eine Unterform des Gliederungslayouts. Daher beeinflusst `getShowInCompactForm()` nur die Darstellung, solange `getShowInOutlineForm()` `true` zurückgibt.
- **`PivotField.getShowSubtotalAtTop()` und `PivotField.setShowSubtotalAtTop(boolean)`**
  - Dies ist eine les- und schreibbare `boolean`-Eigenschaft.
  - Der Standardwert dieser Eigenschaft ist bei einer neu erstellten `PivotTable` `true`.
  - Ist der Wert der Eigenschaft `true`, erscheint die Zwischensumme eines äußeren Elements in der eigenen Zeile dieses Elements am Anfang seiner Gruppe.
  - Durch Setzen des Werts auf `false` wird die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile platziert. Diese enthält den Elementnamen, gefolgt vom Wort `Total`, z. B. `West Total`.

{{% alert color="primary" %}}
Die drei Eigenschaften wirken aufeinander ein. `getShowInCompactForm()` beeinflusst die Darstellung nur, solange `getShowInOutlineForm()` `true` zurückgibt. Das durch `setShowInOutlineForm(false)` erzeugte Tabellenlayout zeigt die Zwischensummenzeilen unabhängig vom Rückgabewert von `getShowSubtotalAtTop()` unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Eigenschaften auf das äußere Zeilenfeld an, also auf das Feld, dessen Elemente das verschachtelte Feld enthalten. Rufen Sie nach dem Ändern einer Eigenschaft `PivotTable.calculateData()` auf, damit der dargestellte `PivotTable`-Bereich das neue Layout widerspiegelt. Die Eigenschaftswerte werden in der `PivotTable`-Definition gespeichert und bleiben beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells stellt außerdem die folgenden parameterlosen Hilfsmethoden bereit, die für die gesamte PivotTable gelten:
- `PivotTable.showInCompactForm()` aktiviert die Gliederungsform und die Kompaktform für jedes Zeilenfeld.
- `PivotTable.showInOutlineForm()` aktiviert die Gliederungsform und deaktiviert die Kompaktform für jedes Zeilenfeld.
- `PivotTable.showInTabularForm()` deaktiviert sowohl die Gliederungsform als auch die Kompaktform für jedes Zeilenfeld.
`showInTabularForm()` ist eine `PivotTable`-Methode. Bei einem einzelnen Feld aktivieren Sie das Tabellenlayout, indem Sie `setShowInOutlineForm(false)` für dieses Feld aufrufen.

## **Mögliche Anwendungsfälle**
- **Horizontale Breite reduzieren:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird in der Gliederungsform breit, da jedes Feld eine Spalte belegt. Die Kompaktform fasst die Zeilenbeschriftungen in einer Spalte zusammen und spart so horizontalen Platz.
- **Tabellarische Auflistung erstellen:** Einige Benutzer bevorzugen eine Auflistung, in der jede Gruppe mit der äußeren Beschriftung und dem ersten inneren Element nebeneinander beginnt, mit den übrigen Detailzeilen fortgesetzt wird und mit einer separaten Zwischensummenzeile endet. Das Deaktivieren des Gliederungslayouts erzeugt dieses Ergebnis.
- **Buchhaltungsorientierte Berichte erstellen:** Ein Buchhaltungsbericht erfordert möglicherweise, dass jede Zwischensumme den Detailzeilen ihrer Gruppe folgt. Der Aufruf von `setShowSubtotalAtTop(false)` verschiebt jede Zwischensumme an das Ende der Gruppe.

## **Verschachtelte Beschriftungen in einer eigenen Spalte anzeigen**
`PivotField.getShowInCompactForm()` und `PivotField.setShowInCompactForm(boolean)` steuern, ob die Beschriftungen des verschachtelten Felds in derselben Spalte wie die Beschriftungen des äußeren Felds angezeigt werden. Eine mit Aspose.Cells erstellte `PivotTable` startet in der Kompaktform.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `calculateData()` auf.
3. Ermitteln Sie das kompakte Standardlayout anhand der dargestellten Zellen.
4. Rufen Sie `setShowInCompactForm(false)` für `pivotTable.getRowFields().get(0)` auf und rufen Sie anschließend erneut `calculateData()` auf.
5. Ermitteln Sie das Gliederungslayout anhand der dargestellten Zellen und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbeschriftung steht in Spalte E, die auch die Regionsbeschriftungen enthält, während die Werte in Spalte F stehen.
- Der dargestellte Bereich der PivotTable umfasst `E2:F12`.
Nachdem `setShowInCompactForm(false)` für `pivotTable.getRowFields().get(0)` aufgerufen wurde, werden die verschachtelten Beschriftungen in eine eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Beschriftungen belegen nun Spalte F, während die Werte Spalte G belegen.
- Der dargestellte Bereich der PivotTable wächst auf `E2:G12` an.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Gliederungslayout deaktivieren**
`PivotField.getShowInOutlineForm()` und `PivotField.setShowInOutlineForm(boolean)` steuern, ob das Feld das Gliederungslayout verwendet. Durch Setzen des Werts auf `false` wird dieses Layout deaktiviert, woraus eine tabellenartige Anordnung resultiert:
- Das erste verschachtelte Element belegt dieselbe Zeile wie die äußere Beschriftung.
- Die äußere Beschriftung wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `getShowInCompactForm()` hat keine Wirkung, solange `getShowInOutlineForm()` `false` zurückgibt. Im Beispiel wird der Wert daher nicht verändert.
1. Erstellen Sie dieselbe Beispiel-PivotTable von Grund auf.
2. Rufen Sie `setShowInOutlineForm(false)` für `pivotTable.getRowFields().get(0)` auf und rufen Sie `calculateData()` auf.
3. Ermitteln Sie das Tabellenlayout anhand der dargestellten Zellen.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das Tabellenlayout belegt `E2:G12`. Seine Überschriften sind `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe `West` belegt die Zeilen 3–5:
- `E3` enthält `West`, `F3` enthält `Q1` und `G3` enthält `40`.
- `F4` enthält `Q2` und `G4` enthält `20`. In Zeile 4 fehlt die Regionsbeschriftung.
- `E5` enthält `West Total` und `G5` enthält `60`.
Die Gruppe `East` belegt die Zeilen 6–8:
- `E6` enthält `East`, `F6` enthält `Q1` und `G6` enthält `10`.
- `F7` enthält `Q2` und `G7` enthält `60`.
- `E8` enthält `East Total` und `G8` enthält `70`.
Die Gruppe `North` belegt die Zeilen 9–11:
- `E9` enthält `North`, `F9` enthält `Q1` und `G9` enthält `30`.
- `F10` enthält `Q2` und `G10` enthält `50`.
- `E11` enthält `North Total` und `G11` enthält `80`.
`E12` enthält `Grand Total` und `G12` enthält `210`. Unabhängig vom Rückgabewert von `getShowSubtotalAtTop()` werden in diesem Layout separate Zeilen mit Zwischensummen unterhalb der jeweiligen Gruppen angezeigt.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.getShowSubtotalAtTop()` und `PivotField.setShowSubtotalAtTop(boolean)` steuern die Position der Zwischensumme eines äußeren Elements. Im kompakten Standardlayout ist die Eigenschaft `true`; die Zwischensumme einer Region erscheint in ihrer eigenen Zeile am Anfang ihrer Gruppe. Ist die Eigenschaft `false`, behält die Regionszeile ihre Beschriftung, enthält jedoch keinen Wert. Es folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable von Grund auf und rufen Sie `calculateData()` auf.
2. Geben Sie den von `regionField.getShowSubtotalAtTop()` zurückgegebenen Wert aus und ermitteln Sie anhand von `F3` das Standardlayout mit Zwischensummen oben.
3. Rufen Sie `setShowSubtotalAtTop(false)` für `regionField` auf und rufen Sie anschließend erneut `calculateData()` auf.
4. Ermitteln Sie das neue Layout anhand der dargestellten Zellen und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie `pivotTable.getRowFields().get(0)` erneut ab und rufen Sie `getShowSubtotalAtTop()` auf, um zu zeigen, dass die Einstellung in der PivotTable gespeichert ist.
Der dargestellte Bereich der PivotTable umfasst vor der Änderung `E2:F12`:
- `E3` enthält `West` und `F3` enthält `60`.
- `E4` enthält `Q1` und `F4` enthält `40`.
- `E5` enthält `Q2` und `F5` enthält `20`.
- `E6` enthält `East`.
Der dargestellte Bereich der PivotTable umfasst nach der Änderung `E2:F15`:
- `E3` enthält weiterhin `West`, `F3` ist jedoch leer.
- `E4` enthält `Q1` und `F4` enthält `40`.
- `E5` enthält `Q2` und `F5` enthält `20`.
- `E6` enthält `West Total` und `F6` enthält `60`.
- Die Gruppe `East` belegt die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe `North` belegt die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` enthält `Grand Total` und `F15` enthält `210`.
Die separaten Zwischensummenzeilen befinden sich am unteren Rand jeder Gruppe. Der dargestellte Bereich der PivotTable umfasst drei zusätzliche Zeilen, da jede der drei regionalen Gruppen eine separate Zwischensummenzeile erhält.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/java/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/java/manual-sort-pivot-field/)
- [Elemente eines Pivot-Felds erweitern und reduzieren](/cells/de/java/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/java/group-pivot-fields-in-the-pivot-table/)
- [Elemente von Pivot-Feldern diskret gruppieren](/cells/de/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}