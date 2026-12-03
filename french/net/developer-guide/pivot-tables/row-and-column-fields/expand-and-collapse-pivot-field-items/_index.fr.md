---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Découvrez comment développer ou réduire des éléments de champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, gérer les détails de l’ensemble des éléments d’un champ de tableau croisé dynamique et contrôler les boutons de développement et de réduction avec Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone de ligne affiche une structure hiérarchique. Dans cette structure, qui contient un champ `category` de niveau externe et un champ `product` de niveau interne, chaque élément `category` contient les éléments `product` correspondants en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.IsDetailHidden` contrôle l’état de développement ou de réduction d’un élément de tableau croisé dynamique.
- `PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()` contrôlent les détails de tous les éléments d’un champ.
- `PivotTable.ShowDrill` détermine si les boutons de développement et de réduction `+` et `-` apparaissent dans la zone des libellés de ligne.
La visibilité des boutons et l’état des éléments sont deux aspects distincts. Définir `ShowDrill` sur `false` masque les boutons de développement et de réduction, mais ne provoque le développement ni la réduction d’aucun élément de tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()` sont des méthodes sans paramètres et doivent être appelées sur l’instance de `PivotField` visée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant deux champs ou plus dans la zone de ligne, tels que `category` et `product`, affiche chaque élément `category` de niveau externe avec les éléments `product` de niveau interne en dessous.
- Les structures hiérarchiques volumineuses peuvent devenir difficiles à parcourir. Réduire les éléments sélectionnés produit un rapport axé sur les synthèses, tout en permettant aux utilisateurs de développer les éléments pertinents au besoin.
- Aspose.Cells prend en charge le contrôle au niveau des éléments via `PivotItem.IsDetailHidden`, le contrôle à l’échelle du champ via `PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()`, ainsi que la visibilité des boutons de développement et de réduction via `PivotTable.ShowDrill`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.IsDetailHidden` est une propriété booléenne modifiable. Définissez-la sur `true` pour réduire un élément et masquer les lignes fournies par le champ de ligne interne. Définissez-la sur `false` pour développer l’élément et afficher de nouveau ces lignes.
L’exemple de structure hiérarchique utilise `category` comme champ de ligne de niveau externe et `product` comme champ de ligne de niveau interne. Récupérez l’élément `fruit` à l’aide de l’indexeur de type chaîne de `PivotItemCollection`, par exemple `field.PivotItems["fruit"]`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique d’exemple avec `sheet.PivotTables.Add("=A1:C6", 1, 4)` et utilisez directement le `PivotTable` retourné.
2. Ajoutez `category` à la zone de ligne en premier, puis `product`. Ajoutez `amount` à la zone de données.
3. Récupérez le champ `category` sous forme de `PivotField` dans la collection des champs de ligne du tableau croisé dynamique.
4. Définissez `field.PivotItems["fruit"].IsDetailHidden` sur `true` pour réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.CalculateData()` pour actualiser la mise en page affichée du tableau croisé dynamique.
6. Relisez `field.PivotItems["fruit"].IsDetailHidden` et vérifiez que sa valeur est `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément plus tard, définissez sa propriété `IsDetailHidden` sur `false`, puis appelez de nouveau `pivotTable.CalculateData()`.
La mise en page attendue avant de réduire `fruit` est la suivante :
- `fruit` a un sous-total de `105` et affiche `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` a un sous-total de `60` et affiche `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` est égal à `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes enfants de `fruit` sont masquées et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, avec `carrot` qui affiche `20` et `potato` qui affiche `40`.
- `Grand Total` reste égal à `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.HideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.ShowAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Les deux méthodes ne prennent aucun argument.
Appliquez l’opération au champ `category` de niveau externe afin que les détails du champ `product` situés sous chaque catégorie soient concernés. Appelez `pivotTable.CalculateData()` après chaque opération pour actualiser la mise en page affichée.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même tableau croisé dynamique d’exemple, avec `category` puis `product` dans la zone de ligne, dans cet ordre, et `amount` dans la zone de données.
2. Récupérez le champ `category` sous forme de `PivotField` dans la collection des champs de ligne.
3. Appelez `categoryField.HideAllDetails()` sans argument.
4. Appelez `pivotTable.CalculateData()`.
5. Confirmez que seuls `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` restent affichés.
6. Appelez `categoryField.ShowAllDetails()` sans argument.
7. Appelez de nouveau `pivotTable.CalculateData()`.
8. Confirmez que la structure hiérarchique complète est rétablie.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique rétablie contient `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.ShowDrill` est une propriété booléenne ordinaire dont la valeur par défaut est `true`. Elle correspond à l’option Excel **Afficher les boutons de développement/réduction** dans les Options du tableau croisé dynamique.
Définissez `ShowDrill` sur `false` pour masquer les boutons de développement et de réduction `+` et `-` situés à côté des libellés de ligne. La propriété est stockée dans la définition du tableau croisé dynamique sous l’attribut `showDrill` et est conservée lors de l’enregistrement et du rechargement du classeur.
`ShowDrill` contrôle uniquement la visibilité des boutons. Il ne change pas l’état de développement ou de réduction des éléments de tableau croisé dynamique. Ne le confondez pas avec `EnableDrilldown`, qui active l’accès aux lignes source par double-clic, plutôt que d’afficher les contrôles de développement de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique d’exemple, avec `category` puis `product` dans la zone de ligne, dans cet ordre, et `amount` dans la zone de données.
2. Confirmez que la valeur `ShowDrill` du nouveau tableau croisé dynamique est `true`.
3. Définissez `pivotTable.ShowDrill` sur `false` sans modifier `EnableDrilldown`.
4. Appelez `pivotTable.CalculateData()` pour actualiser la mise en page du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré, inspectez le premier tableau croisé dynamique de la première feuille de calcul et vérifiez que `ShowDrill` reste défini sur `false`.
Les boutons `+` et `-` n’apparaissent plus à côté des libellés de ligne. Les éléments de tableau croisé dynamique conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, sa structure hiérarchique par défaut reste développée.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **Articles connexes**
- [Regrouper les champs d’un tableau croisé dynamique](/cells/fr/net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/net/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/net/top-10-show-or-filter-in-pivot-table/)
- [Actualiser un tableau croisé dynamique](/cells/fr/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}