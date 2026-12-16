---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition des champs de ligne imbriqués d'un tableau croisé dynamique dans Aspose.Cells for .NET à l'aide de la forme hiérarchique, de la forme compacte, de la forme tabulaire et des sous-totaux configurables du tableau croisé dynamique.
keywords: Aspose.Cells, .NET, tableau croisé dynamique, champ de tableau croisé dynamique, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, forme hiérarchique, forme compacte, forme tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone de lignes d'un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ imbriqué sont imbriqués sous les éléments du champ externe. Les valeurs par défaut et les résultats affichés sur cette page ont été vérifiés avec Aspose.Cells for .NET 26.11.
Aspose.Cells contrôle cette imbrication grâce à trois propriétés `bool` en lecture et en écriture du `PivotField` externe. Ces propriétés correspondent aux options suivantes sous l'onglet **Disposition et impression** de la boîte de dialogue Paramètres de champ d'Excel :
- `ShowInOutlineForm` : **Afficher les étiquettes des éléments sous forme hiérarchique**
- `ShowInCompactForm` : **Afficher les étiquettes du champ suivant dans la même colonne (forme compacte)**
- `ShowSubtotalAtTop` : **Afficher les sous-totaux en haut du groupe**
- **`PivotField.ShowInOutlineForm`**
  - Il s'agit d'une propriété `bool` en lecture et en écriture.
  - Sa valeur par défaut est `true` pour un tableau croisé dynamique nouvellement créé.
  - La définir sur `false` désactive la disposition hiérarchique et produit la disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec l'étiquette du champ externe. L'étiquette du champ externe n'est pas répétée sur les lignes de détail suivantes, et chaque groupe se termine par une ligne de sous-total distincte portant une étiquette telle que `West Total`.
- **`PivotField.ShowInCompactForm`**
  - Il s'agit d'une propriété `bool` en lecture et en écriture.
  - Sa valeur par défaut est `true` pour un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété vaut `true`, les étiquettes du champ imbriqué apparaissent dans la même colonne que celles du champ externe.
  - La définir sur `false` attribue au champ imbriqué une colonne qui lui est propre et produit la forme hiérarchique non compacte.
  - La forme compacte est une variante de la disposition hiérarchique. Par conséquent, `ShowInCompactForm` n'affecte le rendu que tant que `ShowInOutlineForm` reste défini sur `true`.
- **`PivotField.ShowSubtotalAtTop`**
  - Il s'agit d'une propriété `bool` en lecture et en écriture.
  - Sa valeur par défaut est `true` pour un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété vaut `true`, le sous-total d'un élément du champ externe apparaît sur la ligne de cet élément, en haut de son groupe.
  - La définir sur `false` place le sous-total après les lignes de détail du groupe, dans une ligne distincte portant une étiquette qui associe le nom de l'élément au mot `Total`, par exemple `West Total`.

{{% alert color="primary" %}}
Les trois propriétés interagissent. `ShowInCompactForm` n'affecte le rendu que tant que `ShowInOutlineForm` vaut `true`, et la disposition tabulaire produite par `ShowInOutlineForm = false` affiche les lignes de sous-total sous leurs groupes, quelle que soit la valeur de `ShowSubtotalAtTop`.
{{% /alert %}}

Appliquez ces propriétés au champ de ligne externe, c'est-à-dire au champ dont les éléments contiennent le champ imbriqué. Après avoir modifié une propriété, appelez `PivotTable.CalculateData()` afin que la plage du tableau croisé dynamique affichée reflète la nouvelle disposition. Les valeurs des propriétés sont stockées dans la définition du tableau croisé dynamique et sont conservées après l'enregistrement et le rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, sans paramètre et applicables à l'ensemble du tableau croisé dynamique :
- `PivotTable.ShowInCompactForm()` définit `ShowInOutlineForm` et `ShowInCompactForm` sur `true` pour chaque champ de ligne.
- `PivotTable.ShowInOutlineForm()` définit `ShowInOutlineForm` sur `true` et `ShowInCompactForm` sur `false` pour chaque champ de ligne.
- `PivotTable.ShowInTabularForm()` définit les deux propriétés sur `false` pour chaque champ de ligne.
`ShowInTabularForm()` est une méthode de `PivotTable`. Pour un champ unique, la disposition tabulaire est obtenue en définissant la propriété `ShowInOutlineForm` de ce champ sur `false`.

## **Scénarios d'utilisation possibles**
- **Réduction de la largeur horizontale :** un rapport comportant plusieurs champs de ligne imbriqués devient large dans la disposition hiérarchique, car chaque champ occupe une colonne. La forme compacte conserve les étiquettes de ligne dans une seule colonne et économise de l'espace horizontal.
- **Production d'une liste tabulaire :** certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par l'étiquette du champ externe et le premier élément imbriqué, placés côte à côte, puis se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition hiérarchique produit ce résultat.
- **Création de rapports de style comptable :** un rapport comptable peut nécessiter que chaque sous-total suive les lignes de détail de son groupe. Le fait de définir `ShowSubtotalAtTop` sur `false` déplace chaque sous-total au bas du groupe.

## **Afficher les étiquettes imbriquées dans une colonne distincte**
`PivotField.ShowInCompactForm` détermine si les étiquettes du champ imbriqué partagent la colonne du champ externe. Un tableau croisé dynamique créé avec Aspose.Cells démarre en forme compacte.
1. Créez le classeur et le tableau croisé dynamique d'exemple.
2. Ajoutez `region`, puis `quarter`, dans la zone de lignes ; ajoutez `sales` à la zone de données et appelez `CalculateData()`.
3. Lisez la disposition compacte par défaut dans les cellules affichées.
4. Définissez `ShowInCompactForm` sur `false` sur `pivotTable.RowFields[0]`, puis appelez de nouveau `CalculateData()`.
5. Lisez la disposition hiérarchique et enregistrez le classeur sous `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- L'étiquette du champ `quarter` partage la colonne E avec les étiquettes du champ `region`, tandis que les valeurs occupent la colonne F.
- La zone du tableau croisé dynamique affichée occupe `E2:F12`.
Après avoir défini `ShowInCompactForm` sur `false`, les étiquettes imbriquées passent dans leur propre colonne, tandis que la disposition hiérarchique reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les étiquettes imbriquées occupent désormais la colonne F, tandis que les valeurs occupent la colonne G.
- La zone du tableau croisé dynamique affichée occupe désormais `E2:G12`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Désactiver la disposition hiérarchique**
`PivotField.ShowInOutlineForm` détermine si le champ utilise la disposition hiérarchique. La définir sur `false` désactive cette disposition et produit une disposition tabulaire :
- Le premier élément imbriqué partage une ligne avec l'étiquette du champ externe.
- L'étiquette du champ externe n'est pas répétée sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total distincte.
- `ShowInCompactForm` n'a aucun effet tant que `ShowInOutlineForm` vaut `false`, si bien que l'exemple le laisse à sa valeur par défaut.
1. Créez à partir de zéro le même tableau croisé dynamique d'exemple.
2. Définissez `ShowInOutlineForm` sur `false` sur `pivotTable.RowFields[0]` et appelez `CalculateData()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` dans `E2`, `quarter` dans `F2` et `Sum of sales` dans `G2`.
Le groupe West occupe les lignes 3–5 :
- `E3` est `West`, `F3` est `Q1` et `G3` est `40`.
- `F4` est `Q2` et `G4` est `20`. L'étiquette de région est absente de la ligne 4.
- `E5` est `West Total` et `G5` est `60`.
Le groupe East occupe les lignes 6–8 :
- `E6` est `East`, `F6` est `Q1` et `G6` est `10`.
- `F7` est `Q2` et `G7` est `60`.
- `E8` est `East Total` et `G8` est `70`.
Le groupe North occupe les lignes 9–11 :
- `E9` est `North`, `F9` est `Q1` et `G9` est `30`.
- `F10` est `Q2` et `G10` est `50`.
- `E11` est `North Total` et `G11` est `80`.
`E12` est `Grand Total` et `G12` est `210`. Dans cette disposition, des lignes de sous-total distinctes apparaissent sous leurs groupes, quelle que soit la valeur de `ShowSubtotalAtTop`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.ShowSubtotalAtTop` détermine la position du sous-total d'un élément du champ externe. Dans la disposition compacte par défaut, la propriété vaut `true`, et le sous-total d'une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque la propriété vaut `false`, la ligne de la région conserve son étiquette, mais ne contient aucune valeur ; les lignes de détail suivent, et une ligne distincte, telle que `West Total`, clôt le groupe.
1. Créez le tableau croisé dynamique d'exemple à partir de zéro et appelez `CalculateData()`.
2. Imprimez `regionField.ShowSubtotalAtTop` et lisez `F3` afin d'afficher la disposition par défaut avec les sous-totaux en haut.
3. Définissez `regionField.ShowSubtotalAtTop` sur `false` et appelez de nouveau `CalculateData()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez à nouveau `RowFields[0]` et lisez `ShowSubtotalAtTop` afin de montrer que la valeur de la propriété est stockée dans le tableau croisé dynamique.
Avant la modification, la zone du tableau croisé dynamique occupe `E2:F12` :
- `E3` est `West` et `F3` est `60`.
- `E4` est `Q1` et `F4` est `40`.
- `E5` est `Q2` et `F5` est `20`.
- `E6` est `East`.
Après la modification, la zone du tableau croisé dynamique occupe `E2:F15` :
- `E3` reste `West`, mais `F3` est vide.
- `E4` est `Q1`, avec `40` dans `F4`.
- `E5` est `Q2`, avec `20` dans `F5`.
- `E6` est `West Total`, avec `60` dans `F6`.
- Le groupe East occupe les lignes 7–10 et se termine, à la ligne 10, par `East Total` et la valeur `70`.
- Le groupe North occupe les lignes 11–14 et se termine, à la ligne 14, par `North Total` et la valeur `80`.
- `E15` est `Grand Total` et `F15` est `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone du tableau croisé dynamique gagne trois lignes, car chacun des trois groupes régionaux reçoit une ligne de sous-total distincte.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **Articles connexes**
- [Tri automatique d'un champ de tableau croisé dynamique](/cells/fr/net/auto-sort-pivot-field/)
- [Tri manuel d'un champ de tableau croisé dynamique](/cells/fr/net/manual-sort-pivot-field/)
- [Développer et replier les éléments d'un champ de tableau croisé dynamique](/cells/fr/net/expand-and-collapse-pivot-field-items/)
- [Grouper les champs dans le tableau croisé dynamique](/cells/fr/net/group-pivot-fields-in-the-pivot-table/)
- [Groupement discret des éléments d'un champ de tableau croisé dynamique](/cells/fr/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}