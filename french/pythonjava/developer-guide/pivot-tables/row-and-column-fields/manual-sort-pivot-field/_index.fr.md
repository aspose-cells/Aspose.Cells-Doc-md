---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Tri manuel des éléments du champ PivotTable dans Aspose.Cells for Python via Java en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements au sein du nœud parent.
keywords: Aspose.Cells, Python via Java, tableau croisé dynamique, champ de tableau croisé dynamique, tri manuel, éléments du tableau croisé dynamique, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /fr/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ PivotTable à n’importe quelle position. L’ordre personnalisé ainsi obtenu peut différer à la fois de l’ordre des données source et d’un ordre alphabétique.
Aspose.Cells for Python via Java 26.11 propose plusieurs API actuelles permettant de définir un ordre manuel des éléments :
- `PivotItem.move(int offset)` déplace un élément vers le haut ou le bas d’un nombre de positions relatif.
- `PivotItem.getPosition()` obtient la position indexée à zéro d’un élément dans son champ ; `PivotItem.setPosition(int)` définit la position.
- `PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` déplace un élément au sein de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes.
Les éléments du champ sont accessibles via la collection `getPivotItems()` du champ. Par exemple, `product_field.getPivotItems().get("cherry")` renvoie l’élément **cherry** du champ **product**.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du PivotTable. Les lignes du PivotTable rendu affichent le nouvel ordre après l’appel de `pivot_table.calculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.getPositionInSameParentNode()` est obsolète. Utilisez `pivot_table.moveItem(PivotFieldType, list, boolean, int)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.move(int offset, boolean isSameParent)` est obsolète. Utilisez la méthode à un seul argument `PivotItem.move(int)` pour tous les autres déplacements et `pivot_table.moveItem(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.getIndex()` est obsolète. Utilisez `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` est obsolète. Utilisez `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ d’état ou de priorité se lit le mieux selon un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni conforme à l’ordre des données source.
- Un rapport doit suivre une séquence d’entreprise fixe, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit être en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.move(int offset)` modifie la position d’un élément de façon relative à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage devait placer l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite plutôt que de lever une exception.
Tous les exemples utilisent les données sources suivantes. Chaque exemple est un programme complet autonome qui importe `jpype` et `asposecells`, récupère les classes API depuis `asposecells.api`, recrée les données sources, crée son propre classeur et son propre PivotTable, et ne dépend d’aucun autre exemple.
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
2. Créez un PivotTable directement en assignant le résultat de `worksheet.getPivotTables().add("=A1:C6", 1, 4)` à une variable `PivotTable`.
3. Utilisez `addFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis appelez `pivot_table.calculateData()`.
4. Obtenez le champ `product` via `pivot_table.getRowFields().get(0)`.
5. Déplacez **cherry** en haut avec `product_field.getPivotItems().get("cherry").move(-4)`.
6. Déplacez **banana** vers le bas de deux positions avec `product_field.getPivotItems().get("banana").move(2)`.
7. Appelez à nouveau `pivot_table.calculateData()` et lisez les libellés de lignes rendus depuis la plage du PivotTable.
8. Affichez les libellés rendus et `product_field.getPivotItems().get("banana").getPosition()`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendus est `cherry apple carrot potato banana`. La position basée sur zéro de **banana** est `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Définir la position absolue d’un élément**
`PivotItem.getPosition()` lit et `PivotItem.setPosition(int)` écrit la position indexée à zéro d’un élément parmi tous les éléments de son champ. Fixer une position déplace l’élément à cette position, et les éléments situés entre l’ancienne et la nouvelle position sont décalés d’une place.
Une valeur inférieure à `0` est interprétée comme la première position. Une valeur supérieure à la dernière position valide est interprétée comme la dernière position.
`PivotField.getItems()` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.getOriginalItems()` conserve l’ordre des données source, ce qui permet de comparer les séquences actuelle et originale.
Utilisez les étapes suivantes pour définir des positions absolues :
1. Créez le classeur, remplissez les données d’exemple communes et créez le PivotTable.
2. Utilisez `addFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis calculez le PivotTable.
3. Récupérez le champ `product` et son élément **cherry**.
4. Lisez et affichez la position initiale de **cherry**, qui est `4`.
5. Placez **cherry** en première position avec `cherry.setPosition(0)`.
6. Placez **apple** en dernière position avec `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Appelez `pivot_table.calculateData()`.
8. Affichez l’ordre actuel des éléments ainsi que l’ordre source original.
9. Affichez la position finale de **cherry**.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de **cherry** est `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **Échanger deux éléments**
`PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `swapItem`.
Les deux arguments sont des positions indexées à zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données source originales. Un index hors de la collection déclenche une `java.lang.IndexOutOfBoundsException`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger des éléments du PivotTable :
1. Créez le classeur, remplissez les données d’exemple communes et créez le PivotTable avec `product` dans la zone de lignes et `amount` dans la zone de données.
2. Calculez le PivotTable et obtenez `product_field.getPivotItems()` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4` avec `product_field.getPivotItems().swapItem(0, 4)`.
4. Échangez les positions `1` et `3` avec `product_field.getPivotItems().swapItem(1, 3)`.
5. Appelez `pivot_table.calculateData()` et lisez les libellés de lignes rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus. `PivotItem.move` et `PivotItem.setPosition` comptent les positions sur l’ensemble des éléments du champ, quel que soit le nœud parent. Ainsi, un décalage relatif de `1` peut sauter des éléments appartenant à un autre nœud.
Utilisez `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et est soit `PivotFieldType.ROW`, soit `PivotFieldType.COLUMN`.
- `nodes` est le chemin des libellés d’éléments du nœud externe jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie **cherry** dans le nœud **fruit**.
- Un chemin contenant un seul libellé désigne un élément du champ externe.
- Lorsque `absolute` est `true`, `offset` représente la position cible dans le nœud : `0` est la première position, une valeur négative correspond à la dernière position, et une valeur supérieure au dernier frère s’arrête à la dernière position.
- Lorsque `absolute` est `false`, `offset` est un nombre de positions relatif. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un décalage ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin ne correspond pas à un élément du champ spécifié, l’ordre reste inchangé.
`pivot_table.moveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réorganiser les éléments au sein de nœuds de champ de lignes imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le PivotTable avec `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Utilisez `addFieldToArea` pour ajouter `category` puis `product` à la zone de lignes, et ajoutez `amount` à la zone de données.
4. Appelez `pivot_table.calculateData()`.
5. Déplacez **cherry** à la première position à l’intérieur du nœud **fruit** avec `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Déplacez **potato** d’une position vers le haut à l’intérieur du nœud **vegetable** avec `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Déplacez le nœud externe **vegetable** lui-même en haut avec `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Appelez `pivot_table.calculateData()` et lisez les libellés de lignes rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `Workbook("outputManualSortInNode.xlsx")`.
12. Récupérez le PivotTable rechargé, appelez `calculateData()`, relisez les libellés et imprimez-les pour démontrer que l’ordre manuel persiste après la sauvegarde et le rechargement.
La séquence des libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel de `PivotField.sortBy(SortOrder.ASCENDING)` ou `PivotField.sortBy(SortOrder.DESCENDING)` écrase l’ordre manuel. L’appel de `PivotField.sortBy(SortOrder.NATURAL)` revient à l’ordre manuel.
Les champs de colonne utilisent les mêmes appels `pivot_table.moveItem` que les champs de ligne. Par exemple, `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` déplace **Q2** avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/python-java/auto-sort-pivot-field/)
- [Regrouper les champs Pivot dans le Tableau croisé dynamique](/cells/fr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-java/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}