---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Apprenez à développer ou réduire des éléments de champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, à gérer les détails de tous les éléments d’un champ et à contrôler les boutons de développement et de réduction avec Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, showDrill, isDetailHidden, Python, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone de ligne affiche une structure hiérarchique. Dans une structure qui contient un champ de ligne extérieur `category` et un champ de ligne intérieur `product`, chaque élément de catégorie contient les éléments de produit correspondants en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.isDetailHidden()` et `PivotItem.setDetailHidden()` contrôlent l’état de développement ou de réduction d’un élément de tableau croisé dynamique.
- `PivotField.showAllDetails()` et `PivotField.hideAllDetails()` contrôlent l’état de développement ou de réduction de tous les éléments d’un champ.
- `PivotTable.getShowDrill()` et `PivotTable.setShowDrill()` contrôlent l’affichage des boutons de développement et de réduction `+` et `-` dans la zone des étiquettes de ligne.
L’état des éléments et la visibilité des boutons sont deux notions distinctes. Définir le paramètre d’affichage des boutons de développement et de réduction sur `False` masque ces boutons, mais ne modifie l’état de développement ou de réduction d’aucun élément de tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` et `PivotField.hideAllDetails()` sont des méthodes sans paramètre et doivent être appelées sur l’instance de `PivotField` souhaitée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone de ligne, tels que `category` et `product`, affiche les éléments de `category` au niveau extérieur et leurs éléments de `product` correspondants au niveau intérieur.
- Les structures hiérarchiques volumineuses peuvent devenir difficiles à parcourir. Réduire les éléments sélectionnés produit un rapport axé sur les sous-totaux tout en permettant aux utilisateurs de développer les éléments concernés lorsque nécessaire.
- Aspose.Cells prend en charge le contrôle au niveau de l’élément via `PivotItem.isDetailHidden()` et `PivotItem.setDetailHidden()`, le contrôle portant sur l’ensemble du champ via `PivotField.showAllDetails()` et `PivotField.hideAllDetails()`, ainsi que la visibilité des boutons de développement et de réduction via `PivotTable.getShowDrill()` et `PivotTable.setShowDrill()`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.isDetailHidden()` indique si un élément de tableau croisé dynamique est développé ou réduit, et `PivotItem.setDetailHidden()` met à jour cet état. Passez `True` pour réduire l’élément et masquer les lignes ajoutées par le champ de ligne intérieur. Passez `False` pour développer l’élément et afficher de nouveau ces lignes.
La structure hiérarchique de l’exemple utilise `category` comme champ de ligne extérieur et `product` comme champ de ligne intérieur. Récupérez l’élément `fruit` via la `PivotItemCollection`, par exemple `field.getPivotItems().get("fruit")`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique de l’exemple avec `sheet.getPivotTables().add("=A1:C6", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `category` à la zone de ligne en premier, puis `product` à la zone de ligne. Ajoutez `amount` à la zone de données.
3. Obtenez l’objet `PivotField` correspondant à `category` dans la collection des champs de ligne de l’objet `PivotTable`.
4. Appelez `field.getPivotItems().get("fruit").setDetailHidden(True)` pour réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.calculateData()` pour actualiser la disposition affichée du tableau croisé dynamique.
6. Appelez à nouveau `field.getPivotItems().get("fruit").isDetailHidden()` et vérifiez que sa valeur est `True`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, appelez `field.getPivotItems().get("fruit").setDetailHidden(False)`, puis appelez à nouveau `pivotTable.calculateData()`.
La disposition attendue avant de réduire `fruit` est la suivante :
- `fruit` affiche un sous-total de `105` et présente `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` affiche un sous-total de `60` et présente `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` est égal à `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes enfants de `fruit` sont masquées, et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, tandis que `carrot` affiche `20` et `potato` affiche `40`.
- `Grand Total` reste égal à `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.hideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.showAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Les deux méthodes ne prennent aucun argument.
Appliquez l’opération au champ de ligne extérieur `category` afin d’affecter les détails du champ de ligne intérieur `product` situés sous chaque catégorie. Appelez `pivotTable.calculateData()` après chaque opération pour actualiser la disposition affichée.
Utilisez la séquence suivante pour contrôler un champ complet :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone de ligne dans cet ordre et `amount` dans la zone de données.
2. Obtenez l’objet `PivotField` correspondant à `category` dans la collection des champs de ligne.
3. Appelez `categoryField.hideAllDetails()` sans argument.
4. Appelez `pivotTable.calculateData()`.
5. Confirmez que les lignes `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` sont les seules affichées.
6. Appelez `categoryField.showAllDetails()` sans argument.
7. Appelez à nouveau `pivotTable.calculateData()`.
8. Confirmez que la structure hiérarchique complète est rétablie.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique rétablie contient `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable` expose le paramètre d’affichage des boutons de développement et de réduction sous la forme d’une simple valeur booléenne via `getShowDrill()` et `setShowDrill()`, avec une valeur par défaut de `True`. Il correspond à l’option Excel **Afficher les boutons de développement/réduction** dans **Options du tableau croisé dynamique**.
Appelez `pivotTable.setShowDrill(False)` pour masquer les boutons de développement et de réduction `+` et `-` à côté des étiquettes de ligne. Le paramètre est stocké dans la définition du tableau croisé dynamique en tant qu’attribut `showDrill` et est conservé lors de l’enregistrement puis du rechargement du classeur.
Le paramètre d’affichage des boutons contrôle uniquement leur visibilité. Il ne modifie pas l’état de développement ou de réduction des éléments de tableau croisé dynamique. Ne le confondez pas avec `PivotTable.getEnableDrilldown()` et `PivotTable.setEnableDrilldown()`, qui contrôlent l’accès aux lignes source par double-clic plutôt que l’affichage des commandes de développement et de réduction de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone de ligne dans cet ordre et `amount` dans la zone de données.
2. Confirmez que `pivotTable.getShowDrill()` renvoie `True` pour le nouveau tableau croisé dynamique.
3. Appelez `pivotTable.setShowDrill(False)` sans modifier le paramètre d’accès aux lignes source exposé par `getEnableDrilldown()` et `setEnableDrilldown()`.
4. Appelez `pivotTable.calculateData()` pour actualiser la disposition du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré, inspectez le premier objet `PivotTable` de sa première feuille de calcul et vérifiez que `pivotTable.getShowDrill()` renvoie toujours `False`.
Les boutons `+` et `-` n’apparaissent plus à côté des étiquettes de ligne. Les éléments de tableau croisé dynamique conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, sa structure hiérarchique, développée par défaut, le reste.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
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
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-java/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/python-java/top-10-show-or-filter-in-pivot-table/)
- [Actualiser le tableau croisé dynamique](/cells/fr/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}