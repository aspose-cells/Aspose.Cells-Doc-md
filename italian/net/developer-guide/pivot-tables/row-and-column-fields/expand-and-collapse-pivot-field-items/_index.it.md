---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scoprire come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, tabella pivot, espansione, compressione, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, tabella pivot di Excel
type: docs
weight: 100
url: /it/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Un `PivotTable` con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura che contiene un campo `category` esterno e un campo `product` interno, ogni elemento `category` contiene sotto di sé gli elementi `product` corrispondenti.
Aspose.Cells offre tre controlli distinti per gestire questa struttura:
- `PivotItem.IsDetailHidden` controlla lo stato espanso o compresso di un singolo elemento pivot.
- `PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` controllano i dettagli di ogni elemento di un campo.
- `PivotTable.ShowDrill` controlla se i pulsanti `+` e `-` di espansione e compressione appaiano nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono aspetti distinti. L'impostazione di `ShowDrill` su `false` nasconde i pulsanti, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` sono metodi senza parametri e devono essere chiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un `PivotTable` che contiene due o più campi nell'area delle righe, come `category` e `product`, visualizza ogni elemento `category` esterno con i rispettivi elementi `product` interni al di sotto.
- Le strutture gerarchiche di grandi dimensioni possono diventare difficili da consultare. La compressione degli elementi selezionati produce un report in cui il riepilogo viene visualizzato per primo, consentendo agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.IsDetailHidden`, il controllo a livello di campo tramite `PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` e la visibilità dei pulsanti di espansione/compressione tramite `PivotTable.ShowDrill`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.IsDetailHidden` è una proprietà booleana che può essere impostata. Impostarla su `true` per comprimere un elemento e nascondere le righe aggiunte dal campo delle righe interno. Impostarla su `false` per espandere l'elemento e visualizzare nuovamente tali righe.
La struttura di esempio usa `category` come campo delle righe esterno e `product` come campo delle righe interno. Recuperare l'elemento `fruit` tramite l'indicizzatore di stringa di `PivotItemCollection`, ad esempio `field.PivotItems["fruit"]`.
Usare la seguente sequenza per controllare un singolo elemento:
1. Creare il `PivotTable` di esempio con `sheet.PivotTables.Add("=A1:C6", 1, 4)` e usare direttamente l'oggetto `PivotTable` restituito.
2. Aggiungere prima `category` e poi `product` all'area delle righe. Aggiungere `amount` all'area dei dati.
3. Ottenere il `PivotField` `category` dalla raccolta dei campi riga del `PivotTable`.
4. Impostare `field.PivotItems["fruit"].IsDetailHidden` su `true` per comprimere solo l'elemento `fruit`.
5. Chiamare `pivotTable.CalculateData()` per aggiornare il layout renderizzato del `PivotTable`.
6. Leggere nuovamente `field.PivotItems["fruit"].IsDetailHidden` e verificare che il valore sia `true`.
7. Salvare la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere in seguito lo stesso elemento, impostare la proprietà `IsDetailHidden` su `false` e chiamare nuovamente `pivotTable.CalculateData()`.
Il layout previsto prima della compressione di `fruit` è:
- `fruit` ha un subtotale di `105` e visualizza `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e visualizza `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso solo `fruit`:
- Le righe subordinate di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.HideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.ShowAllDetails()` espande tutti gli elementi compressi in precedenza in quel campo. Entrambi i metodi sono privi di argomenti.
Applicare l'operazione al campo `category` esterno, in modo che i dettagli del campo `product` sotto ciascun elemento `category` siano interessati. Chiamare `pivotTable.CalculateData()` dopo ogni operazione per aggiornare il layout renderizzato.
Usare la seguente sequenza per controllare un intero campo:
1. Creare lo stesso `PivotTable` di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Ottenere il `PivotField` `category` dalla raccolta dei campi riga.
3. Chiamare `categoryField.HideAllDetails()` senza argomenti.
4. Chiamare `pivotTable.CalculateData()`.
5. Confermare che rimangano soltanto `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `categoryField.ShowAllDetails()` senza argomenti.
7. Chiamare nuovamente `pivotTable.CalculateData()`.
8. Confermare che la struttura gerarchica completa sia stata ripristinata.
9. Salvare la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura gerarchica ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.ShowDrill` è una semplice proprietà booleana il cui valore predefinito è `true`. Corrisponde all'opzione **Mostra pulsanti di espansione/compressione** di Excel nelle Opzioni tabella pivot.
Impostare `ShowDrill` su `false` per nascondere i pulsanti `+` e `-` accanto alle etichette di riga. La proprietà viene memorizzata nella definizione del `PivotTable` come attributo `showDrill` e viene mantenuta dopo il salvataggio e il ricaricamento della cartella di lavoro.
`ShowDrill` controlla soltanto la visibilità dei pulsanti. Non modifica quali elementi pivot siano espansi o compressi. Non confonderlo con `EnableDrilldown`, che controlla la navigazione verso le righe di origine mediante doppio clic anziché la visualizzazione dei controlli di espansione della struttura gerarchica.
Usare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga mantenuta:
1. Creare lo stesso `PivotTable` di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Confermare che il valore `ShowDrill` del nuovo `PivotTable` sia `true`.
3. Impostare `pivotTable.ShowDrill` su `false` senza modificare `EnableDrilldown`.
4. Chiamare `pivotTable.CalculateData()` per aggiornare il layout del `PivotTable`.
5. Salvare la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riaprire la cartella di lavoro salvata, esaminare il primo `PivotTable` nel primo foglio di lavoro e verificare che `ShowDrill` rimanga `false`.
I pulsanti `+` e `-` non compaiono più accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura gerarchica espansa predefinita rimane espansa.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **Articoli correlati**
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/net/discrete-group-pivot-fields/)
- [Primi 10: mostra o filtra nella tabella pivot](/cells/it/net/top-10-show-or-filter-in-pivot-table/)
- [Aggiornare la tabella pivot](/cells/it/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}