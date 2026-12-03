---
title: Tri manuel du champ de tableau croisé dynamique
linktitle: Tri manuel du champ de tableau croisé dynamique
description: Manually sort PivotTable field items in Aspose.Cells for JavaScript via C++ using relative moves, absolute positions, item swaps, and parent-node moves.
keywords: Aspose.Cells, JavaScript via C++, tableau croisé dynamique, champ pivot, tri manuel, éléments pivot, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /fr/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Microsoft Excel permet aux utilisateurs de faire glisser les éléments d’un champ de tableau croisé dynamique vers n’importe quelle position. L’ordre personnalisé qui en résulte peut différer à la fois de l’ordre des données sources et d’un ordre alphabétique.
Aspose.Cells for JavaScript via C++ version 26.11 propose plusieurs API actuelles permettant de définir un ordre manuel des éléments :
- `PivotItem.move(int offset)` déplace un élément vers le haut ou le bas d’un nombre relatif de positions.
- `PivotItem.position` obtient ou définit la position à base zéro d’un élément au sein de son champ.
- `PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments à leurs positions actuelles.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` déplace un élément au sein de son nœud parent lorsque plusieurs champs sont imbriqués dans la zone de ligne ou de colonne.
Les éléments du champ sont accessibles via la collection `pivotItems` du champ. Par exemple, `productField.pivotItems.get("cherry")` renvoie l’élément `cherry` du champ `product`.
Un ordre manuel est respecté tant que le champ n’est pas trié automatiquement. Modifier l’ordre des éléments met à jour la collection d’éléments du tableau croisé dynamique. Les lignes du tableau croisé dynamique affichent le nouvel ordre après l’appel de `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Les membres suivants sont obsolètes et ne doivent pas être utilisés dans du nouveau code :
- `PivotItem.positionInSameParentNode` est obsolète. Utilisez `pivotTable.moveItem(PivotFieldType, string[], bool, int)` pour déplacer un élément au sein de son nœud parent.
- `PivotItem.move(int offset, bool isSameParent)` est obsolète. Utilisez la version à un argument `PivotItem.move(int)` pour tous les autres déplacements et `pivotTable.moveItem(...)` pour les déplacements au sein d’un nœud parent.
- `PivotItem.index` est obsolète. Utilisez `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` est obsolète. Utilisez `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un champ de statut ou de priorité se lit au mieux dans un ordre métier tel que **Élevé, Moyen, Faible**, qui n’est ni alphabétique ni l’ordre des données sources.
- Un rapport doit suivre une séquence d’entreprise fixe, comme les territoires de vente ou les mois dans l’ordre de l’exercice fiscal.
- Un seul élément est mal placé, par exemple un nouvel élément qui doit être en haut ou en bas, et le déplacer est plus efficace que de trier tout le champ.
- Deux champs sont imbriqués dans la zone de lignes, et les éléments du champ interne nécessitent un ordre différent au sein d’un des groupes externes.

## **Déplacer un élément par un décalage relatif**
`PivotItem.move(int offset)` modifie la position d’un élément par rapport à sa position actuelle :
- Un décalage négatif déplace l’élément vers le haut.
- Un décalage positif déplace l’élément vers le bas.
- Un décalage de `0` laisse l’élément à sa position actuelle.
- Si un décalage devait déplacer l’élément au-delà de la première ou de la dernière position, l’élément s’arrête à cette limite au lieu de lever une exception.
Tous les exemples utilisent les données sources suivantes. Chaque exemple est un programme complet autonome qui utilise la bibliothèque Aspose.Cells for JavaScript via C++, recrée les données sources, crée son propre classeur et tableau croisé dynamique, et ne dépend d’aucun autre exemple.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilisez les étapes suivantes pour déplacer des éléments par un décalage relatif :
1. Créez un classeur et remplissez les cellules `A1:C6` avec les données d’exemple communes.
2. Créez un tableau croisé dynamique directement en affectant le résultat de `ws.pivotTables.add("=A1:C6", 1, 4)` à une variable `PivotTable`.
3. Utilisez `addFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis appelez `pivotTable.calculateData()`.
4. Obtenez le champ `product` via `pivotTable.rowFields.get(0)`.
5. Déplacez `cherry` en haut avec `productField.pivotItems.get("cherry").move(-4)`.
6. Déplacez `banana` vers le bas de deux positions avec `productField.pivotItems.get("banana").move(2)`.
7. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés de lignes rendus à partir de la plage du tableau croisé dynamique.
8. Affichez les libellés rendus et `productField.pivotItems.get("banana").position`.
9. Enregistrez le classeur sous le nom `outputManualSortByMove.xlsx`.
L’ordre des éléments rendus est `cherry apple carrot potato banana`. La position à base zéro de `banana` est `4`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Move Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Move Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using move - a negative offset moves the item up
                const productField = pivotTable.rowFields.get(0);
                productField.pivotItems.get("cherry").move(-4);
                productField.pivotItems.get("banana").move(2);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                const bananaPos = productField.pivotItems.get("banana").position;
                console.log(trimmedLabels); // This prints: cherry apple carrot potato banana
                console.log(bananaPos); // This prints: 4
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                    <p>Banana position: ${bananaPos}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByMove.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Définir la position absolue d’un élément**
`PivotItem.position` est une propriété entière à base zéro, en lecture/écriture, qui représente la position d’un élément parmi tous les éléments de son champ. L’affectation d’une position déplace l’élément vers cette position, et les éléments situés entre l’ancienne et la nouvelle position sont décalés d’une unité.
Une valeur inférieure à `0` est interprétée comme la première position. Une valeur supérieure à la dernière position valide est interprétée comme la dernière position.
`PivotField.Items` et `PivotField.OriginalItems` ne sont pas remplis par le binding WebAssembly JavaScript via C++. L’ordre actuel des éléments est lu directement depuis la collection `pivotItems` du champ : parcourez les `pivotItems.count` éléments et récupérez le `name` de chaque `pivotItems.get(i)`. Pour comparer l’ordre actuel à l’ordre des données sources, capturez les noms avant le premier déplacement manuel.
Utilisez les étapes suivantes pour définir des positions absolues :
1. Créez le classeur, remplissez les données d’exemple communes, puis créez le tableau croisé dynamique.
2. Utilisez `addFieldToArea` pour ajouter `product` à la zone de lignes et `amount` à la zone de données, puis calculez le tableau croisé dynamique.
3. Obtenez le champ `product` et son élément `cherry`.
4. Lisez et affichez la position initiale de `cherry`, qui est `4`.
5. Affectez `cherry.position = 0`.
6. Affectez `productField.pivotItems.get("apple").position = 4`.
7. Appelez `pivotTable.calculateData()`.
8. Affichez l’ordre actuel des éléments et l’ordre source original.
9. Affichez la position finale de `cherry`.
10. Enregistrez le classeur sous le nom `outputManualSortByPosition.xlsx`.
L’ordre actuel des éléments est `cherry banana carrot potato apple`. L’ordre source original reste `apple banana carrot potato cherry`, et la position finale de `cherry` est `0`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Position Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Position Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const productField = pivotTable.rowFields.get(0);
                // The item captions in their current order - the collection itself
                // is reordered by a manual sort
                const order = () => {
                    const names = [];
                    for (let i = 0; i < productField.pivotItems.count; i++) {
                        names.push(productField.pivotItems.get(i).name);
                    }
                    return names.join(" ");
                };
                const originalOrder = order();
                const cherry = productField.pivotItems.get("cherry");
                console.log(cherry.position); // This prints: 4
                // Manual reordering by setting the positions
                cherry.position = 0;
                productField.pivotItems.get("apple").position = 4;
                pivotTable.calculateData();
                const newOrder = order();
                console.log(newOrder); // This prints: cherry banana carrot potato apple
                console.log(originalOrder); // This prints: apple banana carrot potato cherry
                console.log(cherry.position); // This prints: 0
                document.getElementById('result').innerHTML = `
                    <p>Current item order: ${newOrder}</p>
                    <p>Original source order: ${originalOrder}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortByPosition.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Échanger deux éléments**
`PivotItemCollection.swapItem(int index1, int index2)` échange deux éléments en un seul appel. C’est la seule surcharge de `SwapItem`.
Les deux arguments sont des positions à base zéro dans l’ordre actuel du champ. Ils ne font pas référence aux index des données sources d’origine. Un index hors de la collection entraîne une simple `Error`. Fournir le même index deux fois laisse l’ordre inchangé.
Utilisez les étapes suivantes pour échanger des éléments du tableau croisé dynamique :
1. Créez le classeur, remplissez les données d’exemple communes et créez le tableau croisé dynamique avec `product` dans la zone de lignes et `amount` dans la zone de données.
2. Calculez le tableau croisé dynamique et obtenez `productField.pivotItems` sous forme de `PivotItemCollection`.
3. Échangez les positions `0` et `4`.
4. Échangez les positions `1` et `3`.
5. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
6. Affichez les libellés rendus.
7. Enregistrez le classeur sous le nom `outputManualSortBySwap.xlsx`.
L’ordre final rendu est `cherry potato carrot banana apple`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort By Swap Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort By Swap Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table and configure the fields
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual sort using swapItem - the arguments are positions in the
                // current order of the field
                const productField = pivotTable.rowFields.get(0);
                const items = productField.pivotItems;
                items.swapItem(0, 4);
                items.swapItem(1, 3);
                pivotTable.calculateData();
                // Read the rendered row labels
                const tr = pivotTable.tableRange1;
                let labels = "";
                for (let row = tr.startRow + 1; row < tr.endRow; row++) {
                    labels += cells.get(row, tr.startColumn).stringValue + " ";
                }
                const trimmedLabels = labels.trim();
                console.log(trimmedLabels); // This prints: cherry potato carrot banana apple
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${trimmedLabels}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortBySwap.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
            });
        </script>
    </body>
</html>
```

## **Déplacer un élément à l’intérieur de son nœud parent**
Lorsque plusieurs champs sont imbriqués dans la zone de lignes ou de colonnes, chaque élément d’un champ interne appartient à l’élément parent affiché au-dessus. `PivotItem.move` et `PivotItem.position` comptent les positions sur tous les éléments du champ, indépendamment du nœud parent. Ainsi, un décalage relatif de `1` peut ignorer des éléments appartenant à un autre nœud.
Utilisez `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` pour ordonner les éléments au sein d’un nœud parent :
- `region` identifie la zone du champ et vaut soit `AsposeCells.PivotFieldType.Row` soit `AsposeCells.PivotFieldType.Column`.
- `nodes` est le chemin des libellés d’éléments depuis l’élément externe jusqu’à l’élément à déplacer.
- Un chemin tel que `fruit`, `cherry` identifie `cherry` dans le nœud `fruit`.
- Un chemin contenant un seul libellé désigne un élément du champ externe.
- Lorsque `absolute` vaut `true`, `offset` représente la position cible dans le nœud : `0` est la première position, une valeur négative est la dernière position, et une valeur au-delà du dernier frère s’arrête à la dernière position.
- Lorsque `absolute` vaut `false`, `offset` est un nombre relatif de positions. Une valeur négative déplace l’élément vers le haut.
- L’élément ne quitte jamais son nœud parent.
- Un décalage ou une position cible au-delà du premier ou du dernier frère s’arrête à cette limite.
- Si le chemin n’identifie pas un élément du champ spécifié, l’ordre reste inchangé.
`pivotTable.moveItem` est la seule surcharge de cette méthode.
Utilisez les étapes suivantes pour réordonner les éléments au sein de nœuds de champ de lignes imbriqués :
1. Créez le classeur et remplissez les données d’exemple communes dans `A1:C6`.
2. Créez le tableau croisé dynamique avec `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. Utilisez `addFieldToArea` pour ajouter `category`, puis `product` à la zone de lignes, et ajoutez `amount` à la zone de données.
4. Appelez `pivotTable.calculateData()`.
5. Déplacez `cherry` à la première position du nœud `fruit` avec `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Déplacez `potato` d’une position vers le haut dans le nœud `vegetable` avec `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Déplacez le nœud externe `vegetable` lui-même en haut avec `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Appelez `pivotTable.calculateData()` et lisez les libellés de lignes rendus.
9. Affichez les libellés rendus.
10. Enregistrez le classeur sous le nom `outputManualSortInNode.xlsx`.
11. Rechargez les octets enregistrés avec `new Workbook(outputData)` pour obtenir le classeur rechargé.
12. Obtenez le tableau croisé dynamique rechargé avec `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, appelez `calculateData()`, lisez à nouveau les libellés et affichez-les afin de démontrer que l’ordre manuel survit à l’enregistrement et au rechargement.
La séquence de libellés rendus avant et après le rechargement est `vegetable potato carrot fruit cherry apple banana`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Manual Sort In Node Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Manual Sort In Node Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, PivotFieldType, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
            });
            document.getElementById('runExample').addEventListener('click', async () => {
                // Create workbook and populate the source data
                const workbook = new Workbook();
                const ws = workbook.worksheets.get(0);
                const cells = ws.cells;
                cells.get("A1").putValue("category");
                cells.get("B1").putValue("product");
                cells.get("C1").putValue("amount");
                cells.get("A2").putValue("fruit");
                cells.get("B2").putValue("apple");
                cells.get("C2").putValue(50);
                cells.get("A3").putValue("fruit");
                cells.get("B3").putValue("banana");
                cells.get("C3").putValue(30);
                cells.get("A4").putValue("vegetable");
                cells.get("B4").putValue("carrot");
                cells.get("C4").putValue(20);
                cells.get("A5").putValue("vegetable");
                cells.get("B5").putValue("potato");
                cells.get("C5").putValue(40);
                cells.get("A6").putValue("fruit");
                cells.get("B6").putValue("cherry");
                cells.get("C6").putValue(25);
                // Create the pivot table - the product field is nested under the
                // category field
                const pivotTable = ws.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                // Manual item moves within the row field hierarchy
                pivotTable.moveItem(PivotFieldType.Row, ["fruit", "cherry"], true, 0);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable", "potato"], false, -1);
                pivotTable.moveItem(PivotFieldType.Row, ["vegetable"], true, 0);
                pivotTable.calculateData();
                // Read the rendered row labels
                const t = pivotTable.tableRange1;
                let labels = "";
                for (let row = t.startRow + 1; row < t.endRow; row++) {
                    labels += cells.get(row, t.startColumn).stringValue + " ";
                }
                console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML = `
                    <p>Labels: ${labels.trim()}</p>
                `;
                // Save the workbook and provide the download link
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputManualSortInNode.xlsx";
                downloadLink.style.display = "block";
                downloadLink.textContent = "Download Result";
                // Reload the saved data and verify that the ordering persisted
                const reloadedWorkbook = new Workbook(outputData);
                const reloadedPivot = reloadedWorkbook.worksheets.get(0).pivotTables.get(0);
                reloadedPivot.calculateData();
                const rt = reloadedPivot.tableRange1;
                let reloadedLabels = "";
                for (let row = rt.startRow + 1; row < rt.endRow; row++) {
                    reloadedLabels += reloadedWorkbook.worksheets.get(0).cells.get(row, rt.startColumn).stringValue + " ";
                }
                console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
                document.getElementById('result').innerHTML += `
                    <p>Labels after reload: ${reloadedLabels.trim()}</p>
                `;
            });
        </script>
    </body>
</html>
```

{{% alert color="primary" %}}
Un ordre manuel s’applique tant que le champ n’est pas trié automatiquement. L’appel de `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` ou `PivotField.sortBy(AsposeCells.SortOrder.Descending)` remplace l’ordre manuel. L’appel de `PivotField.sortBy(AsposeCells.SortOrder.Natural)` revient à l’ordre manuel.
Les champs de colonnes utilisent les mêmes appels `pivotTable.moveItem` que les champs de lignes. Par exemple, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` déplace `Q2` avant l’élément qui le précède.
{{% /alert %}}

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/auto-sort-pivot-field/)
- [Regrouper les champs pivot dans le tableau croisé dynamique](/cells/fr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/discrete-group-pivot-fields/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}