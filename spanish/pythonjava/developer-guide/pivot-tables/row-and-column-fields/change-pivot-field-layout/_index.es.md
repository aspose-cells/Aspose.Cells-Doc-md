---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar los diseños de los campos de fila anidados de una tabla dinámica en Aspose.Cells for Python via Java mediante la forma de esquema, la forma compacta, la forma tabular y subtotales configurables de la tabla dinámica.
keywords: Aspose.Cells, Python via Java, tabla dinámica, campo dinámico, showInOutlineForm, showInCompactForm, showSubtotalAtTop, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/python-java/change-pivot-field-layout/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una tabla dinámica, por ejemplo, `region` por encima de `quarter`, los elementos del campo interno se anidan bajo los elementos del campo externo. Los valores predeterminados y los resultados que se muestran en esta página se comprobaron con Aspose.Cells for Python via Java 26.11.
Aspose.Cells controla este anidamiento mediante tres propiedades `boolean` de lectura y escritura del `PivotField` externo. Estas propiedades corresponden a las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `getShowInOutlineForm()` / `setShowInOutlineForm(False)`: **Mostrar las etiquetas de los elementos en forma de esquema**
- `getShowInCompactForm()` / `setShowInCompactForm(False)`: **Mostrar las etiquetas del campo siguiente en la misma columna (forma compacta)**
- `getShowSubtotalAtTop()` / `setShowSubtotalAtTop(False)`: **Mostrar los subtotales en la parte superior del grupo**
- **`PivotField.getShowInOutlineForm()` y `PivotField.setShowInOutlineForm(...)`**
  - Estos son los miembros `boolean` de lectura y escritura.
  - El valor predeterminado de `getShowInOutlineForm()` es `true` en una tabla dinámica recién creada.
  - Al llamar a `setShowInOutlineForm(false)`, se desactiva el diseño de esquema y se produce el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta externa, la etiqueta externa no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal independiente como `West Total`.
- **`PivotField.getShowInCompactForm()` y `PivotField.setShowInCompactForm(...)`**
  - Estos son los miembros `boolean` de lectura y escritura.
  - El valor predeterminado de `getShowInCompactForm()` es `true` en una tabla dinámica recién creada.
  - Mientras la propiedad sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo externo.
  - Al llamar a `setShowInCompactForm(false)`, el campo anidado obtiene una columna propia, lo que produce la forma de esquema no compacta.
  - La forma compacta es un submodo del diseño de esquema. Por lo tanto, `getShowInCompactForm()` solo afecta a la representación visual mientras `getShowInOutlineForm()` siga siendo `true`.
- **`PivotField.getShowSubtotalAtTop()` y `PivotField.setShowSubtotalAtTop(...)`**
  - Estos son los miembros `boolean` de lectura y escritura.
  - El valor predeterminado de `getShowSubtotalAtTop()` es `true` en una tabla dinámica recién creada.
  - Cuando es `true`, el subtotal de un elemento externo aparece en la fila propia de ese elemento, en la parte superior de su grupo.
  - Al llamar a `setShowSubtotalAtTop(false)`, el subtotal se coloca después de las filas de detalle del grupo, en una fila independiente con una etiqueta formada por el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Las tres propiedades interactúan. `getShowInCompactForm()` solo afecta a la representación visual mientras `getShowInOutlineForm()` sea `true`, y el diseño tabular producido por `setShowInOutlineForm(false)` muestra las filas de subtotal debajo de sus grupos, independientemente del valor de `getShowSubtotalAtTop()`.
{{% /alert %}}

Aplique estas propiedades al campo de fila externo, que es el campo cuyos elementos contienen el campo anidado. Después de cambiar una propiedad, llame a `PivotTable.calculateData()` para que el rango de la tabla dinámica que se muestra refleje el nuevo diseño. Los valores de las propiedades se almacenan en la definición de la tabla dinámica y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también ofrece los siguientes atajos sin parámetros aplicables a toda la tabla:
- `PivotTable.showInCompactForm()` activa la forma de esquema y la forma compacta para todos los campos de fila.
- `PivotTable.showInOutlineForm()` activa la forma de esquema y desactiva la forma compacta para todos los campos de fila.
- `PivotTable.showInTabularForm()` desactiva ambas formas para todos los campos de fila.
`showInTabularForm()` es un método de `PivotTable`. Para un solo campo, el diseño tabular se obtiene llamando a `setShowInOutlineForm(false)` en ese campo.

## **Posibles escenarios de uso**
- **Reducir la anchura horizontal:** Un informe con varios campos de fila anidados adquiere una anchura mayor en la forma de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Producir una lista tabular:** Algunos lectores prefieren una lista en la que cada grupo comienza con la etiqueta externa y el primer elemento interno uno al lado del otro, continúa con las filas de detalle restantes y termina con una fila de subtotal independiente. Al desactivar el diseño de esquema, se obtiene este resultado.
- **Crear informes de estilo contable:** Un informe contable puede necesitar que cada subtotal aparezca después de las filas de detalle de su grupo. La llamada a `setShowSubtotalAtTop(false)` mueve cada subtotal al final del grupo.

## **Mostrar las etiquetas anidadas en una columna separada**
`PivotField.getShowInCompactForm()` controla si las etiquetas del campo anidado comparten la columna del campo externo. Una tabla dinámica creada con Aspose.Cells se inicia en forma compacta.
1. Cree el libro de trabajo de ejemplo y la tabla dinámica.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `calculateData()`.
3. Lea el diseño compacto predeterminado en las celdas de la tabla dinámica.
4. Llame a `setShowInCompactForm(false)` en `pivotTable.getRowFields().get(0)` y, a continuación, llame de nuevo a `calculateData()`.
5. Lea el diseño de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta del trimestre comparte la columna E con las etiquetas de región, mientras que los valores ocupan la columna F.
- El área de la tabla dinámica que se muestra ocupa `E2:F12`.
Después de llamar a `setShowInCompactForm(false)`, las etiquetas anidadas pasan a una columna propia mientras el diseño de esquema sigue habilitado. El diseño es entonces el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área de la tabla dinámica que se muestra se amplía hasta `E2:G12`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("E2: " + worksheet.getCells().get("E2").getStringValue())  # This prints: E2: Row Labels
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
region_field.setShowInCompactForm(False)
pivot_table.calculateData()
print("F2: " + worksheet.getCells().get("F2").getStringValue())  # This prints: F2: quarter
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: Q1
print("G3: " + worksheet.getCells().get("G3").getStringValue())  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx")
jpype.shutdownJVM()
```

## **Desactivar el diseño de esquema**
`PivotField.getShowInOutlineForm()` controla si el campo utiliza el diseño de esquema. Al llamar a `setShowInOutlineForm(false)`, este diseño se desactiva y se produce un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta externa.
- La etiqueta externa no se repite en las filas de detalle siguientes del grupo.
- Cada grupo termina con una fila de subtotal independiente.
- `getShowInCompactForm()` no tiene ningún efecto mientras `getShowInOutlineForm()` sea `false`, por lo que el ejemplo lo deja en su valor predeterminado.
1. Cree desde cero la misma tabla dinámica de ejemplo.
2. Llame a `setShowInOutlineForm(false)` en `pivotTable.getRowFields().get(0)` y llame a `calculateData()`.
3. Lea el diseño tabular en las celdas de la tabla dinámica.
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
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal independientes aparecen debajo de sus grupos, independientemente del valor de `getShowSubtotalAtTop()`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.setShowInOutlineForm(False)
pivot_table.calculateData()
print(f"E2: {worksheet.getCells().get('E2').getStringValue()}")  # This prints: E2: Row Labels
print(f"F2: {worksheet.getCells().get('F2').getStringValue()}")  # This prints: F2: quarter
print(f"G2: {worksheet.getCells().get('G2').getStringValue()}")  # This prints: G2: Sum of sales
print(f"E3: {worksheet.getCells().get('E3').getStringValue()}")  # This prints: E3: West
print(f"F3: {worksheet.getCells().get('F3').getStringValue()}")  # This prints: F3: Q1
print(f"G3: {worksheet.getCells().get('G3').getStringValue()}")  # This prints: G3: 40
print(f"F4: {worksheet.getCells().get('F4').getStringValue()}")  # This prints: F4: Q2
print(f"G4: {worksheet.getCells().get('G4').getStringValue()}")  # This prints: G4: 20
print(f"E5: {worksheet.getCells().get('E5').getStringValue()}")  # This prints: E5: West Total
print(f"G5: {worksheet.getCells().get('G5').getStringValue()}")  # This prints: G5: 60
print(f"E6: {worksheet.getCells().get('E6').getStringValue()}")  # This prints: E6: East
print(f"F6: {worksheet.getCells().get('F6').getStringValue()}")  # This prints: F6: Q1
print(f"G6: {worksheet.getCells().get('G6').getStringValue()}")  # This prints: G6: 10
print(f"F7: {worksheet.getCells().get('F7').getStringValue()}")  # This prints: F7: Q2
print(f"G7: {worksheet.getCells().get('G7').getStringValue()}")  # This prints: G7: 60
print(f"E8: {worksheet.getCells().get('E8').getStringValue()}")  # This prints: E8: East Total
print(f"G8: {worksheet.getCells().get('G8').getStringValue()}")  # This prints: G8: 70
print(f"E9: {worksheet.getCells().get('E9').getStringValue()}")  # This prints: E9: North
print(f"F9: {worksheet.getCells().get('F9').getStringValue()}")  # This prints: F9: Q1
print(f"G9: {worksheet.getCells().get('G9').getStringValue()}")  # This prints: G9: 30
print(f"F10: {worksheet.getCells().get('F10').getStringValue()}")  # This prints: F10: Q2
print(f"G10: {worksheet.getCells().get('G10').getStringValue()}")  # This prints: G10: 50
print(f"E11: {worksheet.getCells().get('E11').getStringValue()}")  # This prints: E11: North Total
print(f"G11: {worksheet.getCells().get('G11').getStringValue()}")  # This prints: G11: 80
print(f"E12: {worksheet.getCells().get('E12').getStringValue()}")  # This prints: E12: Grand Total
print(f"G12: {worksheet.getCells().get('G12').getStringValue()}")  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
jpype.shutdownJVM()
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.getShowSubtotalAtTop()` controla la posición del subtotal de un elemento externo. En el diseño compacto predeterminado, la propiedad es `true` y el subtotal de una región aparece en la fila propia de la región, en la parte superior de su grupo. Cuando la propiedad es `false`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; después aparecen las filas de detalle y una fila independiente como `West Total` cierra el grupo.
1. Cree la tabla dinámica de ejemplo desde cero y llame a `calculateData()`.
2. Imprima `regionField.getShowSubtotalAtTop()` y lea `F3` para mostrar el diseño predeterminado con el subtotal en la parte superior.
3. Llame a `setShowSubtotalAtTop(false)` en `regionField` y llame de nuevo a `calculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Vuelva a cargar el libro de trabajo guardado, obtenga de nuevo `getRowFields().get(0)` y lea `getShowSubtotalAtTop()` para mostrar que la configuración se almacena en la tabla dinámica.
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
Las filas de subtotal independientes están al final de cada grupo. El área de la tabla dinámica se amplía en tres filas porque cada uno de los tres grupos regionales incorpora una fila de subtotal independiente.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.ROW, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
print("F3: " + worksheet.getCells().get("F3").getStringValue())  # This prints: F3: 60
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: East
region_field.setShowSubtotalAtTop(False)
pivot_table.calculateData()
print("ShowSubtotalAtTop: " + str(region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.getCells().get("E3").getStringValue())  # This prints: E3: West
f3 = worksheet.getCells().get("F3").getStringValue()
print("F3 is empty: " + str(f3 == ""))  # This prints: F3 is empty: True
print("E4: " + worksheet.getCells().get("E4").getStringValue())  # This prints: E4: Q1
print("F4: " + worksheet.getCells().get("F4").getStringValue())  # This prints: F4: 40
print("E5: " + worksheet.getCells().get("E5").getStringValue())  # This prints: E5: Q2
print("F5: " + worksheet.getCells().get("F5").getStringValue())  # This prints: F5: 20
print("E6: " + worksheet.getCells().get("E6").getStringValue())  # This prints: E6: West Total
print("F6: " + worksheet.getCells().get("F6").getStringValue())  # This prints: F6: 60
print("E7: " + worksheet.getCells().get("E7").getStringValue())  # This prints: E7: East
f7 = worksheet.getCells().get("F7").getStringValue()
print("F7 is empty: " + str(f7 == ""))  # This prints: F7 is empty: True
print("E8: " + worksheet.getCells().get("E8").getStringValue())  # This prints: E8: Q1
print("F8: " + worksheet.getCells().get("F8").getStringValue())  # This prints: F8: 10
print("E9: " + worksheet.getCells().get("E9").getStringValue())  # This prints: E9: Q2
print("F9: " + worksheet.getCells().get("F9").getStringValue())  # This prints: F9: 60
print("E10: " + worksheet.getCells().get("E10").getStringValue())  # This prints: E10: East Total
print("F10: " + worksheet.getCells().get("F10").getStringValue())  # This prints: F10: 70
print("E11: " + worksheet.getCells().get("E11").getStringValue())  # This prints: E11: North
f11 = worksheet.getCells().get("F11").getStringValue()
print("F11 is empty: " + str(f11 == ""))  # This prints: F11 is empty: True
print("E12: " + worksheet.getCells().get("E12").getStringValue())  # This prints: E12: Q1
print("F12: " + worksheet.getCells().get("F12").getStringValue())  # This prints: F12: 30
print("E13: " + worksheet.getCells().get("E13").getStringValue())  # This prints: E13: Q2
print("F13: " + worksheet.getCells().get("F13").getStringValue())  # This prints: F13: 50
print("E14: " + worksheet.getCells().get("E14").getStringValue())  # This prints: E14: North Total
print("F14: " + worksheet.getCells().get("F14").getStringValue())  # This prints: F14: 80
print("E15: " + worksheet.getCells().get("E15").getStringValue())  # This prints: E15: Grand Total
print("F15: " + worksheet.getCells().get("F15").getStringValue())  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_workbook = Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
reloaded_region_field = reloaded_pivot_table.getRowFields().get(0)
print("ShowSubtotalAtTop after reload: " + str(reloaded_region_field.getShowSubtotalAtTop()))  # This prints: ShowSubtotalAtTop after reload: False
jpype.shutdownJVM()
```

## **Artículos relacionados**
- [Ordenar automáticamente el campo dinámico](/cells/es/python-java/auto-sort-pivot-field/)
- [Ordenar manualmente el campo dinámico](/cells/es/python-java/manual-sort-pivot-field/)
- [Expandir y contraer elementos de campos dinámicos](/cells/es/python-java/expand-and-collapse-pivot-field-items/)
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/python-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos dinámicos](/cells/es/python-java/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python" >}}