---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos del campo de tabla dinámica en Aspose.Cells for JavaScript via C++ usando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, JavaScript via C++, tabla dinámica, campo de tabla dinámica, ordenación manual, elementos dinámicos, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /es/javascript-cpp/manual-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos de origen como de un orden alfabético.
Aspose.Cells for JavaScript via C++ 26.11 ofrece varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.move(int offset)` mueve un elemento arriba o abajo un número relativo de posiciones.
- `PivotItem.position` obtiene o establece la posición basada en cero de un elemento dentro de su campo.
- `PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `pivotItems` del campo. Por ejemplo, `productField.pivotItems.get("cherry")` devuelve el elemento `cherry` del campo `product`.
Un orden manual se respeta mientras el campo no está ordenado automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas representadas de la tabla dinámica muestran el nuevo orden después de llamar a `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.positionInSameParentNode` está obsoleto. Use `pivotTable.moveItem(PivotFieldType, string[], bool, int)` para mover un elemento dentro de su nodo padre.
- `PivotItem.move(int offset, bool isSameParent)` está obsoleto. Use la versión de un argumento `PivotItem.move(int)` para todos los demás movimientos y `pivotTable.moveItem(...)` para movimientos dentro de un nodo padre.
- `PivotItem.index` está obsoleto. Use `PivotItem.position`.
- `PivotItemCollection.changeitemsOrder(int, int)` está obsoleto. Use `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se lee mejor en un orden de negocio como **Alto, Medio, Bajo**, que no es ni alfabético ni el orden de los datos de origen.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden fiscal.
- Solo un elemento está fuera de lugar, como un nuevo elemento que debe estar al principio o al final, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas, y los elementos del campo interno necesitan un orden diferente dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.move(int offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo lo mueve hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento intentara mover el elemento más allá de la primera o última posición, el elemento se detiene en ese límite sin lanzar una excepción.
Todos los ejemplos usan los siguientes datos de origen. Cada ejemplo es un programa independiente completo que usa la biblioteca Aspose.Cells for JavaScript via C++, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
| Fila | Columna A | Columna B | Columna C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilice los siguientes pasos para mover elementos mediante un desplazamiento relativo:
1. Cree un libro de trabajo y llene las celdas `A1:C6` con los datos de muestra comunes.
2. Cree una tabla dinámica asignando el resultado de `ws.pivotTables.add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Use `addFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego llame a `pivotTable.calculateData()`.
4. Obtenga el campo `product` a través de `pivotTable.rowFields.get(0)`.
5. Mueva `cherry` a la parte superior con `productField.pivotItems.get("cherry").move(-4)`.
6. Mueva `banana` hacia abajo dos posiciones con `productField.pivotItems.get("banana").move(2)`.
7. Llame nuevamente a `pivotTable.calculateData()` y lea las etiquetas de fila representadas desde el rango de la tabla dinámica.
8. Imprima las etiquetas representadas y `productField.pivotItems.get("banana").position`.
9. Guarde el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representados es `cherry apple carrot potato banana`. La posición basada en cero de `banana` es `4`.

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

## **Establecer la posición absoluta de un elemento**
`PivotItem.position` es una propiedad entera de lectura/escritura basada en cero que representa la posición de un elemento entre todos los elementos de su campo. Asignar una posición mueve el elemento a esa posición, y los elementos entre su posición antigua y la nueva se desplazan una posición.
Un valor inferior a `0` se trata como la primera posición. Un valor superior a la última posición válida se trata como la última posición.
`PivotField.Items` y `PivotField.OriginalItems` no se rellenan mediante la vinculación WebAssembly de JavaScript via C++. El orden actual de los elementos se lee directamente de la colección `pivotItems` del campo: itere `pivotItems.count` elementos y tome el `name` de cada `pivotItems.get(i)`. Para comparar el orden actual con el orden de los datos de origen, capture los nombres antes del primer movimiento manual.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Cree el libro de trabajo, llene los datos de muestra comunes y cree la tabla dinámica.
2. Use `addFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego calcule la tabla dinámica.
3. Obtenga el campo `product` y su elemento `cherry`.
4. Lea e imprima la posición inicial de `cherry`, que es `4`.
5. Asigne `cherry.position = 0`.
6. Asigne `productField.pivotItems.get("apple").position = 4`.
7. Llame a `pivotTable.calculateData()`.
8. Imprima el orden actual de los elementos y el orden original de los datos de origen.
9. Imprima la posición final de `cherry`.
10. Guarde el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de los datos de origen permanece `apple banana carrot potato cherry`, y la posición final de `cherry` es `0`.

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

## **Intercambiar dos elementos**
`PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en una única llamada. Es la única sobrecarga de `SwapItem`.
Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No se refieren a índices en los datos de origen originales. Un índice fuera de la colección provoca un `Error` simple. Proporcionar el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Cree el libro de trabajo, llene los datos de muestra comunes y cree la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcule la tabla dinámica y obtenga `productField.pivotItems` como una `PivotItemCollection`.
3. Intercambie las posiciones `0` y `4`.
4. Intercambie las posiciones `1` y `3`.
5. Llame a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
6. Imprima las etiquetas representadas.
7. Guarde el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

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

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra encima de él. `PivotItem.move` y `PivotItem.position` cuentan posiciones en todos los elementos del campo, sin importar el nodo padre. En consecuencia, un desplazamiento relativo de `1` puede saltar elementos que pertenecen a otro nodo.
Use `pivotTable.moveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y es `AsposeCells.PivotFieldType.Row` o `AsposeCells.PivotFieldType.Column`.
- `nodes` es la ruta de los subtítulos de los elementos desde el elemento externo hasta el elemento que se moverá.
- Una ruta como `fruit`, `cherry` identifica `cherry` dentro del nodo `fruit`.
- Una ruta que contiene un solo subtítulo direcciona un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor más allá del último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`pivotTable.moveItem` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Cree el libro de trabajo y llene los datos de muestra comunes en `A1:C6`.
2. Cree la tabla dinámica con `ws.pivotTables.add("=A1:C6", 1, 4)`.
3. Use `addFieldToArea` para agregar `category` y luego `product` al área de filas, y agregue `amount` al área de datos.
4. Llame a `pivotTable.calculateData()`.
5. Mueva `cherry` a la primera posición dentro del nodo `fruit` con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["fruit", "cherry"], true, 0)`.
6. Mueva `potato` una posición arriba dentro del nodo `vegetable` con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable", "potato"], false, -1)`.
7. Mueva el nodo externo `vegetable` mismo a la parte superior con `pivotTable.moveItem(AsposeCells.PivotFieldType.Row, ["vegetable"], true, 0)`.
8. Llame a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
9. Imprima las etiquetas representadas.
10. Guarde el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Recargue los bytes guardados con `new Workbook(outputData)` para obtener el libro de trabajo recargado.
12. Obtenga la tabla dinámica recargada con `reloadedWorkbook.worksheets.get(0).pivotTables.get(0)`, llame a `calculateData()`, lea nuevamente las etiquetas y imprímalas para demostrar que el orden manual sobrevive al guardado y recarga.
La secuencia de etiquetas representadas antes y después de recargar es `vegetable potato carrot fruit cherry apple banana`.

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
Un orden manual se aplica mientras el campo no está ordenado automáticamente. Llamar a `PivotField.sortBy(AsposeCells.SortOrder.Ascending)` o `PivotField.sortBy(AsposeCells.SortOrder.Descending)` sobrescribe el orden manual. Llamar a `PivotField.sortBy(AsposeCells.SortOrder.Natural)` vuelve al orden manual.
Los campos de columna usan las mismas llamadas `pivotTable.moveItem` que los campos de fila. Por ejemplo, `pivotTable.moveItem(AsposeCells.PivotFieldType.Column, ["Q2"], false, -1)` mueve `Q2` antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/javascript-cpp/auto-sort-pivot-field/)
- [Agrupar Campos Dinámicos en la tabla dinámica](/cells/es/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/javascript-cpp/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}