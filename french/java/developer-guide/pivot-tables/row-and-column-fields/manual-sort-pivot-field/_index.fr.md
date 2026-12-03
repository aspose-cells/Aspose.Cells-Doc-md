---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Triez manuellement les éléments du champ d’un tableau croisé dynamique dans Aspose.Cells for Java en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements de nœud parent.
keywords: Aspose.Cells, Java, tableau croisé dynamique, champ de tableau croisé dynamique, tri manuel, éléments pivot, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /fr/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique vers n’importe quelle position. L’ordre personnalisé ainsi créé peut différer à la fois de l’ordre des données source et d’un ordre alphabétique.
Aspose.Cells for Java 26.11 propose plusieurs API actuelles pour établir un ordre d’éléments manuel :
- `PivotItem.move(int offset)` déplace un élément vers le haut ou le bas d’un nombre de positions relatif.
- `PivotItem.getPosition()` obtient ou `PivotItem.setPosition(int)` définit la position à base zéro d’un élément au sein de son champ.
- `PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` déplace un élément au sein de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes.
Les éléments du champ sont accessibles via la collection `PivotItems` du champ. Par exemple, `productField.getPivotItems().get("cherry")` renvoie l’élément `cherry` du champ `product`.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes du tableau croisé dynamique rendues affichent le nouvel ordre après l’appel de `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.getPositionInSameParentNode()` est obsolète. Utilisez `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.move(int offset, boolean isSameParent)` est obsolète. Utilisez la version actuelle à un argument `PivotItem.move(int)` pour tous les autres déplacements et `PivotTable.moveItem(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.getIndex()` est obsolète. Utilisez `PivotItem.getPosition()`.
- `PivotItemCollection.changeitemsOrder(int, int)` est obsolète. Utilisez `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ de statut ou de priorité se lit le mieux dans un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni conforme à l’ordre des données source.
- Un rapport doit suivre une séquence d’entreprise fixe, telle que les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit se situer en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne ont besoin d’un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.move(int offset)` modifie la position d’un élément par rapport à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage déplace l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
Tous les exemples utilisent les données sources suivantes. Chaque exemple est un programme complet autonome qui importe `com.aspose.cells.*`, recrée les données sources, crée son propre classeur et tableau croisé dynamique, et ne dépend d’aucun autre exemple.
| Ligne | Colonne A | Colonne B | Colonne C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilisez les étapes suivantes pour déplacer les éléments par un décalage relatif :
1. Créez un classeur et remplissez les cellules `A1:C6` avec les données d’exemple communes.
2. Créez un tableau croisé dynamique directement en assignant le résultat de `worksheet.getPivotTables().add("=A1:C6", 1, 4)` à une variable de type `PivotTable`.
3. Utilisez `addFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis appelez `pivotTable.calculateData()`.
4. Obtenez le champ `product` via `pivotTable.getRowFields().get(0)`.
5. Déplacez `cherry` en haut avec `productField.getPivotItems().get("cherry").move(-4)`.
6. Déplacez `banana` vers le bas de deux positions avec `productField.getPivotItems().get("banana").move(2)`.
7. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de lignes rendus à partir de la plage du tableau croisé dynamique.
8. Affichez les libellés rendus ainsi que `productField.getPivotItems().get("banana").getPosition()`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendus est `cherry apple carrot potato banana`. La position à base zéro de `banana` est `4`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **Définir la position absolue d’un élément**
`PivotItem.getPosition()` et `PivotItem.setPosition(int)` lisent et écrivent la position à base zéro d’un élément parmi tous les éléments de son champ. Définir une position déplace l’élément à cette position, et les éléments situés entre l’ancienne et la nouvelle position se déplacent d’une place.
Une valeur inférieure à `0` est considérée comme la première position. Une valeur au-delà de la dernière position valide est considérée comme la dernière position.
`PivotField.getItems()` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.getOriginalItems()` conserve l’ordre des données source, permettant de comparer les séquences actuelle et originale.
Utilisez les étapes suivantes pour définir des positions d’éléments absolues :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique.
2. Utilisez `addFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis calculez le tableau croisé dynamique.
3. Obtenez le champ `product` et son élément `cherry`.
4. Lisez et affichez la position initiale de `cherry`, qui est `4`.
5. Déplacez `cherry` à la première position avec `cherry.setPosition(0)`.
6. Déplacez `apple` à la dernière position avec `productField.getPivotItems().get("apple").setPosition(4)`.
7. Appelez `pivotTable.calculateData()`.
8. Affichez l’ordre actuel des éléments et l’ordre source original.
9. Affichez la position finale de `cherry`.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de `cherry` est `0`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Échanger deux éléments**
`PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `swapItem`.
Les deux arguments sont des positions à base zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données source originales. Un index en dehors de la collection déclenche une `java.lang.IndexOutOfBoundsException`. Fournir le même index deux fois ne modifie pas l’ordre.
Utilisez les étapes suivantes pour échanger les éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique avec `product` dans la zone de lignes et `amount` dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `productField.getPivotItems()` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4`.
4. Échangez les positions `1` et `3`.
5. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus de lui. `PivotItem.move` et `PivotItem.getPosition()` comptent les positions parmi tous les éléments du champ, quel que soit le nœud parent. Par conséquent, un décalage relatif de `1` peut sauter des éléments appartenant à un autre nœud.
Utilisez `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et vaut soit `PivotFieldType.ROW` soit `PivotFieldType.COLUMN`.
- `nodes` est le chemin des libellés d’éléments depuis l’élément extérieur jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie `cherry` dans le nœud `fruit`.
- Un chemin contenant un seul libellé désigne un élément du champ extérieur.
- Lorsque `absolute` vaut `true`, `offset` indique la position cible au sein du nœud : `0` est la première position, une valeur négative correspond à la dernière position, et une valeur supérieure à la dernière sœur s’arrête à la dernière position.
- Lorsque `absolute` vaut `false`, `offset` représente un nombre de positions relatif. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un décalage ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie pas un élément du champ spécifié, l’ordre reste inchangé.
`pivotTable.moveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réorganiser les éléments au sein de nœuds de champs de lignes imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Utilisez `addFieldToArea` pour ajouter `category` puis `product` à la zone de lignes, et ajoutez `amount` à la zone de données.
4. Appelez `pivotTable.calculateData()`.
5. Déplacez `cherry` à la première position à l’intérieur du nœud `fruit` avec `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)`.
6. Déplacez `potato` d’une position vers le haut à l’intérieur du nœud `vegetable` avec `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)`.
7. Déplacez le nœud extérieur `vegetable` lui-même en haut avec `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)`.
8. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `new Workbook("outputManualSortInNode.xlsx")`.
12. Obtenez le tableau croisé dynamique rechargé, appelez `calculateData()`, lisez à nouveau les libellés et affichez-les pour démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence des libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel de `PivotField.sortBy(SortOrder.ASCENDING)` ou `PivotField.sortBy(SortOrder.DESCENDING)` remplace l’ordre manuel. L’appel de `PivotField.sortBy(SortOrder.NATURAL)` rétablit l’ordre manuel.
Les champs de colonne utilisent les mêmes appels `pivotTable.moveItem` que les champs de lignes. Par exemple, `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` déplace `Q2` avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/java/auto-sort-pivot-field/)
- [Regrouper les champs de tableau croisé dynamique dans le tableau croisé dynamique](/cells/fr/java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/java/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}