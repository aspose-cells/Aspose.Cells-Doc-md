---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos de campo de tabla dinámica en Aspose.Cells for Node.js via Java utilizando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, Node.js via Java, tabla dinámica, campo de tabla dinámica, orden manual, elementos dinámicos, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /es/nodejs-java/manual-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos de origen como del orden alfabético.
Aspose.Cells for Node.js via Java 26.11 proporciona varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.move(int offset)` mueve un elemento hacia arriba o hacia abajo una cantidad relativa de posiciones.
- `PivotItem.getPosition` y `PivotItem.setPosition(int)` obtienen y establecen la posición basada en cero de un elemento dentro de su campo.
- `PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `getPivotItems()` del campo. Por ejemplo, `productField.getPivotItems().get("cherry")` devuelve el elemento `cherry` del campo `product`.
Se respeta un orden manual mientras el campo no se ordena automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas representadas de la tabla dinámica muestran el nuevo orden después de llamar a `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.getPositionInSameParentNode` está obsoleto. Utilice `pivotTable.moveItem(PivotFieldType, String[], boolean, int)` para mover un elemento dentro de su nodo padre.
- `PivotItem.move(int offset, boolean isSameParent)` está obsoleto. Utilice la versión actual de un solo argumento `PivotItem.move(int)` para todos los demás movimientos y `pivotTable.moveItem(...)` para movimientos dentro de un nodo padre.
- `PivotItem.getIndex` está obsoleto. Utilice `PivotItem.getPosition`.
- `PivotItemCollection.changeitemsOrder(int, int)` está obsoleto. Utilice `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se lee mejor en un orden empresarial como **Alto, Medio, Bajo**, que no es ni alfabético ni el orden de los datos de origen.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden del año fiscal.
- Solo un elemento está fuera de lugar, como un nuevo elemento que debe estar en la parte superior o al final, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas, y los elementos del campo interno necesitan un orden diferente dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.move(int offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo mueve el elemento hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento movería el elemento más allá de la primera o última posición, el elemento se detiene en ese límite en lugar de lanzar una excepción.
Todos los ejemplos usan los siguientes datos de origen. Cada ejemplo es un programa completo independiente que utiliza el paquete `aspose.cells`, cargado con `require("aspose.cells")`, que expone las clases de la API de Aspose.Cells en la raíz del paquete, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilice los siguientes pasos para mover elementos mediante un desplazamiento relativo:
1. Crear un libro de trabajo y poblar las celdas `A1:C6` con los datos de ejemplo comunes.
2. Crear una tabla dinámica directamente asignando el resultado de `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Usar `addFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego llamar a `pivotTable.calculateData()`.
4. Obtener el campo `product` a través de `pivotTable.getRowFields().get(0)`.
5. Mover `cherry` a la parte superior con `productField.getPivotItems().get("cherry").move(-4)`.
6. Mover `banana` hacia abajo dos posiciones con `productField.getPivotItems().get("banana").move(2)`.
7. Llamar a `pivotTable.calculateData()` nuevamente y leer las etiquetas de fila representadas desde el rango de la tabla dinámica.
8. Imprimir las etiquetas representadas y `productField.getPivotItems().get("banana").getPosition()`.
9. Guardar el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representado es `cherry apple carrot potato banana`. La posición basada en cero de `banana` es `4`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry apple carrot potato banana
// Print the position of the "banana" item (zero-based)
console.log(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
// Save the workbook
workbook.save("outputManualSortByMove.xlsx");
```

## **Establecer la posición absoluta de un elemento**
`PivotItem.getPosition` y `PivotItem.setPosition(int)` leen y escriben una propiedad de posición basada en cero que representa la posición de un elemento entre todos los elementos de su campo. Establecer una posición mueve el elemento a esa posición, y los elementos entre su posición anterior y la nueva se desplazan una posición.
Un valor inferior a `0` se trata como la primera posición. Un valor superior a la última posición válida se trata como la última posición.
`PivotField.getItems()` enumera los títulos de los elementos en su orden actual. `PivotField.getOriginalItems()` conserva el orden de los datos de origen, permitiendo comparar la secuencia actual con la original.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Crear el libro de trabajo, poblar los datos de ejemplo comunes y crear la tabla dinámica.
2. Usar `addFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego calcular la tabla dinámica.
3. Obtener el campo `product` y su elemento `cherry`.
4. Leer e imprimir la posición inicial de `cherry`, que es `4`.
5. Establecer `cherry` en la primera posición con `cherry.setPosition(0)`.
6. Establecer `apple` en la última posición con `productField.getPivotItems().get("apple").setPosition(4)`.
7. Llamar a `pivotTable.calculateData()`.
8. Imprimir el orden actual de los elementos y el orden original de origen.
9. Imprimir la posición final de `cherry`.
10. Guardar el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de origen sigue siendo `apple banana carrot potato cherry`, y la posición final de `cherry` es `0`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const cherry = productField.getPivotItems().get("cherry");
console.log(cherry.getPosition()); // This prints: 4
// Manual reordering by setting the positions
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
// Print the current item order and the original source order
console.log(productField.getItems().join(" ")); // This prints: cherry banana carrot potato apple
console.log(productField.getOriginalItems().join(" ")); // This prints: apple banana carrot potato cherry
console.log(cherry.getPosition()); // This prints: 0
// Save the workbook
workbook.save("outputManualSortByPosition.xlsx");
```

## **Intercambiar dos elementos**
`PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en una sola llamada. Es la única sobrecarga de `SwapItem`.
Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No se refieren a índices en los datos de origen originales. Un índice fuera de la colección genera una `java.lang.IndexOutOfBoundsException`. Proporcionar el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Crear el libro de trabajo, poblar los datos de ejemplo comunes y crear la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcular la tabla dinámica y obtener `productField.getPivotItems()` como un `PivotItemCollection`.
3. Intercambiar las posiciones `0` y `4`.
4. Intercambiar las posiciones `1` y `3`.
5. Llamar a `pivotTable.calculateData()` y leer las etiquetas de fila representadas.
6. Imprimir las etiquetas representadas.
7. Guardar el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const productField = pivotTable.getRowFields().get(0);
const items = productField.getPivotItems();
// Swap the first and the last item, then the second and the fourth one
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
// Read the rendered row labels from the pivot table range
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: cherry potato carrot banana apple
// Save the workbook
workbook.save("outputManualSortBySwap.xlsx");
```

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra encima de él. `PivotItem.move` y `PivotItem.getPosition` cuentan posiciones a través de todos los elementos del campo, independientemente del nodo padre. En consecuencia, un desplazamiento relativo de `1` puede saltarse elementos que pertenecen a otro nodo.
Utilice `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y es `AsposeCells.PivotFieldType.ROW` o `AsposeCells.PivotFieldType.COLUMN`.
- `nodes` es la ruta de los títulos de los elementos desde el elemento externo hasta el elemento que se mueve.
- Una ruta como `fruit`, `cherry` identifica `cherry` dentro del nodo `fruit`.
- Una ruta que contiene un solo título se refiere a un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor más allá del último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`pivotTable.moveItem` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Crear el libro de trabajo y poblar los datos de ejemplo comunes en `A1:C6`.
2. Crear la tabla dinámica con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Usar `addFieldToArea` para agregar `category` y luego `product` al área de filas, y agregar `amount` al área de datos.
4. Llamar a `pivotTable.calculateData()`.
5. Mover `cherry` a la primera posición dentro del nodo `fruit` con `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0)`.
6. Mover `potato` una posición arriba dentro del nodo `vegetable` con `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1)`.
7. Mover el nodo externo `vegetable` a la parte superior con `pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0)`.
8. Llamar a `pivotTable.calculateData()` y leer las etiquetas de fila representadas.
9. Imprimir las etiquetas representadas.
10. Guardar el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Recargar ese libro de trabajo con `new AsposeCells.Workbook("outputManualSortInNode.xlsx")`.
12. Obtener la tabla dinámica recargada, llamar a `calculateData()`, leer las etiquetas nuevamente y mostrarlas para demostrar que el orden manual sobrevive al guardar y recargar.
La secuencia de etiquetas representadas antes y después de recargar es `vegetable potato carrot fruit cherry apple banana`.

```javascript
const AsposeCells = require("aspose.cells");
// Create a new workbook and get the first worksheet
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
// Populate the data range
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
// Create a pivot table (source range = A1:C6, destination cell = E2)
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
// Configure the pivot fields - the product field is nested under the category field
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// Manual item moves within the row field hierarchy
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["fruit", "cherry"], true, 0);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable", "potato"], false, -1);
pivotTable.moveItem(AsposeCells.PivotFieldType.ROW, ["vegetable"], true, 0);
pivotTable.calculateData();
let labels = "";
const area = pivotTable.getTableRange1();
for (let row = area.StartRow + 1; row < area.EndRow; row++) {
    labels += worksheet.getCells().get(row, area.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
// Save the workbook
workbook.save("outputManualSortInNode.xlsx");
// Reload the workbook and verify that the ordering persisted
const reloadedWorkbook = new AsposeCells.Workbook("outputManualSortInNode.xlsx");
const reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
let reloadedLabels = "";
const reloadedArea = reloadedPivot.getTableRange1();
for (let row = reloadedArea.StartRow + 1; row < reloadedArea.EndRow; row++) {
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedArea.StartColumn).getStringValue() + " ";
}
console.log(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un orden manual se aplica mientras el campo no se ordena automáticamente. Llamar a `PivotField.sortBy(AsposeCells.SortOrder.ASCENDING)` o `PivotField.sortBy(AsposeCells.SortOrder.DESCENDING)` sobrescribe el orden manual. Llamar a `PivotField.sortBy(AsposeCells.SortOrder.NATURAL)` vuelve al orden manual.
Los campos de columna utilizan las mismas llamadas `pivotTable.moveItem` que los campos de fila. Por ejemplo, `pivotTable.moveItem(AsposeCells.PivotFieldType.COLUMN, ["Q2"], false, -1)` mueve `Q2` antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/nodejs-java/auto-sort-pivot-field/)
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/nodejs-java/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}