---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition des champs de ligne imbriqués d’un tableau croisé dynamique dans Aspose.Cells for Python via Java en utilisant les formes hiérarchique, compacte et tabulaire et en configurant les sous-totaux.
keywords: Aspose.Cells, Python via Java, tableau croisé dynamique, champ de tableau croisé dynamique, showInOutlineForm, showInCompactForm, showSubtotalAtTop, forme hiérarchique, forme compacte, forme tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone de lignes d’un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ interne sont imbriqués sous les éléments du champ externe. Les valeurs par défaut et les résultats affichés sur cette page ont été vérifiés à l’aide de Aspose.Cells for Python via Java 26.11.
Aspose.Cells contrôle cette imbrication au moyen de trois propriétés `boolean` accessibles en lecture et en écriture du `PivotField` externe. Ces propriétés correspondent aux options suivantes, sous l’onglet **Disposition et impression**, dans la boîte de dialogue « Paramètres de champ » d’Excel :
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)` : **Afficher les étiquettes d’éléments sous forme hiérarchique**
- `getShowInCompactForm()` / `setShowInCompactForm(False)` : **Afficher les étiquettes du champ suivant dans la même colonne (forme compacte)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)` : **Afficher les sous-totaux en haut du groupe**
- **`PivotField.getShowInOutlineForm()` et `PivotField.setShowInOutlineForm(...)`**
  - Il s’agit des membres `boolean` accessibles en lecture et en écriture.
  - La valeur par défaut de `getShowInOutlineForm()` est `true` sur un tableau croisé dynamique nouvellement créé.
  - L’appel à `setShowInOutlineForm(false)` désactive la disposition hiérarchique et produit la disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec l’étiquette du champ externe, l’étiquette du champ externe n’est pas répétée sur les lignes de détail suivantes et chaque groupe se termine par une ligne de sous-total distincte, telle que `West Total`.
- **`PivotField.getShowInCompactForm()` et `PivotField.setShowInCompactForm(...)`**
  - Il s’agit des membres `boolean` accessibles en lecture et en écriture.
  - La valeur par défaut de `getShowInCompactForm()` est `true` sur un tableau croisé dynamique nouvellement créé.
  - Tant que la propriété vaut `true`, les étiquettes du champ imbriqué apparaissent dans la même colonne que celles du champ externe.
  - L’appel à `setShowInCompactForm(false)` attribue au champ imbriqué une colonne qui lui est propre et produit la forme hiérarchique non compacte.
  - La forme compacte est un sous-mode de la disposition hiérarchique. Par conséquent, `getShowInCompactForm()` n’affecte le rendu que tant que `getShowInOutlineForm()` reste défini sur `true`.
- **`PivotField.getShowSubtotalAtTop()` et `PivotField.setShowSubtotalAtTop(...)`**
  - Il s’agit des membres `boolean` accessibles en lecture et en écriture.
  - La valeur par défaut de `getShowSubtotalAtTop()` est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété vaut `true`, le sous-total d’un élément externe apparaît sur la ligne de cet élément, en haut de son groupe.
  - L’appel à `setShowSubtotalAtTop(false)` place le sous-total après les lignes de détail du groupe, sur une ligne distincte portant le nom de l’élément suivi du mot `Total`, telle que `West Total`.

{{% alert color="primary" %}}
Les trois propriétés interagissent. `getShowInCompactForm()` n’affecte le rendu que tant que `getShowInOutlineForm()` vaut `true`, et la disposition tabulaire produite par `setShowInOutlineForm(false)` affiche les lignes de sous-total sous leurs groupes, quelle que soit la valeur de `getShowSubtotalAtTop()`.
{{% /alert %}}

Appliquez ces propriétés au champ de ligne externe, c’est-à-dire au champ dont les éléments contiennent le champ imbriqué. Après la modification d’une propriété, appelez `PivotTable.calculateData()` afin que la plage affichée du tableau croisé dynamique reflète la nouvelle disposition. Les valeurs des propriétés sont stockées dans la définition du tableau croisé dynamique et subsistent lors de l’enregistrement et du rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, qui ne prennent pas de paramètre et s’appliquent à l’ensemble du tableau croisé dynamique :
- `PivotTable.showInCompactForm()` active la forme hiérarchique et la forme compacte pour chaque champ de ligne.
- `PivotTable.showInOutlineForm()` active la forme hiérarchique et désactive la forme compacte pour chaque champ de ligne.
- `PivotTable.showInTabularForm()` désactive la forme hiérarchique et la forme compacte pour chaque champ de ligne.
`showInTabularForm()` est une méthode de `PivotTable`. Pour un seul champ, la disposition tabulaire est obtenue en appelant `setShowInOutlineForm(false)` sur ce champ.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur horizontale :** Dans la forme hiérarchique, un rapport comportant plusieurs champs de ligne imbriqués s’élargit, car chaque champ occupe une colonne. La forme compacte conserve les étiquettes de ligne dans une seule colonne et réduit l’espace horizontal occupé.
- **Production d’une liste tabulaire :** Certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par l’étiquette du champ externe et le premier élément interne côte à côte, se poursuit par les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition hiérarchique produit ce résultat.
- **Création de rapports de style comptable :** Un rapport comptable peut nécessiter que chaque sous-total suive les lignes de détail de son groupe. L’appel à `setShowSubtotalAtTop(false)` déplace chaque sous-total au bas du groupe.

## **Afficher les étiquettes imbriquées dans une colonne distincte**
`PivotField.getShowInCompactForm()` détermine si les étiquettes du champ imbriqué partagent la colonne du champ externe. Un tableau croisé dynamique créé avec Aspose.Cells démarre dans la forme compacte.
1. Créez le classeur d’exemple et le tableau croisé dynamique.
2. Ajoutez `region`, puis `quarter`, à la zone de lignes, ajoutez `sales` à la zone de données et appelez `calculateData()`.
3. Lisez la disposition compacte par défaut à partir des cellules affichées.
4. Appelez `setShowInCompactForm(false)` sur `pivotTable.getRowFields().get(0)`, puis appelez de nouveau `calculateData()`.
5. Lisez la disposition hiérarchique et enregistrez le classeur sous `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- L’étiquette du trimestre partage la colonne E avec les étiquettes de région, tandis que les valeurs occupent la colonne F.
- La zone affichée du tableau croisé dynamique occupe `E2:F12`.
Après l’appel à `setShowInCompactForm(false)`, les étiquettes imbriquées sont déplacées vers une colonne qui leur est propre, tandis que la disposition hiérarchique reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les étiquettes imbriquées occupent désormais la colonne F, et les valeurs occupent la colonne G.
- La zone affichée du tableau croisé dynamique s’étend désormais sur `E2:G12`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **Désactiver la disposition hiérarchique**
`PivotField.getShowInOutlineForm()` détermine si le champ utilise la disposition hiérarchique. L’appel à `setShowInOutlineForm(false)` désactive cette disposition et produit une disposition tabulaire :
- Le premier élément imbriqué partage une ligne avec l’étiquette externe.
- L’étiquette externe n’est pas répétée sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total distincte.
- `getShowInCompactForm()` n’a aucun effet tant que `getShowInOutlineForm()` vaut `false`. L’exemple conserve donc sa valeur par défaut.
1. Créez de nouveau le même tableau croisé dynamique d’exemple.
2. Appelez `setShowInOutlineForm(false)` sur `pivotTable.getRowFields().get(0)` et appelez `calculateData()`.
3. Lisez la disposition tabulaire à partir des cellules affichées.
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
`E12` contient `Grand Total` et `G12` contient `210`. Dans cette disposition, des lignes de sous-total séparées apparaissent sous leurs groupes, quelle que soit la valeur de `getShowSubtotalAtTop()`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.getShowSubtotalAtTop()` détermine la position du sous-total d’un élément externe. Dans la disposition compacte par défaut, la propriété vaut `true` et le sous-total d’une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque la propriété vaut `false`, la ligne de la région conserve son étiquette, mais ne contient aucune valeur, les lignes de détail suivent et une ligne distincte, telle que `West Total`, clôt le groupe.
1. Créez le tableau croisé dynamique d’exemple et appelez `calculateData()`.
2. Imprimez `regionField.getShowSubtotalAtTop()` et lisez `F3` afin d’afficher la disposition par défaut avec les sous-totaux en haut.
3. Appelez `setShowSubtotalAtTop(false)` sur `regionField` et appelez de nouveau `calculateData()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez de nouveau `getRowFields().get(0)` et lisez `getShowSubtotalAtTop()` afin de montrer que le réglage est stocké dans le tableau croisé dynamique.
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
- Le groupe `East` occupe les lignes 7–10 et se termine par `East Total` et par la valeur `70` sur la ligne 10.
- Le groupe `North` occupe les lignes 11–14 et se termine par `North Total` et par la valeur `80` sur la ligne 14.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone du tableau croisé dynamique s’agrandit de trois lignes, car chacun des trois groupes régionaux reçoit une ligne de sous-total distincte.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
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
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/python-java/auto-sort-pivot-field/)
- [Tri manuel d’un champ de tableau croisé dynamique](/cells/fr/python-java/manual-sort-pivot-field/)
- [Développer et réduire les éléments d’un champ de tableau croisé dynamique](/cells/fr/python-java/expand-and-collapse-pivot-field-items/)
- [Grouper les champs de tableau croisé dynamique dans un tableau croisé dynamique](/cells/fr/python-java/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}