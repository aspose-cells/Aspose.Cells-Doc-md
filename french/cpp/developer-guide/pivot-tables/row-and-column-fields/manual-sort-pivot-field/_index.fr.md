---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Tri manuel des éléments de champ d’un tableau croisé dynamique dans Aspose.Cells for C++ en utilisant des déplacements relatifs, des positions absolues, des échanges d’éléments et des déplacements au sein du nœud parent.
keywords: Aspose.Cells, C++, tableau croisé dynamique, champ de tableau croisé dynamique, tri manuel, éléments de tableau croisé dynamique, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /fr/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique vers n’importe quelle position. L’ordre personnalisé ainsi obtenu peut différer à la fois de l’ordre des données source et d’un ordre alphabétique.
Aspose.Cells for C++ 26.11 propose plusieurs API actuelles pour établir un ordre d’éléments manuel :
- `PivotItem.Move(int32_t offset)` déplace un élément vers le haut ou le bas d’un nombre relatif de positions.
- `PivotItem.GetPosition()` et `PivotItem.SetPosition(int32_t)` lisent et écrivent la position indexée à partir de zéro d’un élément au sein de son champ.
- `PivotItemCollection.SwapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` déplace un élément au sein de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes.
Les éléments du champ sont accessibles via la collection `PivotItems` du champ. Par exemple, `productField.GetPivotItems().Get(u"cherry")` renvoie l’élément `cherry` du champ `product`.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes du tableau croisé dynamique rendu affichent le nouvel ordre après l’appel à `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.GetPositionInSameParentNode()` est obsolète. Utilisez `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.Move(int32_t offset, bool isSameParent)` est obsolète. Utilisez la version actuelle à un argument `PivotItem.Move(int32_t)` pour tous les autres déplacements et `PivotTable.MoveItem(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.GetIndex()` est obsolète. Utilisez `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` est obsolète. Utilisez `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ de statut ou de priorité est le plus lisible dans un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni celui des données source.
- Un rapport doit suivre une séquence fixe de l’entreprise, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit se trouver en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.Move(int32_t offset)` modifie la position d’un élément par rapport à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage ferait dépasser l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
Tous les exemples utilisent les données sources suivantes. Chaque exemple est un programme autonome complet qui inclut `Aspose.Cells.h` et utilise le seul espace de noms `Aspose::Cells`, recrée les données source, crée son propre classeur et tableau croisé dynamique, et ne dépend d’aucun autre exemple.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilisez les étapes suivantes pour déplacer les éléments d’un décalage relatif :
1. Créez un classeur et remplissez les cellules `A1:C6` avec les données d’échantillon communes.
2. Créez un tableau croisé dynamique directement en assignant le résultat de `worksheet.PivotTables.Add("=A1:C6", 1, 4)` à une variable `PivotTable`.
3. Utilisez `AddFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis appelez `PivotTable.CalculateData()`.
4. Obtenez le champ `product` via `pivotTable.GetRowFields().Get(0)`.
5. Déplacez `cherry` en haut avec `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Déplacez `banana` vers le bas de deux positions avec `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Appelez à nouveau `PivotTable.CalculateData()` et lisez les libellés de lignes rendus depuis la plage du tableau croisé dynamique.
8. Affichez les libellés rendus et `productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendus est `cherry apple carrot potato banana`. La position indexée à partir de zéro de `banana` est `4`.

```cpp
#include "Aspose.Cells.h"
#include <string>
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
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Définir la position absolue d’un élément**
`PivotItem.GetPosition()` et `PivotItem.SetPosition(int32_t)` lisent et écrivent la position indexée à partir de zéro d’un élément parmi tous les éléments de son champ. Définir une position déplace l’élément à cette position, et les éléments entre les anciennes et nouvelles positions sont décalés d’une unité.
Une valeur inférieure à `0` est interprétée comme la première position. Une valeur supérieure à la dernière position valide est interprétée comme la dernière position.
`PivotField.Items` répertorie les libellés des éléments dans leur ordre actuel. `PivotField.OriginalItems` préserve l’ordre des données source, permettant de comparer les séquences actuelle et originale.
Utilisez les étapes suivantes pour définir les positions absolues des éléments :
1. Créez le classeur, remplissez les données d’échantillon communes et créez le tableau croisé dynamique.
2. Utilisez `AddFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis calculez le tableau croisé dynamique.
3. Obtenez le champ `product` et son élément `cherry`.
4. Lisez et affichez la position initiale de `cherry`, qui est `4`.
5. Déplacez `cherry` à la première position avec `cherry.SetPosition(0)`.
6. Déplacez `apple` à la dernière position avec `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Appelez `PivotTable.CalculateData()`.
8. Affichez l’ordre actuel des éléments ainsi que l’ordre source original.
9. Affichez la position finale de `cherry`.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original demeure `apple banana carrot potato cherry`, et la position finale de `cherry` est `0`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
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
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Échanger deux éléments**
`PivotItemCollection.SwapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `SwapItem`.
Les deux arguments sont des positions indexées à partir de zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données source originales. Un index hors de la collection déclenche une exception Aspose qui n’est pas dérivée de `std::exception`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger les éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’échantillon communes et créez le tableau croisé dynamique avec `product` dans la zone de lignes et `amount` dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `productField.GetPivotItems()` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4`.
4. Échangez les positions `1` et `3`.
5. Appelez `PivotTable.CalculateData()` et lisez les libellés de lignes rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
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
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus de lui. `PivotItem.Move(int32_t)` et `PivotItem.GetPosition()` comptent les positions parmi tous les éléments du champ, indépendamment du nœud parent. Par conséquent, un décalage relatif de `1` peut sauter des éléments appartenant à un autre nœud.
Utilisez `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et est soit `PivotFieldType::Row` soit `PivotFieldType::Column`.
- `nodes` est le chemin des libellés d’éléments depuis l’élément externe jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie `cherry` dans le nœud `fruit`.
- Un chemin contenant un seul libellé désigne un élément du champ externe.
- Lorsque `absolute` est `true`, `offset` est la position cible au sein du nœud : `0` est la première position, une valeur négative est la dernière position, et une valeur supérieure au dernier frère s’arrête à la dernière position.
- Lorsque `absolute` est `false`, `offset` est un nombre relatif de positions. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un déplacement ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie aucun élément du champ spécifié, l’ordre reste inchangé.
`PivotTable.MoveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réorganiser les éléments au sein de nœuds de champ de ligne imbriqués :
1. Créez le classeur et remplissez les données d’échantillon communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Utilisez `AddFieldToArea` pour ajouter `category` puis `product` à la zone de lignes, et ajoutez `amount` à la zone de données.
4. Appelez `PivotTable.CalculateData()`.
5. Déplacez `cherry` à la première position dans le nœud `fruit` avec `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Déplacez `potato` d’une position vers le haut dans le nœud `vegetable` avec `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Déplacez le nœud externe `vegetable` lui-même en haut avec `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Appelez `PivotTable.CalculateData()` et lisez les libellés de lignes rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez ce classeur avec `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Obtenez le tableau croisé dynamique rechargé, appelez `CalculateData()`, lisez à nouveau les libellés et affichez-les pour démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence des libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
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
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement.
L’appel à `PivotField.SortBy(SortOrder::Ascending)` ou `PivotField.SortBy(SortOrder::Descending)` remplace l’ordre manuel.
L’appel à `PivotField.SortBy(SortOrder::Natural)` revient à l’ordre manuel.
Les champs de colonne utilisent les mêmes appels `PivotTable.MoveItem` que les champs de ligne.
Par exemple, `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` déplace `Q2` avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/cpp/auto-sort-pivot-field/)
- [Regrouper les champs Pivot dans le tableau croisé dynamique](/cells/fr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/cpp/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}