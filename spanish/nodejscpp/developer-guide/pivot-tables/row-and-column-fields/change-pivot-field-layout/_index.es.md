---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar el diseño de los campos de fila anidados de una tabla dinámica en Aspose.Cells for Node.js via C++ mediante la forma de esquema, la forma compacta, la forma tabular y los subtotales configurables de la tabla dinámica.
keywords: Aspose.Cells, Aspose.Cells for Node.js via C++, tabla dinámica, campo de tabla dinámica, showInOutlineForm, showInCompactForm, showSubtotalAtTop, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/nodejs-cpp/change-pivot-field-layout/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una tabla dinámica, como `region` por encima de `quarter`, los elementos del campo interno se anidan bajo los elementos del campo exterior. Los valores predeterminados y los resultados representados que se muestran en esta página se verificaron con Aspose.Cells for Node.js via C++ 26.11.
Aspose.Cells controla este anidamiento mediante tres propiedades `Boolean` de lectura y escritura del `PivotField` exterior. Estas propiedades se corresponden con las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `showInOutlineForm`: **Mostrar las etiquetas de los elementos en forma de esquema**
- `showInCompactForm`: **Mostrar las etiquetas del campo siguiente en la misma columna (forma compacta)**
- `showSubtotalAtTop`: **Mostrar los subtotales en la parte superior del grupo**
- **`PivotField.showInOutlineForm`**
  - Es una propiedad `Boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Al establecerla en `false`, se desactiva el diseño de esquema y se genera el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta exterior, la etiqueta exterior no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal independiente como `West Total`.
- **`PivotField.showInCompactForm`**
  - Es una propiedad `Boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Mientras la propiedad sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo exterior.
  - Al establecerla en `false`, se asigna una columna propia al campo anidado, lo que produce la forma de esquema no compacta.
  - La forma compacta es un submodo del diseño de esquema. Por tanto, `showInCompactForm` afecta al renderizado únicamente mientras `showInOutlineForm` sea `true`.
- **`PivotField.showSubtotalAtTop`**
  - Es una propiedad `Boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Cuando la propiedad es `true`, el subtotal de un elemento exterior aparece en la fila del propio elemento, en la parte superior de su grupo.
  - Al establecerla en `false`, el subtotal se coloca después de las filas de detalle del grupo, en una fila independiente etiquetada con el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Las tres propiedades interactúan entre sí. `showInCompactForm` afecta al renderizado únicamente mientras `showInOutlineForm` sea `true`, y el diseño tabular generado por `showInOutlineForm = false` muestra las filas de subtotal debajo de sus grupos, sea cual sea el valor de `showSubtotalAtTop`.
{{% /alert %}}

Aplique estas propiedades al campo de fila exterior, es decir, el campo cuyos elementos contienen el campo anidado. Después de cambiar una propiedad, llame a `pivotTable.calculateData()` para que el rango representado de la tabla dinámica refleje el nuevo diseño. Los valores de las propiedades se almacenan en la definición de la tabla dinámica y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también ofrece los siguientes accesos directos sin parámetros para toda la tabla:
- `pivotTable.showInCompactForm()` establece `showInOutlineForm` y `showInCompactForm` en `true` en todos los campos de fila.
- `pivotTable.showInOutlineForm()` establece `showInOutlineForm` en `true` y `showInCompactForm` en `false` en todos los campos de fila.
- `pivotTable.showInTabularForm()` establece ambas propiedades en `false` en todos los campos de fila.
`showInTabularForm()` es un método de `PivotTable`. Para un solo campo, el diseño tabular se obtiene al establecer en `false` la propiedad `showInOutlineForm` de ese campo.

## **Escenarios de uso posibles**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados adquiere anchura en la forma de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Producir un listado tabular:** Algunos lectores prefieren un listado en el que cada grupo comienza con la etiqueta exterior y el primer elemento interno, uno junto al otro, continúa con las filas de detalle restantes y termina con una fila de subtotal independiente. Desactivar el diseño de esquema produce este resultado.
- **Crear informes de estilo contable:** Un informe contable puede necesitar que cada subtotal aparezca después de las filas de detalle de su grupo. Establecer `showSubtotalAtTop` en `false` mueve cada subtotal al final del grupo.

## **Mostrar las etiquetas anidadas en una columna independiente**
`PivotField.showInCompactForm` controla si las etiquetas del campo anidado comparten la columna del campo exterior. Una tabla dinámica creada con Aspose.Cells comienza en forma compacta.
1. Cree el libro de trabajo de ejemplo y la tabla dinámica.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `calculateData()`.
3. Lea el diseño compacto predeterminado en las celdas representadas.
4. Establezca `showInCompactForm` en `false` en `pivotTable.rowFields.get(0)` y llame de nuevo a `calculateData()`.
5. Lea el diseño de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta de `quarter` comparte la columna E con las etiquetas de `region`, mientras que los valores ocupan la columna F.
- El área representada de la tabla dinámica ocupa `E2:F12`.
Después de establecer `showInCompactForm` en `false`, las etiquetas anidadas se trasladan a una columna propia mientras se mantiene habilitado el diseño de esquema. El diseño es entonces el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ahora ocupan la columna F y los valores ocupan la columna G.
- El área representada de la tabla dinámica se amplía hasta `E2:G12`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.showInCompactForm = false;
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Desactivar el diseño de esquema**
`PivotField.showInOutlineForm` controla si el campo utiliza el diseño de esquema. Al establecer esta propiedad en `false`, se desactiva el diseño y se genera un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta exterior.
- La etiqueta exterior no se repite en las filas de detalle posteriores del grupo.
- Cada grupo termina con una fila de subtotal independiente.
- `showInCompactForm` no tiene ningún efecto mientras `showInOutlineForm` sea `false`; por ello, el ejemplo lo deja en su valor predeterminado.
1. Cree desde cero la misma tabla dinámica de ejemplo.
2. Establezca `showInOutlineForm` en `false` en `pivotTable.rowFields.get(0)` y llame a `calculateData()`.
3. Lea el diseño tabular en las celdas representadas.
4. Guarde el libro de trabajo como `outputPivotFieldTabularLayout.xlsx`.
El diseño tabular ocupa `E2:G12`. Sus encabezados son `Row Labels` en `E2`, `quarter` en `F2` y `Sum of sales` en `G2`.
El grupo `West` ocupa las filas 3–5:
- `E3` es `West`, `F3` es `Q1` y `G3` es `40`.
- `F4` es `Q2` y `G4` es `20`. La etiqueta de la región no aparece en la fila 4.
- `E5` es `West Total` y `G5` es `60`.
El grupo `East` ocupa las filas 6–8:
- `E6` es `East`, `F6` es `Q1` y `G6` es `10`.
- `F7` es `Q2` y `G7` es `60`.
- `E8` es `East Total` y `G8` es `70`.
El grupo `North` ocupa las filas 9–11:
- `E9` es `North`, `F9` es `Q1` y `G9` es `30`.
- `F10` es `Q2` y `G10` es `50`.
- `E11` es `North Total` y `G11` es `80`.
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal independiente aparecen debajo de sus grupos, sea cual sea el valor de `showSubtotalAtTop`.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, 2);
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
regionField.showInOutlineForm = false;
pivotTable.calculateData();
console.log("E2: " + worksheet.cells.get("E2").stringValue); // This prints: E2: Row Labels
console.log("F2: " + worksheet.cells.get("F2").stringValue); // This prints: F2: quarter
console.log("G2: " + worksheet.cells.get("G2").stringValue); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: Q1
console.log("G3: " + worksheet.cells.get("G3").stringValue); // This prints: G3: 40
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: Q2
console.log("G4: " + worksheet.cells.get("G4").stringValue); // This prints: G4: 20
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: West Total
console.log("G5: " + worksheet.cells.get("G5").stringValue); // This prints: G5: 60
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: Q1
console.log("G6: " + worksheet.cells.get("G6").stringValue); // This prints: G6: 10
console.log("F7: " + worksheet.cells.get("F7").stringValue); // This prints: F7: Q2
console.log("G7: " + worksheet.cells.get("G7").stringValue); // This prints: G7: 60
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: East Total
console.log("G8: " + worksheet.cells.get("G8").stringValue); // This prints: G8: 70
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: North
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: Q1
console.log("G9: " + worksheet.cells.get("G9").stringValue); // This prints: G9: 30
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: Q2
console.log("G10: " + worksheet.cells.get("G10").stringValue); // This prints: G10: 50
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North Total
console.log("G11: " + worksheet.cells.get("G11").stringValue); // This prints: G11: 80
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Grand Total
console.log("G12: " + worksheet.cells.get("G12").stringValue); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.Xlsx);
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.showSubtotalAtTop` controla la posición del subtotal de un elemento exterior. En el diseño compacto predeterminado, la propiedad es `true` y el subtotal de una región aparece en la fila de la propia región, en la parte superior de su grupo. Cuando la propiedad es `false`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; las filas de detalle aparecen a continuación y una fila independiente como `West Total` cierra el grupo.
1. Cree desde cero la tabla dinámica de ejemplo y llame a `calculateData()`.
2. Imprima `regionField.showSubtotalAtTop` y consulte `F3` para mostrar el diseño predeterminado con los subtotales en la parte superior.
3. Establezca `regionField.showSubtotalAtTop` en `false` y llame de nuevo a `calculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Recargue el libro de trabajo guardado, vuelva a obtener `rowFields.get(0)` y lea `showSubtotalAtTop` para demostrar que la configuración se almacena en la tabla dinámica.
Antes del cambio, el área representada de la tabla dinámica ocupa `E2:F12`:
- `E3` es `West` y `F3` es `60`.
- `E4` es `Q1` y `F4` es `40`.
- `E5` es `Q2` y `F5` es `20`.
- `E6` es `East`.
Después del cambio, el área representada de la tabla dinámica ocupa `E2:F15`:
- `E3` sigue siendo `West`, pero `F3` no contiene ningún valor.
- `E4` es `Q1` y `F4` contiene `40`.
- `E5` es `Q2` y `F5` contiene `20`.
- `E6` es `West Total` y `F6` contiene `60`.
- El grupo `East` ocupa las filas 7–10 y termina con `East Total` y `70` en la fila 10.
- El grupo `North` ocupa las filas 11–14 y termina con `North Total` y `80` en la fila 14.
- `E15` es `Grand Total` y `F15` es `210`.
Las filas de subtotal independiente se encuentran al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales obtiene una fila de subtotal independiente.

```javascript
const AsposeCells = require("aspose.cells.node");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.worksheets.get(0);
worksheet.cells.get("A1").putValue("region");
worksheet.cells.get("B1").putValue("quarter");
worksheet.cells.get("C1").putValue("sales");
worksheet.cells.get("A2").putValue("West");
worksheet.cells.get("B2").putValue("Q1");
worksheet.cells.get("C2").putValue(40);
worksheet.cells.get("A3").putValue("East");
worksheet.cells.get("B3").putValue("Q1");
worksheet.cells.get("C3").putValue(10);
worksheet.cells.get("A4").putValue("West");
worksheet.cells.get("B4").putValue("Q2");
worksheet.cells.get("C4").putValue(20);
worksheet.cells.get("A5").putValue("East");
worksheet.cells.get("B5").putValue("Q2");
worksheet.cells.get("C5").putValue(60);
worksheet.cells.get("A6").putValue("North");
worksheet.cells.get("B6").putValue("Q1");
worksheet.cells.get("C6").putValue(30);
worksheet.cells.get("A7").putValue("North");
worksheet.cells.get("B7").putValue("Q2");
worksheet.cells.get("C7").putValue(50);
const pivotTable = worksheet.pivotTables.add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.rowFields.get(0);
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
console.log("F3: " + worksheet.cells.get("F3").stringValue); // This prints: F3: 60
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: East
regionField.showSubtotalAtTop = false;
pivotTable.calculateData();
console.log(`ShowSubtotalAtTop: ${regionField.showSubtotalAtTop}`); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.cells.get("E3").stringValue); // This prints: E3: West
const f3 = worksheet.cells.get("F3").stringValue;
console.log(`F3 is empty: ${f3 === ""}`); // This prints: F3 is empty: true
console.log("E4: " + worksheet.cells.get("E4").stringValue); // This prints: E4: Q1
console.log("F4: " + worksheet.cells.get("F4").stringValue); // This prints: F4: 40
console.log("E5: " + worksheet.cells.get("E5").stringValue); // This prints: E5: Q2
console.log("F5: " + worksheet.cells.get("F5").stringValue); // This prints: F5: 20
console.log("E6: " + worksheet.cells.get("E6").stringValue); // This prints: E6: West Total
console.log("F6: " + worksheet.cells.get("F6").stringValue); // This prints: F6: 60
console.log("E7: " + worksheet.cells.get("E7").stringValue); // This prints: E7: East
const f7 = worksheet.cells.get("F7").stringValue;
console.log(`F7 is empty: ${f7 === ""}`); // This prints: F7 is empty: true
console.log("E8: " + worksheet.cells.get("E8").stringValue); // This prints: E8: Q1
console.log("F8: " + worksheet.cells.get("F8").stringValue); // This prints: F8: 10
console.log("E9: " + worksheet.cells.get("E9").stringValue); // This prints: E9: Q2
console.log("F9: " + worksheet.cells.get("F9").stringValue); // This prints: F9: 60
console.log("E10: " + worksheet.cells.get("E10").stringValue); // This prints: E10: East Total
console.log("F10: " + worksheet.cells.get("F10").stringValue); // This prints: F10: 70
console.log("E11: " + worksheet.cells.get("E11").stringValue); // This prints: E11: North
const f11 = worksheet.cells.get("F11").stringValue;
console.log(`F11 is empty: ${f11 === ""}`); // This prints: F11 is empty: true
console.log("E12: " + worksheet.cells.get("E12").stringValue); // This prints: E12: Q1
console.log("F12: " + worksheet.cells.get("F12").stringValue); // This prints: F12: 30
console.log("E13: " + worksheet.cells.get("E13").stringValue); // This prints: E13: Q2
console.log("F13: " + worksheet.cells.get("F13").stringValue); // This prints: F13: 50
console.log("E14: " + worksheet.cells.get("E14").stringValue); // This prints: E14: North Total
console.log("F14: " + worksheet.cells.get("F14").stringValue); // This prints: F14: 80
console.log("E15: " + worksheet.cells.get("E15").stringValue); // This prints: E15: Grand Total
console.log("F15: " + worksheet.cells.get("F15").stringValue); // This prints: F15: 210
workbook.save(
  "outputPivotFieldSubtotalsAtBottom.xlsx",
  AsposeCells.SaveFormat.Xlsx
);
const reloadedWorkbook = new AsposeCells.Workbook(
  "outputPivotFieldSubtotalsAtBottom.xlsx"
);
const reloadedWorksheet = reloadedWorkbook.worksheets.get(0);
const reloadedPivotTable = reloadedWorksheet.pivotTables.get(0);
const reloadedRegionField = reloadedPivotTable.rowFields.get(0);
console.log(
  `ShowSubtotalAtTop after reload: ${reloadedRegionField.showSubtotalAtTop}`
); // This prints: ShowSubtotalAtTop after reload: false
```

## **Artículos relacionados**
- [Ordenar automáticamente un campo de tabla dinámica](/cells/es/nodejs-cpp/auto-sort-pivot-field/)
- [Ordenar manualmente un campo de tabla dinámica](/cells/es/nodejs-cpp/manual-sort-pivot-field/)
- [Expandir y contraer elementos de un campo de tabla dinámica](/cells/es/nodejs-cpp/expand-and-collapse-pivot-field-items/)
- [Agrupar campos de tabla dinámica en una tabla dinámica](/cells/es/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de un campo de tabla dinámica](/cells/es/nodejs-cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-cpp" >}}