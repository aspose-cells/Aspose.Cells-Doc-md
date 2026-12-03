---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Apprendre à développer ou réduire des éléments de champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, à gérer les détails d’un champ de tableau croisé dynamique dans son ensemble et à contrôler les boutons de développement/réduction avec Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone des lignes affiche une structure hiérarchique. Dans une structure de ce type, qui contient un champ `category` de niveau extérieur et un champ `product` de niveau intérieur, chaque élément de `category` contient les éléments de `product` correspondants en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.setDetailHidden(Boolean)` contrôle l’état de développement ou de réduction d’un élément de champ de tableau croisé dynamique.
- `PivotField.showAllDetails()` et `PivotField.hideAllDetails()` contrôlent l’état de développement ou de réduction de tous les éléments d’un champ.
- `PivotTable.setShowDrill(Boolean)` contrôle l’affichage des boutons de développement et de réduction `+` et `-` dans la zone des étiquettes de ligne.
L’état des éléments et la visibilité des boutons sont deux aspects distincts. L’appel à `pivotTable.setShowDrill(false)` masque les boutons de développement et de réduction, mais ne modifie l’état de développement ou de réduction d’aucun élément de champ.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` et `PivotField.hideAllDetails()` sont des méthodes sans paramètres qui doivent être appelées sur l’instance de `PivotField` visée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone des lignes, tels que `category` et `product`, affiche chaque élément de `category` avec les éléments de `product` correspondants en dessous.
- Les structures hiérarchiques de grande taille peuvent devenir difficiles à parcourir. La réduction des éléments sélectionnés produit un rapport axé sur les synthèses, tout en permettant aux utilisateurs de développer les éléments pertinents au besoin.
- Aspose.Cells prend en charge le contrôle au niveau des éléments via `PivotItem.setDetailHidden(Boolean)`, le contrôle à l’échelle du champ via `PivotField.showAllDetails()` et `PivotField.hideAllDetails()`, ainsi que la visibilité des boutons de développement et de réduction via `PivotTable.setShowDrill(Boolean)`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.setDetailHidden(Boolean)` contrôle l’état de masquage des détails d’un élément de champ de tableau croisé dynamique. Passez `true` pour réduire l’élément et masquer les lignes du champ de ligne de niveau intérieur. Passez `false` pour développer l’élément et afficher de nouveau ces lignes.
La structure hiérarchique de l’exemple utilise `category` comme champ de ligne de niveau extérieur et `product` comme champ de ligne de niveau intérieur. Récupérez l’élément `fruit` à l’aide de l’accesseur de chaîne de la collection `PivotItemCollection`, par exemple `field.getPivotItems().get("fruit")`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique de l’exemple avec `sheet.getPivotTables().add("=A1:C6", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `category`, puis `product`, à la zone des lignes. Ajoutez `amount` à la zone des données.
3. Récupérez le `PivotField` correspondant à `category` dans la collection des champs de ligne du tableau croisé dynamique.
4. Appelez `field.getPivotItems().get("fruit").setDetailHidden(true)` pour réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.calculateData()` pour actualiser la mise en page affichée du tableau croisé dynamique.
6. Appelez à nouveau `field.getPivotItems().get("fruit").isDetailHidden()` et vérifiez que sa valeur est `true`.
7. Enregistrez le classeur avec `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
Pour développer de nouveau le même élément, appelez `setDetailHidden(false)` sur l’élément, puis appelez à nouveau `pivotTable.calculateData()`.
La disposition attendue avant la réduction de `fruit` est :
- `fruit` a un sous-total de `105` et affiche `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` a un sous-total de `60` et affiche `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` vaut `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes enfants de `fruit` sont masquées, et la ligne `fruit` affiche `105`.
- L’élément `vegetable` reste développé et affiche `60`, avec `carrot` qui affiche `20` et `potato` qui affiche `40`.
- `Grand Total` reste égal à `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.hideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.showAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Ces deux méthodes ne prennent aucun argument.
Appliquez l’opération au champ `category` de niveau extérieur afin que les détails du champ `product` de niveau intérieur, situés sous chaque catégorie, soient concernés. Appelez `pivotTable.calculateData()` après chaque opération afin d’actualiser la mise en page affichée.
Utilisez la séquence suivante pour contrôler un champ dans son ensemble :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone des lignes, dans cet ordre, et `amount` dans la zone des données.
2. Récupérez le `PivotField` correspondant à `category` dans la collection des champs de ligne.
3. Appelez `categoryField.hideAllDetails()` sans argument.
4. Appelez `pivotTable.calculateData()`.
5. Confirmez que l’affichage ne contient plus que `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165`.
6. Appelez `categoryField.showAllDetails()` sans argument.
7. Appelez à nouveau `pivotTable.calculateData()`.
8. Confirmez que l’intégralité de la structure hiérarchique est rétablie.
9. Enregistrez le classeur avec `workbook.save("outputExpandCollapsePivotField.xlsx")`.
La structure hiérarchique rétablie contient `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.getShowDrill()` et `PivotTable.setShowDrill(Boolean)` donnent accès à une propriété booléenne simple dont la valeur par défaut est `true`. Elle correspond à l’option **Afficher les boutons de développement/réduction** d’Excel, dans les options du tableau croisé dynamique.
Appelez `pivotTable.setShowDrill(false)` pour masquer les boutons de développement et de réduction `+` et `-` à côté des étiquettes de ligne. La propriété est stockée dans la définition du tableau croisé dynamique sous l’attribut `showDrill`, et sa valeur est conservée lors de l’enregistrement et du rechargement du classeur.
Cette propriété contrôle uniquement la visibilité des boutons. Elle ne modifie pas l’état de développement ou de réduction des éléments de champ. Ne la confondez pas avec `getEnableDrilldown()` et `setEnableDrilldown(Boolean)`, qui contrôlent l’accès par double-clic aux lignes source, plutôt que l’affichage des commandes de développement de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone des lignes, dans cet ordre, et `amount` dans la zone des données.
2. Confirmez que `pivotTable.getShowDrill()` renvoie `true` pour le nouveau tableau croisé dynamique.
3. Appelez `pivotTable.setShowDrill(false)` sans modifier le paramètre `EnableDrilldown`.
4. Appelez `pivotTable.calculateData()` pour actualiser la mise en page du tableau croisé dynamique.
5. Enregistrez le classeur avec `workbook.save("outputShowDrillButtons.xlsx")`.
6. Réouvrez le classeur enregistré, inspectez le premier tableau croisé dynamique de la première feuille de calcul et vérifiez que `getShowDrill()` renvoie `false`.
Les boutons `+` et `-` n’apparaissent plus à côté des étiquettes de ligne. Les éléments de champ conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, sa structure hiérarchique par défaut reste développée.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Actualiser le tableau croisé dynamique](/cells/fr/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}