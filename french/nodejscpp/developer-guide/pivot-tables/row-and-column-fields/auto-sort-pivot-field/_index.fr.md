---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Découvrez comment trier automatiquement un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel par libellés, par totaux généraux d’un champ de données ou par valeurs d’une ligne ou d’une colonne sélectionnée, et comment relire les paramètres de tri automatique avec Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, tableau croisé dynamique, tri automatique, PivotField, sortBy, SortOrder, PivotFieldSortSetting, total général, JavaScript, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans leur ordre d’origine. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `PivotField.sortBy`, qui correspondent aux options **AutoSort** d’un `PivotTable` Excel :
- `PivotField.sortBy(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` trie les éléments selon les valeurs d’un champ de données. Passez `null` comme argument `cellName` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule située dans une colonne ou une ligne de valeurs pour classer les éléments uniquement selon la colonne ou la ligne sélectionnée.
- `PivotField.getSortSetting()` récupère la configuration de tri automatique appliquée sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` est l’index de base zéro du champ de données dont les valeurs classent les éléments : `0` désigne le premier champ de la zone de données et `1`, le deuxième. `SortOrder` fournit `Ascending`, `Descending` et `Natural`, où `Natural` conserve les éléments dans leur ordre d’origine.
Après l’application d’un tri, appelez `pivotTable.calculateData()` afin que la zone affichée du `PivotTable` reflète le nouvel ordre des éléments. La collection `pivotField.getPivotItems()` du champ lui-même conserve l’ordre d’origine ; seules les lignes et les colonnes affichées sont réordonnées. C’est pourquoi les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField` et `PivotField.nonAutoSortDefault` sont obsolètes. Les surcharges à deux arguments `sortBy(SortOrder, number)` et à quatre arguments `sortBy(SortOrder, number, PivotLineType, string)` sont également obsolètes. Utilisez plutôt les méthodes `sortBy` à un argument et à trois arguments avec `PivotField.getSortSetting()`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui affiche les régions dans leur ordre d’origine est difficile à analyser. Le tri alphabétique du champ de ligne par libellé produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les principaux contributeurs arrivent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données dans l’ordre décroissant place le total le plus élevé en tête.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone des colonnes, le classement pertinent concerne souvent une seule ligne, par exemple les chiffres d’un seul trimestre ou d’une seule région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante via `PivotField.getSortSetting()` sans avoir à réappliquer un tri.

## **Tri par libellé**
`PivotField.sortBy(SortOrder)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Appliqué à un champ de ligne, les libellés de ligne s’affichent dans l’ordre alphabétique croissant après l’appel à `pivotTable.calculateData()`.
Les données d’exemple contiennent trois régions dans un ordre d’origine non alphabétique : `West`, `East` et `North`. La colonne `sales` est l’unique champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.getPivotTables().add("=A1:C7", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `region` à la zone de ligne et `sales` à la zone de données.
3. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique existe.
4. Appelez `regionField.sortBy(SortOrder.Ascending)` sur le champ de ligne.
5. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre d’origine `West`, `East`, `North` à l’ordre alphabétique illustré ci-dessous.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si le champ possède déjà une configuration de tri automatique fondée sur les valeurs, l’appel `sortBy(SortOrder)` avec un seul argument ne modifie que la direction de cette configuration ; il ne rétablit pas le tri par libellé du champ. Vérifiez `PivotField.getSortSetting().getIsSortByLabels()` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `null`, les éléments sont classés selon les totaux généraux du champ de données identifié par `fieldSortedBy`.
Les données d’exemple produisent les totaux régionaux `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone de ligne et `sales` comme unique champ de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique existe.
3. Appelez `regionField.sortBy(SortOrder.Descending, 0, null)` afin que les régions soient classées selon les totaux généraux du champ de données à l’index `0`.
4. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de l’ordre d’origine `West`, `East`, `North` au classement ci-dessous.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. Pour un champ de ligne, toute cellule de la colonne de valeurs convient, qu’il s’agisse d’une cellule du corps, de la cellule de total général ou de la cellule d’en-tête de colonne, car Aspose.Cells résout la cellule vers sa colonne ; il en va de même pour une ligne de valeurs avec un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située hors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule hors de la zone du tableau croisé dynamique, provoque une erreur hors limites.
L’exemple place désormais `quarter` dans la zone des colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc sur la ligne `3`, les lignes de région occupent les lignes `4` à `6` et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs `Q2`, ce qui fait de `G7` la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone de ligne, `quarter` dans la zone des colonnes et `sales` dans la zone de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique existe.
3. Appelez `regionField.sortBy(SortOrder.Descending, 0, "G7")` afin de classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez de nouveau `pivotTable.calculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Les valeurs `Q2` sont `East` avec `60`, `North` avec `50` et `West` avec `20` ; un tri décroissant produit donc l’ordre ci-dessous.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Le tri d’un champ placé dans la zone des colonnes s’effectue de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne de total général est la colonne `H` et la ligne `West` est la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. La ligne `West` contient `Q1` avec `40` et `Q2` avec `20` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtenir les paramètres de tri automatique**
La propriété `sortSetting` d’un champ de tableau croisé dynamique, également exposée par la méthode `getSortSetting()`, renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses membres indiquent comment le champ est trié :
- `sortType` renvoie la direction du tri : `0` pour `Ascending`, `1` pour `Descending` et `2` pour `Natural`, qui conserve les éléments dans leur ordre d’origine. Un nouveau champ renvoie `2`.
- `isSortByLabels` renvoie `true` lorsque les éléments sont triés selon leurs libellés.
- `sortBy` renvoie l’index de base zéro du champ de données dont les valeurs classent les éléments, ou `-1` lorsque le champ est trié par libellés.
- `cell` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou une chaîne vide (`""`) pour un tri par libellés et un tri selon les totaux généraux. C’est pourquoi le test `cell == null` ci-dessous affiche `false`.
- `lineTypeSortedBy` renvoie `2` (`GrandTotal`) lorsque les éléments sont classés selon les totaux généraux et `0` (`Regular`) lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellés renvoie également `2` ; c’est donc `isSortByLabels` qui permet de distinguer les modes.
- `isSimpleSort` renvoie `true` pour un nouveau champ et reste `true` après l’application des méthodes `sortBy`.
La configuration est stockée avec le `PivotTable` et reste présente après l’enregistrement et le rechargement du classeur.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}