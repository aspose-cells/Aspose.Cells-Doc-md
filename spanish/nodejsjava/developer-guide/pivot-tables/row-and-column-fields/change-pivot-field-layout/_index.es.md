---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar los diseños de los campos de fila anidados de una tabla dinámica en Aspose.Cells for Node.js via Java mediante el diseño de esquema, el diseño compacto, el diseño tabular y subtotales configurables.
keywords: Aspose.Cells, Aspose.Cells for Node.js via Java, tabla dinámica, campo de tabla dinámica, showInOutlineForm, showInCompactForm, showSubtotalAtTop, diseño de esquema, diseño compacto, diseño tabular, subtotales
type: docs
weight: 130
url: /es/nodejs-java/change-pivot-field-layout/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una tabla dinámica, como `region` en el nivel superior y `quarter` en el inferior, los elementos del campo interior se anidan bajo los elementos del campo exterior. Los valores predeterminados y los resultados representados que se muestran en esta página se verificaron con Aspose.Cells for Node.js via Java 26.11.
Aspose.Cells controla este anidamiento mediante tres configuraciones `Boolean` de lectura y escritura del `PivotField` exterior, expuestas mediante accesores JavaBean. Estas configuraciones se corresponden con las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo **Configuración de campos** de Excel:
- Diseño de esquema (`getShowInOutlineForm()` / `setShowInOutlineForm(Boolean)`): **Mostrar las etiquetas de los elementos en forma de esquema**
- Diseño compacto (`getShowInCompactForm()` / `setShowInCompactForm(Boolean)`): **Mostrar las etiquetas del siguiente campo en la misma columna (forma compacta)**
- Posición de los subtotales (`getShowSubtotalAtTop()` / `setShowSubtotalAtTop(Boolean)`): **Mostrar los subtotales en la parte superior del grupo**
- **`PivotField.getShowInOutlineForm()` / `PivotField.setShowInOutlineForm(Boolean)`**
  - Es una configuración `Boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Al establecer su valor en `false`, se desactiva el diseño de esquema y se genera el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta del campo exterior; la etiqueta del campo exterior no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal separada, como `West Total`.
- **`PivotField.getShowInCompactForm()` / `PivotField.setShowInCompactForm(Boolean)`**
  - Es una configuración `Boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Mientras su valor sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo exterior.
  - Al establecer su valor en `false`, se asigna una columna propia al campo anidado, lo que produce el diseño de esquema no compacto.
  - El diseño compacto es un submodo del diseño de esquema. Por lo tanto, `setShowInCompactForm(Boolean)` solo afecta al renderizado mientras `getShowInOutlineForm()` devuelva `true`.
- **`PivotField.getShowSubtotalAtTop()` / `PivotField.setShowSubtotalAtTop(Boolean)`**
  - Es una configuración `Boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Cuando su valor es `true`, el subtotal de un elemento del nivel exterior aparece en la fila propia de ese elemento, en la parte superior de su grupo.
  - Al establecer su valor en `false`, el subtotal se coloca después de las filas de detalle del grupo, en una fila separada etiquetada con el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Estas tres configuraciones interactúan entre sí. `setShowInCompactForm(Boolean)` solo afecta al renderizado mientras `getShowInOutlineForm()` devuelva `true`, y el diseño tabular producido por `setShowInOutlineForm(false)` muestra las filas de subtotal debajo de sus grupos, independientemente del valor devuelto por `getShowSubtotalAtTop()`.
{{% /alert %}}

Aplique estas configuraciones al campo de fila exterior, que es el campo cuyos elementos contienen el campo anidado. Después de cambiar una configuración, llame a `pivotTable.calculateData()` para que el rango representado de la tabla dinámica refleje el nuevo diseño. Los valores de las configuraciones se almacenan en la definición de la tabla dinámica y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también ofrece los siguientes accesos directos sin parámetros para toda la tabla dinámica:
- `PivotTable.showInCompactForm()` activa el diseño de esquema y el diseño compacto para todos los campos de fila.
- `PivotTable.showInOutlineForm()` activa el diseño de esquema y desactiva el diseño compacto para todos los campos de fila.
- `PivotTable.showInTabularForm()` desactiva ambos diseños para todos los campos de fila.
`showInTabularForm()` es un método de `PivotTable`. Para un solo campo, el diseño tabular se obtiene llamando a `setShowInOutlineForm(false)` en ese campo.

## **Posibles casos de uso**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados se vuelve más ancho en el diseño de esquema, ya que cada campo ocupa una columna. El diseño compacto mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Generar una lista tabular:** Algunos lectores prefieren una lista en la que cada grupo comienza con la etiqueta del campo exterior y el primer elemento interior uno al lado del otro, continúa con las filas de detalle restantes y termina con una fila de subtotal separada. Al desactivar el diseño de esquema, se obtiene este resultado.
- **Crear informes con estilo contable:** Es posible que un informe contable necesite que cada subtotal aparezca después de las filas de detalle de su grupo. Al llamar a `setShowSubtotalAtTop(false)`, cada subtotal se traslada al final del grupo.

## **Mostrar las etiquetas anidadas en una columna separada**
`PivotField.getShowInCompactForm()` y `PivotField.setShowInCompactForm(Boolean)` controlan si las etiquetas del campo anidado comparten la columna del campo exterior. Una tabla dinámica creada con Aspose.Cells comienza en el diseño compacto.
1. Cree el libro de trabajo y la tabla dinámica de ejemplo.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `pivotTable.calculateData()`.
3. Lea el diseño compacto predeterminado en las celdas representadas.
4. Llame a `setShowInCompactForm(false)` en `pivotTable.getRowFields().get(0)` y llame de nuevo a `pivotTable.calculateData()`.
5. Lea el diseño de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta de `quarter` comparte la columna E con las etiquetas de las regiones, mientras que los valores ocupan la columna F.
- El área representada de la tabla dinámica ocupa `E2:F12`.
Después de llamar a `setShowInCompactForm(false)`, las etiquetas anidadas se trasladan a una columna propia mientras el diseño de esquema permanece activado. El diseño es el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área representada de la tabla dinámica crece hasta `E2:G12`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Desactivar el diseño de esquema**
`PivotField.getShowInOutlineForm()` y `PivotField.setShowInOutlineForm(Boolean)` controlan si el campo utiliza el diseño de esquema. Al establecer su valor en `false`, se desactiva dicho diseño y se genera un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta del campo exterior.
- La etiqueta del campo exterior no se repite en las filas de detalle posteriores del grupo.
- Cada grupo termina en una fila de subtotal separada.
- `getShowInCompactForm()` no tiene ningún efecto mientras `getShowInOutlineForm()` devuelva `false`, por lo que el ejemplo lo deja en su valor predeterminado.
1. Cree desde cero la misma tabla dinámica de ejemplo.
2. Llame a `setShowInOutlineForm(false)` en `pivotTable.getRowFields().get(0)` y llame a `pivotTable.calculateData()`.
3. Lea el diseño tabular en las celdas representadas.
4. Guarde el libro de trabajo como `outputPivotFieldTabularLayout.xlsx`.
El diseño tabular ocupa `E2:G12`. Sus encabezados son `Row Labels` en `E2`, `quarter` en `F2` y `Sum of sales` en `G2`.
El grupo West ocupa las filas 3–5:
- `E3` es `West`, `F3` es `Q1` y `G3` es `40`.
- `F4` es `Q2` y `G4` es `20`. La etiqueta de la región no aparece en la fila 4.
- `E5` es `West Total` y `G5` es `60`.
El grupo East ocupa las filas 6–8:
- `E6` es `East`, `F6` es `Q1` y `G6` es `10`.
- `F7` es `Q2` y `G7` es `60`.
- `E8` es `East Total` y `G8` es `70`.
El grupo North ocupa las filas 9–11:
- `E9` es `North`, `F9` es `Q1` y `G9` es `30`.
- `F10` es `Q2` y `G10` es `50`.
- `E11` es `North Total` y `G11` es `80`.
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal separadas aparecen debajo de sus grupos, independientemente del valor devuelto por `getShowSubtotalAtTop()`.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
console.log("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
console.log("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
console.log("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
console.log("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
console.log("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
console.log("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
console.log("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
console.log("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
console.log("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
console.log("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
console.log("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
console.log("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
console.log("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
console.log("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx", AsposeCells.SaveFormat.XLSX);
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.getShowSubtotalAtTop()` y `PivotField.setShowSubtotalAtTop(Boolean)` controlan la posición del subtotal de un elemento del nivel exterior. En el diseño compacto predeterminado, `getShowSubtotalAtTop()` devuelve `true`, y el subtotal de una región aparece en la fila propia de la región, en la parte superior de su grupo. Al llamar a `setShowSubtotalAtTop(false)`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; a continuación aparecen las filas de detalle y una fila separada como `West Total` cierra el grupo.
1. Cree la tabla dinámica de ejemplo desde cero y llame a `pivotTable.calculateData()`.
2. Imprima `regionField.getShowSubtotalAtTop()` y lea `F3` para mostrar el diseño predeterminado con los subtotales en la parte superior.
3. Llame a `regionField.setShowSubtotalAtTop(false)` y llame de nuevo a `pivotTable.calculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Vuelva a cargar el libro de trabajo guardado, obtenga de nuevo `pivotTable.getRowFields().get(0)` y llame a `getShowSubtotalAtTop()` para mostrar que la configuración se almacena en la tabla dinámica.
Antes del cambio, el área de la tabla dinámica ocupa `E2:F12`:
- `E3` es `West` y `F3` es `60`.
- `E4` es `Q1` y `F4` es `40`.
- `E5` es `Q2` y `F5` es `20`.
- `E6` es `East`.
Después del cambio, el área de la tabla dinámica ocupa `E2:F15`:
- `E3` sigue siendo `West`, pero `F3` está vacío.
- `E4` contiene `Q1` y `F4` contiene `40`.
- `E5` contiene `Q2` y `F5` contiene `20`.
- `E6` es `West Total` y `F6` es `60`.
- El grupo East ocupa las filas 7–10 y termina con `East Total` y `70` en la fila 10.
- El grupo North ocupa las filas 11–14 y termina con `North Total` y `80` en la fila 14.
- `E15` es `Grand Total` y `F15` es `210`.
Las filas de subtotal separadas se encuentran al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales obtiene una fila de subtotal separada.

```javascript
const AsposeCells = require("aspose.cells");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, 2);
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
console.log("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
console.log("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
console.log("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
const f3 = worksheet.getCells().get("F3").getStringValue();
console.log("F3 is empty: " + (f3 === "")); // This prints: F3 is empty: true
console.log("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
console.log("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
console.log("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
console.log("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
console.log("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
console.log("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
console.log("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
const f7 = worksheet.getCells().get("F7").getStringValue();
console.log("F7 is empty: " + (f7 === "")); // This prints: F7 is empty: true
console.log("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
console.log("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
console.log("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
console.log("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
console.log("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
console.log("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
console.log("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
const f11 = worksheet.getCells().get("F11").getStringValue();
console.log("F11 is empty: " + (f11 === "")); // This prints: F11 is empty: true
console.log("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
console.log("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
console.log("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
console.log("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
console.log("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
console.log("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
console.log("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
console.log("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", AsposeCells.SaveFormat.XLSX);
const reloadedWorkbook = new AsposeCells.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
const reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
console.log("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Artículos relacionados**
- [Ordenar automáticamente un campo de tabla dinámica](/cells/es/nodejs-java/auto-sort-pivot-field/)
- [Ordenar manualmente un campo de tabla dinámica](/cells/es/nodejs-java/manual-sort-pivot-field/)
- [Expandir y contraer elementos de un campo de tabla dinámica](/cells/es/nodejs-java/expand-and-collapse-pivot-field-items/)
- [Agrupar campos de tabla dinámica en una tabla dinámica](/cells/es/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de un campo de tabla dinámica](/cells/es/nodejs-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="nodejs-java" >}}