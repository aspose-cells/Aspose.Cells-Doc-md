---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos del campo de una tabla dinámica en Aspose.Cells for Python via Java usando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, Python via Java, tabla dinámica, campo de tabla dinámica, orden manual, elementos dinámicos, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /es/python-java/manual-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos de origen como de un orden alfabético.
Aspose.Cells for Python via Java 26.11 ofrece varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.move(int offset)` mueve un elemento arriba o abajo un número relativo de posiciones.
- `PivotItem.getPosition()` obtiene la posición basada en cero de un elemento dentro de su campo; `PivotItem.setPosition(int)` establece la posición.
- `PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `PivotTable.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `getPivotItems()` del campo. Por ejemplo, `product_field.getPivotItems().get("cherry")` devuelve el elemento **cherry** del campo **product**.
Un orden manual se respeta mientras el campo no se ordena automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas de la tabla dinámica representada muestran el nuevo orden después de llamar a `pivot_table.calculateData()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.getPositionInSameParentNode()` está obsoleto. Use `pivot_table.moveItem(PivotFieldType, list, boolean, int)` para mover un elemento dentro de su nodo padre.
- `PivotItem.move(int offset, boolean isSameParent)` está obsoleto. Use el `PivotItem.move(int)` de un solo argumento para todos los demás movimientos y `pivot_table.moveItem(...)` para movimientos dentro de un nodo padre.
- `PivotItem.getIndex()` está obsoleto. Use `PivotItem.getPosition()` / `PivotItem.setPosition(int)`.
- `PivotItemCollection.changeitemsOrder(int, int)` está obsoleto. Use `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se interpreta mejor en un orden empresarial como **Alto, Medio, Bajo**, que no es ni alfabético ni el orden de los datos de origen.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden del año fiscal.
- Solo un elemento está desubicado, como un nuevo elemento que pertenece al principio o al final, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas, y los elementos del campo interno necesitan un orden diferente dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.move(int offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo mueve el elemento hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento movería el elemento más allá de la primera o última posición, el elemento se detiene en ese límite en lugar de lanzar una excepción.
Todos los ejemplos usan los siguientes datos de origen. Cada ejemplo es un programa completo independiente que importa `jpype` y `asposecells`, extrae las clases API de `asposecells.api`, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilice los siguientes pasos para mover elementos mediante un desplazamiento relativo:
1. Cree un libro de trabajo y rellene las celdas `A1:C6` con los datos de muestra comunes.
2. Cree una tabla dinámica directamente asignando el resultado de `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Use `addFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego llame a `pivot_table.calculateData()`.
4. Obtenga el campo `product` a través de `pivot_table.getRowFields().get(0)`.
5. Mueva **cherry** a la parte superior con `product_field.getPivotItems().get("cherry").move(-4)`.
6. Mueva **banana** hacia abajo dos posiciones con `product_field.getPivotItems().get("banana").move(2)`.
7. Llame a `pivot_table.calculateData()` nuevamente y lea las etiquetas de fila representadas del rango de la tabla dinámica.
8. Imprima las etiquetas representadas y `product_field.getPivotItems().get("banana").getPosition()`.
9. Guarde el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representado es `cherry apple carrot potato banana`. La posición basada en cero de **banana** es `4`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Configure pivot fields
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Get the row field for "product"
product_field = pivot_table.getRowFields().get(0)
# Manual item moves: negative offset moves up, positive offset moves down
product_field.getPivotItems().get("cherry").move(-4)
product_field.getPivotItems().get("banana").move(2)
# Recalculate after manual sorting
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels_parts = []
ta = pivot_table.getTableRange1()
start_row = ta.StartRow + 1
end_row = ta.EndRow
start_col = ta.StartColumn
for row in range(start_row, end_row):
    cell = worksheet.getCells().get(row, start_col)
    labels_parts.append(cell.getStringValue())
labels = " ".join(labels_parts)
print(labels.strip())  # This prints: cherry apple carrot potato banana
# Print the position of the "banana" item (zero-based)
banana_position = product_field.getPivotItems().get("banana").getPosition()
print(banana_position)  # This prints: 4
# Save the workbook
workbook.save("outputManualSortByMove.xlsx")
jpype.shutdownJVM()
```

## **Establecer la posición absoluta de un elemento**
`PivotItem.getPosition()` lee y `PivotItem.setPosition(int)` escribe la posición basada en cero de un elemento entre todos los elementos de su campo. Establecer una posición mueve el elemento a esa posición, y los elementos entre la posición antigua y la nueva se desplazan una posición.
Un valor inferior a `0` se trata como la primera posición. Un valor superior a la última posición válida se trata como la última posición.
`PivotField.getItems()` enumera los títulos de los elementos en su orden actual. `PivotField.getOriginalItems()` conserva el orden de los datos de origen, lo que permite comparar las secuencias actual y original.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Cree el libro de trabajo, rellene los datos de muestra comunes y cree la tabla dinámica.
2. Use `addFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego calcule la tabla dinámica.
3. Obtenga el campo `product` y su elemento **cherry**.
4. Lea e imprima la posición inicial de **cherry**, que es `4`.
5. Establezca `cherry` en la primera posición con `cherry.setPosition(0)`.
6. Establezca `apple` en la última posición con `product_field.getPivotItems().get("apple").setPosition(4)`.
7. Llame a `pivot_table.calculateData()`.
8. Imprima el orden actual de los elementos y el orden original de la fuente.
9. Imprima la posición final de **cherry**.
10. Guarde el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de la fuente permanece `apple banana carrot potato cherry`, y la posición final de **cherry** es `0`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate initial data
pivot_table.calculateData()
# Access the row field (product)
product_field = pivot_table.getRowFields().get(0)
# Get the "cherry" pivot item
cherry = product_field.getPivotItems().get("cherry")
print(cherry.getPosition())  # This prints: 4
# Manual reordering by setting positions
cherry.setPosition(0)
product_field.getPivotItems().get("apple").setPosition(4)
# Recalculate after reordering
pivot_table.calculateData()
# Print the current order of items
print(" ".join(list(product_field.getItems())))  # This prints: cherry banana carrot potato apple
print(" ".join(list(product_field.getOriginalItems())))  # This prints: apple banana carrot potato cherry
# Verify the new position of "cherry"
print(cherry.getPosition())  # This prints: 0
# Save the workbook
workbook.save("outputManualSortByPosition.xlsx")
jpype.shutdownJVM()
```

## **Intercambiar dos elementos**
`PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en una sola llamada. Es la única sobrecarga de `swapItem`.
Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No se refieren a índices en los datos de origen. Un índice fuera de la colección provoca una `java.lang.IndexOutOfBoundsException`. Proveer el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Cree el libro de trabajo, rellene los datos de muestra comunes y cree la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcule la tabla dinámica y obtenga `product_field.getPivotItems()` como `PivotItemCollection`.
3. Intercambie las posiciones `0` y `4` con `product_field.getPivotItems().swapItem(0, 4)`.
4. Intercambie las posiciones `1` y `3` con `product_field.getPivotItems().swapItem(1, 3)`.
5. Llame a `pivot_table.calculateData()` y lea las etiquetas de fila representadas.
6. Imprima las etiquetas representadas.
7. Guarde el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
cells = worksheet.getCells()
# Fill data into cells
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
# Add fields to the pivot table
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Calculate data before manual sorting
pivot_table.calculateData()
# Get the product field and its items
product_field = pivot_table.getRowFields().get(0)
items = product_field.getPivotItems()
# Manual sort using swap
items.swapItem(0, 4)
items.swapItem(1, 3)
# Recalculate after sorting
pivot_table.calculateData()
# Read and print the sorted row labels
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    cell_value = worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    labels += cell_value + " "
print(labels.strip())  # This prints: cherry potato carrot banana apple
# Save the workbook
workbook.save("outputManualSortBySwap.xlsx")
jpype.shutdownJVM()
```

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra encima de él. `PivotItem.move` y `PivotItem.setPosition` cuentan posiciones en todos los elementos del campo, sin importar el nodo padre. En consecuencia, un desplazamiento relativo de `1` puede saltar elementos que pertenecen a otro nodo.
Use `pivot_table.moveItem(PivotFieldType region, list nodes, boolean absolute, int offset)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y es `PivotFieldType.ROW` o `PivotFieldType.COLUMN`.
- `nodes` es la ruta de leyendas de elementos desde el elemento externo hasta el elemento que se mueve.
- Una ruta como `fruit`, `cherry` identifica **cherry** dentro del nodo **fruit**.
- Una ruta que contiene una sola leyenda dirige a un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor más allá del último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`pivot_table.moveItem` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Cree el libro de trabajo y rellene los datos de muestra comunes en `A1:C6`.
2. Cree la tabla dinámica con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Use `addFieldToArea` para agregar `category` y luego `product` al área de filas, y `amount` al área de datos.
4. Llame a `pivot_table.calculateData()`.
5. Mueva **cherry** a la primera posición dentro del nodo **fruit** con `pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)`.
6. Mueva **potato** una posición hacia arriba dentro del nodo **vegetable** con `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)`.
7. Mueva el nodo externo **vegetable** mismo a la parte superior con `pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)`.
8. Llame a `pivot_table.calculateData()` y lea las etiquetas de fila representadas.
9. Imprima las etiquetas representadas.
10. Guarde el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Recargue ese libro de trabajo con `Workbook("outputManualSortInNode.xlsx")`.
12. Obtenga la tabla dinámica recargada, llame a `calculateData()`, lea las etiquetas nuevamente y eléelas para demostrar que el orden manual sobrevive al guardado y recarga.
La secuencia de etiquetas representada antes y después de la recarga es `vegetable potato carrot fruit cherry apple banana`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, PivotFieldType, PivotFieldType as PFType
# Create a new workbook and get the first worksheet
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
# Populate source data
cells = worksheet.getCells()
cells.get("A1").putValue("category")
cells.get("B1").putValue("product")
cells.get("C1").putValue("amount")
cells.get("A2").putValue("fruit")
cells.get("B2").putValue("apple")
cells.get("C2").putValue(50.0)
cells.get("A3").putValue("fruit")
cells.get("B3").putValue("banana")
cells.get("C3").putValue(30.0)
cells.get("A4").putValue("vegetable")
cells.get("B4").putValue("carrot")
cells.get("C4").putValue(20.0)
cells.get("A5").putValue("vegetable")
cells.get("B5").putValue("potato")
cells.get("C5").putValue(40.0)
cells.get("A6").putValue("fruit")
cells.get("B6").putValue("cherry")
cells.get("C6").putValue(25.0)
# Add a pivot table
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# Initial calculation
pivot_table.calculateData()
# Manual item moves within the row field hierarchy
pivot_table.moveItem(PivotFieldType.ROW, ["fruit", "cherry"], True, 0)      # cherry to first position under fruit
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable", "potato"], False, -1)  # potato up one position under vegetable
pivot_table.moveItem(PivotFieldType.ROW, ["vegetable"], True, 0)          # vegetable node to top
# Recalculate to reflect the changes
pivot_table.calculateData()
# Collect labels from the rendered pivot table
labels = ""
range_area = pivot_table.getTableRange1()
start_row = range_area.StartRow + 1
end_row = range_area.EndRow
start_col = range_area.StartColumn
for row in range(start_row, end_row):
    labels += worksheet.getCells().get(row, start_col).getStringValue() + " "
print(labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
# Save the workbook
workbook.save("outputManualSortInNode.xlsx")
# Reload the workbook and verify that the ordering persisted
reloaded_workbook = Workbook("outputManualSortInNode.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot = reloaded_worksheet.getPivotTables().get(0)
reloaded_pivot.calculateData()
reloaded_labels = ""
reloaded_range = reloaded_pivot.getTableRange1()
reloaded_start_row = reloaded_range.StartRow + 1
reloaded_end_row = reloaded_range.EndRow
reloaded_start_col = reloaded_range.StartColumn
for row in range(reloaded_start_row, reloaded_end_row):
    reloaded_labels += reloaded_worksheet.getCells().get(row, reloaded_start_col).getStringValue() + " "
print(reloaded_labels.strip())  # This prints: vegetable potato carrot fruit cherry apple banana
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Un orden manual se aplica mientras el campo no se ordena automáticamente. Llamar a `PivotField.sortBy(SortOrder.ASCENDING)` o `PivotField.sortBy(SortOrder.DESCENDING)` anula el orden manual. Llamar a `PivotField.sortBy(SortOrder.NATURAL)` vuelve al orden manual.
Los campos de columna utilizan las mismas llamadas `pivot_table.moveItem` que los campos de fila. Por ejemplo, `pivot_table.moveItem(PivotFieldType.COLUMN, ["Q2"], False, -1)` mueve **Q2** antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/python-java/auto-sort-pivot-field/)
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/python-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/python-java/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}