---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scoprire come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, tabella pivot, espandere, comprimere, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, tabella pivot di Excel
type: docs
weight: 100
url: /it/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Un oggetto PivotTable con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura gerarchica che contiene un campo `category` superiore e un campo `product` subordinato, ogni elemento della categoria contiene al di sotto gli elementi di prodotto corrispondenti.
Aspose.Cells offre tre controlli distinti per gestire questa struttura gerarchica:
- `PivotItem.IsDetailHidden` controlla lo stato espanso o compresso di un singolo elemento pivot.
- `PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` controllano i dettagli di ogni elemento in un campo.
- `PivotTable.ShowDrill` controlla se i pulsanti di espansione e compressione `+` e `-` vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono aspetti distinti. L'impostazione di `ShowDrill` su `false` nasconde i pulsanti di espansione/compressione, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` sono metodi privi di parametri e devono essere chiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un oggetto PivotTable che contiene due o più campi nell'area delle righe, come `category` e `product`, visualizza ogni elemento di categoria superiore con i relativi elementi di prodotto subordinati al di sotto.
- Le strutture gerarchiche di grandi dimensioni possono diventare difficili da consultare. La compressione degli elementi selezionati produce un report incentrato sulla sintesi, consentendo agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.IsDetailHidden`, il controllo a livello di campo tramite `PivotField.ShowAllDetails()` e `PivotField.HideAllDetails()` e la visibilità dei pulsanti di espansione/compressione tramite `PivotTable.ShowDrill`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.IsDetailHidden` è una proprietà `bool` impostabile. Impostarla su `true` per comprimere un elemento e nascondere le righe fornite dal campo riga subordinato. Impostarla su `false` per espandere l'elemento e mostrare nuovamente tali righe.
La struttura gerarchica dell'esempio usa `category` come campo riga superiore e `product` come campo riga subordinato. Recuperare l'elemento `fruit` tramite `PivotItemCollection`, ad esempio `field.PivotItems["fruit"]`.
Utilizzare la seguente sequenza per controllare un singolo elemento:
1. Creare la tabella pivot di esempio con `sheet.PivotTables.Add("=A1:C6", 1, 4)` e utilizzare direttamente la `PivotTable` restituita.
2. Aggiungere prima `category` all'area delle righe e quindi `product` alla stessa area. Aggiungere `amount` all'area dei dati.
3. Ottenere il `PivotField` `category` dalla raccolta dei campi riga della PivotTable.
4. Impostare `field.PivotItems["fruit"].IsDetailHidden` su `true` per comprimere solo l'elemento `fruit`.
5. Chiamare `pivotTable.CalculateData()` per aggiornare il layout della PivotTable renderizzata.
6. Leggere nuovamente `field.PivotItems["fruit"].IsDetailHidden` e verificare che il suo valore sia `true`.
7. Salvare la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere in un secondo momento lo stesso elemento, impostare la proprietà `IsDetailHidden` su `false` e chiamare di nuovo `pivotTable.CalculateData()`.
La struttura prevista prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e visualizza `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e visualizza `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso solo `fruit`:
- Le righe subordinate a `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.HideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.ShowAllDetails()` espande tutti gli elementi precedentemente compressi in tale campo. Entrambi i metodi non accettano argomenti.
Applicare l'operazione al campo `category` superiore in modo che vengano interessati i dettagli di `product` al di sotto di ogni categoria. Chiamare `pivotTable.CalculateData()` dopo ogni operazione per aggiornare il layout renderizzato.
Utilizzare la seguente sequenza per controllare un intero campo:
1. Creare la stessa tabella pivot di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Ottenere il `PivotField` `category` dalla raccolta dei campi riga.
3. Chiamare `categoryField.HideAllDetails()` senza argomenti.
4. Chiamare `pivotTable.CalculateData()`.
5. Confermare che rimangano solo `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `categoryField.ShowAllDetails()` senza argomenti.
7. Chiamare di nuovo `pivotTable.CalculateData()`.
8. Confermare che la struttura gerarchica completa sia stata ripristinata.
9. Salvare la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura gerarchica ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.ShowDrill` è una semplice proprietà `bool` con valore predefinito `true`. Corrisponde all'opzione **Mostra pulsanti di espansione/compressione** di Excel nelle Opzioni della tabella pivot.
Impostare `ShowDrill` su `false` per nascondere i pulsanti di espansione/compressione `+` e `-` accanto alle etichette di riga. La proprietà viene memorizzata nella definizione della PivotTable come attributo `showDrill` e viene conservata dopo il salvataggio e il ricaricamento della cartella di lavoro.
`ShowDrill` controlla solo la visibilità dei pulsanti. Non modifica quali elementi pivot sono espansi o compressi. Non confonderlo con `EnableDrilldown`, che controlla la navigazione tramite doppio clic verso le righe di origine anziché la visualizzazione dei controlli di espansione della struttura gerarchica.
Utilizzare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga conservata:
1. Creare la stessa tabella pivot di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Confermare che il valore `ShowDrill` della nuova PivotTable sia `true`.
3. Impostare `pivotTable.ShowDrill` su `false` senza modificare `EnableDrilldown`.
4. Chiamare `pivotTable.CalculateData()` per aggiornare il layout della PivotTable.
5. Salvare la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riaprire la cartella di lavoro salvata, esaminare la prima PivotTable nel primo foglio di lavoro e verificare che `ShowDrill` rimanga `false`.
I pulsanti `+` e `-` non compaiono più accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura gerarchica predefinita rimane espansa.

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **Articoli correlati**
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Mostra o filtra i 10 principali nella tabella pivot](/cells/it/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}