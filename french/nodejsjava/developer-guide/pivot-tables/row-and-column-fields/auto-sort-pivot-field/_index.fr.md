---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Découvrez comment trier automatiquement un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel par libellés, par totaux généraux d’un champ de données ou par les valeurs d’une ligne ou d’une colonne sélectionnée, et comment récupérer les paramètres de tri automatique avec Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, tableau croisé dynamique, tri automatique, PivotField, sortBy, SortOrder, getSortSetting, total général, JavaScript, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `PivotField.sortBy`, qui correspondent aux options **AutoSort** d’un tableau croisé dynamique Excel :
- `PivotField.sortBy(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` trie les éléments selon les valeurs d’un champ de données. Passez `null` comme valeur de l’argument `cellName` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule située dans une colonne de valeurs ou dans une ligne de valeurs afin de classer les éléments uniquement selon cette colonne ou cette ligne sélectionnée.
- `PivotField.getSortSetting()` permet de lire la configuration de tri automatique appliquée au champ et la renvoie sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` est l’index de base zéro du champ de données dont les valeurs classent les éléments. Ainsi, `0` correspond au premier champ de la zone de données et `1` au second. `SortOrder` définit les valeurs `ASCENDING`, `DESCENDING` et `NATURAL`, où `NATURAL` conserve les éléments dans l’ordre de la source.
Après avoir appliqué un tri, appelez `pivotTable.calculateData()` afin que la zone affichée du tableau croisé dynamique reflète le nouvel ordre des éléments. La collection `getPivotItems()` du champ conserve l’ordre de la source ; seul l’ordre des lignes et des colonnes affichées est modifié. C’est pourquoi les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` et `PivotField.getNonAutoSortDefault()` sont obsolètes. La surcharge `sortBy(SortOrder, int)` à deux arguments et la surcharge `sortBy(SortOrder, int, PivotLineType, String)` à quatre arguments sont également obsolètes. Utilisez plutôt les méthodes `sortBy` à un argument et à trois arguments, ainsi que `PivotField.getSortSetting()`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui liste les régions dans l’ordre de la source est difficile à parcourir. Le tri alphabétique des libellés du champ de ligne produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les meilleurs résultats apparaissent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données, par ordre décroissant, place le total le plus élevé en tête.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone de colonnes, le classement pertinent porte souvent sur une seule ligne, par exemple les chiffres correspondant à un trimestre ou à une région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments en fonction des valeurs de cette ligne ou de cette colonne plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante via `PivotField.getSortSetting()` sans avoir à réappliquer un tri.

## **Tri par libellé**
`PivotField.sortBy(SortOrder)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Lorsqu’il est appliqué à un champ de ligne, les libellés de ligne s’affichent par ordre alphabétique croissant après l’appel à `pivotTable.calculateData()`.
Les données d’exemple comportent trois régions dans un ordre initial non alphabétique : `West`, `East` et `North`. La colonne `sales` est le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.getPivotTables().add("=A1:C7", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez `region` à la zone de lignes et `sales` à la zone de données.
3. Appelez une seule fois `pivotTable.calculateData()` afin de générer le corps du tableau croisé dynamique.
4. Appelez `regionField.sortBy(SortOrder.ASCENDING)` appliqué au champ de ligne.
5. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
L’ordre des lignes affichées passe de `West`, `East`, `North` à l’ordre alphabétique ci-dessous.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si le champ porte déjà une configuration de tri automatique fondée sur les valeurs, l’appel `sortBy(SortOrder)` à un argument modifie uniquement la direction de cette configuration ; il ne rétablit pas le tri par libellé pour ce champ. Vérifiez `PivotField.getSortSetting().getIsSortByLabels()` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `null`, les éléments sont classés selon les totaux généraux du champ de données identifié par `fieldSortedBy`.
Pour les données d’exemple, les totaux par région sont `West` : `60`, `East` : `70` et `North` : `80`. Un tri par ordre décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne par totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone de lignes et `sales` comme seul champ de données.
2. Appelez une seule fois `pivotTable.calculateData()` afin de générer le corps du tableau croisé dynamique.
3. Appelez `regionField.sortBy(SortOrder.DESCENDING, 0, null)` afin de classer les régions selon les totaux généraux du champ de données situé à l’index `0`.
4. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
L’ordre des lignes affichées passe de `West`, `East`, `North` au classement ci-dessous.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. Pour un champ de ligne, toute cellule de la colonne de valeurs convient, qu’il s’agisse d’une cellule du corps, de la cellule de total général ou de la cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle appartient la cellule. La même règle s’applique à une ligne de valeurs pour un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située en dehors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule hors de la zone du tableau croisé dynamique, déclenche une `IllegalArgumentException`.
L’exemple place désormais `quarter` dans la zone de colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc dans la ligne `3`, les lignes correspondant aux régions occupent les lignes `4` à `6`, et la ligne de total général correspond à la ligne `7`. La colonne `G` contient les valeurs de `Q2` ; `G7` est donc la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone de lignes, `quarter` dans la zone de colonnes et `sales` dans la zone de données.
2. Appelez une seule fois `pivotTable.calculateData()` afin de générer le corps du tableau croisé dynamique.
3. Appelez `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` afin de classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Pour `Q2`, les valeurs sont `East` : `60`, `North` : `50` et `West` : `20`. Un tri par ordre décroissant produit donc l’ordre ci-dessous.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un champ de colonne se trie de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne de total général est la colonne `H` et la ligne `West` figure à la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. Pour la ligne `West`, les valeurs sont `Q1` : `40` et `Q2` : `20` ; un tri par ordre décroissant selon cette ligne place donc `Q1` avant `Q2`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtenir les paramètres de tri automatique**
`PivotField.getSortSetting()` renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses méthodes indiquent le mode de tri appliqué au champ :
- `getSortType()` renvoie le sens de tri : `0` pour `SortOrder.ASCENDING`, `1` pour `SortOrder.DESCENDING` et `2` pour `SortOrder.NATURAL`, qui conserve les éléments dans l’ordre de la source. Un nouveau champ renvoie `2`.
- `isSortByLabels()` renvoie `true` lorsque les éléments sont triés selon leurs libellés.
- `getSortBy()` renvoie l’index de base zéro du champ de données dont les valeurs classent les éléments, ou `-1` lorsque le champ est trié par libellé.
- `getCell()` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou `null` pour un tri par libellé ou par totaux généraux.
- `getLineTypeSortedBy()` renvoie `2` (`PivotLineType.GRAND_TOTAL`) lorsque les éléments sont classés selon les totaux généraux et `0` (`PivotLineType.REGULAR`) lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellé renvoie également `2` ; c’est donc `isSortByLabels()` qui permet de distinguer les modes.
- `isSimpleSort()` renvoie `true` pour un nouveau champ et reste `true` après l’application des méthodes `sortBy`.
La configuration est stockée avec le tableau croisé dynamique et est conservée lorsque le classeur est enregistré puis rechargé.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}