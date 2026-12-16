---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie die Layouts verschachtelter PivotTable-Zeilenfelder in Aspose.Cells for Python via Java mithilfe der Gliederungsform, der Kompaktform, der tabellarischen Form und konfigurierbarer PivotTable-Zwischensummen ändern.
keywords: Aspose.Cells, Python via Java, PivotTable, Pivot-Feld, showInOutlineForm, showInCompactForm, showSubtotalAtTop, Gliederungsform, Kompaktform, tabellarische Form, Zwischensummen
type: docs
weight: 130
url: /de/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, wie etwa `region` über `quarter`, werden die Einträge des inneren Felds unter den Einträgen des äußeren Felds verschachtelt. Die Standardwerte und die auf dieser Seite dargestellten Ergebnisse wurden mit Aspose.Cells for Python via Java 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung mithilfe von drei les- und schreibbaren `boolean`-Eigenschaften des äußeren `PivotField`. Diese Eigenschaften entsprechen den folgenden Optionen auf der Registerkarte **Layout & Druck** im Dialogfeld „Feldeinstellungen“ von Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **Elementbezeichnungen in Gliederungsform anzeigen**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **Bezeichnungen des nächsten Felds in derselben Spalte anzeigen (Kompaktform)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **Zwischensummen oben in der Gruppe anzeigen**
- **`PivotField.getShowInOutlineForm()` und `PivotField.setShowInOutlineForm(...)`**
  - Dies sind die Getter und Setter für den Typ `boolean`.
  - Für eine neu erstellte PivotTable ist der Standardwert von `getShowInOutlineForm()` `true`.
  - Der Aufruf von `setShowInOutlineForm(false)` deaktiviert das Gliederungs-Layout und erzeugt das tabellarische Layout.
  - Im tabellarischen Layout befindet sich der erste verschachtelte Eintrag in derselben Zeile wie die Beschriftung des äußeren Felds. Die Beschriftung des äußeren Felds wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile wie `West Total`.
- **`PivotField.getShowInCompactForm()` und `PivotField.setShowInCompactForm(...)`**
  - Dies sind die Getter und Setter für den Typ `boolean`.
  - Für eine neu erstellte PivotTable ist der Standardwert von `getShowInCompactForm()` `true`.
  - Wenn die Eigenschaft `true` ist, werden die Bezeichnungen des verschachtelten Felds in derselben Spalte angezeigt wie die Bezeichnungen des äußeren Felds.
  - Der Aufruf von `setShowInCompactForm(false)` weist dem verschachtelten Feld eine eigene Spalte zu und erzeugt die nicht kompakte Gliederungsform.
  - Die Kompaktform ist ein spezieller Modus innerhalb des Gliederungs-Layouts. Daher beeinflusst `getShowInCompactForm()` die Darstellung nur, solange `getShowInOutlineForm()` `true` ist.
- **`PivotField.getShowSubtotalAtTop()` und `PivotField.setShowSubtotalAtTop(...)`**
  - Dies sind die Getter und Setter für den Typ `boolean`.
  - Für eine neu erstellte PivotTable ist der Standardwert von `getShowSubtotalAtTop()` `true`.
  - Wenn die Eigenschaft `true` ist, erscheint die Zwischensumme eines äußeren Eintrags in der eigenen Zeile dieses Eintrags am Anfang seiner Gruppe.
  - Der Aufruf von `setShowSubtotalAtTop(false)` platziert die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile, die mit dem Namen des Eintrags, gefolgt von `Total`, beschriftet ist, beispielsweise `West Total`.

{{% alert color="primary" %}}
Die drei Eigenschaften beeinflussen sich gegenseitig. `getShowInCompactForm()` beeinflusst die Darstellung nur, solange `getShowInOutlineForm()` `true` ist; das durch `setShowInOutlineForm(false)` erzeugte tabellarische Layout zeigt die Zwischensummenzeilen unabhängig vom Wert von `getShowSubtotalAtTop()` unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Eigenschaften auf das äußere Zeilenfeld an, also auf das Feld, dessen Einträge das verschachtelte Feld enthalten. Nachdem Sie eine Eigenschaft geändert haben, rufen Sie `PivotTable.calculateData()` auf, damit der dargestellte PivotTable-Bereich das neue Layout widerspiegelt. Die Eigenschaftswerte werden in der PivotTable-Definition gespeichert und beim Speichern und erneuten Laden der Arbeitsmappe beibehalten.
Aspose.Cells bietet außerdem die folgenden parameterlosen Methoden, die für die gesamte PivotTable gelten:
- `PivotTable.showInCompactForm()` aktiviert sowohl die Gliederungsform als auch die Kompaktform für jedes Zeilenfeld.
- `PivotTable.showInOutlineForm()` aktiviert die Gliederungsform und deaktiviert die Kompaktform für jedes Zeilenfeld.
- `PivotTable.showInTabularForm()` deaktiviert für jedes Zeilenfeld sowohl die Gliederungsform als auch die Kompaktform.
`showInTabularForm()` ist eine Methode von `PivotTable`. Für ein einzelnes Feld wird das tabellarische Layout erreicht, indem `setShowInOutlineForm(false)` für dieses Feld aufgerufen wird.

## **Mögliche Anwendungsfälle**
- **Reduzierung der horizontalen Breite:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird in der Gliederungsform breit, da jedes Feld eine Spalte belegt. Die Kompaktform hält die Zeilenbeschriftungen in einer Spalte zusammen und spart horizontalen Platz.
- **Erstellung einer tabellarischen Auflistung:** Einige Leser bevorzugen eine Auflistung, in der jede Gruppe mit der äußeren Beschriftung und dem ersten inneren Eintrag nebeneinander beginnt, mit den übrigen Detailzeilen fortfährt und mit einer separaten Zwischensummenzeile endet. Das Deaktivieren des Gliederungs-Layouts erzeugt dieses Ergebnis.
- **Erstellung von Berichten im Buchhaltungsstil:** Ein Bericht im Buchhaltungsstil erfordert möglicherweise, dass jede Zwischensumme den Detailzeilen ihrer Gruppe folgt. Der Aufruf von `setShowSubtotalAtTop(false)` verschiebt jede Zwischensumme an das Ende der Gruppe.

## **Verschachtelte Bezeichnungen in einer separaten Spalte anzeigen**
`PivotField.getShowInCompactForm()` steuert, ob die Bezeichnungen des verschachtelten Felds in derselben Spalte wie die Bezeichnungen des äußeren Felds angezeigt werden. Eine mit Aspose.Cells erstellte PivotTable startet in der Kompaktform.
1. Erstellen Sie die Beispielarbeitsmappe und die zugehörige PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `calculateData()` auf.
3. Lesen Sie das kompakte Standardlayout aus den dargestellten Zellen ab.
4. Rufen Sie `setShowInCompactForm(false)` für `pivotTable.getRowFields().get(0)` auf und rufen Sie anschließend erneut `calculateData()` auf.
5. Lesen Sie das Gliederungs-Layout ab und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbeschriftung wird in derselben Spalte E wie die Regionsbeschriftungen angezeigt, während die Werte die Spalte F belegen.
- Der dargestellte PivotTable-Bereich belegt `E2:F12`.
Nach dem Aufruf von `setShowInCompactForm(false)` werden die verschachtelten Bezeichnungen in eine eigene Spalte verschoben, während das Gliederungs-Layout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Bezeichnungen belegen nun Spalte F, die Werte belegen Spalte G.
- Der dargestellte PivotTable-Bereich wächst auf `E2:G12`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **Gliederungs-Layout deaktivieren**
`PivotField.getShowInOutlineForm()` steuert, ob das Feld das Gliederungs-Layout verwendet. Der Aufruf von `setShowInOutlineForm(false)` deaktiviert dieses Layout und erzeugt eine tabellarische Anordnung:
- Der erste verschachtelte Eintrag befindet sich in derselben Zeile wie die Beschriftung des äußeren Felds.
- Die Beschriftung des äußeren Felds wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `getShowInCompactForm()` hat keine Wirkung, solange `getShowInOutlineForm()` `false` ist; daher wird im Beispiel der Standardwert beibehalten.
1. Erstellen Sie dieselbe Beispiel-PivotTable neu.
2. Rufen Sie `setShowInOutlineForm(false)` für `pivotTable.getRowFields().get(0)` auf und rufen Sie anschließend `calculateData()` auf.
3. Lesen Sie das tabellarische Layout aus den dargestellten Zellen ab.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout belegt `E2:G12`. Die Kopfzeilen lauten `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe `West` belegt die Zeilen 3–5:
- `E3` ist `West`, `F3` ist `Q1` und `G3` ist `40`.
- `F4` ist `Q2` und `G4` ist `20`. Die Regionsbezeichnung fehlt in Zeile 4.
- `E5` ist `West Total` und `G5` ist `60`.
Die Gruppe `East` belegt die Zeilen 6–8:
- `E6` ist `East`, `F6` ist `Q1` und `G6` ist `10`.
- `F7` ist `Q2` und `G7` ist `60`.
- `E8` ist `East Total` und `G8` ist `70`.
Die Gruppe `North` belegt die Zeilen 9–11:
- `E9` ist `North`, `F9` ist `Q1` und `G9` ist `30`.
- `F10` ist `Q2` und `G10` ist `50`.
- `E11` ist `North Total` und `G11` ist `80`.
`E12` ist `Grand Total` und `G12` ist `210`. In diesem Layout erscheinen unabhängig vom Wert von `getShowSubtotalAtTop()` eigenständige Zwischensummenzeilen unterhalb der jeweiligen Gruppen.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.getShowSubtotalAtTop()` steuert die Position der Zwischensumme eines äußeren Eintrags. Im kompakten Standardlayout ist die Eigenschaft `true`; die Zwischensumme einer Region erscheint in der Zeile der Region am Anfang ihrer Gruppe. Ist die Eigenschaft `false`, bleibt die Beschriftung der Regionszeile erhalten, die Zelle enthält jedoch keinen Wert. Anschließend folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable neu und rufen Sie `calculateData()` auf.
2. Geben Sie `regionField.getShowSubtotalAtTop()` aus und lesen Sie `F3` aus, um das Standardlayout mit Zwischensummen oben anzuzeigen.
3. Rufen Sie `setShowSubtotalAtTop(false)` für `regionField` auf und rufen Sie anschließend erneut `calculateData()` auf.
4. Lesen Sie das neue Layout ab und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, ermitteln Sie `getRowFields().get(0)` erneut und lesen Sie `getShowSubtotalAtTop()` aus, um zu veranschaulichen, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung umfasst der PivotTable-Bereich `E2:F12`:
- `E3` ist `West` und `F3` ist `60`.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `East`.
Nach der Änderung umfasst der PivotTable-Bereich `E2:F15`:
- `E3` bleibt `West`, `F3` ist jedoch leer.
- `E4` ist `Q1` und `F4` enthält `40`.
- `E5` ist `Q2` und `F5` enthält `20`.
- `E6` ist `West Total` und `F6` enthält `60`.
- Die Gruppe `East` belegt die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe `North` belegt die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` ist `Grand Total` und `F15` ist `210`.
Die eigenständigen Zwischensummenzeilen stehen unterhalb der Detailzeilen jeder Gruppe. Der PivotTable-Bereich umfasst drei Zeilen mehr, da jede der drei regionalen Gruppen eine eigene Zwischensummenzeile erhält.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/python-java/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/python-java/manual-sort-pivot-field/)
- [Elemente eines Pivot-Felds erweitern und reduzieren](/cells/de/python-java/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/python-java/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung der Elemente eines Pivot-Felds](/cells/de/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}