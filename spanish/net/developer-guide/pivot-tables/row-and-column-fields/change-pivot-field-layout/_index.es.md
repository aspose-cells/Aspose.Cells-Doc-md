---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar el diseño de los campos de fila anidados de una PivotTable en Aspose.Cells for .NET mediante la forma de esquema, la forma compacta y la forma tabular, así como a configurar los subtotales de la tabla dinámica.
keywords: Aspose.Cells, .NET, tabla dinámica, campo de tabla dinámica, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/net/change-pivot-field-layout/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una `PivotTable`, como `region` por encima de `quarter`, los elementos del campo interno se anidan bajo los elementos del campo externo. Los valores predeterminados y los resultados representados que se muestran en esta página se comprobaron con Aspose.Cells for .NET 26.11.
Aspose.Cells controla este anidamiento mediante tres propiedades `bool` de lectura y escritura del `PivotField` externo. Estas propiedades se corresponden con las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `ShowInOutlineForm`: **Mostrar las etiquetas de los elementos en forma de esquema**
- `ShowInCompactForm`: **Mostrar las etiquetas del campo siguiente en la misma columna (forma compacta)**
- `ShowSubtotalAtTop`: **Mostrar los subtotales en la parte superior del grupo**
- **`PivotField.ShowInOutlineForm`**
  - Es una propiedad `bool` de lectura y escritura.
  - Su valor predeterminado es `true` en una `PivotTable` recién creada.
  - Al establecerla en `false`, se desactiva el diseño de esquema y se produce el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta externa, la etiqueta externa no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal independiente como `West Total`.
- **`PivotField.ShowInCompactForm`**
  - Es una propiedad `bool` de lectura y escritura.
  - Su valor predeterminado es `true` en una `PivotTable` recién creada.
  - Mientras la propiedad sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo externo.
  - Al establecerla en `false`, el campo anidado obtiene una columna propia, lo que produce la forma de esquema no compacta.
  - La forma compacta es un submodo del diseño de esquema. Por lo tanto, `ShowInCompactForm` solo afecta a la representación visual mientras `ShowInOutlineForm` sea `true`.
- **`PivotField.ShowSubtotalAtTop`**
  - Es una propiedad `bool` de lectura y escritura.
  - Su valor predeterminado es `true` en una `PivotTable` recién creada.
  - Cuando es `true`, el subtotal de un elemento externo aparece en la fila propia de ese elemento, en la parte superior de su grupo.
  - Al establecerla en `false`, el subtotal se coloca después de las filas de detalle del grupo, en una fila independiente etiquetada con el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Las tres propiedades interactúan. `ShowInCompactForm` solo afecta a la representación visual mientras `ShowInOutlineForm` sea `true`, y el diseño tabular producido por `ShowInOutlineForm = false` muestra las filas de subtotal debajo de sus grupos, independientemente del valor de `ShowSubtotalAtTop`.
{{% /alert %}}

Aplique estas propiedades al campo de fila externo, es decir, al campo cuyos elementos contienen el campo anidado. Después de cambiar una propiedad, llame a `PivotTable.CalculateData()` para que el rango representado de la `PivotTable` refleje el nuevo diseño. Los valores de las propiedades se almacenan en la definición de `PivotTable` y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también proporciona los siguientes atajos sin parámetros para toda la tabla:
- `PivotTable.ShowInCompactForm()` establece `ShowInOutlineForm` y `ShowInCompactForm` en `true` en todos los campos de fila.
- `PivotTable.ShowInOutlineForm()` establece `ShowInOutlineForm` en `true` y `ShowInCompactForm` en `false` en todos los campos de fila.
- `PivotTable.ShowInTabularForm()` establece ambas propiedades en `false` en todos los campos de fila.
`ShowInTabularForm()` es un método de `PivotTable`. Para obtener el diseño tabular en un solo campo, establezca en `false` la propiedad `ShowInOutlineForm` de ese campo.

## **Posibles escenarios de uso**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados se vuelve más ancho en la forma de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Producir una lista tabular:** Algunos lectores prefieren una lista en la que cada grupo comienza con la etiqueta externa y el primer elemento interno, uno al lado del otro, continúa con las filas de detalle restantes y termina con una fila de subtotal independiente. Desactivar el diseño de esquema produce este resultado.
- **Crear informes de estilo contable:** Un informe contable puede necesitar que cada subtotal aparezca después de las filas de detalle de su grupo. Establecer `ShowSubtotalAtTop` en `false` mueve cada subtotal a la parte inferior del grupo.

## **Mostrar las etiquetas anidadas en una columna independiente**
`PivotField.ShowInCompactForm` controla si las etiquetas del campo anidado comparten la columna del campo externo. Una `PivotTable` creada con Aspose.Cells comienza en forma compacta.
1. Cree el libro de trabajo de ejemplo y la `PivotTable`.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `CalculateData()`.
3. Lea el diseño compacto predeterminado de las celdas representadas.
4. Establezca `ShowInCompactForm` en `false` en `pivotTable.RowFields[0]` y llame de nuevo a `CalculateData()`.
5. Lea el diseño de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta de `quarter` comparte la columna E con las etiquetas de `region`, mientras que los valores ocupan la columna F.
- El área de la tabla dinámica representada ocupa `E2:F12`.
Después de establecer `ShowInCompactForm` en `false`, las etiquetas anidadas se desplazan a una columna propia mientras el diseño de esquema sigue habilitado. El diseño es el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área de la tabla dinámica representada se amplía hasta `E2:G12`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
regionField.ShowInCompactForm = false;
pivotTable.CalculateData();
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 60
workbook.Save("outputPivotFieldOutlineForm.xlsx");
```

## **Desactivar el diseño de esquema**
`PivotField.ShowInOutlineForm` controla si el campo utiliza el diseño de esquema. Al establecer esta propiedad en `false`, se desactiva ese diseño y se produce un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta externa.
- La etiqueta externa no se repite en las filas de detalle siguientes del grupo.
- Cada grupo termina con una fila de subtotal independiente.
- `ShowInCompactForm` no tiene ningún efecto mientras `ShowInOutlineForm` sea `false`, por lo que el ejemplo lo deja en su valor predeterminado.
1. Cree desde cero la misma `PivotTable` de ejemplo.
2. Establezca `ShowInOutlineForm` en `false` en `pivotTable.RowFields[0]` y llame a `CalculateData()`.
3. Lea el diseño tabular de las celdas representadas.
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
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal independientes aparecen debajo de sus grupos, independientemente del valor de `ShowSubtotalAtTop`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.ShowInOutlineForm = false;
pivotTable.CalculateData();
Console.WriteLine("E2: " + worksheet.Cells["E2"].StringValue); // This prints: E2: Row Labels
Console.WriteLine("F2: " + worksheet.Cells["F2"].StringValue); // This prints: F2: quarter
Console.WriteLine("G2: " + worksheet.Cells["G2"].StringValue); // This prints: G2: Sum of sales
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: Q1
Console.WriteLine("G3: " + worksheet.Cells["G3"].StringValue); // This prints: G3: 40
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: Q2
Console.WriteLine("G4: " + worksheet.Cells["G4"].StringValue); // This prints: G4: 20
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: West Total
Console.WriteLine("G5: " + worksheet.Cells["G5"].StringValue); // This prints: G5: 60
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: Q1
Console.WriteLine("G6: " + worksheet.Cells["G6"].StringValue); // This prints: G6: 10
Console.WriteLine("F7: " + worksheet.Cells["F7"].StringValue); // This prints: F7: Q2
Console.WriteLine("G7: " + worksheet.Cells["G7"].StringValue); // This prints: G7: 60
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: East Total
Console.WriteLine("G8: " + worksheet.Cells["G8"].StringValue); // This prints: G8: 70
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: North
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: Q1
Console.WriteLine("G9: " + worksheet.Cells["G9"].StringValue); // This prints: G9: 30
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: Q2
Console.WriteLine("G10: " + worksheet.Cells["G10"].StringValue); // This prints: G10: 50
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North Total
Console.WriteLine("G11: " + worksheet.Cells["G11"].StringValue); // This prints: G11: 80
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Grand Total
Console.WriteLine("G12: " + worksheet.Cells["G12"].StringValue); // This prints: G12: 210
workbook.Save("outputPivotFieldTabularLayout.xlsx");
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.ShowSubtotalAtTop` controla la posición del subtotal de un elemento externo. En el diseño compacto predeterminado, la propiedad es `true` y el subtotal de una región aparece en la fila propia de la región, en la parte superior de su grupo. Cuando la propiedad es `false`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; a continuación aparecen las filas de detalle y una fila independiente como `West Total` cierra el grupo.
1. Cree desde cero la `PivotTable` de ejemplo y llame a `CalculateData()`.
2. Imprima `regionField.ShowSubtotalAtTop` y lea `F3` para mostrar el diseño predeterminado con subtotales en la parte superior.
3. Establezca `regionField.ShowSubtotalAtTop` en `false` y llame de nuevo a `CalculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Vuelva a cargar el libro de trabajo guardado, obtenga de nuevo `RowFields[0]` y lea `ShowSubtotalAtTop` para mostrar que la configuración se almacena en la `PivotTable`.
Antes del cambio, el área de la tabla dinámica ocupa `E2:F12`:
- `E3` es `West` y `F3` es `60`.
- `E4` es `Q1` y `F4` es `40`.
- `E5` es `Q2` y `F5` es `20`.
- `E6` es `East`.
Después del cambio, el área de la tabla dinámica ocupa `E2:F15`:
- `E3` sigue siendo `West`, pero `F3` está vacía.
- `E4` es `Q1` y `F4` contiene `40`.
- `E5` es `Q2` y `F5` contiene `20`.
- `E6` es `West Total` y `F6` contiene `60`.
- El grupo `East` ocupa las filas 7–10 y termina con `East Total` y `70` en la fila 10.
- El grupo `North` ocupa las filas 11–14 y termina con `North Total` y `80` en la fila 14.
- `E15` es `Grand Total` y `F15` es `210`.
Las filas de subtotal independientes quedan al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales adquiere una fila de subtotal independiente.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Row, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: True
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
Console.WriteLine("F3: " + worksheet.Cells["F3"].StringValue); // This prints: F3: 60
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: East
regionField.ShowSubtotalAtTop = false;
pivotTable.CalculateData();
Console.WriteLine($"ShowSubtotalAtTop: {regionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop: False
Console.WriteLine("E3: " + worksheet.Cells["E3"].StringValue); // This prints: E3: West
string f3 = worksheet.Cells["F3"].StringValue;
Console.WriteLine($"F3 is empty: {string.IsNullOrEmpty(f3)}"); // This prints: F3 is empty: True
Console.WriteLine("E4: " + worksheet.Cells["E4"].StringValue); // This prints: E4: Q1
Console.WriteLine("F4: " + worksheet.Cells["F4"].StringValue); // This prints: F4: 40
Console.WriteLine("E5: " + worksheet.Cells["E5"].StringValue); // This prints: E5: Q2
Console.WriteLine("F5: " + worksheet.Cells["F5"].StringValue); // This prints: F5: 20
Console.WriteLine("E6: " + worksheet.Cells["E6"].StringValue); // This prints: E6: West Total
Console.WriteLine("F6: " + worksheet.Cells["F6"].StringValue); // This prints: F6: 60
Console.WriteLine("E7: " + worksheet.Cells["E7"].StringValue); // This prints: E7: East
string f7 = worksheet.Cells["F7"].StringValue;
Console.WriteLine($"F7 is empty: {string.IsNullOrEmpty(f7)}"); // This prints: F7 is empty: True
Console.WriteLine("E8: " + worksheet.Cells["E8"].StringValue); // This prints: E8: Q1
Console.WriteLine("F8: " + worksheet.Cells["F8"].StringValue); // This prints: F8: 10
Console.WriteLine("E9: " + worksheet.Cells["E9"].StringValue); // This prints: E9: Q2
Console.WriteLine("F9: " + worksheet.Cells["F9"].StringValue); // This prints: F9: 60
Console.WriteLine("E10: " + worksheet.Cells["E10"].StringValue); // This prints: E10: East Total
Console.WriteLine("F10: " + worksheet.Cells["F10"].StringValue); // This prints: F10: 70
Console.WriteLine("E11: " + worksheet.Cells["E11"].StringValue); // This prints: E11: North
string f11 = worksheet.Cells["F11"].StringValue;
Console.WriteLine($"F11 is empty: {string.IsNullOrEmpty(f11)}"); // This prints: F11 is empty: True
Console.WriteLine("E12: " + worksheet.Cells["E12"].StringValue); // This prints: E12: Q1
Console.WriteLine("F12: " + worksheet.Cells["F12"].StringValue); // This prints: F12: 30
Console.WriteLine("E13: " + worksheet.Cells["E13"].StringValue); // This prints: E13: Q2
Console.WriteLine("F13: " + worksheet.Cells["F13"].StringValue); // This prints: F13: 50
Console.WriteLine("E14: " + worksheet.Cells["E14"].StringValue); // This prints: E14: North Total
Console.WriteLine("F14: " + worksheet.Cells["F14"].StringValue); // This prints: F14: 80
Console.WriteLine("E15: " + worksheet.Cells["E15"].StringValue); // This prints: E15: Grand Total
Console.WriteLine("F15: " + worksheet.Cells["F15"].StringValue); // This prints: F15: 210
workbook.Save("outputPivotFieldSubtotalsAtBottom.xlsx");
Workbook reloadedWorkbook = new Workbook("outputPivotFieldSubtotalsAtBottom.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
PivotField reloadedRegionField = reloadedPivotTable.RowFields[0];
Console.WriteLine($"ShowSubtotalAtTop after reload: {reloadedRegionField.ShowSubtotalAtTop}"); // This prints: ShowSubtotalAtTop after reload: False
```

## **Artículos relacionados**
- [Ordenar automáticamente un campo de tabla dinámica](/cells/es/net/auto-sort-pivot-field/)
- [Ordenar manualmente un campo de tabla dinámica](/cells/es/net/manual-sort-pivot-field/)
- [Expandir y contraer elementos de un campo de tabla dinámica](/cells/es/net/expand-and-collapse-pivot-field-items/)
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="csharp" >}}