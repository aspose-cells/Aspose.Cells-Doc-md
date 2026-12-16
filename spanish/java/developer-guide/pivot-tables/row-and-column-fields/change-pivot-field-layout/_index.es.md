---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar el diseño de los campos de fila anidados de una tabla dinámica en Aspose.Cells for Java mediante las formas de esquema, compacta y tabular, y a configurar los subtotales de la tabla dinámica.
keywords: Aspose.Cells, Aspose.Cells for Java, tabla dinámica, campo de tabla dinámica, showInOutlineForm, showInCompactForm, showSubtotalAtTop, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/java/change-pivot-field-layout/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una tabla dinámica, como `region` encima de `quarter`, los elementos del campo más interno se muestran anidados dentro de los elementos del campo externo. Los valores predeterminados y los resultados representados que se muestran en esta página se comprobaron con Aspose.Cells for Java 26.11.
Aspose.Cells controla este anidamiento mediante tres propiedades `boolean` de lectura y escritura del campo `PivotField` externo. Java expone estas propiedades mediante métodos getter y setter. Estas propiedades corresponden a las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(boolean)`: **Mostrar las etiquetas de los elementos en forma de esquema**
- `getShowInCompactForm()` / `setShowInCompactForm(boolean)`: **Mostrar las etiquetas del siguiente campo en la misma columna (forma compacta)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(boolean)`: **Mostrar los subtotales en la parte superior del grupo**
- **`PivotField.getShowInOutlineForm()` y `PivotField.setShowInOutlineForm(boolean)`**
  - Es una propiedad `boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Al establecer su valor en `false`, se desactiva el diseño de esquema y se genera el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta del campo externo; esta no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal independiente como `West Total`.
- **`PivotField.getShowInCompactForm()` y `PivotField.setShowInCompactForm(boolean)`**
  - Es una propiedad `boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Mientras la propiedad sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo externo.
  - Al establecer su valor en `false`, el campo anidado obtiene una columna propia, lo que genera la forma de esquema en modo no compacto.
  - La forma compacta es un modo secundario del diseño de esquema. Por lo tanto, `getShowInCompactForm()` afecta únicamente al renderizado mientras `getShowInOutlineForm()` devuelva `true`.
- **`PivotField.getShowSubtotalAtTop()` y `PivotField.setShowSubtotalAtTop(boolean)`**
  - Es una propiedad `boolean` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Cuando su valor es `true`, el subtotal de un elemento externo aparece en la fila propia de ese elemento, en la parte superior de su grupo.
  - Al establecer su valor en `false`, el subtotal se coloca después de las filas de detalle del grupo, en una fila independiente etiquetada con el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Las tres propiedades interactúan. `getShowInCompactForm()` afecta únicamente al renderizado mientras `getShowInOutlineForm()` devuelva `true`, y el diseño tabular producido por `setShowInOutlineForm(false)` muestra las filas de subtotal debajo de sus grupos, independientemente del valor devuelto por `getShowSubtotalAtTop()`.
{{% /alert %}}

Aplique estas propiedades al campo de fila externo, que es el campo que contiene el campo anidado en sus elementos. Después de cambiar una propiedad, llame a `PivotTable.calculateData()` para que el rango de celdas de la tabla dinámica refleje el nuevo diseño. Los valores de las propiedades se almacenan en la definición de la tabla dinámica y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también ofrece los siguientes métodos sin parámetros que se aplican a toda la tabla:
- `PivotTable.showInCompactForm()` activa la forma de esquema y la forma compacta para todos los campos de fila.
- `PivotTable.showInOutlineForm()` activa la forma de esquema y desactiva la forma compacta para todos los campos de fila.
- `PivotTable.showInTabularForm()` desactiva la forma de esquema y la forma compacta para todos los campos de fila.
`showInTabularForm()` es un método de la clase `PivotTable`. Para un solo campo, el diseño tabular se obtiene llamando a `setShowInOutlineForm(false)` en ese campo.

## **Posibles escenarios de uso**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados adquiere una anchura considerable en el diseño de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Producir una lista tabular:** Algunos lectores prefieren una lista en la que cada grupo comienza con la etiqueta del campo externo y el primer elemento interno, uno al lado del otro, continúa con las filas de detalle restantes y termina con una fila de subtotal independiente. Al desactivar el diseño de esquema, se obtiene este resultado.
- **Crear informes de estilo contable:** Es posible que un informe contable requiera que cada subtotal aparezca después de las filas de detalle de su grupo. Al llamar a `setShowSubtotalAtTop(false)`, cada subtotal se traslada al final del grupo.

## **Mostrar las etiquetas anidadas en una columna independiente**
`PivotField.getShowInCompactForm()` y `PivotField.setShowInCompactForm(boolean)` controlan si las etiquetas del campo anidado comparten la columna del campo externo. Una tabla dinámica creada con Aspose.Cells comienza en forma compacta.
1. Cree el libro de trabajo de ejemplo y la tabla dinámica.
2. Añada `region` y después `quarter` al área de filas, añada `sales` al área de datos y llame a `calculateData()`.
3. Lea el diseño compacto predeterminado en las celdas representadas.
4. Llame a `setShowInCompactForm(false)` en `pivotTable.getRowFields().get(0)` y, a continuación, llame de nuevo a `calculateData()`.
5. Lea el diseño de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta del trimestre comparte la columna E con las etiquetas de las regiones, mientras que los valores ocupan la columna F.
- El área de la tabla dinámica ocupa `E2:F12`.
Después de aplicar `setShowInCompactForm(false)`, las etiquetas anidadas se trasladan a una columna propia mientras el diseño de esquema permanece activado. El diseño es el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área de la tabla dinámica se amplía hasta `E2:G12`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, 0);
pivotTable.addFieldToArea(PivotFieldType.ROW, 1);
pivotTable.addFieldToArea(PivotFieldType.DATA, 2);
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
regionField.setShowInCompactForm(false);
pivotTable.calculateData();
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx");
```

## **Desactivar el diseño de esquema**
`PivotField.getShowInOutlineForm()` y `PivotField.setShowInOutlineForm(boolean)` controlan si el campo utiliza el diseño de esquema. Al establecer la propiedad en `false`, se desactiva este diseño y se genera un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta del campo externo.
- La etiqueta del campo externo no se repite en las filas de detalle posteriores del grupo.
- Cada grupo termina con una fila de subtotal independiente.
- `getShowInCompactForm()` no tiene ningún efecto mientras `getShowInOutlineForm()` devuelva `false`, por lo que el ejemplo deja la propiedad en su valor predeterminado.
1. Cree la misma tabla dinámica de ejemplo desde cero.
2. Llame a `setShowInOutlineForm(false)` en `pivotTable.getRowFields().get(0)` y llame a `calculateData()`.
3. Lea el diseño tabular de las celdas representadas.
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
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal independientes aparecen debajo de sus grupos, independientemente del valor devuelto por `getShowSubtotalAtTop()`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.setShowInOutlineForm(false);
pivotTable.calculateData();
System.out.println("E2: " + worksheet.getCells().get("E2").getStringValue()); // This prints: E2: Row Labels
System.out.println("F2: " + worksheet.getCells().get("F2").getStringValue()); // This prints: F2: quarter
System.out.println("G2: " + worksheet.getCells().get("G2").getStringValue()); // This prints: G2: Sum of sales
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: Q1
System.out.println("G3: " + worksheet.getCells().get("G3").getStringValue()); // This prints: G3: 40
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: Q2
System.out.println("G4: " + worksheet.getCells().get("G4").getStringValue()); // This prints: G4: 20
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: West Total
System.out.println("G5: " + worksheet.getCells().get("G5").getStringValue()); // This prints: G5: 60
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: Q1
System.out.println("G6: " + worksheet.getCells().get("G6").getStringValue()); // This prints: G6: 10
System.out.println("F7: " + worksheet.getCells().get("F7").getStringValue()); // This prints: F7: Q2
System.out.println("G7: " + worksheet.getCells().get("G7").getStringValue()); // This prints: G7: 60
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: East Total
System.out.println("G8: " + worksheet.getCells().get("G8").getStringValue()); // This prints: G8: 70
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: North
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: Q1
System.out.println("G9: " + worksheet.getCells().get("G9").getStringValue()); // This prints: G9: 30
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: Q2
System.out.println("G10: " + worksheet.getCells().get("G10").getStringValue()); // This prints: G10: 50
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North Total
System.out.println("G11: " + worksheet.getCells().get("G11").getStringValue()); // This prints: G11: 80
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Grand Total
System.out.println("G12: " + worksheet.getCells().get("G12").getStringValue()); // This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx");
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.getShowSubtotalAtTop()` y `PivotField.setShowSubtotalAtTop(boolean)` controlan la posición del subtotal de un elemento externo. En el diseño compacto predeterminado, la propiedad tiene el valor `true`, y el subtotal de una región aparece en la fila propia de la región, en la parte superior de su grupo. Cuando la propiedad es `false`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; las filas de detalle la siguen y una fila independiente como `West Total` cierra el grupo.
1. Cree la tabla dinámica de ejemplo desde cero y llame a `calculateData()`.
2. Imprima el valor devuelto por `regionField.getShowSubtotalAtTop()` y consulte `F3` para mostrar el diseño predeterminado con subtotales en la parte superior.
3. Llame a `setShowSubtotalAtTop(false)` en `regionField` y llame de nuevo a `calculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Vuelva a cargar el libro de trabajo guardado, obtenga de nuevo `pivotTable.getRowFields().get(0)` y llame a `getShowSubtotalAtTop()` para mostrar que la configuración se almacena en la tabla dinámica.
Antes del cambio, el área de la tabla dinámica ocupa `E2:F12`:
- `E3` es `West` y `F3` es `60`.
- `E4` es `Q1` y `F4` es `40`.
- `E5` es `Q2` y `F5` es `20`.
- `E6` es `East`.
Después del cambio, el área de la tabla dinámica ocupa `E2:F15`:
- `E3` sigue siendo `West`, pero `F3` está vacía.
- `E4` es `Q1`, con `40` en `F4`.
- `E5` es `Q2`, con `20` en `F5`.
- `E6` es `West Total`, con `60` en `F6`.
- El grupo East ocupa las filas 7–10 y termina con `East Total` y `70` en la fila 10.
- El grupo North ocupa las filas 11–14 y termina con `North Total` y `80` en la fila 14.
- `E15` es `Grand Total` y `F15` es `210`.
Las filas de subtotal independientes se encuentran al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales obtiene una fila de subtotal independiente.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.ROW, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: true
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
System.out.println("F3: " + worksheet.getCells().get("F3").getStringValue()); // This prints: F3: 60
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: East
regionField.setShowSubtotalAtTop(false);
pivotTable.calculateData();
System.out.println("ShowSubtotalAtTop: " + regionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop: false
System.out.println("E3: " + worksheet.getCells().get("E3").getStringValue()); // This prints: E3: West
String f3 = worksheet.getCells().get("F3").getStringValue();
System.out.println("F3 is empty: " + f3.isEmpty()); // This prints: F3 is empty: true
System.out.println("E4: " + worksheet.getCells().get("E4").getStringValue()); // This prints: E4: Q1
System.out.println("F4: " + worksheet.getCells().get("F4").getStringValue()); // This prints: F4: 40
System.out.println("E5: " + worksheet.getCells().get("E5").getStringValue()); // This prints: E5: Q2
System.out.println("F5: " + worksheet.getCells().get("F5").getStringValue()); // This prints: F5: 20
System.out.println("E6: " + worksheet.getCells().get("E6").getStringValue()); // This prints: E6: West Total
System.out.println("F6: " + worksheet.getCells().get("F6").getStringValue()); // This prints: F6: 60
System.out.println("E7: " + worksheet.getCells().get("E7").getStringValue()); // This prints: E7: East
String f7 = worksheet.getCells().get("F7").getStringValue();
System.out.println("F7 is empty: " + f7.isEmpty()); // This prints: F7 is empty: true
System.out.println("E8: " + worksheet.getCells().get("E8").getStringValue()); // This prints: E8: Q1
System.out.println("F8: " + worksheet.getCells().get("F8").getStringValue()); // This prints: F8: 10
System.out.println("E9: " + worksheet.getCells().get("E9").getStringValue()); // This prints: E9: Q2
System.out.println("F9: " + worksheet.getCells().get("F9").getStringValue()); // This prints: F9: 60
System.out.println("E10: " + worksheet.getCells().get("E10").getStringValue()); // This prints: E10: East Total
System.out.println("F10: " + worksheet.getCells().get("F10").getStringValue()); // This prints: F10: 70
System.out.println("E11: " + worksheet.getCells().get("E11").getStringValue()); // This prints: E11: North
String f11 = worksheet.getCells().get("F11").getStringValue();
System.out.println("F11 is empty: " + f11.isEmpty()); // This prints: F11 is empty: true
System.out.println("E12: " + worksheet.getCells().get("E12").getStringValue()); // This prints: E12: Q1
System.out.println("F12: " + worksheet.getCells().get("F12").getStringValue()); // This prints: F12: 30
System.out.println("E13: " + worksheet.getCells().get("E13").getStringValue()); // This prints: E13: Q2
System.out.println("F13: " + worksheet.getCells().get("F13").getStringValue()); // This prints: F13: 50
System.out.println("E14: " + worksheet.getCells().get("E14").getStringValue()); // This prints: E14: North Total
System.out.println("F14: " + worksheet.getCells().get("F14").getStringValue()); // This prints: F14: 80
System.out.println("E15: " + worksheet.getCells().get("E15").getStringValue()); // This prints: E15: Grand Total
System.out.println("F15: " + worksheet.getCells().get("F15").getStringValue()); // This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
PivotField reloadedRegionField = reloadedPivotTable.getRowFields().get(0);
System.out.println("ShowSubtotalAtTop after reload: " + reloadedRegionField.getShowSubtotalAtTop()); // This prints: ShowSubtotalAtTop after reload: false
```

## **Artículos relacionados**
- [Ordenar automáticamente un campo de tabla dinámica](/cells/es/java/auto-sort-pivot-field/)
- [Ordenar manualmente un campo de tabla dinámica](/cells/es/java/manual-sort-pivot-field/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/java/expand-and-collapse-pivot-field-items/)
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="java" >}}