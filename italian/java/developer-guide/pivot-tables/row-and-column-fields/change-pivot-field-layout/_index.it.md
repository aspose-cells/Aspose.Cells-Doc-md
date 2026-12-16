---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati di una tabella pivot in Aspose.Cells for Java, utilizzando il formato a struttura, il formato compatto, il formato tabellare e i subtotali configurabili.
keywords: Aspose.Cells, Aspose.Cells for Java, tabella pivot, campo pivot, showInOutlineForm, showInCompactForm, showSubtotalAtTop, formato a struttura, formato compatto, formato tabellare, subtotali
type: docs
weight: 130
url: /it/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono posizionati nell'area delle righe di una tabella pivot, ad esempio `region` come campo esterno e `quarter` come campo interno, gli elementi del campo interno sono annidati sotto gli elementi del campo esterno. I valori predefiniti e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for Java 26.11.
Aspose.Cells controlla questo annidamento tramite tre proprietà `boolean` di lettura e scrittura del `PivotField` esterno. Java espone queste proprietà tramite i corrispondenti metodi di lettura e scrittura. Queste proprietà corrispondono alle seguenti opzioni nella scheda **Layout e stampa** della finestra di dialogo Impostazioni campo di Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Mostra le etichette degli elementi in formato a struttura**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Visualizza le etichette del campo successivo nella stessa colonna (formato compatto)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Mostra i subtotali all'inizio del gruppo**
- **`PivotField.getShowInOutlineForm()` e `PivotField.setShowInOutlineForm(boolean)`**
  - Questa proprietà `boolean` supporta la lettura e la scrittura.
  - Il valore predefinito è `true` per una tabella pivot appena creata.
  - Impostando la proprietà su `false`, il layout a struttura viene disattivato e viene generato il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta esterna, l'etichetta esterna non viene ripetuta nelle righe di dettaglio successive e ogni gruppo termina con una riga di subtotale separata, ad esempio `West Total`.
- **`PivotField.getShowInCompactForm()` e `PivotField.setShowInCompactForm(boolean)`**
  - Questa proprietà `boolean` supporta la lettura e la scrittura.
  - Il valore predefinito è `true` per una tabella pivot appena creata.
  - Finché la proprietà è `true`, le etichette del campo annidato compaiono nella stessa colonna delle etichette del campo esterno.
  - Impostando la proprietà su `false`, il campo annidato ottiene una colonna propria, generando il formato a struttura non compatto.
  - Il formato compatto è un sottomodo del layout a struttura. Pertanto, `getShowInCompactForm()` influisce sulla visualizzazione solo quando `getShowInOutlineForm()` restituisce `true`.
- **`PivotField.getShowSubtotalAtTop()` e `PivotField.setShowSubtotalAtTop(boolean)`**
  - Questa proprietà `boolean` supporta la lettura e la scrittura.
  - Il valore predefinito è `true` per una tabella pivot appena creata.
  - Quando è `true`, il subtotale di un elemento esterno compare sulla riga dell'elemento stesso, all'inizio del suo gruppo.
  - Impostando la proprietà su `false`, il subtotale viene collocato dopo le righe di dettaglio del gruppo, in una riga separata etichettata con il nome dell'elemento seguito dalla parola `Total`, ad esempio `West Total`.

{{% alert color="primary" %}}
Le tre proprietà interagiscono. `getShowInCompactForm()` influisce sulla visualizzazione solo quando `getShowInOutlineForm()` restituisce `true`; inoltre, il layout tabellare prodotto da `setShowInOutlineForm(false)` mostra le righe di subtotale sotto i rispettivi gruppi, qualunque sia il valore restituito da `getShowSubtotalAtTop()`.
{{% /alert %}}

Applica queste proprietà al campo di riga esterno, ovvero il campo i cui elementi contengono il campo annidato. Dopo aver modificato una proprietà, chiama `PivotTable.calculateData()` in modo che l'intervallo della tabella pivot renderizzato rifletta il nuovo layout. I valori delle proprietà vengono memorizzati nella definizione della tabella pivot e vengono mantenuti dopo il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells fornisce inoltre i seguenti metodi senza parametri che operano sull'intera tabella pivot:
- `PivotTable.showInCompactForm()` attiva il formato a struttura e il formato compatto per ogni campo di riga.
- `PivotTable.showInOutlineForm()` attiva il formato a struttura e disattiva il formato compatto per ogni campo di riga.
- `PivotTable.showInTabularForm()` disattiva entrambi per ogni campo di riga.
`showInTabularForm()` è un metodo di `PivotTable`. Per un singolo campo, il layout tabellare si ottiene chiamando `setShowInOutlineForm(false)` su tale campo.

## **Possibili scenari di utilizzo**
- **Ridurre la larghezza orizzontale:** un report con diversi campi di riga annidati risulta ampio nel formato a struttura, poiché ogni campo occupa una colonna. Il formato compatto mantiene le etichette di riga in un'unica colonna e riduce lo spazio orizzontale occupato.
- **Produrre un elenco tabellare:** alcuni lettori preferiscono un elenco in cui ogni gruppo inizia con l'etichetta esterna e il primo elemento interno affiancati, prosegue con le righe di dettaglio rimanenti e termina con una riga di subtotale separata. Disattivando il layout a struttura si ottiene questo risultato.
- **Creare report in stile contabile:** un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del proprio gruppo. La chiamata a `setShowSubtotalAtTop(false)` sposta ogni subtotale in fondo al gruppo.

## **Mostrare le etichette annidate in una colonna separata**
`PivotField.getShowInCompactForm()` e `PivotField.setShowInCompactForm(boolean)` controllano se le etichette del campo annidato condividono la colonna del campo esterno. Una tabella pivot creata con Aspose.Cells utilizza inizialmente il formato compatto.
1. Crea la cartella di lavoro di esempio e la tabella pivot.
2. Aggiungi `region` e poi `quarter` all'area delle righe, aggiungi `sales` all'area dei dati e chiama `calculateData()`.
3. Leggi il layout compatto predefinito dalle celle renderizzate.
4. Chiama `setShowInCompactForm(false)` su `pivotTable.getRowFields().get(0)`, quindi chiama di nuovo `calculateData()`.
5. Leggi il layout a struttura e salva la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del trimestre condivide la colonna E con le etichette delle regioni, mentre i valori occupano la colonna F.
- L'area della tabella pivot renderizzata occupa `E2:F12`.
Dopo l'applicazione di `setShowInCompactForm(false)`, le etichette annidate si spostano in una colonna propria, mentre il layout a struttura rimane attivo. Il layout è quindi il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F, mentre i valori occupano la colonna G.
- L'area della tabella pivot renderizzata si estende a `E2:G12`.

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

## **Disattivare il layout a struttura**
`PivotField.getShowInOutlineForm()` e `PivotField.setShowInOutlineForm(boolean)` controllano se il campo utilizza il layout a struttura. L'impostazione su `false` disattiva tale layout e genera una disposizione tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta esterna.
- L'etichetta esterna non viene ripetuta nelle righe di dettaglio successive del gruppo.
- Ogni gruppo termina con una riga di subtotale separata.
- `getShowInCompactForm()` non ha alcun effetto mentre `getShowInOutlineForm()` restituisce `false`, quindi il valore predefinito non viene modificato nell'esempio.
1. Crea la stessa tabella pivot di esempio da zero.
2. Chiama `setShowInOutlineForm(false)` su `pivotTable.getRowFields().get(0)` e chiama `calculateData()`.
3. Leggi il layout tabellare dalle celle renderizzate.
4. Salva la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo West occupa le righe 3–5:
- `E3` contiene `West`, `F3` contiene `Q1` e `G3` contiene `40`.
- `F4` contiene `Q2` e `G4` contiene `20`. L'etichetta della regione è assente nella riga 4.
- `E5` contiene `West Total` e `G5` contiene `60`.
Il gruppo East occupa le righe 6–8:
- `E6` contiene `East`, `F6` contiene `Q1` e `G6` contiene `10`.
- `F7` contiene `Q2` e `G7` contiene `60`.
- `E8` contiene `East Total` e `G8` contiene `70`.
Il gruppo North occupa le righe 9–11:
- `E9` contiene `North`, `F9` contiene `Q1` e `G9` contiene `30`.
- `F10` contiene `Q2` e `G10` contiene `50`.
- `E11` contiene `North Total` e `G11` contiene `80`.
`E12` contiene `Grand Total` e `G12` contiene `210`. In questo layout, le righe di subtotale separate compaiono sotto i rispettivi gruppi, qualunque sia il valore restituito da `getShowSubtotalAtTop()`.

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

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.getShowSubtotalAtTop()` e `PivotField.setShowSubtotalAtTop(boolean)` controllano la posizione del subtotale di un elemento esterno. Nel layout compatto predefinito, la proprietà è `true` e il subtotale di una regione compare sulla riga della regione stessa, all'inizio del suo gruppo. Quando la proprietà è `false`, la riga della regione conserva la propria etichetta ma non contiene alcun valore; le righe di dettaglio seguono e una riga separata, come `West Total`, chiude il gruppo.
1. Crea la tabella pivot di esempio da zero e chiama `calculateData()`.
2. Stampa il valore restituito da `regionField.getShowSubtotalAtTop()` e leggi `F3` per mostrare il layout predefinito con i subtotali in alto.
3. Chiama `setShowSubtotalAtTop(false)` su `regionField` e chiama di nuovo `calculateData()`.
4. Leggi il nuovo layout e salva la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricarica la cartella di lavoro salvata, recupera nuovamente `pivotTable.getRowFields().get(0)` e chiama `getShowSubtotalAtTop()` per dimostrare che l'impostazione è memorizzata nella tabella pivot.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` contiene `West` e `F3` contiene `60`.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- `E3` contiene ancora `West`, ma `F3` è vuota.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `West Total` e `F6` contiene `60`.
- Il gruppo East occupa le righe 7–10 e termina con `East Total` e `70` nella riga 10.
- Il gruppo North occupa le righe 11–14 e termina con `North Total` e `80` nella riga 14.
- `E15` contiene `Grand Total` e `F15` contiene `210`.
Le righe di subtotale separate si trovano in fondo a ogni gruppo. L'area della tabella pivot cresce di tre righe perché ciascuno dei tre gruppi regionali acquisisce una riga di subtotale separata.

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

## **Articoli correlati**
- [Ordinamento automatico dei campi pivot](/cells/it/java/auto-sort-pivot-field/)
- [Ordinamento manuale dei campi pivot](/cells/it/java/manual-sort-pivot-field/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/java/expand-and-collapse-pivot-field-items/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}