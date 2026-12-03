---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos de campo de una tabla dinámica en Aspose.Cells for Python via .NET usando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, Python via .NET, tabla dinámica, campo de tabla dinámica, orden manual, elementos dinámicos, PivotItem.move, PivotItem.position, PivotItemCollection.swap_item, PivotTable.move_item
type: docs
weight: 120
url: /es/python-net/manual-sort-pivot-field/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos de origen como de un orden alfabético.
Aspose.Cells for Python via .NET 26.11 proporciona varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.move(int offset)` mueve un elemento hacia arriba o abajo un número relativo de posiciones.
- `PivotItem.position` obtiene o establece la posición basada en cero de un elemento dentro de su campo.
- `PivotItemCollection.swap_item(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `PivotTable.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `pivot_items` del campo. Por ejemplo, `product_field.pivot_items.get("cherry")` devuelve el elemento **cherry** del campo **product**.
Un orden manual se respeta mientras el campo no esté ordenado automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas de la tabla dinámica representada muestran el nuevo orden después de llamar a `pivot_table.calculate_data()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.position_in_same_parent_node` está obsoleto. Use `PivotTable.move_item(PivotFieldType, list, bool, int)` para mover un elemento dentro de su nodo padre.
- `PivotItem.move(int offset, bool is_same_parent)` está obsoleto. Use el método de un solo argumento `PivotItem.move(int)` para todos los demás movimientos y `PivotTable.move_item(...)` para movimientos dentro de un nodo padre.
- `PivotItem.index` está obsoleto. Use `PivotItem.position`.
- `PivotItemCollection.changeitems_order(int, int)` está obsoleto. Use `PivotItemCollection.swap_item`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se lee mejor en un orden empresarial como **Alto, Medio, Bajo**, que no es ni alfabético ni el orden de los datos de origen.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden del año fiscal.
- Solo un elemento está descolocado, como un nuevo elemento que debe quedar en la parte superior o inferior, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas, y los elementos del campo interno necesitan un orden diferente dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.move(int offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo mueve el elemento hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento movería el elemento más allá de la primera o última posición, el elemento se detiene en ese límite en lugar de lanzar una excepción.
Todos los ejemplos usan los datos de origen siguientes. Cada ejemplo es un programa completo independiente que importa `aspose.cells` y `aspose.cells.pivot`, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilice los siguientes pasos para mover elementos mediante un desplazamiento relativo:
1. Cree un libro de trabajo y rellene las celdas `A1:C6` con los datos de ejemplo comunes.
2. Cree una tabla dinámica directamente asignando el resultado de `worksheet.pivot_tables.add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Use `add_field_to_area` para agregar `product` al área de filas y `amount` al área de datos, y luego llame a `pivot_table.calculate_data()`.
4. Obtenga el campo `product` mediante `pivot_table.row_fields[0]`.
5. Mueva **cherry** a la parte superior con `product_field.pivot_items.get("cherry").move(-4)`.
6. Mueva **banana** dos posiciones hacia abajo con `product_field.pivot_items.get("banana").move(2)`.
7. Llame nuevamente a `pivot_table.calculate_data()` y lea las etiquetas de fila representadas desde el rango de la tabla dinámica.
8. Imprima las etiquetas representadas y `product_field.pivot_items.get("banana").position`.
9. Guarde el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representado es `cherry apple carrot potato banana`. La posición basada en cero de **banana** es `4`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and access the first worksheet
wb = ac.Workbook()
ws = wb.worksheets[0]
# Populate source data
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual item sorting using Move
product_field = pivot_table.row_fields[0]
# A negative offset moves the item up, and a positive offset moves it down.
product_field.pivot_items.get("cherry").move(-4)
product_field.pivot_items.get("banana").move(2)
pivot_table.calculate_data()
# Retrieve the row labels from the rendered pivot table
labels = ""
for row in range(pivot_table.table_range1.start_row + 1, pivot_table.table_range1.end_row):
    labels += ws.cells.get(row, pivot_table.table_range1.start_column).string_value + " "
print(labels.strip())  # This prints: cherry apple carrot potato banana
print(product_field.pivot_items.get("banana").position)  # This prints: 4
# Save the workbook
wb.save("outputManualSortByMove.xlsx")
```

## **Establecer la posición absoluta de un elemento**
`PivotItem.position` es una propiedad entera de obtención/establecimiento basada en cero que representa la posición de un elemento entre todos los elementos de su campo. Asignar una posición mueve el elemento a esa posición, y los elementos entre su posición antigua y la nueva se desplazan una posición.
Un valor inferior a `0` se trata como la primera posición. Un valor superior a la última posición válida se trata como la última posición.
`PivotField.items` enumera los encabezados de los elementos en su orden actual. `PivotField.original_items` conserva el orden de los datos de origen, lo que permite comparar las secuencias actual y original.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Cree el libro de trabajo, rellene los datos de ejemplo comunes y cree la tabla dinámica.
2. Use `add_field_to_area` para agregar `product` al área de filas y `amount` al área de datos, y luego calcule la tabla dinámica.
3. Obtenga el campo `product` y su elemento **cherry**.
4. Lea e imprima la posición inicial de **cherry**, que es `4`.
5. Asigne `cherry.position = 0`.
6. Asigne `product_field.pivot_items.get("apple").position = 4`.
7. Llame a `pivot_table.calculate_data()`.
8. Imprima el orden actual de los elementos y el orden original de origen.
9. Imprima la posición final de **cherry**.
10. Guarde el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de origen permanece `apple banana carrot potato cherry`, y la posición final de **cherry** es `0`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Add a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Configure the pivot table fields
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Access the row field and specific pivot items
product_field = pivot_table.row_fields[0]
cherry = product_field.pivot_items.get("cherry")
# Print the original position of "cherry"
print(cherry.position)  # This prints: 4
# Manually reorder items by setting positions
cherry.position = 0
product_field.pivot_items.get("apple").position = 4
# Recalculate to apply the new order
pivot_table.calculate_data()
# Print the new order of items and the original source order
print(" ".join(product_field.items))          # This prints: cherry banana carrot potato apple
print(" ".join(product_field.original_items))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.position)  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
```

## **Intercambiar dos elementos**
`PivotItemCollection.swap_item(int index1, int index2)` intercambia dos elementos en una sola llamada. Es la única sobrecarga de `swap_item`.
Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No se refieren a índices en los datos de origen originales. Un índice fuera de la colección causa un `RuntimeError`. Proporcionar el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Cree el libro de trabajo, rellene los datos de ejemplo comunes y cree la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcule la tabla dinámica y obtenga `product_field.pivot_items` como una `PivotItemCollection`.
3. Intercambie las posiciones `0` y `4`.
4. Intercambie las posiciones `1` y `3`.
5. Llame a `pivot_table.calculate_data()` y lea las etiquetas de fila representadas.
6. Imprima las etiquetas representadas.
7. Guarde el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
# Create a new workbook and get the first worksheet
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
# Populate the source data
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
# Create a pivot table
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
# Manual sort using SwapItem
product_field = pivot_table.row_fields[0]
items = product_field.pivot_items
items.swap_item(0, 4)
items.swap_item(1, 3)
pivot_table.calculate_data()
# Read the sorted labels from the pivot table
labels = ""
table_range = pivot_table.table_range1
for row in range(table_range.start_row + 1, table_range.end_row):
    labels += worksheet.cells.get(row, table_range.start_column).string_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
```

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra encima de él. `PivotItem.move` y `PivotItem.position` cuentan posiciones a través de todos los elementos del campo, sin importar el nodo padre. En consecuencia, un desplazamiento relativo de `1` puede saltarse elementos que pertenecen a otro nodo.
Use `pivot_table.move_item(PivotFieldType region, list nodes, bool absolute, int offset)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y es `PivotFieldType.ROW` o `PivotFieldType.COLUMN`.
- `nodes` es la ruta de encabezados de elementos desde el elemento externo hasta el elemento que se va a mover.
- Una ruta como `fruit`, `cherry` identifica **cherry** dentro del nodo **fruit**.
- Una ruta que contiene un solo encabezado dirige a un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor más allá del último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`pivot_table.move_item` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Cree el libro de trabajo y rellene los datos de ejemplo comunes en `A1:C6`.
2. Cree la tabla dinámica con `worksheet.pivot_tables.add("=A1:C6", 1, 4)`.
3. Use `add_field_to_area` para agregar `category` y luego `product` al área de filas, y agregue `amount` al área de datos.
4. Llame a `pivot_table.calculate_data()`.
5. Mueva **cherry** a la primera posición dentro del nodo **fruit** con `pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Mueva **potato** una posición hacia arriba dentro del nodo **vegetable** con `pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Mueva el propio nodo externo **vegetable** a la parte superior con `pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Llame a `pivot_table.calculate_data()` y lea las etiquetas de fila representadas.
9. Imprima las etiquetas representadas.
10. Guarde el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Vuelva a cargar ese libro de trabajo con `Workbook("outputManualSortInNode.xlsx")`.
12. Obtenga la tabla dinámica recargada, llame a `calculate_data()`, lea las etiquetas nuevamente y márquelas para demostrar que el orden manual sobrevive al guardado y recarga.
La secuencia de etiquetas representada antes y después de recargar es `vegetable potato carrot fruit cherry apple banana`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
wb = ac.Workbook()
ws = wb.worksheets[0]
ws.cells.get("A1").put_value("category")
ws.cells.get("B1").put_value("product")
ws.cells.get("C1").put_value("amount")
ws.cells.get("A2").put_value("fruit")
ws.cells.get("B2").put_value("apple")
ws.cells.get("C2").put_value(50)
ws.cells.get("A3").put_value("fruit")
ws.cells.get("B3").put_value("banana")
ws.cells.get("C3").put_value(30)
ws.cells.get("A4").put_value("vegetable")
ws.cells.get("B4").put_value("carrot")
ws.cells.get("C4").put_value(20)
ws.cells.get("A5").put_value("vegetable")
ws.cells.get("B5").put_value("potato")
ws.cells.get("C5").put_value(40)
ws.cells.get("A6").put_value("fruit")
ws.cells.get("B6").put_value("cherry")
ws.cells.get("C6").put_value(25)
pivot_table = ws.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
pivot_table.move_item(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)
pivot_table.move_item(PivotFieldType.ROW, ["vegetable"], True, 0)
pivot_table.calculate_data()
labels = ""
ta = pivot_table.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    labels += ws.cells.get(row, ta.start_column).string_value + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
wb.save("outputManualSortInNode.xlsx")
reloaded_wb = ac.Workbook("outputManualSortInNode.xlsx")
reloaded_pivot = reloaded_wb.worksheets[0].pivot_tables[0]
reloaded_pivot.calculate_data()
reloaded_labels = ""
ta = reloaded_pivot.table_range1
for row in range(ta.start_row + 1, ta.end_row):
    reloaded_labels += reloaded_wb.worksheets[0].cells.get(row, ta.start_column).string_value + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un orden manual se aplica mientras el campo no esté ordenado automáticamente. Llamar a `PivotField.sort_by(SortOrder.ASCENDING)` o `PivotField.sort_by(SortOrder.DESCENDING)` anula el orden manual. Llamar a `PivotField.sort_by(SortOrder.NATURAL)` vuelve al orden manual.
Los campos de columna usan las mismas llamadas `pivot_table.move_item` que los campos de fila. Por ejemplo, `pivot_table.move_item(PivotFieldType.COLUMN, ["Q2"], False, -1)` mueve **Q2** antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/python-net/auto-sort-pivot-field/)
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/python-net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/python-net/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/python-net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python-net" >}}