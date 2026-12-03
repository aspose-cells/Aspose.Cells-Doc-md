---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Trier manuellement les éléments de champ d’un tableau croisé dynamique dans Aspose.Cells for .NET en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements de nœud parent.
keywords: Aspose.Cells, .NET, tableau croisé dynamique, champ de tableau croisé dynamique, tri manuel, éléments du tableau croisé dynamique, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /fr/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique vers n’importe quelle position. L’ordre personnalisé ainsi obtenu peut différer à la fois de l’ordre des données sources et d’un ordre alphabétique.
Aspose.Cells for .NET 26.11 fournit plusieurs API actuelles permettant d’établir un ordre d’éléments manuel :
- `PivotItem.Move(int offset)` déplace un élément vers le haut ou le bas d’un nombre relatif de positions.
- `PivotItem.Position` obtient ou définit la position à base zéro d’un élément dans son champ.
- `PivotItemCollection.SwapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` déplace un élément au sein de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes.
Les éléments du champ sont accessibles via la collection `PivotItems` du champ. Par exemple, `productField.PivotItems["cherry"]` renvoie l’élément `cherry` du champ `product`.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes rendues du tableau croisé dynamique affichent le nouvel ordre après l’appel de `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.PositionInSameParentNode` est obsolète. Utilisez `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.Move(int offset, bool isSameParent)` est obsolète. Utilisez la version à un argument `PivotItem.Move(int)` pour tous les autres déplacements et `PivotTable.MoveItem(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.Index` est obsolète. Utilisez `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` est obsolète. Utilisez `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ de statut ou de priorité est le plus lisible dans un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni l’ordre des données sources.
- Un rapport doit suivre une séquence fixe de l’entreprise, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit se trouver en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.Move(int offset)` modifie la position d’un élément par rapport à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage déplace l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
Tous les exemples utilisent les données sources suivantes. Chaque exemple est un programme complet autonome qui utilise les espaces de noms `System`, `Aspose.Cells` et `Aspose.Cells.Pivot`, recrée les données sources, crée son propre classeur et tableau croisé dynamique, et ne dépend d’aucun autre exemple.
| Ligne | Colonne A | Colonne B | Colonne C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilisez les étapes suivantes pour déplacer des éléments par un décalage relatif :
1. Créez un classeur et remplissez les cellules `A1:C6` avec les données d’exemple communes.
2. Créez un tableau croisé dynamique directement en assignant le résultat de `worksheet.PivotTables.Add("=A1:C6", 1, 4)` à une variable `PivotTable`.
3. Utilisez `AddFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis appelez `PivotTable.CalculateData()`.
4. Obtenez le champ `product` via `pivotTable.RowFields[0]`.
5. Déplacez `cherry` en haut avec `productField.PivotItems["cherry"].Move(-4)`.
6. Déplacez `banana` vers le bas de deux positions avec `productField.PivotItems["banana"].Move(2)`.
7. Appelez à nouveau `PivotTable.CalculateData()` et lisez les libellés de ligne rendus depuis la plage du tableau croisé dynamique.
8. Affichez les libellés rendus et `productField.PivotItems["banana"].Position`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendu est `cherry apple carrot potato banana`. La position à base zéro de `banana` est `4`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Définir la position absolue d’un élément**
`PivotItem.Position` est une propriété entière à base zéro en lecture/écriture qui représente la position d’un élément parmi tous les éléments de son champ. L’affectation d’une position déplace l’élément à cette position, et les éléments situés entre l’ancienne et la nouvelle position sont décalés d’une place.
Une valeur inférieure à `0` est traitée comme la première position. Une valeur supérieure à la dernière position valide est traitée comme la dernière position.
`PivotField.Items` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.OriginalItems` préserve l’ordre des données sources, permettant de comparer les séquences actuelles et originales.
Utilisez les étapes suivantes pour définir des positions d’éléments absolues :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique.
2. Utilisez `AddFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis calculez le tableau croisé dynamique.
3. Obtenez le champ `product` et son élément `cherry`.
4. Lisez et affichez la position initiale de `cherry`, qui est `4`.
5. Affectez `cherry.Position = 0`.
6. Affectez `productField.PivotItems["apple"].Position = 4`.
7. Appelez `PivotTable.CalculateData()`.
8. Affichez l’ordre actuel des éléments et l’ordre source original.
9. Affichez la position finale de `cherry`.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de `cherry` est `0`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **Échanger deux éléments**
`PivotItemCollection.SwapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `SwapItem`.
Les deux arguments sont des positions à base zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données sources originales. Un index hors de la collection provoque une `ArgumentOutOfRangeException`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger des éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique avec `product` dans la zone de lignes et `amount` dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `productField.PivotItems` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4`.
4. Échangez les positions `1` et `3`.
5. Appelez `PivotTable.CalculateData()` et lisez les libellés de ligne rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus de lui. `PivotItem.Move` et `PivotItem.Position` comptent les positions parmi tous les éléments du champ, indépendamment du nœud parent. Par conséquent, un décalage relatif de `1` peut sauter des éléments appartenant à un autre nœud.
Utilisez `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et est soit `PivotFieldType.Row` soit `PivotFieldType.Column`.
- `nodes` est le chemin des libellés d’éléments depuis l’élément externe jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie `cherry` dans le nœud `fruit`.
- Un chemin contenant un seul libellé désigne un élément du champ externe.
- Lorsque `absolute` vaut `true`, `offset` représente la position cible au sein du nœud : `0` est la première position, une valeur négative correspond à la dernière position, et une valeur au-delà du dernier frère s’arrête à la dernière position.
- Lorsque `absolute` vaut `false`, `offset` est un nombre relatif de positions. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un décalage ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie pas un élément du champ spécifié, l’ordre reste inchangé.
`PivotTable.MoveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réorganiser les éléments au sein de nœuds de champ de ligne imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Utilisez `AddFieldToArea` pour ajouter `category` puis `product` à la zone de lignes, et ajoutez `amount` à la zone de données.
4. Appelez `PivotTable.CalculateData()`.
5. Déplacez `cherry` à la première position à l’intérieur du nœud `fruit` avec `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Déplacez `potato` d’une position vers le haut à l’intérieur du nœud `vegetable` avec `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Déplacez le nœud externe `vegetable` lui-même en haut avec `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Appelez `PivotTable.CalculateData()` et lisez les libellés de ligne rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `new Workbook("outputManualSortInNode.xlsx")`.
12. Obtenez le tableau croisé dynamique rechargé, appelez `CalculateData()`, lisez à nouveau les libellés et affichez-les pour démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence des libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel de `PivotField.SortBy(SortOrder.Ascending)` ou `PivotField.SortBy(SortOrder.Descending)` remplace l’ordre manuel. L’appel de `PivotField.SortBy(SortOrder.Natural)` revient à l’ordre manuel.
Les champs de colonnes utilisent les mêmes appels `PivotTable.MoveItem` que les champs de lignes. Par exemple, `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` déplace `Q2` avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/net/auto-sort-pivot-field/)
- [Regrouper les champs de tableau croisé dynamique dans le tableau croisé dynamique](/cells/fr/net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/net/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}