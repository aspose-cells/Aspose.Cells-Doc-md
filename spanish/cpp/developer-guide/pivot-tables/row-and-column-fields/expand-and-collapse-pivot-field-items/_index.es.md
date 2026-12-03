---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de un campo de tabla dinámica en una tabla dinámica de Excel, gestionar los detalles de un campo de tabla dinámica completo y controlar los botones de expansión y contracción con Aspose.Cells for C++.
keywords: Aspose.Cells, C++, tabla dinámica, expandir, contraer, PivotItem, PivotField, ShowDrill, IsDetailHidden, tabla dinámica de Excel
type: docs
weight: 100
url: /es/cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_cpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una tabla dinámica con varios campos en el área de filas muestra una estructura jerárquica. En una estructura jerárquica que contiene un campo `category` exterior y un campo `product` interior, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para gestionar esta estructura jerárquica:
- `PivotItem.GetIsDetailHidden()` y `PivotItem.SetIsDetailHidden(bool)` controlan el estado expandido o contraído de un elemento de tabla dinámica individual.
- `PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.GetShowDrill()` y `PivotTable.SetShowDrill(bool)` controlan si los botones `+` y `-` de expansión y contracción aparecen en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos distintos. Al llamar a `SetShowDrill(false)`, se ocultan los botones de expansión y contracción, pero no se expanden ni contraen elementos de tabla dinámica.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de categoría exterior con sus elementos de producto interiores debajo.
- Las estructuras jerárquicas grandes pueden resultar difíciles de revisar. Al contraer elementos seleccionados, se genera un informe que prioriza los resúmenes y permite a los usuarios expandir los elementos pertinentes cuando sea necesario.
- Aspose.Cells permite controlar los elementos mediante `PivotItem.SetIsDetailHidden(bool)`, todo un campo mediante `PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()`, y la visibilidad de los botones de expansión y contracción mediante `PivotTable.SetShowDrill(bool)`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.GetIsDetailHidden()` devuelve el estado expandido o contraído de un elemento, y `PivotItem.SetIsDetailHidden(bool)` lo cambia. Establezca el valor en `true` para contraer un elemento y ocultar las filas que aporta el campo de filas interior. Establézcalo en `false` para expandir el elemento y volver a mostrar esas filas.
La estructura jerárquica del ejemplo utiliza `category` como campo de filas exterior y `product` como campo de filas interior. Obtenga el elemento `fruit` mediante la `PivotItemCollection` devuelta por `PivotField.GetPivotItems()`, por ejemplo, `field.GetPivotItems().Get("fruit")`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree la tabla dinámica de ejemplo con `sheet.GetPivotTables().Add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` correspondiente a `category` de la colección de campos de fila de la tabla dinámica con `pivotTable.GetRowFields().Get("category")`.
4. Llame a `field.GetPivotItems().Get("fruit").SetIsDetailHidden(true)` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.CalculateData()` para actualizar el diseño de la tabla dinámica.
6. Vuelva a leer `field.GetPivotItems().Get("fruit").GetIsDetailHidden()` y compruebe que su valor sea `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir el mismo elemento más adelante, llame a `SetIsDetailHidden(false)` y vuelva a llamar a `pivotTable.CalculateData()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Las filas hijas de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` permanece en `165`.

```cpp
#include "Aspose.Cells.h"
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet worksheet = workbook.GetWorksheets().Get(0);
    Cells cells = worksheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = worksheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    pivotTable.CalculateData();
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    fruitItem.SetIsDetailHidden(true);
    pivotTable.CalculateData();
    std::cout << (categoryField.GetPivotItems().Get(u"fruit").IsDetailHidden() ? "True" : "False")
              << '\n';
    std::filesystem::path outputPath =
        std::filesystem::current_path() / "outputExpandCollapsePivotItem.xlsx";
    workbook.Save(U16String(outputPath.string().c_str()));
    if (!std::filesystem::exists(outputPath)) {
        throw std::runtime_error("The output workbook was not created.");
    }
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.HideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.ShowAllDetails()` expande todos los elementos previamente contraídos en ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que los detalles interiores de `product` debajo de cada categoría resulten afectados. Llame a `pivotTable.CalculateData()` después de cada operación para actualizar el diseño mostrado.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` correspondiente a `category` de la colección de campos de fila con `pivotTable.GetRowFields().Get("category")`.
3. Llame a `categoryField.HideAllDetails()` sin argumentos.
4. Llame a `pivotTable.CalculateData()`.
5. Confirme que solo permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.ShowAllDetails()` sin argumentos.
7. Llame de nuevo a `pivotTable.CalculateData()`.
8. Confirme que se restaure la estructura jerárquica completa.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
La estructura jerárquica restaurada contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```cpp
#include "Aspose.Cells.h"
#include <string>
#include <filesystem>
#include <iostream>
using namespace Aspose::Cells;
using namespace Aspose::Cells::Pivot;
int main() {
    Aspose::Cells::Startup();
    Workbook workbook;
    Worksheet sheet = workbook.GetWorksheets().Get(0);
    Cells cells = sheet.GetCells();
    cells.Get(0, 0).PutValue(u"category");
    cells.Get(0, 1).PutValue(u"product");
    cells.Get(0, 2).PutValue(u"amount");
    cells.Get(1, 0).PutValue(u"fruit");
    cells.Get(1, 1).PutValue(u"apple");
    cells.Get(1, 2).PutValue(50);
    cells.Get(2, 0).PutValue(u"fruit");
    cells.Get(2, 1).PutValue(u"banana");
    cells.Get(2, 2).PutValue(30);
    cells.Get(3, 0).PutValue(u"vegetable");
    cells.Get(3, 1).PutValue(u"carrot");
    cells.Get(3, 2).PutValue(20);
    cells.Get(4, 0).PutValue(u"vegetable");
    cells.Get(4, 1).PutValue(u"potato");
    cells.Get(4, 2).PutValue(40);
    cells.Get(5, 0).PutValue(u"fruit");
    cells.Get(5, 1).PutValue(u"cherry");
    cells.Get(5, 2).PutValue(25);
    PivotTable pivotTable = sheet.GetPivotTables().Add(u"=A1:C6", 1, 4);
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"category");
    pivotTable.AddFieldToArea(PivotFieldType::Row, u"product");
    pivotTable.AddFieldToArea(PivotFieldType::Data, u"amount");
    PivotField categoryField = pivotTable.GetRowFields().Get(0);
    categoryField.HideAllDetails();
    pivotTable.CalculateData();
    PivotItem fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    PivotItem vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    categoryField.ShowAllDetails();
    pivotTable.CalculateData();
    fruitItem = categoryField.GetPivotItems().Get(u"fruit");
    vegetableItem = categoryField.GetPivotItems().Get(u"vegetable");
    std::cout << (fruitItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::cout << (vegetableItem.IsDetailHidden() ? "True" : "False") << '\n';
    std::string outputPath = std::filesystem::current_path().string();
    outputPath += "/outputExpandCollapsePivotField.xlsx";
    workbook.Save(U16String(outputPath.c_str()));
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.GetShowDrill()` y `PivotTable.SetShowDrill(bool)` permiten acceder a una propiedad `bool` con un valor predeterminado de `true`. Corresponde a la opción de Excel **Mostrar botones de expansión y contracción** de las opciones de tabla dinámica.
Llame a `SetShowDrill(false)` para ocultar los botones `+` y `-` de expansión y contracción junto a las etiquetas de fila. La propiedad se almacena en la definición de la tabla dinámica como el atributo `showDrill` y se conserva al guardar y volver a cargar el libro de trabajo.
`ShowDrill` solo controla la visibilidad de los botones. No modifica qué elementos de tabla dinámica están expandidos o contraídos. No lo confunda con `EnableDrilldown`, al que se accede mediante `PivotTable.GetEnableDrilldown()` y `PivotTable.SetEnableDrilldown(bool)`, que controla el acceso mediante doble clic a las filas de origen en lugar de la visualización de los controles de expansión de la estructura jerárquica.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que el valor `GetShowDrill()` de la nueva tabla dinámica sea `true`.
3. Llame a `pivotTable.SetShowDrill(false)` sin modificar `EnableDrilldown`.
4. Llame a `pivotTable.CalculateData()` para actualizar el diseño de la tabla dinámica.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione la primera tabla dinámica de su primera hoja de cálculo y compruebe que `GetShowDrill()` siga siendo `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de tabla dinámica conservan su estado de expansión actual. Como el ejemplo no contrae explícitamente ningún elemento, su estructura jerárquica, expandida de forma predeterminada, permanece expandida.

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
    std::cout << (pivotTable.GetShowDrill() ? "True" : "False") << '\n';
    pivotTable.SetShowDrill(false);
    pivotTable.CalculateData();
    workbook.Save(u"outputShowDrillButtons.xlsx");
    Workbook reloadedWorkbook(u"outputShowDrillButtons.xlsx");
    Worksheet reloadedWorksheet = reloadedWorkbook.GetWorksheets().Get(0);
    PivotTable reloadedPivotTable = reloadedWorksheet.GetPivotTables().Get(0);
    std::cout << (reloadedPivotTable.GetShowDrill() ? "True" : "False") << '\n';
    Aspose::Cells::Cleanup();
    return 0;
}
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/cpp/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/cpp/top-10-show-or-filter-in-pivot-table/)
- [Actualizar la tabla dinámica](/cells/es/cpp/refresh-pivot-table/)

{{< app/cells/assistant language="cpp" >}}