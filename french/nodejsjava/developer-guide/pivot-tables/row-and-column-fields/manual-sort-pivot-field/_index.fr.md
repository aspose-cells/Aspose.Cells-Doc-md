---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Tri manuel des éléments du champ de tableau croisé dynamique dans Aspose.Cells for Node.js via Java en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements de nœuds parents.
keywords: Aspose.Cells, Node.js via Java, tableau croisé dynamique, champ de tableau croisé dynamique, tri manuel, éléments du tableau croisé dynamique, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /fr/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique vers n’importe quelle position. L’ordre personnalisé résultant peut différer à la fois de l’ordre des données source et d’un ordre alphabétique.
Aspose.Cells for Node.js via Java 26.11 propose plusieurs API actuelles pour établir un ordre d’éléments manuel :
- `PivotItem.move(int offset)` déplace un élément vers le haut ou vers le bas d’un nombre relatif de positions.
- `PivotItem.getPosition` et `PivotItem.setPosition(int)` obtiennent et définissent la position à base zéro d’un élément au sein de son champ.
- `PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` déplace un élément à l’intérieur de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de ligne ou de colonne.
Les éléments du champ sont accessibles via la collection `getPivotItems()` du champ. Par exemple, `productField.getPivotItems().get("cherry")` renvoie l’élément **cherry** du champ **product**.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes du tableau croisé dynamique rendu affichent le nouvel ordre après l’appel à `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.getPositionInSameParentNode` est obsolète. Utilisez `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` pour déplacer un élément à l’intérieur de son nœud parent.
- `PivotItem.move(int offset, boolean isSameParent)` est obsolète. Utilisez la version à un argument `PivotItem.move(int)` pour tous les autres déplacements et `pivotTable.moveItem(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.getIndex` est obsolète. Utilisez `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` est obsolète. Utilisez `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ d’état ou de priorité se lit le mieux dans un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni celui des données source.
- Un rapport doit suivre une séquence d’entreprise fixe, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit se trouver en haut ou en fin de liste, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de ligne, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.move(int offset)` modifie la position d’un élément par rapport à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage ferait sortir l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
Tous les exemples utilisent les données source suivantes. Chaque exemple est un programme autonome complet qui utilise le package `aspose.cells`, chargé avec `require("aspose.cells")`, expose les classes Aspose.Cells à la racine du package, recrée les données source, crée son propre classeur et tableau croisé dynamique, et ne dépend d’aucun autre exemple.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilisez les étapes suivantes pour déplacer les éléments par un décalage relatif :
1. Créez un classeur et remplissez les cellules `A1:C6` avec les données d’exemple communes.
2. Créez un tableau croisé dynamique directement en affectant le résultat de `worksheet.getPivotTables().add("=A1:C6", 1, 4)` à une variable `PivotTable`.
3. Utilisez `addFieldToArea` pour ajouter **product** à la zone de lignes et **amount** à la zone de données, puis appelez `pivotTable.calculateData()`.
4. Obtenez le champ `product` via `pivotTable.getRowFields().get(0)`.
5. Déplacez **cherry** tout en haut avec `productField.getPivotItems().get("cherry").move(-4)`.
6. Déplacez **banana** vers le bas de deux positions avec `productField.getPivotItems().get("banana").move(2)`.
7. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de lignes rendus à partir de la plage du tableau croisé dynamique.
8. Imprimez les libellés rendus et `productField.getPivotItems().get("banana").getPosition()`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendu est `cherry apple carrot potato banana`. La position à base zéro de **banana** est `4`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Définir la position absolue d’un élément**
`PivotItem.getPosition` et `PivotItem.setPosition(int)` lisent et écrivent une propriété de position à base zéro qui représente la position d’un élément parmi tous les éléments de son champ. Définir une position déplace l’élément à cette position, et les éléments entre son ancienne et sa nouvelle position se décalent d’une place.
Une valeur inférieure à `0` est traitée comme la première position. Une valeur supérieure à la dernière position valide est traitée comme la dernière position.
`PivotField.getItems()` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.getOriginalItems()` préserve l’ordre des données source, permettant de comparer les séquences actuelles et originales.
Utilisez les étapes suivantes pour définir des positions absolues d’éléments :
1. Créez le classeur, remplissez les données d’exemple communes, et créez le tableau croisé dynamique.
2. Utilisez `addFieldToArea` pour ajouter **product** à la zone de lignes et **amount** à la zone de données, puis calculez le tableau croisé dynamique.
3. Récupérez le champ `product` et son élément **cherry**.
4. Lisez et imprimez la position initiale de **cherry**, qui est `4`.
5. Placez **cherry** à la première position avec `cherry.setPosition(0)`.
6. Placez **apple** à la dernière position avec `productField.getPivotItems().get("apple").setPosition(4)`.
7. Appelez `pivotTable.calculateData()`.
8. Imprimez l’ordre actuel des éléments et l’ordre source original.
9. Imprimez la position finale de **cherry**.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de **cherry** est `0`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **Échanger deux éléments**
`PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `SwapItem`.
Les deux arguments sont des positions à base zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données source originales. Un index hors de la collection provoque une `java.lang.IndexOutOfBoundsException`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger les éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’exemple communes, et créez le tableau croisé dynamique avec **product** dans la zone de lignes et **amount** dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `productField.getPivotItems()` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4`.
4. Échangez les positions `1` et `3`.
5. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
6. Imprimez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus de lui. `PivotItem.move` et `PivotItem.getPosition` comptent les positions parmi tous les éléments du champ, quel que soit le nœud parent. Par conséquent, un décalage relatif de `1` peut sauter des éléments appartenant à un autre nœud.
Utilisez `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et vaut soit `AsposeCells.PivotFieldType.ROW` soit `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` est le chemin des libellés d’éléments depuis l’élément externe jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie **cherry** dans le nœud **fruit**.
- Un chemin contenant un seul libellé désigne un élément du champ externe.
- Lorsque `absolute` est `true`, `offset` représente la position cible dans le nœud : `0` est la première position, une valeur négative correspond à la dernière position, et une valeur au-delà du dernier frère s’arrête à la dernière position.
- Lorsque `absolute` est `false`, `offset` est un nombre relatif de positions. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un offset ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie pas un élément du champ spécifié, l’ordre reste inchangé.
`pivotTable.moveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réorganiser les éléments au sein de nœuds de champ de ligne imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Utilisez `addFieldToArea` pour ajouter **category** puis **product** à la zone de lignes, et ajoutez **amount** à la zone de données.
4. Appelez `pivotTable.calculateData()`.
5. Déplacez **cherry** à la première position à l’intérieur du nœud **fruit** avec `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Déplacez **potato** d’une position vers le haut à l’intérieur du nœud **vegetable** avec `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Déplacez le nœud externe **vegetable** lui-même tout en haut avec `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
9. Imprimez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Obtenez le tableau croisé dynamique rechargé, appelez `calculateData()`, lisez à nouveau les libellés et imprimez-les pour démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence de libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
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
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel à `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` ou `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` remplace l’ordre manuel. L’appel à `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` revient à l’ordre manuel.
Les champs de colonne utilisent les mêmes appels `pivotTable.moveItem` que les champs de ligne. Par exemple, `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` déplace **Q2** avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/auto-sort-pivot-field/)
- [Regrouper les champs de tableau croisé dynamique dans le tableau croisé dynamique](/cells/fr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}