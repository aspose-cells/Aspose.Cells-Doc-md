---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos de tabla dinámica en una tabla dinámica de Excel, administrar los detalles de un campo de tabla dinámica completo y controlar los botones de expansión/contraer con Aspose.Cells for JavaScript via C++.
keywords: Aspose.Cells, JavaScript via C++, tabla dinámica, expandir, contraer, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tabla dinámica de Excel
type: docs
weight: 100
url: /es/javascript-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_javascriptcpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una tabla dinámica con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo `category` exterior y un campo `product` interior, cada elemento de `category` contiene debajo los elementos de `product` correspondientes.
Aspose.Cells ofrece tres controles independientes para administrar este esquema:
- `PivotItem.isDetailHidden` controla el estado expandido o contraído de un elemento individual de la tabla dinámica.
- `PivotField.showAllDetails()` y `PivotField.hideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.showDrill` controla si aparecen los botones `+` y `-` de expansión y contracción en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos independientes. Establecer `showDrill` en `false` oculta los botones de expansión y contracción, pero no expande ni contrae ningún elemento de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` y `PivotField.hideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de `category` con sus elementos de `product` interiores debajo.
- Los esquemas grandes pueden resultar difíciles de analizar. Contraer los elementos seleccionados produce un informe que prioriza el resumen y permite a los usuarios expandir los elementos pertinentes cuando sea necesario.
- Aspose.Cells permite el control por elemento mediante `PivotItem.isDetailHidden`, el control de todo el campo mediante `PivotField.showAllDetails()` y `PivotField.hideAllDetails()`, y la visibilidad de los botones de expansión y contracción mediante `PivotTable.showDrill`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.isDetailHidden` es una propiedad booleana que admite asignación. Establézcala en `true` para contraer un elemento y ocultar las filas aportadas por el campo de filas interior. Establézcala en `false` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de filas exterior y `product` como campo de filas interior. Obtenga el elemento `fruit` mediante la colección de elementos de la tabla dinámica; por ejemplo, `field.getPivotItems().get("fruit")`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree la tabla dinámica de ejemplo con `sheet.getPivotTables().add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Añada `category` al área de filas primero y `product` después. Añada `amount` al área de datos.
3. Obtenga el `PivotField` `category` de la colección de campos de filas de la tabla dinámica.
4. Establezca `field.getPivotItems().get("fruit").isDetailHidden` en `true` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.calculateData()` para actualizar la disposición visual de la tabla dinámica.
6. Vuelva a leer `field.getPivotItems().get("fruit").isDetailHidden` y compruebe que su valor es `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir el mismo elemento posteriormente, establezca su propiedad `isDetailHidden` en `false` y vuelva a llamar a `pivotTable.calculateData()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Tras contraer únicamente `fruit`:
- Las filas hijas de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` permanece en `165`.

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

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.hideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.showAllDetails()` expande todos los elementos previamente contraídos de ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que los detalles interiores de `product` debajo de cada categoría se vean afectados. Llame a `pivotTable.calculateData()` después de cada operación para actualizar la disposición visual.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` `category` de la colección de campos de filas.
3. Llame a `categoryField.hideAllDetails()` sin argumentos.
4. Llame a `pivotTable.calculateData()`.
5. Confirme que solo permanecen `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.showAllDetails()` sin argumentos.
7. Llame de nuevo a `pivotTable.calculateData()`.
8. Confirme que se restaura el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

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

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.showDrill` es una propiedad booleana simple con un valor predeterminado de `true`. Corresponde a la opción **Mostrar botones de expansión/contraer** de las opciones de tabla dinámica de Excel.
Establezca `showDrill` en `false` para ocultar los botones de expansión y contracción `+` y `-` junto a las etiquetas de fila. La propiedad se almacena en la definición de la tabla dinámica como el atributo `showDrill` y se conserva al guardar y recargar el libro de trabajo.
`showDrill` solo controla la visibilidad de los botones. No cambia qué elementos de la tabla dinámica están expandidos o contraídos. No lo confunda con `enableDrilldown`, que controla la extracción de detalle mediante doble clic hacia las filas de origen en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que el valor `showDrill` de la nueva tabla dinámica es `true`.
3. Establezca `pivotTable.showDrill` en `false` sin cambiar `enableDrilldown`.
4. Llame a `pivotTable.calculateData()` para actualizar la disposición de la tabla dinámica.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione la primera tabla dinámica de su primera hoja de cálculo y compruebe que `showDrill` sigue siendo `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de la tabla dinámica conservan su estado de expansión actual. Como el ejemplo no contrae explícitamente ningún elemento, el esquema expandido predeterminado sigue expandido.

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

## **Artículos relacionados**
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/javascript-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/javascript-cpp/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/javascript-cpp/top-10-show-or-filter-in-pivot-table/)
- [Actualizar una tabla dinámica](/cells/es/javascript-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="javascript-cpp" >}}