---
title: Modifier la disposition des champs de tableau croisé dynamique
linktitle: Modifier la disposition
description: Découvrez comment modifier la disposition imbriquée des champs de ligne d’un tableau croisé dynamique dans Aspose.Cells for JavaScript via C++, à l’aide des modes plan, compact et tabulaire, ainsi que des sous-totaux de tableau croisé dynamique configurables.
keywords: Aspose.Cells, JavaScript via C++, tableau croisé dynamique, champ de tableau croisé dynamique, showInOutlineForm, showInCompactForm, showSubtotalAtTop, mode plan, mode compact, mode tabulaire, sous-totaux
type: docs
weight: 130
url: /fr/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introduction**
Lorsque deux champs ou plus sont placés dans la zone des lignes d’un tableau croisé dynamique, par exemple `region` au-dessus de `quarter`, les éléments du champ interne sont imbriqués sous les éléments du champ externe. Les valeurs par défaut et les résultats affichés sur cette page ont été vérifiés avec Aspose.Cells for JavaScript via C++ 26.11.
Aspose.Cells contrôle cette imbrication au moyen de trois propriétés booléennes accessibles en lecture et en écriture du `PivotField` externe. Ces propriétés correspondent aux options suivantes sous l’onglet **Disposition et impression** de la boîte de dialogue Paramètres de champ d’Excel :
- `showInOutlineForm`: **Afficher les étiquettes d’élément en mode plan**
- `showInCompactForm`: **Afficher les étiquettes du champ suivant dans la même colonne (mode compact)**
- `showSubtotalAtTop`: **Afficher les sous-totaux en haut du groupe**
- **`PivotField.showInOutlineForm`**
  - Il s’agit d’une propriété booléenne accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - L’affectation de `false` à cette propriété désactive le mode plan et produit une disposition tabulaire.
  - Dans la disposition tabulaire, le premier élément imbriqué partage sa ligne avec le libellé du champ externe. Le libellé du champ externe n’est pas répété sur les lignes de détail suivantes, et chaque groupe se termine par une ligne de sous-total séparée, telle que `West Total`.
- **`PivotField.showInCompactForm`**
  - Il s’agit d’une propriété booléenne accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque la propriété vaut `true`, les libellés du champ imbriqué apparaissent dans la même colonne que ceux du champ externe.
  - L’affectation de `false` à cette propriété attribue au champ imbriqué une colonne qui lui est propre, ce qui produit une disposition en mode plan sans compactage.
  - Le mode compact est un sous-mode du mode plan. Par conséquent, `showInCompactForm` n’a d’effet sur le rendu que lorsque `showInOutlineForm` vaut `true`.
- **`PivotField.showSubtotalAtTop`**
  - Il s’agit d’une propriété booléenne accessible en lecture et en écriture.
  - Sa valeur par défaut est `true` sur un tableau croisé dynamique nouvellement créé.
  - Lorsque cette propriété vaut `true`, le sous-total d’un élément externe apparaît sur la ligne de cet élément, en haut de son groupe.
  - L’affectation de `false` à cette propriété place le sous-total après les lignes de détail du groupe, sur une ligne séparée dont le libellé est le nom de l’élément suivi du mot `Total`, tel que `West Total`.

{{% alert color="primary" %}}
Les trois propriétés interagissent entre elles. `showInCompactForm` n’a d’effet sur le rendu que lorsque `showInOutlineForm` vaut `true`, et la disposition tabulaire produite par `showInOutlineForm = false` affiche les lignes de sous-total sous leurs groupes, quelle que soit la valeur de `showSubtotalAtTop`.
{{% /alert %}}

Appliquez ces propriétés au champ de ligne externe, c’est-à-dire le champ dont les éléments contiennent le champ imbriqué. Après avoir modifié une propriété, appelez `pivotTable.calculateData()` afin que la plage affichée du tableau croisé dynamique reflète la nouvelle disposition. Les valeurs des propriétés sont stockées dans la définition du tableau croisé dynamique et sont conservées lors de l’enregistrement et du rechargement du classeur.
Aspose.Cells fournit également les raccourcis suivants, sans paramètres, qui s’appliquent à l’ensemble du tableau :
- `PivotTable.showInCompactForm()` active à la fois le mode plan et le mode compact pour tous les champs de ligne.
- `PivotTable.showInOutlineForm()` active le mode plan et désactive le mode compact pour tous les champs de ligne.
- `PivotTable.showInTabularForm()` désactive ces deux modes pour tous les champs de ligne.
`showInTabularForm()` est une méthode de `PivotTable`. Pour un champ unique, la disposition tabulaire est obtenue en affectant `false` à la propriété `showInOutlineForm` de ce champ.

## **Scénarios d’utilisation possibles**
- **Réduction de la largeur :** Un rapport comportant plusieurs champs de ligne imbriqués peut devenir très large en mode plan, car chaque champ occupe une colonne. Le mode compact conserve les libellés de ligne dans une seule colonne et permet de gagner de l’espace horizontal.
- **Production d’une liste tabulaire :** Certains lecteurs préfèrent une liste dans laquelle chaque groupe commence par le libellé du champ externe et le premier élément imbriqué côte à côte, se poursuit avec les lignes de détail restantes et se termine par une ligne de sous-total séparée. La désactivation du mode plan produit ce résultat.
- **Création de rapports de type comptable :** Un rapport comptable peut exiger que chaque sous-total suive les lignes de détail de son groupe. L’affectation de `false` à `showSubtotalAtTop` déplace chaque sous-total au bas du groupe.

## **Afficher les étiquettes imbriquées dans une colonne distincte**
`PivotField.showInCompactForm` détermine si les libellés du champ imbriqué occupent la même colonne que ceux du champ externe. Un tableau croisé dynamique créé avec Aspose.Cells utilise par défaut le mode compact.
1. Créez le classeur et le tableau croisé dynamique d’exemple.
2. Ajoutez `region`, puis `quarter`, à la zone des lignes ; ajoutez `sales` à la zone de données, puis appelez `calculateData()`.
3. Lisez la disposition compacte par défaut dans les cellules affichées.
4. Affectez `false` à la propriété `showInCompactForm` de `pivotTable.rowFields.get(0)`, puis appelez de nouveau `calculateData()`.
5. Lisez la disposition en mode plan et enregistrez le classeur sous `outputPivotFieldOutlineForm.xlsx`.
Avant la modification, la disposition est la suivante :
- `E2` contient `Row Labels`.
- `E4` contient `Q1`.
- `F3` contient `60`.
- L’étiquette du trimestre partage la colonne E avec les libellés de région, tandis que les valeurs occupent la colonne F.
- La zone affichée du tableau croisé dynamique occupe `E2:F12`.
Après avoir affecté `false` à `showInCompactForm`, les étiquettes imbriquées sont déplacées vers une colonne qui leur est propre, tandis que le mode plan reste activé. La disposition est alors la suivante :
- `F2` contient `quarter`.
- `F4` contient `Q1`.
- `G3` contient `60`.
- Les étiquettes imbriquées occupent désormais la colonne F, et les valeurs occupent la colonne G.
- La zone affichée du tableau croisé dynamique occupe désormais `E2:G12`.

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
            document.getElementById('runExample').addEventListener('click', async () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
                console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                regionField.showInCompactForm = false;
                pivotTable.calculateData();
                console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
                console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q1
                console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 60
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldOutlineForm.xlsx";
                downloadLink.style.display = "block";
                document.getElementById('result').innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
            });
        });
    </script>
</html>
```

## **Désactiver le mode plan**
`PivotField.showInOutlineForm` détermine si le champ utilise le mode plan. L’affectation de `false` à cette propriété désactive ce mode et produit une disposition tabulaire :
- Le premier élément imbriqué partage une ligne avec le libellé du champ externe.
- Le libellé du champ externe n’est pas répété sur les lignes de détail suivantes du groupe.
- Chaque groupe se termine par une ligne de sous-total séparée.
- `showInCompactForm` n’a aucun effet lorsque `showInOutlineForm` vaut `false` ; l’exemple conserve donc sa valeur par défaut.
1. Créez de nouveau le même tableau croisé dynamique d’exemple.
2. Affectez `false` à la propriété `showInOutlineForm` de `pivotTable.rowFields.get(0)`, puis appelez `calculateData()`.
3. Lisez la disposition tabulaire dans les cellules affichées.
4. Enregistrez le classeur sous `outputPivotFieldTabularLayout.xlsx`.
La disposition tabulaire occupe `E2:G12`. Ses en-têtes sont `Row Labels` dans `E2`, `quarter` dans `F2` et `Sum of sales` dans `G2`.
Le groupe West occupe les lignes 3–5 :
- `E3` contient `West`, `F3` contient `Q1` et `G3` contient `40`.
- `F4` contient `Q2` et `G4` contient `20`. Le libellé de région est absent de la ligne 4.
- `E5` contient `West Total` et `G5` contient `60`.
Le groupe East occupe les lignes 6–8 :
- `E6` contient `East`, `F6` contient `Q1` et `G6` contient `10`.
- `F7` contient `Q2` et `G7` contient `60`.
- `E8` contient `East Total` et `G8` contient `70`.
Le groupe North occupe les lignes 9–11 :
- `E9` contient `North`, `F9` contient `Q1` et `G9` contient `30`.
- `F10` contient `Q2` et `G10` contient `50`.
- `E11` contient `North Total` et `G11` contient `80`.
`E12` contient `Grand Total` et `G12` contient `210`. Dans cette disposition, des lignes de sous-total séparées apparaissent sous leurs groupes, quelle que soit la valeur de `showSubtotalAtTop`.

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
            document.getElementById('runExample').addEventListener('click', async () => {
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
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                pivotTable.calculateData();
                const regionField = pivotTable.rowFields.get(0);
                regionField.showInOutlineForm = false;
                pivotTable.calculateData();
                const outputLines = [];
                const printCell = (address) => {
                    const line = address + ": " + worksheet.cells.get(address).stringValue;
                    outputLines.push(line);
                    console.log(line);
                };
                printCell("E2"); // This prints: E2: Row Labels
                printCell("F2"); // This prints: F2: quarter
                printCell("G2"); // This prints: G2: Sum of sales
                printCell("E3"); // This prints: E3: West
                printCell("F3"); // This prints: F3: Q1
                printCell("G3"); // This prints: G3: 40
                printCell("F4"); // This prints: F4: Q2
                printCell("G4"); // This prints: G4: 20
                printCell("E5"); // This prints: E5: West Total
                printCell("G5"); // This prints: G5: 60
                printCell("E6"); // This prints: E6: East
                printCell("F6"); // This prints: F6: Q1
                printCell("G6"); // This prints: G6: 10
                printCell("F7"); // This prints: F7: Q2
                printCell("G7"); // This prints: G7: 60
                printCell("E8"); // This prints: E8: East Total
                printCell("G8"); // This prints: G8: 70
                printCell("E9"); // This prints: E9: North
                printCell("F9"); // This prints: F9: Q1
                printCell("G9"); // This prints: G9: 30
                printCell("F10"); // This prints: F10: Q2
                printCell("G10"); // This prints: G10: 50
                printCell("E11"); // This prints: E11: North Total
                printCell("G11"); // This prints: G11: 80
                printCell("E12"); // This prints: E12: Grand Total
                printCell("G12"); // This prints: G12: 210
                const result = document.getElementById('result');
                result.textContent = '';
                const pre = document.createElement('pre');
                pre.style.whiteSpace = 'pre-wrap';
                pre.textContent = outputLines.join('\n');
                result.appendChild(pre);
                const outputData = workbook.save(SaveFormat.Xlsx);
                const blob = new Blob([outputData]);
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = URL.createObjectURL(blob);
                downloadLink.download = "outputPivotFieldTabularLayout.xlsx";
                downloadLink.style.display = "block";
                const doneMessage = document.createElement('p');
                doneMessage.style.color = "green";
                doneMessage.textContent = "Done! Click the download link to get the result file.";
                result.appendChild(doneMessage);
            });
        });
    </script>
</html>
```

## **Afficher les sous-totaux sous les lignes de détail**
`PivotField.showSubtotalAtTop` détermine la position du sous-total d’un élément externe. Dans le mode compact par défaut, la propriété est `true` et le sous-total d’une région apparaît sur la ligne de cette région, en haut de son groupe. Lorsque la propriété est `false`, la ligne de la région conserve son libellé, mais ne contient aucune valeur ; les lignes de détail suivent, et une ligne séparée, telle que `West Total`, clôt le groupe.
1. Créez de nouveau le tableau croisé dynamique d’exemple et appelez `calculateData()`.
2. Imprimez `regionField.showSubtotalAtTop` et lisez `F3` afin de montrer la disposition par défaut avec les sous-totaux en haut.
3. Affectez `false` à la propriété `regionField.showSubtotalAtTop`, puis appelez de nouveau `calculateData()`.
4. Lisez la nouvelle disposition et enregistrez le classeur sous `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Rechargez le classeur enregistré, récupérez de nouveau `rowFields.get(0)`, puis lisez `showSubtotalAtTop` afin de montrer que ce réglage est stocké dans la définition du tableau croisé dynamique.
Avant la modification, la zone affichée du tableau croisé dynamique occupe `E2:F12` :
- `E3` contient `West` et `F3` contient `60`.
- `E4` contient `Q1` et `F4` contient `40`.
- `E5` contient `Q2` et `F5` contient `20`.
- `E6` contient `East`.
Après la modification, la zone affichée du tableau croisé dynamique occupe `E2:F15` :
- `E3` conserve `West`, mais `F3` est vide.
- `E4` contient `Q1`, et la valeur `40` se trouve dans `F4`.
- `E5` contient `Q2`, et la valeur `20` se trouve dans `F5`.
- `E6` contient `West Total`, et la valeur `60` se trouve dans `F6`.
- Le groupe East occupe les lignes 7–10 et se termine par `East Total` dans `E10` et `70` dans `F10`.
- Le groupe North occupe les lignes 11–14 et se termine par `North Total` dans `E14` et `80` dans `F14`.
- `E15` contient `Grand Total` et `F15` contient `210`.
Les lignes de sous-total séparées se trouvent au bas de chaque groupe. La zone affichée du tableau croisé dynamique comporte trois lignes supplémentaires, car une ligne de sous-total séparée est ajoutée à chacun des trois groupes régionaux.

```html
<!DOCTYPE html>
<html>
    <head>
        <title>Aspose.Cells Pivot Field Subtotals at Bottom Example</title>
    </head>
    <body>
        <h1>Aspose.Cells Pivot Field Subtotals at Bottom Example</h1>
        <button id="runExample">Run Example</button>
        <a id="downloadLink" style="display: none;">Download Result</a>
        <div id="result"></div>
        <script src="aspose.cells.js.min.js"></script>
        <script type="text/javascript">
            AsposeCells.onReady({
                license: "/lic/aspose.cells.enc",
                fontPath: "/fonts/",
                fontList: ["arial.ttf", "NotoSansSC-Regular.ttf"]
            }).then(() => {
                console.log("Aspose.Cells initialized");
                const { Workbook, SaveFormat } = AsposeCells;
                document.getElementById("runExample").addEventListener("click", async () => {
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
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
                    pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
                    pivotTable.calculateData();
                    const regionField = pivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: True
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
                    regionField.showSubtotalAtTop = false;
                    pivotTable.calculateData();
                    console.log("ShowSubtotalAtTop: " + (regionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop: False
                    console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
                    const f3 = worksheet.cells.get("F3").stringValue;
                    console.log("F3 is empty: " + (f3 === "" ? "True" : "False")); // This prints: F3 is empty: True
                    console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
                    console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
                    console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
                    console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
                    console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
                    console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
                    console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
                    const f7 = worksheet.cells.get("F7").stringValue;
                    console.log("F7 is empty: " + (f7 === "" ? "True" : "False")); // This prints: F7 is empty: True
                    console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
                    console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
                    console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
                    console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
                    console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
                    console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
                    console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
                    const f11 = worksheet.cells.get("F11").stringValue;
                    console.log("F11 is empty: " + (f11 === "" ? "True" : "False")); // This prints: F11 is empty: True
                    console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
                    console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
                    console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
                    console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
                    console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
                    console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
                    console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
                    console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
                    const outputData = workbook.save(SaveFormat.Xlsx);
                    const blob = new Blob([outputData]);
                    const downloadLink = document.getElementById("downloadLink");
                    downloadLink.href = URL.createObjectURL(blob);
                    downloadLink.download = "outputPivotFieldSubtotalsAtBottom.xlsx";
                    downloadLink.style.display = "block";
                    const reloadedWorkbook = new Workbook(new Uint8Array(outputData));
                    const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
                    const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
                    const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
                    console.log("ShowSubtotalAtTop after reload: " + (reloadedRegionField.showSubtotalAtTop ? "True" : "False")); // This prints: ShowSubtotalAtTop after reload: False
                    document.getElementById("result").innerHTML = '<p style="color: green;">Done! Click the download link to get the result file.</p>';
                });
            });
        </script>
    </body>
</html>
```

## **Articles connexes**
- [Tri automatique d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/auto-sort-pivot-field/)
- [Tri manuel d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/manual-sort-pivot-field/)
- [Développer et réduire les éléments d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Grouper les champs d’un tableau croisé dynamique](/cells/fr/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Regroupement discret des éléments d’un champ de tableau croisé dynamique](/cells/fr/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}