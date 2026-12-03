---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Découvrez comment développer ou réduire les éléments d’un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, gérer les détails de l’ensemble d’un champ et contrôler les boutons Développer/Réduire avec Aspose.Cells for C++.
keywords: Aspose.Cells, C++, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, ShowDrill, IsDetailHidden, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique comportant plusieurs champs dans la zone des lignes affiche une structure hiérarchique. Dans une structure hiérarchique contenant un champ de niveau extérieur `category` et un champ de niveau intérieur `product`, chaque élément du champ `category` contient les éléments correspondants du champ `product` en dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.GetIsDetailHidden()` et `PivotItem.SetIsDetailHidden(bool)` contrôlent l’état développé ou réduit d’un élément individuel du tableau croisé dynamique.
- `PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()` contrôlent les détails de tous les éléments d’un champ.
- `PivotTable.GetShowDrill()` et `PivotTable.SetShowDrill(bool)` contrôlent l’affichage des boutons Développer/Réduire `+` et `-` dans la zone des étiquettes de ligne.
L’état des éléments et la visibilité des boutons sont deux notions distinctes. L’appel à `PivotTable.SetShowDrill(false)` masque les boutons Développer/Réduire, mais ne développe ni ne réduit aucun élément du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()` sont des méthodes sans paramètre et doivent être appelées sur l’instance `PivotField` ciblée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone des lignes, tels que `category` et `product`, affiche chaque élément du champ `category` avec les éléments du champ `product` en dessous.
- Les structures hiérarchiques de grande taille peuvent devenir difficiles à parcourir. La réduction des éléments sélectionnés produit un rapport axé sur les synthèses, tout en permettant aux utilisateurs de développer les éléments concernés lorsque nécessaire.
- Aspose.Cells prend en charge le contrôle au niveau de l’élément via `PivotItem.SetIsDetailHidden(bool)`, le contrôle à l’échelle du champ via `PivotField.ShowAllDetails()` et `PivotField.HideAllDetails()`, ainsi que la visibilité des boutons Développer/Réduire via `PivotTable.SetShowDrill(bool)`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.GetIsDetailHidden()` renvoie l’état développé ou réduit d’un élément, et `PivotItem.SetIsDetailHidden(bool)` le modifie. Affectez la valeur `true` pour réduire un élément et masquer les lignes fournies par le champ de ligne intérieur. Affectez la valeur `false` pour développer l’élément et afficher de nouveau ces lignes.
La structure hiérarchique de l’exemple utilise `category` comme champ de ligne de niveau extérieur et `product` comme champ de ligne de niveau intérieur. Récupérez l’élément `fruit` dans la `PivotItemCollection` renvoyée par `PivotField.GetPivotItems()`, par exemple `field.GetPivotItems().Get("fruit")`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique d’exemple avec `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez `category` en premier dans la zone des lignes, puis `product` dans cette même zone. Ajoutez `amount` dans la zone des données.
3. Récupérez le `PivotField` `category` dans la collection de champs de ligne du tableau croisé dynamique à l’aide de `pivotTable.GetRowFields().Get("category")`.
4. Appelez `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` afin de réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.CalculateData()` pour actualiser la disposition affichée du tableau croisé dynamique.
6. Relisez `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` et vérifiez que la valeur renvoyée est `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, appelez `SetIsDetailHidden(false)`, puis appelez à nouveau `pivotTable.CalculateData()`.
La disposition attendue avant de réduire `fruit` est la suivante :
- `fruit` présente un sous-total de `105` et affiche `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` présente un sous-total de `60` et affiche `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` vaut `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes enfants de `fruit` sont masquées, tandis que la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, avec `carrot` qui affiche `20` et `potato` qui affiche `40`.
- `Grand Total` reste égal à `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.HideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.ShowAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Les deux méthodes ne prennent aucun argument.
Appliquez l’opération au champ de ligne de niveau extérieur `category` afin que les détails du champ de niveau intérieur `product`, situés sous chaque catégorie, soient concernés. Appelez `pivotTable.CalculateData()` après chaque opération pour actualiser la disposition du tableau croisé dynamique.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même tableau croisé dynamique d’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre, et `amount` dans la zone des données.
2. Récupérez le `PivotField` `category` dans la collection de champs de ligne à l’aide de `pivotTable.GetRowFields().Get("category")`.
3. Appelez `categoryField.HideAllDetails()` sans argument.
4. Appelez `pivotTable.CalculateData()`.
5. Confirmez que les seuls éléments affichés sont `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165`.
6. Appelez `categoryField.ShowAllDetails()` sans argument.
7. Appelez à nouveau `pivotTable.CalculateData()`.
8. Confirmez que la structure hiérarchique complète est rétablie.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique rétablie contient `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.GetShowDrill()` et `PivotTable.SetShowDrill(bool)` permettent d’accéder à une propriété `bool` dont la valeur par défaut est `true`. Cette propriété correspond à l’option **Afficher les boutons Développer/Réduire** des options du tableau croisé dynamique dans Excel.
Appelez `SetShowDrill(false)` pour masquer les boutons Développer/Réduire `+` et `-` à côté des étiquettes de ligne. La propriété est stockée dans la définition du tableau croisé dynamique sous forme d’attribut `showDrill` et est conservée lors de l’enregistrement et du rechargement du classeur.
`ShowDrill` contrôle uniquement la visibilité des boutons. Il ne modifie pas l’état de développement ou de réduction des éléments du tableau croisé dynamique. Ne le confondez pas avec `EnableDrilldown`, accessible via `PivotTable.GetEnableDrilldown()` et `PivotTable.SetEnableDrilldown(bool)`, qui contrôle l’exploration des lignes sources par double-clic, et non l’affichage des boutons de développement et de réduction de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique d’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre, et `amount` dans la zone des données.
2. Confirmez que la valeur renvoyée par `GetShowDrill()` pour le nouveau tableau croisé dynamique est `true`.
3. Appelez `pivotTable.SetShowDrill(false)` sans modifier `EnableDrilldown`.
4. Appelez `pivotTable.CalculateData()` pour actualiser la disposition du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré, examinez le premier tableau croisé dynamique sur sa première feuille de calcul et vérifiez que `GetShowDrill()` renvoie toujours `false`.
Les boutons `+` et `-` ne s’affichent plus à côté des étiquettes de ligne. Les éléments du tableau croisé dynamique conservent leur état de développement actuel. Comme l’exemple ne réduit explicitement aucun élément, sa structure hiérarchique par défaut reste développée.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Articles connexes**
- [Regrouper les champs du tableau croisé dynamique](/cells/fr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/cpp/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/cpp/top-10-show-or-filter-in-pivot-table/)
- [Actualiser le tableau croisé dynamique](/cells/fr/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}