---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Triez manuellement les éléments du champ d’un tableau croisé dynamique dans Aspose.Cells for Python via .NET en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements au sein du nœud parent.
keywords: Aspose.Cells, Python via .NET, tableau croisé dynamique, champ pivot, tri manuel, éléments de pivot, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /fr/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique à n’importe quelle position. L’ordre personnalisé obtenu peut différer à la fois de l’ordre des données source et d’un ordre alphabétique.
Aspose.Cells for Python via .NET version 26.11 propose plusieurs API actuelles permettant d’établir un ordre manuel des éléments :
- `PivotItem.move(int offset)` déplace un élément vers le haut ou le bas d’un nombre relatif de positions.
- `PivotItem.position` obtient ou définit la position basée sur zéro d’un élément au sein de son champ.
- `PivotItemCollection.swap_item(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` déplace un élément au sein de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes.
Les éléments du champ sont accessibles via la collection `pivot_items` du champ. Par exemple, `product_field.pivot_items.get("cherry")` renvoie l’élément **cherry** du champ **product**.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes du tableau croisé dynamique affichent le nouvel ordre après l’appel à `pivot_table.calculate_data()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.position_in_same_parent_node` est obsolète. Utilisez `PivotTable.move_item(PivotFieldType, list, bool, int)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.move(int offset, bool is_same_parent)` est obsolète. Utilisez la version à un argument `PivotItem.move(int)` pour tous les autres déplacements et `PivotTable.move_item(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.index` est obsolète. Utilisez `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` est obsolète. Utilisez `PivotItemCollection.swap_item`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ de statut ou de priorité se lit le mieux selon un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni conforme à l’ordre des données source.
- Un rapport doit suivre une séquence d’entreprise fixe, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit se trouver en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.move(int offset)` modifie la position d’un élément de façon relative à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage déplacait l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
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
2. Créez directement un tableau croisé dynamique en affectant le résultat de `worksheet.pivot_tables.add("=A1:C6", 1, 4)` à une variable de type `PivotTable`.
3. Utilisez `add_field_to_area` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis appelez `pivot_table.calculate_data()`.
4. Obtenez le champ `product` via `pivot_table.row_fields[0]`.
5. Déplacez **cherry** en haut avec `product_field.pivot_items.get("cherry").move(-4)`.
6. Déplacez **banana** vers le bas de deux positions avec `product_field.pivot_items.get("banana").move(2)`.
7. Appelez à nouveau `pivot_table.calculate_data()` et lisez les libellés de lignes rendus depuis la plage du tableau croisé dynamique.
8. Affichez les libellés rendus ainsi que `product_field.pivot_items.get("banana").position`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendus est `cherry apple carrot potato banana`. La position basée sur zéro de **banana** est `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Définir la position absolue d’un élément**
`PivotItem.position` est une propriété entière à obtention/assignation basée sur zéro qui représente la position d’un élément parmi tous les éléments de son champ. L’attribution d’une position déplace l’élément à cette position, et les éléments entre l’ancienne et la nouvelle position sont décalés d’une unité.
Une valeur inférieure à `0` est considérée comme la première position. Une valeur supérieure à la dernière position valide est considérée comme la dernière position.
`PivotField.items` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.original_items` conserve l’ordre des données source, permettant de comparer les séquences actuelles et originales.
Utilisez les étapes suivantes pour définir les positions absolues des éléments :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique.
2. Utilisez `add_field_to_area` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis calculez le tableau croisé dynamique.
3. Obtenez le champ `product` et son élément **cherry**.
4. Lisez et affichez la position initiale de **cherry**, qui est `4`.
5. Assignez `cherry.position = 0`.
6. Assignez `product_field.pivot_items.get("apple").position = 4`.
7. Appelez `pivot_table.calculate_data()`.
8. Affichez l’ordre actuel des éléments ainsi que l’ordre source original.
9. Affichez la position finale de **cherry**.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de **cherry** est `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **Échanger deux éléments**
`PivotItemCollection.swap_item(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `swap_item`.
Les deux arguments sont des positions basées sur zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données source originales. Un index hors de la collection déclenche une `RuntimeError`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger les éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique avec `product` dans la zone de lignes et `amount` dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `product_field.pivot_items` en tant que `PivotItemCollection`.
3. Échangez les positions `0` et `4`.
4. Échangez les positions `1` et `3`.
5. Appelez `pivot_table.calculate_data()` et lisez les libellés de lignes rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus. `PivotItem.move` et `PivotItem.position` comptent les positions parmi tous les éléments du champ, quel que soit le nœud parent. Par conséquent, un décalage relatif de `1` peut ignorer des éléments appartenant à un autre nœud.
Utilisez `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et est soit `PivotFieldType.ROW` soit `PivotFieldType.COLUMN`.
- `nodes` est le chemin des libellés d’éléments de l’élément externe jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie **cherry** au sein du nœud **fruit**.
- Un chemin contenant un seul libellé cible un élément du champ externe.
- Lorsque `absolute` est `true`, `offset` représente la position cible à l’intérieur du nœud : `0` est la première position, une valeur négative correspond à la dernière position, et une valeur supérieure au dernier frère s’arrête à la dernière position.
- Lorsque `absolute` est `false`, `offset` est un nombre relatif de positions. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un décalage ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie pas un élément du champ spécifié, l’ordre reste inchangé.
`pivot_table.move_item` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réordonner les éléments dans les nœuds de champs de ligne imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `worksheet.pivot_tables.add("=A1:C6", 1, 4)`.
3. Utilisez `add_field_to_area` pour ajouter `category` puis `product` à la zone de lignes, et ajoutez `amount` à la zone de données.
4. Appelez `pivot_table.calculate_data()`.
5. Déplacez **cherry** à la première position à l’intérieur du nœud **fruit** avec `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Déplacez **potato** d’une position vers le haut à l’intérieur du nœud **vegetable** avec `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Déplacez le nœud externe **vegetable** lui-même en haut avec `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Appelez `pivot_table.calculate_data()` et lisez les libellés de lignes rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `Workbook("outputManualSortInNode.xlsx")`.
12. Obtenez le tableau croisé dynamique rechargé, appelez `calculate_data()`, lisez à nouveau les libellés et affichez-les pour démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence de libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel à `PivotField.sort_by(SortOrder.ASCENDING)` ou `PivotField.sort_by(SortOrder.DESCENDING)` remplace l’ordre manuel. L’appel à `PivotField.sort_by(SortOrder.NATURAL)` rétablit l’ordre manuel.
Les champs de colonne utilisent les mêmes appels `pivot_table.move_item` que les champs de ligne. Par exemple, `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` déplace **Q2** avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/python-net/auto-sort-pivot-field/)
- [Regrouper les champs pivots dans le tableau croisé dynamique](/cells/fr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-net/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}