---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition des champs de ligne imbriqués d’un tableau croisé dynamique dans Aspose.Cells for Python via .NET à l’aide des formes hiérarchique, compacte et tabulaire, ainsi que de sous-totaux configurables.
keywords: Aspose.Cells, Python via .NET, tableau croisé dynamique, champ de tableau croisé dynamique, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, forme hiérarchique, forme compacte, forme tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone de lignes d’un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ imbriqué sont placés sous les éléments du champ parent. Les valeurs par défaut et les résultats affichés sur cette page ont été vérifiés avec Aspose.Cells for Python via .NET 26.11.
Aspose.Cells contrôle cette imbrication au moyen de trois propriétés `bool` en lecture et en écriture du `PivotField` parent. Ces propriétés correspondent aux options suivantes sous l’onglet **Disposition et impression** de la boîte de dialogue « Paramètres de champ » d’Excel :
- `show_in_outline_form` : **Afficher les libellés d’élément sous forme hiérarchique**
- `show_in_compact_form` : **Afficher les libellés du champ suivant dans la même colonne (forme compacte)**
- `show_subtotal_at_top` : **Afficher les sous-totaux en haut du groupe**
- **`PivotField.show_in_outline_form`**
  - Il s’agit d’une propriété `bool` en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété est définie sur `false`, la disposition hiérarchique est désactivée et la disposition tabulaire est générée.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec le libellé du champ parent. Ce libellé n’est pas répété sur les lignes de détail suivantes, et chaque groupe se termine par une ligne de sous-total distincte, telle que `West Total`.
- **`PivotField.show_in_compact_form`**
  - Il s’agit d’une propriété `bool` en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété est définie sur `true`, les libellés du champ imbriqué s’affichent dans la même colonne que ceux du champ parent.
  - Lorsque cette propriété est définie sur `false`, le champ imbriqué dispose d’une colonne qui lui est propre, ce qui produit la forme hiérarchique non compacte.
  - La forme compacte est un mode secondaire de la disposition hiérarchique. Par conséquent, `show_in_compact_form` n’affecte le rendu que lorsque `show_in_outline_form` est défini sur `true`.
- **`PivotField.show_subtotal_at_top`**
  - Il s’agit d’une propriété `bool` en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété est définie sur `true`, le sous-total d’un élément du champ parent apparaît sur la ligne de cet élément, en haut de son groupe.
  - Lorsque cette propriété est définie sur `false`, le sous-total est placé après les lignes de détail du groupe, sur une ligne distincte portant le nom de l’élément suivi du mot `Total`, telle que `West Total`.

{{% alert color="primary" %}}
Les trois propriétés interagissent. `show_in_compact_form` n’affecte le rendu que lorsque `show_in_outline_form` est défini sur `true`, et la disposition tabulaire produite par `show_in_outline_form = false` affiche les lignes de sous-total sous leurs groupes, quelle que soit la valeur de `show_subtotal_at_top`.
{{% /alert %}}

Appliquez ces propriétés au champ de ligne parent, c’est-à-dire au champ dont les éléments contiennent le champ imbriqué. Après avoir modifié une propriété, appelez `pivot_table.calculate_data()` afin que la plage rendue du tableau croisé dynamique reflète la nouvelle disposition. Les valeurs des propriétés sont stockées dans la définition du tableau croisé dynamique et sont conservées après l’enregistrement et le rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, sans paramètre, applicables à l’ensemble du tableau croisé dynamique :
- `pivot_table.show_in_compact_form()` définit `show_in_outline_form` et `show_in_compact_form` sur `true` pour tous les champs de ligne.
- `pivot_table.show_in_outline_form()` définit `show_in_outline_form` sur `true` et `show_in_compact_form` sur `false` pour tous les champs de ligne.
- `pivot_table.show_in_tabular_form()` définit les deux propriétés sur `false` pour tous les champs de ligne.
`show_in_tabular_form()` est une méthode de `PivotTable`. Pour un seul champ, la disposition tabulaire est obtenue en définissant la propriété `show_in_outline_form` de ce champ sur `false`.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur horizontale :** un rapport comportant plusieurs champs de ligne imbriqués devient plus large dans la disposition hiérarchique, car chaque champ occupe une colonne. La forme compacte conserve les libellés de ligne dans une seule colonne et permet de gagner de l’espace horizontal.
- **Production d’une liste tabulaire :** certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par le libellé du champ parent et le premier élément imbriqué, placés côte à côte, se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition hiérarchique produit ce résultat.
- **Création de rapports de style comptable :** un rapport comptable peut exiger que chaque sous-total suive les lignes de détail de son groupe. La définition de `show_subtotal_at_top` sur `false` déplace chaque sous-total au bas de son groupe.

## **Afficher les libellés imbriqués dans une colonne distincte**
`PivotField.show_in_compact_form` détermine si les libellés du champ imbriqué partagent la colonne du champ parent. Un tableau croisé dynamique créé avec Aspose.Cells utilise par défaut la forme compacte.
1. Créez le classeur d’exemple et le tableau croisé dynamique.
2. Dans la zone de lignes, ajoutez `region`, puis `quarter`. Dans la zone de données, ajoutez `sales`, puis appelez `pivot_table.calculate_data()`.
3. Lisez la disposition compacte par défaut dans les cellules affichées.
4. Définissez `show_in_compact_form` sur `false` dans `pivot_table.row_fields[0]`, puis appelez à nouveau `pivot_table.calculate_data()`.
5. Lisez la disposition hiérarchique et enregistrez le classeur sous le nom `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- Le libellé du trimestre partage la colonne E avec les libellés de région, tandis que les valeurs occupent la colonne F.
- La zone générée du tableau croisé dynamique occupe `E2:F12`.
Après avoir défini `show_in_compact_form` sur `false`, les libellés imbriqués passent dans une colonne qui leur est propre, tandis que la disposition hiérarchique reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les libellés imbriqués occupent désormais la colonne F, tandis que les valeurs occupent la colonne G.
- La zone générée du tableau croisé dynamique occupe désormais `E2:G12`.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **Désactiver la disposition hiérarchique**
`PivotField.show_in_outline_form` détermine si le champ utilise la disposition hiérarchique. Lorsque cette propriété est définie sur `false`, cette disposition est désactivée et une disposition tabulaire est produite :
- Le premier élément imbriqué partage une ligne avec le libellé du champ parent.
- Le libellé du champ parent n’est pas répété sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total distincte.
- `show_in_compact_form` n’a aucun effet lorsque `show_in_outline_form` est défini sur `false` ; l’exemple conserve donc la valeur par défaut de cette propriété.
1. Recréez le même tableau croisé dynamique d’exemple.
2. Définissez `show_in_outline_form` sur `false` dans `pivot_table.row_fields[0]` et appelez `pivot_table.calculate_data()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous le nom `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` dans `E2`, `quarter` dans `F2` et `Sum of sales` dans `G2`.
Le groupe West occupe les lignes 3 à 5 :
- `E3` contient `West`, `F3` contient `Q1` et `G3` contient `40`.
- `F4` contient `Q2` et `G4` contient `20`. Le libellé de la région est absent de la ligne 4.
- `E5` contient `West Total` et `G5` contient `60`.
Le groupe East occupe les lignes 6 à 8 :
- `E6` contient `East`, `F6` contient `Q1` et `G6` contient `10`.
- `F7` contient `Q2` et `G7` contient `60`.
- `E8` contient `East Total` et `G8` contient `70`.
Le groupe North occupe les lignes 9 à 11 :
- `E9` contient `North`, `F9` contient `Q1` et `G9` contient `30`.
- `F10` contient `Q2` et `G10` contient `50`.
- `E11` contient `North Total` et `G11` contient `80`.
`E12` contient `Grand Total` et `G12` contient `210`. Dans cette disposition, des lignes de sous-total distinctes apparaissent sous leurs groupes, quelle que soit la valeur de `show_subtotal_at_top`.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.show_subtotal_at_top` détermine l’emplacement du sous-total d’un élément du champ parent. Dans la disposition compacte par défaut, la propriété vaut `true`, et le sous-total d’une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque la propriété vaut `false`, la ligne de la région conserve son libellé, mais ne contient aucune valeur. Les lignes de détail suivent, et une ligne distincte, telle que `West Total`, clôt le groupe.
1. Créez le tableau croisé dynamique d’exemple à partir de zéro et appelez `pivot_table.calculate_data()`.
2. Imprimez `region_field.show_subtotal_at_top` et lisez `F3` pour afficher la disposition par défaut avec les sous-totaux en haut.
3. Définissez `region_field.show_subtotal_at_top` sur `false` et appelez à nouveau `pivot_table.calculate_data()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous le nom `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez à nouveau `pivot_table.row_fields[0]`, puis relisez la valeur de `show_subtotal_at_top` pour démontrer que le réglage est stocké dans la définition du tableau croisé dynamique.
Avant la modification, la zone générée du tableau croisé dynamique occupe `E2:F12` :
- `E3` contient `West` et `F3` contient `60`.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `East`.
Après la modification, la zone générée du tableau croisé dynamique occupe `E2:F15` :
- `E3` contient toujours `West`, mais `F3` est vide.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `West Total` et `F6` contient `60`.
- Le groupe East occupe les lignes 7 à 10 et se termine par une ligne `East Total` contenant `70`.
- Le groupe North occupe les lignes 11 à 14 et se termine par une ligne `North Total` contenant `80`.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone du tableau croisé dynamique s’étend sur trois lignes supplémentaires, car chacun des trois groupes régionaux reçoit une ligne de sous-total distincte.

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
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/python-net/auto-sort-pivot-field/)
- [Tri manuel d’un champ de tableau croisé dynamique](/cells/fr/python-net/manual-sort-pivot-field/)
- [Développer et réduire les éléments d’un champ de tableau croisé dynamique](/cells/fr/python-net/expand-and-collapse-pivot-field-items/)
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/python-net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}