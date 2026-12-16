---
title: Gestire i campi valore di una tabella pivot in Aspose.Cells for Python via .NET
description: Scopri come aggiungere campi di base all'area dati di una tabella pivot, modificare la funzione di riepilogo con PivotField.function e posizionare il campo valore sull'asse delle righe o delle colonne in Aspose.Cells for Python via .NET.
linktitle: Campi valore
keywords: Aspose.Cells, Python via .NET, tabella pivot, campo valore, PivotField, PivotField.function, campo dati, PivotTable.values_field, Sum, Average
type: docs
weight: 230
url: /it/python-net/manage-value-fields/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Aggiunta di un campo all'area dati
L'aggiunta di un campo di base all'area dati (valore) è il primo passo per determinare come una tabella pivot aggrega i dati di origine. Aspose.Cells espone `PivotTable.add_field_to_area(PivotFieldType, str)`, una sobrecarga che accetta la costante `PivotFieldType.DATA` e il nome della colonna di origine. Una volta aggiunto un campo all'area dati, l'API lo espone tramite la raccolta `PivotTable.data_fields`, nell'ordine in cui i campi sono stati aggiunti. Per impostazione predefinita, una colonna numerica di origine viene aggregata mediante `ConsolidationFunction.SUM`, mentre una colonna non numerica utilizza `COUNT`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "Data"
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.cells.get(0, j).put_value(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.cells.get(i + 1, j).put_value(val)
pivot_table = worksheet.pivot_tables.add("A1:D9", 2, 5)
pivot_table.add_field_to_area(PivotFieldType.ROW, "Category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "Item")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "Year")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.calculate_data()
workbook.save("output_drag.xlsx")
```

## Modifica della funzione di riepilogo
Dopo l'aggiunta di un campo all'area dati, Aspose.Cells lo espone tramite l'oggetto `PivotField` nella raccolta `PivotTable.data_fields`. Ogni `PivotField` dispone di una proprietà `function` scrivibile di tipo `ConsolidationFunction`, che controlla la funzione di aggregazione applicata ai valori sottostanti del campo. `ConsolidationFunction` è un'enumerazione con membri `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` e `VARP` — i primi sei coprono la stragrande maggioranza dei casi d'uso reali, mentre gli ultimi quattro sono aggregati statistici utili per l'analisi della varianza.

{{% alert color="primary" %}}
La modifica di `function` influisce solo sulla funzione di aggregazione; la colonna di origine e la struttura di righe/colonne della tabella pivot non vengono modificate. Per cambiare la funzione di aggregazione di un campo dati esistente, impostare `pivot_table.data_fields[i].function = ConsolidationFunction.<X>` e quindi richiamare `pivot_table.calculate_data()` per rigenerare la tabella pivot.
{{% /alert %}}

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
from aspose.cells import ConsolidationFunction
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "Data"
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.cells.get(0, j).put_value(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.cells.get(i + 1, j).put_value(val)
pivot_table = worksheet.pivot_tables.add("A1:D9", 2, 5)
pivot_table.add_field_to_area(PivotFieldType.ROW, "Category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "Item")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "Year")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.data_fields[1].function = ConsolidationFunction.COUNT
pivot_table.calculate_data()
workbook.save("output_function.xlsx")
```

## Posizionamento dei campi valore sull'asse delle righe o delle colonne
Quando una tabella pivot contiene due o più campi dati, Aspose.Cells espone un ulteriore campo virtuale denominato `PivotTable.values_field`. Questo campo virtuale rappresenta l'aggregazione di tutti i campi dati presenti nell'area dati. È possibile trascinarlo nell'area delle righe o delle colonne come campo pivot di base, per disporre affiancate più misure.

{{% alert color="primary" %}}
`PivotTable.values_field` non funziona se non vi è alcun campo valore o se vi è un solo campo valore.
{{% /alert %}}

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
from aspose.cells import ConsolidationFunction
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.name = "Data"
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.cells.get(0, j).put_value(h)
data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45],
]
for i, row in enumerate(data):
    for j, val in enumerate(row):
        worksheet.cells.get(i + 1, j).put_value(val)
pivot_table = worksheet.pivot_tables.add("A1:D9", 2, 5)
pivot_table.add_field_to_area(PivotFieldType.ROW, "Category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "Item")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "Year")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.add_field_to_area(PivotFieldType.DATA, "Amount")
pivot_table.data_fields[1].function = ConsolidationFunction.COUNT
pivot_table.add_field_to_area(PivotFieldType.COLUMN, pivot_table.values_field)
pivot_table.calculate_data()
workbook.save("output_plot.xlsx")
```

{{< app/cells/assistant language="python-net" >}}