---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scopri come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, tabella pivot, espandere, comprimere, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tabella pivot di Excel
type: docs
weight: 100
url: /it/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Una PivotTable con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura che contiene un campo `category` esterno e un campo `product` interno, ogni elemento della categoria contiene al di sotto gli elementi di prodotto corrispondenti.
Aspose.Cells fornisce tre controlli distinti per gestire questa struttura:
- `PivotItem.isDetailHidden` e `PivotItem.setIsDetailHidden(value)` controllano lo stato espanso o compresso di un singolo elemento pivot.
- `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` controllano i dettagli di ogni elemento in un campo.
- `PivotTable.getShowDrill()` e `PivotTable.setShowDrill(value)` controllano se i pulsanti di espansione e compressione `+` e `-` vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono due aspetti distinti. La chiamata `pivotTable.setShowDrill(false)` nasconde i pulsanti, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` e `PivotField.hideAllDetails()` sono metodi senza parametri e devono essere chiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che contiene due o più campi nell'area delle righe, come `category` e `product`, mostra ogni elemento della categoria esterna con i relativi elementi del prodotto interno al di sotto.
- Le strutture di grandi dimensioni possono diventare difficili da esaminare. La compressione degli elementi selezionati produce un report orientato al riepilogo, consentendo comunque agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.isDetailHidden` e `PivotItem.setIsDetailHidden(value)`, il controllo esteso all'intero campo tramite `PivotField.showAllDetails()` e `PivotField.hideAllDetails()`, nonché la gestione della visibilità dei pulsanti tramite `PivotTable.getShowDrill()` e `PivotTable.setShowDrill(value)`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.isDetailHidden` e `PivotItem.setIsDetailHidden(value)` consentono di accedere allo stato espanso o compresso di un singolo elemento pivot. Imposta il valore su `true` per comprimere un elemento e nascondere le righe fornite dal campo riga interno. Imposta il valore su `false` per espandere l'elemento e mostrare nuovamente tali righe.
La struttura di esempio usa `category` come campo riga esterno e `product` come campo riga interno. Recupera l'elemento `fruit` tramite l'accessor di stringa di `PivotItemCollection`, ad esempio `field.getPivotItems().get("fruit")`.
Utilizza la seguente sequenza per controllare un singolo elemento:
1. Crea la PivotTable di esempio con `sheet.getPivotTables().add("=A1:C6", 1, 4)` e usa direttamente la `PivotTable` restituita.
2. Aggiungi prima `category` all'area delle righe e poi `product` all'area delle righe. Aggiungi `amount` all'area dei dati.
3. Ottieni il `PivotField` `category` da `pivotTable.getRowFields()`.
4. Richiama `field.getPivotItems().get("fruit").setIsDetailHidden(true)` per comprimere soltanto l'elemento `fruit`.
5. Richiama `pivotTable.calculateData()` per aggiornare la struttura renderizzata della PivotTable.
6. Leggi nuovamente `field.getPivotItems().get("fruit").isDetailHidden` e verifica che il suo valore sia `true`.
7. Salva la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere successivamente lo stesso elemento, richiama `field.getPivotItems().get("fruit").setIsDetailHidden(false)` e richiama di nuovo `pivotTable.calculateData()`.
La struttura prevista prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e mostra `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e mostra `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso soltanto `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- L'elemento `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.hideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.showAllDetails()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi non accettano argomenti.
Applica l'operazione al campo esterno `category`, in modo che i dettagli del campo interno `product` al di sotto di ciascuna categoria siano inclusi nell'operazione. Richiama `pivotTable.calculateData()` dopo ogni operazione per aggiornare la struttura renderizzata.
Utilizza la seguente sequenza per controllare un intero campo:
1. Crea la stessa PivotTable di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Ottieni il `PivotField` `category` da `pivotTable.getRowFields()`.
3. Richiama `categoryField.hideAllDetails()` senza argomenti.
4. Richiama `pivotTable.calculateData()`.
5. Conferma che rimangano soltanto `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Richiama `categoryField.showAllDetails()` senza argomenti.
7. Richiama di nuovo `pivotTable.calculateData()`.
8. Conferma che la struttura completa sia stata ripristinata.
9. Salva la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.getShowDrill()` restituisce un valore booleano il cui valore predefinito è `true`, mentre `PivotTable.setShowDrill(value)` lo modifica. Questa impostazione corrisponde all'opzione di Excel **Mostra pulsanti di espansione/compressione** in Opzioni tabella pivot.
Richiama `pivotTable.setShowDrill(false)` per nascondere i pulsanti `+` e `-` accanto alle etichette di riga. La proprietà viene memorizzata nella definizione della PivotTable come attributo `showDrill` e rimane invariata dopo il salvataggio e il ricaricamento della cartella di lavoro.
L'opzione per la visualizzazione dei pulsanti controlla soltanto la loro visibilità. Non modifica quali elementi pivot sono espansi o compressi. Non confonderla con `PivotTable.getEnableDrilldown()` e `PivotTable.setEnableDrilldown(value)`, che controllano la navigazione con doppio clic verso le righe di origine anziché la visualizzazione dei controlli di espansione della struttura.
Utilizza la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga conservata:
1. Crea la stessa PivotTable di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Conferma che il valore restituito da `pivotTable.getShowDrill()` per la nuova PivotTable sia `true`.
3. Richiama `pivotTable.setShowDrill(false)` senza modificare il valore restituito da `pivotTable.getEnableDrilldown()`.
4. Richiama `pivotTable.calculateData()` per aggiornare la struttura della PivotTable.
5. Salva la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riapri la cartella di lavoro salvata, esamina la prima PivotTable del primo foglio di lavoro e verifica che `pivotTable.getShowDrill()` rimanga `false`.
I pulsanti `+` e `-` non vengono più visualizzati accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura espansa predefinita rimane espansa.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-cpp/discrete-group-pivot-fields/)
- [Mostra o filtra i 10 principali nella tabella pivot](/cells/it/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Aggiorna la tabella pivot](/cells/it/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}