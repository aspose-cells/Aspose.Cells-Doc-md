---
title: Layout eines Pivot-Felds ändern
linktitle: Layout ändern
description: Erfahren Sie, wie Sie die Layouts verschachtelter PivotTable-Zeilenfelder in Aspose.Cells for .NET mithilfe der Gliederungsform, der Kompaktform, der tabellarischen Form sowie konfigurierbarer Zwischensummen der PivotTable ändern.
keywords: Aspose.Cells, .NET, PivotTable, Pivot-Feld, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, Gliederungsform, Kompaktform, tabellarische Form, Zwischensummen
type: docs
weight: 130
url: /de/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Wenn zwei oder mehr Felder im Zeilenbereich einer PivotTable platziert werden, wie etwa `region` über `quarter`, werden die Elemente des inneren Feldes unter den Elementen des äußeren Feldes verschachtelt. Die auf dieser Seite gezeigten Standardwerte und dargestellten Ergebnisse wurden mit Aspose.Cells for .NET 26.11 geprüft.
Aspose.Cells steuert diese Verschachtelung durch drei les- und schreibbare `bool`-Eigenschaften des äußeren `PivotField`. Diese Eigenschaften entsprechen den folgenden Optionen im Tab **Layout und Drucken** des Excel-Dialogfelds „Feldeinstellungen“:
- `ShowInOutlineForm`: **Elementbeschriftungen in Gliederungsform anzeigen**
- `ShowInCompactForm`: **Beschriftungen des nächsten Felds in derselben Spalte anzeigen (Kompaktform)**
- `ShowSubtotalAtTop`: **Zwischensummen am Gruppenanfang anzeigen**
- **`PivotField.ShowInOutlineForm`**
  - Dies ist eine les- und schreibbare `bool`-Eigenschaft.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn Sie sie auf `false` setzen, wird das Gliederungslayout deaktiviert und das tabellarische Layout erzeugt.
  - Im tabellarischen Layout teilt sich das erste verschachtelte Element seine Zeile mit der äußeren Beschriftung, die äußere Beschriftung wird in den folgenden Detailzeilen nicht wiederholt, und jede Gruppe endet mit einer separaten Zeile für die Zwischensumme, etwa `West Total`.
- **`PivotField.ShowInCompactForm`**
  - Dies ist eine les- und schreibbare `bool`-Eigenschaft.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Während die Eigenschaft `true` ist, erscheinen die Beschriftungen des verschachtelten Feldes in derselben Spalte wie die Beschriftungen des äußeren Feldes.
  - Wenn Sie sie auf `false` setzen, erhält das verschachtelte Feld eine eigene Spalte, wodurch die nicht kompakte Gliederungsform entsteht.
  - Die Kompaktform ist ein Untermodus des Gliederungslayouts. Daher wirkt sich `ShowInCompactForm` nur auf die Darstellung aus, solange `ShowInOutlineForm` `true` bleibt.
- **`PivotField.ShowSubtotalAtTop`**
  - Dies ist eine les- und schreibbare `bool`-Eigenschaft.
  - Ihr Standardwert ist bei einer neu erstellten PivotTable `true`.
  - Wenn sie `true` ist, erscheint die Zwischensumme eines äußeren Elements in der eigenen Zeile dieses Elements am Anfang seiner Gruppe.
  - Beim Setzen auf `false` wird die Zwischensumme nach den Detailzeilen der Gruppe in einer separaten Zeile platziert, die mit dem Elementnamen und dem Wort `Total` beschriftet ist, etwa `West Total`.

{{% alert color="primary" %}}
Die drei Eigenschaften wirken aufeinander ein. `ShowInCompactForm` beeinflusst die Darstellung nur, solange `ShowInOutlineForm` `true` ist, und das durch `ShowInOutlineForm = false` erzeugte tabellarische Layout zeigt die Zeilen der Zwischensummen unabhängig vom Wert von `ShowSubtotalAtTop` unterhalb ihrer Gruppen an.
{{% /alert %}}

Wenden Sie diese Eigenschaften auf das äußere Zeilenfeld an, also auf das Feld, dessen Elemente das verschachtelte Feld enthalten. Nachdem Sie eine Eigenschaft geändert haben, rufen Sie `PivotTable.CalculateData()` auf, damit der dargestellte Bereich der PivotTable das neue Layout widerspiegelt. Die Eigenschaftswerte werden in der PivotTable-Definition gespeichert und bleiben beim Speichern und erneuten Laden der Arbeitsmappe erhalten.
Aspose.Cells stellt außerdem die folgenden parameterlosen Kurzbefehle für die gesamte Tabelle bereit:
- `PivotTable.ShowInCompactForm()` setzt `ShowInOutlineForm` und `ShowInCompactForm` in jedem Zeilenfeld auf `true`.
- `PivotTable.ShowInOutlineForm()` setzt `ShowInOutlineForm` in jedem Zeilenfeld auf `true` und `ShowInCompactForm` auf `false`.
- `PivotTable.ShowInTabularForm()` setzt beide Eigenschaften in jedem Zeilenfeld auf `false`.
`ShowInTabularForm()` ist eine `PivotTable`-Methode. Für ein einzelnes Feld wird das tabellarische Layout erreicht, indem Sie die Eigenschaft `ShowInOutlineForm` dieses Feldes auf `false` setzen.

## **Mögliche Anwendungsfälle**
- **Reduzieren der horizontalen Breite:** Ein Bericht mit mehreren verschachtelten Zeilenfeldern wird in der Gliederungsform breit, da jedes Feld eine Spalte belegt. Die Kompaktform hält die Zeilenbeschriftungen in einer Spalte und spart horizontalen Platz.
- **Erstellen einer tabellarischen Liste:** Einige Leser bevorzugen eine Liste, in der jede Gruppe mit der äußeren Beschriftung und dem ersten inneren Element nebeneinander beginnt, mit den übrigen Detailzeilen fortgesetzt wird und mit einer separaten Zeile für die Zwischensumme endet. Das Deaktivieren des Gliederungslayouts erzeugt dieses Ergebnis.
- **Erstellen von Berichten im Rechnungswesenstil:** Ein Bericht im Rechnungswesenstil muss möglicherweise jede Zwischensumme nach den Detailzeilen ihrer Gruppe anzeigen. Wenn Sie `ShowSubtotalAtTop` auf `false` setzen, wird jede Zwischensumme an das Ende der Gruppe verschoben.

## **Verschachtelte Beschriftungen in einer separaten Spalte anzeigen**
`PivotField.ShowInCompactForm` steuert, ob die Beschriftungen des verschachtelten Feldes die Spalte des äußeren Feldes gemeinsam nutzen. Eine mit Aspose.Cells erstellte PivotTable beginnt in der Kompaktform.
1. Erstellen Sie die Beispielarbeitsmappe und die PivotTable.
2. Fügen Sie `region` und anschließend `quarter` zum Zeilenbereich hinzu, fügen Sie `sales` zum Datenbereich hinzu und rufen Sie `CalculateData()` auf.
3. Lesen Sie das Standardlayout in Kompaktform aus den dargestellten Zellen aus.
4. Setzen Sie `ShowInCompactForm` in `pivotTable.RowFields[0]` auf `false` und rufen Sie anschließend erneut `CalculateData()` auf.
5. Lesen Sie das Gliederungslayout aus und speichern Sie die Arbeitsmappe als `outputPivotFieldOutlineForm.xlsx`.
Vor der Änderung sieht das Layout wie folgt aus:
- `E2` enthält `Row Labels`.
- `E4` enthält `Q1`.
- `F3` enthält `60`.
- Die Quartalsbeschriftung teilt sich Spalte E mit den Regionsbeschriftungen, während die Werte Spalte F belegen.
- Der dargestellte Pivot-Bereich belegt `E2:F12`.
Nachdem `ShowInCompactForm` auf `false` gesetzt wurde, werden die verschachtelten Beschriftungen in eine eigene Spalte verschoben, während das Gliederungslayout aktiviert bleibt. Das Layout sieht dann wie folgt aus:
- `F2` enthält `quarter`.
- `F4` enthält `Q1`.
- `G3` enthält `60`.
- Die verschachtelten Beschriftungen belegen nun Spalte F, während die Werte Spalte G belegen.
- Der dargestellte Pivot-Bereich wächst auf `E2:G12` an.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Gliederungslayout deaktivieren**
`PivotField.ShowInOutlineForm` steuert, ob das Feld das Gliederungslayout verwendet. Wenn Sie die Eigenschaft auf `false` setzen, wird dieses Layout deaktiviert und es entsteht eine tabellarische Anordnung:
- Das erste verschachtelte Element teilt sich eine Zeile mit der äußeren Beschriftung.
- Die äußere Beschriftung wird in den folgenden Detailzeilen der Gruppe nicht wiederholt.
- Jede Gruppe endet mit einer separaten Zeile für die Zwischensumme.
- `ShowInCompactForm` hat keine Wirkung, solange `ShowInOutlineForm` `false` ist, daher bleibt sie im Beispiel auf ihrem Standardwert.
1. Erstellen Sie dieselbe Beispiel-PivotTable von Grund auf.
2. Setzen Sie `ShowInOutlineForm` in `pivotTable.RowFields[0]` auf `false` und rufen Sie `CalculateData()` auf.
3. Lesen Sie das tabellarische Layout aus den dargestellten Zellen aus.
4. Speichern Sie die Arbeitsmappe als `outputPivotFieldTabularLayout.xlsx`.
Das tabellarische Layout belegt `E2:G12`. Seine Überschriften sind `Row Labels` in `E2`, `quarter` in `F2` und `Sum of sales` in `G2`.
Die Gruppe `West` belegt die Zeilen 3–5:
- `E3` ist `West`, `F3` ist `Q1` und `G3` ist `40`.
- `F4` ist `Q2` und `G4` ist `20`. In Zeile 4 fehlt die Regionsbeschriftung.
- `E5` ist `West Total` und `G5` ist `60`.
Die Gruppe `East` belegt die Zeilen 6–8:
- `E6` ist `East`, `F6` ist `Q1` und `G6` ist `10`.
- `F7` ist `Q2` und `G7` ist `60`.
- `E8` ist `East Total` und `G8` ist `70`.
Die Gruppe `North` belegt die Zeilen 9–11:
- `E9` ist `North`, `F9` ist `Q1` und `G9` ist `30`.
- `F10` ist `Q2` und `G10` ist `50`.
- `E11` ist `North Total` und `G11` ist `80`.
`E12` ist `Grand Total` und `G12` ist `210`. In diesem Layout erscheinen unabhängig vom Wert von `ShowSubtotalAtTop` separate Zeilen für Zwischensummen unterhalb der jeweiligen Gruppen.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Zwischensummen unterhalb der Detailzeilen anzeigen**
`PivotField.ShowSubtotalAtTop` steuert die Position der Zwischensumme eines äußeren Elements. Im kompakten Standardlayout ist die Eigenschaft `true`, und die Zwischensumme einer Region erscheint in der eigenen Zeile der Region am Anfang ihrer Gruppe. Wenn die Eigenschaft `false` ist, behält die Regionszeile ihre Beschriftung, enthält jedoch keinen Wert, es folgen die Detailzeilen, und eine separate Zeile wie `West Total` schließt die Gruppe ab.
1. Erstellen Sie die Beispiel-PivotTable von Grund auf und rufen Sie `CalculateData()` auf.
2. Drucken Sie `regionField.ShowSubtotalAtTop` und lesen Sie `F3` aus, um das Standardlayout mit Zwischensummen oben anzuzeigen.
3. Setzen Sie `regionField.ShowSubtotalAtTop` auf `false` und rufen Sie anschließend erneut `CalculateData()` auf.
4. Lesen Sie das neue Layout aus und speichern Sie die Arbeitsmappe als `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Laden Sie die gespeicherte Arbeitsmappe erneut, rufen Sie `RowFields[0]` erneut ab und lesen Sie `ShowSubtotalAtTop` aus, um zu zeigen, dass die Einstellung in der PivotTable gespeichert ist.
Vor der Änderung belegt der Pivot-Bereich `E2:F12`:
- `E3` ist `West` und `F3` ist `60`.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `East`.
Nach der Änderung belegt der Pivot-Bereich `E2:F15`:
- `E3` bleibt `West`, `F3` ist jedoch leer.
- `E4` ist `Q1` und `F4` ist `40`.
- `E5` ist `Q2` und `F5` ist `20`.
- `E6` ist `West Total` und `F6` ist `60`.
- Die Gruppe `East` belegt die Zeilen 7–10 und endet in Zeile 10 mit `East Total` und `70`.
- Die Gruppe `North` belegt die Zeilen 11–14 und endet in Zeile 14 mit `North Total` und `80`.
- `E15` ist `Grand Total` und `F15` ist `210`.
Die separaten Zeilen für Zwischensummen stehen am Ende jeder Gruppe. Der Pivot-Bereich wird um drei Zeilen höher, da jede der drei regionalen Gruppen eine separate Zeile für die Zwischensumme erhält.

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
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/net/auto-sort-pivot-field/)
- [Pivot-Feld manuell sortieren](/cells/de/net/manual-sort-pivot-field/)
- [Pivot-Feld-Elemente erweitern und reduzieren](/cells/de/net/expand-and-collapse-pivot-field-items/)
- [Pivot-Felder in der PivotTable gruppieren](/cells/de/net/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feld-Elementen](/cells/de/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}