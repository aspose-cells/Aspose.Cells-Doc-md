---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scopri come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for Java.
keywords: Aspose.Cells, Java, tabella pivot, espansione, compressione, PivotItem, PivotField, showDrill, isDetailHidden, tabella pivot di Excel
type: docs
weight: 100
url: /it/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Una PivotTable con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura gerarchica che contiene un campo `category` esterno e un campo `product` interno, ogni elemento `category` contiene al di sotto gli elementi `product` corrispondenti.
Aspose.Cells fornisce tre controlli distinti per gestire questa struttura gerarchica:
- `PivotItem.isDetailHidden()` e `PivotItem.setDetailHidden(boolean)` controllano lo stato di espansione o compressione di un singolo elemento pivot.
- `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` controllano i dettagli di tutti gli elementi di un campo.
- `PivotTable.getShowDrill()` e `PivotTable.setShowDrill(boolean)` controllano se i pulsanti di espansione e compressione `+` e `-` vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono aspetti distinti. La chiamata `pivotTable.setShowDrill(false)` nasconde i pulsanti di espansione e compressione, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` e `PivotField.hideAllDetails()` sono metodi senza parametri e devono essere richiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Una PivotTable che contiene due o più campi nell'area delle righe, ad esempio `category` e `product`, visualizza ogni elemento `category` esterno con i rispettivi elementi `product` interni al di sotto.
- Le strutture gerarchiche di grandi dimensioni possono risultare difficili da consultare. La compressione degli elementi selezionati produce un rapporto incentrato sui riepiloghi, consentendo agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di singolo elemento tramite `PivotItem.isDetailHidden()` e `PivotItem.setDetailHidden(boolean)`, il controllo dell'intero campo tramite `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` e la visibilità dei pulsanti di espansione e compressione tramite `PivotTable.getShowDrill()` e `PivotTable.setShowDrill(boolean)`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.isDetailHidden()` restituisce lo stato di espansione o compressione dell'elemento, mentre `PivotItem.setDetailHidden(boolean)` lo modifica. Imposta il valore su `true` per comprimere un elemento e nascondere le righe fornite dal campo di riga interno. Impostalo su `false` per espandere l'elemento e mostrare nuovamente queste righe.
La struttura gerarchica dell'esempio usa `category` come campo di riga esterno e `product` come campo di riga interno. Recupera l'elemento `fruit` tramite l'indicizzatore basato su stringa di `PivotItemCollection`, ad esempio `field.getPivotItems().get("fruit")`.
Utilizza la seguente sequenza per controllare un singolo elemento:
1. Crea la PivotTable dell'esempio con `sheet.getPivotTables().add("=A1:C6", 1, 4)` e utilizza direttamente la PivotTable restituita.
2. Aggiungi prima `category` all'area delle righe e poi `product` all'area delle righe. Aggiungi `amount` all'area dei dati.
3. Ottieni il `PivotField` `category` dalla raccolta dei campi di riga della PivotTable.
4. Richiama `field.getPivotItems().get("fruit").setDetailHidden(true)` per comprimere soltanto l'elemento `fruit`.
5. Richiama `pivotTable.calculateData()` per aggiornare la disposizione renderizzata della PivotTable.
6. Rileggi `field.getPivotItems().get("fruit").isDetailHidden()` e verifica che il valore sia `true`.
7. Salva la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere successivamente lo stesso elemento, richiama `field.getPivotItems().get("fruit").setDetailHidden(false)` e richiama di nuovo `pivotTable.calculateData()`.
La disposizione prevista prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e visualizza `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e visualizza `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso soltanto `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.hideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.showAllDetails()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi non richiedono argomenti.
Applica l'operazione al campo `category` esterno, in modo che vengano interessati i dettagli interni `product` presenti sotto ogni categoria. Richiama `pivotTable.calculateData()` dopo ogni operazione per aggiornare la disposizione renderizzata.
Utilizza la seguente sequenza per controllare un intero campo:
1. Crea la stessa PivotTable dell'esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Ottieni il `PivotField` `category` dalla raccolta dei campi di riga.
3. Richiama `categoryField.hideAllDetails()` senza argomenti.
4. Richiama `pivotTable.calculateData()`.
5. Conferma che rimangano soltanto `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Richiama `categoryField.showAllDetails()` senza argomenti.
7. Richiama di nuovo `pivotTable.calculateData()`.
8. Conferma che la struttura gerarchica completa venga ripristinata.
9. Salva la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura gerarchica ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.getShowDrill()` restituisce l'impostazione relativa alla visibilità dei pulsanti di espansione e compressione, il cui valore predefinito è `true`. Corrisponde all'opzione **Mostra pulsanti di espansione/compressione** di Excel nelle Opzioni tabella pivot.
Richiama `pivotTable.setShowDrill(false)` per nascondere i pulsanti di espansione e compressione `+` e `-` accanto alle etichette di riga. L'impostazione viene memorizzata nella definizione della PivotTable come attributo `showDrill` e viene mantenuta dopo il salvataggio e il ricaricamento della cartella di lavoro.
L'impostazione dei pulsanti di espansione e compressione controlla soltanto la loro visibilità. Non modifica quali elementi pivot siano espansi o compressi. Non confonderla con `PivotTable.getEnableDrilldown()` e `PivotTable.setEnableDrilldown(boolean)`, che controllano l'esplorazione al doppio clic delle righe di origine anziché la visualizzazione dei controlli di espansione della struttura gerarchica.
Utilizza la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga mantenuta:
1. Crea la stessa PivotTable dell'esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Conferma che `pivotTable.getShowDrill()` restituisca `true` per la nuova PivotTable.
3. Richiama `pivotTable.setShowDrill(false)` senza modificare `pivotTable.getEnableDrilldown()`.
4. Richiama `pivotTable.calculateData()` per aggiornare la disposizione della PivotTable.
5. Salva la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riapri la cartella di lavoro salvata, esamina la prima PivotTable nel primo foglio di lavoro e verifica che `pivotTable.getShowDrill()` restituisca `false`.
I pulsanti `+` e `-` non vengono più visualizzati accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura gerarchica espansa per impostazione predefinita rimane espansa.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/java/discrete-group-pivot-fields/)
- [Visualizza o filtra i primi 10 nella tabella pivot](/cells/it/java/top-10-show-or-filter-in-pivot-table/)
- [Aggiorna la tabella pivot](/cells/it/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}