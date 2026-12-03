---
title: Tri automatique d’un champ de tableau croisé dynamique
linktitle: Tri automatique d’un champ de tableau croisé dynamique
description: Apprenez à trier automatiquement un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel par libellés, selon les totaux généraux d’un champ de données ou selon les valeurs d’une ligne ou d’une colonne sélectionnée, et à relire les paramètres de tri automatique à l’aide d’Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, tableau croisé dynamique, tri automatique, PivotField, sortBy, SortOrder, sortSetting, totaux généraux, JavaScript, tableau croisé dynamique Excel
type: docs
weight: 110
url: /fr/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Par défaut, un champ de tableau croisé dynamique conserve ses éléments dans l’ordre de la source. Aspose.Cells peut trier automatiquement les éléments d’un champ de tableau croisé dynamique à l’aide des méthodes `pivotField.sortBy`, qui correspondent aux options **AutoSort** d’un tableau croisé dynamique Excel :
- `pivotField.sortBy(SortOrder)` trie les éléments selon leurs libellés, ce qui correspond au tri par libellé.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` trie les éléments selon les valeurs d’un champ de données. Passez la valeur `null` dans l’argument `cellName` pour classer les éléments selon les totaux généraux, ou transmettez le nom d’une cellule à l’intérieur d’une colonne de valeurs ou d’une ligne de valeurs pour classer les éléments uniquement selon cette colonne ou cette ligne sélectionnée.
- `pivotField.sortSetting` permet de relire la configuration de tri automatique appliquée sous forme d’objet `PivotFieldSortSetting`.
L’argument `fieldSortedBy` correspond à l’index démarrant à zéro du champ de données dont les valeurs déterminent le classement des éléments : `0` désigne le premier champ de la zone de données et `1`, le deuxième. `SortOrder` fournit `Ascending`, `Descending` et `Natural`, où `Natural` conserve les éléments dans l’ordre de la source.
Après l’application d’un tri, appelez `pivotTable.calculateData()` afin que la zone affichée du tableau croisé dynamique reflète le nouvel ordre des éléments. La collection d’éléments de pivot du champ conserve l’ordre de la source ; seules les lignes et les colonnes affichées sont réordonnées. C’est pourquoi les exemples ci-dessous lisent les cellules affichées de la zone du tableau croisé dynamique.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` et `pivotField.nonAutoSortDefault` sont obsolètes. La surcharge `sortBy(SortOrder, number)` à deux arguments et la surcharge `sortBy(SortOrder, number, PivotLineType, cellName)` à quatre arguments sont également obsolètes. Utilisez plutôt les méthodes `sortBy` à un et à trois arguments avec `pivotField.sortSetting`.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique qui présente les régions dans l’ordre de la source est difficile à parcourir. Le tri alphabétique par libellé du champ de ligne produit un ordre stable et prévisible.
- Un rapport de ventes est plus lisible lorsque les éléments les plus performants apparaissent en premier. Le tri d’un champ de ligne selon les totaux généraux d’un champ de données dans l’ordre décroissant place le total le plus élevé en haut.
- Lorsqu’un tableau croisé dynamique place un champ dans la zone des colonnes, le classement pertinent concerne souvent une seule ligne, par exemple les chiffres d’un seul trimestre ou d’une seule région. Le tri selon une ligne ou une colonne sélectionnée classe les éléments selon les valeurs de cette ligne ou colonne spécifique plutôt que selon les totaux généraux.
- Un flux de travail qui rouvre des classeurs enregistrés peut vérifier une configuration de tri automatique existante au moyen de `pivotField.sortSetting`, sans réappliquer de tri.

## **Tri par libellé**
`pivotField.sortBy(SortOrder)` trie les éléments d’un champ de tableau croisé dynamique selon leurs libellés. Lorsqu’elle est appliquée à un champ de ligne, les libellés des lignes apparaissent dans l’ordre alphabétique croissant après l’appel à `pivotTable.calculateData()`.
Les données d’exemple contiennent trois régions dans un ordre non alphabétique dans la source : `West`, `East` et `North`. La colonne `sales` constitue l’unique champ de données.
Utilisez la séquence suivante pour trier un champ de ligne par libellé :
1. Créez le tableau croisé dynamique d’exemple avec `worksheet.getPivotTables().add("=A1:C7", 1, 4)` et utilisez directement le `pivotTable` renvoyé.
2. Ajoutez `region` à la zone des lignes et `sales` à la zone des données.
3. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique soit disponible.
4. Appelez `regionField.sortBy(SortOrder.Ascending)` sur le champ de ligne.
5. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés des lignes affichées.
6. Enregistrez le classeur sous `outputAutoSortByLabel.xlsx`.
Les lignes affichées passent de l’ordre de la source `West`, `East`, `North` à l’ordre alphabétique ci-dessous.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.sortBy(AsposeCells.SortOrder.Ascending);
                pivotTable.calculateData();
                // The rendered row labels follow the sorted captions.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += worksheet.cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                labels = labels.trim();
                console.log(labels); // This prints: East North West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByLabel.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">' + labels + '</p>' +
                    '<p>Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

{{% alert color="primary" %}}
Si le champ possède déjà une configuration de tri automatique fondée sur les valeurs, l’appel à `sortBy(SortOrder)` à un argument ne modifie que la direction de cette configuration ; il ne ramène pas le champ au tri par libellé. Vérifiez `pivotField.sortSetting.isSortByLabels` pour confirmer le mode actif.
{{% /alert %}}

## **Tri par totaux généraux d’un champ de données**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` classe les éléments d’un champ de tableau croisé dynamique selon les valeurs d’un champ de données plutôt que selon leurs libellés. Lorsque `cellName` vaut `null`, les éléments sont classés selon les totaux généraux du champ de données identifié par `fieldSortedBy`.
Les données d’exemple produisent les totaux régionaux suivants : `West` totalise `60`, `East` totalise `70` et `North` totalise `80`. Un tri décroissant selon les totaux généraux place donc `North` en haut.
Utilisez la séquence suivante pour trier un champ de ligne selon les totaux généraux :
1. Créez le même tableau croisé dynamique d’exemple avec `region` dans la zone des lignes et `sales` comme unique champ de données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique soit disponible.
3. Appelez `regionField.sortBy(SortOrder.Descending, 0, null)` afin que les régions soient classées selon les totaux généraux du champ de données situé à l’index `0`.
4. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés des lignes affichées.
5. Enregistrez le classeur sous `outputAutoSortByGrandTotal.xlsx`.
Les lignes affichées passent de `West`, `East`, `North` au classement ci-dessous.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get("A1").value = "region";
                cells.get("B1").value = "quarter";
                cells.get("C1").value = "sales";
                cells.get("A2").value = "West";
                cells.get("B2").value = "Q1";
                cells.get("C2").value = 40;
                cells.get("A3").value = "East";
                cells.get("B3").value = "Q1";
                cells.get("C3").value = 10;
                cells.get("A4").value = "West";
                cells.get("B4").value = "Q2";
                cells.get("C4").value = 20;
                cells.get("A5").value = "East";
                cells.get("B5").value = "Q2";
                cells.get("C5").value = 60;
                cells.get("A6").value = "North";
                cells.get("B6").value = "Q1";
                cells.get("C6").value = 30;
                cells.get("A7").value = "North";
                cells.get("B7").value = "Q2";
                cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                // fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
                regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                pivotTable.calculateData();
                // North totals 80, East totals 70, and West totals 60.
                const tableRange = pivotTable.tableRange1;
                let labels = "";
                for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
                    labels += cells.get(row, tableRange.startColumn).stringValue + " ";
                }
                const sortedLabels = labels.trim();
                console.log(sortedLabels); // This prints: North East West
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortByGrandTotal.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    `<p>Regions sorted by descending grand total: <strong>${sortedLabels}</strong></p>` +
                    '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Tri selon une ligne ou une colonne sélectionnée**
La même surcharge à trois arguments classe les éléments selon les valeurs d’une colonne ou d’une ligne sélectionnée lorsque `cellName` désigne une cellule située dans cette colonne ou cette ligne. Toute cellule de la colonne de valeurs convient pour un champ de ligne, qu’il s’agisse d’une cellule du corps du tableau croisé dynamique, de la cellule de total général ou de la cellule d’en-tête de colonne, car Aspose.Cells détermine la colonne à laquelle elle appartient ; il en va de même pour la ligne de valeurs d’un champ de colonne. Les exemples utilisent la cellule de total général. Une cellule située en dehors des colonnes de valeurs, telle qu’une cellule de libellé de ligne ou une cellule située hors de la zone du tableau croisé dynamique, provoque une erreur signalant que l’argument est hors plage.
L’exemple place désormais `quarter` dans la zone des colonnes. Le tableau croisé dynamique affiché commence à la cellule `E2` ; les en-têtes de trimestre se trouvent donc sur la ligne `3`, les lignes consacrées aux régions occupent les lignes `4` à `6` et la ligne de total général est la ligne `7`. La colonne `G` contient les valeurs correspondant à `Q2`, ce qui fait de `G7` la cellule de total général de la colonne `Q2`.
Utilisez la séquence suivante pour trier un champ de ligne selon une colonne sélectionnée :
1. Créez le tableau croisé dynamique d’exemple avec `region` dans la zone des lignes, `quarter` dans la zone des colonnes et `sales` dans la zone des données.
2. Appelez une fois `pivotTable.calculateData()` afin que le corps du tableau croisé dynamique soit disponible.
3. Appelez `regionField.sortBy(SortOrder.Descending, 0, "G7")` afin de classer les régions selon les valeurs de la colonne `Q2`.
4. Appelez à nouveau `pivotTable.calculateData()` et lisez les libellés des lignes affichées.
5. Enregistrez le classeur sous `outputAutoSortBySelectedColumn.xlsx`.
Dans la colonne `Q2`, les valeurs sont `60` pour `East`, `50` pour `North` et `20` pour `West` ; un tri décroissant produit donc l’ordre ci-dessous.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
        });
        document.getElementById('runExample').addEventListener('click', async () => {
            const workbook = new Workbook();
            const worksheet = workbook.worksheets.get(0);
            const cells = worksheet.cells;
            cells.get("A1").value = "region";
            cells.get("B1").value = "quarter";
            cells.get("C1").value = "sales";
            cells.get("A2").value = "West";
            cells.get("B2").value = "Q1";
            cells.get("C2").value = 40;
            cells.get("A3").value = "East";
            cells.get("B3").value = "Q1";
            cells.get("C3").value = 10;
            cells.get("A4").value = "West";
            cells.get("B4").value = "Q2";
            cells.get("C4").value = 20;
            cells.get("A5").value = "East";
            cells.get("B5").value = "Q2";
            cells.get("C5").value = 60;
            cells.get("A6").value = "North";
            cells.get("B6").value = "Q1";
            cells.get("C6").value = 30;
            cells.get("A7").value = "North";
            cells.get("B7").value = "Q2";
            cells.get("C7").value = 50;
            const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
            pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
            pivotTable.calculateData();
            const regionField = pivotTable.rowFields.get(0);
            // G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
            regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
            pivotTable.calculateData();
            // East has 60, North has 50, and West has 20 in the Q2 column.
            let labels = "";
            const tableRange = pivotTable.tableRange1;
            for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
                labels += cells.get(row, tableRange.startColumn).stringValue + " ";
            }
            labels = labels.trim();
            console.log(labels); // This prints: East North West
            document.getElementById('result').textContent = labels;
            const outputData = workbook.save(SaveFormat.Xlsx);
            const blob = new Blob([outputData]);
            const downloadLink = document.getElementById('downloadLink');
            downloadLink.href = URL.createObjectURL(blob);
            downloadLink.download = "outputAutoSortBySelectedColumn.xlsx";
            downloadLink.style.display = "block";
            document.getElementById('result').innerHTML +=
                '<p style="color: green;">Done! Click the download link to get the result file.</p>';
        });
    </script>
</html>
```

Un champ de colonne est trié de la même manière, sauf que la cellule sélectionnée identifie une ligne. La colonne de total général est la colonne `H` et la ligne `West` correspond à la ligne `4` ; `H4` est donc la cellule de total général de la ligne `West`. Les valeurs de la ligne `West` sont `40` pour `Q1` et `20` pour `Q2` ; un tri décroissant selon cette ligne place donc `Q1` avant `Q2`.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
    </body>
    <script src="aspose.cells.js.min.js"></script>
    <script type="text/javascript">
        const { Workbook, SaveFormat } = AsposeCells;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            document.getElementById("runExample").addEventListener("click", () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "region";
                worksheet.cells.get("B1").value = "quarter";
                worksheet.cells.get("C1").value = "sales";
                worksheet.cells.get("A2").value = "West";
                worksheet.cells.get("B2").value = "Q1";
                worksheet.cells.get("C2").value = 40;
                worksheet.cells.get("A3").value = "East";
                worksheet.cells.get("B3").value = "Q1";
                worksheet.cells.get("C3").value = 10;
                worksheet.cells.get("A4").value = "West";
                worksheet.cells.get("B4").value = "Q2";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "East";
                worksheet.cells.get("B5").value = "Q2";
                worksheet.cells.get("C5").value = 60;
                worksheet.cells.get("A6").value = "North";
                worksheet.cells.get("B6").value = "Q1";
                worksheet.cells.get("C6").value = 30;
                worksheet.cells.get("A7").value = "North";
                worksheet.cells.get("B7").value = "Q2";
                worksheet.cells.get("C7").value = 50;
                const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const quarterField = pivotTable.columnFields.get(0);
                // H4 is the grand-total cell of the West row, so quarters rank by West values.
                quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
                pivotTable.calculateData();
                // West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
                let headers = "";
                const tableRange = pivotTable.tableRange1;
                const headerRow = tableRange.startRow + 1;
                for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
                    headers += worksheet.cells.get(headerRow, col).stringValue + " ";
                }
                const printedHeaders = headers.trim();
                console.log(printedHeaders); // This prints: Q1 Q2 Grand Total
                document.getElementById("result").innerHTML =
                    "<p>" + printedHeaders + "</p>" +
                    "<p style=\"color: green;\">Done! Click the download link to get the result file.</p>";
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputAutoSortBySelectedRow.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</html>
```

## **Obtenir les paramètres de tri automatique**
`pivotField.sortSetting` renvoie la configuration de tri automatique actuellement appliquée au champ sous forme d’objet `PivotFieldSortSetting`. Ses membres indiquent comment le champ est trié :
- `sortType` renvoie la direction du tri : `0` pour `Ascending`, `1` pour `Descending` et `2` pour `Natural`, qui conserve les éléments dans l’ordre de la source. Pour un champ nouvellement créé, la valeur renvoyée est `2`.
- `isSortByLabels` renvoie `1` lorsque les éléments sont triés selon leurs libellés et `0` dans le cas contraire.
- `sortBy` renvoie l’index démarrant à zéro du champ de données dont les valeurs classent les éléments, ou `-1` lorsque le champ est trié par libellé.
- `cell` renvoie le nom de la cellule qui identifie la colonne ou la ligne de valeurs sélectionnée, ou une chaîne vide pour les tris par libellé et les tris selon les totaux généraux ; `JSON.stringify(cell)` affiche `""`, comme le montre l’exemple ci-dessous.
- `lineTypeSortedBy` renvoie `2` (`GrandTotal`) lorsque les éléments sont classés selon les totaux généraux et `0` (`Regular`) lorsqu’ils sont classés selon une ligne ou une colonne sélectionnée. Un tri par libellé renvoie également `2`, si bien que `isSortByLabels` est le membre qui distingue les modes.
- `isSimpleSort` renvoie `1` pour un champ nouvellement créé et reste à `1` après l’application des méthodes `sortBy`.
La configuration est stockée avec le tableau croisé dynamique et est conservée lors de l’enregistrement puis du rechargement du classeur.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="UTF-8" />
        <title>Aspose.Cells PivotTable Auto Sort Example</title>
    </head>
    <body>
        <h1>Aspose.Cells PivotTable Auto Sort Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            const { Workbook, SaveFormat } = AsposeCells;
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                document.getElementById("runExample").addEventListener("click", async () => {
                    const workbook = new Workbook();
                    const worksheet = workbook.worksheets.get(0);
                    const cells = worksheet.cells;
                    cells.get("A1").value = "region";
                    cells.get("B1").value = "quarter";
                    cells.get("C1").value = "sales";
                    cells.get("A2").value = "West";
                    cells.get("B2").value = "Q1";
                    cells.get("C2").value = 40;
                    cells.get("A3").value = "East";
                    cells.get("B3").value = "Q1";
                    cells.get("C3").value = 10;
                    cells.get("A4").value = "West";
                    cells.get("B4").value = "Q2";
                    cells.get("C4").value = 20;
                    cells.get("A5").value = "East";
                    cells.get("B5").value = "Q2";
                    cells.get("C5").value = 60;
                    cells.get("A6").value = "North";
                    cells.get("B6").value = "Q1";
                    cells.get("C6").value = 30;
                    cells.get("A7").value = "North";
                    cells.get("B7").value = "Q2";
                    cells.get("C7").value = 50;
                    const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
                    pivotTable.calculateData();
                    const setting = regionField.sortSetting;
                    console.log(setting.sortType); // This prints: 1
                    console.log(setting.isSortByLabels); // This prints: 0
                    console.log(setting.sortBy); // This prints: 0
                    console.log(JSON.stringify(setting.cell)); // This prints: ""
                    console.log(setting.lineTypeSortedBy); // This prints: 2
                    console.log(setting.isSimpleSort); // This prints: 1
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    // The auto sort configuration survives saving and reloading the workbook.
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedSetting = reloadedWorkbook.worksheets
                        .get(0)
                        .pivotTables.get(0)
                        .rowFields.get(0)
                        .sortSetting;
                    console.log(reloadedSetting.sortType); // This prints: 1
                    const downloadLink = document.getElementById("downloadLink");
                    const blob = new Blob([outputData], {
                        type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                    });
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputAutoSortSettings.xlsx";
                    downloadLink.style.display = "block";
                    const details = [
                        `setting.sortType = ${setting.sortType}`,
                        `setting.isSortByLabels = ${setting.isSortByLabels}`,
                        `setting.sortBy = ${setting.sortBy}`,
                        `setting.cell = ${JSON.stringify(setting.cell)}`,
                        `setting.lineTypeSortedBy = ${setting.lineTypeSortedBy}`,
                        `setting.isSimpleSort = ${setting.isSimpleSort}`,
                        `reloadedSetting.sortType = ${reloadedSetting.sortType}`
                    ].join("\n");
                    document.getElementById("result").innerHTML =
                        '<p style="color: green;">Done! Click the download link to get the result file.</p>' +
                        '<pre style="white-space: pre-wrap;"></pre>';
                    document.querySelector("#result pre").textContent = details;
                });
            });
        </script>
    </body>
</html>
```

## **Articles connexes**
- [Regrouper les champs de tableau croisé dynamique dans le tableau croisé dynamique](/cells/fr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Développer et réduire les éléments de champ de tableau croisé dynamique](/cells/fr/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}