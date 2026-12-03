---
title: Espandere e comprimere gli elementi dei campi pivot
linktitle: Espandere e comprimere
description: Scoprire come espandere o comprimere gli elementi dei campi pivot in una tabella pivot di Excel, gestire i dettagli di un intero campo pivot e controllare i pulsanti di espansione/compressione con Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, tabella pivot, espandi, comprimi, PivotItem, PivotField, show_drill, is_detail_hidden, Python, tabella pivot di Excel
type: docs
weight: 100
url: /it/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduzione**
Un PivotTable con più campi nell'area righe visualizza uno schema. In uno schema che contiene un campo `category` esterno e un campo `product` interno, ogni elemento di categoria contiene al suo interno gli elementi di prodotto corrispondenti.
Aspose.Cells fornisce tre controlli distinti per gestire questo schema:
- `PivotItem.is_detail_hidden` controlla lo stato di espansione o compressione di un singolo elemento pivot.
- `PivotField.show_all_details()` e `PivotField.hide_all_details()` controllano i dettagli di ogni elemento di un campo.
- `PivotTable.show_drill` controlla se i pulsanti di espansione e compressione `+` e `-` vengono visualizzati nell'area delle etichette di riga.
Lo stato degli elementi e la visibilità dei pulsanti sono questioni separate. L'impostazione di `show_drill` su `false` nasconde i pulsanti di drill, ma non espande né comprime alcun elemento pivot.

{{% alert color="primary" %}}
`PivotField.show_all_details()` e `PivotField.hide_all_details()` sono metodi senza parametri e devono essere chiamati sull'istanza di `PivotField` desiderata.
{{% /alert %}}

## **Possibili scenari di utilizzo**
- Un PivotTable che contiene due o più campi nell'area righe, ad esempio `category` e `product`, visualizza ciascun elemento di categoria esterno con i relativi elementi di prodotto interni al di sotto.
- Gli schemi di grandi dimensioni possono diventare difficili da esaminare. La compressione degli elementi selezionati produce un report che mette in primo piano i riepiloghi, consentendo al contempo di espandere gli elementi rilevanti quando necessario.
- Aspose.Cells supporta il controllo a livello di elemento tramite `PivotItem.is_detail_hidden`, il controllo a livello di campo tramite `PivotField.show_all_details()` e `PivotField.hide_all_details()`, nonché la visibilità dei pulsanti di drill tramite `PivotTable.show_drill`.

## **Espandere o comprimere un singolo elemento pivot**
`PivotItem.is_detail_hidden` è una proprietà booleana impostabile. Impostarla su `true` per comprimere un elemento e nascondere le righe fornite dal campo riga interno. Impostarla su `false` per espandere l'elemento e visualizzare nuovamente queste righe.
Lo schema di esempio usa `category` come campo riga esterno e `product` come campo riga interno. Recuperare l'elemento `fruit` tramite l'indicizzatore di stringhe di `PivotItemCollection`, ad esempio `field.pivot_items["fruit"]`.
Utilizzare la seguente sequenza per controllare un singolo elemento:
1. Creare il PivotTable di esempio con `sheet.pivot_tables.add("=A1:C6", 1, 4)` e utilizzare direttamente il `PivotTable` restituito.
2. Aggiungere prima `category` all'area righe e quindi `product` all'area righe. Aggiungere `amount` all'area dati.
3. Ottenere il `PivotField` `category` dalla raccolta dei campi riga del PivotTable.
4. Impostare `field.pivot_items["fruit"].is_detail_hidden` su `true` per comprimere solo l'elemento `fruit`.
5. Chiamare `pivot_table.calculate_data()` per aggiornare il layout renderizzato del PivotTable.
6. Rileggere `field.pivot_items["fruit"].is_detail_hidden` e verificare che il suo valore sia `true`.
7. Salvare la cartella di lavoro come `outputExpandCollapsePivotItem.xlsx`.
Per espandere in seguito lo stesso elemento, impostare la relativa proprietà `is_detail_hidden` su `false` e chiamare nuovamente `pivot_table.calculate_data()`.
Il layout previsto prima di comprimere `fruit` è:
- `fruit` ha un subtotale di `105` e mostra `apple` con `50`, `banana` con `30` e `cherry` con `25`.
- `vegetable` ha un subtotale di `60` e mostra `carrot` con `20` e `potato` con `40`.
- `Grand Total` è `165`.
Dopo aver compresso solo `fruit`:
- Le righe figlie di `fruit` sono nascoste e la riga `fruit` mostra `105`.
- `vegetable` rimane espanso e mostra `60`, con `carrot` che mostra `20` e `potato` che mostra `40`.
- `Grand Total` rimane `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Espandere o comprimere un intero campo pivot**
`PivotField.hide_all_details()` comprime tutti gli elementi del campo selezionato, mentre `PivotField.show_all_details()` espande tutti gli elementi precedentemente compressi in quel campo. Entrambi i metodi non accettano argomenti.
Applicare l'operazione al campo esterno `category`, in modo che vengano interessati i dettagli interni `product` al di sotto di ciascuna categoria. Chiamare `pivot_table.calculate_data()` dopo ogni operazione per aggiornare il layout renderizzato.
Utilizzare la seguente sequenza per controllare un intero campo:
1. Creare lo stesso PivotTable di esempio, con `category` e `product` nell'area righe in quest'ordine e `amount` nell'area dati.
2. Ottenere il `PivotField` `category` dalla raccolta dei campi riga.
3. Chiamare `category_field.hide_all_details()` senza argomenti.
4. Chiamare `pivot_table.calculate_data()`.
5. Confermare che rimangano solo `fruit` con `105`, `vegetable` con `60` e `Grand Total` con `165`.
6. Chiamare `category_field.show_all_details()` senza argomenti.
7. Chiamare nuovamente `pivot_table.calculate_data()`.
8. Confermare che lo schema completo sia stato ripristinato.
9. Salvare la cartella di lavoro come `outputExpandCollapsePivotField.xlsx`.
Lo schema ripristinato contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` e `Grand Total` con `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Mostrare o nascondere i pulsanti di espansione/compressione**
`PivotTable.show_drill` è una semplice proprietà booleana con un valore predefinito di `true`. Corrisponde all'opzione di Excel **Mostra pulsanti di espansione/compressione** nelle Opzioni della tabella pivot.
Impostare `show_drill` su `false` per nascondere i pulsanti di drill `+` e `-` accanto alle etichette di riga. La proprietà viene memorizzata nella definizione del PivotTable come attributo `showDrill` e viene conservata dopo il salvataggio e il ricaricamento della cartella di lavoro.
`show_drill` controlla soltanto la visibilità dei pulsanti. Non modifica quali elementi pivot sono espansi o compressi. Non confonderlo con `enable_drilldown`, che controlla il drill-through con doppio clic verso le righe di origine anziché la visualizzazione dei controlli di espansione dello schema.
Utilizzare la seguente sequenza per nascondere i pulsanti e verificare che l'impostazione venga mantenuta:
1. Creare lo stesso PivotTable di esempio, con `category` e `product` nell'area righe in quest'ordine e `amount` nell'area dati.
2. Confermare che il valore `show_drill` del nuovo PivotTable sia `true`.
3. Impostare `pivot_table.show_drill` su `false` senza modificare `enable_drilldown`.
4. Chiamare `pivot_table.calculate_data()` per aggiornare il layout del PivotTable.
5. Salvare la cartella di lavoro come `outputShowDrillButtons.xlsx`.
6. Riaprire la cartella di lavoro salvata, esaminare il primo PivotTable nel primo foglio di lavoro e verificare che `show_drill` rimanga `false`.
I pulsanti `+` e `-` non vengono più visualizzati accanto alle etichette di riga. Gli elementi pivot conservano il proprio stato di espansione. Poiché l'esempio non comprime esplicitamente alcun elemento, il suo schema inizialmente espanso rimane espanso.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Articoli correlati**
- [Raggruppa i campi pivot nella tabella pivot](/cells/it/python-net/group-pivot-fields-in-the-pivot-table/)
- [Raggruppamento discreto degli elementi dei campi pivot](/cells/it/python-net/discrete-group-pivot-fields/)
- [Mostra o filtra i primi 10 nella tabella pivot](/cells/it/python-net/top-10-show-or-filter-in-pivot-table/)
- [Aggiorna la tabella pivot](/cells/it/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}