---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Découvrez comment trier automatiquement un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel par libellé, selon les totaux généraux d’un champ de données ou selon les valeurs d’une ligne ou d’une colonne sélectionnée, et comment relire les paramètres de tri automatique avec Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, tableau croisé dynamique, tri automatique, PivotField, sort_by, SortOrder, sort_setting, total général, Python, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/python-net/auto-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `PivotField.sort_by`, qui correspondent aux options **AutoSort** des tableaux croisés dynamiques Excel :
- `PivotField.sort_by(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` trie les éléments selon les valeurs d’un champ de données. Transmettez `None` à l’argument `cell_name` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule située dans une colonne de valeurs ou dans une ligne de valeurs pour les classer uniquement selon la colonne ou la ligne sélectionnée.
- `PivotField.sort_setting` permet de lire la configuration de tri automatique appliquée sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `field_sorted_by` est l’index, à base zéro, du champ de données dont les valeurs servent à classer les éléments. Ainsi, `0` désigne le premier champ de la zone de données et `1`, le deuxième. `SortOrder` définit `ASCENDING`, `DESCENDING` et `NATURAL`, où `NATURAL` conserve les éléments dans l’ordre de la source.
Après avoir appliqué le tri, appelez `pivot_table.calculate_data()` afin que la zone affichée du tableau croisé dynamique reflète le nouvel ordre des éléments. La collection `pivot_field.pivot_items` du champ lui-même conserve l’ordre de la source ; seules les lignes et les colonnes affichées sont réordonnées, si bien que les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.is_auto_sort`, `PivotField.is_ascend_sort`, `PivotField.auto_sort_field` et `PivotField.non_auto_sort_default` sont obsolètes. La surcharge `sort_by(SortOrder, int)` à deux arguments et la surcharge `sort_by(SortOrder, int, PivotLineType, str)` à quatre arguments sont également obsolètes. Utilisez plutôt les méthodes `sort_by` à un et trois arguments avec `PivotField.sort_setting`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui présente les régions dans l’ordre de la source est difficile à parcourir. Le tri alphabétique par libellé d’un champ de ligne produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les meilleures performances apparaissent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données, par ordre décroissant, place le total général le plus élevé en tête.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone des colonnes, le classement pertinent concerne souvent une seule ligne, par exemple les valeurs d’un trimestre ou d’une région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne plutôt que selon les totaux généraux.
- Un processus qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante via `PivotField.sort_setting` sans réappliquer aucun tri.

## **Tri par libellé**
`PivotField.sort_by(SortOrder)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Appliqué à un champ de ligne, les libellés de ligne apparaissent dans l’ordre alphabétique croissant après l’appel à `pivot_table.calculate_data()`.
Les données d’exemple contiennent trois régions dont l’ordre de la source n’est pas alphabétique : `West`, `East` et `North`. La colonne `sales` est le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.pivot_tables.add("=A1:C7", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `region` à la zone des lignes et `sales` à la zone des données.
3. Appelez une première fois `pivot_table.calculate_data()` afin que le corps du tableau croisé dynamique soit calculé.
4. Appelez `region_field.sort_by(SortOrder.ASCENDING)` sur le champ de ligne.
5. Appelez de nouveau `pivot_table.calculate_data()`, puis lisez les libellés de ligne affichés.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre de la source `West`, `East`, `North` à l’ordre alphabétique ci-dessous.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(ac.SortOrder.ASCENDING)
pivot_table.calculate_data()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.table_range1
labels = ""
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
```

{{% alert color="primary" %}}
Si le champ comporte déjà une configuration de tri automatique fondée sur les valeurs, l’appel à `sort_by(SortOrder)` à un argument ne modifie que la direction de cette configuration ; il ne ramène pas le champ en mode de tri par libellé. Vérifiez `PivotField.sort_setting.is_sort_by_labels` pour confirmer le mode de tri actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.sort_by(SortOrder sort_type, int field_sorted_by, str cell_name)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cell_name` vaut `None`, les éléments sont classés selon les totaux généraux du champ de données identifié par `field_sorted_by`.
Les données d’exemple donnent les totaux par région suivants : `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone des lignes et `sales` comme unique champ de données.
2. Appelez une première fois `pivot_table.calculate_data()` afin que le corps du tableau croisé dynamique soit calculé.
3. Appelez `region_field.sort_by(SortOrder.DESCENDING, 0, None)` pour classer les régions selon leurs totaux généraux à l’aide du champ de données situé à l’index `0`.
4. Appelez de nouveau `pivot_table.calculate_data()`, puis lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de `West`, `East`, `North` à l’ordre ci-dessous.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# field_sorted_by 0 is the first data field; cell_name None ranks by grand totals.
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
# North totals 80, East totals 70, and West totals 60.
labels = ""
for row in range(
    pivot_table.table_range1.start_row + 1,
    pivot_table.table_range1.end_row,
):
    labels += (
        worksheet.cells.get(
            row, pivot_table.table_range1.start_column
        ).string_value
        + " "
    )
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cell_name` désigne une cellule située dans cette colonne ou cette ligne. Toute cellule de la colonne de valeurs convient pour un champ de ligne, qu’il s’agisse d’une cellule du corps, de la cellule de total général ou de la cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle la cellule appartient ; le même principe s’applique à une ligne de valeurs pour un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située en dehors des colonnes de valeurs, telle qu’une cellule contenant un libellé de ligne ou une cellule située hors de la zone du tableau croisé dynamique, lève `ArgumentOutOfRangeException`.
L’exemple place désormais `quarter` dans la zone des colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc dans la ligne `3`, les lignes consacrées aux régions occupent les lignes `4` à `6` et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs de `Q2` ; `G7` est donc la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone des lignes, `quarter` dans la zone des colonnes et `sales` dans la zone des données.
2. Appelez une première fois `pivot_table.calculate_data()` afin que le corps du tableau croisé dynamique soit calculé.
3. Appelez `region_field.sort_by(SortOrder.DESCENDING, 0, "G7")` pour classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez de nouveau `pivot_table.calculate_data()`, puis lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Dans la colonne `Q2`, les valeurs sont `60` pour `East`, `50` pour `North` et `20` pour `West`. Un tri décroissant produit donc l’ordre ci-dessous.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sort_by(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculate_data()
# East has 60, North has 50, and West has 20 in the Q2 column.
labels = ""
for row in range(pivot_table.table_range1.start_row + 2,
                 pivot_table.table_range1.end_row):
    labels += worksheet.cells.get(
        row, pivot_table.table_range1.start_column
    ).string_value + " "
print(labels.strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
```

Le tri d’un champ de colonne s’effectue de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne du total général est la colonne `H` et la ligne `West` est la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. La ligne `West` présente `Q1` avec `40` et `Q2` avec `20` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.COLUMN, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
quarter_field = pivot_table.column_fields[0]
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sort_by(ac.SortOrder.DESCENDING, 0, "H4")
pivot_table.calculate_data()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.table_range1.start_row + 1
for col in range(
    pivot_table.table_range1.start_column + 1,
    pivot_table.table_range1.end_column + 1
):
    headers += worksheet.cells.get(header_row, col).string_value + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
```

## **Obtenir les paramètres de tri automatique**
`PivotField.sort_setting` renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses membres indiquent comment le champ trie ses éléments :
- `sort_type` renvoie la direction de tri sous forme de valeur `SortOrder`, par exemple `SortOrder.ASCENDING` ou `SortOrder.DESCENDING`. Un nouveau champ renvoie `SortOrder.NATURAL`, qui conserve les éléments dans leur ordre de la source.
- `is_sort_by_labels` renvoie `True` lorsque les éléments sont triés selon leurs libellés.
- `sort_by` renvoie l’index, à base zéro, du champ de données dont les valeurs servent à classer les éléments, ou `-1` lorsque le champ est trié par libellé.
- `cell` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou `None` pour les tris par libellé et les tris selon les totaux généraux.
- `line_type_sorted_by` renvoie `PivotLineType.GRAND_TOTAL` lorsque les éléments sont classés selon les totaux généraux et `PivotLineType.REGULAR` lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellé renvoie également `PivotLineType.GRAND_TOTAL` ; c’est donc `is_sort_by_labels` qui distingue les modes.
- `is_simple_sort` renvoie `True` pour un nouveau champ et reste `True` après l’application des méthodes `sort_by`.
Lorsqu’ils sont affichés, les membres de type énumération renvoient leurs valeurs entières : `SortOrder.ASCENDING` vaut `0`, `SortOrder.DESCENDING` vaut `1`, `SortOrder.NATURAL` vaut `2`, `PivotLineType.REGULAR` vaut `0`, `PivotLineType.SUBTOTAL` vaut `1` et `PivotLineType.GRAND_TOTAL` vaut `2`. Les nombres affichés dans l’exemple ci-dessous correspondent à ces constantes.
La configuration est stockée avec le tableau croisé dynamique et est conservée lors de l’enregistrement et du rechargement du classeur.

```python
import aspose.cells as ac
from aspose.cells import SortOrder
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.sort_by(SortOrder.DESCENDING, 0, None)
pivot_table.calculate_data()
setting = region_field.sort_setting
print(setting.sort_type)  # This prints: 1
print(setting.is_sort_by_labels)  # This prints: False
print(setting.sort_by)  # This prints: 0
print(setting.cell == None)  # This prints: True
print(setting.line_type_sorted_by)  # This prints: 2
print(setting.is_simple_sort)  # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = ac.Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = reloaded_workbook.worksheets[0].pivot_tables[0].row_fields[0].sort_setting
print(reloaded_setting.sort_type)  # This prints: 1
```

## **Articles connexes**
- [Regrouper les champs du tableau croisé dynamique](/cells/fr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-net/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/python-net/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}