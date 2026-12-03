---
title: Manuelle Sortierung des Pivot-Felds
linktitle: Manuelle Sortierung des Pivot-Felds
description: Manuelles Sortieren von PivotTable-Feldelementen in Aspose.Cells for JavaScript via C++ mit relativen Verschiebungen, absoluten Positionen, Elementtauschen und Verschiebungen innerhalb des übergeordneten Knotens.
keywords: Aspose.Cells, JavaScript via C++, Pivot-Tabelle, Pivot-Feld, manuelle Sortierung, Pivot-Elemente, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /de/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Einführung**
Microsoft Excel ermöglicht es Benutzern, die Elemente eines PivotTable-Feldes per Drag-&-Drop an beliebige Positionen zu verschieben. Die daraus resultierende benutzerdefinierte Reihenfolge kann sowohl von der Reihenfolge der Quelldaten als auch von einer alphabetischen Sortierung abweichen.
Aspose.Cells for JavaScript via C++ 26.11 bietet mehrere aktuelle APIs zum Festlegen einer manuellen Elementreihenfolge:
- `PivotItem.move(int offset)` verschiebt ein Element um eine relative Anzahl von Positionen nach oben oder unten.
- `PivotItem.position` liest oder setzt die nullbasierte Position eines Elements innerhalb seines Feldes.
- `PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente an ihren aktuellen Positionen.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` verschiebt ein Element innerhalb seines übergeordneten Knotens, wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind.
Feldelemente werden über die `pivotItems`-Sammlung des Feldes abgerufen. Beispiel: `productField.pivotItems.get("cherry")` liefert das Element **cherry** des Feldes **product**.
Eine manuelle Reihenfolge wird beibehalten, solange das Feld nicht automatisch sortiert wird. Durch Ändern der Elementreihenfolge wird die Elementsammlung der PivotTable aktualisiert. Die dargestellten PivotTable-Zeilen zeigen die neue Reihenfolge an, nachdem `pivotTable.calculateData()` aufgerufen wurde.

{{% alert color="primary" %}}
Die folgenden Mitglieder sind veraltet und dürfen für neuen Code nicht verwendet werden:
- `PivotItem.positionInSameParentNode` ist veraltet. Verwenden Sie `pivotTable.moveItem(PivotFieldType, string[], bool, int)`, um ein Element innerhalb seines übergeordneten Knotens zu verschieben.
- `PivotItem.move(int offset, bool isSameParent)` ist veraltet. Verwenden Sie die aktuelle Ein-Argument-Variante `PivotItem.move(int)` für alle anderen Verschiebungen und `pivotTable.moveItem(...)` für Verschiebungen innerhalb eines übergeordneten Knotens.
- `PivotItem.index` ist veraltet. Verwenden Sie `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` ist veraltet. Verwenden Sie `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Mögliche Anwendungsfälle**
- Ein Status- oder Prioritätsfeld wird am besten in einer geschäftlichen Reihenfolge wie **Hoch, Mittel, Niedrig** angezeigt, die weder alphabetisch noch in der Reihenfolge der Quelldaten liegt.
- Ein Bericht muss einer festen Unternehmenssequenz folgen, beispielsweise Vertriebsgebieten oder Monaten in der Geschäftsjahresreihenfolge.
- Nur ein einzelnes Element ist falsch platziert, etwa ein neues Element, das am Anfang oder am Ende eingefügt werden soll; das Verschieben dieses Elements ist effizienter als das Sortieren des gesamten Feldes.
- Zwei Felder sind im Zeilenbereich verschachtelt, und die Elemente des inneren Feldes benötigen innerhalb einer der äußeren Gruppen eine abweichende Reihenfolge.

## **Ein Element um einen relativen Versatz verschieben**
`PivotItem.move(int offset)` ändert die Position eines Elements relativ zu seiner aktuellen Position:
- Ein negativer Versatz verschiebt das Element nach oben.
- Ein positiver Versatz verschiebt das Element nach unten.
- Ein Versatz von `0` lässt das Element an seiner aktuellen Position.
- Wenn ein Versatz das Element über die erste oder letzte Position hinaus bewegen würde, bleibt das Element an der jeweiligen Grenze stehen, anstatt eine Ausnahme zu werfen.
Alle Beispiele verwenden die folgenden Quelldaten. Jeder Abschnitt ist ein eigenständiges vollständiges Programm, das die Aspose.Cells for JavaScript via C++-Bibliothek nutzt, die Quelldaten neu erzeugt, eine eigene Arbeitsmappe und PivotTable erstellt und nicht von einem anderen Beispiel abhängt.
| Zeile | Spalte A | Spalte B | Spalte C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Verwenden Sie die folgenden Schritte, um Elemente um einen relativen Versatz zu verschieben:
1. Erzeugen Sie eine Arbeitsmappe und füllen Sie die Zellen `A1:C6` mit den Beispieldaten.
2. Erstellen Sie eine PivotTable, indem Sie das Ergebnis von `ws.pivotTables.add("=A1:C6", 1, 4)` einer `PivotTable`-Variablen zuweisen.
3. Nutzen Sie `addFieldToArea`, um **product** zum Zeilenbereich und **amount** zum Datenbereich hinzuzufügen, und rufen Sie anschließend `pivotTable.calculateData()` auf.
4. Holen Sie das `product`-Feld über `pivotTable.rowFields.get(0)`.
5. Verschieben Sie **cherry** an die Spitze mit `productField.pivotItems.get("cherry").move(-4)`.
6. Verschieben Sie **banana** um zwei Positionen nach unten mit `productField.pivotItems.get("banana").move(2)`.
7. Rufen Sie `pivotTable.calculateData()` erneut auf und lesen Sie die dargestellten Zeilenbeschriftungen aus dem PivotTable-Bereich.
8. Geben Sie die dargestellten Beschriftungen und `productField.pivotItems.get("banana").position` aus.
9. Speichern Sie die Arbeitsmappe unter `outputManualSortByMove.xlsx`.
Die dargestellte Elementreihenfolge lautet `cherry apple carrot potato banana`. Die nullbasierte Position von **banana** ist `4`.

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

## **Absolute Position eines Elements festlegen**
`PivotItem.position` ist eine nullbasierte Get/Set-Ganzzahl-Eigenschaft, die die Position eines Elements unter allen Elementen seines Feldes darstellt. Das Zuweisen einer Position verschiebt das Element an diese Position, und die Elemente zwischen alter und neuer Position rücken um eins nach.
Ein Wert unter `0` wird als erste Position interpretiert. Ein Wert, der hinter die letzte gültige Position reicht, wird als letzte Position behandelt.
`PivotField.Items` und `PivotField.OriginalItems` werden von der JavaScript-via-C++-WebAssembly-Bindung nicht befüllt. Die aktuelle Elementreihenfolge wird direkt aus der `pivotItems`-Sammlung des Feldes gelesen: iterieren Sie über `pivotItems.count` und holen Sie den `name` jedes `pivotItems.get(i)`. Um die aktuelle Reihenfolge mit der Reihenfolge der Quelldaten zu vergleichen, erfassen Sie die Namen vor dem ersten manuellen Verschieben.
Verwenden Sie die folgenden Schritte, um absolute Elementpositionen festzulegen:
1. Erzeugen Sie die Arbeitsmappe, füllen Sie die Beispieldaten und erstellen Sie die PivotTable.
2. Nutzen Sie `addFieldToArea`, um **product** zum Zeilenbereich und **amount** zum Datenbereich hinzuzufügen, und berechnen Sie anschließend die PivotTable.
3. Holen Sie das `product`-Feld und das Element **cherry**.
4. Lesen und geben Sie die anfängliche Position von **cherry** aus, die `4` beträgt.
5. Setzen Sie `cherry.position = 0`.
6. Setzen Sie `productField.pivotItems.get("apple").position = 4`.
7. Rufen Sie `pivotTable.calculateData()` auf.
8. Geben Sie die aktuelle Elementreihenfolge und die ursprüngliche Quellreihenfolge aus.
9. Geben Sie die Endposition von **cherry** aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortByPosition.xlsx`.
Die aktuelle Elementreihenfolge lautet `cherry banana carrot potato apple`. Die ursprüngliche Quellreihenfolge bleibt `apple banana carrot potato cherry`, und die Endposition von **cherry** ist `0`.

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

## **Zwei Elemente tauschen**
`PivotItemCollection.swapItem(int index1, int index2)` tauscht zwei Elemente in einem Aufruf. Es ist die einzige Überladung von `SwapItem`.
Beide Argumente sind nullbasierte Positionen in der aktuellen Reihenfolge des Feldes. Sie beziehen sich nicht auf Indexe der ursprünglichen Quelldaten. Ein Index außerhalb der Sammlung führt zu einem einfachen `Error`. Wird derselbe Index zweimal angegeben, bleibt die Reihenfolge unverändert.
Verwenden Sie die folgenden Schritte, um PivotTable-Elemente zu tauschen:
1. Erzeugen Sie die Arbeitsmappe, füllen Sie die Beispieldaten und erstellen Sie die PivotTable mit **product** im Zeilenbereich und **amount** im Datenbereich.
2. Berechnen Sie die PivotTable und holen Sie `productField.pivotItems` als `PivotItemCollection`.
3. Tauschen Sie die Positionen `0` und `4`.
4. Tauschen Sie die Positionen `1` und `3`.
5. Rufen Sie `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
6. Geben Sie die dargestellten Beschriftungen aus.
7. Speichern Sie die Arbeitsmappe unter `outputManualSortBySwap.xlsx`.
Die endgültige Reihenfolge nach dem Tausch lautet `cherry potato carrot banana apple`.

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

## **Ein Element innerhalb seines übergeordneten Knotens verschieben**
Wenn mehrere Felder im Zeilen- oder Spaltenbereich verschachtelt sind, gehört jedes Element eines inneren Feldes zu dem übergeordneten Element, das darüber angezeigt wird. `PivotItem.move` und `PivotItem.position` zählen Positionen über alle Elemente des Feldes hinweg, unabhängig vom übergeordneten Knoten. Deshalb kann ein relativer Versatz von `1` Elemente überspringen, die zu einem anderen Knoten gehören.
Verwenden Sie `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)`, um Elemente innerhalb eines übergeordneten Knotens zu ordnen:
- `region` gibt den Feldbereich an und ist entweder `AsposeCells.PivotFieldType.Row` oder `AsposeCells.PivotFieldType.Column`.
- `nodes` ist der Pfad der Elementbeschriftungen vom äußeren Element bis zu dem zu verschiebenden Element.
- Ein Pfad wie `fruit`, `cherry` identifiziert **cherry** innerhalb des Knotens **fruit**.
- Ein Pfad, der nur eine Beschriftung enthält, adressiert ein Element des äußeren Feldes.
- Ist `absolute` `true`, gibt `offset` die Zielposition innerhalb des Knotens an: `0` ist die erste Position, ein negativer Wert die letzte Position, ein Wert jenseits des letzten Geschwisterelements stoppt an der letzten Position.
- Ist `absolute` `false`, ist `offset` eine relative Positionszahl. Ein negativer Wert verschiebt das Element nach oben.
- Das Element verlässt niemals seinen übergeordneten Knoten.
- Ein Versatz oder eine Zielposition jenseits des ersten bzw. letzten Geschwisterelements stoppt an der jeweiligen Grenze.
- Wird der Pfad nicht zu einem Element des angegebenen Feldes aufgelöst, bleibt die Reihenfolge unverändert.
`pivotTable.moveItem` ist die einzige Überladung dieser Methode.
Verwenden Sie die folgenden Schritte, um Elemente innerhalb verschachtelter Zeilen-Feld-Knoten neu zu ordnen:
1. Erzeugen Sie die Arbeitsmappe und füllen Sie die Beispieldaten in `A1:C6`.
2. Erstellen Sie die PivotTable mit `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. Nutzen Sie `addFieldToArea`, um **category** und anschließend **product** zum Zeilenbereich hinzuzufügen und **amount** zum Datenbereich.
4. Rufen Sie `pivotTable.calculateData()` auf.
5. Verschieben Sie **cherry** an die erste Position innerhalb des Knotens **fruit** mit `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Verschieben Sie **potato** um eine Position nach oben innerhalb des Knotens **vegetable** mit `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Verschieben Sie den äußeren Knoten **vegetable** selbst an die Spitze mit `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Rufen Sie `pivotTable.calculateData()` auf und lesen Sie die dargestellten Zeilenbeschriftungen.
9. Geben Sie die dargestellten Beschriftungen aus.
10. Speichern Sie die Arbeitsmappe unter `outputManualSortInNode.xlsx`.
11. Laden Sie die gespeicherten Bytes mit `new Workbook(outputData)` erneut, um die geladene Arbeitsmappe zu erhalten.
12. Holen Sie die geladene PivotTable über `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, rufen Sie `calculateData()` auf, lesen Sie die Beschriftungen erneut und geben Sie sie aus, um zu demonstrieren, dass die manuelle Reihenfolge das Speichern und erneute Laden überlebt.
Die Beschriftungssequenz vor und nach dem Neuladen lautet `vegetable potato carrot fruit cherry apple banana`.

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
Eine manuelle Reihenfolge gilt, solange das Feld nicht automatisch sortiert wird. Der Aufruf `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` oder `PivotField.sortBy(AsposeCells.SortOrder.Descending)` überschreibt die manuelle Reihenfolge. Der Aufruf `PivotField.sortBy(AsposeCells.SortOrder.Natural)` stellt die manuelle Reihenfolge wieder her.
Spaltenfelder verwenden dieselben `pivotTable.moveItem`-Aufrufe wie Zeilenfelder. Beispiel: `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` verschiebt **Q2** vor das vorherige Element.
{{% /alert %}}

## **Verwandte Artikel**
- [Pivot-Feld automatisch sortieren](/cells/de/javascript-cpp/auto-sort-pivot-field/)
- [Pivot-Felder in der Pivot-Tabelle gruppieren](/cells/de/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Diskrete Gruppierung von Pivot-Feldelementen](/cells/de/javascript-cpp/discrete-group-pivot-fields/)
- [Pivot-Feldelemente erweitern und reduzieren](/cells/de/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}