---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Découvrez comment trier automatiquement un champ pivot dans un tableau croisé dynamique Excel par libellés, par les totaux généraux d’un champ de données ou par les valeurs d’une ligne ou d’une colonne sélectionnée, et comment récupérer les paramètres de tri automatique avec Aspose.Cells for Java.
keywords: Aspose.Cells, Java, tableau croisé dynamique, tri automatique, PivotField, sortBy, SortOrder, SortSetting, total général, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ pivot conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ pivot à l’aide des méthodes `PivotField.sortBy`, qui correspondent aux options **AutoSort** d’un tableau croisé dynamique Excel :
- `PivotField.sortBy(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` trie les éléments selon les valeurs d’un champ de données. Passez `null` comme valeur de l’argument `cellName` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule située dans une colonne de valeurs ou dans une ligne de valeurs afin de classer les éléments uniquement selon cette colonne ou cette ligne sélectionnée.
- `PivotField.getSortSetting()` récupère la configuration de tri automatique appliquée et la renvoie sous forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` est l’index de base zéro du champ de données dont les valeurs déterminent le classement des éléments : `0` désigne le premier champ de la zone de données et `1` le deuxième. `SortOrder` définit `ASCENDING`, `DESCENDING` et `NATURAL` ; `NATURAL` conserve les éléments dans l’ordre de la source.
Après l’application d’un tri, appelez `PivotTable.calculateData()` afin que la zone affichée du tableau croisé dynamique reflète le nouvel ordre des éléments. La collection `PivotField.getPivotItems()` du champ lui-même conserve l’ordre de la source ; seules les lignes et les colonnes affichées sont réordonnées, ce qui explique pourquoi les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` et `PivotField.getNonAutoSortDefault()` sont dépréciées. Les surcharges à deux arguments `sortBy(SortOrder, int)` et à quatre arguments `sortBy(SortOrder, int, PivotLineType, String)` sont également dépréciées. Utilisez plutôt les méthodes `sortBy` à un argument et à trois arguments avec `PivotField.getSortSetting()`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui affiche les régions dans l’ordre de la source est difficile à parcourir. Le tri alphabétique des libellés du champ de ligne produit un ordre stable et prévisible.
- Un rapport de ventes est plus facile à lire lorsque les meilleures performances apparaissent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données, par ordre décroissant, place le total le plus élevé en tête.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone de colonnes, le classement pertinent concerne souvent une seule ligne, par exemple les chiffres d’un seul trimestre ou d’une seule région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne spécifique plutôt que selon les totaux généraux.
- Un processus qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante via `PivotField.getSortSetting()`, sans appliquer à nouveau un tri.

## **Tri par libellé**
`PivotField.sortBy(SortOrder)` trie les éléments d’un champ pivot selon leurs libellés. Appliqué à un champ de ligne, les libellés des lignes s’affichent dans l’ordre alphabétique croissant après l’appel à `PivotTable.calculateData()`.
Les données d’exemple contiennent trois régions dans un ordre de source non alphabétique : `West`, `East` et `North`. La colonne `sales` constitue le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.getPivotTables().add("=A1:C7", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `region` à la zone de lignes et `sales` à la zone de données.
3. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique existe.
4. Appelez `regionField.sortBy(SortOrder.ASCENDING)` sur le champ de ligne.
5. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés des lignes affichées.
6. Enregistrez le classeur sous le nom `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre de la source `West`, `East`, `North` à l’ordre alphabétique ci-dessous.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si le champ comporte déjà une configuration de tri automatique fondée sur les valeurs, l’appel à `sortBy(SortOrder)` à un argument modifie uniquement le sens de cette configuration ; il ne ramène pas le champ au tri par libellé. Vérifiez `PivotField.getSortSetting().getIsSortByLabels()` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` classe les éléments d’un champ pivot selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `null`, les éléments sont classés selon les totaux généraux du champ de données identifié par `fieldSortedBy`.
Les données d’exemple donnent les totaux régionaux suivants : `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone de lignes et `sales` comme seul champ de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique existe.
3. Appelez `regionField.sortBy(SortOrder.DESCENDING, 0, null)` afin que le champ de données à l’index `0` classe les régions selon leurs totaux généraux.
4. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés des lignes affichées.
5. Enregistrez le classeur sous le nom `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de l’ordre de la source `West`, `East`, `North` au classement ci-dessous.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. Toute cellule de la colonne de valeurs convient pour un champ de ligne, qu’il s’agisse d’une cellule du corps, de la cellule de total général ou de la cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle appartient la cellule ; il en va de même pour une ligne de valeurs lorsqu’un champ de colonne est trié. Les exemples utilisent la cellule de total général. Une cellule située hors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule hors de la zone du tableau croisé dynamique, lève `IllegalArgumentException`.
L’exemple place désormais `quarter` dans la zone de colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` : les en-têtes de trimestre se trouvent donc dans la ligne `3`, les lignes consacrées aux régions occupent les lignes `4` à `6` et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs de `Q2`, ce qui fait de `G7` la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone de lignes, `quarter` dans la zone de colonnes et `sales` dans la zone de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique existe.
3. Appelez `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` pour classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés des lignes affichées.
5. Enregistrez le classeur sous le nom `outputAutoSortBySelectedColumn.xlsx`.
Les valeurs de la colonne `Q2` sont `60` pour `East`, `50` pour `North` et `20` pour `West` ; le tri décroissant produit donc l’ordre ci-dessous.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un champ de colonne se trie de la même manière, à la différence que la cellule sélectionnée identifie une ligne. La colonne de total général est la colonne `H` et la ligne `West` correspond à la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. La ligne `West` contient `Q1` avec `40` et `Q2` avec `20` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtenir les paramètres de tri automatique**
`PivotField.getSortSetting()` renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Les membres de cet objet indiquent comment le champ est trié :
- `getSortType()` renvoie le sens de tri, par exemple `ASCENDING` ou `DESCENDING`. Pour un champ neuf, la valeur renvoyée est `NATURAL`, ce qui conserve les éléments dans l’ordre de la source.
- `isSortByLabels()` renvoie `true` lorsque les éléments sont triés selon leurs libellés.
- `getSortBy()` renvoie l’index de base zéro du champ de données dont les valeurs classent les éléments, ou `-1` lorsque le champ est trié par libellés.
- `getCell()` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou `null` pour les tris par libellé et selon les totaux généraux.
- `getLineTypeSortedBy()` renvoie `GRAND_TOTAL` lorsque les éléments sont classés selon les totaux généraux et `REGULAR` lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellé renvoie également `GRAND_TOTAL` ; c’est donc `getIsSortByLabels()` qui permet de distinguer les modes.
- `isSimpleSort()` renvoie `true` pour un champ neuf et reste `true` après l’application des méthodes `sortBy`.
En Java, les accesseurs renvoient les constantes entières sous-jacentes aux énumérations : `SortOrder.ASCENDING` vaut `0`, `DESCENDING` vaut `1`, `NATURAL` vaut `2`, et `PivotLineType.REGULAR` vaut `0`, `SUBTOTAL` vaut `1`, `GRAND_TOTAL` vaut `2`. Les nombres affichés dans l’exemple ci-dessous correspondent à ces constantes.
La configuration est stockée avec le tableau croisé dynamique et conserve son état lors de l’enregistrement et du rechargement du classeur.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Articles connexes**
- [Regrouper les champs pivot dans le tableau croisé dynamique](/cells/fr/java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/java/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/java/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}