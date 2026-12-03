---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scoprire come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for Node.js tramite Java.
keywords: Aspose.Cells, Node.js tramite Java, tabella pivot, espandere, comprimere, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tabella pivot di Excel
type: docs
weight: 100
url: /it/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Un oggetto PivotTable con più campi nell'area delle righe visualizza uno schema. In uno schema che contiene un campo `category` esterno e un campo `product` interno, ogni elemento della categoria contiene al di sotto gli elementi del prodotto corrispondenti.
Aspose.Cells fornisce tre controlli distinti per gestire questo schema:
- `PivotItem.setDetailHidden(Boolean)` controlla lo stato espanso o compresso di un singolo elemento pivot.
- `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` controllano i dettagli di ogni elemento di un campo.
- `PivotTable.setShowDrill(Boolean)` controlla se i pulsanti di espansione e compressione `+` e `-` vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono questioni distinte. La chiamata a `pivotTable.setShowDrill(false)` nasconde i pulsanti, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` e `PivotField.hideAllDetails()` sono metodi senza parametri e devono essere chiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che contiene due o più campi nell'area delle righe, come `category` e `product`, visualizza ciascun elemento della categoria esterna con i relativi elementi del prodotto interno al di sotto.
- Gli schemi di grandi dimensioni possono diventare difficili da esaminare. La compressione degli elementi selezionati produce una relazione basata sui riepiloghi, consentendo agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.setDetailHidden(Boolean)`, il controllo a livello di campo tramite `PivotField.showAllDetails()` e `PivotField.hideAllDetails()`, nonché il controllo della visibilità dei pulsanti di espansione e compressione tramite `PivotTable.setShowDrill(Boolean)`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.setDetailHidden(Boolean)` controlla lo stato di occultamento dei dettagli di un singolo elemento pivot. Passare `true` per comprimere un elemento e nascondere le righe aggiunte dal campo delle righe interno. Passare `false` per espandere l'elemento e visualizzare nuovamente queste righe.
Lo schema di esempio usa `category` come campo delle righe esterno e `product` come campo delle righe interno. Recuperare l'elemento `fruit` da `PivotItemCollection` mediante una chiave stringa, ad esempio `field.getPivotItems().get("fruit")`.
Usare la seguente sequenza per controllare un singolo elemento:
1. Creare l'oggetto PivotTable di esempio con `sheet.getPivotTables().add("=A1:C6", 1, 4)` e utilizzare direttamente l'oggetto PivotTable restituito.
2. Aggiungere `category` all'area delle righe per primo e `product` per secondo. Aggiungere `amount` all'area dei dati.
3. Ottenere l'oggetto PivotField corrispondente a `category` dalla raccolta dei campi di riga della PivotTable.
4. Chiamare `field.getPivotItems().get("fruit").setDetailHidden(true)` per comprimere soltanto l'elemento `fruit`.
5. Chiamare `pivotTable.calculateData()` per aggiornare la disposizione renderizzata della PivotTable.
6. Chiamare nuovamente `field.getPivotItems().get("fruit").isDetailHidden()` e verificare che il valore sia `true`.
7. Salvare la cartella di lavoro con `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
Per espandere in seguito lo stesso elemento, chiamare `setDetailHidden(false)` sull'elemento e chiamare nuovamente `pivotTable.calculateData()`.
La disposizione prevista prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e visualizza `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e visualizza `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso soltanto `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- Il valore di `Grand Total` rimane `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.hideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.showAllDetails()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi non accettano argomenti.
Applicare l'operazione al campo esterno `category`, in modo che siano interessati i dettagli del campo interno `product` al di sotto di ciascuna categoria. Chiamare `pivotTable.calculateData()` dopo ogni operazione per aggiornare la disposizione renderizzata.
Usare la seguente sequenza per controllare un intero campo:
1. Creare lo stesso oggetto PivotTable di esempio, con `category` e `product` nell'area delle righe in questo ordine e `amount` nell'area dei dati.
2. Ottenere l'oggetto PivotField corrispondente a `category` dalla raccolta dei campi di riga.
3. Chiamare `categoryField.hideAllDetails()` senza argomenti.
4. Chiamare `pivotTable.calculateData()`.
5. Confermare che rimangano soltanto `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `categoryField.showAllDetails()` senza argomenti.
7. Chiamare nuovamente `pivotTable.calculateData()`.
8. Confermare che lo schema completo sia stato ripristinato.
9. Salvare la cartella di lavoro con `workbook.save("outputExpandCollapsePivotField.xlsx")`.
Lo schema ripristinato contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.getShowDrill()` e `PivotTable.setShowDrill(Boolean)` accedono a una semplice proprietà Boolean il cui valore predefinito è `true`. La proprietà corrisponde all'opzione **Mostra pulsanti di espansione/compressione** di Excel nelle Opzioni della tabella pivot.
Chiamare `pivotTable.setShowDrill(false)` per nascondere i pulsanti `+` e `-` accanto alle etichette di riga. La proprietà viene memorizzata nella definizione della PivotTable come attributo `showDrill` e viene mantenuta dopo il salvataggio e il ricaricamento della cartella di lavoro.
`getShowDrill()` controlla soltanto la visibilità dei pulsanti. Non modifica quali elementi pivot sono espansi o compressi. Non confonderlo con `getEnableDrilldown()` e `setEnableDrilldown(Boolean)`, che controllano la navigazione in profondità con doppio clic verso le righe di origine anziché la visualizzazione dei controlli di espansione dello schema.
Usare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga mantenuta:
1. Creare lo stesso oggetto PivotTable di esempio, con `category` e `product` nell'area delle righe in questo ordine e `amount` nell'area dei dati.
2. Confermare che `pivotTable.getShowDrill()` restituisca `true` per la nuova PivotTable.
3. Chiamare `pivotTable.setShowDrill(false)` senza modificare l'impostazione `EnableDrilldown`.
4. Chiamare `pivotTable.calculateData()` per aggiornare la disposizione della PivotTable.
5. Salvare la cartella di lavoro con `workbook.save("outputShowDrillButtons.xlsx")`.
6. Riaprire la cartella di lavoro salvata, esaminare la prima PivotTable nel primo foglio di lavoro e verificare che `getShowDrill()` restituisca `false`.
I pulsanti `+` e `-` non compaiono più accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, lo schema espanso predefinito rimane espanso.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Articoli correlati**
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/nodejs-java/discrete-group-pivot-fields/)
- [Visualizzare o filtrare i 10 principali nella tabella pivot](/cells/it/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Aggiornare la tabella pivot](/cells/it/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}