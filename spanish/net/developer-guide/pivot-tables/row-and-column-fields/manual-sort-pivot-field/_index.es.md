---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos del campo de una tabla dinámica en Aspose.Cells for .NET usando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, .NET, tabla dinámica, campo de tabla dinámica, orden manual, elementos de tabla dinámica, PivotItem.Move, PivotItem.Position, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /es/net/manual-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos de origen como del orden alfabético.
Aspose.Cells for .NET 26.11 ofrece varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.Move(int offset)` mueve un elemento hacia arriba o hacia abajo un número relativo de posiciones.
- `PivotItem.Position` obtiene o establece la posición basada en cero de un elemento dentro de su campo.
- `PivotItemCollection.SwapItem(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `PivotItems` del campo. Por ejemplo, `productField.PivotItems["cherry"]` devuelve el elemento `cherry` del campo `product`.
Un orden manual se respeta mientras el campo no se ordena automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas de la tabla dinámica representada muestran el nuevo orden después de llamar a `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.PositionInSameParentNode` está obsoleto. Use `PivotTable.MoveItem(PivotFieldType, string[], bool, int)` para mover un elemento dentro de su nodo padre.
- `PivotItem.Move(int offset, bool isSameParent)` está obsoleto. Use el método de un solo argumento `PivotItem.Move(int)` para los demás movimientos y `PivotTable.MoveItem(...)` para los movimientos dentro de un nodo padre.
- `PivotItem.Index` está obsoleto. Use `PivotItem.Position`.
- `PivotItemCollection.ChangeitemsOrder` está obsoleto. Use `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se lee mejor en un orden empresarial como **Alto, Medio, Bajo**, que no es ni alfabético ni el orden de los datos de origen.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden fiscal.
- Solo un elemento está fuera de lugar, como un nuevo elemento que debe ir al principio o al final, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas, y los elementos del campo interno necesitan un orden distinto dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.Move(int offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo lo mueve hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento intentara mover el elemento más allá de la primera o última posición, el elemento se detendrá en ese límite en lugar de lanzar una excepción.
Todos los ejemplos usan los siguientes datos de origen. Cada ejemplo es un programa completo independiente que usa los espacios de nombres `System`, `Aspose.Cells` y `Aspose.Cells.Pivot`, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
| Fila | Columna A | Columna B | Columna C |
| --- | --- | --- | --- |
| `1` | `category` | `product` | `amount` |
| `2` | `fruit` | `apple` | `50` |
| `3` | `fruit` | `banana` | `30` |
| `4` | `vegetable` | `carrot` | `20` |
| `5` | `vegetable` | `potato` | `40` |
| `6` | `fruit` | `cherry` | `25` |
Utilice los siguientes pasos para mover elementos por un desplazamiento relativo:
1. Cree un libro de trabajo y rellene las celdas `A1:C6` con los datos de muestra comunes.
2. Cree una tabla dinámica asignando el resultado de `worksheet.PivotTables.Add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Use `AddFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego llame a `PivotTable.CalculateData()`.
4. Obtenga el campo `product` mediante `pivotTable.RowFields[0]`.
5. Mueva `cherry` al principio con `productField.PivotItems["cherry"].Move(-4)`.
6. Mueva `banana` dos posiciones hacia abajo con `productField.PivotItems["banana"].Move(2)`.
7. Llame nuevamente a `PivotTable.CalculateData()` y lea las etiquetas de fila representadas desde el rango de la tabla dinámica.
8. Imprima las etiquetas representadas y `productField.PivotItems["banana"].Position`.
9. Guarde el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representado es `cherry apple carrot potato banana`. La posición basada en cero de `banana` es `4`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
// A negative offset moves the item up, and a positive offset moves it down.
productField.PivotItems["cherry"].Move(-4);
productField.PivotItems["banana"].Move(2);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry apple carrot potato banana
Console.WriteLine(productField.PivotItems["banana"].Position); // This prints: 4
workbook.Save("outputManualSortByMove.xlsx");
```

## **Establecer la posición absoluta de un elemento**
`PivotItem.Position` es una propiedad entera de tipo get/set basada en cero que representa la posición de un elemento entre todos los elementos de su campo. Asignar una posición mueve el elemento a esa posición, y los elementos entre su posición antigua y la nueva se desplazan una posición.
Un valor por debajo de `0` se interpreta como la primera posición. Un valor superior a la última posición válida se interpreta como la última posición.
`PivotField.Items` enumera los textos de los elementos en su orden actual. `PivotField.OriginalItems` conserva el orden de los datos de origen, lo que permite comparar las secuencias actual y original.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Cree el libro de trabajo, rellene los datos de muestra comunes y cree la tabla dinámica.
2. Use `AddFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego calcule la tabla dinámica.
3. Obtenga el campo `product` y su elemento `cherry`.
4. Lea e imprima la posición inicial de `cherry`, que es `4`.
5. Asigne `cherry.Position = 0`.
6. Asigne `productField.PivotItems["apple"].Position = 4`.
7. Llame a `PivotTable.CalculateData()`.
8. Imprima el orden actual de los elementos y el orden original de los datos de origen.
9. Imprima la posición final de `cherry`.
10. Guarde el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de los datos de origen permanece `apple banana carrot potato cherry`, y la posición final de `cherry` es `0`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItem cherry = productField.PivotItems["cherry"];
Console.WriteLine(cherry.Position); // This prints: 4
cherry.Position = 0;
productField.PivotItems["apple"].Position = 4;
pivotTable.CalculateData();
Console.WriteLine(string.Join(" ", productField.Items)); // This prints: cherry banana carrot potato apple
Console.WriteLine(string.Join(" ", productField.OriginalItems)); // This prints: apple banana carrot potato cherry
Console.WriteLine(cherry.Position); // This prints: 0
workbook.Save("outputManualSortByPosition.xlsx");
```

## **Intercambiar dos elementos**
`PivotItemCollection.SwapItem(int index1, int index2)` intercambia dos elementos en una única llamada. Es la única sobrecarga de `SwapItem`.
Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No se refieren a índices en los datos originales. Un índice fuera de la colección provoca una `ArgumentOutOfRangeException`. Proveer el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Cree el libro de trabajo, rellene los datos de muestra comunes y cree la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcule la tabla dinámica y obtenga `productField.PivotItems` como una `PivotItemCollection`.
3. Intercambie las posiciones `0` y `4`.
4. Intercambie las posiciones `1` y `3`.
5. Llame a `PivotTable.CalculateData()` y lea las etiquetas de fila representadas.
6. Imprima las etiquetas representadas.
7. Guarde el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField productField = pivotTable.RowFields[0];
PivotItemCollection items = productField.PivotItems;
// The arguments are positions in the current order of the field.
items.SwapItem(0, 4);
items.SwapItem(1, 3);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: cherry potato carrot banana apple
workbook.Save("outputManualSortBySwap.xlsx");
```

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra encima de él. `PivotItem.Move` y `PivotItem.Position` cuentan posiciones a través de todos los elementos del campo, sin importar el nodo padre. Por lo tanto, un desplazamiento relativo de `1` puede saltar elementos que pertenecen a otro nodo.
Use `PivotTable.MoveItem(PivotFieldType region, string[] nodes, bool absolute, int offset)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y puede ser `PivotFieldType.Row` o `PivotFieldType.Column`.
- `nodes` es la ruta de textos de los elementos desde el elemento externo hasta el elemento que se va a mover.
- Una ruta como `fruit`, `cherry` identifica `cherry` dentro del nodo `fruit`.
- Una ruta que contiene un solo texto de elemento dirige a un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor más allá del último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`PivotTable.MoveItem` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Cree el libro de trabajo y rellene los datos de muestra comunes en `A1:C6`.
2. Cree la tabla dinámica con `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Use `AddFieldToArea` para agregar `category` y luego `product` al área de filas, y agregue `amount` al área de datos.
4. Llame a `PivotTable.CalculateData()`.
5. Mueva `cherry` a la primera posición dentro del nodo `fruit` con `PivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0)`.
6. Mueva `potato` una posición arriba dentro del nodo `vegetable` con `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1)`.
7. Mueva el nodo externo `vegetable` al principio con `PivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0)`.
8. Llame a `PivotTable.CalculateData()` y lea las etiquetas de fila representadas.
9. Imprima las etiquetas representadas.
10. Guarde el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Recargue ese libro de trabajo con `new Workbook("outputManualSortInNode.xlsx")`.
12. Obtenga la tabla dinámica recargada, llame a `CalculateData()`, lea nuevamente las etiquetas e imprímalas para demostrar que el orden manual sobrevive al guardado y recarga.
La secuencia de etiquetas representada antes y después de la recarga es `vegetable potato carrot fruit cherry apple banana`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("category");
worksheet.Cells["B1"].PutValue("product");
worksheet.Cells["C1"].PutValue("amount");
worksheet.Cells["A2"].PutValue("fruit");
worksheet.Cells["B2"].PutValue("apple");
worksheet.Cells["C2"].PutValue(50);
worksheet.Cells["A3"].PutValue("fruit");
worksheet.Cells["B3"].PutValue("banana");
worksheet.Cells["C3"].PutValue(30);
worksheet.Cells["A4"].PutValue("vegetable");
worksheet.Cells["B4"].PutValue("carrot");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("vegetable");
worksheet.Cells["B5"].PutValue("potato");
worksheet.Cells["C5"].PutValue(40);
worksheet.Cells["A6"].PutValue("fruit");
worksheet.Cells["B6"].PutValue("cherry");
worksheet.Cells["C6"].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
// cherry moves to the first position of the fruit node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "fruit", "cherry" }, true, 0);
// potato moves one position up inside the vegetable node.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable", "potato" }, false, -1);
// the vegetable node itself moves to the top.
pivotTable.MoveItem(PivotFieldType.Row, new[] { "vegetable" }, true, 0);
pivotTable.CalculateData();
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
workbook.Save("outputManualSortInNode.xlsx");
Workbook reloadedWorkbook = new Workbook("outputManualSortInNode.xlsx");
PivotTable reloadedPivot = reloadedWorkbook.Worksheets[0].PivotTables[0];
reloadedPivot.CalculateData();
string reloadedLabels = string.Empty;
for (int row = reloadedPivot.TableRange1.StartRow + 1;
     row < reloadedPivot.TableRange1.EndRow; row++)
{
    reloadedLabels += reloadedWorkbook.Worksheets[0].Cells[row, reloadedPivot.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(reloadedLabels.Trim()); // This prints: vegetable potato carrot fruit cherry apple banana
```

{{% alert color="primary" %}}
Un orden manual se aplica mientras el campo no se ordena automáticamente. Llamar a `PivotField.SortBy(SortOrder.Ascending)` o `PivotField.SortBy(SortOrder.Descending)` sobrescribe el orden manual. Llamar a `PivotField.SortBy(SortOrder.Natural)` vuelve al orden manual.
Los campos de columna usan las mismas llamadas `PivotTable.MoveItem` que los campos de fila. Por ejemplo, `pivotTable.MoveItem(PivotFieldType.Column, new[] { "Q2" }, false, -1)` mueve `Q2` antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/net/auto-sort-pivot-field/)
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/net/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}