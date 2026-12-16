---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie mit Aspose.Cells for Python via .NET verschachtelte Layouts für Zeilenfelder einer PivotTable in der Gliederungsform, kompakten Form und tabellarischen Form ändern und PivotTable-Zwischensummen konfigurieren.
keywords: Aspose.Cells, Python via .NET, PivotTable, Pivot-Feld, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, Gliederungsform, kompakte Form, tabellarische Form, Zwischensummen
type: docs
weight: 130
url: /de/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, etwa `region` über `quarter`, werden die Elemente des inneren Felds unter den Elementen des äußeren Felds verschachtelt. Die auf dieser Seite dargestellten Standardwerte und Ergebnisse wurden mit Aspose.Cells for Python via .NET 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung durch drei `bool`-Eigenschaften mit Lese- und Schreibzugriff des äußeren `PivotField`. Diese Eigenschaften entsprechen den folgenden Optionen auf der Registerkarte **Layout & Drucken** im Excel-Dialogfeld **Feldeinstellungen**:
- `show_in_outline_form`: **Elementbeschriftungen in Gliederungsform anzeigen**
- `show_in_compact_form`: **Bezeichnungen des nächsten Felds in derselben Spalte anzeigen (kompakte Form)**
- `show_subtotal_at_top`: **Zwischensummen am Anfang der Gruppe anzeigen**
- **`PivotField.show_in_outline_form`**
  - Es handelt sich um eine `bool`-Eigenschaft mit Lese- und Schreibzugriff.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Durch Setzen auf `false` wird das Gliederungslayout deaktiviert, wodurch das tabellarische Layout entsteht.
  - Im tabellarischen Layout belegt das erste verschachtelte Element dieselbe Zeile wie die äußere Bezeichnung. Die äußere Bezeichnung wird in den nachfolgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zwischensummenzeile wie `West Total`.
- **`PivotField.show_in_compact_form`**
  - Es handelt sich um eine `bool`-Eigenschaft mit Lese- und Schreibzugriff.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Solange die Eigenschaft `true` ist, erscheinen die Bezeichnungen des verschachtelten Felds in derselben Spalte wie die Bezeichnungen des äußeren Felds.
  - Beim Setzen auf `false` erhält das verschachtelte Feld eine eigene Spalte, wodurch die nicht kompakte Gliederungsform entsteht.
  - Die kompakte Form ist ein Untermodus des Gliederungslayouts. Daher beeinflusst `show_in_compact_form` die Darstellung nur, solange `show_in_outline_form` `true` ist.
- **`PivotField.show_subtotal_at_top`**
  - Es handelt sich um eine `bool`-Eigenschaft mit Lese- und Schreibzugriff.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn die Eigenschaft `true` ist, wird die Zwischensumme eines äußeren Elements in dessen eigener Zeile am oberen Rand der Gruppe angezeigt.
  - Beim Setzen auf `false` wird die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile angezeigt. Diese ist mit dem Elementnamen und dem Zusatz `Total` beschriftet, beispielsweise `West Total`.

{{% alert color="primary" %}}
Die drei Eigenschaften wirken zusammen. `show_in_compact_form` beeinflusst die Darstellung nur, solange `show_in_outline_form` `true` ist. Das durch `show_in_outline_form = false` erzeugte tabellarische Layout zeigt die Zwischensummenzeilen unabhängig vom Wert von `show_subtotal_at_top` unterhalb der jeweiligen Gruppen an.
{{% /alert %}}

Wenden Sie diese Eigenschaften auf das äußere Zeilenfeld an, also das Feld, dessen Elemente das verschachtelte Feld enthalten. Rufen Sie nach dem Ändern einer Eigenschaft `pivot_table.calculate_data()` auf, damit der angezeigte PivotTable-Bereich das neue Layout widerspiegelt. Die Eigenschaftswerte werden in der PivotTable-Definition gespeichert und bleiben nach dem Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells bietet außerdem die folgenden parameterlosen Methoden für die gesamte PivotTable an:
- `pivot_table.show_in_compact_form()` setzt `show_in_outline_form` und `show_in_compact_form` für jedes Zeilenfeld auf `true`.
- `pivot_table.show_in_outline_form()` setzt `show_in_outline_form` für jedes Zeilenfeld auf `true` und `show_in_compact_form` auf `false`.
- `pivot_table.show_in_tabular_form()` setzt beide Eigenschaften für jedes Zeilenfeld auf `false`.
`show_in_tabular_form()` ist eine Methode von `PivotTable`. Bei einem einzelnen Feld wird das tabellarische Layout erreicht, indem Sie die Eigenschaft `show_in_outline_form` des Felds auf `false` setzen.

## **Mögliche Anwendungsfälle**
- **Verringern der horizontalen Breite:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird in der Gliederungsform breit, da jedes Feld eine Spalte belegt. Die kompakte Form hält die Zeilenbezeichnungen in einer Spalte und spart horizontalen Platz.
- **Erstellen einer tabellarischen Liste:** Einige Leser bevorzugen eine Liste, in der jede Gruppe mit der äußeren Bezeichnung und dem ersten inneren Element nebeneinander beginnt, mit den übrigen Detailzeilen fortfährt und mit einer separaten Zwischensummenzeile endet. Das Deaktivieren des Gliederungslayouts erzeugt dieses Ergebnis.
- **Erstellen von Berichten im Buchhaltungsstil:** In einem Bericht im Buchhaltungsstil muss möglicherweise jede Zwischensumme den Detailzeilen ihrer Gruppe folgen. Durch Setzen von `show_subtotal_at_top` auf `false` wird jede Zwischensumme an das Ende der Gruppe verschoben.

## **Verschachtelte Bezeichnungen in einer eigenen Spalte anzeigen**
`PivotField.show_in_compact_form` steuert, ob die Bezeichnungen des verschachtelten Felds in derselben Spalte wie die Bezeichnungen des äußeren Felds angezeigt werden. Eine mit Aspose.Cells erstellte PivotTable wird zunächst in kompakter Form angezeigt.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `pivot_table.calculate_data()` auf.
3. Lesen Sie das kompakte Standardlayout aus den angezeigten Zellen.
4. Setzen Sie `show_in_compact_form` am Feld `pivot_table.row_fields[0]` auf `false` und rufen Sie `pivot_table.calculate_data()` erneut auf.
5. Lesen Sie das Gliederungslayout und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Bezeichnung `quarter` befindet sich in Spalte E, die auch die Regionsbezeichnungen enthält, während die Werte in Spalte F stehen.
- Der angezeigte PivotTable-Bereich umfasst `E2:F12`.
Nachdem `show_in_compact_form` auf `false` gesetzt wurde, werden die verschachtelten Bezeichnungen in eine eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Bezeichnungen belegen nun die Spalte F, und die Werte belegen die Spalte G.
- Der angezeigte PivotTable-Bereich erweitert sich auf `E2:G12`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **Gliederungslayout deaktivieren**
`PivotField.show_in_outline_form` steuert, ob das Feld das Gliederungslayout verwendet. Beim Setzen der Eigenschaft auf `false` wird dieses Layout deaktiviert und es entsteht eine tabellarische Anordnung:
- Das erste verschachtelte Element belegt dieselbe Zeile wie die äußere Bezeichnung.
- Die äußere Bezeichnung wird in den nachfolgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zwischensummenzeile.
- `show_in_compact_form` hat keine Wirkung, solange `show_in_outline_form` `false` ist. Daher bleibt der Wert im Beispiel unverändert.
1. Erstellen Sie dieselbe Beispiel-PivotTable erneut.
2. Setzen Sie `show_in_outline_form` am Feld `pivot_table.row_fields[0]` auf `false` und rufen Sie `pivot_table.calculate_data()` auf.
3. Lesen Sie das tabellarische Layout aus den angezeigten Zellen.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout belegt `E2:G12`. Seine Überschriften sind `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die West-Gruppe umfasst die Zeilen 3–5:
- `E3` ist `West`, `F3` ist `Q1` und `G3` ist `40`.
- `F4` ist `Q2` und `G4` ist `20`. In Zeile 4 fehlt die Regionsbezeichnung.
- `E5` ist `West Total` und `G5` ist `60`.
Die East-Gruppe umfasst die Zeilen 6–8:
- `E6` ist `East`, `F6` ist `Q1` und `G6` ist `10`.
- `F7` ist `Q2` und `G7` ist `60`.
- `E8` ist `East Total` und `G8` ist `70`.
Die North-Gruppe umfasst die Zeilen 9–11:
- `E9` ist `North`, `F9` ist `Q1` und `G9` ist `30`.
- `F10` ist `Q2` und `G10` ist `50`.
- `E11` ist `North Total` und `G11` ist `80`.
`E12` ist `Grand Total` und `G12` ist `210`. Unabhängig vom Wert von `show_subtotal_at_top` erscheinen in diesem Layout separate Zwischensummenzeilen unterhalb der jeweiligen Gruppen.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.show_subtotal_at_top` steuert die Position der Zwischensumme eines äußeren Elements. Im kompakten Standardlayout ist die Eigenschaft `true`; die Zwischensumme eines äußeren Elements wird in dessen eigener Zeile am oberen Rand der Gruppe angezeigt. Wenn die Eigenschaft `false` ist, behält die Zeile des äußeren Elements ihre Bezeichnung, enthält jedoch keinen Wert. Es folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable erneut und rufen Sie `pivot_table.calculate_data()` auf.
2. Geben Sie `region_field.show_subtotal_at_top` aus und lesen Sie `F3`, um das Standardlayout mit Zwischensummen am oberen Rand zu veranschaulichen.
3. Setzen Sie `region_field.show_subtotal_at_top` auf `false` und rufen Sie `pivot_table.calculate_data()` erneut auf.
4. Lesen Sie das neue Layout und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie `pivot_table.row_fields[0]` erneut ab und lesen Sie `show_subtotal_at_top`, um zu veranschaulichen, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung umfasst der angezeigte PivotTable-Bereich `E2:F12`:
- `E3` ist `West` und `F3` ist `60`.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `East`.
Nach der Änderung umfasst der angezeigte PivotTable-Bereich `E2:F15`:
- `E3` bleibt `West`, aber `F3` ist leer.
- `E4` ist `Q1` und `F4` enthält `40`.
- `E5` ist `Q2` und `F5` enthält `20`.
- `E6` ist `West Total` und `F6` enthält `60`.
- Die East-Gruppe umfasst die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die North-Gruppe umfasst die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` ist `Grand Total` und `F15` ist `210`.
Die separaten Zwischensummenzeilen befinden sich am Ende jeder Gruppe. Der angezeigte PivotTable-Bereich umfasst drei zusätzliche Zeilen, da jede der drei regionalen Gruppen eine separate Zwischensummenzeile erhält.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/python-net/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/python-net/manual-sort-pivot-field/)
- [Elemente eines Pivot-Felds erweitern und reduzieren](/cells/de/python-net/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/python-net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}