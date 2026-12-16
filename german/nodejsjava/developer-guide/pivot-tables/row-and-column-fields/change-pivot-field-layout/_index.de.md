---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie mit Aspose.Cells for Node.js via Java die Layouts verschachtelter Zeilenfelder in PivotTables mithilfe des Gliederungsformats, des kompakten Formats und des tabellarischen Formats ändern und die Zwischensummen konfigurieren.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, PivotTable, Pivot-Feld, showInOutlineForm, showInCompactForm, showSubtotalAtTop, Gliederungsformat, Kompaktformat, tabellarisches Format, Zwischensummen
type: docs
weight: 130
url: /de/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable angeordnet werden, beispielsweise `region` über `quarter`, werden die Einträge des inneren Felds unter den Einträgen des äußeren Felds verschachtelt. Die auf dieser Seite angegebenen Standardwerte und dargestellten Ergebnisse wurden mit Aspose.Cells for Node.js via Java 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung über drei les- und schreibbare `Boolean`-Einstellungen des äußeren `PivotField`, die über JavaBean-Zugriffsmethoden bereitgestellt werden. Diese Einstellungen entsprechen den folgenden Optionen im Dialogfeld „Feldeinstellungen“ von Excel im Tab **Layout & Druck**:
- Gliederungslayout (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **Elementbeschriftungen im Gliederungsformat anzeigen**
- Kompaktes Layout (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **Bezeichnungen des nächsten Felds in derselben Spalte anzeigen (Kompaktformat)**
- Position der Zwischensummen (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **Zwischensummen oben in der Gruppe anzeigen**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Diese `Boolean`-Einstellung ist les- und schreibbar.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Durch Setzen auf `false` wird das Gliederungslayout deaktiviert und es entsteht ein tabellarisches Layout.
  - Im tabellarischen Layout befindet sich der erste verschachtelte Eintrag in derselben Zeile wie die äußere Beschriftung. Die äußere Beschriftung wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile wie `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Diese `Boolean`-Einstellung ist les- und schreibbar.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Solange die Einstellung `true` ist, werden die Beschriftungen des verschachtelten Felds in derselben Spalte angezeigt wie die Beschriftungen des äußeren Felds.
  - Wird sie auf `false` gesetzt, erhält das verschachtelte Feld eine eigene Spalte. Dadurch entsteht die nicht kompakte Variante des Gliederungsformats.
  - Das Kompaktformat ist eine Unterform des Gliederungslayouts. Daher wirkt sich `setShowInCompactForm(Boolean)` nur auf die Darstellung aus, solange `getShowInOutlineForm()` `true` zurückgibt.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Diese `Boolean`-Einstellung ist les- und schreibbar.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn die Einstellung `true` ist, wird die Zwischensumme eines äußeren Eintrags in dessen eigener Zeile oben in der zugehörigen Gruppe angezeigt.
  - Wird sie auf `false` gesetzt, wird die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile platziert, die mit dem Eintragsnamen, gefolgt vom Wort `Total`, beschriftet ist, etwa `West Total`.

{{% alert color="primary" %}}
Die drei Einstellungen beeinflussen sich gegenseitig. `setShowInCompactForm(Boolean)` wirkt sich nur dann auf die Darstellung aus, wenn `getShowInOutlineForm()` `true` zurückgibt, und das durch `setShowInOutlineForm(false)` erzeugte tabellarische Layout zeigt die Zwischensummenzeilen unabhängig vom von `getShowSubtotalAtTop()` zurückgegebenen Wert unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Einstellungen auf das äußere Zeilenfeld an, dem das verschachtelte Feld untergeordnet ist. Rufen Sie nach einer Änderung `pivotTable.calculateData()` auf, damit der dargestellte Bereich der PivotTable das neue Layout widerspiegelt. Die Einstellungswerte werden in der Definition der PivotTable gespeichert und bleiben beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells stellt außerdem die folgenden parameterlosen Methoden für die gesamte PivotTable bereit:
- `PivotTable.showInCompactForm()` aktiviert das Gliederungsformat und das Kompaktformat für jedes Zeilenfeld.
- `PivotTable.showInOutlineForm()` aktiviert das Gliederungsformat und deaktiviert das Kompaktformat für jedes Zeilenfeld.
- `PivotTable.showInTabularForm()` deaktiviert sowohl das Gliederungsformat als auch das Kompaktformat für jedes Zeilenfeld.
`showInTabularForm()` ist eine Methode von `PivotTable`. Um das tabellarische Layout für ein einzelnes Feld zu verwenden, rufen Sie für dieses Feld `setShowInOutlineForm(false)` auf.

## **Mögliche Anwendungsfälle**
- **Reduzieren der horizontalen Breite:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird im Gliederungslayout breit, da jedes Feld eine Spalte belegt. Das Kompaktformat fasst die Zeilenbeschriftungen in einer Spalte zusammen und spart so horizontalen Platz.
- **Erstellen einer tabellarischen Auflistung:** Einige Benutzer bevorzugen eine Auflistung, in der jede Gruppe mit der äußeren Beschriftung und dem ersten inneren Eintrag nebeneinander beginnt, mit den übrigen Detailzeilen fortgesetzt wird und mit einer separaten Zwischensummenzeile endet. Das Deaktivieren des Gliederungslayouts führt zu diesem Ergebnis.
- **Erstellen von Buchhaltungsberichten:** In einem Buchhaltungsbericht sollen die Zwischensummen den Detailzeilen ihrer Gruppen folgen. Der Aufruf von `setShowSubtotalAtTop(false)` verschiebt jede Zwischensumme an das Ende der Gruppe.

## **Geschachtelte Bezeichnungen in einer separaten Spalte anzeigen**
`PivotField.getShowInCompactForm()` und `PivotField.setShowInCompactForm(Boolean)` steuern, ob die Beschriftungen des verschachtelten Felds in derselben Spalte wie die Beschriftungen des äußeren Felds angezeigt werden. Eine mit Aspose.Cells erstellte PivotTable startet im Kompaktformat.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `pivotTable.calculateData()` auf.
3. Lesen Sie das kompakte Standardlayout aus den angezeigten Zellen.
4. Rufen Sie für `pivotTable.getRowFields().get(0)` die Methode `setShowInCompactForm(false)` und anschließend erneut `pivotTable.calculateData()` auf.
5. Lesen Sie das Gliederungslayout und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbeschriftung steht in Spalte E, die auch die Regionsbeschriftungen enthält, während die Werte in Spalte F stehen.
- Der angezeigte PivotTable-Bereich umfasst `E2:F12`.
Nach dem Aufruf von `setShowInCompactForm(false)` werden die verschachtelten Bezeichnungen in eine eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Bezeichnungen belegen nun Spalte F, während die Werte Spalte G belegen.
- Der angezeigte PivotTable-Bereich wächst auf `E2:G12` an.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Gliederungslayout deaktivieren**
`PivotField.getShowInOutlineForm()` und `PivotField.setShowInOutlineForm(Boolean)` steuern, ob das Feld das Gliederungslayout verwendet. Durch Setzen auf `false` wird dieses Layout deaktiviert und es entsteht eine tabellarische Anordnung:
- Der erste verschachtelte Eintrag befindet sich in derselben Zeile wie die äußere Beschriftung.
- Die äußere Beschriftung wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `getShowInCompactForm()` hat keine Wirkung, solange `getShowInOutlineForm()` `false` zurückgibt. Im Beispiel bleibt der Wert daher auf seinem Standardwert.
1. Erstellen Sie dieselbe Beispiel-PivotTable von Grund auf.
2. Rufen Sie für `pivotTable.getRowFields().get(0)` die Methode `setShowInOutlineForm(false)` und anschließend `pivotTable.calculateData()` auf.
3. Lesen Sie das tabellarische Layout aus den angezeigten Zellen.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout belegt `E2:G12`. Die Überschriften lauten `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe `West` umfasst die Zeilen 3–5:
- `E3` enthält `West`, `F3` enthält `Q1` und `G3` enthält `40`.
- `F4` enthält `Q2` und `G4` enthält `20`. In Zeile 4 fehlt die Regionsbeschriftung.
- `E5` enthält `West Total` und `G5` enthält `60`.
Die Gruppe `East` umfasst die Zeilen 6–8:
- `E6` enthält `East`, `F6` enthält `Q1` und `G6` enthält `10`.
- `F7` enthält `Q2` und `G7` enthält `60`.
- `E8` enthält `East Total` und `G8` enthält `70`.
Die Gruppe `North` umfasst die Zeilen 9–11:
- `E9` enthält `North`, `F9` enthält `Q1` und `G9` enthält `30`.
- `F10` enthält `Q2` und `G10` enthält `50`.
- `E11` enthält `North Total` und `G11` enthält `80`.
`E12` enthält `Grand Total` und `G12` enthält `210`. Bei diesem Layout werden die separaten Zwischensummenzeilen unabhängig vom Wert, den `getShowSubtotalAtTop()` zurückgibt, unter den jeweiligen Gruppen angezeigt.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.getShowSubtotalAtTop()` und `PivotField.setShowSubtotalAtTop(Boolean)` steuern die Position der Zwischensumme eines äußeren Eintrags. Im kompakten Standardlayout gibt `getShowSubtotalAtTop()` `true` zurück, und die Zwischensumme einer Region wird in der eigenen Zeile der Region oben in ihrer Gruppe angezeigt. Wenn `setShowSubtotalAtTop(false)` aufgerufen wird, behält die Regionszeile ihre Beschriftung, enthält jedoch keinen Wert. Es folgen die Detailzeilen, und eine separate Zeile wie `West Total` beendet die Gruppe.
1. Erstellen Sie die Beispiel-PivotTable von Grund auf und rufen Sie `pivotTable.calculateData()` auf.
2. Geben Sie `regionField.getShowSubtotalAtTop()` aus und lesen Sie `F3`, um das Standardlayout mit Zwischensummen oben anzuzeigen.
3. Rufen Sie für `regionField` die Methode `setShowSubtotalAtTop(false)` und anschließend erneut `pivotTable.calculateData()` auf.
4. Lesen Sie das neue Layout und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie `pivotTable.getRowFields().get(0)` erneut ab und rufen Sie `getShowSubtotalAtTop()` auf, um zu zeigen, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung umfasst der PivotTable-Bereich `E2:F12`:
- `E3` enthält `West` und `F3` enthält `60`.
- `E4` enthält `Q1` und `F4` enthält `40`.
- `E5` enthält `Q2` und `F5` enthält `20`.
- `E6` enthält `East`.
Nach der Änderung umfasst der PivotTable-Bereich `E2:F15`:
- `E3` enthält weiterhin `West`, `F3` ist jedoch leer.
- `E4` enthält `Q1` und `F4` enthält `40`.
- `E5` enthält `Q2` und `F5` enthält `20`.
- `E6` enthält `West Total` und `F6` enthält `60`.
- Die Gruppe `East` umfasst die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe `North` umfasst die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` enthält `Grand Total` und `F15` enthält `210`.
Die separaten Zwischensummenzeilen stehen am Ende jeder Gruppe. Der PivotTable-Bereich wird drei Zeilen länger, da jede der drei regionalen Gruppen eine separate Zwischensummenzeile erhält.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/nodejs-java/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/nodejs-java/manual-sort-pivot-field/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Pivot-Feldelemente diskret gruppieren](/cells/de/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}