---
title: Hantera värdefält i pivottabeller i Aspose.Cells for Python via .NET
description: Lär dig hur du lägger till basfält i dataområdet i en pivottabell, ändrar sammanfattningsfunktionen med PivotField.function och placerar värdefältet på rad- eller kolumnaxeln med Aspose.Cells for Python via .NET.
linktitle: Värdefält
keywords: Aspose.Cells, Python via .NET, pivottabell, värdefält, PivotField, PivotField.function, datafält, PivotTable.values_field, Sum, Average
type: docs
weight: 230
url: /sv/python-net/manage-value-fields/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Lägga till ett fält i dataområdet

Det första steget för att bestämma hur en pivottabell aggregerar källdatan är att lägga till ett basfält i dataområdet (värdeområdet). Aspose.Cells exponerar den överlagrade metoden `PivotTable.add_field_to_area(PivotFieldType, str)`, som tar emot konstanten `PivotFieldType.DATA` och namnet på källkolumnen. När ett fält har lagts till i dataområdet är det tillgängligt via samlingen `PivotTable.data_fields`, i den ordning i vilken fälten lades till. En numerisk källkolumn sammanfattas som standard med `ConsolidationFunction.SUM`, medan `COUNT` används som standard för en icke-numerisk kolumn.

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

## Ändra sammanfattningsfunktionen

När ett fält finns i dataområdet exponerar Aspose.Cells det via `PivotField`-objektet i `PivotTable.data_fields`. Varje `PivotField` har en skrivbar `function`-egenskap av typen `ConsolidationFunction`, som styr den aggregering som tillämpas på fältets underliggande värden. `ConsolidationFunction` är en enum med medlemmarna `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` och `VARP` – de sex första medlemmarna täcker de allra flesta praktiska användningsfall, medan de fyra sista är statistiska aggregeringar som kan användas för variansanalys.

{{% alert color="primary" %}}
Att ändra `function` påverkar endast aggregeringen; källkolumnen och pivottabellens rad- och kolumnstruktur ändras inte. Ange `pivot_table.data_fields[i].function = ConsolidationFunction.<X>` för att byta sammanfattningsfunktion för ett befintligt datafält och anropa sedan `pivot_table.calculate_data()` för att rendera om pivottabellen.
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

## Placera värdefält på rad- eller kolumnaxeln

När en pivottabell innehåller två eller flera datafält exponerar Aspose.Cells ett ytterligare virtuellt fält, `PivotTable.values_field`. Det virtuella fältet representerar aggregeringen av alla datafält som finns i dataområdet. Du kan dra det till rad- eller kolumnområdet som ett basfält i pivottabellen, vilket är användbart för att ordna flera mått sida vid sida.

{{% alert color="primary" %}}
`PivotTable.values_field` fungerar inte om det saknas värdefält eller om det endast finns ett värdefält.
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