---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Apprenez à trier automatiquement un champ dans un tableau croisé dynamique Excel par libellés, par totaux généraux d’un champ de données ou selon les valeurs d’une ligne ou d’une colonne sélectionnée, puis à relire les paramètres de tri automatique à l’aide d’Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, tableau croisé dynamique, tri automatique, PivotField, SortBy, SortOrder, SortSetting, totaux généraux, C#, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans l’ordre source. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `PivotField.SortBy`, qui correspondent aux options **AutoSort** d’un tableau croisé dynamique Excel :
- `PivotField.SortBy(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` trie les éléments selon les valeurs d’un champ de données. Transmettez `null` comme valeur de l’argument `cellName` pour classer les éléments par totaux généraux, ou transmettez le nom d’une cellule située dans une colonne ou une ligne de valeurs afin de les classer uniquement selon cette colonne ou cette ligne sélectionnée.
- `PivotField.SortSetting` permet de récupérer la configuration de tri automatique appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` est l’index du champ de données dont les valeurs classent les éléments. Cet index est numéroté à partir de zéro : `0` désigne le premier champ de la zone de données et `1` le deuxième. `SortOrder` fournit `Ascending`, `Descending` et `Natural`, où `Natural` conserve les éléments dans leur ordre source.
Après l’application d’un tri, appelez `PivotTable.CalculateData()` afin que la zone rendue du tableau croisé dynamique reflète le nouvel ordre des éléments. La collection `PivotItems` du champ conserve l’ordre source ; seules les lignes et les colonnes rendues sont réordonnées, ce qui explique que les exemples ci-dessous lisent les cellules rendues de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` et `PivotField.NonAutoSortDefault` sont obsolètes. La surcharge à deux arguments `SortBy(SortOrder, int)` et la surcharge à quatre arguments `SortBy(SortOrder, int, PivotLineType, string)` sont également obsolètes. Utilisez plutôt les surcharges `SortBy` prenant un argument ou trois arguments, ainsi que `PivotField.SortSetting`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui liste les régions dans l’ordre source est difficile à parcourir. Le tri alphabétique par libellé du champ de ligne produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les meilleurs contributeurs apparaissent en premier. Le tri d’un champ de ligne par totaux généraux d’un champ de données, dans l’ordre décroissant, place le total le plus élevé en haut.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone de colonnes, le classement utile porte souvent sur une seule ligne, par exemple les chiffres d’un trimestre ou d’une région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne spécifique plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante à l’aide de `PivotField.SortSetting` sans réappliquer aucun tri.

## **Tri par libellé**
`PivotField.SortBy(SortOrder)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Appliqué à un champ de ligne, les libellés de ligne apparaissent dans l’ordre alphabétique croissant après l’appel à `PivotTable.CalculateData()`.
Les données d’exemple contiennent trois régions dans un ordre source non alphabétique : `West`, `East` et `North`. La colonne `sales` est le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.PivotTables.Add("=A1:C7", 1, 4)` et utilisez directement l’objet `PivotTable` retourné.
2. Ajoutez `region` à la zone de lignes et `sales` à la zone de données.
3. Appelez `pivotTable.CalculateData()` une première fois afin que le corps du tableau croisé dynamique soit généré.
4. Appelez `regionField.SortBy(SortOrder.Ascending)` sur le champ de ligne.
5. Appelez `pivotTable.CalculateData()` à nouveau et lisez les libellés de ligne rendues.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
Les lignes rendues passent de l’ordre source `West`, `East`, `North` à l’ordre alphabétique présenté ci-dessous.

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si le champ comporte déjà une configuration de tri automatique fondée sur les valeurs, l’appel à `SortBy(SortOrder)` avec un seul argument ne modifie que la direction de cette configuration ; il ne reconfigure pas le champ pour un tri par libellé. Vérifiez `PivotField.SortSetting.IsSortByLabels` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `null`, les éléments sont classés par les totaux généraux du champ de données identifié par `fieldSortedBy`.
Les données d’exemple produisent les totaux par région : `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant par totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne par totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone de lignes et `sales` comme seul champ de données.
2. Appelez `pivotTable.CalculateData()` une première fois afin que le corps du tableau croisé dynamique soit généré.
3. Appelez `regionField.SortBy(SortOrder.Descending, 0, null)` afin que les régions soient classées selon les totaux généraux du champ de données situé à l’index `0`.
4. Appelez `pivotTable.CalculateData()` à nouveau et lisez les libellés de ligne rendues.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
Les lignes rendues passent de l’ordre `West`, `East`, `North` au classement ci-dessous.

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. Toute cellule de la colonne de valeurs convient pour un champ de ligne, qu’il s’agisse d’une cellule du corps, de la cellule du total général ou de la cellule d’en-tête de colonne, car Aspose.Cells associe la cellule à sa colonne ; il en va de même pour une ligne de valeurs associée à un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située hors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule située hors de la zone du tableau croisé dynamique, lève l’exception `ArgumentOutOfRangeException`.
L’exemple place désormais `quarter` dans la zone de colonnes. Le tableau croisé dynamique rendu commence dans la cellule `E2` ; les en-têtes de trimestre se trouvent donc dans la ligne `3`, les lignes correspondant aux régions occupent les lignes `4` à `6` et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs de `Q2`, ce qui fait de `G7` la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone de lignes, `quarter` dans la zone de colonnes et `sales` dans la zone de données.
2. Appelez `pivotTable.CalculateData()` une première fois afin que le corps du tableau croisé dynamique soit généré.
3. Appelez `regionField.SortBy(SortOrder.Descending, 0, "G7")` afin de classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez `pivotTable.CalculateData()` à nouveau et lisez les libellés de ligne rendues.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Pour la colonne `Q2`, les valeurs sont `East` avec `60`, `North` avec `50` et `West` avec `20`. Un tri décroissant produit donc l’ordre ci-dessous.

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
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

Un champ de colonne se trie de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne des totaux généraux est la colonne `H`, et la ligne `West` est la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. La ligne `West` contient `Q1` avec `40` et `Q2` avec `20` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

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
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtenir les paramètres de tri automatique**
`PivotField.SortSetting` renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses membres indiquent comment le champ est trié :
- `SortType` renvoie la direction de tri `SortOrder`, par exemple `Ascending` ou `Descending`. Un champ nouvellement créé renvoie `Natural`, qui conserve les éléments dans leur ordre source.
- `IsSortByLabels` renvoie `true` lorsque les éléments sont triés selon leurs libellés.
- `SortBy` renvoie l’index du champ de données dont les valeurs classent les éléments. L’index est numéroté à partir de zéro, et la valeur `-1` est renvoyée lorsque le champ est trié par libellés.
- `Cell` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou `null` pour les tris par libellé et par total général.
- `LineTypeSortedBy` renvoie `GrandTotal` lorsque les éléments sont classés par totaux généraux et `Regular` lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellé renvoie également `GrandTotal` ; c’est donc le membre `IsSortByLabels` qui permet de distinguer les modes.
- `IsSimpleSort` renvoie `true` pour un champ nouvellement créé et reste à `true` après l’application des méthodes `SortBy`.
La configuration est stockée avec le tableau croisé dynamique et est conservée lors de l’enregistrement puis du rechargement du classeur.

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
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **Articles connexes**
- [Regrouper les champs d’un tableau croisé dynamique](/cells/fr/net/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/net/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/net/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}