---
title: Ordenación automática de campos de tabla dinámica
linktitle: Ordenación automática de campos de tabla dinámica
description: Aprenda a ordenar automáticamente un campo de tabla dinámica en una tabla dinámica de Excel por etiquetas, por los totales generales de un campo de datos o por los valores de una fila o columna seleccionada, y a recuperar la configuración de ordenación automática con Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, tabla dinámica, ordenación automática, PivotField, sortBy, SortOrder, sortSetting, total general, JavaScript, tabla dinámica de Excel
type: docs
weight: 110
url: /es/javascript-cpp/auto-sort-pivot-field/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
De forma predeterminada, un campo de tabla dinámica conserva sus elementos en el orden de origen. Aspose.Cells puede ordenar automáticamente los elementos de un campo de tabla dinámica mediante los métodos `pivotField.sortBy`, que corresponden a las opciones **AutoSort** de una tabla dinámica de Excel:
- `pivotField.sortBy(SortOrder)` ordena los elementos por sus rótulos, lo que corresponde a la ordenación por etiquetas.
- `pivotField.sortBy(sortType, fieldSortedBy, cellName)` ordena los elementos por los valores de un campo de datos. Pase `null` como argumento `cellName` para clasificar los elementos por totales generales, o pase el nombre de una celda dentro de una columna de valores o de una fila de valores para clasificar los elementos únicamente por esa columna o fila seleccionada.
- `pivotField.sortSetting` recupera la configuración de ordenación automática aplicada como un objeto `PivotFieldSortSetting`.
El argumento `fieldSortedBy` es el índice basado en cero del campo de datos cuyos valores clasifican los elementos, por lo que `0` hace referencia al primer campo del área de datos y `1` al segundo. `SortOrder` proporciona `Ascending`, `Descending` y `Natural`, donde `Natural` mantiene los elementos en su orden de origen.
Después de aplicar una ordenación, llame a `pivotTable.calculateData()` para que el área representada de la tabla dinámica refleje el nuevo orden de los elementos. La colección de elementos de tabla dinámica del campo conserva el orden de origen; solo se reordenan las filas y columnas renderizadas, por lo que los ejemplos siguientes leen las celdas renderizadas del área de la tabla dinámica.

{{% alert color="primary" %}}
`pivotField.isAutoSort`, `pivotField.isAscendSort`, `pivotField.autoSortField` y `pivotField.nonAutoSortDefault` están obsoletos. Las sobrecargas `sortBy(SortOrder, number)` de dos argumentos y `sortBy(SortOrder, number, PivotLineType, cellName)` de cuatro argumentos también están obsoletas. Utilice en su lugar los métodos `sortBy` de uno y tres argumentos junto con `pivotField.sortSetting`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que enumera regiones en el orden de origen es difícil de analizar. Ordenar alfabéticamente el campo de fila por etiqueta produce un orden estable y predecible.
- Un informe de ventas se lee mejor cuando los resultados más destacados aparecen primero. Ordenar un campo de fila por los totales generales de un campo de datos en orden descendente sitúa el total más alto en la parte superior.
- Cuando una tabla dinámica coloca un campo en el área de columnas, la clasificación relevante suele corresponder a una sola fila, como las cifras de un único trimestre o una única región. Ordenar por una fila o columna seleccionada clasifica los elementos por los valores de esa fila o columna concreta en lugar de por los totales generales.
- Un flujo de trabajo que vuelve a abrir libros de trabajo guardados puede verificar una configuración de ordenación automática existente mediante `pivotField.sortSetting` sin volver a aplicar ninguna ordenación.

## **Ordenar por etiqueta**
`pivotField.sortBy(SortOrder)` ordena los elementos de un campo de tabla dinámica por sus rótulos. Al aplicarse a un campo de fila, las etiquetas de fila aparecen en orden alfabético ascendente después de llamar a `pivotTable.calculateData()`.
Los datos de ejemplo contienen tres regiones en un orden de origen no alfabético: `West`, `East` y `North`. La columna `sales` es el único campo de datos.
Utilice la siguiente secuencia para ordenar un campo de fila por etiqueta:
1. Cree la tabla dinámica de ejemplo con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` y utilice directamente el `pivotTable` devuelto.
2. Añada `region` al área de filas y `sales` al área de datos.
3. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
4. Llame a `regionField.sortBy(SortOrder.Ascending)` en el campo de fila.
5. Llame de nuevo a `pivotTable.calculateData()` y lea las etiquetas de fila renderizadas.
6. Guarde el libro de trabajo como `outputAutoSortByLabel.xlsx`.
Las filas renderizadas cambian del orden de origen `West`, `East`, `North` al orden alfabético que se muestra a continuación.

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
Si el campo ya tiene una configuración de ordenación automática basada en valores, la llamada `sortBy(SortOrder)` de un argumento solo cambia el sentido de esa configuración; no devuelve el campo a la ordenación por etiquetas. Consulte `pivotField.sortSetting.isSortByLabels` para confirmar qué modo está activo.
{{% /alert %}}

## **Ordenar por totales generales de un campo de datos**
`pivotField.sortBy(sortType, fieldSortedBy, cellName)` clasifica los elementos de un campo de tabla dinámica por los valores de un campo de datos en lugar de por sus rótulos. Cuando `cellName` es `null`, los elementos se clasifican por los totales generales del campo de datos identificado por `fieldSortedBy`.
Los datos de ejemplo producen los totales regionales `West` con `60`, `East` con `70` y `North` con `80`. Por lo tanto, una ordenación descendente por totales generales sitúa `North` en la parte superior.
Utilice la siguiente secuencia para ordenar un campo de fila por totales generales:
1. Cree la misma tabla dinámica de ejemplo con `region` en el área de filas y `sales` como único campo de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.Descending, 0, null)` para que el campo de datos en el índice `0` clasifique las regiones por sus totales generales.
4. Llame de nuevo a `pivotTable.calculateData()` y lea las etiquetas de fila renderizadas.
5. Guarde el libro de trabajo como `outputAutoSortByGrandTotal.xlsx`.
Las filas renderizadas cambian de `West`, `East`, `North` a la clasificación que se muestra a continuación.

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

## **Ordenar por una fila o columna seleccionada**
La misma sobrecarga de tres argumentos clasifica los elementos por los valores de una columna o fila seleccionada cuando `cellName` indica una celda dentro de esa columna o fila. Cualquier celda de la columna de valores funciona para un campo de fila, ya sea una celda del cuerpo, la celda de total general o la celda del encabezado de columna, porque Aspose.Cells resuelve la celda a su columna; lo mismo se aplica a una fila de valores para un campo de columna. Los ejemplos utilizan la celda de total general. Una celda fuera de las columnas de valores, como una celda de etiqueta de fila o una celda fuera del área de la tabla dinámica, provoca un error de argumento fuera de rango.
Ahora, los datos de ejemplo colocan `quarter` en el área de columnas. La tabla dinámica representada comienza en la celda `E2`, por lo que los encabezados de trimestre se encuentran en la fila `3`, las filas de regiones ocupan las filas `4` a `6` y la fila de total general es la fila `7`. La columna `G` contiene los valores de `Q2`, lo que convierte `G7` en la celda de total general de la columna `Q2`.
Utilice la siguiente secuencia para ordenar un campo de fila por una columna seleccionada:
1. Cree la tabla dinámica de ejemplo con `region` en el área de filas, `quarter` en el área de columnas y `sales` en el área de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.Descending, 0, "G7")` para clasificar las regiones por los valores de la columna `Q2`.
4. Llame de nuevo a `pivotTable.calculateData()` y lea las etiquetas de fila renderizadas.
5. Guarde el libro de trabajo como `outputAutoSortBySelectedColumn.xlsx`.
Los valores de `Q2` son `East` con `60`, `North` con `50` y `West` con `20`, por lo que una ordenación descendente produce el orden que se muestra a continuación.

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

Un campo de columna se ordena de la misma manera, salvo que la celda seleccionada identifica una fila. La columna de total general es la columna `H`, y la fila `West` es la fila `4`, por lo que `H4` es la celda de total general de la fila `West`. La fila `West` contiene `Q1` con `40` y `Q2` con `20`, por lo que una ordenación descendente por esa fila sitúa `Q1` antes que `Q2`.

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

## **Obtener la configuración de ordenación automática**
`pivotField.sortSetting` devuelve la configuración de ordenación automática aplicada actualmente al campo como un objeto `PivotFieldSortSetting`. Sus miembros indican cómo se ordena el campo:
- `sortType` devuelve el sentido de ordenación: `0` para `Ascending`, `1` para `Descending` y `2` para `Natural`, que mantiene los elementos en su orden de origen. Un campo nuevo devuelve `2`.
- `isSortByLabels` devuelve `1` cuando los elementos se ordenan por sus rótulos y `0` en caso contrario.
- `sortBy` devuelve el índice basado en cero del campo de datos cuyos valores clasifican los elementos, o `-1` cuando el campo se ordena por etiquetas.
- `cell` devuelve el nombre de la celda que identifica la columna o fila de valores seleccionada, o una cadena vacía para ordenaciones por etiquetas y por totales generales; `JSON.stringify(cell)` imprime `""`, como se muestra en el ejemplo siguiente.
- `lineTypeSortedBy` devuelve `2` (`GrandTotal`) cuando los elementos se clasifican por totales generales y `0` (`Regular`) cuando se clasifican por una fila o columna seleccionada. Una ordenación por etiquetas también devuelve `2`, por lo que `isSortByLabels` es el miembro que distingue los modos.
- `isSimpleSort` devuelve `1` para un campo nuevo y sigue devolviendo `1` después de aplicar los métodos `sortBy`.
La configuración se almacena con la tabla dinámica y se conserva al guardar y volver a cargar el libro de trabajo.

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

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/javascript-cpp/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/javascript-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="javascript-cpp" >}}