---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition des champs imbriqués dans la zone des lignes d’un tableau croisé dynamique avec Aspose.Cells for Node.js via Java, à l’aide des modes plan, compact et tabulaire et de sous-totaux configurables.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, tableau croisé dynamique, champ de tableau croisé dynamique, showInOutlineForm, showInCompactForm, showSubtotalAtTop, mode plan, mode compact, mode tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone des lignes d’un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ imbriqué sont placés sous ceux du champ externe. Les valeurs par défaut et les résultats de rendu présentés sur cette page ont été vérifiés avec Aspose.Cells for Node.js via Java 26.11.
Aspose.Cells contrôle cet imbriquement au moyen de trois paramètres `Boolean` accessibles en lecture et en écriture sur le `PivotField` externe, exposés par des accesseurs JavaBean. Ces paramètres correspondent aux options suivantes de l’onglet Disposition et impression de la boîte de dialogue Paramètres des champs dans Excel :
- Disposition en mode plan (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`) : **Afficher les libellés d’élément en mode plan**
- Mode compact (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`) : **Afficher les libellés du champ suivant dans la même colonne (mode compact)**
- Position des sous-totaux (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`) : **Afficher les sous-totaux en haut du groupe**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Il s’agit d’un paramètre `Boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - La valeur `false` désactive la disposition en mode plan et produit la disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec le libellé externe ; ce libellé n’est pas répété sur les lignes de détail suivantes et chaque groupe se termine par une ligne de sous-total distincte, comme `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Il s’agit d’un paramètre `Boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque sa valeur est `true`, les libellés du champ imbriqué s’affichent dans la même colonne que ceux du champ externe.
  - La valeur `false` attribue au champ imbriqué une colonne qui lui est propre et produit le mode plan non compact.
  - Le mode compact est un sous-mode de la disposition en mode plan. Par conséquent, `setShowInCompactForm(Boolean)` n’affecte que le rendu tant que `getShowInOutlineForm()` renvoie `true`.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Il s’agit d’un paramètre `Boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque sa valeur est `true`, le sous-total d’un élément externe s’affiche sur la ligne de cet élément, en haut de son groupe.
  - La valeur `false` place le sous-total après les lignes de détail du groupe, sur une ligne distincte dont le libellé est le nom de l’élément suivi du mot `Total`, comme `West Total`.

{{% alert color="primary" %}}
Les trois paramètres interagissent. `setShowInCompactForm(Boolean)` n’affecte le rendu que tant que `getShowInOutlineForm()` renvoie `true`, et la disposition tabulaire produite par `setShowInOutlineForm(false)` place les lignes de sous-total sous leurs groupes, quelle que soit la valeur renvoyée par `getShowSubtotalAtTop()`.
{{% /alert %}}

Appliquez ces paramètres au champ de ligne externe, c’est-à-dire au champ dont les éléments contiennent le champ imbriqué. Après avoir modifié un paramètre, appelez `pivotTable.calculateData()` afin que la plage affichée du tableau croisé dynamique reflète la nouvelle disposition. Les valeurs des paramètres sont stockées dans la définition du tableau croisé dynamique et sont conservées lors de l’enregistrement et du rechargement du classeur.
Aspose.Cells fournit également les méthodes sans paramètre suivantes, qui s’appliquent à l’ensemble du tableau :
- `PivotTable.showInCompactForm()` active le mode plan et le mode compact pour tous les champs de ligne.
- `PivotTable.showInOutlineForm()` active le mode plan et désactive le mode compact pour tous les champs de ligne.
- `PivotTable.showInTabularForm()` désactive les deux modes pour tous les champs de ligne.
`showInTabularForm()` est une méthode de `PivotTable`. Pour un seul champ, vous pouvez obtenir la disposition tabulaire en appelant `setShowInOutlineForm(false)` sur ce champ.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur horizontale :** Un rapport comportant plusieurs champs de ligne imbriqués devient large en mode plan, car chaque champ occupe une colonne. Le mode compact conserve les libellés de ligne dans une seule colonne et réduit l’espace horizontal utilisé.
- **Production d’une liste tabulaire :** Certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par le libellé externe et le premier élément interne côte à côte, se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition en mode plan produit ce résultat.
- **Création de rapports de style comptable :** Un rapport comptable peut nécessiter que chaque sous-total succède aux lignes de détail de son groupe. L’appel à `setShowSubtotalAtTop(false)` déplace chaque sous-total au bas du groupe.

## **Afficher les libellés imbriqués dans une colonne distincte**
`PivotField.getShowInCompactForm()` et `PivotField.setShowInCompactForm(Boolean)` déterminent si les libellés du champ imbriqué partagent la colonne du champ externe. Un tableau croisé dynamique créé avec Aspose.Cells démarre en mode compact.
1. Créez le classeur d’exemple et le tableau croisé dynamique associé.
2. Ajoutez `region`, puis `quarter`, à la zone des lignes, ajoutez `sales` à la zone des données et appelez `pivotTable.calculateData()`.
3. Lisez la disposition compacte par défaut dans les cellules affichées.
4. Appelez `setShowInCompactForm(false)` sur `pivotTable.getRowFields().get(0)`, puis appelez à nouveau `pivotTable.calculateData()`.
5. Lisez la disposition en mode plan et enregistrez le classeur sous le nom `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- Le libellé du trimestre partage la colonne E avec les libellés des régions, tandis que les valeurs occupent la colonne F.
- La zone affichée du tableau croisé dynamique occupe `E2:F12`.
Après l’appel à `setShowInCompactForm(false)`, les libellés imbriqués sont déplacés vers une colonne qui leur est propre, tandis que la disposition en mode plan reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les libellés imbriqués occupent désormais la colonne F, et les valeurs occupent la colonne G.
- La zone du tableau croisé dynamique s’agrandit pour occuper `E2:G12`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Désactiver la disposition en mode plan**
`PivotField.getShowInOutlineForm()` et `PivotField.setShowInOutlineForm(Boolean)` déterminent si le champ utilise la disposition en mode plan. La valeur `false` désactive cette disposition et produit une présentation tabulaire :
- Le premier élément imbriqué partage une ligne avec le libellé externe.
- Le libellé externe n’est pas répété sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total distincte.
- `getShowInCompactForm()` n’a aucun effet tant que `getShowInOutlineForm()` renvoie `false` ; l’exemple conserve donc ce paramètre à sa valeur par défaut.
1. Créez à nouveau le même tableau croisé dynamique d’exemple.
2. Appelez `setShowInOutlineForm(false)` sur `pivotTable.getRowFields().get(0)` et appelez `pivotTable.calculateData()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous le nom `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` dans `E2`, `quarter` dans `F2` et `Sum of sales` dans `G2`.
Le groupe `West` occupe les lignes 3–5 :
- `E3` contient `West`, `F3` contient `Q1` et `G3` contient `40`.
- `F4` contient `Q2` et `G4` contient `20`. Le libellé de la région est absent de la ligne 4.
- `E5` contient `West Total` et `G5` contient `60`.
Le groupe `East` occupe les lignes 6–8 :
- `E6` contient `East`, `F6` contient `Q1` et `G6` contient `10`.
- `F7` contient `Q2` et `G7` contient `60`.
- `E8` contient `East Total` et `G8` contient `70`.
Le groupe `North` occupe les lignes 9–11 :
- `E9` contient `North`, `F9` contient `Q1` et `G9` contient `30`.
- `F10` contient `Q2` et `G10` contient `50`.
- `E11` contient `North Total` et `G11` contient `80`.
`E12` contient `Grand Total` et `G12` contient `210`. Dans cette disposition, des lignes de sous-total distinctes apparaissent sous leurs groupes, quelle que soit la valeur renvoyée par `getShowSubtotalAtTop()`.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.getShowSubtotalAtTop()` et `PivotField.setShowSubtotalAtTop(Boolean)` contrôlent la position du sous-total d’un élément externe. Dans la disposition compacte par défaut, `getShowSubtotalAtTop()` renvoie `true`, et le sous-total d’une région s’affiche sur la ligne de cette région, en haut de son groupe. Lorsque `setShowSubtotalAtTop(false)` est appelé, la ligne de la région conserve son libellé, mais ne contient aucune valeur ; les lignes de détail suivent, puis une ligne distincte telle que `West Total` clôt le groupe.
1. Créez à nouveau le tableau croisé dynamique d’exemple et appelez `pivotTable.calculateData()`.
2. Affichez `regionField.getShowSubtotalAtTop()` et lisez `F3` pour illustrer la disposition par défaut avec les sous-totaux en haut.
3. Appelez `regionField.setShowSubtotalAtTop(false)` et appelez à nouveau `pivotTable.calculateData()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous le nom `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez à nouveau `pivotTable.getRowFields().get(0)` et appelez `getShowSubtotalAtTop()` pour montrer que le paramètre est stocké dans le tableau croisé dynamique.
Avant la modification, la zone du tableau croisé dynamique occupe `E2:F12` :
- `E3` contient `West` et `F3` contient `60`.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `East`.
Après la modification, la zone du tableau croisé dynamique occupe `E2:F15` :
- `E3` reste `West`, mais `F3` est vide.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `West Total` et `F6` contient `60`.
- Le groupe `East` occupe les lignes 7–10 et se termine à la ligne 10 par `East Total` et `70`.
- Le groupe `North` occupe les lignes 11–14 et se termine à la ligne 14 par `North Total` et `80`.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone du tableau croisé dynamique s’agrandit de trois lignes, car chacun des trois groupes régionaux reçoit une ligne de sous-total distincte.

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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/auto-sort-pivot-field/)
- [Tri manuel d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/manual-sort-pivot-field/)
- [Développer et réduire les éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Grouper les champs dans le tableau croisé dynamique](/cells/fr/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}