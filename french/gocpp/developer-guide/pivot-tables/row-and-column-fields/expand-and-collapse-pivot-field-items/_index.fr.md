---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Découvrez comment développer ou réduire les éléments des champs de tableau croisé dynamique dans un tableau croisé dynamique Excel, gérer les détails d’un champ entier et contrôler les boutons de développement/réduction avec Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone des lignes affiche une structure hiérarchique. Dans une structure hiérarchique comprenant un champ `category` au niveau externe et un champ `product` au niveau interne, chaque élément de catégorie contient les éléments de produit correspondants en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.IsDetailHidden` indique si un élément de tableau croisé dynamique est réduit ou développé.
- `PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()` affichent ou masquent tous les détails des éléments d’un champ.
- `PivotTable.ShowDrill` contrôle l’affichage des boutons de développement/réduction `+` et `-` dans la zone des libellés de ligne.
L’état des éléments et la visibilité des boutons sont deux aspects distincts. Si vous affectez la valeur `false` à `ShowDrill`, les boutons de développement/réduction sont masqués, mais ce réglage ne développe ni ne réduit aucun élément du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()` sont des méthodes sans paramètres et doivent être appelées sur l’instance `PivotField` concernée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone des lignes, tels que `category` et `product`, affiche chaque élément de catégorie au niveau externe avec ses éléments de produit au niveau interne en dessous.
- Les structures hiérarchiques volumineuses peuvent devenir difficiles à parcourir. La réduction de certains éléments produit un rapport axé sur les synthèses, tout en permettant aux utilisateurs de développer les éléments concernés lorsque nécessaire.
- Aspose.Cells permet de piloter les éléments individuellement avec `PivotItem.IsDetailHidden`, un champ entier avec `PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()`, ainsi que la visibilité des boutons de développement/réduction avec `PivotTable.ShowDrill`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.IsDetailHidden` est une propriété `bool` modifiable. Affectez-lui la valeur `true` pour réduire un élément et masquer les lignes issues du champ de ligne interne. Affectez-lui la valeur `false` pour développer l’élément et réafficher ces lignes.
La structure hiérarchique de l’exemple utilise `category` comme champ de ligne au niveau externe et `product` comme champ de ligne au niveau interne. Récupérez l’élément `fruit` à l’aide de la collection `PivotItemCollection`, par exemple `field.PivotItems["fruit"]`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique de l’exemple avec `sheet.PivotTables.Add("=A1:C6", 1, 4)` et utilisez directement l’objet `PivotTable` renvoyé.
2. Ajoutez `category`, puis `product`, à la zone des lignes. Ajoutez `amount` à la zone des données.
3. Récupérez le champ `category` de type `PivotField` dans la collection des champs de ligne du tableau croisé dynamique.
4. Affectez la valeur `true` à `field.PivotItems["fruit"].IsDetailHidden` afin de réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.CalculateData()` pour actualiser la disposition affichée du tableau croisé dynamique.
6. Relisez la valeur de `field.PivotItems["fruit"].IsDetailHidden` et vérifiez qu’elle vaut `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, affectez la valeur `false` à sa propriété `IsDetailHidden`, puis appelez à nouveau `pivotTable.CalculateData()`.
La disposition attendue avant la réduction de `fruit` est la suivante :
- `fruit` a un sous-total de `105` et affiche `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` a un sous-total de `60` et affiche `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` vaut `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes situées sous `fruit` sont masquées, et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, ainsi que `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` reste égal à `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.HideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.ShowAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Ces deux méthodes ne prennent aucun argument.
Appliquez l’opération au champ `category` au niveau externe afin que les détails du champ `product` au niveau interne, situés sous chaque catégorie, soient masqués ou affichés. Appelez `pivotTable.CalculateData()` après chaque opération afin d’actualiser la disposition affichée.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone des lignes, dans cet ordre, et `amount` dans la zone des données.
2. Récupérez le champ `category` de type `PivotField` dans la collection des champs de ligne.
3. Appelez `categoryField.HideAllDetails()` sans argument.
4. Appelez `pivotTable.CalculateData()`.
5. Vérifiez que seuls `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` subsistent.
6. Appelez `categoryField.ShowAllDetails()` sans argument.
7. Appelez à nouveau `pivotTable.CalculateData()`.
8. Vérifiez que la structure hiérarchique complète est restaurée.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique restaurée contient `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.ShowDrill` est une propriété `bool` simple dont la valeur par défaut est `true`. Elle correspond à l’option **Afficher les boutons de développement/réduction** d’Excel, dans les options du tableau croisé dynamique.
Affectez la valeur `false` à `ShowDrill` pour masquer les boutons de développement/réduction `+` et `-` à côté des libellés de ligne. Cette propriété est stockée dans la définition du tableau croisé dynamique sous forme d’attribut `showDrill` et conserve sa valeur lors de l’enregistrement et du rechargement du classeur.
`ShowDrill` contrôle uniquement la visibilité des boutons. Il ne modifie pas l’état de développement ou de réduction des éléments du tableau croisé dynamique. Ne la confondez pas avec `EnableDrilldown`, qui contrôle l’accès par double-clic aux lignes source, et non l’affichage des boutons de développement/réduction de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique de l’exemple, avec `category` et `product` dans la zone des lignes, dans cet ordre, et `amount` dans la zone des données.
2. Vérifiez que la valeur `ShowDrill` du nouveau tableau croisé dynamique est `true`.
3. Affectez la valeur `false` à `pivotTable.ShowDrill` sans modifier `EnableDrilldown`.
4. Appelez `pivotTable.CalculateData()` pour actualiser la disposition du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré et vérifiez, dans le premier tableau croisé dynamique de la première feuille de calcul, que la valeur de `ShowDrill` reste `false`.
Les boutons `+` et `-` n’apparaissent plus à côté des libellés de ligne. Les éléments du tableau croisé dynamique conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, la structure hiérarchique par défaut reste développée.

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
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}