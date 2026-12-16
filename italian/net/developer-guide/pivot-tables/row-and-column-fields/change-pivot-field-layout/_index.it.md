---
title: Modificare il layout dei campi pivot
linktitle: Modificare il layout
description: Scopri come modificare il layout dei campi di riga annidati della tabella pivot in Aspose.Cells for .NET, utilizzando il layout struttura, il layout compatto, il layout tabellare e i subtotali configurabili della tabella pivot.
keywords: Aspose.Cells, .NET, tabella pivot, campo pivot, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, layout struttura, layout compatto, layout tabellare, subtotali
type: docs
weight: 130
url: /it/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Quando due o più campi vengono inseriti nell'area delle righe di una `PivotTable`, ad esempio `region` sopra `quarter`, gli elementi del campo interno sono annidati sotto quelli del campo esterno. I valori predefiniti e i risultati renderizzati in questa pagina sono stati verificati con Aspose.Cells for .NET 26.11.
Aspose.Cells controlla questo annidamento mediante tre proprietà `bool` accessibili in lettura e scrittura del `PivotField` esterno. Queste proprietà corrispondono alle seguenti opzioni della scheda **Layout e stampa** nella finestra di configurazione dei campi di Excel:
- `ShowInOutlineForm`: **Mostra le etichette degli elementi in forma struttura**
- `ShowInCompactForm`: **Mostra le etichette dal campo successivo nella stessa colonna (compatto)**
- `ShowSubtotalAtTop`: **Mostra i subtotali in cima al gruppo**
- **`PivotField.ShowInOutlineForm`**
  - È una proprietà `bool` accessibile in lettura e scrittura.
  - Il suo valore predefinito è `true` in una `PivotTable` appena creata.
  - L'impostazione a `false` disattiva il layout struttura e produce il layout tabellare.
  - Nel layout tabellare, il primo elemento annidato condivide la riga con l'etichetta del campo esterno, l'etichetta del campo esterno non viene ripetuta sulle righe di dettaglio successive e ogni gruppo termina con una riga separata per il subtotale, ad esempio `West Total`.
- **`PivotField.ShowInCompactForm`**
  - È una proprietà `bool` accessibile in lettura e scrittura.
  - Il suo valore predefinito è `true` in una `PivotTable` appena creata.
  - Quando la proprietà è `true`, le etichette del campo annidato vengono visualizzate nella stessa colonna delle etichette del campo esterno.
  - L'impostazione a `false` assegna al campo annidato una colonna separata, producendo il layout struttura non compatto.
  - Il layout compatto è una sottomodalità del layout struttura. Pertanto, `ShowInCompactForm` influisce sulla visualizzazione solo finché `ShowInOutlineForm` rimane `true`.
- **`PivotField.ShowSubtotalAtTop`**
  - È una proprietà `bool` accessibile in lettura e scrittura.
  - Il suo valore predefinito è `true` in una `PivotTable` appena creata.
  - Quando è `true`, il subtotale di un elemento del campo esterno compare sulla riga dell'elemento, in cima al gruppo.
  - L'impostazione a `false` colloca il subtotale dopo le righe di dettaglio del gruppo, in una riga separata con un'etichetta costituita dal nome dell'elemento seguito dalla parola `Total`, ad esempio `West Total`.

{{% alert color="primary" %}}
Le tre proprietà interagiscono. `ShowInCompactForm` influisce sulla visualizzazione solo mentre `ShowInOutlineForm` è `true`; il layout tabellare prodotto da `ShowInOutlineForm = false` mostra le righe dei subtotali sotto i rispettivi gruppi, indipendentemente dal valore di `ShowSubtotalAtTop`.
{{% /alert %}}

Applica queste proprietà al campo di riga esterno, ossia al campo i cui elementi contengono il campo annidato. Dopo aver modificato una proprietà, chiama `PivotTable.CalculateData()` in modo che l'intervallo renderizzato della `PivotTable` rifletta il nuovo layout. I valori delle proprietà vengono memorizzati nella definizione della `PivotTable` e persistono dopo il salvataggio e il ricaricamento della cartella di lavoro.
Aspose.Cells fornisce inoltre le seguenti scorciatoie senza parametri relative all'intera tabella:
- `PivotTable.ShowInCompactForm()` imposta `ShowInOutlineForm` e `ShowInCompactForm` a `true` per ogni campo di riga.
- `PivotTable.ShowInOutlineForm()` imposta `ShowInOutlineForm` a `true` e `ShowInCompactForm` a `false` per ogni campo di riga.
- `PivotTable.ShowInTabularForm()` imposta entrambe le proprietà a `false` per ogni campo di riga.
`ShowInTabularForm()` è un metodo di `PivotTable`. Per un singolo campo, il layout tabellare si ottiene impostando a `false` la proprietà `ShowInOutlineForm` del campo.

## **Possibili casi d'uso**
- **Riduzione della larghezza orizzontale:** Un report con diversi campi di riga annidati richiede una notevole larghezza nel layout struttura perché ogni campo occupa una colonna. Il layout compatto mantiene le etichette di riga in un'unica colonna e riduce lo spazio orizzontale occupato.
- **Produzione di un elenco tabellare:** Alcuni lettori preferiscono un elenco in cui l'etichetta del campo esterno e il primo elemento interno di ogni gruppo sono affiancati, seguito dalle righe di dettaglio rimanenti e da una riga separata per il subtotale. La disattivazione del layout struttura produce questo risultato.
- **Creazione di report in stile contabile:** Un report contabile può richiedere che ogni subtotale segua le righe di dettaglio del relativo gruppo. L'impostazione di `ShowSubtotalAtTop` a `false` sposta ogni subtotale in fondo al gruppo.

## **Visualizzare le etichette annidate in una colonna separata**
`PivotField.ShowInCompactForm` controlla se le etichette del campo annidato condividono la colonna del campo esterno. Una `PivotTable` creata con Aspose.Cells viene inizializzata nel layout compatto.
1. Creare la cartella di lavoro di esempio e la `PivotTable`.
2. Aggiungere `region` e quindi `quarter` all'area delle righe, aggiungere `sales` all'area dei dati e chiamare `CalculateData()`.
3. Leggere il layout compatto predefinito dalle celle renderizzate.
4. Impostare `ShowInCompactForm` a `false` in `pivotTable.RowFields[0]`, quindi chiamare nuovamente `CalculateData()`.
5. Leggere il layout struttura e salvare la cartella di lavoro come `outputPivotFieldOutlineForm.xlsx`.
Prima della modifica, il layout è il seguente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- L'etichetta del trimestre condivide la colonna E con le etichette delle regioni, mentre i valori occupano la colonna F.
- L'area renderizzata della tabella pivot occupa `E2:F12`.
Dopo l'impostazione di `ShowInCompactForm` a `false`, le etichette annidate passano a una colonna separata mentre il layout struttura rimane attivo. Il layout è quindi il seguente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Le etichette annidate occupano ora la colonna F, mentre i valori occupano la colonna G.
- L'area renderizzata della tabella pivot cresce fino a `E2:G12`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Disattivare il layout struttura**
`PivotField.ShowInOutlineForm` controlla se il campo utilizza il layout struttura. L'impostazione a `false` disattiva tale layout e produce una disposizione tabellare:
- Il primo elemento annidato condivide una riga con l'etichetta del campo esterno.
- L'etichetta del campo esterno non viene ripetuta sulle righe di dettaglio successive del gruppo.
- Ogni gruppo termina con una riga separata per il subtotale.
- `ShowInCompactForm` non ha alcun effetto mentre `ShowInOutlineForm` è `false`, quindi nell'esempio viene mantenuto il valore predefinito.
1. Creare da zero la stessa `PivotTable` di esempio.
2. Impostare `ShowInOutlineForm` a `false` in `pivotTable.RowFields[0]` e chiamare `CalculateData()`.
3. Leggere il layout tabellare dalle celle renderizzate.
4. Salvare la cartella di lavoro come `outputPivotFieldTabularLayout.xlsx`.
Il layout tabellare occupa `E2:G12`. Le intestazioni sono `Row Labels` in `E2`, `quarter` in `F2` e `Sum of sales` in `G2`.
Il gruppo West occupa le righe 3–5:
- `E3` contiene `West`, `F3` contiene `Q1` e `G3` contiene `40`.
- `F4` contiene `Q2` e `G4` contiene `20`. L'etichetta della regione è assente dalla riga 4.
- `E5` contiene `West Total` e `G5` contiene `60`.
Il gruppo East occupa le righe 6–8:
- `E6` contiene `East`, `F6` contiene `Q1` e `G6` contiene `10`.
- `F7` contiene `Q2` e `G7` contiene `60`.
- `E8` contiene `East Total` e `G8` contiene `70`.
Il gruppo North occupa le righe 9–11:
- `E9` contiene `North`, `F9` contiene `Q1` e `G9` contiene `30`.
- `F10` contiene `Q2` e `G10` contiene `50`.
- `E11` contiene `North Total` e `G11` contiene `80`.
`E12` contiene `Grand Total` e `G12` contiene `210`. In questo layout, le righe separate dei subtotali compaiono sotto i rispettivi gruppi, indipendentemente dal valore di `ShowSubtotalAtTop`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Mostrare i subtotali sotto le righe di dettaglio**
`PivotField.ShowSubtotalAtTop` controlla la posizione del subtotale di un elemento del campo esterno. Nel layout compatto predefinito, la proprietà è `true` e il subtotale di una regione compare sulla riga della regione stessa, in cima al gruppo. Quando la proprietà è `false`, la riga della regione conserva l'etichetta ma non contiene alcun valore; le righe di dettaglio la seguono e una riga separata, ad esempio `West Total`, chiude il gruppo.
1. Creare da zero la `PivotTable` di esempio e chiamare `CalculateData()`.
2. Stampare `regionField.ShowSubtotalAtTop` e leggere `F3` per mostrare il layout predefinito con i subtotali in cima.
3. Impostare `regionField.ShowSubtotalAtTop` a `false` e chiamare nuovamente `CalculateData()`.
4. Leggere il nuovo layout e salvare la cartella di lavoro come `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Ricaricare la cartella di lavoro salvata, ottenere nuovamente `RowFields[0]` e leggere `ShowSubtotalAtTop` per mostrare che l'impostazione è memorizzata nella `PivotTable`.
Prima della modifica, l'area della tabella pivot occupa `E2:F12`:
- `E3` contiene `West` e `F3` contiene `60`.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `East`.
Dopo la modifica, l'area della tabella pivot occupa `E2:F15`:
- `E3` contiene ancora `West`, ma la cella `F3` è vuota.
- `E4` contiene `Q1` e `F4` contiene `40`.
- `E5` contiene `Q2` e `F5` contiene `20`.
- `E6` contiene `West Total` e `F6` contiene `60`.
- Il gruppo East occupa le righe 7–10 e termina, alla riga 10, con `East Total` e `70`.
- Il gruppo North occupa le righe 11–14 e termina, alla riga 14, con `North Total` e `80`.
- `E15` contiene `Grand Total` e `F15` contiene `210`.
Le righe separate dei subtotali si trovano in fondo a ogni gruppo. L'area della tabella pivot aumenta di tre righe perché ciascuno dei tre gruppi regionali acquisisce una riga separata per il subtotale.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **Articoli correlati**
- [Ordinamento automatico del campo pivot](/cells/it/net/auto-sort-pivot-field/)
- [Ordinamento manuale del campo pivot](/cells/it/net/manual-sort-pivot-field/)
- [Espansione e compressione degli elementi del campo pivot](/cells/it/net/expand-and-collapse-pivot-field-items/)
- [Raggruppamento dei campi pivot nella tabella pivot](/cells/it/net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi del campo pivot](/cells/it/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}