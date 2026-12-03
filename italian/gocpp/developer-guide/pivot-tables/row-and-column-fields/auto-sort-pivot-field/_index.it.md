---
title: Ordinamento automatico del campo pivot
linktitle: Ordinamento automatico del campo pivot
description: Scopri come ordinare automaticamente un campo pivot in una tabella pivot di Excel in base alle etichette, ai totali generali di un campo dati o ai valori di una riga o colonna selezionata e come rileggere le impostazioni di ordinamento automatico con Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, tabella pivot, ordinamento automatico, PivotField, SortBy, SortOrder, SortSetting, totale generale, C++, tabella pivot di Excel
type: docs
weight: 110
url: /it/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Per impostazione predefinita, un campo pivot mantiene i propri elementi nell'ordine dell'origine. Aspose.Cells può ordinare automaticamente gli elementi di un campo pivot mediante i metodi `PivotField.SortBy`, che corrispondono alle opzioni **AutoSort** di un PivotTable di Excel:
- `PivotField.SortBy(SortOrder)` ordina gli elementi in base alle rispettive didascalie, ovvero all'etichetta.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` ordina gli elementi in base ai valori di un campo dati. L'implementazione Go non può passare un valore `null` per `cellName` e rifiuta anche un valore vuoto; passare quindi il nome di una cella all'interno di una colonna o di una riga di valori per classificare gli elementi in base alla colonna o alla riga selezionata. L'esempio del totale generale riportato di seguito usa `F6`, la cella del totale generale della colonna dei dati, e produce pertanto l'ordine basato sui totali generali.
- `PivotField.GetSortSetting()` rilegge la configurazione di ordinamento automatico applicata, restituendola come oggetto `PivotFieldSortSetting`.
L'argomento `fieldSortedBy` è l'indice basato su zero del campo dati i cui valori determinano la classificazione degli elementi, quindi `0` indica il primo campo nell'area dei dati e `1` il secondo. `SortOrder` fornisce `SortOrder_Ascending`, `SortOrder_Descending` e `SortOrder_Natural`, dove `SortOrder_Natural` mantiene gli elementi nell'ordine dell'origine.
Dopo aver applicato un ordinamento, chiamare `PivotTable.CalculateData()` in modo che l'area renderizzata della PivotTable rifletta il nuovo ordine degli elementi. La raccolta restituita da `GetPivotItems()` per il campo stesso mantiene l'ordine dell'origine; vengono riordinati solo le righe e le colonne renderizzate. Per questo motivo, gli esempi seguenti leggono le celle renderizzate dell'area della tabella pivot.

{{% alert color="primary" %}}
I membri classici deprecati dell'ordinamento automatico (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault` e la variante di `SortBy` che accetta un `PivotLineType`) non sono supportati dall'implementazione Go. Utilizzare invece `SortBy_SortOrder`, `SortBy_SortOrder_Int_String` e `GetSortSetting()`.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un PivotTable che elenca le regioni nell'ordine dell'origine è difficile da consultare. Ordinando alfabeticamente il campo di riga in base all'etichetta si ottiene un ordine stabile e prevedibile.
- Una relazione sulle vendite risulta più chiara quando i migliori risultati compaiono per primi. Ordinando un campo di riga in base ai totali generali di un campo dati e in ordine decrescente, il totale più elevato viene portato in cima.
- Quando un PivotTable colloca un campo nell'area delle colonne, la classificazione relevante riguarda spesso una sola riga, ad esempio i valori di un singolo trimestre o di una singola regione. Ordinando in base a una riga o colonna selezionata, gli elementi vengono classificati in base ai valori di quella specifica riga o colonna anziché in base ai totali generali.
- Un flusso di lavoro che riapre cartelle di lavoro salvate può verificare una configurazione di ordinamento automatico esistente tramite `PivotField.GetSortSetting()`, senza riapplicare alcun ordinamento.

## **Ordinamento per etichetta**
`PivotField.SortBy(SortOrder)` ordina gli elementi di un campo pivot in base alle rispettive didascalie. Se applicato a un campo di riga, dopo la chiamata a `PivotTable.CalculateData()` le etichette delle righe vengono visualizzate in ordine alfabetico crescente.
I dati di esempio contengono tre regioni in un ordine di origine non alfabetico: `West`, `East` e `North`. La colonna `sales` è l'unico campo dati.
Utilizzare la seguente sequenza per ordinare un campo di riga in base all'etichetta:
1. Creare la PivotTable di esempio con `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` e utilizzare direttamente la `PivotTable` restituita.
2. Aggiungere `region` all'area delle righe e `sales` all'area dei dati.
3. Chiamare `pivotTable.CalculateData()` una volta, in modo che il corpo della PivotTable esista.
4. Chiamare `regionField.SortBy_SortOrder(SortOrder_Ascending)` sul campo di riga.
5. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette delle righe renderizzate.
6. Salvare la cartella di lavoro come `outputAutoSortByLabel.xlsx`.
Le righe renderizzate passano dall'ordine di origine `West`, `East`, `North` all'ordine `East`, `North`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
Se il campo dispone già di una configurazione di ordinamento automatico basata sui valori, la chiamata `SortBy_SortOrder` con un solo argomento ne modifica soltanto la direzione; non riporta il campo alla modalità di ordinamento per etichette. Controllare `PivotField.GetSortSetting().IsSortByLabels()` per confermare la modalità attiva.
{{% /alert %}}

{{% alert color="warning" %}}
**Nota sull'implementazione Go (v26.10)**: dopo un ordinamento automatico applicato tramite `SortBy_SortOrder` o `SortBy_SortOrder_Int_String` — l'ordinamento per etichetta riportato sopra e gli esempi `F6`/`G7`/`H4` riportati di seguito — la didascalia del primo elemento visualizzato del campo ordinato viene talvolta letta come una stringa malformata anziché come la propria etichetta. Il fenomeno è stato osservato in circa metà delle esecuzioni e il valore malformato può persistere nel file salvato. L'ordine degli elementi ottenuto tramite l'ordinamento è corretto e le impostazioni di ordinamento automatico non vengono compromesse; soltanto quella singola stringa visualizzata risulta danneggiata. Per questo motivo, gli esempi di questa pagina descrivono l'ordine previsto nel testo anziché garantire un risultato stampato. Rieseguire l'esempio e riaprire il file salvato se una didascalia visualizzata appare corrotta.
{{% /alert %}}

## **Ordinamento in base ai totali generali di un campo dati**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` classifica gli elementi di un campo pivot in base ai valori di un campo dati anziché in base alle didascalie. L'implementazione Go non può passare un valore `null` per `cellName` e rifiuta anche un valore vuoto con l'errore `Invalid cell name`; pertanto la classificazione in base ai totali generali avviene tramite `F6`, la cella del totale generale della colonna dei dati. Classificando le regioni in base ai valori dell'unica colonna di valori si ottiene esattamente l'ordine basato sui totali generali.
Dai dati di esempio risultano i totali per regione: `West` con `60`, `East` con `70` e `North` con `80`. Un ordinamento decrescente in base ai totali generali sposta quindi `North` in cima.
Utilizzare la seguente sequenza per ordinare un campo di riga in base ai totali generali:
1. Creare la stessa PivotTable di esempio con `region` nell'area delle righe e `sales` come unico campo dati.
2. Chiamare `pivotTable.CalculateData()` una volta, in modo che il corpo della PivotTable esista.
3. Chiamare `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` per classificare le regioni in base ai valori complessivi della colonna `sales`.
4. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortByGrandTotal.xlsx`.
Le righe renderizzate passano dall'ordine `West`, `East`, `North` all'ordine `North`, `East`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **Ordinamento in base a una riga o colonna selezionata**
Lo stesso metodo a tre argomenti classifica gli elementi in base ai valori di una colonna o riga selezionata quando `cellName` indica una cella all'interno di tale colonna o riga. Qualsiasi cella della colonna dei valori può essere usata con un campo di riga, sia che si tratti di una cella del corpo, della cella del totale generale o della cella dell'intestazione di colonna, perché Aspose.Cells determina la colonna a cui appartiene la cella; lo stesso vale per una riga di valori con un campo di colonna. Gli esempi usano la cella del totale generale. Una cella esterna alle colonne dei valori, ad esempio una cella dell'etichetta di riga o una cella esterna all'area della tabella pivot, fa sì che l'implementazione Go restituisca un errore di valore fuori intervallo.
Nei dati di esempio, il campo `quarter` è ora collocato nell'area delle colonne. La PivotTable renderizzata inizia dalla cella `E2`; di conseguenza, le intestazioni dei trimestri si trovano nella riga `3`, le righe delle regioni occupano le righe da `4` a `6` e la riga del totale generale è la `7`. La colonna `G` contiene i valori `Q2`; pertanto `G7` è la cella del totale generale della colonna `Q2`.
Utilizzare la seguente sequenza per ordinare un campo di riga in base a una colonna selezionata:
1. Creare la PivotTable di esempio con `region` nell'area delle righe, `quarter` nell'area delle colonne e `sales` nell'area dei dati.
2. Chiamare `pivotTable.CalculateData()` una volta, in modo che il corpo della PivotTable esista.
3. Chiamare `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` per classificare le regioni in base ai valori della colonna `Q2`.
4. Chiamare nuovamente `pivotTable.CalculateData()` e leggere le etichette delle righe renderizzate.
5. Salvare la cartella di lavoro come `outputAutoSortBySelectedColumn.xlsx`.
I valori `Q2` sono `East` con `60`, `North` con `50` e `West` con `20`, quindi un ordinamento decrescente produce l'ordine `East`, `North`, `West` (consultare la nota sull'implementazione Go riportata sopra per quanto riguarda le didascalie visualizzate).

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

Per un campo di colonna, l'ordinamento funziona allo stesso modo, salvo che la cella selezionata identifica una riga. La colonna del totale generale è la colonna `H` e la riga `West` è la riga `4`, quindi `H4` è la cella del totale generale della riga `West`. La riga `West` contiene `Q1` con `40` e `Q2` con `20`; pertanto un ordinamento decrescente in base a tale riga colloca `Q1` prima di `Q2`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **Ottenere le impostazioni di ordinamento automatico**
`PivotField.GetSortSetting()` restituisce la configurazione di ordinamento automatico attualmente applicata al campo come oggetto `PivotFieldSortSetting`. I membri dell'oggetto indicano il modo in cui il campo viene ordinato:
- `GetSortType()` restituisce la direzione dell'ordinamento: `0` per `SortOrder_Ascending`, `1` per `SortOrder_Descending` e `2` per `SortOrder_Natural`, che mantiene gli elementi nell'ordine dell'origine. Un nuovo campo restituisce `2`.
- `IsSortByLabels()` restituisce `true` quando gli elementi vengono ordinati in base alle didascalie.
- `GetSortBy()` restituisce l'indice basato su zero del campo dati i cui valori determinano la classificazione degli elementi, oppure `-1` quando il campo viene ordinato per etichette.
- `GetCell()` restituisce il nome della cella che identifica la colonna o la riga di valori selezionata. In questa versione dell'implementazione Go, restituisce una stringa malformata dopo un ordinamento basato sul nome di una cella; pertanto l'esempio seguente non ne stampa il valore.
- `GetLineTypeSortedBy()` restituisce `2` (`GrandTotal`) quando gli elementi vengono classificati in base ai totali generali e `0` (`Regular`) quando vengono classificati in base a una riga o colonna selezionata. Anche l'ordinamento per etichette restituisce `2`, quindi `IsSortByLabels()` è il membro che distingue le modalità.
- `IsSimpleSort()` restituisce `true` per un nuovo campo e resta `true` anche dopo l'applicazione dei metodi `SortBy`.
La configurazione viene memorizzata con la PivotTable e rimane valida dopo il salvataggio e il ricaricamento della cartella di lavoro.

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
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **Articoli correlati**
- [Raggruppare i campi pivot nella tabella pivot](/cells/it/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Mostrare o filtrare i primi 10 in una tabella pivot](/cells/it/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Espandere e comprimere gli elementi dei campi pivot](/cells/it/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}