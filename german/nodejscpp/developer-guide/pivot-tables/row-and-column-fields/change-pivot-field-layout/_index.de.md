---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie mit Aspose.Cells for Node.js via C++ die Layouts verschachtelter Zeilenfelder einer PivotTable mithilfe der Gliederungsform, der kompakten Form, der tabellarischen Form und konfigurierbarer PivotTable-Zwischensummen ändern.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, PivotTable, Pivot-Feld, showInOutlineForm, showInCompactForm, showSubtotalAtTop, Gliederungsform, kompakte Form, tabellarische Form, Zwischensummen
type: docs
weight: 130
url: /de/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, beispielsweise `region` über `quarter`, werden die Elemente des inneren Felds unter den Elementen des äußeren Felds verschachtelt. Die auf dieser Seite dargestellten Standardwerte und Ergebnisse wurden mit Aspose.Cells for Node.js via C++ 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung durch drei `Boolean`-Eigenschaften mit Lese- und Schreibzugriff des äußeren `PivotField`. Diese Eigenschaften entsprechen den folgenden Optionen im Tab **Layout & Druck** des Dialogfelds „Feldeinstellungen“ in Excel:
- `showInOutlineForm`: **Elementbezeichnungen in Gliederungsform anzeigen**
- `showInCompactForm`: **Bezeichnungen des nächsten Felds in derselben Spalte anzeigen (kompakte Form)**
- `showSubtotalAtTop`: **Zwischensummen oben in der Gruppe anzeigen**
- **`PivotField.showInOutlineForm`**
  - Dies ist eine `Boolean`-Eigenschaft mit Lese- und Schreibzugriff.
  - Bei einer neu erstellten PivotTable ist ihr Standardwert `true`.
  - Wenn Sie sie auf `false` setzen, wird das Gliederungslayout deaktiviert und das tabellarische Layout verwendet.
  - Im tabellarischen Layout befindet sich das erste verschachtelte Element in derselben Zeile wie die äußere Bezeichnung. Die äußere Bezeichnung wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile wie `West Total`.
- **`PivotField.showInCompactForm`**
  - Dies ist eine `Boolean`-Eigenschaft mit Lese- und Schreibzugriff.
  - Bei einer neu erstellten PivotTable ist ihr Standardwert `true`.
  - Solange die Eigenschaft `true` ist, erscheinen die Bezeichnungen des verschachtelten Felds in derselben Spalte wie die Bezeichnungen des äußeren Felds.
  - Wenn Sie sie auf `false` setzen, erhält das verschachtelte Feld eine eigene Spalte. Dadurch entsteht die nicht kompakte Gliederungsform.
  - Die kompakte Form ist ein Untermodus des Gliederungslayouts. Daher beeinflusst `showInCompactForm` nur die Darstellung, solange `showInOutlineForm` `true` bleibt.
- **`PivotField.showSubtotalAtTop`**
  - Dies ist eine `Boolean`-Eigenschaft mit Lese- und Schreibzugriff.
  - Bei einer neu erstellten PivotTable ist ihr Standardwert `true`.
  - Wenn sie `true` ist, erscheint die Zwischensumme eines äußeren Elements in dessen eigener Zeile am oberen Rand seiner Gruppe.
  - Wenn Sie sie auf `false` setzen, wird die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile platziert, die mit dem Elementnamen, gefolgt von `Total`, beschriftet ist, beispielsweise `West Total`.

{{% alert color="primary" %}}
Die drei Eigenschaften wirken gegenseitig aufeinander ein. `showInCompactForm` beeinflusst die Darstellung nur, solange `showInOutlineForm` `true` ist. Das durch `showInOutlineForm = false` erzeugte tabellarische Layout zeigt die Zwischensummenzeilen unabhängig vom Wert von `showSubtotalAtTop` unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Eigenschaften auf das äußere Zeilenfeld an, also auf das Feld, unter dessen Elementen das verschachtelte Feld angezeigt wird. Rufen Sie nach der Änderung einer Eigenschaft `pivotTable.calculateData()` auf, damit der dargestellte PivotTable-Bereich das neue Layout widerspiegelt. Die Eigenschaftswerte werden in der PivotTable-Definition gespeichert und bleiben beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells stellt außerdem die folgenden parameterlosen Methoden bereit, die auf die gesamte PivotTable angewendet werden:
- `pivotTable.showInCompactForm()` setzt `showInOutlineForm` und `showInCompactForm` für jedes Zeilenfeld auf `true`.
- `pivotTable.showInOutlineForm()` setzt `showInOutlineForm` für jedes Zeilenfeld auf `true` und `showInCompactForm` auf `false`.
- `pivotTable.showInTabularForm()` setzt beide Eigenschaften für jedes Zeilenfeld auf `false`.
`showInTabularForm()` ist eine `PivotTable`-Methode. Bei einem einzelnen Feld wird das tabellarische Layout erreicht, indem die Eigenschaft `showInOutlineForm` dieses Felds auf `false` gesetzt wird.

## **Mögliche Anwendungsfälle**
- **Horizontale Breite reduzieren:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird in der Gliederungsform breit, da jedes Feld eine Spalte belegt. Die kompakte Form vereint die Zeilenbezeichnungen in einer Spalte und spart damit Platz in horizontaler Richtung.
- **Tabellarische Auflistung erstellen:** Einige Leser bevorzugen eine Auflistung, in der jede Gruppe mit der äußeren Bezeichnung und dem ersten inneren Element in derselben Zeile beginnt, mit den übrigen Detailzeilen fortgesetzt wird und mit einer separaten Zwischensummenzeile endet. Durch Deaktivieren des Gliederungslayouts wird dieses Ergebnis erzeugt.
- **Berichte im Buchhaltungsstil erstellen:** Ein Buchhaltungsbericht muss möglicherweise jede Zwischensumme nach den Detailzeilen ihrer Gruppe anzeigen. Wenn Sie `showSubtotalAtTop` auf `false` setzen, wird jede Zwischensumme an das Ende der Gruppe verschoben.

## **Verschachtelte Bezeichnungen in einer separaten Spalte anzeigen**
`PivotField.showInCompactForm` steuert, ob die Bezeichnungen des verschachtelten Felds die Spalte des äußeren Felds gemeinsam nutzen. Eine mit Aspose.Cells erstellte PivotTable verwendet standardmäßig die kompakte Form.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `calculateData()` auf.
3. Lesen Sie das kompakte Standardlayout aus den dargestellten Zellen.
4. Setzen Sie `showInCompactForm` für `pivotTable.rowFields.get(0)` auf `false` und rufen Sie anschließend erneut `calculateData()` auf.
5. Lesen Sie das Gliederungslayout und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbezeichnung befindet sich in derselben Spalte E wie die Regionsbezeichnungen, während die Werte in Spalte F liegen.
- Der dargestellte Pivot-Bereich erstreckt sich über `E2:F12`.
Nachdem `showInCompactForm` auf `false` gesetzt wurde, sind die verschachtelten Bezeichnungen in eine eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Bezeichnungen belegen nun Spalte F, während die Werte in Spalte G liegen.
- Der dargestellte Pivot-Bereich erstreckt sich nun über `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Gliederungslayout deaktivieren**
`PivotField.showInOutlineForm` steuert, ob das Feld das Gliederungslayout verwendet. Wenn Sie die Eigenschaft auf `false` setzen, wird dieses Layout deaktiviert und es entsteht eine tabellarische Anordnung:
- Das erste verschachtelte Element befindet sich in derselben Zeile wie die äußere Bezeichnung.
- Die äußere Bezeichnung wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `showInCompactForm` hat keine Wirkung, solange `showInOutlineForm` `false` ist. Daher bleibt der Wert im Beispiel auf seinem Standardwert.
1. Erstellen Sie dieselbe Beispiel-PivotTable erneut.
2. Setzen Sie `showInOutlineForm` für `pivotTable.rowFields.get(0)` auf `false` und rufen Sie `calculateData()` auf.
3. Lesen Sie das tabellarische Layout aus den dargestellten Zellen.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout belegt `E2:G12`. Die Überschriften lauten `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe `West` belegt die Zeilen 3–5:
- `E3` enthält `West`, `F3` enthält `Q1` und `G3` enthält `40`.
- `F4` enthält `Q2` und `G4` enthält `20`. Die Regionsbezeichnung fehlt in Zeile 4.
- `E5` enthält `West Total` und `G5` enthält `60`.
Die Gruppe `East` belegt die Zeilen 6–8:
- `E6` enthält `East`, `F6` enthält `Q1` und `G6` enthält `10`.
- `F7` enthält `Q2` und `G7` enthält `60`.
- `E8` enthält `East Total` und `G8` enthält `70`.
Die Gruppe `North` belegt die Zeilen 9–11:
- `E9` enthält `North`, `F9` enthält `Q1` und `G9` enthält `30`.
- `F10` enthält `Q2` und `G10` enthält `50`.
- `E11` enthält `North Total` und `G11` enthält `80`.
`E12` enthält `Grand Total` und `G12` enthält `210`. In diesem Layout erscheinen unabhängig vom Wert von `showSubtotalAtTop` separate Zwischensummenzeilen unterhalb der jeweiligen Gruppen.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.showSubtotalAtTop` steuert die Position der Zwischensumme eines äußeren Elements. Im kompakten Standardlayout ist die Eigenschaft `true`, und die Zwischensumme einer Region erscheint in der eigenen Zeile der Region am oberen Rand der jeweiligen Gruppe. Wenn die Eigenschaft `false` ist, behält die Regionszeile ihre Bezeichnung, enthält jedoch keinen Wert. Darauf folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable von Grund auf und rufen Sie `calculateData()` auf.
2. Geben Sie `regionField.showSubtotalAtTop` aus und lesen Sie `F3`, um das Standardlayout mit Zwischensummen oben anzuzeigen.
3. Setzen Sie `regionField.showSubtotalAtTop` auf `false` und rufen Sie erneut `calculateData()` auf.
4. Lesen Sie das neue Layout und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie `rowFields.get(0)` erneut ab und lesen Sie `showSubtotalAtTop`. So wird veranschaulicht, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung belegt der Pivot-Bereich `E2:F12`:
- `E3` enthält `West` und `F3` enthält `60`.
- `E4` enthält `Q1` und `F4` enthält `40`.
- `E5` enthält `Q2` und `F5` enthält `20`.
- `E6` enthält `East`.
Nach der Änderung belegt der Pivot-Bereich `E2:F15`:
- `E3` bleibt `West`, aber `F3` ist leer.
- `E4` enthält `Q1` und `F4` enthält `40`.
- `E5` enthält `Q2` und `F5` enthält `20`.
- `E6` enthält `West Total` und `F6` enthält `60`.
- Die Gruppe `East` belegt die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe `North` belegt die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` enthält `Grand Total` und `F15` enthält `210`.
Die separaten Zwischensummenzeilen liegen unterhalb der Detailzeilen jeder Gruppe. Der Pivot-Bereich wächst um drei Zeilen, da jede der drei Regionsgruppen eine separate Zwischensummenzeile erhält.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/nodejs-cpp/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/nodejs-cpp/manual-sort-pivot-field/)
- [Elemente eines Pivot-Felds erweitern und reduzieren](/cells/de/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}