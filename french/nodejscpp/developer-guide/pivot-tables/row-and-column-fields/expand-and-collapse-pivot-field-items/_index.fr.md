---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Découvrez comment développer ou réduire des éléments de champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, gérer les détails de tous les éléments d’un champ de tableau croisé dynamique et contrôler les boutons de développement et de réduction avec Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone des lignes affiche une structure hiérarchique. Dans une structure hiérarchique qui contient un champ de lignes externe `category` et un champ de lignes interne `product`, chaque élément de `category` contient les éléments de `product` correspondants en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.isDetailHidden` et `PivotItem.setIsDetailHidden(value)` déterminent si un élément de tableau croisé dynamique est développé ou réduit.
- `PivotField.showAllDetails()` et `PivotField.hideAllDetails()` contrôlent les détails de tous les éléments d’un champ.
- `PivotTable.getShowDrill()` et `PivotTable.setShowDrill(value)` contrôlent l’affichage des boutons de développement et de réduction (`+` et `-`) dans la zone des étiquettes de ligne.
L’état des éléments et la visibilité des boutons sont deux aspects distincts. L’appel à `pivotTable.setShowDrill(false)` masque les boutons de développement et de réduction, mais ne développe ni ne réduit aucun élément de tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` et `PivotField.hideAllDetails()` sont des méthodes sans paramètres et doivent être appelées sur l’instance `PivotField` ciblée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui contient au moins deux champs dans la zone des lignes, tels que `category` et `product`, affiche chaque élément du champ externe `category` avec les éléments du champ interne `product` en dessous.
- Les grandes structures hiérarchiques peuvent devenir difficiles à parcourir. Réduire les éléments sélectionnés produit un rapport axé sur les synthèses, tout en permettant aux utilisateurs de développer les éléments concernés selon leurs besoins.
- Aspose.Cells prend en charge le contrôle au niveau de l’élément grâce à `PivotItem.isDetailHidden` et `PivotItem.setIsDetailHidden(value)`, le contrôle à l’échelle du champ grâce à `PivotField.showAllDetails()` et `PivotField.hideAllDetails()`, ainsi que le contrôle de la visibilité des boutons de développement et de réduction grâce à `PivotTable.getShowDrill()` et `PivotTable.setShowDrill(value)`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.isDetailHidden` et `PivotItem.setIsDetailHidden(value)` permettent de lire et de définir l’état de développement ou de réduction d’un élément de tableau croisé dynamique. Définissez la valeur sur `true` pour réduire un élément et masquer les lignes issues du champ de lignes interne. Définissez-la sur `false` pour développer l’élément et afficher de nouveau ces lignes.
La structure hiérarchique de l’exemple utilise `category` comme champ de lignes externe et `product` comme champ de lignes interne. Récupérez l’élément `fruit` à l’aide de l’accesseur de type chaîne de `PivotItemCollection`, par exemple `field.getPivotItems().get("fruit")`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique de l’exemple avec `sheet.getPivotTables().add("=A1:C6", 1, 4)` et utilisez directement l’instance renvoyée.
2. Ajoutez `category` à la zone des lignes en premier, puis `product` également dans cette zone. Ajoutez `amount` à la zone de données.
3. Obtenez le champ `PivotField` associé à `category` à partir de `pivotTable.getRowFields()`.
4. Appelez `field.getPivotItems().get("fruit").setIsDetailHidden(true)` pour réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.calculateData()` pour actualiser la disposition affichée du tableau croisé dynamique.
6. Relisez `field.getPivotItems().get("fruit").isDetailHidden` et vérifiez que sa valeur est `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, appelez `field.getPivotItems().get("fruit").setIsDetailHidden(false)`, puis appelez à nouveau `pivotTable.calculateData()`.
La disposition attendue avant de réduire `fruit` est la suivante :
- Le sous-total de `fruit` est `105` et ses éléments sont `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- Le sous-total de `vegetable` est `60` et ses éléments sont `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` est `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes enfants de `fruit` sont masquées et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, avec `carrot` qui affiche `20` et `potato` qui affiche `40`.
- `Grand Total` reste égal à `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.hideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.showAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Les deux méthodes ne prennent aucun paramètre.
Appliquez l’opération au champ de lignes externe `category` afin d’agir sur les détails du champ de lignes interne `product` situés sous chaque catégorie. Appelez `pivotTable.calculateData()` après chaque opération pour actualiser la disposition affichée.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre, ainsi que `amount` dans la zone de données.
2. Obtenez le champ `PivotField` associé à `category` à partir de `pivotTable.getRowFields()`.
3. Appelez `categoryField.hideAllDetails()` sans paramètre.
4. Appelez `pivotTable.calculateData()`.
5. Confirmez que seuls `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` demeurent visibles.
6. Appelez `categoryField.showAllDetails()` sans paramètre.
7. Appelez à nouveau `pivotTable.calculateData()`.
8. Confirmez que la structure hiérarchique complète est restaurée.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique restaurée comprend `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.getShowDrill()` retourne une valeur booléenne, `true` par défaut, et `PivotTable.setShowDrill(value)` la modifie. Ce paramètre correspond à l’option Excel **Afficher les boutons de développement/réduction** dans les options du tableau croisé dynamique.
Appelez `pivotTable.setShowDrill(false)` pour masquer les boutons de développement et de réduction (`+` et `-`) à côté des étiquettes de ligne. La propriété est enregistrée dans la définition du tableau croisé dynamique sous l’attribut `showDrill` et conserve sa valeur après l’enregistrement et le rechargement du classeur.
Le paramètre de visibilité des boutons de développement et de réduction contrôle uniquement leur affichage. Il ne modifie pas l’état de développement ou de réduction des éléments de tableau croisé dynamique. Ne le confondez pas avec `PivotTable.getEnableDrilldown()` et `PivotTable.setEnableDrilldown(value)`, qui contrôlent l’accès par double-clic aux lignes de la source, et non l’affichage des boutons de développement de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre, ainsi que `amount` dans la zone de données.
2. Confirmez que la valeur de `pivotTable.getShowDrill()` pour le nouveau tableau croisé dynamique est `true`.
3. Appelez `pivotTable.setShowDrill(false)` sans modifier la valeur retournée par `pivotTable.getEnableDrilldown()`.
4. Appelez `pivotTable.calculateData()` pour actualiser la disposition du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Réouvrez le classeur enregistré, inspectez le premier tableau croisé dynamique de la première feuille de calcul et vérifiez que `pivotTable.getShowDrill()` reste `false`.
Les boutons `+` et `-` n’apparaissent plus à côté des étiquettes de ligne. Les éléments de tableau croisé dynamique conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, la structure hiérarchique conserve son état initial, développé par défaut.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Actualiser le tableau croisé dynamique](/cells/fr/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}