---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Découvrez comment trier automatiquement un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel par libellés, par les totaux généraux d’un champ de données ou par les valeurs d’une ligne ou d’une colonne sélectionnée, et comment lire les paramètres de tri automatique à l’aide d’Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Python via Java, tableau croisé dynamique, tri automatique, PivotField, sortBy, SortOrderType, getSortSetting, total général, Python, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `PivotField.sortBy`, qui correspondent aux options **AutoSort** d’un `PivotTable` Excel :
- `PivotField.sortBy(SortOrderType)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` trie les éléments selon les valeurs d’un champ de données. Passez `None` à l’argument `cellName` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule à l’intérieur d’une colonne de valeurs ou d’une ligne de valeurs pour classer les éléments uniquement selon cette colonne ou cette ligne sélectionnée.
- `PivotField.getSortSetting()` permet de lire la configuration de tri automatique appliquée sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` correspond à l’index, à partir de zéro, du champ de données dont les valeurs déterminent le classement des éléments : `0` désigne le premier champ de la zone de données et `1`, le deuxième. `SortOrderType` fournit les valeurs `ASCENDING`, `DESCENDING` et `NATURAL`, où `NATURAL` conserve les éléments dans l’ordre de la source.
Après l’application d’un tri, appelez `PivotTable.calculateData()` afin que la zone du tableau croisé dynamique affichée reflète le nouvel ordre des éléments. La collection `PivotField.getPivotItems()` du champ conserve l’ordre de la source ; seules les lignes et les colonnes affichées sont réordonnées, ce qui explique que les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` et `PivotField.getNonAutoSortDefault()` sont obsolètes. La surcharge `sortBy(SortOrderType, int)` à deux arguments et la surcharge `sortBy(SortOrderType, int, PivotLineType, String)` à quatre arguments sont également obsolètes. Utilisez plutôt les méthodes `sortBy` à un argument et à trois arguments, conjointement avec `PivotField.getSortSetting()`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui présente les régions dans l’ordre de la source est difficile à parcourir. Le tri alphabétique du champ de ligne par libellé produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les meilleures performances apparaissent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données, par ordre décroissant, place le total le plus élevé en tête.
- Lorsqu’un `PivotTable` place un champ dans la zone de colonnes, le classement pertinent concerne souvent une seule ligne, comme les chiffres d’un trimestre ou d’une région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne spécifique plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante via `PivotField.getSortSetting()` sans réappliquer un tri.

## **Tri par libellé**
`PivotField.sortBy(SortOrderType)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Lorsqu’elle est appliquée à un champ de ligne, les libellés de ligne apparaissent par ordre alphabétique croissant après l’appel à `PivotTable.calculateData()`.
Les données d’exemple contiennent trois régions dont l’ordre dans la source n’est pas alphabétique : `West`, `East` et `North`. La colonne `sales` est le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.getPivotTables().add("=A1:C7", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez `region` à la zone de lignes et `sales` à la zone de données.
3. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique soit calculé.
4. Appelez `regionField.sortBy(SortOrderType.ASCENDING)` sur le champ de ligne.
5. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre source `West`, `East`, `North` à l’ordre alphabétique ci-dessous.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Si le champ comporte déjà une configuration de tri automatique fondée sur les valeurs, l’appel `sortBy(SortOrderType)` ne modifie que le sens de cette configuration ; il ne ramène pas le champ au tri par libellé. Vérifiez `PivotField.getSortSetting().isSortByLabels()` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `None`, les éléments sont classés selon les totaux généraux du champ de données identifié par `fieldSortedBy`.
Les données d’exemple produisent les totaux régionaux suivants : `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple, avec `region` dans la zone de lignes et `sales` comme seul champ de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique soit calculé.
3. Appelez `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` afin que le champ de données à l’index `0` classe les régions selon leurs totaux généraux.
4. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de l’ordre `West`, `East`, `North` au classement ci-dessous.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule à l’intérieur de cette colonne ou de cette ligne. Pour un champ de ligne, n’importe quelle cellule de la colonne de valeurs convient, qu’il s’agisse d’une cellule du corps, de la cellule des totaux généraux ou de la cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle la cellule appartient ; il en va de même pour une ligne de valeurs d’un champ de colonne. Les exemples utilisent la cellule des totaux généraux. Une cellule située en dehors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule hors de la zone du tableau croisé dynamique, lève une `IllegalArgumentException`.
Dans cet exemple, `quarter` est placé dans la zone de colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc sur la ligne `3`, les lignes de région occupent les lignes `4` à `6` et la ligne des totaux généraux est la ligne `7`. La colonne `G` contient les valeurs de `Q2`, ce qui fait de `G7` la cellule des totaux généraux de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone de lignes, `quarter` dans la zone de colonnes et `sales` dans la zone de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique soit calculé.
3. Appelez `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` afin de classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Pour la colonne `Q2`, les valeurs sont `60` pour `East`, `50` pour `North` et `20` pour `West` ; un tri décroissant produit donc l’ordre ci-dessous.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Un champ de colonne se trie de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne des totaux généraux est la colonne `H`, et la ligne `West` correspond à la ligne `4` ; `H4` est donc la cellule des totaux généraux de la ligne `West`. La ligne `West` contient une valeur de `40` pour `Q1` et de `20` pour `Q2` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Obtenir les paramètres de tri automatique**
`PivotField.getSortSetting()` renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses membres indiquent comment le champ est trié :
- `getSortType()` renvoie le sens de tri `SortOrderType`, par exemple `ASCENDING` ou `DESCENDING`. Un champ nouvellement créé indique `NATURAL`, ce qui conserve les éléments dans l’ordre de la source.
- `isSortByLabels()` renvoie `True` lorsque les éléments sont triés selon leurs libellés.
- `getSortBy()` renvoie l’index, à partir de zéro, du champ de données dont les valeurs classent les éléments, ou `-1` lorsque le champ est trié par libellés.
- `getCell()` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou `None` pour les tris par libellés et les tris selon les totaux généraux.
- `getLineTypeSortedBy()` renvoie `PivotLineType.GRAND_TOTAL` lorsque les éléments sont classés selon les totaux généraux et `PivotLineType.REGULAR` lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellés indique également `PivotLineType.GRAND_TOTAL` ; c’est donc `isSortByLabels()` qui permet de distinguer les modes.
- `isSimpleSort()` renvoie `True` pour un champ nouvellement créé et continue de renvoyer `True` après l’application des méthodes `sortBy`.
La configuration est stockée avec le `PivotTable` et reste disponible après l’enregistrement et le rechargement du classeur.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-java/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/python-java/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}