---
title: Cambiar el diseño de los campos de tabla dinámica
linktitle: Cambiar el diseño
description: Aprenda a cambiar el diseño de los campos de fila anidados de una tabla dinámica en Aspose.Cells for C++ utilizando las formas de esquema, compacta y tabular, y a configurar los subtotales de la tabla dinámica.
keywords: Aspose.Cells, C++, tabla dinámica, campo de tabla dinámica, ShowInOutlineForm, ShowInCompactForm, ShowSubtotalAtTop, forma de esquema, forma compacta, forma tabular, subtotales
type: docs
weight: 130
url: /es/cpp/change-pivot-field-layout/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Cuando dos o más campos se colocan en el área de filas de una `PivotTable`, como `region` sobre `quarter`, los elementos del campo interno se anidan bajo los elementos del campo externo. Los valores predeterminados y los resultados representados que se muestran en esta página se verificaron con Aspose.Cells for C++ 26.11.
Aspose.Cells controla este anidamiento mediante tres ajustes `bool` de lectura y escritura del `PivotField` externo. Estos ajustes corresponden a las siguientes opciones de la pestaña **Diseño e impresión** del cuadro de diálogo Configuración de campos de Excel:
- `GetShowInOutlineForm()` / `SetShowInOutlineForm(bool)`: **Mostrar las etiquetas de elementos en forma de esquema**
- `GetShowInCompactForm()` / `SetShowInCompactForm(bool)`: **Mostrar las etiquetas del campo siguiente en la misma columna (forma compacta)**
- `GetShowSubtotalAtTop()` / `SetShowSubtotalAtTop(bool)`: **Mostrar los subtotales en la parte superior del grupo**
- **`PivotField.GetShowInOutlineForm()` / `PivotField.SetShowInOutlineForm(bool)`**
  - El método de lectura devuelve el valor `bool` actual.
  - Su valor predeterminado es `true` en un `PivotTable` recién creado.
  - Al llamar a `SetShowInOutlineForm(false)`, se desactiva la forma de esquema y se produce la forma tabular.
  - En la forma tabular, el primer elemento anidado comparte su fila con la etiqueta externa, la etiqueta externa no se repite en las filas de detalle posteriores y cada grupo termina con una fila de subtotal separada, como `West Total`.
- **`PivotField.GetShowInCompactForm()` / `PivotField.SetShowInCompactForm(bool)`**
  - El método de lectura devuelve el valor `bool` actual.
  - Su valor predeterminado es `true` en un `PivotTable` recién creado.
  - Mientras `GetShowInCompactForm()` devuelve `true`, las etiquetas del campo anidado aparecen en la misma columna que las etiquetas del campo externo.
  - Al llamar a `SetShowInCompactForm(false)`, se asigna una columna propia al campo anidado, lo que produce la forma de esquema no compacta.
  - La forma compacta es un submodo de la forma de esquema. Por lo tanto, `GetShowInCompactForm()` afecta únicamente al renderizado mientras `GetShowInOutlineForm()` devuelva `true`.
- **`PivotField.GetShowSubtotalAtTop()` / `PivotField.SetShowSubtotalAtTop(bool)`**
  - El método de lectura devuelve el valor `bool` actual.
  - Su valor predeterminado es `true` en un `PivotTable` recién creado.
  - Cuando `GetShowSubtotalAtTop()` devuelve `true`, el subtotal de un elemento externo aparece en la fila propia de ese elemento, en la parte superior de su grupo.
  - Al llamar a `SetShowSubtotalAtTop(false)`, el subtotal se coloca después de las filas de detalle del grupo, en una fila separada etiquetada con el nombre del elemento seguido de la palabra `Total`, como `West Total`.

{{% alert color="primary" %}}
Los tres ajustes interactúan entre sí. `GetShowInCompactForm()` afecta al renderizado solo mientras `GetShowInOutlineForm()` devuelve `true`, y la forma tabular generada por `SetShowInOutlineForm(false)` muestra las filas de subtotal debajo de sus grupos, independientemente del valor devuelto por `GetShowSubtotalAtTop()`.
{{% /alert %}}

Aplique estos ajustes al campo de fila externo, que es el campo cuyos elementos contienen el campo anidado. Después de cambiar un ajuste, llame a `PivotTable.CalculateData()` para que el rango representado de `PivotTable` refleje el nuevo diseño. Los valores de los ajustes se almacenan en la definición de `PivotTable` y se conservan al guardar y volver a cargar el libro de trabajo.
Aspose.Cells también ofrece los siguientes accesos directos sin parámetros para toda la tabla:
- `PivotTable.ShowInCompactForm()` llama a `SetShowInOutlineForm(true)` y `SetShowInCompactForm(true)` en todos los campos de fila.
- `PivotTable.ShowInOutlineForm()` llama a `SetShowInOutlineForm(true)` y `SetShowInCompactForm(false)` en todos los campos de fila.
- `PivotTable.ShowInTabularForm()` llama a ambos métodos de configuración con el valor `false` en todos los campos de fila.
`ShowInTabularForm()` es un método de `PivotTable`. Para un solo campo, llame a `SetShowInOutlineForm(false)` en ese campo para usar la forma tabular.

## **Posibles escenarios de uso**
- **Reducir el ancho horizontal:** Un informe con varios campos de fila anidados se vuelve más ancho en la forma de esquema porque cada campo ocupa una columna. La forma compacta mantiene las etiquetas de fila en una sola columna y ahorra espacio horizontal.
- **Generar un listado tabular:** Algunos lectores prefieren un listado en el que cada grupo comienza con la etiqueta externa y el primer elemento interno uno al lado del otro, continúa con las filas de detalle restantes y termina con una fila de subtotal separada. Al desactivar la forma de esquema, se obtiene este resultado.
- **Crear informes de estilo contable:** Un informe contable puede necesitar que cada subtotal aparezca después de las filas de detalle de su grupo. Al llamar a `SetShowSubtotalAtTop(false)`, cada subtotal se mueve al final del grupo.

## **Mostrar las etiquetas anidadas en una columna separada**
`PivotField.GetShowInCompactForm()` controla si las etiquetas del campo anidado comparten la columna del campo externo. Una `PivotTable` creada con Aspose.Cells comienza en forma compacta.
1. Cree el libro de trabajo de ejemplo y la `PivotTable`.
2. Agregue `region` y después `quarter` al área de filas, agregue `sales` al área de datos y llame a `CalculateData()`.
3. Lea el diseño compacto predeterminado en las celdas representadas.
4. Llame a `SetShowInCompactForm(false)` en `pivotTable.GetRowFields().Get(0)` y, a continuación, llame de nuevo a `CalculateData()`.
5. Lea la forma de esquema y guarde el libro de trabajo como `outputPivotFieldOutlineForm.xlsx`.
Antes del cambio, el diseño es el siguiente:
- `E2` contiene `Row Labels`.
- `E4` contiene `Q1`.
- `F3` contiene `60`.
- La etiqueta del trimestre comparte la columna E con las etiquetas de región, mientras que los valores ocupan la columna F.
- El área representada de la tabla dinámica ocupa `E2:F12`.
Después de llamar a `SetShowInCompactForm(false)`, las etiquetas anidadas se trasladan a una columna propia mientras la forma de esquema permanece habilitada. El diseño resultante es el siguiente:
- `F2` contiene `quarter`.
- `F4` contiene `Q1`.
- `G3` contiene `60`.
- Las etiquetas anidadas ocupan ahora la columna F y los valores ocupan la columna G.
- El área representada de la tabla dinámica se amplía hasta `E2:G12`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "E2: " << worksheet.GetCells().Get(u"E2").GetStringValue().ToUtf8() << std::endl; // This prints: E2: Row Labels
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << std::endl; // This prints: E4: Q1
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << std::endl; // This prints: F3: 60
    regionField.SetShowInCompactForm(false);
    pivotTable.CalculateData();
    std::cout << "F2: " << worksheet.GetCells().Get(u"F2").GetStringValue().ToUtf8() << std::endl; // This prints: F2: quarter
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << std::endl; // This prints: F4: Q1
    std::cout << "G3: " << worksheet.GetCells().Get(u"G3").GetStringValue().ToUtf8() << std::endl; // This prints: G3: 60
    workbook.Save(u"outputPivotFieldOutlineForm.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Desactivar la forma de esquema**
`PivotField.GetShowInOutlineForm()` controla si el campo utiliza la forma de esquema. Al llamar a `SetShowInOutlineForm(false)`, esta forma se desactiva y se produce un diseño tabular:
- El primer elemento anidado comparte una fila con la etiqueta externa.
- La etiqueta externa no se repite en las filas de detalle siguientes del grupo.
- Cada grupo termina con una fila de subtotal separada.
- `GetShowInCompactForm()` no tiene efecto mientras `GetShowInOutlineForm()` devuelve `false`, por lo que el ejemplo lo deja en su valor predeterminado.
1. Cree desde cero la misma `PivotTable` de ejemplo.
2. Llame a `SetShowInOutlineForm(false)` en `pivotTable.GetRowFields().Get(0)` y llame a `CalculateData()`.
3. Lea la forma tabular de las celdas representadas.
4. Guarde el libro de trabajo como `outputPivotFieldTabularLayout.xlsx`.
La forma tabular ocupa `E2:G12`. Sus encabezados son `Row Labels` en `E2`, `quarter` en `F2` y `Sum of sales` en `G2`.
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
`E12` es `Grand Total` y `G12` es `210`. En este diseño aparecen filas de subtotal separadas debajo de sus grupos, independientemente del valor devuelto por `GetShowSubtotalAtTop()`.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    regionField.SetShowInOutlineForm(false);
    pivotTable.CalculateData();
    std::cout << "E2: " << cells.Get(u"E2").GetStringValue().ToUtf8() << '\n'; // This prints: E2: Row Labels
    std::cout << "F2: " << cells.Get(u"F2").GetStringValue().ToUtf8() << '\n'; // This prints: F2: quarter
    std::cout << "G2: " << cells.Get(u"G2").GetStringValue().ToUtf8() << '\n'; // This prints: G2: Sum of sales
    std::cout << "E3: " << cells.Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << cells.Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: Q1
    std::cout << "G3: " << cells.Get(u"G3").GetStringValue().ToUtf8() << '\n'; // This prints: G3: 40
    std::cout << "F4: " << cells.Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: Q2
    std::cout << "G4: " << cells.Get(u"G4").GetStringValue().ToUtf8() << '\n'; // This prints: G4: 20
    std::cout << "E5: " << cells.Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: West Total
    std::cout << "G5: " << cells.Get(u"G5").GetStringValue().ToUtf8() << '\n'; // This prints: G5: 60
    std::cout << "E6: " << cells.Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    std::cout << "F6: " << cells.Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: Q1
    std::cout << "G6: " << cells.Get(u"G6").GetStringValue().ToUtf8() << '\n'; // This prints: G6: 10
    std::cout << "F7: " << cells.Get(u"F7").GetStringValue().ToUtf8() << '\n'; // This prints: F7: Q2
    std::cout << "G7: " << cells.Get(u"G7").GetStringValue().ToUtf8() << '\n'; // This prints: G7: 60
    std::cout << "E8: " << cells.Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: East Total
    std::cout << "G8: " << cells.Get(u"G8").GetStringValue().ToUtf8() << '\n'; // This prints: G8: 70
    std::cout << "E9: " << cells.Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: North
    std::cout << "F9: " << cells.Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: Q1
    std::cout << "G9: " << cells.Get(u"G9").GetStringValue().ToUtf8() << '\n'; // This prints: G9: 30
    std::cout << "F10: " << cells.Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: Q2
    std::cout << "G10: " << cells.Get(u"G10").GetStringValue().ToUtf8() << '\n'; // This prints: G10: 50
    std::cout << "E11: " << cells.Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North Total
    std::cout << "G11: " << cells.Get(u"G11").GetStringValue().ToUtf8() << '\n'; // This prints: G11: 80
    std::cout << "E12: " << cells.Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Grand Total
    std::cout << "G12: " << cells.Get(u"G12").GetStringValue().ToUtf8() << '\n'; // This prints: G12: 210
    workbook.Save(u"outputPivotFieldTabularLayout.xlsx");
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Mostrar los subtotales debajo de las filas de detalle**
`PivotField.GetShowSubtotalAtTop()` controla la posición del subtotal de un elemento externo. En la forma compacta predeterminada, `GetShowSubtotalAtTop()` devuelve `true` y el subtotal de una región aparece en la fila propia de la región, en la parte superior de su grupo. Al llamar a `SetShowSubtotalAtTop(false)`, la fila de la región conserva su etiqueta, pero no contiene ningún valor; a continuación aparecen las filas de detalle y una fila separada como `West Total` cierra el grupo.
1. Cree la `PivotTable` de ejemplo desde cero y llame a `CalculateData()`.
2. Imprima `regionField.GetShowSubtotalAtTop()` y lea `F3` para mostrar el diseño predeterminado con los subtotales en la parte superior.
3. Llame a `regionField.SetShowSubtotalAtTop(false)` y llame de nuevo a `CalculateData()`.
4. Lea el nuevo diseño y guarde el libro de trabajo como `outputPivotFieldSubtotalsAtBottom.xlsx`.
5. Vuelva a cargar el libro de trabajo guardado, obtenga de nuevo `pivotTable.GetRowFields().Get(0)` y llame a `GetShowSubtotalAtTop()` para mostrar que el ajuste se almacena en la `PivotTable`.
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
- `E15` es `Grand Total` y `F15` contiene `210`.
Las filas de subtotal separadas se sitúan al final de cada grupo. El área de la tabla dinámica aumenta en tres filas porque cada uno de los tres grupos regionales incorpora una fila de subtotal separada.

```cpp
#include "Aspose.Cells.h"
#include <iostream>
using namespace Aspose::Cells;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(u"A1").PutValue(u"region");
    cells.Get(u"B1").PutValue(u"quarter");
    cells.Get(u"C1").PutValue(u"sales");
    cells.Get(u"A2").PutValue(u"West");
    cells.Get(u"B2").PutValue(u"Q1");
    cells.Get(u"C2").PutValue(40);
    cells.Get(u"A3").PutValue(u"East");
    cells.Get(u"B3").PutValue(u"Q1");
    cells.Get(u"C3").PutValue(10);
    cells.Get(u"A4").PutValue(u"West");
    cells.Get(u"B4").PutValue(u"Q2");
    cells.Get(u"C4").PutValue(20);
    cells.Get(u"A5").PutValue(u"East");
    cells.Get(u"B5").PutValue(u"Q2");
    cells.Get(u"C5").PutValue(60);
    cells.Get(u"A6").PutValue(u"North");
    cells.Get(u"B6").PutValue(u"Q1");
    cells.Get(u"C6").PutValue(30);
    cells.Get(u"A7").PutValue(u"North");
    cells.Get(u"B7").PutValue(u"Q2");
    cells.Get(u"C7").PutValue(50);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C7", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"region");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"quarter");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"sales");
    pivotTable.CalculateData();
    PivotField regionField = pivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: True
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    std::cout << "F3: " << worksheet.GetCells().Get(u"F3").GetStringValue().ToUtf8() << '\n'; // This prints: F3: 60
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: East
    regionField.SetShowSubtotalAtTop(false);
    pivotTable.CalculateData();
    std::cout << "ShowSubtotalAtTop: "
              << (regionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop: False
    std::cout << "E3: " << worksheet.GetCells().Get(u"E3").GetStringValue().ToUtf8() << '\n'; // This prints: E3: West
    U16String f3 = worksheet.GetCells().Get(u"F3").GetStringValue();
    std::cout << "F3 is empty: " << (f3.IsEmpty() ? "True" : "False") << '\n'; // This prints: F3 is empty: True
    std::cout << "E4: " << worksheet.GetCells().Get(u"E4").GetStringValue().ToUtf8() << '\n'; // This prints: E4: Q1
    std::cout << "F4: " << worksheet.GetCells().Get(u"F4").GetStringValue().ToUtf8() << '\n'; // This prints: F4: 40
    std::cout << "E5: " << worksheet.GetCells().Get(u"E5").GetStringValue().ToUtf8() << '\n'; // This prints: E5: Q2
    std::cout << "F5: " << worksheet.GetCells().Get(u"F5").GetStringValue().ToUtf8() << '\n'; // This prints: F5: 20
    std::cout << "E6: " << worksheet.GetCells().Get(u"E6").GetStringValue().ToUtf8() << '\n'; // This prints: E6: West Total
    std::cout << "F6: " << worksheet.GetCells().Get(u"F6").GetStringValue().ToUtf8() << '\n'; // This prints: F6: 60
    std::cout << "E7: " << worksheet.GetCells().Get(u"E7").GetStringValue().ToUtf8() << '\n'; // This prints: E7: East
    U16String f7 = worksheet.GetCells().Get(u"F7").GetStringValue();
    std::cout << "F7 is empty: " << (f7.IsEmpty() ? "True" : "False") << '\n'; // This prints: F7 is empty: True
    std::cout << "E8: " << worksheet.GetCells().Get(u"E8").GetStringValue().ToUtf8() << '\n'; // This prints: E8: Q1
    std::cout << "F8: " << worksheet.GetCells().Get(u"F8").GetStringValue().ToUtf8() << '\n'; // This prints: F8: 10
    std::cout << "E9: " << worksheet.GetCells().Get(u"E9").GetStringValue().ToUtf8() << '\n'; // This prints: E9: Q2
    std::cout << "F9: " << worksheet.GetCells().Get(u"F9").GetStringValue().ToUtf8() << '\n'; // This prints: F9: 60
    std::cout << "E10: " << worksheet.GetCells().Get(u"E10").GetStringValue().ToUtf8() << '\n'; // This prints: E10: East Total
    std::cout << "F10: " << worksheet.GetCells().Get(u"F10").GetStringValue().ToUtf8() << '\n'; // This prints: F10: 70
    std::cout << "E11: " << worksheet.GetCells().Get(u"E11").GetStringValue().ToUtf8() << '\n'; // This prints: E11: North
    U16String f11 = worksheet.GetCells().Get(u"F11").GetStringValue();
    std::cout << "F11 is empty: " << (f11.IsEmpty() ? "True" : "False") << '\n'; // This prints: F11 is empty: True
    std::cout << "E12: " << worksheet.GetCells().Get(u"E12").GetStringValue().ToUtf8() << '\n'; // This prints: E12: Q1
    std::cout << "F12: " << worksheet.GetCells().Get(u"F12").GetStringValue().ToUtf8() << '\n'; // This prints: F12: 30
    std::cout << "E13: " << worksheet.GetCells().Get(u"E13").GetStringValue().ToUtf8() << '\n'; // This prints: E13: Q2
    std::cout << "F13: " << worksheet.GetCells().Get(u"F13").GetStringValue().ToUtf8() << '\n'; // This prints: F13: 50
    std::cout << "E14: " << worksheet.GetCells().Get(u"E14").GetStringValue().ToUtf8() << '\n'; // This prints: E14: North Total
    std::cout << "F14: " << worksheet.GetCells().Get(u"F14").GetStringValue().ToUtf8() << '\n'; // This prints: F14: 80
    std::cout << "E15: " << worksheet.GetCells().Get(u"E15").GetStringValue().ToUtf8() << '\n'; // This prints: E15: Grand Total
    std::cout << "F15: " << worksheet.GetCells().Get(u"F15").GetStringValue().ToUtf8() << '\n'; // This prints: F15: 210
    workbook.Save(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Workbook reloadedWorkbook(u"outputPivotFieldSubtotalsAtBottom.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    PivotField reloadedRegionField = reloadedPivotTable.GetRowFields().Get(0);
    std::cout << "ShowSubtotalAtTop after reload: "
              << (reloadedRegionField.GetShowSubtotalAtTop() ? "True" : "False") << '\n'; // This prints: ShowSubtotalAtTop after reload: False
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Artículos relacionados**
- [Ordenación automática de campos dinámicos](/cells/es/cpp/auto-sort-pivot-field/)
- [Ordenación manual de campos dinámicos](/cells/es/cpp/manual-sort-pivot-field/)
- [Expansión y contracción de elementos de campos dinámicos](/cells/es/cpp/expand-and-collapse-pivot-field-items/)
- [Agrupación de campos dinámicos en la tabla dinámica](/cells/es/cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos dinámicos](/cells/es/cpp/discrete-group-pivot-fields/)

{{< app/cells/assistant language="cpp" >}}