---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition imbriquée des champs de ligne des tableaux croisés dynamiques dans Aspose.Cells for C++ à l’aide des modes plan, compact et tabulaire, ainsi que des sous-totaux configurables des tableaux croisés dynamiques.
keywords: Aspose.Cells, C++, tableau croisé dynamique, champ de tableau croisé dynamique, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, mode plan, mode compact, mode tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone de lignes d’un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ interne sont imbriqués sous les éléments du champ externe. Les valeurs par défaut et les résultats affichés sur cette page ont été vérifiés avec Aspose.Cells for C++ 26.11.
Aspose.Cells contrôle cette imbrication grâce à trois paramètres de type `bool` accessibles en lecture et en écriture du `PivotField` externe. Ces paramètres correspondent aux options suivantes de l’onglet **Disposition et impression** dans la boîte de dialogue Paramètres de champ d’Excel :
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)` : **Afficher les étiquettes d’éléments en mode plan**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)` : **Afficher les étiquettes du champ suivant dans la même colonne (mode compact)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)` : **Afficher les sous-totaux en haut du groupe**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - L’accesseur en lecture renvoie la valeur `bool` actuelle.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - L’appel à `SetShowInOutlineForm(false)` désactive la disposition en mode plan et produit la disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec le libellé du champ externe, le libellé du champ externe n’est pas répété sur les lignes de détail suivantes, et chaque groupe se termine par une ligne de sous-total distincte, telle que `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - L’accesseur en lecture renvoie la valeur `bool` actuelle.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque `GetShowInCompactForm()` renvoie `true`, les libellés du champ imbriqué apparaissent dans la même colonne que les libellés du champ externe.
  - L’appel à `SetShowInCompactForm(false)` attribue au champ imbriqué une colonne qui lui est propre et produit la disposition en mode plan non compact.
  - Le mode compact est un sous-mode de la disposition en mode plan. Par conséquent, `GetShowInCompactForm()` n’affecte que le rendu lorsque `GetShowInOutlineForm()` renvoie `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - L’accesseur en lecture renvoie la valeur `bool` actuelle.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque `GetShowSubtotalAtTop()` renvoie `true`, le sous-total d’un élément du champ externe apparaît sur la ligne de cet élément, en haut de son groupe.
  - L’appel à `SetShowSubtotalAtTop(false)` place le sous-total après les lignes de détail du groupe, dans une ligne distincte dont le libellé est constitué du nom de l’élément suivi du mot `Total`, par exemple `West Total`.

{{% alert color="primary" %}}
Les trois paramètres interagissent. `GetShowInCompactForm()` n’affecte le rendu que lorsque `GetShowInOutlineForm()` renvoie `true`, et la disposition tabulaire produite par `SetShowInOutlineForm(false)` affiche les lignes de sous-total sous les groupes auxquels elles appartiennent, quelle que soit la valeur renvoyée par `GetShowSubtotalAtTop()`.
{{% /alert %}}

Appliquez ces paramètres au champ de ligne externe, c’est-à-dire au champ dont les éléments contiennent le champ imbriqué. Après avoir modifié un paramètre, appelez `PivotTable.CalculateData()` afin que la plage affichée du tableau croisé dynamique reflète la nouvelle disposition. Les valeurs des paramètres sont stockées dans la définition du tableau croisé dynamique et sont conservées lors de l’enregistrement et du rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, sans paramètre, applicables à l’ensemble du tableau croisé dynamique :
- `PivotTable.ShowInCompactForm()` appelle `SetShowInOutlineForm(true)` et `SetShowInCompactForm(true)` sur chaque champ de ligne.
- `PivotTable.ShowInOutlineForm()` appelle `SetShowInOutlineForm(true)` et `SetShowInCompactForm(false)` sur chaque champ de ligne.
- `PivotTable.ShowInTabularForm()` appelle `SetShowInOutlineForm(false)` et `SetShowInCompactForm(false)` sur chaque champ de ligne.
`ShowInTabularForm()` est une méthode de `PivotTable`. Pour un seul champ, appelez `SetShowInOutlineForm(false)` sur ce champ afin d’utiliser la disposition tabulaire.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur horizontale :** Un rapport comportant plusieurs champs de ligne imbriqués s’élargit en mode plan, car chaque champ occupe une colonne. Le mode compact conserve les libellés de ligne dans une seule colonne et permet de gagner de l’espace horizontal.
- **Production d’une liste tabulaire :** Certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par le libellé du champ externe et le premier élément imbriqué côte à côte, se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total distincte. La désactivation de la disposition en mode plan produit ce résultat.
- **Création de rapports de type comptable :** Un rapport comptable peut nécessiter que chaque sous-total suive les lignes de détail de son groupe. L’appel à `SetShowSubtotalAtTop(false)` déplace chaque sous-total au bas du groupe.

## **Afficher les libellés imbriqués dans une colonne distincte**
`PivotField.GetShowInCompactForm()` contrôle si les libellés du champ imbriqué partagent la colonne du champ externe. Un tableau croisé dynamique créé avec Aspose.Cells démarre en mode compact.
1. Créez le classeur d’exemple et le tableau croisé dynamique.
2. Ajoutez `region`, puis `quarter`, à la zone de lignes, ajoutez `sales` à la zone de données, puis appelez `CalculateData()`.
3. Lisez la disposition compacte par défaut dans les cellules affichées.
4. Appelez `SetShowInCompactForm(false)` sur `pivotTable.GetRowFields().Get(0)`, puis appelez `CalculateData()` à nouveau.
5. Lisez la disposition en mode plan et enregistrez le classeur sous `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- Le libellé du trimestre partage la colonne E avec les libellés des régions, tandis que les valeurs occupent la colonne F.
- La zone affichée du tableau croisé dynamique occupe `E2:F12`.
Après l’appel à `SetShowInCompactForm(false)`, les libellés imbriqués sont déplacés vers une colonne distincte, tandis que la disposition en mode plan reste activée. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les libellés imbriqués occupent maintenant la colonne F, et les valeurs occupent la colonne G.
- La zone affichée du tableau croisé dynamique s’étend jusqu’à `E2:G12`.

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
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Désactiver la disposition en mode plan**
`PivotField.GetShowInOutlineForm()` contrôle si le champ utilise la disposition en mode plan. L’appel à `SetShowInOutlineForm(false)` désactive cette disposition et produit une présentation tabulaire :
- Le premier élément imbriqué partage une ligne avec le libellé du champ externe.
- Le libellé du champ externe n’est pas répété sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total distincte.
- `GetShowInCompactForm()` n’a aucun effet lorsque `GetShowInOutlineForm()` renvoie `false`. La valeur par défaut de cette propriété est donc conservée dans l’exemple.
1. Créez à partir de zéro le même tableau croisé dynamique d’exemple.
2. Appelez `SetShowInOutlineForm(false)` sur `pivotTable.GetRowFields().Get(0)`, puis appelez `CalculateData()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` dans `E2`, `quarter` dans `F2` et `Sum of sales` dans `G2`.
Le groupe `West` occupe les lignes 3 à 5 :
- `E3` contient `West`, `F3` contient `Q1` et `G3` contient `40`.
- `F4` contient `Q2` et `G4` contient `20`. Le libellé de la région est absent de la ligne 4.
- `E5` contient `West Total` et `G5` contient `60`.
Le groupe `East` occupe les lignes 6 à 8 :
- `E6` contient `East`, `F6` contient `Q1` et `G6` contient `10`.
- `F7` contient `Q2` et `G7` contient `60`.
- `E8` contient `East Total` et `G8` contient `70`.
Le groupe `North` occupe les lignes 9 à 11 :
- `E9` contient `North`, `F9` contient `Q1` et `G9` contient `30`.
- `F10` contient `Q2` et `G10` contient `50`.
- `E11` contient `North Total` et `G11` contient `80`.
`E12` contient `Grand Total` et `G12` contient `210`. Dans cette disposition, des lignes de sous-total distinctes apparaissent sous leurs groupes, quelle que soit la valeur renvoyée par `GetShowSubtotalAtTop()`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.GetShowSubtotalAtTop()` contrôle la position du sous-total d’un élément du champ externe. Dans la disposition compacte par défaut, `GetShowSubtotalAtTop()` renvoie `true`, et le sous-total d’une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque `SetShowSubtotalAtTop(false)` est appelé, la ligne de la région conserve son libellé, mais ne contient aucune valeur ; les lignes de détail suivent, et une ligne distincte portant le libellé `West Total` clôt le groupe.
1. Créez le tableau croisé dynamique d’exemple à partir de zéro et appelez `CalculateData()`.
2. Affichez `regionField.GetShowSubtotalAtTop()` et lisez `F3` afin d’illustrer la disposition par défaut avec les sous-totaux en haut.
3. Appelez `regionField.SetShowSubtotalAtTop(false)`, puis appelez `CalculateData()` à nouveau.
4. Lisez la nouvelle disposition et enregistrez le classeur sous `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez à nouveau `pivotTable.GetRowFields().Get(0)` et appelez `GetShowSubtotalAtTop()` pour montrer que le paramètre est stocké dans le tableau croisé dynamique.
Avant la modification, la zone affichée du tableau croisé dynamique occupe `E2:F12` :
- `E3` contient `West` et `F3` contient `60`.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `East`.
Après la modification, la zone affichée du tableau croisé dynamique occupe `E2:F15` :
- `E3` contient toujours `West`, mais `F3` est vide.
- `E4` contient `Q1`, avec `40` dans `F4`.
- `E5` contient `Q2`, avec `20` dans `F5`.
- `E6` contient `West Total`, avec `60` dans `F6`.
- Le groupe `East` occupe les lignes 7 à 10 et se termine, à la ligne 10, par `East Total` et la valeur `70`.
- Le groupe `North` occupe les lignes 11 à 14 et se termine, à la ligne 14, par `North Total` et la valeur `80`.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total distinctes se trouvent au bas de chaque groupe. La zone affichée du tableau croisé dynamique s’agrudit de trois lignes, car chacun des trois groupes régionaux reçoit une ligne de sous-total distincte.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Articles connexes**
- [Tri automatique des champs de tableau croisé dynamique](/cells/fr/cpp/auto-sort-pivot-field/)
- [Tri manuel des champs de tableau croisé dynamique](/cells/fr/cpp/manual-sort-pivot-field/)
- [Développer et réduire les éléments des champs de tableau croisé dynamique](/cells/fr/cpp/expand-and-collapse-pivot-field-items/)
- [Grouper les champs dans le tableau croisé dynamique](/cells/fr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Groupement discret des éléments des champs de tableau croisé dynamique](/cells/fr/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}