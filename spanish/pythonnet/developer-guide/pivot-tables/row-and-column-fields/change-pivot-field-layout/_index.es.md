---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar el diseño de los campos de fila anidados de una tabla dinámica en Aspose.Cells for Python via .NET mediante la forma de esquema, la forma compacta, la forma tabular y subtotales configurables.
keywords: Aspose.Cells, Python via .NET, tabla dinámica, campo de tabla dinámica, show_in_outline_form, show_in_compact_form, show_subtotal_at_top, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/python-net/change-pivot-field-layout/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando se colocan dos o más campos en el área de filas de una tabla dinámica, como `region` sobre `quarter`, los elementos del campo interno se anidan bajo los elementos del campo externo. Los valores predeterminados y los resultados que se muestran en esta página se comprobaron con Aspose.Cells for Python via .NET 26.11.
Aspose.Cells controla este anidamiento mediante tres propiedades `bool` de lectura y escritura del `PivotField` externo. Estas propiedades se corresponden con las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `show_in_outline_form`: **Mostrar etiquetas de elementos en forma de esquema**
- `show_in_compact_form`: **Mostrar etiquetas del siguiente campo en la misma columna (forma compacta)**
- `show_subtotal_at_top`: **Mostrar subtotales en la parte superior del grupo**
- **`PivotField.show_in_outline_form`**
  - Es una propiedad `bool` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Al establecerla en `false`, se desactiva el diseño de esquema y se genera el diseño tabular.
  - En el diseño tabular, el primer elemento anidado comparte su fila con la etiqueta externa, la etiqueta externa no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal independiente como `West Total`.
- **`PivotField.show_in_compact_form`**
  - Es una propiedad `bool` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Mientras la propiedad sea `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo externo.
  - Al establecerla en `false`, el campo anidado recibe una columna propia, lo que genera la forma de esquema no compacta.
  - La forma compacta es un modo secundario del diseño de esquema. Por lo tanto, `show_in_compact_form` solo afecta a la representación visual mientras `show_in_outline_form` permanezca en `true`.
- **`PivotField.show_subtotal_at_top`**
  - Es una propiedad `bool` de lectura y escritura.
  - Su valor predeterminado es `true` en una tabla dinámica recién creada.
  - Cuando es `true`, el subtotal de un elemento externo aparece en la fila del propio elemento, al principio de su grupo.
  - Al establecerla en `false`, el subtotal se coloca después de las filas de detalle del grupo, en una fila independiente etiquetada con el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Las tres propiedades interactúan. `show_in_compact_form` solo afecta a la representación visual mientras `show_in_outline_form` sea `true`, y el diseño tabular generado por `show_in_outline_form = false` muestra las filas de subtotal debajo de sus grupos, independientemente del valor de `show_subtotal_at_top`.
{{% /alert %}}

Aplique estas propiedades al campo de fila externo, es decir, el campo cuyos elementos contienen el campo anidado. Después de cambiar una propiedad, llame a `pivot_table.calculate_data()` para que el rango representado de la tabla dinámica refleje el nuevo diseño. Los valores de las propiedades se almacenan en la definición de la tabla dinámica y se conservan al guardar y recargar el libro de trabajo.
Aspose.Cells también ofrece los siguientes métodos sin parámetros que afectan a toda la tabla dinámica:
- `pivot_table.show_in_compact_form()` establece `show_in_outline_form` y `show_in_compact_form` en `true` en todos los campos de fila.
- `pivot_table.show_in_outline_form()` establece `show_in_outline_form` en `true` y `show_in_compact_form` en `false` en todos los campos de fila.
- `pivot_table.show_in_tabular_form()` establece ambas propiedades en `false` en todos los campos de fila.
`show_in_tabular_form()` es un método de `PivotTable`. Para un solo campo, el diseño tabular se obtiene estableciendo en `false` la propiedad `show_in_outline_form` de ese campo.

## **Escenarios de uso posibles**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados se vuelve más ancho en el diseño de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Producir una lista tabular:** Algunos lectores prefieren una lista en la que cada grupo comienza con una fila que muestra la etiqueta externa y el primer elemento interno uno junto al otro, continúa con las filas de detalle restantes y termina con una fila de subtotal independiente. Desactivar el diseño de esquema produce este resultado.
- **Crear informes de estilo contable:** Un informe contable puede necesitar que cada subtotal aparezca después de las filas de detalle de su grupo. Al establecer `show_subtotal_at_top` en `false`, cada subtotal se mueve al final del grupo.

## **Mostrar las etiquetas anidadas en una columna independiente**
`PivotField.show_in_compact_form` controla si las etiquetas del campo anidado comparten la columna del campo externo. Una tabla dinámica creada con Aspose.Cells comienza en forma compacta.
1. Cree el libro de trabajo de ejemplo y la tabla dinámica.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `pivot_table.calculate_data()`.
3. Lea el diseño compacto predeterminado de las celdas representadas.
4. Establezca `show_in_compact_form` en `false` en `pivot_table.row_fields[0]` y llame nuevamente a `pivot_table.calculate_data()`.
5. Lea la forma de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta de `quarter` comparte la columna E con las etiquetas de `region`, mientras que los valores ocupan la columna F.
- El área representada de la tabla dinámica ocupa `E2:F12`.
Después de establecer `show_in_compact_form` en `false`, las etiquetas anidadas pasan a una columna propia mientras el diseño de esquema permanece habilitado. El diseño es el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área representada de la tabla dinámica crece hasta `E2:G12`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
region_field.show_in_compact_form = False
pivot_table.calculate_data()
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 60
workbook.save("outputPivotFieldOutlineForm.xlsx", ac.SaveFormat.XLSX)
```

## **Desactivar el diseño de esquema**
`PivotField.show_in_outline_form` controla si el campo utiliza el diseño de esquema. Al establecerlo en `false`, se desactiva ese diseño y se genera un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta externa.
- La etiqueta externa no se repite en las filas de detalle posteriores del grupo.
- Cada grupo termina con una fila de subtotal independiente.
- `show_in_compact_form` no tiene ningún efecto mientras `show_in_outline_form` sea `false`, por lo que el ejemplo lo mantiene en su valor predeterminado.
1. Cree la misma tabla dinámica de ejemplo desde cero.
2. Establezca `show_in_outline_form` en `false` en `pivot_table.row_fields[0]` y llame a `pivot_table.calculate_data()`.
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
`E12` es `Grand Total` y `G12` es `210`. En este diseño, las filas de subtotal separadas aparecen debajo de sus grupos, independientemente del valor de `show_subtotal_at_top`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
region_field.show_in_outline_form = False
pivot_table.calculate_data()
print("E2: " + worksheet.cells.get("E2").string_value)  # This prints: E2: Row Labels
print("F2: " + worksheet.cells.get("F2").string_value)  # This prints: F2: quarter
print("G2: " + worksheet.cells.get("G2").string_value)  # This prints: G2: Sum of sales
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: Q1
print("G3: " + worksheet.cells.get("G3").string_value)  # This prints: G3: 40
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: Q2
print("G4: " + worksheet.cells.get("G4").string_value)  # This prints: G4: 20
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: West Total
print("G5: " + worksheet.cells.get("G5").string_value)  # This prints: G5: 60
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: Q1
print("G6: " + worksheet.cells.get("G6").string_value)  # This prints: G6: 10
print("F7: " + worksheet.cells.get("F7").string_value)  # This prints: F7: Q2
print("G7: " + worksheet.cells.get("G7").string_value)  # This prints: G7: 60
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: East Total
print("G8: " + worksheet.cells.get("G8").string_value)  # This prints: G8: 70
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: North
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: Q1
print("G9: " + worksheet.cells.get("G9").string_value)  # This prints: G9: 30
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: Q2
print("G10: " + worksheet.cells.get("G10").string_value)  # This prints: G10: 50
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North Total
print("G11: " + worksheet.cells.get("G11").string_value)  # This prints: G11: 80
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Grand Total
print("G12: " + worksheet.cells.get("G12").string_value)  # This prints: G12: 210
workbook.save("outputPivotFieldTabularLayout.xlsx")
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.show_subtotal_at_top` controla la posición del subtotal de un elemento externo. En la forma compacta predeterminada, la propiedad es `true` y el subtotal de una región aparece en la fila de esa región, al principio de su grupo. Cuando la propiedad es `false`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; a continuación aparecen las filas de detalle y una fila independiente, como `West Total`, cierra el grupo.
1. Cree la tabla dinámica de ejemplo desde cero y llame a `pivot_table.calculate_data()`.
2. Imprima `region_field.show_subtotal_at_top` y lea `F3` para mostrar el diseño predeterminado con el subtotal en la parte superior.
3. Establezca `region_field.show_subtotal_at_top` en `false` y llame nuevamente a `pivot_table.calculate_data()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Vuelva a cargar el libro de trabajo guardado, obtenga de nuevo `pivot_table.row_fields[0]` y lea `show_subtotal_at_top` para mostrar que la configuración se almacena en la tabla dinámica.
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
- El grupo `East` ocupa las filas 7–10 y termina con `East Total` y el valor `70` en la fila 10.
- El grupo `North` ocupa las filas 11–14 y termina con `North Total` y el valor `80` en la fila 14.
- `E15` es `Grand Total` y `F15` es `210`.
Las filas de subtotal separadas están al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales incorpora una fila de subtotal independiente.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("region")
worksheet.cells.get("B1").put_value("quarter")
worksheet.cells.get("C1").put_value("sales")
worksheet.cells.get("A2").put_value("West")
worksheet.cells.get("B2").put_value("Q1")
worksheet.cells.get("C2").put_value(40)
worksheet.cells.get("A3").put_value("East")
worksheet.cells.get("B3").put_value("Q1")
worksheet.cells.get("C3").put_value(10)
worksheet.cells.get("A4").put_value("West")
worksheet.cells.get("B4").put_value("Q2")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("East")
worksheet.cells.get("B5").put_value("Q2")
worksheet.cells.get("C5").put_value(60)
worksheet.cells.get("A6").put_value("North")
worksheet.cells.get("B6").put_value("Q1")
worksheet.cells.get("C6").put_value(30)
worksheet.cells.get("A7").put_value("North")
worksheet.cells.get("B7").put_value("Q2")
worksheet.cells.get("C7").put_value(50)
pivot_table = worksheet.pivot_tables.add("=A1:C7", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "region")
pivot_table.add_field_to_area(PivotFieldType.ROW, "quarter")
pivot_table.add_field_to_area(PivotFieldType.DATA, "sales")
pivot_table.calculate_data()
region_field = pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: True
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
print("F3: " + worksheet.cells.get("F3").string_value)  # This prints: F3: 60
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: East
region_field.show_subtotal_at_top = False
pivot_table.calculate_data()
print(f"ShowSubtotalAtTop: {region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop: False
print("E3: " + worksheet.cells.get("E3").string_value)  # This prints: E3: West
f3 = worksheet.cells.get("F3").string_value
print(f"F3 is empty: {f3 is None or f3 == ''}")  # This prints: F3 is empty: True
print("E4: " + worksheet.cells.get("E4").string_value)  # This prints: E4: Q1
print("F4: " + worksheet.cells.get("F4").string_value)  # This prints: F4: 40
print("E5: " + worksheet.cells.get("E5").string_value)  # This prints: E5: Q2
print("F5: " + worksheet.cells.get("F5").string_value)  # This prints: F5: 20
print("E6: " + worksheet.cells.get("E6").string_value)  # This prints: E6: West Total
print("F6: " + worksheet.cells.get("F6").string_value)  # This prints: F6: 60
print("E7: " + worksheet.cells.get("E7").string_value)  # This prints: E7: East
f7 = worksheet.cells.get("F7").string_value
print(f"F7 is empty: {f7 is None or f7 == ''}")  # This prints: F7 is empty: True
print("E8: " + worksheet.cells.get("E8").string_value)  # This prints: E8: Q1
print("F8: " + worksheet.cells.get("F8").string_value)  # This prints: F8: 10
print("E9: " + worksheet.cells.get("E9").string_value)  # This prints: E9: Q2
print("F9: " + worksheet.cells.get("F9").string_value)  # This prints: F9: 60
print("E10: " + worksheet.cells.get("E10").string_value)  # This prints: E10: East Total
print("F10: " + worksheet.cells.get("F10").string_value)  # This prints: F10: 70
print("E11: " + worksheet.cells.get("E11").string_value)  # This prints: E11: North
f11 = worksheet.cells.get("F11").string_value
print(f"F11 is empty: {f11 is None or f11 == ''}")  # This prints: F11 is empty: True
print("E12: " + worksheet.cells.get("E12").string_value)  # This prints: E12: Q1
print("F12: " + worksheet.cells.get("F12").string_value)  # This prints: F12: 30
print("E13: " + worksheet.cells.get("E13").string_value)  # This prints: E13: Q2
print("F13: " + worksheet.cells.get("F13").string_value)  # This prints: F13: 50
print("E14: " + worksheet.cells.get("E14").string_value)  # This prints: E14: North Total
print("F14: " + worksheet.cells.get("F14").string_value)  # This prints: F14: 80
print("E15: " + worksheet.cells.get("E15").string_value)  # This prints: E15: Grand Total
print("F15: " + worksheet.cells.get("F15").string_value)  # This prints: F15: 210
workbook.save("outputPivotFieldSubtotalsAtBottom.xlsx", ac.SaveFormat.XLSX)
reloaded_workbook = ac.Workbook("outputPivotFieldSubtotalsAtBottom.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
reloaded_region_field = reloaded_pivot_table.row_fields[0]
print(f"ShowSubtotalAtTop after reload: {reloaded_region_field.show_subtotal_at_top}")  # This prints: ShowSubtotalAtTop after reload: False
```

## **Artículos relacionados**
- [Ordenar automáticamente un campo de tabla dinámica](/cells/es/python-net/auto-sort-pivot-field/)
- [Ordenar manualmente un campo de tabla dinámica](/cells/es/python-net/manual-sort-pivot-field/)
- [Expandir y contraer elementos de un campo de tabla dinámica](/cells/es/python-net/expand-and-collapse-pivot-field-items/)
- [Agrupar campos de tabla dinámica en una tabla dinámica](/cells/es/python-net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de un campo de tabla dinámica](/cells/es/python-net/discrete-group-pivot-fields/)

{{< app/cells/assistant language="python-net" >}}