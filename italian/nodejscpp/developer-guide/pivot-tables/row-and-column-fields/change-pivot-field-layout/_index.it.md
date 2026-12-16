---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati in una tabella pivot con Aspose.Cells for Node.js via C++, utilizzando i formati struttura, compatto e tabellare e configurando i subtotali.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, tabella pivot, campo pivot, showInOutlineForm, showInCompactForm, showSubtotalAtTop, formato struttura, formato compatto, formato tabellare, subtotali
type: docs
weight: 130
url: /it/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono inseriti nell'area di riga di una tabella pivot, ad esempio `region` sopra `quarter`, gli elementi del campo annidato vengono visualizzati sotto gli elementi del campo esterno. Le impostazioni predefinite e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for Node.js via C++ 26.11.
Aspose.Cells controlla questo annidamento tramite tre proprietà `Boolean` dell'oggetto `PivotField` esterno, accessibili in lettura e in scrittura. Queste proprietà corrispondono alle seguenti opzioni della scheda **Layout e stampa** nella finestra di dialogo Impostazioni campo di Excel:
- `showInOutlineForm`: **Mostrare le etichette degli elementi in formato struttura**
- `showInCompactForm`: **Visualizzare le etichette del campo successivo nella stessa colonna (formato compatto)**
- `showSubtotalAtTop`: **Mostrare i subtotali in cima al gruppo**
- **`PivotField.showInOutlineForm`**
  - È una proprietà `Boolean` con accesso in lettura e in scrittura.
  - Il suo valore predefinito è `true` in una tabella pivot appena creata.
  - L'impostazione su `false` disattiva il layout struttura e produce il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta del campo esterno; l'etichetta del campo esterno non viene ripetuta nelle successive righe di dettaglio e ogni gruppo termina con una riga separata di subtotale, come `West Total`.
- **`PivotField.showInCompactForm`**
  - È una proprietà `Boolean` con accesso in lettura e in scrittura.
  - Il suo valore predefinito è `true` in una tabella pivot appena creata.
  - Quando la proprietà è `true`, le etichette del campo annidato vengono visualizzate nella stessa colonna delle etichette del campo esterno.
  - L'impostazione su `false` assegna al campo annidato una colonna propria, producendo il layout struttura non compatto.
  - Il layout compatto è una sottomodalità del layout struttura. Pertanto, `showInCompactForm` influisce sulla visualizzazione solo finché `showInOutlineForm` rimane `true`.
- **`PivotField.showSubtotalAtTop`**
  - È una proprietà `Boolean` con accesso in lettura e in scrittura.
  - Il suo valore predefinito è `true` in una tabella pivot appena creata.
  - Quando è `true`, il subtotale di un elemento esterno viene visualizzato sulla riga dell'elemento stesso, in cima al gruppo.
  - L'impostazione su `false` colloca il subtotale dopo le righe di dettaglio del gruppo, in una riga separata etichettata con il nome dell'elemento seguito dalla parola `Total`, come `West Total`.

{{% alert color="primary" %}}
Le tre proprietà interagiscono. `showInCompactForm` influisce sulla visualizzazione solo finché `showInOutlineForm` è `true`; inoltre, il layout tabellare prodotto da `showInOutlineForm = false` mostra le righe di subtotale sotto i rispettivi gruppi, indipendentemente dal valore di `showSubtotalAtTop`.
{{% /alert %}}

Applicare queste proprietà al campo di riga esterno, ovvero al campo i cui elementi contengono il campo annidato. Dopo aver modificato una proprietà, chiamare `pivotTable.calculateData()` affinché l'intervallo renderizzato della tabella pivot rifletta il nuovo layout. I valori delle proprietà sono memorizzati nella definizione della tabella pivot e vengono mantenuti durante il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells fornisce inoltre i seguenti metodi senza parametri applicabili all'intera tabella:
- `pivotTable.showInCompactForm()` imposta `showInOutlineForm` e `showInCompactForm` su `true` per ogni campo di riga.
- `pivotTable.showInOutlineForm()` imposta `showInOutlineForm` su `true` e `showInCompactForm` su `false` per ogni campo di riga.
- `pivotTable.showInTabularForm()` imposta entrambe le proprietà su `false` per ogni campo di riga.
`showInTabularForm()` è un metodo della classe `PivotTable`. Per un singolo campo, il layout tabellare si ottiene impostando la proprietà `showInOutlineForm` del campo su `false`.

## **Possibili scenari di utilizzo**
- **Riduzione della larghezza orizzontale:** Un report con diversi campi di riga annidati diventa più largo nel layout struttura, poiché ogni campo occupa una colonna. Il layout compatto mantiene le etichette di riga in un'unica colonna e riduce lo spazio orizzontale richiesto.
- **Produzione di un elenco tabellare:** Alcuni utenti preferiscono un elenco in cui, all'inizio di ogni gruppo, l'etichetta del campo esterno e il primo elemento annidato sono affiancati; l'elenco prosegue con le righe di dettaglio rimanenti e termina con una riga di subtotale separata. Disattivando il layout struttura si ottiene questo risultato.
- **Creazione di report in stile contabile:** Un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del proprio gruppo. Impostando `showSubtotalAtTop` su `false`, ogni subtotale viene spostato in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.showInCompactForm` controlla se le etichette del campo annidato condividono la colonna con le etichette del campo esterno. Una tabella pivot creata con Aspose.Cells utilizza inizialmente il layout compatto.
1. Creare la cartella di lavoro di esempio e la tabella pivot.
2. Aggiungere `region` e quindi `quarter` all'area di riga, aggiungere `sales` all'area dei dati e chiamare `calculateData()`.
3. Leggere il layout compatto predefinito dalle celle renderizzate.
4. Impostare la proprietà `showInCompactForm` su `false` nel campo restituito da `pivotTable.rowFields.get(0)`, quindi chiamare nuovamente `calculateData()`.
5. Leggere il layout struttura e salvare la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta `quarter` condivide la colonna E con le etichette `region`, mentre i valori occupano la colonna F.
- L'area renderizzata della tabella pivot occupa `E2:F12`.
Dopo aver impostato `showInCompactForm` su `false`, le etichette annidate vengono spostate in una colonna propria, mentre il layout struttura rimane attivo. Il layout risultante è il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F, mentre i valori occupano la colonna G.
- L'area renderizzata della tabella pivot si estende fino a `E2:G12`.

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

## **Disattivare il layout struttura**
`PivotField.showInOutlineForm` controlla se il campo utilizza il layout struttura. L'impostazione su `false` disattiva tale layout e produce un layout tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta del campo esterno.
- L'etichetta del campo esterno non viene ripetuta nelle successive righe di dettaglio del gruppo.
- Ogni gruppo termina con una riga separata di subtotale.
- `showInCompactForm` non ha alcun effetto mentre `showInOutlineForm` è `false`, pertanto l'esempio mantiene il valore predefinito.
1. Creare da zero la stessa tabella pivot di esempio.
2. Impostare `showInOutlineForm` su `false` per `pivotTable.rowFields.get(0)` e chiamare `calculateData()`.
3. Leggere il layout tabellare dalle celle renderizzate.
4. Salvare la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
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
`E12` è `Grand Total` e `G12` è `210`. In questo layout, le righe separate di subtotale compaiono sotto i rispettivi gruppi, indipendentemente dal valore di `showSubtotalAtTop`.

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

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.showSubtotalAtTop` controlla la posizione del subtotale di un elemento esterno. Nel layout compatto predefinito, la proprietà è `true` e il subtotale di una regione viene visualizzato sulla riga della regione stessa, in cima al gruppo. Quando la proprietà è `false`, la riga della regione conserva l'etichetta ma non contiene alcun valore; le righe di dettaglio seguono e una riga separata, come `West Total`, chiude il gruppo.
1. Creare da zero la tabella pivot di esempio e chiamare `calculateData()`.
2. Stampare `regionField.showSubtotalAtTop` e leggere `F3` per mostrare il layout predefinito con i subtotali in cima.
3. Impostare `regionField.showSubtotalAtTop` su `false` e chiamare nuovamente `calculateData()`.
4. Leggere il nuovo layout e salvare la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricaricare la cartella di lavoro salvata, recuperare nuovamente l'oggetto `rowFields.get(0)` e leggere `showSubtotalAtTop` per dimostrare che l'impostazione è memorizzata nella definizione della tabella pivot.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` è `West` e `F3` è `60`.
- `E4` è `Q1` e `F4` è `40`.
- `E5` è `Q2` e `F5` è `20`.
- `E6` è `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- La cella `E3` contiene ancora `West`, ma la cella `F3` è vuota.
- La cella `E4` contiene `Q1` e `F4` contiene `40`.
- La cella `E5` contiene `Q2` e `F5` contiene `20`.
- La cella `E6` contiene `West Total` e `F6` contiene `60`.
- Il gruppo East occupa le righe 7–10 e termina con `East Total` e il valore `70` nella riga 10.
- Il gruppo North occupa le righe 11–14 e termina con `North Total` e il valore `80` nella riga 14.
- La cella `E15` contiene `Grand Total` e `F15` contiene `210`.
Le righe separate di subtotale si trovano in fondo a ogni gruppo. L'area della tabella pivot si estende di tre righe, poiché a ciascuno dei tre gruppi regionali viene aggiunta una riga di subtotale separata.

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

## **Articoli correlati**
- [Ordinamento automatico dei campi pivot](/cells/it/nodejs-cpp/auto-sort-pivot-field/)
- [Ordinamento manuale dei campi pivot](/cells/it/nodejs-cpp/manual-sort-pivot-field/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}