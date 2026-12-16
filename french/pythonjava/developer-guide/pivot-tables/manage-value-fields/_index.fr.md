---
title: Gérer les champs de valeur d’un tableau croisé dynamique dans Aspose.Cells for Python via Java
description: Découvrez comment ajouter des champs de base à la région des données d’un tableau croisé dynamique, modifier la fonction de synthèse à l’aide de PivotField.Function et placer un champ de valeur sur l’axe des lignes ou des colonnes avec Aspose.Cells for Python via Java.
linktitle: Champs de valeur
keywords: Aspose.Cells, Python via Java, tableau croisé dynamique, champ de valeur, PivotField, PivotField.Function, champ de données, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /fr/python-java/manage-value-fields/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Ajout d’un champ à la région des données
L’ajout d’un champ de base à la région des données (valeurs) constitue la première étape pour définir la manière dont le tableau croisé dynamique agrège les données source. Aspose.Cells expose `PivotTable.addFieldToArea(PivotFieldType, str)`, une surcharge qui accepte la constante `PivotFieldType.DATA` et le nom de la colonne source. Une fois le champ ajouté à la région des données, l’API l’expose via la collection `PivotTable.getDataFields()`, dans l’ordre d’ajout des champs. Par défaut, les données d’une colonne source numérique sont agrégées à l’aide de `ConsolidationFunction.SUM`, tandis que celles d’une colonne non numérique sont comptées par défaut à l’aide de `COUNT`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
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
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.calculateData()
workbook.save("output_drag.xlsx")
jpype.shutdownJVM()
```

## Modification de la fonction de synthèse
Une fois le champ ajouté à la région des données, Aspose.Cells l’expose dans la collection `PivotTable.getDataFields()` sous la forme d’un objet `PivotField`. Chaque `PivotField` possède une propriété `Function` de type `ConsolidationFunction` — lue avec `getFunction()` et définie avec `setFunction(...)` — qui contrôle l’agrégat appliqué aux valeurs sous-jacentes du champ. `ConsolidationFunction` est une énumération dont les membres sont `SUM`, `COUNT`, `AVERAGE`, `MAX`, `MIN`, `PRODUCT`, `STD_DEV`, `STD_DEVP`, `VAR` et `VARP`. Les six premiers couvrent la grande majorité des cas d’utilisation concrets, tandis que les quatre derniers constituent des agrégats statistiques utiles pour l’analyse de la variance.

{{% alert color="primary" %}}
La modification de `Function` affecte uniquement l’agrégat ; la colonne source et la structure des lignes et des colonnes du tableau croisé dynamique ne sont pas modifiées. Pour changer l’agrégat d’un champ de données existant, appelez `pivot_table.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`, puis appelez `pivot_table.calculateData()` pour recalculer le tableau croisé dynamique.
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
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
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.calculateData()
workbook.save("output_function.xlsx")
jpype.shutdownJVM()
```

## Placement des champs de valeur sur l’axe des lignes ou des colonnes
Lorsqu’un tableau croisé dynamique contient au moins deux champs de données, Aspose.Cells expose un champ virtuel supplémentaire appelé `PivotTable.getValuesField()`. Ce champ virtuel représente l’agrégat de tous les champs de données présents dans la région des données. Vous pouvez le glisser dans la région des lignes ou des colonnes en tant que champ de base du tableau croisé dynamique, ce qui permet d’organiser plusieurs mesures côte à côte.

{{% alert color="primary" %}}
`PivotTable.getValuesField()` ne fonctionne pas si le tableau croisé dynamique ne contient aucun champ de valeur ou n’en contient qu’un seul.
{{% /alert %}}

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, ConsolidationFunction
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.setName("Data")
headers = ["Category", "Item", "Year", "Amount"]
for j, h in enumerate(headers):
    worksheet.getCells().get(0, j).putValue(h)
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
        worksheet.getCells().get(i + 1, j).putValue(val)
pivot_table = worksheet.getPivotTables().add("A1:D9", 2, 5)
pivot_table.addFieldToArea(PivotFieldType.ROW, "Category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "Item")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "Year")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.addFieldToArea(PivotFieldType.DATA, "Amount")
pivot_table.getDataFields().get(1).setFunction(ConsolidationFunction.COUNT)
pivot_table.addFieldToArea(PivotFieldType.COLUMN, pivot_table.getValuesField())
pivot_table.calculateData()
workbook.save("output_plot.xlsx")
jpype.shutdownJVM()
```

{{< app/cells/assistant language="python" >}}