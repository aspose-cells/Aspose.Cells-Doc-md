---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati nelle tabelle pivot tramite Aspose.Cells for Node.js via Java, utilizzando il layout struttura, il layout compatto, il layout tabellare e i subtotali configurabili della tabella pivot.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, tabella pivot, campo pivot, showInOutlineForm, showInCompactForm, showSubtotalAtTop, layout struttura, layout compatto, layout tabellare, subtotali
type: docs
weight: 130
url: /it/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono posizionati nell'area delle righe di una tabella pivot, ad esempio `region` sopra `quarter`, gli elementi del campo interno sono annidati sotto gli elementi del campo esterno. I valori predefiniti e i risultati del rendering riportati in questa pagina sono stati verificati con Aspose.Cells for Node.js via Java 26.11.
Aspose.Cells controlla questo annidamento mediante tre impostazioni `Boolean` di lettura e scrittura definite nel `PivotField` esterno ed esposte tramite accessor JavaBean. Queste impostazioni corrispondono alle seguenti opzioni della scheda **Layout e stampa** nella finestra di dialogo Impostazioni campi di Excel:
- Layout struttura (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **Mostra le etichette degli elementi in layout struttura**
- Layout compatto (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **Mostra le etichette del campo successivo nella stessa colonna (layout compatto)**
- Posizione dei subtotali (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **Mostra i subtotali all'inizio del gruppo**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Si tratta di un'impostazione `Boolean` di lettura e scrittura.
  - Il suo valore predefinito è `true` in una tabella pivot appena creata.
  - Impostandolo su `false`, il layout struttura viene disattivato, dando origine al layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta del campo esterno, l'etichetta del campo esterno non viene ripetuta nelle righe di dettaglio successive e ogni gruppo termina con una riga di subtotale separata, ad esempio `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Si tratta di un'impostazione `Boolean` di lettura e scrittura.
  - Il suo valore predefinito è `true` in una tabella pivot appena creata.
  - Quando l'impostazione è `true`, le etichette del campo annidato compaiono nella stessa colonna delle etichette del campo esterno.
  - L'impostazione su `false` assegna al campo annidato una colonna propria, producendo il layout struttura non compatto.
  - Il layout compatto è una variante del layout struttura. Pertanto, `setShowInCompactForm(Boolean)` influisce sul rendering solo mentre `getShowInOutlineForm()` restituisce `true`.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Si tratta di un'impostazione `Boolean` di lettura e scrittura.
  - Il suo valore predefinito è `true` in una tabella pivot appena creata.
  - Quando è `true`, il subtotale di un elemento del campo esterno compare nella riga dell'elemento stesso, all'inizio del relativo gruppo.
  - Impostandola su `false`, il subtotale viene collocato dopo le righe di dettaglio del gruppo, in una riga separata etichettata con il nome dell'elemento seguito dalla parola `Total`, ad esempio `West Total`.

{{% alert color="primary" %}}
Le tre impostazioni interagiscono. `setShowInCompactForm(Boolean)` influisce sul rendering solo mentre `getShowInOutlineForm()` restituisce `true`; inoltre, il layout tabellare prodotto da `setShowInOutlineForm(false)` mostra le righe dei subtotali sotto i rispettivi gruppi, indipendentemente dal valore restituito da `getShowSubtotalAtTop()`.
{{% /alert %}}

Applica queste impostazioni al campo di riga esterno, cioè al campo i cui elementi contengono il campo annidato. Dopo aver modificato un'impostazione, chiama `pivotTable.calculateData()` in modo che l'intervallo della tabella pivot renderizzata rifletta il nuovo layout. I valori delle impostazioni vengono memorizzati nella definizione della tabella pivot e vengono conservati al salvataggio e al ricaricamento della cartella di lavoro.
Aspose.Cells fornisce inoltre le seguenti scorciatoie senza parametri per l'intera tabella pivot:
- `PivotTable.showInCompactForm()` attiva il layout struttura e il layout compatto per ogni campo di riga.
- `PivotTable.showInOutlineForm()` attiva il layout struttura e disattiva il layout compatto per ogni campo di riga.
- `PivotTable.showInTabularForm()` disattiva entrambi per ogni campo di riga.
`showInTabularForm()` è un metodo di `PivotTable`. Per un singolo campo, il layout tabellare si ottiene chiamando `setShowInOutlineForm(false)` su quel campo.

## **Possibili scenari di utilizzo**
- **Riduzione dell'ampiezza orizzontale:** Un report con diversi campi di riga annidati assume un'ampiezza elevata nel layout struttura, perché ogni campo occupa una colonna. Il layout compatto mantiene le etichette di riga in un'unica colonna e riduce lo spazio orizzontale necessario.
- **Creazione di un elenco tabellare:** Alcuni utenti preferiscono un elenco in cui l'etichetta del campo esterno e il primo elemento del campo interno sono affiancati all'inizio di ogni gruppo, seguiti dalle righe di dettaglio rimanenti e da una riga di subtotale separata. La disattivazione del layout struttura produce questo risultato.
- **Creazione di report in stile contabile:** Un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del proprio gruppo. La chiamata a `setShowSubtotalAtTop(false)` sposta ogni subtotale in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.getShowInCompactForm()` e `PivotField.setShowInCompactForm(Boolean)` controllano se le etichette del campo annidato condividono la colonna del campo esterno. Una tabella pivot creata con Aspose.Cells si avvia nel layout compatto.
1. Crea la cartella di lavoro di esempio e la tabella pivot.
2. Aggiungi `region` e poi `quarter` all'area delle righe, aggiungi `sales` all'area dei dati e chiama `pivotTable.calculateData()`.
3. Leggi il layout compatto predefinito dalle celle renderizzate.
4. Chiama `setShowInCompactForm(false)` su `pivotTable.getRowFields().get(0)`, quindi chiama di nuovo `pivotTable.calculateData()`.
5. Leggi il layout struttura e salva la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del trimestre condivide la colonna E con le etichette delle regioni, mentre i valori occupano la colonna F.
- L'area della tabella pivot renderizzata occupa `E2:F12`.
Dopo la chiamata a `setShowInCompactForm(false)`, le etichette annidate si spostano in una colonna propria, mentre il layout struttura rimane attivo. Il layout risultante è il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F e i valori la colonna G.
- L'area della tabella pivot renderizzata si estende all'intervallo `E2:G12`.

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

## **Disattivare il layout struttura**
`PivotField.getShowInOutlineForm()` e `PivotField.setShowInOutlineForm(Boolean)` controllano se il campo utilizza il layout struttura. L'impostazione su `false` disattiva tale layout e produce una disposizione tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta del campo esterno.
- L'etichetta del campo esterno non viene ripetuta nelle righe di dettaglio successive del gruppo.
- Ogni gruppo termina con una riga di subtotale separata.
- `getShowInCompactForm()` non ha alcun effetto mentre `getShowInOutlineForm()` restituisce `false`; pertanto, l'esempio ne conserva il valore predefinito.
1. Crea da zero la stessa tabella pivot di esempio.
2. Chiama `setShowInOutlineForm(false)` su `pivotTable.getRowFields().get(0)`, quindi chiama `pivotTable.calculateData()`.
3. Leggi il layout tabellare dalle celle renderizzate.
4. Salva la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo West occupa le righe 3–5:
- `E3` è `West`, `F3` è `Q1` e `G3` è `40`.
- `F4` è `Q2` e `G4` è `20`. L'etichetta della regione non è presente nella riga 4.
- `E5` è `West Total` e `G5` è `60`.
Il gruppo East occupa le righe 6–8:
- `E6` è `East`, `F6` è `Q1` e `G6` è `10`.
- `F7` è `Q2` e `G7` è `60`.
- `E8` è `East Total` e `G8` è `70`.
Il gruppo North occupa le righe 9–11:
- `E9` è `North`, `F9` è `Q1` e `G9` è `30`.
- `F10` è `Q2` e `G10` è `50`.
- `E11` è `North Total` e `G11` è `80`.
`E12` è `Grand Total` e `G12` è `210`. In questo layout, le righe di subtotale separate compaiono sotto i rispettivi gruppi, indipendentemente dal valore restituito da `getShowSubtotalAtTop()`.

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

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.getShowSubtotalAtTop()` e `PivotField.setShowSubtotalAtTop(Boolean)` controllano la posizione del subtotale di un elemento del campo esterno. Nel layout compatto predefinito, `getShowSubtotalAtTop()` restituisce `true` e il subtotale di una regione compare nella riga della regione stessa, all'inizio del relativo gruppo. Dopo la chiamata a `setShowSubtotalAtTop(false)`, la riga della regione conserva la propria etichetta ma non riporta alcun valore; le righe di dettaglio seguono e una riga separata, ad esempio `West Total`, chiude il gruppo.
1. Crea da zero la tabella pivot di esempio e chiama `pivotTable.calculateData()`.
2. Stampa `regionField.getShowSubtotalAtTop()` e leggi `F3` per mostrare il layout predefinito con i subtotali in alto.
3. Chiama `regionField.setShowSubtotalAtTop(false)`, quindi chiama di nuovo `pivotTable.calculateData()`.
4. Leggi il nuovo layout e salva la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricarica la cartella di lavoro salvata, ottieni nuovamente `pivotTable.getRowFields().get(0)` e chiama `getShowSubtotalAtTop()` per mostrare che l'impostazione è memorizzata nella tabella pivot.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` è `West` e `F3` è `60`.
- `E4` è `Q1` e `F4` è `40`.
- `E5` è `Q2` e `F5` è `20`.
- `E6` è `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- `E3` contiene ancora `West`, ma `F3` non contiene alcun valore.
- `E4` è `Q1`, con `40` in `F4`.
- `E5` è `Q2`, con `20` in `F5`.
- `E6` è `West Total`, con `60` in `F6`.
- Il gruppo East occupa le righe 7–10 e termina con `East Total` e `70` alla riga 10.
- Il gruppo North occupa le righe 11–14 e termina con `North Total` e `80` alla riga 14.
- `E15` è `Grand Total` e `F15` è `210`.
Le righe dei subtotali separati sono poste in fondo a ogni gruppo. L'area della tabella pivot aumenta di tre righe, poiché a ciascuno dei tre gruppi regionali viene aggiunta una riga di subtotale separata.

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

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/nodejs-java/auto-sort-pivot-field/)
- [Ordinamento manuale del campo pivot](/cells/it/nodejs-java/manual-sort-pivot-field/)
- [Espansione e compressione degli elementi del campo pivot](/cells/it/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi del campo pivot](/cells/it/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}