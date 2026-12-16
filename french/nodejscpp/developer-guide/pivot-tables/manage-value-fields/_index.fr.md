---
title: Gérer les champs de valeur d’un tableau croisé dynamique dans Aspose.Cells for Node.js via C++
description: Découvrez comment ajouter des champs de base à la région des données d’un tableau croisé dynamique, modifier la fonction de synthèse avec PivotField.Function et placer le champ de valeur sur l’axe des lignes ou des colonnes dans Aspose.Cells for Node.js via C++.
linktitle: Champs de valeur
keywords: Aspose.Cells, Node.js via C++, tableau croisé dynamique, champ de valeur, PivotField, PivotField.Function, champ de données, PivotTable.ValuesField, Sum, Average
type: docs
weight: 230
url: /fr/nodejs-cpp/manage-value-fields/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## Ajout d’un champ à la région des données
L’ajout d’un champ de base à la région des données (valeurs) est la première étape pour définir la manière dont un tableau croisé dynamique agrège les données source. Aspose.Cells expose `PivotTable.addFieldToArea(PivotFieldType, string)`, une surcharge qui accepte la constante `PivotFieldType.Data` et le nom de la colonne source. Une fois le champ ajouté à la région des données, l’API l’expose via la collection `PivotTable.getDataFields()`, dans l’ordre d’ajout des champs. Par défaut, une colonne source numérique est agrégée à l’aide de `ConsolidationFunction.Sum`, tandis qu’une colonne non numérique utilise `Count`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.calculateData();
workbook.save("output_drag.xlsx");
```

## Modification de la fonction de synthèse
Une fois qu’un champ se trouve dans la région des données, il est accessible via les objets `PivotField` de la collection `PivotTable.getDataFields()`. Chaque `PivotField` possède un paramètre `Function` de type `ConsolidationFunction` — accessible en lecture avec `getFunction()` et en écriture avec `setFunction(...)` — qui contrôle l’agrégat appliqué aux valeurs sous-jacentes de ce champ. `ConsolidationFunction` est une énumération dont les membres sont `Sum`, `Count`, `Average`, `Max`, `Min`, `Product`, `StdDev`, `StdDevp`, `Var` et `Varp` — les six premiers couvrent la grande majorité des cas d’utilisation concrets, tandis que les quatre derniers sont des agrégats statistiques utiles pour l’analyse de la variance.

{{% alert color="primary" %}}
La modification de `Function` affecte uniquement l’agrégat ; la colonne source et la structure des lignes et des colonnes du tableau croisé dynamique restent inchangées. Pour changer l’agrégat d’un champ de données existant, appelez `pivotTable.getDataFields().get(i).setFunction(ConsolidationFunction.<X>)`, puis `pivotTable.calculateData()` pour recalculer le tableau croisé dynamique.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.Count);
pivotTable.calculateData();
workbook.save("output_function.xlsx");
```

## Affectation des champs de valeur aux axes des lignes ou des colonnes
Lorsqu’un tableau croisé dynamique contient au moins deux champs de données, Aspose.Cells expose un champ virtuel supplémentaire nommé `PivotTable.getValuesField()`. Ce champ virtuel représente l’agrégat de chacun des champs de données présents dans la région des données. Vous pouvez le faire glisser dans la région des lignes ou des colonnes en tant que champ de base du tableau croisé dynamique, ce qui permet de disposer plusieurs mesures côte à côte.

{{% alert color="primary" %}}
`PivotTable.getValuesField()` ne fonctionne pas si le tableau croisé dynamique ne contient aucun champ de valeur ou s’il n’en contient qu’un seul.
{{% /alert %}}

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.setName("Data");
const headers = ["Category", "Item", "Year", "Amount"];
for (let j = 0; j < headers.length; j++) {
    worksheet.getCells().get(0, j).putValue(headers[j]);
}
const data = [
    ["Fruit",     "Apple",  2020, 100],
    ["Fruit",     "Apple",  2021, 150],
    ["Fruit",     "Banana", 2020,  80],
    ["Fruit",     "Banana", 2021,  90],
    ["Vegetable", "Carrot", 2020,  50],
    ["Vegetable", "Carrot", 2021,  60],
    ["Vegetable", "Daikon", 2020,  40],
    ["Vegetable", "Daikon", 2021,  45]
];
for (let i = 0; i < data.length; i++) {
    for (let j = 0; j < data[i].length; j++) {
        worksheet.getCells().get(i + 1, j).putValue(data[i][j]);
    }
}
const pivotTable = worksheet.getPivotTables().add("A1:D9", 2, 5);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "Item");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "Year");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "Amount");
pivotTable.getDataFields().get(1).setFunction(AsposeCells.ConsolidationFunction.Count);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, pivotTable.getValuesField());
pivotTable.calculateData();
workbook.save("output_plot.xlsx");
```

{{< app/cells/assistant language="nodejs-cpp" >}}