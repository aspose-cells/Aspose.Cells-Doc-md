---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come cambiare il layout dei campi di riga annidati di una PivotTable in Aspose.Cells for Python via .NET, utilizzando il formato struttura, il formato compatto, il formato tabellare e i subtotali configurabili della tabella pivot.
keywords: Aspose.Cells, Python via .NET, tabella pivot, campo pivot, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, formato struttura, formato compatto, formato tabellare, subtotali
type: docs
weight: 130
url: /it/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono posizionati nell'area di riga di una PivotTable, ad esempio `region` sopra `quarter`, gli elementi del campo interno sono annidati sotto gli elementi del campo esterno. I valori predefiniti e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for Python via .NET 26.11.
Aspose.Cells controlla questo annidamento mediante tre proprietà `bool` accessibili in lettura e in scrittura del `PivotField` esterno. Queste proprietà corrispondono alle seguenti opzioni della scheda **Layout e stampa** nella finestra di dialogo Impostazioni campo di Excel:
- `show_in_outline_form`: **Mostrare le etichette degli elementi in formato struttura**
- `show_in_compact_form`: **Visualizzare le etichette del campo successivo nella stessa colonna (formato compatto)**
- `show_subtotal_at_top`: **Mostrare i subtotali all'inizio del gruppo**
- **`PivotField.show_in_outline_form`**
  - È una proprietà `bool` accessibile in lettura e in scrittura.
  - Il suo valore predefinito è `true` in una PivotTable appena creata.
  - L'impostazione su `false` disattiva il layout struttura e produce il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta esterna, l'etichetta esterna non viene ripetuta nelle righe di dettaglio successive e ogni gruppo termina con una riga di subtotale separata, ad esempio `West Total`.
- **`PivotField.show_in_compact_form`**
  - È una proprietà `bool` accessibile in lettura e in scrittura.
  - Il suo valore predefinito è `true` in una PivotTable appena creata.
  - Finché la proprietà è `true`, le etichette del campo annidato vengono visualizzate nella stessa colonna delle etichette del campo esterno.
  - L'impostazione su `false` assegna al campo annidato una colonna propria, producendo il formato struttura non compatto.
  - Il formato compatto è una sotto-modalità del layout struttura. Pertanto, `show_in_compact_form` influisce sulla visualizzazione solo finché `show_in_outline_form` rimane `true`.
- **`PivotField.show_subtotal_at_top`**
  - È una proprietà `bool` accessibile in lettura e in scrittura.
  - Il suo valore predefinito è `true` in una PivotTable appena creata.
  - Quando è `true`, il subtotale di un elemento esterno viene visualizzato nella riga dell'elemento stesso, all'inizio del gruppo.
  - L'impostazione su `false` colloca il subtotale dopo le righe di dettaglio del gruppo, in una riga separata etichettata con il nome dell'elemento seguito dalla parola `Total`, ad esempio `West Total`.

{{% alert color="primary" %}}
Le tre proprietà interagiscono. `show_in_compact_form` influisce sulla visualizzazione solo finché `show_in_outline_form` è `true`, mentre il layout tabellare prodotto da `show_in_outline_form = false` mostra le righe di subtotale sotto i rispettivi gruppi, indipendentemente dal valore di `show_subtotal_at_top`.
{{% /alert %}}

Applica queste proprietà al campo di riga esterno, ossia il campo i cui elementi contengono il campo annidato. Dopo aver modificato una proprietà, chiama `pivot_table.calculate_data()` affinché l'intervallo della PivotTable renderizzata rifletta il nuovo layout. I valori delle proprietà sono memorizzati nella definizione della PivotTable e vengono mantenuti durante il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells offre inoltre le seguenti scorciatoie senza parametri per l'intera tabella:
- `pivot_table.show_in_compact_form()` imposta `show_in_outline_form` e `show_in_compact_form` su `true` per ogni campo di riga.
- `pivot_table.show_in_outline_form()` imposta `show_in_outline_form` su `true` e `show_in_compact_form` su `false` per ogni campo di riga.
- `pivot_table.show_in_tabular_form()` imposta entrambe le proprietà su `false` per ogni campo di riga.
`show_in_tabular_form()` è un metodo `PivotTable`. Per un singolo campo, il layout tabellare si ottiene impostando su `false` la proprietà `show_in_outline_form` del campo.

## **Possibili scenari di utilizzo**
- **Riduzione della larghezza orizzontale:** Un report con diversi campi di riga annidati diventa ampio nel formato struttura perché ogni campo occupa una colonna. Il formato compatto mantiene le etichette di riga in un'unica colonna e risparmia spazio orizzontale.
- **Creazione di un elenco tabellare:** Alcuni lettori preferiscono un elenco in cui ogni gruppo inizia con l'etichetta esterna e il primo elemento interno uno accanto all'altro, prosegue con le righe di dettaglio rimanenti e termina con una riga di subtotale separata. La disattivazione del layout struttura produce questo risultato.
- **Creazione di report in stile contabile:** Un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del proprio gruppo. L'impostazione di `show_subtotal_at_top` su `false` sposta ogni subtotale in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.show_in_compact_form` controlla se le etichette del campo annidato condividono la colonna del campo esterno. Una PivotTable creata con Aspose.Cells si avvia nel formato compatto.
1. Crea la cartella di lavoro di esempio e la PivotTable.
2. Aggiungi `region` e poi `quarter` all'area di riga, aggiungi `sales` all'area dei dati e chiama `pivot_table.calculate_data()`.
3. Leggi il layout compatto predefinito dalle celle renderizzate.
4. Imposta `show_in_compact_form` su `false` per `pivot_table.row_fields[0]`, quindi chiama nuovamente `pivot_table.calculate_data()`.
5. Leggi il layout struttura e salva la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del trimestre condivide la colonna E con le etichette della regione, mentre i valori occupano la colonna F.
- L'area della tabella pivot renderizzata occupa `E2:F12`.
Dopo l'impostazione di `show_in_compact_form` su `false`, le etichette annidate si spostano in una colonna propria mentre il layout struttura rimane abilitato. Il layout è quindi il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F e i valori occupano la colonna G.
- L'area della tabella pivot renderizzata si estende fino a `E2:G12`.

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

## **Disattivare il layout struttura**
`PivotField.show_in_outline_form` controlla se il campo utilizza il layout struttura. L'impostazione su `false` disattiva tale layout e produce una disposizione tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta esterna.
- L'etichetta esterna non viene ripetuta nelle righe di dettaglio successive del gruppo.
- Ogni gruppo termina con una riga di subtotale separata.
- `show_in_compact_form` non ha alcun effetto mentre `show_in_outline_form` è `false`, pertanto l'esempio lo lascia al valore predefinito.
1. Crea da zero la stessa PivotTable di esempio.
2. Imposta `show_in_outline_form` su `false` per `pivot_table.row_fields[0]` e chiama `pivot_table.calculate_data()`.
3. Leggi il layout tabellare dalle celle renderizzate.
4. Salva la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo West occupa le righe 3–5:
- `E3` è `West`, `F3` è `Q1` e `G3` è `40`.
- `F4` è `Q2` e `G4` è `20`. L'etichetta della regione è assente dalla riga 4.
- `E5` è `West Total` e `G5` è `60`.
Il gruppo East occupa le righe 6–8:
- `E6` è `East`, `F6` è `Q1` e `G6` è `10`.
- `F7` è `Q2` e `G7` è `60`.
- `E8` è `East Total` e `G8` è `70`.
Il gruppo North occupa le righe 9–11:
- `E9` è `North`, `F9` è `Q1` e `G9` è `30`.
- `F10` è `Q2` e `G10` è `50`.
- `E11` è `North Total` e `G11` è `80`.
`E12` è `Grand Total` e `G12` è `210`. In questo layout, le righe di subtotale separate compaiono sotto i rispettivi gruppi, indipendentemente dal valore di `show_subtotal_at_top`.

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

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.show_subtotal_at_top` controlla la posizione del subtotale di un elemento esterno. Nel layout compatto predefinito la proprietà è `true` e il subtotale di una regione compare nella riga della regione stessa, all'inizio del gruppo. Quando la proprietà è `false`, la riga della regione mantiene l'etichetta ma non contiene alcun valore, seguono le righe di dettaglio e una riga separata, ad esempio `West Total`, chiude il gruppo.
1. Crea da zero la PivotTable di esempio e chiama `pivot_table.calculate_data()`.
2. Stampa `region_field.show_subtotal_at_top` e leggi `F3` per mostrare il layout predefinito con i subtotali in alto.
3. Imposta `region_field.show_subtotal_at_top` su `false` e chiama nuovamente `pivot_table.calculate_data()`.
4. Leggi il nuovo layout e salva la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricarica la cartella di lavoro salvata, ottieni di nuovo `pivot_table.row_fields[0]` e leggi `show_subtotal_at_top` per mostrare che l'impostazione è memorizzata nella PivotTable.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` è `West` e `F3` è `60`.
- `E4` è `Q1` e `F4` è `40`.
- `E5` è `Q2` e `F5` è `20`.
- `E6` è `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- `E3` rimane `West`, ma `F3` è vuota.
- `E4` è `Q1` con `40` in `F4`.
- `E5` è `Q2` con `20` in `F5`.
- `E6` è `West Total` con `60` in `F6`.
- Il gruppo East occupa le righe 7–10 e termina con `East Total` e `70` nella riga 10.
- Il gruppo North occupa le righe 11–14 e termina con `North Total` e `80` nella riga 14.
- `E15` è `Grand Total` e `F15` è `210`.
Le righe di subtotale separate si trovano in fondo a ogni gruppo. L'area della tabella pivot cresce di tre righe poiché ciascuno dei tre gruppi regionali acquisisce una riga di subtotale separata.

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

## **Articoli correlati**
- [Ordina automaticamente il campo pivot](/cells/it/python-net/auto-sort-pivot-field/)
- [Ordina manualmente il campo pivot](/cells/it/python-net/manual-sort-pivot-field/)
- [Espandi e comprimi gli elementi del campo pivot](/cells/it/python-net/expand-and-collapse-pivot-field-items/)
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/python-net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi del campo pivot](/cells/it/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}