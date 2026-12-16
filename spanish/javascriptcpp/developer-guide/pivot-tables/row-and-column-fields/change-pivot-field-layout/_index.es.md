---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar el diseño de los campos de fila anidados de una tabla dinámica en Aspose.Cells for JavaScript via C++ mediante las formas de esquema, compacta y tabular, y a configurar los subtotales de la tabla dinámica.
keywords: Aspose.Cells, JavaScript via C++, tabla dinámica, campo de tabla dinámica, showInOutlineForm, showInCompactForm, showSubtotalAtTop, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/javascript-cpp/change-pivot-field-layout/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una tabla dinámica, como `region` por encima de `quarter`, los elementos del campo interior se anidan bajo los elementos del campo exterior. Los valores predeterminados y la representación de los resultados que se muestran en esta página se comprobaron con Aspose.Cells for JavaScript via C++ 26.11.
Aspose.Cells controla este anidamiento mediante tres propiedades booleanas de lectura y escritura del `PivotField` exterior. Estas propiedades corresponden a las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `showInOutlineForm`: **Mostrar etiquetas de elementos en forma de esquema**
- `showInCompactForm`: **Mostrar etiquetas del siguiente campo en la misma columna (forma compacta)**
- `showSubtotalAtTop`: **Mostrar subtotales en la parte superior del grupo**
- **`PivotField.showInOutlineForm`**
  - Se trata de una propiedad booleana de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Al establecer su valor en `false`, se desactiva el diseño de esquema y se genera el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta del campo exterior; esta etiqueta no se repite en las filas de detalle posteriores y cada grupo finaliza con una fila de subtotal independiente, como `West Total`.
- **`PivotField.showInCompactForm`**
  - Se trata de una propiedad booleana de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Mientras su valor sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las del campo exterior.
  - Al establecer su valor en `false`, el campo anidado obtiene una columna propia, lo que produce la forma de esquema no compacta.
  - La forma compacta es un modo secundario del diseño de esquema. Por lo tanto, `showInCompactForm` afecta al renderizado solo mientras `showInOutlineForm` sea `true`.
- **`PivotField.showSubtotalAtTop`**
  - Se trata de una propiedad booleana de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Cuando su valor es `true`, el subtotal de un elemento exterior aparece en la fila del propio elemento, en la parte superior de su grupo.
  - Al establecer su valor en `false`, el subtotal se coloca después de las filas de detalle del grupo, en una fila independiente cuya etiqueta combina el nombre del elemento y la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Las tres propiedades interactúan. `showInCompactForm` afecta al renderizado solo mientras `showInOutlineForm` sea `true`, y el diseño tabular generado al establecer `showInOutlineForm = false` muestra las filas de subtotal debajo de sus grupos, independientemente del valor de `showSubtotalAtTop`.
{{% /alert %}}

Aplique estas propiedades al campo de fila exterior, es decir, al campo cuyos elementos contienen el campo anidado. Después de cambiar una propiedad, llame a `pivotTable.calculateData()` para que el nuevo diseño se refleje en el rango generado de la tabla dinámica. Los valores de las propiedades se almacenan en la definición de la tabla dinámica y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también proporciona los siguientes accesos directos para toda la tabla y sin parámetros:
- `PivotTable.showInCompactForm()` activa la forma de esquema y la forma compacta para todos los campos de fila.
- `PivotTable.showInOutlineForm()` activa la forma de esquema y desactiva la forma compacta para todos los campos de fila.
- `PivotTable.showInTabularForm()` desactiva ambas formas para todos los campos de fila.
`showInTabularForm()` es un método de `PivotTable`. Para un solo campo, el diseño tabular se obtiene al establecer en `false` la propiedad `showInOutlineForm` de ese campo.

## **Posibles escenarios de uso**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados se vuelve ancho en la forma de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Producir un listado tabular:** Algunos usuarios prefieren un listado en el que cada grupo comienza con la etiqueta del campo exterior y el primer elemento interior, uno al lado del otro, seguido de las filas de detalle restantes y finalizado con una fila de subtotal independiente. Al desactivar el diseño de esquema, se obtiene este resultado.
- **Crear informes de estilo contable:** Un informe contable puede requerir que cada subtotal aparezca después de las filas de detalle de su grupo. Al establecer `showSubtotalAtTop` en `false`, cada subtotal se mueve a la parte inferior del grupo.

## **Mostrar las etiquetas anidadas en una columna independiente**
`PivotField.showInCompactForm` controla si las etiquetas del campo anidado comparten la columna con las del campo exterior. Una tabla dinámica creada con Aspose.Cells comienza en la forma compacta.
1. Cree el libro de trabajo y la tabla dinámica de ejemplo.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `calculateData()`.
3. Lea el diseño compacto predeterminado a partir de las celdas representadas.
4. Establezca `showInCompactForm` en `false` en `pivotTable.rowFields.get(0)` y llame de nuevo a `calculateData()`.
5. Lea el diseño de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta del trimestre comparte la columna E con las etiquetas de región, mientras que los valores ocupan la columna F.
- El área generada de la tabla dinámica ocupa `E2:F12`.
Después de establecer `showInCompactForm` en `false`, las etiquetas anidadas se trasladan a una columna propia mientras el diseño de esquema sigue habilitado. El diseño es entonces el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área generada de la tabla dinámica crece hasta `E2:G12`.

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

## **Desactivar el diseño de esquema**
`PivotField.showInOutlineForm` controla si el campo utiliza el diseño de esquema. Al establecer su valor en `false`, se desactiva este diseño y se genera una organización tabular:
- El primer elemento anidado comparte una fila con la etiqueta del campo exterior.
- La etiqueta del campo exterior no se repite en las filas de detalle posteriores del grupo.
- Cada grupo termina con una fila de subtotal independiente.
- `showInCompactForm` no tiene ningún efecto mientras `showInOutlineForm` sea `false`, por lo que el ejemplo mantiene su valor predeterminado.
1. Cree desde cero la misma tabla dinámica de ejemplo.
2. Establezca `showInOutlineForm` en `false` en `pivotTable.rowFields.get(0)` y llame a `calculateData()`.
3. Lea el diseño tabular a partir de las celdas representadas.
4. Guarde el libro de trabajo como `outputPivotFieldTabularLayout.xlsx`.
El diseño tabular ocupa `E2:G12`. Sus encabezados son `Row Labels` en `E2`, `quarter` en `F2` y `Sum of sales` en `G2`.
El grupo West ocupa las filas 3–5:
- `E3` es `West`, `F3` es `Q1` y `G3` es `40`.
- `F4` es `Q2` y `G4` es `20`. La etiqueta de región no aparece en la fila 4.
- `E5` es `West Total` y `G5` es `60`.
El grupo East ocupa las filas 6–8:
- `E6` es `East`, `F6` es `Q1` y `G6` es `10`.
- `F7` es `Q2` y `G7` es `60`.
- `E8` es `East Total` y `G8` es `70`.
El grupo North ocupa las filas 9–11:
- `E9` es `North`, `F9` es `Q1` y `G9` es `30`.
- `F10` es `Q2` y `G10` es `50`.
- `E11` es `North Total` y `G11` es `80`.
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal independientes aparecen debajo de sus grupos, independientemente del valor de `showSubtotalAtTop`.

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

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.showSubtotalAtTop` controla la posición del subtotal de un elemento exterior. En el diseño compacto predeterminado, la propiedad es `true` y el subtotal de una región aparece en la fila de la región, en la parte superior de su grupo. Cuando su valor es `false`, la fila de la región conserva la etiqueta, pero no contiene ningún valor; a continuación aparecen las filas de detalle y una fila independiente como `West Total` cierra el grupo.
1. Cree desde cero la tabla dinámica de ejemplo y llame a `calculateData()`.
2. Imprima `regionField.showSubtotalAtTop` y lea `F3` para mostrar el diseño predeterminado con subtotales en la parte superior.
3. Establezca `regionField.showSubtotalAtTop` en `false` y llame de nuevo a `calculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Recargue el libro de trabajo guardado, obtenga de nuevo `rowFields.get(0)` y lea `showSubtotalAtTop` para mostrar que la configuración se almacena en la tabla dinámica.
Antes del cambio, el área de la tabla dinámica ocupa `E2:F12`:
- `E3` es `West` y `F3` es `60`.
- `E4` es `Q1` y `F4` es `40`.
- `E5` es `Q2` y `F5` es `20`.
- `E6` es `East`.
Después del cambio, el área de la tabla dinámica ocupa `E2:F15`:
- `E3` sigue siendo `West`, pero `F3` está vacío.
- `E4` es `Q1` con `40` en `F4`.
- `E5` es `Q2` con `20` en `F5`.
- `E6` es `West Total` con `60` en `F6`.
- El grupo East ocupa las filas 7–10 y termina con `East Total` y `70` en la fila 10.
- El grupo North ocupa las filas 11–14 y termina con `North Total` y `80` en la fila 14.
- `E15` es `Grand Total` y `F15` es `210`.
Las filas de subtotal independientes se encuentran al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales obtiene una fila de subtotal independiente.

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

## **Artículos relacionados**
- [Ordenar automáticamente un campo de tabla dinámica](/cells/es/javascript-cpp/auto-sort-pivot-field/)
- [Ordenar manualmente un campo de tabla dinámica](/cells/es/javascript-cpp/manual-sort-pivot-field/)
- [Expandir y contraer elementos de un campo de tabla dinámica](/cells/es/javascript-cpp/expand-and-collapse-pivot-field-items/)
- [Agrupar campos de una tabla dinámica](/cells/es/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de un campo de tabla dinámica](/cells/es/javascript-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="javascript-cpp" >}}