---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos del campo de una tabla dinámica en Aspose.Cells for Java utilizando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, Java, tabla dinámica, campo de tabla dinámica, orden manual, elementos de tabla dinámica, PivotItem.move, PivotItem.getPosition, PivotItemCollection.swapItem, PivotTable.moveItem
type: docs
weight: 120
url: /es/java/manual-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos de origen como de un orden alfabético.
Aspose.Cells for Java 26.11 proporciona varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.move(int offset)` mueve un elemento hacia arriba o hacia abajo un número relativo de posiciones.
- `PivotItem.getPosition()` obtiene o `PivotItem.setPosition(int)` establece la posición basada en cero de un elemento dentro de su campo.
- `PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `PivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `PivotItems` del campo. Por ejemplo, `productField.getPivotItems().get("cherry")` devuelve el elemento `cherry` del campo `product`.
Un orden manual se mantiene mientras el campo no está ordenado automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas representadas de la tabla dinámica muestran el nuevo orden después de llamar a `pivotTable.calculateData()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.getPositionInSameParentNode()` está obsoleto. Use `PivotTable.moveItem(PivotFieldType, String[], boolean, int)` para mover un elemento dentro de su nodo padre.
- `PivotItem.move(int offset, boolean isSameParent)` está obsoleto. Use el método actual de un argumento `PivotItem.move(int)` para todos los demás movimientos y `PivotTable.moveItem(...)` para movimientos dentro de un nodo padre.
- `PivotItem.getIndex()` está obsoleto. Use `PivotItem.getPosition()`.
- `PivotItemCollection.changeitemsOrder(int, int)` está obsoleto. Use `PivotItemCollection.swapItem`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se lee mejor en un orden empresarial como **Alto, Medio, Bajo**, que no es ni alfabético ni el de los datos de origen.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden fiscal.
- Solo un elemento está fuera de lugar, por ejemplo un nuevo elemento que debe estar al principio o al final, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas y los elementos del campo interno necesitan un orden diferente dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.move(int offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo lo mueve hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento intentara mover el elemento más allá de la primera o última posición, el elemento se detendrá en ese límite en lugar de lanzar una excepción.
Todos los ejemplos usan los siguientes datos de origen. Cada ejemplo es un programa completo independiente que importa `com.aspose.cells.*`, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
| Row | Column A | Column B | Column C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilice los siguientes pasos para mover elementos por un desplazamiento relativo:
1. Cree un libro de trabajo y rellene las celdas `A1:C6` con los datos de muestra comunes.
2. Cree una tabla dinámica directamente asignando el resultado de `worksheet.getPivotTables().add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Use `addFieldToArea` para añadir `product` al área de filas y `amount` al área de datos, y luego llame a `pivotTable.calculateData()`.
4. Obtenga el campo `product` mediante `pivotTable.getRowFields().get(0)`.
5. Mueva `cherry` al principio con `productField.getPivotItems().get("cherry").move(-4)`.
6. Mueva `banana` hacia abajo dos posiciones con `productField.getPivotItems().get("banana").move(2)`.
7. Llame a `pivotTable.calculateData()` nuevamente y lea las etiquetas de fila representadas desde el rango de la tabla dinámica.
8. Imprima las etiquetas representadas y `productField.getPivotItems().get("banana").getPosition()`.
9. Guarde el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representado es `cherry apple carrot potato banana`. La posición basada en cero de `banana` es `4`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
// A negative offset moves the item up, and a positive offset moves it down.
productField.getPivotItems().get("cherry").move(-4);
productField.getPivotItems().get("banana").move(2);
pivotTable.calculateData();
String labels = "";
CellArea ca = pivotTable.getTableRange1();
for (int row = ca.StartRow + 1; row < ca.EndRow; row++) {
    labels += worksheet.getCells().get(row, ca.StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: cherry apple carrot potato banana
System.out.println(productField.getPivotItems().get("banana").getPosition()); // This prints: 4
workbook.save("outputManualSortByMove.xlsx");
```

## **Establecer la posición absoluta de un elemento**
`PivotItem.getPosition()` y `PivotItem.setPosition(int)` leen y escriben la posición basada en cero de un elemento entre todos los elementos de su campo. Establecer una posición mueve el elemento a esa posición, y los elementos entre su posición anterior y la nueva se desplazan una posición.
Un valor inferior a `0` se trata como la primera posición. Un valor superior a la última posición válida se trata como la última posición.
`PivotField.getItems()` enumera los encabezados de los elementos en su orden actual. `PivotField.getOriginalItems()` conserva el orden de los datos de origen, lo que permite comparar las secuencias actual y original.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Cree el libro de trabajo, rellene los datos de muestra comunes y cree la tabla dinámica.
2. Use `addFieldToArea` para añadir `product` al área de filas y `amount` al área de datos, y luego calcule la tabla dinámica.
3. Obtenga el campo `product` y su elemento `cherry`.
4. Lea e imprima la posición inicial de `cherry`, que es `4`.
5. Mueva `cherry` a la primera posición con `cherry.setPosition(0)`.
6. Mueva `apple` a la última posición con `productField.getPivotItems().get("apple").setPosition(4)`.
7. Llame a `pivotTable.calculateData()`.
8. Imprima el orden actual de los elementos y el orden original de los datos.
9. Imprima la posición final de `cherry`.
10. Guarde el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de los datos permanece `apple banana carrot potato cherry`, y la posición final de `cherry` es `0`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItem cherry = productField.getPivotItems().get("cherry");
System.out.println(cherry.getPosition()); // This prints: 4
cherry.setPosition(0);
productField.getPivotItems().get("apple").setPosition(4);
pivotTable.calculateData();
System.out.println(String.join(" ", productField.getItems())); // This prints: cherry banana carrot potato apple
System.out.println(String.join(" ", productField.getOriginalItems())); // This prints: apple banana carrot potato cherry
System.out.println(cherry.getPosition()); // This prints: 0
workbook.save("outputManualSortByPosition.xlsx");
```

## **Intercambiar dos elementos**
`PivotItemCollection.swapItem(int index1, int index2)` intercambia dos elementos en una sola llamada. Es la única sobrecarga de `swapItem`. Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No hacen referencia a índices en los datos de origen. Un índice fuera de la colección provoca una `java.lang.IndexOutOfBoundsException`. Proporcionar el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Cree el libro de trabajo, rellene los datos de muestra comunes y cree la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcule la tabla dinámica y obtenga `productField.getPivotItems()` como un `PivotItemCollection`.
3. Intercambie las posiciones `0` y `4`.
4. Intercambie las posiciones `1` y `3`.
5. Llame a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
6. Imprima las etiquetas representadas.
7. Guarde el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField productField = pivotTable.getRowFields().get(0);
PivotItemCollection items = productField.getPivotItems();
items.swapItem(0, 4);
items.swapItem(1, 3);
pivotTable.calculateData();
StringBuilder labels = new StringBuilder();
for (int row = pivotTable.getTableRange1().StartRow + 1; row < pivotTable.getTableRange1().EndRow; row++) {
    labels.append(worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue()).append(" ");
}
System.out.println(labels.toString().trim()); // This prints: cherry potato carrot banana apple
workbook.save("outputManualSortBySwap.xlsx");
```

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra arriba. `PivotItem.move` y `PivotItem.getPosition()` cuentan las posiciones a través de todos los elementos del campo, sin importar el nodo padre. En consecuencia, un desplazamiento relativo de `1` puede saltar elementos que pertenecen a otro nodo.
Utilice `pivotTable.moveItem(PivotFieldType region, String[] nodes, boolean absolute, int offset)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y es `PivotFieldType.ROW` o `PivotFieldType.COLUMN`.
- `nodes` es la ruta de encabezados de los elementos desde el elemento externo hasta el elemento que se moverá.
- Una ruta como `fruit`, `cherry` identifica `cherry` dentro del nodo `fruit`.
- Una ruta que contiene un solo encabezado señala un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor superior al último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`pivotTable.moveItem` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Cree el libro de trabajo y rellene los datos de muestra comunes en `A1:C6`.
2. Cree la tabla dinámica con `worksheet.getPivotTables().add("=A1:C6", 1, 4)`.
3. Use `addFieldToArea` para añadir `category` y luego `product` al área de filas, y añada `amount` al área de datos.
4. Llame a `pivotTable.calculateData()`.
5. Mueva `cherry` a la primera posición dentro del nodo `fruit` con `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0)`.
6. Mueva `potato` una posición arriba dentro del nodo `vegetable` con `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1)`.
7. Mueva el nodo externo `vegetable` al principio con `pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0)`.
8. Llame a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
9. Imprima las etiquetas representadas.
10. Guarde el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Recargue ese libro de trabajo con `new Workbook("outputManualSortInNode.xlsx")`.
12. Obtenga la tabla dinámica recargada, llame a `calculateData()`, lea nuevamente las etiquetas y imprímalas para demostrar que el orden manual sobrevive al guardado y recarga.
La secuencia de etiquetas representadas antes y después de la recarga es `vegetable potato carrot fruit cherry apple banana`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
// cherry moves to the first position of the fruit node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.moveItem(PivotFieldType.ROW, new String[] { "vegetable" }, true, 0);
pivotTable.calculateData();
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0);
reloadedPivot.calculateData();
String reloadedLabels = "";
for (int row = reloadedPivot.getTableRange1().StartRow + 1;
     row < reloadedPivot.getTableRange1().EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.getWorksheets().get(0).getCells().get(row, reloadedPivot.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(reloadedLabels.trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un orden manual se aplica mientras el campo no está ordenado automáticamente. Llamar a `PivotField.sortBy(SortOrder.ASCENDING)` o `PivotField.sortBy(SortOrder.DESCENDING)` sobrescribe el orden manual. Llamar a `PivotField.sortBy(SortOrder.NATURAL)` vuelve al orden manual. Los campos de columna usan las mismas llamadas `pivotTable.moveItem` que los campos de fila. Por ejemplo, `pivotTable.moveItem(PivotFieldType.COLUMN, new String[] { "Q2" }, false, -1)` mueve `Q2` antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/java/auto-sort-pivot-field/)
- [Agrupar Campos de tabla dinámica en la tabla dinámica](/cells/es/java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/java/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}