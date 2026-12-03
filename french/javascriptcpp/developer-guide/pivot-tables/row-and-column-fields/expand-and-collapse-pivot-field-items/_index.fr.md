---
title: Développer et réduire les éléments de champ de tableau croisé dynamique
linktitle: Développer et réduire
description: Découvrez comment développer ou réduire les éléments d’un champ de tableau croisé dynamique dans un tableau croisé dynamique Excel, gérer les détails de tous les éléments d’un champ de tableau croisé dynamique et contrôler les boutons de développement et de réduction avec Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, tableau croisé dynamique, développer, réduire, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tableau croisé dynamique Excel
type: docs
weight: 100
url: /fr/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Un tableau croisé dynamique contenant plusieurs champs dans la zone des lignes affiche une structure hiérarchique. Dans une structure qui contient un champ `category` externe et un champ `product` interne, chaque élément de catégorie contient les éléments de produit correspondants ci-dessous.
Aspose.Cells fournit trois contrôles distincts pour gérer cette structure hiérarchique :
- `PivotItem.isDetailHidden` contrôle l’état développé ou réduit d’un élément individuel de tableau croisé dynamique.
- `PivotField.showAllDetails()` et `PivotField.hideAllDetails()` contrôlent les détails de tous les éléments d’un champ.
- `PivotTable.showDrill` contrôle l’apparition des boutons `+` et `-` de développement et de réduction dans la zone des libellés de ligne.
Définir `showDrill` sur `false` masque les boutons de développement, mais ne développe ni ne réduit aucun élément du tableau croisé dynamique.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` et `PivotField.hideAllDetails()` sont des méthodes sans paramètre et doivent être appelées sur l’instance `PivotField` visée.
{{% /alert %}}

## **Scénarios d’utilisation possibles**
- Un tableau croisé dynamique contenant au moins deux champs dans la zone des lignes, tels que `category` et `product`, affiche chaque élément de catégorie externe avec ses éléments de produit internes ci-dessous.
- Les structures hiérarchiques volumineuses peuvent devenir difficiles à parcourir. La réduction de certains éléments produit un rapport axé sur les synthèses, tout en permettant aux utilisateurs de développer les éléments pertinents au besoin.
- Aspose.Cells prend en charge le contrôle au niveau de l’élément via `PivotItem.isDetailHidden`, le contrôle de tous les éléments d’un champ via `PivotField.showAllDetails()` et `PivotField.hideAllDetails()`, ainsi que la visibilité des boutons de développement et de réduction via `PivotTable.showDrill`.

## **Développer ou réduire un seul élément de tableau croisé dynamique**
`PivotItem.isDetailHidden` est une propriété booléenne modifiable. Définissez-la sur `true` pour réduire un élément et masquer les lignes apportées par le champ de ligne interne. Définissez-la sur `false` pour développer l’élément et afficher de nouveau ces lignes.
La structure d’exemple utilise `category` comme champ de ligne externe et `product` comme champ de ligne interne. Récupérez l’élément `fruit` dans la collection d’éléments du tableau croisé dynamique, par exemple avec `field.getPivotItems().get("fruit")`.
Utilisez la séquence suivante pour contrôler un élément individuel :
1. Créez le tableau croisé dynamique d’exemple avec `sheet.getPivotTables().add("=A1:C6", 1, 4)` et utilisez directement le `PivotTable` renvoyé.
2. Ajoutez `category` à la zone des lignes, puis `product`. Ajoutez `amount` à la zone de données.
3. Obtenez le `PivotField` `category` dans la collection des champs de ligne du tableau croisé dynamique.
4. Définissez `field.getPivotItems().get("fruit").isDetailHidden` sur `true` afin de réduire uniquement l’élément `fruit`.
5. Appelez `pivotTable.calculateData()` pour actualiser la mise en page affichée du tableau croisé dynamique.
6. Relisez `field.getPivotItems().get("fruit").isDetailHidden` et vérifiez que sa valeur est `true`.
7. Enregistrez le classeur sous `outputExpandCollapsePivotItem.xlsx`.
Pour développer le même élément ultérieurement, définissez sa propriété `isDetailHidden` sur `false` et appelez de nouveau `pivotTable.calculateData()`.
La disposition attendue avant de réduire `fruit` est la suivante :
- `fruit` affiche un sous-total de `105` et présente `apple` avec `50`, `banana` avec `30` et `cherry` avec `25`.
- `vegetable` affiche un sous-total de `60` et présente `carrot` avec `20` et `potato` avec `40`.
- `Grand Total` est égal à `165`.
Après avoir réduit uniquement `fruit` :
- Les lignes subordonnées à `fruit` sont masquées et la ligne `fruit` affiche `105`.
- `vegetable` reste développé et affiche `60`, avec `carrot` qui affiche `20` et `potato` qui affiche `40`.
- `Grand Total` reste égal à `165`.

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
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            document.getElementById("runExample").addEventListener("click", async () => {
                const { AsposeCells } = require("aspose.cells.js");
                const { Workbook, SaveFormat } = AsposeCells;
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                const cells = worksheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                pivotTable.calculateData();
                const categoryField = pivotTable.rowFields.get(0);
                const fruitItem = categoryField.pivotItems.get("fruit");
                fruitItem.isDetailHidden = true;
                pivotTable.calculateData();
                // The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
                const isDetailHidden = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(isDetailHidden ? "True" : "False"); // This prints: True
                const outputData = workbook.save(SaveFormat.Xlsx);
                if (!outputData || outputData.byteLength === 0) {
                    throw new Error("The output workbook was not created.");
                }
                const blob = new Blob([outputData], {
                    type: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
                });
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotItem.xlsx";
                downloadLink.style.display = "block";
                document.getElementById("result").innerHTML =
                    '<p style="color: green;">The fruit pivot item is collapsed. Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Développer ou réduire tous les éléments d’un champ de tableau croisé dynamique**
`PivotField.hideAllDetails()` réduit tous les éléments du champ sélectionné, tandis que `PivotField.showAllDetails()` développe tous les éléments précédemment réduits dans ce champ. Les deux méthodes n’acceptent aucun argument.
Appliquez l’opération au champ externe `category` afin que les éléments internes de `product`, situés sous chaque catégorie, soient réduits ou développés. Appelez `pivotTable.calculateData()` après chaque opération pour actualiser la mise en page affichée.
Utilisez la séquence suivante pour contrôler un champ entier :
1. Créez le même tableau croisé dynamique d’exemple, en plaçant `category` puis `product` dans la zone des lignes, dans cet ordre, et `amount` dans la zone de données.
2. Obtenez le `PivotField` `category` dans la collection des champs de ligne.
3. Appelez `categoryField.hideAllDetails()` sans argument.
4. Appelez `pivotTable.calculateData()`.
5. Confirmez que seuls `fruit` avec `105`, `vegetable` avec `60` et `Grand Total` avec `165` restent visibles.
6. Appelez `categoryField.showAllDetails()` sans argument.
7. Appelez de nouveau `pivotTable.calculateData()`.
8. Confirmez que la structure hiérarchique complète est restaurée.
9. Enregistrez le classeur sous `outputExpandCollapsePivotField.xlsx`.
La structure hiérarchique restaurée contient `fruit` avec `105`, `apple` avec `50`, `banana` avec `30`, `cherry` avec `25`, `vegetable` avec `60`, `carrot` avec `20`, `potato` avec `40` et `Grand Total` avec `165`.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8" />
    <title>Aspose.Cells Example</title>
</head>
<body>
    <h1>Aspose.Cells Example</h1>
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
                const sheet = workbook.worksheets.get(0);
                const cells = sheet.cells;
                cells.get(0, 0).value = "category";
                cells.get(0, 1).value = "product";
                cells.get(0, 2).value = "amount";
                cells.get(1, 0).value = "fruit";
                cells.get(1, 1).value = "apple";
                cells.get(1, 2).value = 50;
                cells.get(2, 0).value = "fruit";
                cells.get(2, 1).value = "banana";
                cells.get(2, 2).value = 30;
                cells.get(3, 0).value = "vegetable";
                cells.get(3, 1).value = "carrot";
                cells.get(3, 2).value = 20;
                cells.get(4, 0).value = "vegetable";
                cells.get(4, 1).value = "potato";
                cells.get(4, 2).value = 40;
                cells.get(5, 0).value = "fruit";
                cells.get(5, 1).value = "cherry";
                cells.get(5, 2).value = 25;
                const pivotTable = sheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                const categoryField = pivotTable.rowFields.get(0);
                categoryField.hideAllDetails();
                pivotTable.calculateData();
                // Every category item is collapsed after HideAllDetails.
                const fruitHiddenAfterCollapse = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                const vegetableHiddenAfterCollapse = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterCollapse ? "True" : "False"}`); // This prints: True
                categoryField.showAllDetails();
                pivotTable.calculateData();
                // Every category item is expanded again after ShowAllDetails.
                const fruitHiddenAfterExpand = categoryField.pivotItems.get("fruit").isDetailHidden;
                console.log(`fruit IsDetailHidden: ${fruitHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                const vegetableHiddenAfterExpand = categoryField.pivotItems.get("vegetable").isDetailHidden;
                console.log(`vegetable IsDetailHidden: ${vegetableHiddenAfterExpand ? "True" : "False"}`); // This prints: False
                document.getElementById("result").innerHTML = `
                    <p style="color: green;">
                        fruit IsDetailHidden after collapse: ${fruitHiddenAfterCollapse ? "True" : "False"}<br />
                        vegetable IsDetailHidden after collapse: ${vegetableHiddenAfterCollapse ? "True" : "False"}<br />
                        fruit IsDetailHidden after expand: ${fruitHiddenAfterExpand ? "True" : "False"}<br />
                        vegetable IsDetailHidden after expand: ${vegetableHiddenAfterExpand ? "True" : "False"}
                    </p>
                    <p style="color: green;">Done! Click the download link to get the result file.</p>
                `;
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById("downloadLink");
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputExpandCollapsePivotField.xlsx";
                downloadLink.style.display = "block";
            });
        });
    </script>
</body>
</html>
```

## **Afficher ou masquer les boutons de développement/réduction**
`PivotTable.showDrill` est une propriété booléenne dont la valeur par défaut est `true`. Elle correspond à l’option **Afficher les boutons de développement/réduction** d’Excel, accessible dans les options du tableau croisé dynamique.
Définissez `showDrill` sur `false` pour masquer les boutons de développement et de réduction (`+` et `-`) à côté des libellés de ligne. La propriété est enregistrée dans la définition du tableau croisé dynamique sous forme d’attribut `showDrill` et est conservée lors de l’enregistrement et du rechargement du classeur.
`showDrill` contrôle uniquement la visibilité des boutons. Il ne modifie pas l’état développé ou réduit des éléments du tableau croisé dynamique. Ne le confondez pas avec `enableDrilldown`, qui contrôle l’accès détaillé par double-clic aux lignes source, plutôt que l’affichage des contrôles de développement de la structure hiérarchique.
Utilisez la séquence suivante pour masquer les boutons et vérifier que le paramètre est conservé :
1. Créez le même tableau croisé dynamique d’exemple, avec `category` et `product` dans la zone des lignes dans cet ordre et `amount` dans la zone de données.
2. Confirmez que la valeur `showDrill` du nouveau tableau croisé dynamique est `true`.
3. Définissez `pivotTable.showDrill` sur `false` sans modifier `enableDrilldown`.
4. Appelez `pivotTable.calculateData()` pour actualiser la mise en page affichée du tableau croisé dynamique.
5. Enregistrez le classeur sous `outputShowDrillButtons.xlsx`.
6. Rouvrez le classeur enregistré, examinez le premier tableau croisé dynamique de sa première feuille de calcul et vérifiez que `showDrill` reste défini sur `false`.
Les boutons `+` et `-` n’apparaissent plus à côté des libellés de ligne. Les éléments du tableau croisé dynamique conservent leur état actuel de développement ou de réduction. Comme l’exemple ne réduit explicitement aucun élément, la structure hiérarchique reste développée.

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
        const runButton = document.getElementById('runExample');
        runButton.disabled = true;
        AsposeCells.onReady({
            license: "/lic/aspose.cells.enc",
            fontPath: "/fonts/",
            fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
        }).then(() => {
            console.log("Aspose.Cells initialized");
            runButton.disabled = false;
            runButton.addEventListener('click', async () => {
                const workbook = new Workbook();
                const worksheet = workbook.worksheets.get(0);
                worksheet.cells.get("A1").value = "category";
                worksheet.cells.get("B1").value = "product";
                worksheet.cells.get("C1").value = "amount";
                worksheet.cells.get("A2").value = "fruit";
                worksheet.cells.get("B2").value = "apple";
                worksheet.cells.get("C2").value = 50;
                worksheet.cells.get("A3").value = "fruit";
                worksheet.cells.get("B3").value = "banana";
                worksheet.cells.get("C3").value = 30;
                worksheet.cells.get("A4").value = "vegetable";
                worksheet.cells.get("B4").value = "carrot";
                worksheet.cells.get("C4").value = 20;
                worksheet.cells.get("A5").value = "vegetable";
                worksheet.cells.get("B5").value = "potato";
                worksheet.cells.get("C5").value = 40;
                worksheet.cells.get("A6").value = "fruit";
                worksheet.cells.get("B6").value = "cherry";
                worksheet.cells.get("C6").value = 25;
                const pivotTable = worksheet.pivotTables.add("=A1:C6", 1, 4);
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
                // A new PivotTable shows the expand/collapse buttons by default.
                console.log(pivotTable.showDrill ? "True" : "False"); // This prints: True
                pivotTable.showDrill = false;
                pivotTable.calculateData();
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const reloadedWorkbook = new Workbook(new Uint8Array(await blob.arrayBuffer()));
                const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                // ShowDrill stays disabled after the workbook is saved and reloaded.
                console.log(reloadedPivotTable.showDrill ? "True" : "False"); // This prints: False
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputShowDrillButtons.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML =
                    '<p style="color: green;">Done! Drill buttons are disabled, and the setting was preserved after saving and reloading. Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Articles connexes**
- [Regrouper les champs dans le tableau croisé dynamique](/cells/fr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/discrete-group-pivot-fields/)
- [Afficher ou filtrer les 10 premiers éléments dans un tableau croisé dynamique](/cells/fr/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Actualiser le tableau croisé dynamique](/cells/fr/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}