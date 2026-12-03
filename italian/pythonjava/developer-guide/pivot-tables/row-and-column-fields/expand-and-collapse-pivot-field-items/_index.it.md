---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scopri come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli per un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, tabella pivot, espansione, compressione, PivotItem, PivotField, showDrill, isDetailHidden, Python, tabella pivot di Excel
type: docs
weight: 100
url: /it/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Un PivotTable con più campi nell'area delle righe visualizza una struttura gerarchica. In una struttura gerarchica che contiene un campo `category` esterno e un campo `product` interno, ogni elemento `category` contiene al di sotto gli elementi `product` corrispondenti.
Aspose.Cells fornisce tre controlli distinti per gestire questa struttura:
- `PivotItem.isDetailHidden()` e `PivotItem.setDetailHidden()` controllano lo stato di espansione o compressione di un singolo elemento pivot.
- `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` controllano i dettagli di ogni elemento di un campo.
- `PivotTable.getShowDrill()` e `PivotTable.setShowDrill()` controllano se i pulsanti `+` e `-` di espansione e compressione vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono due aspetti distinti. L'impostazione del valore dei pulsanti di espansione/compressione su `False` nasconde i pulsanti, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` e `PivotField.hideAllDetails()` sono metodi senza parametri e devono essere richiamati sull'istanza `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un PivotTable che contiene due o più campi nell'area delle righe, come `category` e `product`, visualizza ogni elemento `category` esterno con i suoi elementi `product` interni al di sotto.
- Le strutture gerarchiche di grandi dimensioni possono essere difficili da analizzare. La compressione degli elementi selezionati produce una relazione riepilogativa, consentendo agli utenti di espandere gli elementi pertinenti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.isDetailHidden()` e `PivotItem.setDetailHidden()`, il controllo a livello di campo tramite `PivotField.showAllDetails()` e `PivotField.hideAllDetails()` e la visibilità dei pulsanti di espansione/compressione tramite `PivotTable.getShowDrill()` e `PivotTable.setShowDrill()`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.isDetailHidden()` indica se un singolo elemento pivot è espanso o compresso e `PivotItem.setDetailHidden()` ne aggiorna lo stato. Passare `True` per comprimere un elemento e nascondere le righe fornite dal campo riga interno. Passare `False` per espandere l'elemento e visualizzare nuovamente queste righe.
La struttura gerarchica dell'esempio usa `category` come campo riga esterno e `product` come campo riga interno. Recuperare l'elemento `fruit` tramite `PivotItemCollection`, ad esempio `field.getPivotItems().get("fruit")`.
Utilizzare la seguente sequenza per controllare un singolo elemento:
1. Creare il PivotTable di esempio con `sheet.getPivotTables().add("=A1:C6", 1, 4)` e utilizzare direttamente il `PivotTable` restituito.
2. Aggiungere prima `category` all'area delle righe e quindi `product` all'area delle righe. Aggiungere `amount` all'area dei dati.
3. Ottenere il `PivotField` `category` dalla raccolta dei campi di riga del PivotTable.
4. Chiamare `field.getPivotItems().get("fruit").setDetailHidden(True)` per comprimere solo l'elemento `fruit`.
5. Chiamare `pivotTable.calculateData()` per aggiornare la disposizione renderizzata del PivotTable.
6. Chiamare di nuovo `field.getPivotItems().get("fruit").isDetailHidden()` e verificare che il valore sia `True`.
7. Salvare la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere successivamente lo stesso elemento, chiamare `field.getPivotItems().get("fruit").setDetailHidden(False)` e chiamare di nuovo `pivotTable.calculateData()`.
La disposizione prevista prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e visualizza `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e visualizza `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso solo `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.hideAllDetails()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.showAllDetails()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi sono privi di argomenti.
Applicare l'operazione al campo esterno `category`, in modo che i dettagli del campo interno `product` al di sotto di ogni categoria siano interessati. Chiamare `pivotTable.calculateData()` dopo ogni operazione per aggiornare la disposizione renderizzata.
Utilizzare la seguente sequenza per controllare un intero campo:
1. Creare lo stesso PivotTable di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Ottenere il `PivotField` `category` dalla raccolta dei campi di riga.
3. Chiamare `categoryField.hideAllDetails()` senza argomenti.
4. Chiamare `pivotTable.calculateData()`.
5. Confermare che rimangano soltanto `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `categoryField.showAllDetails()` senza argomenti.
7. Chiamare di nuovo `pivotTable.calculateData()`.
8. Confermare che la struttura gerarchica completa sia ripristinata.
9. Salvare la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
La struttura gerarchica ripristinata contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable` espone l'impostazione dei pulsanti di espansione/compressione come semplice valore booleano tramite `getShowDrill()` e `setShowDrill()`, con un valore predefinito di `True`. Corrisponde all'opzione **Mostra pulsanti di espansione/compressione** di Excel nelle opzioni della tabella pivot.
Chiamare `pivotTable.setShowDrill(False)` per nascondere i pulsanti `+` e `-` di espansione/compressione accanto alle etichette di riga. L'impostazione viene memorizzata nella definizione del PivotTable come attributo `showDrill` e viene conservata durante il salvataggio e il ricaricamento della cartella di lavoro.
L'impostazione dei pulsanti di espansione/compressione controlla soltanto la loro visibilità. Non modifica quali elementi pivot sono espansi o compressi. Non va confusa con `PivotTable.getEnableDrilldown()` e `PivotTable.setEnableDrilldown()`, che controllano l'accesso alle righe di origine mediante doppio clic anziché la visualizzazione dei controlli di espansione della struttura gerarchica.
Utilizzare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga conservata:
1. Creare lo stesso PivotTable di esempio, con `category` e `product` nell'area delle righe in quest'ordine e `amount` nell'area dei dati.
2. Confermare che `pivotTable.getShowDrill()` restituisca `True` per il nuovo PivotTable.
3. Chiamare `pivotTable.setShowDrill(False)` senza modificare l'impostazione di accesso alle righe di origine esposta da `getEnableDrilldown()` e `setEnableDrilldown()`.
4. Chiamare `pivotTable.calculateData()` per aggiornare la disposizione del PivotTable.
5. Salvare la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riaprire la cartella di lavoro salvata, esaminare il primo PivotTable nel primo foglio di lavoro e verificare che `pivotTable.getShowDrill()` restituisca ancora `False`.
I pulsanti `+` e `-` non vengono più visualizzati accanto alle etichette di riga. Gli elementi pivot mantengono il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, la struttura gerarchica espansa per impostazione predefinita rimane espansa.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/python-java/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/python-java/discrete-group-pivot-fields/)
- [I 10 principali: mostra o filtra nella tabella pivot](/cells/it/python-java/top-10-show-or-filter-in-pivot-table/)
- [Aggiorna la tabella pivot](/cells/it/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}