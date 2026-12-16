---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition imbriquée des champs de ligne des tableaux croisés dynamiques dans Aspose.Cells for Node.js via C++ à l’aide des formes hiérarchique, compacte et tabulaire, ainsi que des sous-totaux configurables.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, tableau croisé dynamique, champ de tableau croisé dynamique, showInOutlineForm, showInCompactForm, showSubtotalAtTop, forme hiérarchique, forme compacte, forme tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone de lignes d’un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ interne sont imbriqués sous les éléments du champ externe. Les valeurs par défaut et les résultats présentés sur cette page ont été vérifiés avec Aspose.Cells for Node.js via C++ 26.11.
Aspose.Cells contrôle cette imbrication au moyen de trois propriétés `Boolean` en lecture et en écriture définies sur le `PivotField` externe. Ces propriétés correspondent aux options suivantes sous l’onglet **Disposition et impression** de la boîte de dialogue « Paramètres de champ » d’Excel :
- `showInOutlineForm`: **Afficher les étiquettes d’élément sous forme hiérarchique**
- `showInCompactForm`: **Afficher les étiquettes du champ suivant dans la même colonne (forme compacte)**
- `showSubtotalAtTop`: **Afficher les sous-totaux en haut du groupe**
- **`PivotField.showInOutlineForm`**
  - Il s’agit d’une propriété `Boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un nouveau tableau croisé dynamique.
  - La définir sur `false` désactive la disposition hiérarchique et produit la disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec l’étiquette du champ externe ; cette étiquette n’est pas répétée sur les lignes de détail suivantes, et chaque groupe se termine par une ligne de sous-total distincte, telle que `West Total`.
- **`PivotField.showInCompactForm`**
  - Il s’agit d’une propriété `Boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un nouveau tableau croisé dynamique.
  - Lorsque cette propriété vaut `true`, les étiquettes du champ imbriqué apparaissent dans la même colonne que celles du champ externe.
  - La définir sur `false` attribue au champ imbriqué une colonne qui lui est propre et produit la forme hiérarchique non compacte.
  - La forme compacte est un sous-mode de la disposition hiérarchique. Par conséquent, `showInCompactForm` n’affecte le rendu que tant que `showInOutlineForm` reste défini sur `true`.
- **`PivotField.showSubtotalAtTop`**
  - Il s’agit d’une propriété `Boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un nouveau tableau croisé dynamique.
  - Lorsqu’elle vaut `true`, le sous-total d’un élément externe apparaît sur la ligne de cet élément, en haut de son groupe.
  - La définir sur `false` place le sous-total après les lignes de détail du groupe, sur une ligne distincte portant le nom de l’élément suivi du mot `Total`, telle que `West Total`.

{{% alert color="primary" %}}
Les trois propriétés interagissent. `showInCompactForm` n’affecte le rendu que tant que `showInOutlineForm` vaut `true`, et la disposition tabulaire produite par `showInOutlineForm = false` affiche les lignes de sous-total sous leurs groupes, quelle que soit la valeur de `showSubtotalAtTop`.
{{% /alert %}}

Appliquez ces propriétés au champ de ligne externe, c’est-à-dire au champ dont les éléments contiennent le champ imbriqué. Après avoir modifié une propriété, appelez `pivotTable.calculateData()` afin que la plage du tableau croisé dynamique affichée reflète la nouvelle disposition. Les valeurs des propriétés sont stockées dans la définition du tableau croisé dynamique et sont conservées lors de l’enregistrement et du rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, sans paramètre, pour l’ensemble du tableau croisé dynamique :
- `pivotTable.showInCompactForm()` définit `showInOutlineForm` et `showInCompactForm` sur `true` pour chaque champ de ligne.
- `pivotTable.showInOutlineForm()` définit `showInOutlineForm` sur `true` et `showInCompactForm` sur `false` pour chaque champ de ligne.
- `pivotTable.showInTabularForm()` définit les deux propriétés sur `false` pour chaque champ de ligne.
`showInTabularForm()` est une méthode de `PivotTable`. Pour un seul champ, la disposition tabulaire est obtenue en définissant la propriété `showInOutlineForm` de ce champ sur `false`.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur horizontale :** un rapport comportant plusieurs champs de ligne imbriqués s’élargit en disposition hiérarchique, car chaque champ occupe une colonne. La forme compacte conserve les étiquettes de ligne dans une seule colonne et économise de l’espace horizontal.
- **Production d’une liste tabulaire :** certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par l’étiquette du champ externe et le premier élément interne côte à côte, se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition hiérarchique produit ce résultat.
- **Création de rapports de style comptable :** un rapport comptable peut nécessiter que chaque sous-total suive les lignes de détail de son groupe. La définition de `showSubtotalAtTop` sur `false` déplace chaque sous-total au bas du groupe.

## **Afficher les étiquettes imbriquées dans une colonne distincte**
`PivotField.showInCompactForm` détermine si les étiquettes du champ imbriqué partagent la colonne du champ externe. Un tableau croisé dynamique créé avec Aspose.Cells utilise par défaut la forme compacte.
1. Créez le classeur et le tableau croisé dynamique d’exemple.
2. Ajoutez `region`, puis `quarter`, à la zone de lignes, et `sales` à la zone de données ; appelez ensuite `calculateData()`.
3. Lisez la disposition compacte par défaut dans les cellules affichées.
4. Définissez `showInCompactForm` sur `false` pour `pivotTable.rowFields.get(0)`, puis appelez de nouveau `calculateData()`.
5. Lisez la disposition hiérarchique et enregistrez le classeur sous `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- L’étiquette du trimestre partage la colonne E avec les étiquettes de région, tandis que les valeurs occupent la colonne F.
- La zone affichée du tableau croisé dynamique occupe `E2:F12`.
Après avoir défini `showInCompactForm` sur `false`, les étiquettes imbriquées passent dans leur propre colonne, tandis que la disposition hiérarchique reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les étiquettes imbriquées occupent désormais la colonne F, et les valeurs occupent la colonne G.
- La zone affichée du tableau croisé dynamique occupe désormais `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Désactiver la disposition hiérarchique**
`PivotField.showInOutlineForm` détermine si le champ utilise la disposition hiérarchique. La définir sur `false` désactive cette disposition et produit une disposition tabulaire :
- Le premier élément imbriqué partage une ligne avec l’étiquette du champ externe.
- L’étiquette du champ externe n’est pas répétée sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total distincte.
- `showInCompactForm` n’a aucun effet tant que `showInOutlineForm` vaut `false` ; l’exemple le laisse donc à sa valeur par défaut.
1. Créez à nouveau le même tableau croisé dynamique d’exemple.
2. Définissez `showInOutlineForm` sur `false` pour `pivotTable.rowFields.get(0)` et appelez `calculateData()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` dans `E2`, `quarter` dans `F2` et `Sum of sales` dans `G2`.
Le groupe `West` occupe les lignes 3–5 :
- `E3` contient `West`, `F3` contient `Q1` et `G3` contient `40`.
- `F4` contient `Q2` et `G4` contient `20`. L’étiquette de région est absente de la ligne 4.
- `E5` contient `West Total` et `G5` contient `60`.
Le groupe `East` occupe les lignes 6–8 :
- `E6` contient `East`, `F6` contient `Q1` et `G6` contient `10`.
- `F7` contient `Q2` et `G7` contient `60`.
- `E8` contient `East Total` et `G8` contient `70`.
Le groupe `North` occupe les lignes 9–11 :
- `E9` contient `North`, `F9` contient `Q1` et `G9` contient `30`.
- `F10` contient `Q2` et `G10` contient `50`.
- `E11` contient `North Total` et `G11` contient `80`.
`E12` contient `Grand Total` et `G12` contient `210`. Dans cette disposition, des lignes de sous-total distinctes apparaissent sous leurs groupes, quelle que soit la valeur de `showSubtotalAtTop`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.showSubtotalAtTop` détermine la position du sous-total d’un élément externe. Dans la disposition compacte par défaut, la propriété vaut `true` et le sous-total d’une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque la propriété vaut `false`, la ligne de la région conserve son étiquette, mais ne comporte aucune valeur ; les lignes de détail suivent, puis une ligne distincte, telle que `West Total`, clôt le groupe.
1. Créez le tableau croisé dynamique d’exemple à partir de zéro et appelez `calculateData()`.
2. Imprimez `regionField.showSubtotalAtTop` et lisez `F3` pour afficher la disposition par défaut avec les sous-totaux en haut.
3. Définissez `regionField.showSubtotalAtTop` sur `false` et appelez de nouveau `calculateData()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez à nouveau `rowFields.get(0)` et lisez `showSubtotalAtTop` pour montrer que le paramètre est stocké dans le tableau croisé dynamique.
Avant la modification, la zone du tableau croisé dynamique occupe `E2:F12` :
- `E3` contient `West` et `F3` contient `60`.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `East`.
Après la modification, la zone du tableau croisé dynamique occupe `E2:F15` :
- `E3` contient toujours `West`, mais `F3` est vide.
- `E4` contient `Q1`, avec `40` dans `F4`.
- `E5` contient `Q2`, avec `20` dans `F5`.
- `E6` contient `West Total`, avec `60` dans `F6`.
- Le groupe `East` occupe les lignes 7–10 et se termine par `East Total`, avec la valeur `70` à la ligne 10.
- Le groupe `North` occupe les lignes 11–14 et se termine par `North Total`, avec la valeur `80` à la ligne 14.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone du tableau croisé dynamique augmente de trois lignes, car chacun des trois groupes régionaux reçoit une ligne de sous-total distincte.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **Articles connexes**
- [Trier automatiquement un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/auto-sort-pivot-field/)
- [Trier manuellement un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/manual-sort-pivot-field/)
- [Développer et réduire les éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Grouper les champs de tableau croisé dynamique dans le tableau croisé dynamique](/cells/fr/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}