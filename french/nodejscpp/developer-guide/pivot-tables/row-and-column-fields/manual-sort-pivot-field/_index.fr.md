---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Triez manuellement les éléments du champ d’un tableau croisé dynamique dans Aspose.Cells for Node.js via C++ en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements au sein du nœud parent.
keywords: Aspose.Cells, Node.js via C++, tableau croisé dynamique, champ de tableau croisé dynamique, tri manuel, éléments de tableau croisé dynamique, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /fr/nodejs-cpp/manual-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique vers n’importe quelle position. L’ordre personnalisé qui en résulte peut différer à la fois de l’ordre des données sources et d’un ordre alphabétique.
Aspose.Cells for Node.js via C++ 26.11 propose plusieurs API actuelles pour établir un ordre d’éléments manuel :
- `PivotItem.move(int offset)` déplace un élément vers le haut ou le bas d’un nombre relatif de positions.
- `PivotItem.position` obtient ou définit la position à base zéro d’un élément au sein de son champ.
- `PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` déplace un élément à l’intérieur de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes.
Les éléments du champ sont accessibles via la collection `getPivotItems()` du champ. Par exemple, `productField.getPivotItems().get("cherry")` renvoie l’élément **cherry** du champ **product**.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes rendues affichent le nouvel ordre après l’appel à `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.positionInSameParentNode` est obsolète. Utilisez `pivotTable.moveItem(PivotFieldType, string[], bool, int)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.move(int offset, bool isSameParent)` est obsolète. Utilisez la version actuelle à un seul argument `PivotItem.move(int)` pour tous les autres déplacements et `pivotTable.moveItem(...)` pour les déplacements dans un nœud parent.
- `PivotItem.index` est obsolète. Utilisez `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` est obsolète. Utilisez `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ de statut ou de priorité se lit mieux dans un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni conforme à l’ordre des données sources.
- Un rapport doit suivre une séquence d’entreprise fixe, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, comme un nouvel élément qui doit apparaître en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.move(int offset)` modifie la position d’un élément par rapport à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif le déplace vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage devait déplacer l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
Tous les exemples utilisent les données sources suivantes. Chaque exemple est un programme complet autonome qui recrée les données sources, crée son propre classeur et tableau croisé dynamique, et ne dépend d’aucun autre exemple.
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
5. Déplacez **cherry** en haut avec `productField.getPivotItems().get("cherry").move(-4)`.
6. Déplacez **banana** de deux positions vers le bas avec `productField.getPivotItems().get("banana").move(2)`.
7. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de lignes rendus à partir de la plage du tableau croisé dynamique.
8. Affichez les libellés rendus et `productField.getPivotItems().get("banana").position`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre d’éléments rendu est `cherry apple carrot potato banana`. La position à base zéro de **banana** est `4`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").position); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Définir la position absolue d’un élément**
`PivotItem.position` est une propriété entière à base zéro, en lecture/écriture, qui représente la position d’un élément parmi tous les éléments de son champ. Attribuer une position déplace l’élément à cette position, et les éléments compris entre l’ancienne et la nouvelle position se décalent d’une place.
Une valeur inférieure à `0` est considérée comme la première position. Une valeur supérieure à la dernière position valide est considérée comme la dernière position.
`PivotField.getItems()` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.getOriginalItems()` préserve l’ordre des données sources, permettant de comparer les séquences actuelle et originale.
Utilisez les étapes suivantes pour définir des positions d’éléments absolues :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique.
2. Utilisez `addFieldToArea` pour ajouter **product** à la zone de lignes et **amount** à la zone de données, puis calculez le tableau croisé dynamique.
3. Obtenez le champ `product` et son élément **cherry**.
4. Lisez et affichez la position initiale de **cherry**, qui est `4`.
5. Attribuez `cherry.setPosition(0)`.
6. Attribuez `productField.getPivotItems().get("apple").position = 4`.
7. Appelez `pivotTable.calculateData()`.
8. Affichez l’ordre actuel des éléments ainsi que l’ordre source original.
9. Affichez la position finale de **cherry**.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de **cherry** est `0`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.position); // This prints: 4
cherry.position = 0;
productField.getPivotItems().get("apple").position = 4;
pivotTable.calculateData();
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.position); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Échanger deux éléments**
`PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `swapItem`.
Les deux arguments sont des positions à base zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données sources originales. Un index hors de la collection entraîne une simple `Error`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger des éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique avec **product** dans la zone de lignes et **amount** dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `productField.getPivotItems()` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4` avec `productField.getPivotItems().swapItem(0, 4)`.
4. Échangez les positions `1` et `3` avec `productField.getPivotItems().swapItem(1, 3)`.
5. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus. `PivotItem.move` et `PivotItem.position` comptent les positions sur tous les éléments du champ, indépendamment du nœud parent. Par conséquent, un décalage relatif de `1` peut sauter des éléments appartenant à un autre nœud.
Utilisez `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et vaut soit `AsposeCells.PivotFieldType.Row` soit `AsposeCells.PivotFieldType.Column`.
- `nodes` est le chemin des libellés d’éléments depuis l’élément externe jusqu’à l’élément déplacé.
- Un chemin tel que `fruit`, `cherry` identifie **cherry** dans le nœud **fruit**.
- Un chemin contenant un seul libellé désigne un élément du champ externe.
- Lorsque `absolute` est `true`, `offset` représente la position cible dans le nœud : `0` est la première position, une valeur négative est la dernière position, et une valeur au-delà du dernier frère s’arrête à la dernière position.
- Lorsque `absolute` est `false`, `offset` est un nombre de positions relatives. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un décalage ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie pas un élément du champ indiqué, l’ordre reste inchangé.
`pivotTable.moveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réordonner les éléments au sein de nœuds de champs de lignes imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Utilisez `addFieldToArea` pour ajouter **category**, puis **product** à la zone de lignes, et ajoutez **amount** à la zone de données.
4. Appelez `pivotTable.calculateData()`.
5. Déplacez **cherry** à la première position dans le nœud **fruit** avec `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Déplacez **potato** d’une position vers le haut dans le nœud **vegetable** avec `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Déplacez le nœud externe **vegetable** lui-même en haut avec `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Obtenez le tableau croisé dynamique rechargé, appelez `calculateData()`, relisez les libellés et affichez-les pour démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence de libellés rendue avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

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
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const t = pivotTable.getTableRange1();
for (let row = t.startRow + 1; row < t.endRow; row++) {
    labels += worksheet.getCells().get(row, t.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const rt = reloadedPivot.getTableRange1();
for (let row = rt.startRow + 1; row < rt.endRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, rt.startColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel à `PivotField.sortBy(SortOrder.Ascending)` ou `PivotField.sortBy(SortOrder.Descending)` remplace l’ordre manuel. L’appel à `PivotField.sortBy(SortOrder.Natural)` revient à l’ordre manuel.
Les champs de colonne utilisent les mêmes appels `pivotTable.moveItem` que les champs de ligne. Par exemple, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` déplace **Q2** avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/auto-sort-pivot-field/)
- [Regrouper les champs de tableau croisé dynamique](/cells/fr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}