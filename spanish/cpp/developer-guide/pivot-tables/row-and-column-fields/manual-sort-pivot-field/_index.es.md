---
title: Orden manual de campo de tabla dinámica
linktitle: Orden manual de campo de tabla dinámica
description: Ordenar manualmente los elementos de campo de una tabla dinámica en Aspose.Cells for C++ usando movimientos relativos, posiciones absolutas, intercambios de elementos y movimientos dentro del nodo padre.
keywords: Aspose.Cells, C++, tabla dinámica, campo de tabla dinámica, ordenamiento manual, elementos de tabla dinámica, PivotItem.Move, PivotItem.GetPosition, PivotItemCollection.SwapItem, PivotTable.MoveItem
type: docs
weight: 120
url: /es/cpp/manual-sort-pivot-field/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Microsoft Excel permite a los usuarios arrastrar los elementos de un campo de tabla dinámica a cualquier posición. El orden personalizado resultante puede diferir tanto del orden de los datos originales como de un orden alfabético.
Aspose.Cells for C++ 26.11 proporciona varias API actuales para establecer un orden manual de los elementos:
- `PivotItem.Move(int32_t offset)` mueve un elemento hacia arriba o hacia abajo mediante un número relativo de posiciones.
- `PivotItem.GetPosition()` y `PivotItem.SetPosition(int32_t)` leen y escriben la posición basada en cero de un elemento dentro de su campo.
- `PivotItemCollection.SwapItem(int index1, int index2)` intercambia dos elementos en sus posiciones actuales.
- `PivotTable.MoveItem(PivotFieldType region, Vector<U16String> nodes, bool absolute, int32_t offset)` mueve un elemento dentro de su nodo padre cuando varios campos están anidados en el área de filas o columnas.
Los elementos del campo se acceden a través de la colección `PivotItems` del campo. Por ejemplo, `productField.GetPivotItems().Get(u"cherry")` devuelve el elemento `cherry` del campo `product`.
Un orden manual se respeta mientras el campo no se ordena automáticamente. Cambiar el orden de los elementos actualiza la colección de elementos de la tabla dinámica. Las filas representadas de la tabla dinámica muestran el nuevo orden después de llamar a `PivotTable.CalculateData()`.

{{% alert color="primary" %}}
Los siguientes miembros están obsoletos y no deben usarse en código nuevo:
- `PivotItem.GetPositionInSameParentNode()` está obsoleto. Use `PivotTable.MoveItem(PivotFieldType, Vector<U16String>, bool, int32_t)` para mover un elemento dentro de su nodo padre.
- `PivotItem.Move(int32_t offset, bool isSameParent)` está obsoleto. Use la versión de un solo argumento `PivotItem.Move(int32_t)` para todos los demás movimientos y `PivotTable.MoveItem(...)` para movimientos dentro de un nodo padre.
- `PivotItem.GetIndex()` está obsoleto. Use `PivotItem.GetPosition()`.
- `PivotItemCollection.ChangeitemsOrder(int32_t, int32_t)` está obsoleto. Use `PivotItemCollection.SwapItem`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un campo de estado o prioridad se lee mejor en un orden empresarial como **Alto, Medio, Bajo**, que no es ni alfabético ni el orden de los datos originales.
- Un informe debe seguir una secuencia fija de la empresa, como territorios de ventas o meses en orden fiscal.
- Solo un elemento está fuera de lugar, como un nuevo elemento que pertenece al principio o al final, y mover ese elemento es más eficiente que ordenar todo el campo.
- Dos campos están anidados en el área de filas, y los elementos del campo interno necesitan un orden diferente dentro de uno de los grupos externos.

## **Mover un elemento mediante un desplazamiento relativo**
`PivotItem.Move(int32_t offset)` cambia la posición de un elemento de forma relativa a su posición actual:
- Un desplazamiento negativo mueve el elemento hacia arriba.
- Un desplazamiento positivo lo mueve hacia abajo.
- Un desplazamiento de `0` deja el elemento en su posición actual.
- Si un desplazamiento intentara mover el elemento más allá de la primera o última posición, el elemento se detiene en ese límite en lugar de lanzar una excepción.
Todos los ejemplos utilizan los siguientes datos de origen. Cada ejemplo es un programa completo e independiente que incluye `Aspose.Cells.h`, usa el único espacio de nombres `Aspose::Cells`, recrea los datos de origen, crea su propio libro de trabajo y tabla dinámica, y no depende de otro ejemplo.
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
2. Crear una tabla dinámica asignando directamente el resultado de `worksheet.PivotTables.Add("=A1:C6", 1, 4)` a una variable `PivotTable`.
3. Usar `AddFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego llamar a `PivotTable.CalculateData()`.
4. Obtener el campo `product` mediante `pivotTable.GetRowFields().Get(0)`.
5. Mover `cherry` a la parte superior con `productField.GetPivotItems().Get(u"cherry").Move(-4)`.
6. Mover `banana` hacia abajo dos posiciones con `productField.GetPivotItems().Get(u"banana").Move(2)`.
7. Llamar nuevamente a `PivotTable.CalculateData()` y leer las etiquetas de fila representadas desde el rango de la tabla dinámica.
8. Imprimir las etiquetas representadas y `productField.GetPivotItems().Get(u"banana").GetPosition()`.
9. Guardar el libro de trabajo como `outputManualSortByMove.xlsx`.
El orden de los elementos representado es `cherry apple carrot potato banana`. La posición basada en cero de `banana` es `4`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField productField = pivotTable.GetRowFields().Get(0);
    productField.GetPivotItems().Get(u"cherry").Move(-4);
    productField.GetPivotItems().Get(u"banana").Move(2);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << std::endl; // This prints: cherry apple carrot potato banana
    int bananaPos = productField.GetPivotItems().Get(u"banana").GetPosition();
    std::cout << bananaPos << std::endl; // This prints: 4
    workbook.Save(u"outputManualSortByMove.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Establecer la posición absoluta de un elemento**
`PivotItem.GetPosition()` y `PivotItem.SetPosition(int32_t)` leen y escriben la posición basada en cero de un elemento entre todos los elementos de su campo. Establecer una posición mueve el elemento a esa posición, y los elementos entre su posición antigua y la nueva se desplazan una posición.
Un valor inferior a `0` se trata como la primera posición. Un valor superior a la última posición válida se trata como la última posición.
`PivotField.Items` lista los encabezados de los elementos en su orden actual. `PivotField.OriginalItems` conserva el orden de los datos de origen, lo que permite comparar las secuencias actuales y originales.
Utilice los siguientes pasos para establecer posiciones absolutas de los elementos:
1. Crear el libro de trabajo, poblar los datos de ejemplo comunes y crear la tabla dinámica.
2. Usar `AddFieldToArea` para agregar `product` al área de filas y `amount` al área de datos, y luego calcular la tabla dinámica.
3. Obtener el campo `product` y su elemento `cherry`.
4. Leer e imprimir la posición inicial de `cherry`, que es `4`.
5. Mover `cherry` a la primera posición con `cherry.SetPosition(0)`.
6. Mover `apple` a la última posición con `productField.GetPivotItems().Get(u"apple").SetPosition(4)`.
7. Llamar a `PivotTable.CalculateData()`.
8. Imprimir el orden actual de los elementos y el orden original de los datos.
9. Imprimir la posición final de `cherry`.
10. Guardar el libro de trabajo como `outputManualSortByPosition.xlsx`.
El orden actual de los elementos es `cherry banana carrot potato apple`. El orden original de los datos permanece `apple banana carrot potato cherry`, y la posición final de `cherry` es `0`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main()
{
    Aspose::Cells::Startup();
    // Create workbook and worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Populate data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Create pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Access product field and cherry item
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItem cherry = productField.GetPivotItems().Get(u"cherry");
    // Print initial position
    std::cout << cherry.GetPosition() << '\n'; // This prints: 4
    // Manual sort by position
    cherry.SetPosition(0);
    productField.GetPivotItems().Get(u"apple").SetPosition(4);
    pivotTable.CalculateData();
    // Print items after manual sort
    {
        Vector<U16String> items = productField.GetItems();
        std::string out;
        for (int i = 0; i < items.GetLength(); ++i)
        {
            if (i) out += " ";
            out += items[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: cherry banana carrot potato apple
    }
    {
        Vector<U16String> originalItems = productField.GetOriginalItems();
        std::string out;
        for (int i = 0; i < originalItems.GetLength(); ++i)
        {
            if (i) out += " ";
            out += originalItems[i].ToUtf8();
        }
        std::cout << out << '\n'; // This prints: apple banana carrot potato cherry
    }
    // Print final position of cherry
    std::cout << cherry.GetPosition() << '\n'; // This prints: 0
    // Save workbook
    workbook.Save(u"outputManualSortByPosition.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Intercambiar dos elementos**
`PivotItemCollection.SwapItem(int index1, int index2)` intercambia dos elementos en una sola llamada. Es la única sobrecarga de `SwapItem`.
Ambos argumentos son posiciones basadas en cero en el orden actual del campo. No se refieren a índices en los datos de origen originales. Un índice fuera de la colección provoca una excepción Aspose que no deriva de `std::exception`. Proporcionar el mismo índice dos veces deja el orden sin cambios.
Utilice los siguientes pasos para intercambiar elementos de la tabla dinámica:
1. Crear el libro de trabajo, poblar los datos de ejemplo comunes y crear la tabla dinámica con `product` en el área de filas y `amount` en el área de datos.
2. Calcular la tabla dinámica y obtener `productField.GetPivotItems()` como un `PivotItemCollection`.
3. Intercambiar las posiciones `0` y `4`.
4. Intercambiar las posiciones `1` y `3`.
5. Llamar a `PivotTable.CalculateData()` y leer las etiquetas de fila representadas.
6. Imprimir las etiquetas representadas.
7. Guardar el libro de trabajo como `outputManualSortBySwap.xlsx`.
El orden final representado es `cherry potato carrot banana apple`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    // Create a new workbook and get the first worksheet
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    // Fill data
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    // Add a pivot table
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // Manual sort by swapping items
    PivotField productField = pivotTable.GetRowFields().Get(0);
    PivotItemCollection items = productField.GetPivotItems();
    items.SwapItem(0, 4);
    items.SwapItem(1, 3);
    pivotTable.CalculateData();
    // Collect labels from the rendered pivot table
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        Cell cell = worksheet.GetCells().Get(row, tableArea.StartColumn);
        labels += cell.GetStringValue().ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back(); // trim trailing space
    }
    std::cout << labels << '\n'; // This prints: cherry potato carrot banana apple
    // Save workbook
    workbook.Save(u"outputManualSortBySwap.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Mover un elemento dentro de su nodo padre**
Cuando varios campos están anidados en el área de filas o columnas, cada elemento de un campo interno pertenece al elemento padre que se muestra encima de él. `PivotItem.Move(int32_t)` y `PivotItem.GetPosition()` cuentan posiciones a través de todos los elementos del campo, sin importar el nodo padre. En consecuencia, un desplazamiento relativo de `1` puede saltarse elementos que pertenecen a otro nodo.
Utilice `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)` para ordenar elementos dentro de un nodo padre:
- `region` identifica el área del campo y es `PivotFieldType::Row` o `PivotFieldType::Column`.
- `nodes` es la ruta de los encabezados de los elementos desde el elemento externo hasta el elemento que se va a mover.
- Una ruta como `fruit`, `cherry` identifica `cherry` dentro del nodo `fruit`.
- Una ruta que contiene un solo encabezado dirige a un elemento del campo externo.
- Cuando `absolute` es `true`, `offset` es la posición objetivo dentro del nodo: `0` es la primera posición, un valor negativo es la última posición, y un valor mayor que el último hermano se detiene en la última posición.
- Cuando `absolute` es `false`, `offset` es un número relativo de posiciones. Un valor negativo mueve el elemento hacia arriba.
- El elemento nunca abandona su nodo padre.
- Un desplazamiento o posición objetivo más allá del primer o último hermano se detiene en ese límite.
- Si la ruta no identifica un elemento del campo especificado, el orden permanece sin cambios.
`PivotTable.MoveItem` es la única sobrecarga de este método.
Utilice los siguientes pasos para reordenar elementos dentro de nodos de campo de fila anidados:
1. Crear el libro de trabajo y poblar los datos de ejemplo comunes en `A1:C6`.
2. Crear la tabla dinámica con `worksheet.PivotTables.Add("=A1:C6", 1, 4)`.
3. Usar `AddFieldToArea` para agregar `category` y luego `product` al área de filas, y agregar `amount` al área de datos.
4. Llamar a `PivotTable.CalculateData()`.
5. Mover `cherry` a la primera posición dentro del nodo `fruit` con `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0)`.
6. Mover `potato` una posición arriba dentro del nodo `vegetable` con `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1)`.
7. Mover el propio nodo externo `vegetable` a la parte superior con `PivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0)`.
8. Llamar a `PivotTable.CalculateData()` y leer las etiquetas de fila representadas.
9. Imprimir las etiquetas representadas.
10. Guardar el libro de trabajo como `outputManualSortInNode.xlsx`.
11. Recargar ese libro de trabajo con `Workbook workbook("outputManualSortInNode.xlsx")`.
12. Obtener la tabla dinámica recargada, llamar a `CalculateData()`, leer las etiquetas nuevamente y mostrarlas para demostrar que el orden manual sobrevive al guardado y recarga.
La secuencia de etiquetas representada antes y después de recargar es `vegetable potato carrot fruit cherry apple banana`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"category");
    cells.Get(u"B1").PutValue(u"product");
    cells.Get(u"C1").PutValue(u"amount");
    cells.Get(u"A2").PutValue(u"fruit");
    cells.Get(u"B2").PutValue(u"apple");
    cells.Get(u"C2").PutValue(50);
    cells.Get(u"A3").PutValue(u"fruit");
    cells.Get(u"B3").PutValue(u"banana");
    cells.Get(u"C3").PutValue(30);
    cells.Get(u"A4").PutValue(u"vegetable");
    cells.Get(u"B4").PutValue(u"carrot");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"vegetable");
    cells.Get(u"B5").PutValue(u"potato");
    cells.Get(u"C5").PutValue(40);
    cells.Get(u"A6").PutValue(u"fruit");
    cells.Get(u"B6").PutValue(u"cherry");
    cells.Get(u"C6").PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    // cherry moves to the first position of the fruit node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"fruit", u"cherry" }, true, 0);
    // potato moves one position up inside the vegetable node.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable", u"potato" }, false, -1);
    // the vegetable node itself moves to the top.
    pivotTable.MoveItem(PivotFieldType::Row, Vector<U16String>{ u"vegetable" }, true, 0);
    pivotTable.CalculateData();
    CellArea tableArea = pivotTable.GetTableRange1();
    std::string labels;
    for (int row = tableArea.StartRow + 1; row < tableArea.EndRow; ++row) {
        U16String cellStr = worksheet.GetCells().Get(row, tableArea.StartColumn).GetStringValue();
        labels += cellStr.ToUtf8() + " ";
    }
    if (!labels.empty() && labels.back() == ' ') {
        labels.pop_back();
    }
    std::cout << labels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    workbook.Save(u"outputManualSortInNode.xlsx");
    Workbook reloadedWorkbook(u"outputManualSortInNode.xlsx");
    PivotTable reloadedPivot = reloadedWorkbook.GetWorksheets().Get(0).GetPivotTables().Get(0);
    reloadedPivot.CalculateData();
    CellArea reloadArea = reloadedPivot.GetTableRange1();
    std::string reloadedLabels;
    for (int row = reloadArea.StartRow + 1; row < reloadArea.EndRow; ++row) {
        U16String cellStr = reloadedWorkbook.GetWorksheets().Get(0).GetCells().Get(row, reloadArea.StartColumn).GetStringValue();
        reloadedLabels += cellStr.ToUtf8() + " ";
    }
    if (!reloadedLabels.empty() && reloadedLabels.back() == ' ') {
        reloadedLabels.pop_back();
    }
    std::cout << reloadedLabels << std::endl; // This prints: vegetable potato carrot fruit cherry apple banana
    Aspose::Cells::Cleanup();
    return 0;
}
```

{{% alert color="primary" %}}
Un orden manual se aplica mientras el campo no se ordena automáticamente. Llamar a `PivotField.SortBy(SortOrder::Ascending)` o `PivotField.SortBy(SortOrder::Descending)` sobrescribe el orden manual. Llamar a `PivotField.SortBy(SortOrder::Natural)` vuelve al orden manual.
Los campos de columna utilizan las mismas llamadas `PivotTable.MoveItem` que los campos de fila. Por ejemplo, `PivotTable.MoveItem(PivotFieldType::Column, Vector<U16String>{ u"Q2" }, false, -1)` mueve `Q2` antes del elemento que lo precede.
{{% /alert %}}

## **Artículos relacionados**
- [Ordenación automática de campos de tabla dinámica](/cells/es/cpp/auto-sort-pivot-field/)
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/cpp/discrete-group-pivot-fields/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="cpp" >}}