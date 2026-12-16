---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati di una tabella pivot in Aspose.Cells for Python via Java, utilizzando il layout struttura, il layout compatto, il layout tabellare e subtotali configurabili per la tabella pivot.
keywords: Aspose.Cells, Python via Java, tabella pivot, campo pivot, showInOutlineForm, showInCompactForm, showSubtotalAtTop, layout struttura, layout compatto, layout tabellare, subtotali
type: docs
weight: 130
url: /it/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono posizionati nell'area di riga di un `PivotTable`, ad esempio `region` sopra `quarter`, gli elementi del campo interno sono annidati sotto gli elementi del campo esterno. I valori predefiniti e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for Python via Java 26.11.
Aspose.Cells controlla questo annidamento mediante tre proprietà `boolean` di lettura e scrittura del `PivotField` esterno. Queste proprietà corrispondono alle seguenti opzioni disponibili nella scheda **Layout e stampa** della finestra di dialogo Impostazioni campo di Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **Mostra le etichette degli elementi in layout struttura**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **Visualizza le etichette del campo successivo nella stessa colonna (layout compatto)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **Mostra i subtotali all'inizio del gruppo**
- **`PivotField.getShowInOutlineForm()` e `PivotField.setShowInOutlineForm(...)`**
  - Sono i membri `boolean` di lettura e scrittura.
  - Il valore predefinito di `getShowInOutlineForm()` è `true` in un `PivotTable` appena creato.
  - La chiamata a `setShowInOutlineForm(false)` disattiva il layout struttura e produce il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta del campo esterno, l'etichetta del campo esterno non viene ripetuta nelle successive righe di dettaglio e ogni gruppo termina con una riga di subtotale separata, ad esempio `West Total`.
- **`PivotField.getShowInCompactForm()` e `PivotField.setShowInCompactForm(...)`**
  - Sono i membri `boolean` di lettura e scrittura.
  - Il valore predefinito di `getShowInCompactForm()` è `true` in un `PivotTable` appena creato.
  - Quando la proprietà è impostata su `true`, le etichette del campo annidato vengono visualizzate nella stessa colonna delle etichette del campo esterno.
  - La chiamata a `setShowInCompactForm(false)` assegna al campo annidato una colonna dedicata, producendo il layout struttura non compatto.
  - Il layout compatto è una modalità secondaria del layout struttura. Pertanto, `getShowInCompactForm()` influisce sulla visualizzazione solo finché `getShowInOutlineForm()` rimane impostato su `true`.
- **`PivotField.getShowSubtotalAtTop()` e `PivotField.setShowSubtotalAtTop(...)`**
  - Sono i membri `boolean` di lettura e scrittura.
  - Il valore predefinito di `getShowSubtotalAtTop()` è `true` in un `PivotTable` appena creato.
  - Quando la proprietà è impostata su `true`, il subtotale di un elemento del campo esterno viene visualizzato sulla riga dell'elemento stesso, all'inizio del relativo gruppo.
  - La chiamata a `setShowSubtotalAtTop(false)` colloca il subtotale dopo le righe di dettaglio del gruppo, in una riga separata con un'etichetta formata dal nome dell'elemento seguito dalla parola `Total`, ad esempio `West Total`.

{{% alert color="primary" %}}
Le tre proprietà interagiscono tra loro. `getShowInCompactForm()` influisce sulla visualizzazione solo finché `getShowInOutlineForm()` è `true`, mentre il layout tabellare prodotto da `setShowInOutlineForm(false)` mostra le righe di subtotale sotto i rispettivi gruppi, indipendentemente dal valore di `getShowSubtotalAtTop()`.
{{% /alert %}}

Applica queste proprietà al campo di riga esterno, cioè al campo i cui elementi contengono il campo annidato. Dopo aver modificato una proprietà, chiama `PivotTable.calculateData()` in modo che l'intervallo renderizzato della `PivotTable` rifletta il nuovo layout. I valori delle proprietà vengono memorizzati nella definizione del `PivotTable` e rimangono invariati dopo il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells fornisce inoltre le seguenti scorciatoie senza parametri per l'intera tabella:
- `PivotTable.showInCompactForm()` attiva il layout struttura e il layout compatto per ogni campo di riga.
- `PivotTable.showInOutlineForm()` attiva il layout struttura e disattiva il layout compatto per ogni campo di riga.
- `PivotTable.showInTabularForm()` disattiva entrambi i layout per ogni campo di riga.
`showInTabularForm()` è un metodo di `PivotTable`. Per un singolo campo, il layout tabellare si ottiene chiamando `setShowInOutlineForm(false)` sul campo stesso.

## **Possibili casi d'uso**
- **Riduzione della larghezza orizzontale:** un report con diversi campi di riga annidati diventa largo nel layout struttura perché ogni campo occupa una colonna. Il layout compatto mantiene le etichette di riga in una sola colonna e risparmia spazio orizzontale.
- **Creazione di un elenco tabellare:** alcuni lettori preferiscono un elenco in cui ogni gruppo inizia con l'etichetta del campo esterno affiancata al primo elemento del campo interno, prosegue con le righe di dettaglio rimanenti e termina con una riga di subtotale separata. La disattivazione del layout struttura produce questo risultato.
- **Creazione di report in stile contabile:** un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del relativo gruppo. La chiamata a `setShowSubtotalAtTop(false)` sposta ogni subtotale in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.getShowInCompactForm()` controlla se le etichette del campo annidato condividono la colonna del campo esterno. Un `PivotTable` creato con Aspose.Cells viene inizializzato nel layout compatto.
1. Crea la cartella di lavoro di esempio e il `PivotTable`.
2. Aggiungi `region` e quindi `quarter` all'area di riga, aggiungi `sales` all'area dei dati e chiama `calculateData()`.
3. Leggi il layout compatto predefinito dalle celle renderizzate.
4. Chiama `setShowInCompactForm(false)` su `pivotTable.getRowFields().get(0)`, quindi chiama nuovamente `calculateData()`.
5. Leggi il layout struttura e salva la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del campo `quarter` condivide la colonna E con le etichette delle regioni, mentre i valori occupano la colonna F.
- L'area renderizzata della tabella pivot occupa `E2:F12`.
Dopo aver chiamato `setShowInCompactForm(false)`, le etichette annidate vengono spostate in una colonna propria, mentre il layout struttura rimane abilitato. Il layout è quindi il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F e i valori occupano la colonna G.
- L'area renderizzata della tabella pivot si estende fino a `E2:G12`.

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

## **Disattivare il layout struttura**
`PivotField.getShowInOutlineForm()` controlla se il campo utilizza il layout struttura. La chiamata a `setShowInOutlineForm(false)` disattiva tale layout e produce una disposizione tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta del campo esterno.
- L'etichetta del campo esterno non viene ripetuta nelle righe di dettaglio successive del gruppo.
- Ogni gruppo termina con una riga di subtotale separata.
- `getShowInCompactForm()` non ha alcun effetto mentre `getShowInOutlineForm()` è `false`, quindi l'esempio ne mantiene il valore predefinito.
1. Crea da zero lo stesso `PivotTable` di esempio.
2. Chiama `setShowInOutlineForm(false)` su `pivotTable.getRowFields().get(0)` e chiama `calculateData()`.
3. Leggi il layout tabellare dalle celle renderizzate.
4. Salva la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo `West` occupa le righe 3–5:
- `E3` contiene `West`, `F3` contiene `Q1` e `G3` contiene `40`.
- `F4` contiene `Q2` e `G4` contiene `20`. L'etichetta della regione è assente dalla riga 4.
- `E5` contiene `West Total` e `G5` contiene `60`.
Il gruppo `East` occupa le righe 6–8:
- `E6` contiene `East`, `F6` contiene `Q1` e `G6` contiene `10`.
- `F7` contiene `Q2` e `G7` contiene `60`.
- `E8` contiene `East Total` e `G8` contiene `70`.
Il gruppo `North` occupa le righe 9–11:
- `E9` contiene `North`, `F9` contiene `Q1` e `G9` contiene `30`.
- `F10` contiene `Q2` e `G10` contiene `50`.
- `E11` contiene `North Total` e `G11` contiene `80`.
`E12` contiene `Grand Total` e `G12` contiene `210`. In questo layout, le righe di subtotale separate vengono visualizzate sotto i rispettivi gruppi, indipendentemente dal valore di `getShowSubtotalAtTop()`.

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

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.getShowSubtotalAtTop()` controlla la posizione del subtotale di un elemento esterno. Nel layout compatto predefinito la proprietà è `true` e il subtotale di una regione viene visualizzato sulla riga della regione stessa, all'inizio del relativo gruppo. Quando la proprietà è `false`, la riga della regione conserva l'etichetta ma non contiene alcun valore, le righe di dettaglio la seguono e una riga separata, ad esempio `West Total`, chiude il gruppo.
1. Crea da zero il `PivotTable` di esempio e chiama `calculateData()`.
2. Stampa `regionField.getShowSubtotalAtTop()` e leggi `F3` per mostrare il layout predefinito con i subtotali in alto.
3. Chiama `setShowSubtotalAtTop(false)` su `regionField` e chiama nuovamente `calculateData()`.
4. Leggi il nuovo layout e salva la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricarica la cartella di lavoro salvata, ottieni nuovamente `getRowFields().get(0)` e leggi `getShowSubtotalAtTop()` per mostrare che l'impostazione è memorizzata nel `PivotTable`.
Prima della modifica, l'area renderizzata della tabella pivot occupa `E2:F12`:
- `E3` contiene `West` e `F3` contiene `60`.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `East`.
Dopo la modifica, l'area renderizzata della tabella pivot occupa `E2:F15`:
- `E3` contiene ancora `West`, ma `F3` è vuota.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `West Total` e `F6` contiene `60`.
- Il gruppo `East` occupa le righe 7–10 e termina con `East Total` e `70` nella riga 10.
- Il gruppo `North` occupa le righe 11–14 e termina con `North Total` e `80` nella riga 14.
- `E15` contiene `Grand Total` e `F15` contiene `210`.
Le righe di subtotale separate si trovano in fondo a ogni gruppo. L'area renderizzata della tabella pivot cresce di tre righe, poiché a ciascuno dei tre gruppi regionali viene aggiunta una riga di subtotale separata.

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

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/python-java/auto-sort-pivot-field/)
- [Ordinamento manuale del campo pivot](/cells/it/python-java/manual-sort-pivot-field/)
- [Espansione e compressione degli elementi del campo pivot](/cells/it/python-java/expand-and-collapse-pivot-field-items/)
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/python-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi del campo pivot](/cells/it/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}