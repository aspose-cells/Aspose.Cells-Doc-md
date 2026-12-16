---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier les dispositions imbriquées des champs de ligne d’un tableau croisé dynamique dans Aspose.Cells for Java à l’aide du mode plan, du mode compact, du mode tabulaire et des sous-totaux configurables du tableau croisé dynamique.
keywords: Aspose.Cells, Aspose.Cells for Java, tableau croisé dynamique, champ de tableau croisé dynamique, showInOutlineForm, showInCompactForm, showSubtotalAtTop, mode plan, mode compact, mode tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone des lignes d’un PivotTable, par exemple `region` au-dessus de `quarter`, les éléments du champ interne sont imbriqués sous les éléments du champ externe. Les valeurs par défaut et les résultats affichés sur cette page ont été vérifiés avec Aspose.Cells for Java 26.11.
Aspose.Cells contrôle cette imbrication au moyen de trois propriétés `boolean` accessibles en lecture et en écriture de l’objet `PivotField` externe. Java expose ces propriétés par l’intermédiaire de méthodes d’accès en lecture et en écriture. Ces propriétés correspondent aux options suivantes situées dans l’onglet **Disposition et impression** de la boîte de dialogue « Paramètres de champ » d’Excel :
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)` : **Afficher les étiquettes d’éléments en mode plan**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)` : **Afficher les étiquettes du champ suivant dans la même colonne (mode compact)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)` : **Afficher les sous-totaux en haut du groupe**
- **`PivotField.getShowInOutlineForm()` et `PivotField.setShowInOutlineForm(boolean)`**
  - Il s’agit d’une propriété `boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un PivotTable nouvellement créé.
  - La définition de cette propriété sur `false` désactive la disposition en mode plan et produit la disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec le libellé du champ externe. Ce libellé n’est pas répété sur les lignes de détail suivantes, et chaque groupe se termine par une ligne de sous-total distincte, telle que `West Total`.
- **`PivotField.getShowInCompactForm()` et `PivotField.setShowInCompactForm(boolean)`**
  - Il s’agit d’une propriété `boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un PivotTable nouvellement créé.
  - Tant que la propriété vaut `true`, les libellés du champ imbriqué apparaissent dans la même colonne que ceux du champ externe.
  - La définition de cette propriété sur `false` attribue au champ imbriqué une colonne qui lui est propre, ce qui produit la disposition en mode plan non compact.
  - Le mode compact est un sous-mode de la disposition en mode plan. Par conséquent, `getShowInCompactForm()` n’affecte le rendu que tant que `getShowInOutlineForm()` renvoie `true`.
- **`PivotField.getShowSubtotalAtTop()` et `PivotField.setShowSubtotalAtTop(boolean)`**
  - Il s’agit d’une propriété `boolean` accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un PivotTable nouvellement créé.
  - Lorsque cette propriété vaut `true`, le sous-total d’un élément externe apparaît sur sa propre ligne, en haut de son groupe.
  - La définition de cette propriété sur `false` place le sous-total après les lignes de détail du groupe, sur une ligne distincte portant le nom de l’élément suivi du mot `Total`, telle que `West Total`.

{{% alert color="primary" %}}
Les trois propriétés interagissent. `getShowInCompactForm()` n’affecte le rendu que tant que `getShowInOutlineForm()` renvoie `true`, et la disposition tabulaire produite par `setShowInOutlineForm(false)` place les lignes de sous-total sous leurs groupes, quelle que soit la valeur renvoyée par `getShowSubtotalAtTop()`.
{{% /alert %}}

Appliquez ces propriétés au champ de ligne externe, à savoir le champ dont les éléments contiennent le champ imbriqué. Après avoir modifié une propriété, appelez `PivotTable.calculateData()` afin que la plage affichée du PivotTable reflète la nouvelle disposition. Les valeurs des propriétés sont stockées dans la définition du PivotTable et sont conservées lors de l’enregistrement et du rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, sans paramètre, qui s’appliquent à l’ensemble du tableau croisé dynamique :
- `PivotTable.showInCompactForm()` active le mode plan et le mode compact pour chaque champ de ligne.
- `PivotTable.showInOutlineForm()` active le mode plan et désactive le mode compact pour chaque champ de ligne.
- `PivotTable.showInTabularForm()` désactive les deux modes pour chaque champ de ligne.
`showInTabularForm()` est une méthode de `PivotTable`. Pour un seul champ, la disposition tabulaire est obtenue en appelant `setShowInOutlineForm(false)` sur ce champ.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur horizontale :** Un rapport comportant plusieurs champs de ligne imbriqués devient plus large en mode plan, car chaque champ occupe une colonne. Le mode compact conserve les libellés de ligne dans une seule colonne et permet d’économiser de l’espace horizontal.
- **Production d’une présentation tabulaire :** Certains lecteurs préfèrent une présentation dans laquelle chaque groupe commence par une ligne contenant côte à côte le libellé du champ externe et le premier élément interne, se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition en mode plan produit ce résultat.
- **Création de rapports de style comptable :** Un rapport comptable peut nécessiter que chaque sous-total suive les lignes de détail de son groupe. L’appel à `setShowSubtotalAtTop(false)` déplace chaque sous-total au bas du groupe.

## **Afficher les libellés imbriqués dans une colonne distincte**
`PivotField.getShowInCompactForm()` et `PivotField.setShowInCompactForm(boolean)` déterminent si les libellés du champ imbriqué partagent la colonne du champ externe. Un PivotTable créé avec Aspose.Cells démarre en mode compact.
1. Créez le classeur et le PivotTable d’exemple.
2. Ajoutez `region`, puis `quarter`, à la zone des lignes, ajoutez `sales` à la zone des données et appelez `calculateData()`.
3. Lisez la disposition compacte par défaut à partir des cellules affichées.
4. Appelez `setShowInCompactForm(false)` sur `pivotTable.getRowFields().get(0)`, puis appelez de nouveau `calculateData()`.
5. Lisez la disposition en mode plan et enregistrez le classeur sous `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- Le libellé du trimestre partage la colonne E avec les libellés des régions, tandis que les valeurs occupent la colonne F.
- La zone affichée du tableau croisé dynamique occupe `E2:F12`.
Après l’application de `setShowInCompactForm(false)`, les libellés imbriqués sont déplacés dans leur propre colonne, tandis que la disposition en mode plan reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les libellés imbriqués occupent désormais la colonne F, tandis que les valeurs occupent la colonne G.
- La zone affichée du tableau croisé dynamique s’étend à `E2:G12`.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Désactiver la disposition en mode plan**
`PivotField.getShowInOutlineForm()` et `PivotField.setShowInOutlineForm(boolean)` déterminent si le champ utilise la disposition en mode plan. La définition de cette propriété sur `false` désactive cette disposition et produit une organisation tabulaire :
- Le premier élément imbriqué partage une ligne avec le libellé du champ externe.
- Le libellé du champ externe n’est pas répété sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne distincte de sous-total.
- `getShowInCompactForm()` n’a aucun effet tant que `getShowInOutlineForm()` renvoie `false` ; l’exemple lui conserve donc sa valeur par défaut.
1. Créez à nouveau le PivotTable d’exemple.
2. Appelez `setShowInOutlineForm(false)` sur `pivotTable.getRowFields().get(0)` et appelez `calculateData()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` en `E2`, `quarter` en `F2` et `Sum of sales` en `G2`.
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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.getShowSubtotalAtTop()` et `PivotField.setShowSubtotalAtTop(boolean)` contrôlent la position du sous-total d’un élément externe. Dans la disposition compacte par défaut, la propriété vaut `true`, et le sous-total d’une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque la propriété vaut `false`, la ligne de la région conserve son libellé, mais ne comporte aucune valeur. Les lignes de détail suivent, puis une ligne distincte, telle que `West Total`, clôt le groupe.
1. Créez le PivotTable d’exemple à partir de zéro et appelez `calculateData()`.
2. Imprimez la valeur renvoyée par `regionField.getShowSubtotalAtTop()` et lisez `F3` pour illustrer la disposition par défaut avec les sous-totaux en haut.
3. Appelez `setShowSubtotalAtTop(false)` sur `regionField` et appelez de nouveau `calculateData()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez à nouveau `pivotTable.getRowFields().get(0)` et appelez `getShowSubtotalAtTop()` pour montrer que la propriété est stockée dans le PivotTable.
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
- Le groupe `East` occupe les lignes 7–10 et se termine par `East Total`, avec `70` dans la ligne 10.
- Le groupe `North` occupe les lignes 11–14 et se termine par `North Total`, avec `80` dans la ligne 14.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone du tableau croisé dynamique s’agrandit de trois lignes, car une ligne de sous-total distincte est ajoutée à chacun des trois groupes régionaux.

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
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/java/auto-sort-pivot-field/)
- [Tri manuel d’un champ de tableau croisé dynamique](/cells/fr/java/manual-sort-pivot-field/)
- [Développer et réduire les éléments d’un champ de tableau croisé dynamique](/cells/fr/java/expand-and-collapse-pivot-field-items/)
- [Grouper les champs dans le tableau croisé dynamique](/cells/fr/java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}