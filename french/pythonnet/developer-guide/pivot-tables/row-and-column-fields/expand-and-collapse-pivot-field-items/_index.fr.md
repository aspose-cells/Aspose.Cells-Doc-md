---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Apprenez à développer ou réduire des éléments de champ pivot dans un tableau croisé dynamique Excel, à gérer les détails de tous les éléments d’un champ pivot et à contrôler les boutons de développement/réduction avec Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, show_drill, is_detail_hidden, Python, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un `PivotTable` comportant plusieurs champs dans la zone des lignes affiche une structure hiérarchique. Dans une structure hiérarchique comprenant un champ `category` au niveau extérieur et un champ `product` au niveau intérieur, chaque élément de `category` contient les éléments correspondants de `product` en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.is_detail_hidden` contrôle l’état développé ou réduit d’un élément de champ pivot.
- `PivotField.show_all_details()` et `PivotField.hide_all_details()` contrôlent l’affichage des détails de tous les éléments d’un champ.
- `PivotTable.show_drill` détermine si les boutons de développement et de réduction `+` et `-` apparaissent dans la zone des étiquettes de lignes.
L’état des éléments et la visibilité des boutons constituent deux aspects distincts. Définir `show_drill` sur `false` masque les boutons de développement et de réduction, mais ne développe ni ne réduit aucun élément de champ pivot.

{{% alert color="primary" %}}
`PivotField.show_all_details()` et `PivotField.hide_all_details()` sont des méthodes sans paramètres et doivent être appelées sur l’instance `PivotField` ciblée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone des lignes, tels que `category` et `product`, affiche chaque élément du champ extérieur `category`, avec les éléments du champ intérieur `product` en dessous.
- Les structures hiérarchiques volumineuses peuvent devenir difficiles à parcourir. La réduction d’éléments sélectionnés permet d’obtenir un rapport qui met d’abord en évidence les synthèses, tout en permettant aux utilisateurs de développer les éléments concernés si nécessaire.
- Aspose.Cells prend en charge le contrôle de chaque élément via `PivotItem.is_detail_hidden`, le contrôle de tous les éléments d’un champ via `PivotField.show_all_details()` et `PivotField.hide_all_details()`, ainsi que la visibilité des boutons de développement/réduction via `PivotTable.show_drill`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.is_detail_hidden` est une propriété booléenne modifiable. Définissez-la sur `true` pour réduire un élément et masquer les lignes générées par le champ de ligne intérieur. Définissez-la sur `false` pour développer l’élément et afficher de nouveau ces lignes.
La structure hiérarchique de l’exemple utilise `category` comme champ de ligne extérieur et `product` comme champ de ligne intérieur. Récupérez l’élément `fruit` à l’aide de l’indexeur par chaîne de la classe `PivotItemCollection`, par exemple `field.pivot_items["fruit"]`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le `PivotTable` de l’exemple avec `sheet.pivot_tables.add("=A1:C6", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez `category` en premier dans la zone des lignes, puis `product`. Ajoutez `amount` à la zone des données.
3. Récupérez le `PivotField` correspondant à `category` dans la collection des champs de lignes du `PivotTable`.
4. Définissez `field.pivot_items["fruit"].is_detail_hidden` sur `true` afin de réduire uniquement l’élément `fruit`.
5. Appelez `pivot_table.calculate_data()` pour actualiser la disposition affichée du `PivotTable`.
6. Relisez `field.pivot_items["fruit"].is_detail_hidden` et vérifiez que sa valeur est `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, définissez sa propriété `is_detail_hidden` sur `false`, puis appelez à nouveau `pivot_table.calculate_data()`.
La disposition attendue avant de réduire `fruit` est la suivante :
- `fruit` affiche un sous-total de `105` et présente `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` affiche un sous-total de `60` et présente `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` est `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes sous-jacentes à `fruit` sont masquées, et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60` ; `carrot` affiche `20` et `potato` affiche `40`.
- `Grand Total` conserve la valeur `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.hide_all_details()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.show_all_details()` développe tous les éléments qui avaient été réduits dans ce champ. Ces deux méthodes n’acceptent aucun argument.
Appliquez l’opération au champ `category`, situé au niveau extérieur, afin d’affecter les détails du champ `product` sous chaque catégorie. Appelez `pivot_table.calculate_data()` après chaque opération pour actualiser la disposition affichée.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même `PivotTable` de l’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre et `amount` dans la zone des données.
2. Récupérez le `PivotField` correspondant à `category` dans la collection des champs de lignes.
3. Appelez `category_field.hide_all_details()` sans argument.
4. Appelez `pivot_table.calculate_data()`.
5. Confirmez que seuls `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` demeurent affichés.
6. Appelez `category_field.show_all_details()` sans argument.
7. Appelez à nouveau `pivot_table.calculate_data()`.
8. Confirmez que la structure hiérarchique complète est rétablie.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique rétablie présente `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.show_drill` est une propriété booléenne standard dont la valeur par défaut est `true`. Elle correspond à l’option **Afficher les boutons de développement/réduction** dans les options du tableau croisé dynamique.
Pour masquer les boutons de développement et de réduction `+` et `-` à côté des étiquettes de lignes, définissez `show_drill` sur `false`. Cette propriété est stockée dans la définition du `PivotTable` sous forme d’attribut `showDrill` et est conservée lors de l’enregistrement et du rechargement du classeur.
`show_drill` contrôle uniquement la visibilité des boutons. La propriété ne modifie pas l’état développé ou réduit des éléments de champ pivot. Ne la confondez pas avec `enable_drilldown`, qui contrôle l’accès aux lignes source par double-clic plutôt que l’affichage des boutons de développement et de réduction de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même `PivotTable` de l’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre et `amount` dans la zone des données.
2. Confirmez que la valeur `show_drill` du nouveau `PivotTable` est `true`.
3. Définissez `pivot_table.show_drill` sur `false` sans modifier `enable_drilldown`.
4. Appelez `pivot_table.calculate_data()` pour actualiser la disposition du `PivotTable`.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré, examinez le premier `PivotTable` de la première feuille de calcul du classeur et vérifiez que `show_drill` reste défini sur `false`.
Les boutons `+` et `-` n’apparaissent plus à côté des étiquettes de lignes. Les éléments de champ pivot conservent leur état actuel, développé ou réduit. Comme l’exemple ne réduit explicitement aucun élément, sa structure hiérarchique par défaut reste développée.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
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
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Articles connexes**
- [Regrouper les champs pivot dans le tableau croisé dynamique](/cells/fr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-net/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/python-net/top-10-show-or-filter-in-pivot-table/)
- [Actualiser un tableau croisé dynamique](/cells/fr/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}