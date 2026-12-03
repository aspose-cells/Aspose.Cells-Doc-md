---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Apprenez à trier automatiquement un champ pivot dans un tableau croisé dynamique Excel par libellés, par totaux généraux d’un champ de données ou par les valeurs d’une ligne ou d’une colonne sélectionnée, et à relire les paramètres de tri automatique avec Aspose.Cells for C++.
keywords: Aspose.Cells for C++, tableau croisé dynamique, tri automatique, PivotField, SortBy, SortOrder, SortSetting, totaux généraux, C++, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/cpp/auto-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ pivot conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ pivot à l’aide des méthodes `PivotField.SortBy`, qui correspondent aux options **AutoSort** d’un tableau croisé dynamique Excel :
- `PivotField.SortBy(SortOrder::Ascending)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `PivotField.SortBy(SortOrder sortType, int32_t fieldSortedBy, const U16String& cellName)` trie les éléments selon les valeurs d’un champ de données. Transmettez `nullptr` comme valeur de l’argument `cellName` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule située dans une colonne de valeurs ou dans une ligne de valeurs afin de classer les éléments uniquement selon cette colonne ou cette ligne.
- `PivotField.GetSortSetting()` récupère la configuration de tri automatique appliquée sous la forme d’un objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` est l’index du champ de données dont les valeurs déterminent le classement des éléments. Cet index commence à zéro : `0` désigne le premier champ de la zone de données et `1` le second. `SortOrder` propose `SortOrder::Ascending`, `SortOrder::Descending` et `SortOrder::Natural` ; ce dernier conserve les éléments dans l’ordre de la source.
Après l’application d’un tri, appelez `PivotTable.CalculateData()` afin que la zone du tableau croisé dynamique affichée reflète le nouvel ordre des éléments. La collection `PivotField.GetPivotItems()` du champ lui-même conserve l’ordre de la source ; seules les lignes et les colonnes affichées sont réordonnées. C’est pourquoi les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.IsAutoSort()`, `PivotField.IsAscendSort()`, `PivotField.GetAutoSortField()` et `PivotField.GetNonAutoSortDefault()` sont obsolètes. Les surcharges `SortBy(SortOrder, int)` à deux arguments et `SortBy(SortOrder, int, PivotLineType, String)` à quatre arguments sont également obsolètes. Utilisez plutôt les méthodes `SortBy` à un argument et à trois arguments, en combinaison avec `PivotField.GetSortSetting()`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui présente les régions dans l’ordre de la source est difficile à parcourir. Le tri des libellés d’un champ de ligne par ordre alphabétique produit un ordre stable et prévisible.
- Un rapport de ventes est plus facile à lire lorsque les éléments les plus performants passent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données, dans l’ordre décroissant, place le total le plus élevé en tête.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone des colonnes, le classement qui présente un intérêt porte souvent sur une seule ligne, comme les chiffres d’un trimestre ou d’une région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou de cette colonne plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante à l’aide de `PivotField.GetSortSetting()`, sans avoir à réappliquer un tri.

## **Tri par libellé**
`PivotField.SortBy(SortOrder::Ascending)` trie les éléments d’un champ pivot selon leurs libellés. Lorsque cette méthode est appliquée à un champ de ligne, les libellés de ligne apparaissent dans l’ordre alphabétique croissant après l’appel à `PivotTable.CalculateData()`.
Les données d’exemple contiennent trois régions dont l’ordre dans la source n’est pas alphabétique : `West`, `East` et `North`. La colonne `sales` est le seul champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez `region` à la zone des lignes et `sales` à la zone des données.
3. Appelez une seule fois `pivotTable.CalculateData()` afin que le corps du tableau croisé dynamique soit disponible.
4. Appelez `regionField.SortBy(SortOrder::Ascending)` pour le champ de ligne.
5. Appelez de nouveau `pivotTable.CalculateData()` et lisez les libellés de ligne affichés.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre de la source `West`, `East`, `North` à l’ordre alphabétique présenté ci-dessous.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
static U16String MakeCellName(int32_t row, int32_t column)
{
    std::u16string name;
    int32_t currentColumn = column;
    do
    {
        name.insert(name.begin(), static_cast<char16_t>(u'A' + currentColumn % 26));
        currentColumn = currentColumn / 26 - 1;
    } while (currentColumn >= 0);
    int32_t currentRow = row + 1;
    std::u16string rowText;
    do
    {
        rowText.insert(rowText.begin(), static_cast<char16_t>(u'0' + currentRow % 10));
        currentRow /= 10;
    } while (currentRow > 0);
    name += rowText;
    return U16String(name.c_str());
}
template <typename CellT>
auto GetCellText(CellT& cell, int) -> decltype(cell.StringValue.ToUtf8())
{
    return cell.StringValue.ToUtf8();
}
template <typename CellT>
auto GetCellText(CellT& cell, long) -> decltype(cell.GetStringValue().ToUtf8())
{
    return cell.GetStringValue().ToUtf8();
}
int main()
{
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
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Ascending);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int32_t row = tableArea.StartRow + 1;
         row < tableArea.EndRow; ++row)
    {
        U16String cellName = MakeCellName(row, tableArea.StartColumn);
        Cell cell = cells.Get(cellName);
        labels += GetCellText(cell, 0);
        labels += " ";
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: East North West
    workbook.Save(u"outputAutoSortByLabel.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Si le champ porte déjà une configuration de tri automatique fondée sur les valeurs, l’appel à `SortBy(SortOrder)` à un argument ne modifie que la direction de cette configuration ; il ne ramène pas le champ au tri par libellé. Vérifiez `PivotField.GetSortSetting().GetIsSortByLabels()` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, String cellName)` classe les éléments d’un champ pivot selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `nullptr`, les éléments sont classés selon les totaux généraux du champ de données identifié par `fieldSortedBy`.
Les données d’exemple produisent les totaux régionaux suivants : `West` avec `60`, `East` avec `70` et `North` avec `80`. Un tri décroissant selon les totaux généraux place donc `North` en tête.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone des lignes et `sales` comme unique champ de données.
2. Appelez une seule fois `pivotTable.CalculateData()` afin que le corps du tableau croisé dynamique soit disponible.
3. Appelez `regionField.SortBy(SortOrder::Descending, 0, nullptr)` afin que le champ de données à l’index `0` classe les régions selon leurs totaux généraux.
4. Appelez de nouveau `pivotTable.CalculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de l’ordre `West`, `East`, `North` au classement présenté ci-dessous.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
namespace
{
struct PivotRangeBounds
{
    int startRow;
    int endRowExclusive;
    int startColumn;
};
PivotRangeBounds GetPivotRangeBounds(Aspose::Cells::Range& range)
{
    int firstRow = range.GetFirstRow();
    return {firstRow, firstRow + range.GetRowCount(), range.GetFirstColumn()};
}
PivotRangeBounds GetPivotRangeBounds(const Aspose::Cells::CellArea& area)
{
    return {area.StartRow, area.EndRow, area.StartColumn};
}
}
int main()
{
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    auto tableRange = pivotTable.GetTableRange1();
    PivotRangeBounds bounds = GetPivotRangeBounds(tableRange);
    std::string labels;
    for (int row = bounds.startRow + 1; row < bounds.endRowExclusive; ++row)
    {
        U16String label = worksheet.GetCells().Get(row, bounds.startColumn).GetStringValue();
        labels += label.ToUtf8();
        labels.push_back(' ');
    }
    while (!labels.empty() && labels.back() == ' ')
    {
        labels.pop_back();
    }
    std::cout << labels << '\n'; // This prints: North East West
    workbook.Save(u"outputAutoSortByGrandTotal.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. N’importe quelle cellule de la colonne de valeurs convient pour un champ de ligne, qu’il s’agisse d’une cellule du corps, d’une cellule de total général ou d’une cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle elle appartient ; il en va de même pour une ligne de valeurs avec un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située en dehors des colonnes de valeurs, telle qu’une cellule contenant un libellé de ligne ou une cellule extérieure à la zone du tableau croisé dynamique, provoque une exception `ArgumentOutOfRangeException`.
L’exemple place maintenant `quarter` dans la zone des colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc sur la ligne `3`, les lignes consacrées aux régions occupent les lignes `4` à `6`, et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs `Q2`, ce qui fait de `G7` la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone des lignes, `quarter` dans la zone des colonnes et `sales` dans la zone des données.
2. Appelez une seule fois `pivotTable.CalculateData()` afin que le corps du tableau croisé dynamique soit disponible.
3. Appelez `regionField.SortBy(SortOrder::Descending, 0, "G7")` afin de classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez de nouveau `pivotTable.CalculateData()` et lisez les libellés de ligne affichés.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Les valeurs de `Q2` sont `60` pour `East`, `50` pour `North` et `20` pour `West`, si bien qu’un tri décroissant produit l’ordre présenté ci-dessous.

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
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, u"G7");
    pivotTable.CalculateData();
    CellArea tableRange = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableRange.StartRow + 2; row < tableRange.EndRow; ++row) {
        U16String label = worksheet.GetCells().Get(row, tableRange.StartColumn).GetStringValue();
        if (!labels.empty()) {
            labels += " ";
        }
        labels += label.ToUtf8();
    }
    std::cout << labels << std::endl; // This prints: East North West
    workbook.Save(u"outputAutoSortBySelectedColumn.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

Un champ de colonne se trie de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne de total général est la colonne `H`, et la ligne `West` est la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. La ligne `West` contient `Q1` avec `40` et `Q2` avec `20`. Un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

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
    pivotTable.AddFieldToArea(PivotFieldType::Column, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField quarterField = pivotTable.GetColumnFields().Get(0);
    // H4 is the grand-total cell of the West row, so quarters rank by West values.
    quarterField.SortBy(SortOrder::Descending, 0, u"H4");
    pivotTable.CalculateData();
    // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
    CellArea tableRange = pivotTable.GetTableRange1();
    int headerRow = tableRange.StartRow + 1;
    std::string headers;
    for (int col = tableRange.StartColumn + 1;
         col <= tableRange.EndColumn; col++) {
        U16String header = cells.Get(headerRow, col).GetStringValue();
        if (!headers.empty()) {
            headers += " ";
        }
        headers += header.ToUtf8();
    }
    std::cout << headers << '\n'; // This prints: Q1 Q2 Grand Total
    workbook.Save(u"outputAutoSortBySelectedRow.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Obtenir les paramètres de tri automatique**
`PivotField.GetSortSetting()` retourne la configuration de tri automatique actuellement appliquée au champ sous la forme d’un objet `PivotFieldSortSetting`. Ses membres indiquent comment le champ est trié :
- `GetSortType()` retourne la direction de tri sous la forme d’une valeur `SortOrder`, telle que `SortOrder::Ascending` ou `SortOrder::Descending`. Pour un champ nouvellement créé, la valeur retournée est `SortOrder::Natural`, qui conserve les éléments dans l’ordre de la source.
- `GetIsSortByLabels()` retourne `true` lorsque les éléments sont triés selon leurs libellés.
- `GetSortBy()` retourne l’index du champ de données dont les valeurs déterminent le classement des éléments. Cet index commence à zéro. La valeur retournée est `-1` lorsque le champ est trié par libellé.
- `GetCell()` retourne le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou `nullptr` pour les tris par libellé et les tris selon les totaux généraux.
- `GetLineTypeSortedBy()` retourne `PivotLineType::GrandTotal` lorsque les éléments sont classés selon les totaux généraux et `PivotLineType::Regular` lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Pour un tri par libellé, la valeur retournée est également `PivotLineType::GrandTotal` ; c’est donc `GetIsSortByLabels()` qui permet de distinguer les modes.
- `GetIsSimpleSort()` retourne `true` pour un champ nouvellement créé et reste `true` après l’application des méthodes `SortBy`.
La configuration est stockée avec le tableau croisé dynamique et reste présente après l’enregistrement puis le rechargement du classeur.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    worksheet.GetCells().Get(u"A1").PutValue(u"region");
    worksheet.GetCells().Get(u"B1").PutValue(u"quarter");
    worksheet.GetCells().Get(u"C1").PutValue(u"sales");
    worksheet.GetCells().Get(u"A2").PutValue(u"West");
    worksheet.GetCells().Get(u"B2").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C2").PutValue(40);
    worksheet.GetCells().Get(u"A3").PutValue(u"East");
    worksheet.GetCells().Get(u"B3").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C3").PutValue(10);
    worksheet.GetCells().Get(u"A4").PutValue(u"West");
    worksheet.GetCells().Get(u"B4").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C4").PutValue(20);
    worksheet.GetCells().Get(u"A5").PutValue(u"East");
    worksheet.GetCells().Get(u"B5").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C5").PutValue(60);
    worksheet.GetCells().Get(u"A6").PutValue(u"North");
    worksheet.GetCells().Get(u"B6").PutValue(u"Q1");
    worksheet.GetCells().Get(u"C6").PutValue(30);
    worksheet.GetCells().Get(u"A7").PutValue(u"North");
    worksheet.GetCells().Get(u"B7").PutValue(u"Q2");
    worksheet.GetCells().Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SortBy(SortOrder::Descending, 0, nullptr);
    pivotTable.CalculateData();
    PivotFieldSortSetting setting = regionField.GetSortSetting();
    std::cout << static_cast<int>(setting.GetSortType()) << '\n'; // This prints: 1
    std::cout << (setting.IsSortByLabels() ? "True" : "False") << '\n'; // This prints: False
    std::cout << setting.GetSortBy() << '\n'; // This prints: 0
    std::cout << (setting.GetCell().IsNull() ? "True" : "False") << '\n'; // This prints: True
    std::cout << static_cast<int>(setting.GetLineTypeSortedBy()) << '\n'; // This prints: 2
    std::cout << (setting.IsSimpleSort() ? "True" : "False") << '\n'; // This prints: True
    workbook.Save(u"outputAutoSortSettings.xlsx");
    Workbook reloadedWorkbook(u"outputAutoSortSettings.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    PivotFieldSortSetting reloadedSetting = reloadedRegionField.GetSortSetting();
    std::cout << static_cast<int>(reloadedSetting.GetSortType()) << '\n'; // This prints: 1
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Articles connexes**
- [Regrouper les champs pivot dans le tableau croisé dynamique](/cells/fr/cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/cpp/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/cpp/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}