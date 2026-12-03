---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Apprenez à trier automatiquement un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel par libellés, selon les totaux généraux d’un champ de données ou selon les valeurs d’une ligne ou d’une colonne sélectionnée, et à relire les paramètres de tri automatique à l’aide d’Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, tableau croisé dynamique, tri automatique, PivotField, SortBy, SortOrder, SortSetting, total général, C++, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `PivotField.SortBy`, qui correspondent aux options **AutoSort** (tri automatique) d’un tableau croisé dynamique Excel :
- `PivotField.SortBy(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` trie les éléments selon les valeurs d’un champ de données. La liaison Go ne peut pas transmettre un `cellName` nul et rejette une chaîne vide ; transmettez donc le nom d’une cellule située dans une colonne de valeurs ou dans une ligne de valeurs afin de classer les éléments selon les valeurs de la colonne ou de la ligne sélectionnée. L’exemple de total général ci-dessous classe les éléments selon `F6`, la cellule de total général de la colonne de données, ce qui produit l’ordre des totaux généraux.
- `PivotField.GetSortSetting()` renvoie la configuration de tri automatique appliquée sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` correspond à l’index démarrant à zéro du champ de données dont les valeurs classent les éléments : `0` désigne le premier champ de la zone de données et `1`, le deuxième. Les valeurs possibles de `SortOrder` sont `SortOrder_Ascending`, `SortOrder_Descending` et `SortOrder_Natural`, où `SortOrder_Natural` conserve les éléments dans leur ordre de source.
Après l’application d’un tri, appelez `PivotTable.CalculateData()` afin que la zone affichée du `PivotTable` reflète le nouvel ordre des éléments. La collection renvoyée par `GetPivotItems()` pour le champ lui-même conserve l’ordre de la source ; seules les lignes et les colonnes affichées sont réordonnées, ce qui explique que les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
Les membres obsolètes du tri automatique classique (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault` et la surcharge de `SortBy` qui accepte un `PivotLineType`) ne sont pas du tout exposés par la liaison Go. Utilisez plutôt `SortBy_SortOrder`, `SortBy_SortOrder_Int_String` et `GetSortSetting()`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui répertorie les régions dans l’ordre de la source est difficile à parcourir. Le tri alphabétique par libellé du champ de ligne produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les meilleures performances apparaissent en premier. Le tri décroissant d’un champ de ligne selon les totaux généraux d’un champ de données place le total général le plus élevé en tête.
- Lorsqu’un `PivotTable` place un champ dans la zone de colonnes, le classement utile concerne souvent une seule ligne, par exemple les chiffres d’un seul trimestre ou d’une seule région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante à l’aide de `PivotField.GetSortSetting()`, sans réappliquer de tri.

## **Tri par libellé**
`PivotField.SortBy(SortOrder)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Lorsqu’il est appliqué à un champ de ligne, l’appel à `PivotTable.CalculateData()` affiche les libellés de ligne dans l’ordre alphabétique croissant.
Les données d’exemple contiennent trois régions dans un ordre de source non alphabétique : `West`, `East` et `North`. La colonne `sales` constitue le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `region` à la zone de lignes et `sales` à la zone de données.
3. Appelez `pivotTable.CalculateData()` une fois afin que le corps du tableau croisé dynamique soit disponible.
4. Appelez `regionField.SortBy_SortOrder(SortOrder_Ascending)` sur le champ de ligne.
5. Appelez de nouveau `pivotTable.CalculateData()` et lisez les libellés de ligne affichés.
6. Enregistrez le classeur sous le nom `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre de source `West`, `East`, `North` à `East`, `North`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
Si le champ porte déjà une configuration de tri automatique fondée sur les valeurs, l’appel à `SortBy_SortOrder` avec un seul argument ne modifie que le sens de cette configuration ; il ne bascule pas le champ en mode de tri par libellé. Vérifiez `PivotField.GetSortSetting().IsSortByLabels()` pour confirmer le mode actif.
{{% /alert %}}

{{% alert color="warning" %}}
**Note sur la liaison Go (v26.10)** : après l’application de tout tri automatique via `SortBy_SortOrder` ou `SortBy_SortOrder_Int_String` — le tri par libellé ci-dessus et les exemples `F6`/`G7`/`H4` ci-dessous — le libellé du premier élément affiché du champ trié est parfois lu comme une chaîne mal formée plutôt que comme son libellé. Ce phénomène a été observé dans environ la moitié des exécutions, et la valeur mal formée peut persister dans le classeur enregistré. L’ordre des éléments produit par le tri est correct et les paramètres de tri automatique restent inchangés ; seule cette chaîne affichée est endommagée. Cette anomalie explique pourquoi les exemples de cette page décrivent leur ordre attendu dans le texte plutôt que dans une sortie imprimée garantie. Réexécutez l’exemple et rouvrez le classeur enregistré si un libellé affiché semble corrompue.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. La liaison Go ne peut pas transmettre un `cellName` nul et rejette une chaîne vide en renvoyant l’erreur `Invalid cell name` ; le classement selon les totaux généraux passe donc par `F6`, la cellule de total général de la colonne de données. Classer les régions selon les chiffres de l’unique colonne de valeurs produit exactement l’ordre des totaux généraux.
Les données d’exemple produisent les totaux par région suivants : `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone de lignes et `sales` comme seul champ de données.
2. Appelez `pivotTable.CalculateData()` une fois afin que le corps du tableau croisé dynamique soit disponible.
3. Appelez `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")` pour classer les régions selon les totaux généraux de la colonne `sales`.
4. Appelez de nouveau `pivotTable.CalculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous le nom `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de `West`, `East`, `North` à `North`, `East`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. Toute cellule de la colonne de valeurs convient pour un champ de ligne, qu’il s’agisse d’une cellule du corps, de la cellule de total général ou de la cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle appartient la cellule. Il en va de même pour une ligne de valeurs avec un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située en dehors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule extérieure à la zone du tableau croisé dynamique, fait que la liaison Go renvoie une erreur hors limites.
Les données d’exemple placent maintenant `quarter` dans la zone de colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc dans la ligne `3`, les lignes de région occupent les lignes `4` à `6` et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs de `Q2`, ce qui fait de `G7` la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone de lignes, `quarter` dans la zone de colonnes et `sales` dans la zone de données.
2. Appelez `pivotTable.CalculateData()` une fois afin que le corps du tableau croisé dynamique soit disponible.
3. Appelez `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")` pour classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez de nouveau `pivotTable.CalculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous le nom `outputAutoSortBySelectedColumn.xlsx`.
Pour `Q2`, les valeurs sont `60` pour `East`, `50` pour `North` et `20` pour `West`. Un tri décroissant donne donc l’ordre `East`, `North`, `West` (voir la note sur la liaison Go ci-dessus concernant les libellés affichées).

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

Un champ de colonne se trie de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne des totaux généraux est la colonne `H`, et la ligne `West` est la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. La ligne `West` contient `Q1` avec `40` et `Q2` avec `20` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **Obtenir les paramètres de tri automatique**
`PivotField.GetSortSetting()` renvoie la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses membres indiquent la manière dont le champ est trié :
- `GetSortType()` renvoie la direction de tri : `0` pour `SortOrder_Ascending`, `1` pour `SortOrder_Descending` et `2` pour `SortOrder_Natural`, qui conserve les éléments dans leur ordre de source. Pour un champ nouvellement créé, la valeur renvoyée est `2`.
- `IsSortByLabels()` renvoie `true` lorsque les éléments sont triés selon leurs libellés.
- `GetSortBy()` renvoie l’index démarrant à zéro du champ de données dont les valeurs classent les éléments, ou `-1` lorsque le champ est trié par libellés.
- `GetCell()` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée. Dans cette version de la liaison, cette méthode renvoie une chaîne mal formée après un tri fondé sur le nom d’une cellule, ce qui explique que l’exemple ci-dessous ne l’affiche pas.
- `GetLineTypeSortedBy()` renvoie `2` (`GrandTotal`) lorsque les éléments sont classés selon les totaux généraux et `0` (`Regular`) lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Pour un tri par libellés, la valeur renvoyée est également `2` ; c’est donc `IsSortByLabels()` qui permet de distinguer ces modes.
- `IsSimpleSort()` renvoie `true` pour un champ nouvellement créé et reste `true` après l’application des méthodes `SortBy`.
La configuration est stockée avec le `PivotTable` et est conservée lors de l’enregistrement et du rechargement du classeur.

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}