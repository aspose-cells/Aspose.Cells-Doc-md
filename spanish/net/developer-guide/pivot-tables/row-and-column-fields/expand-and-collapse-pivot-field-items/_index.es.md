---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos de tablas dinámicas en una tabla dinámica de Excel, gestionar los detalles de un campo de tabla dinámica completo y controlar los botones de expansión y contracción con Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, tabla dinámica, expandir, contraer, PivotItem, PivotField, ShowDrill, IsDetailHidden, C#, tabla dinámica de Excel
type: docs
weight: 100
url: /es/net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una tabla dinámica con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo exterior `category` y un campo interior `product`, cada elemento de categoría contiene los elementos de producto correspondientes debajo.
Aspose.Cells ofrece tres controles independientes para gestionar este esquema:
- `PivotItem.IsDetailHidden` controla el estado expandido o contraído de un elemento individual de una tabla dinámica.
- `PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.ShowDrill` controla si los botones de expansión y contracción `+` y `-` aparecen en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos distintos. Establecer `ShowDrill` en `false` oculta los botones de expansión y contracción, pero no expande ni contrae ningún elemento de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de categoría exterior con sus elementos de producto interiores debajo.
- Los esquemas grandes pueden resultar difíciles de analizar. Contraer elementos seleccionados produce un informe que prioriza el resumen y permite a los usuarios expandir los elementos pertinentes cuando sea necesario.
- Aspose.Cells permite controlar elementos individuales mediante `PivotItem.IsDetailHidden`, todo un campo mediante `PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()`, y la visibilidad de los botones de expansión y contracción mediante `PivotTable.ShowDrill`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.IsDetailHidden` es una propiedad booleana configurable. Establézcala en `true` para contraer un elemento y ocultar las filas aportadas por el campo de filas interior. Establézcala en `false` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de filas exterior y `product` como campo de filas interior. Obtenga el elemento `fruit` mediante el indexador de cadenas de `PivotItemCollection`, por ejemplo, `field.PivotItems["fruit"]`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree la tabla dinámica de ejemplo con `sheet.PivotTables.Add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` `category` de la colección de campos de fila de la tabla dinámica.
4. Establezca `field.PivotItems["fruit"].IsDetailHidden` en `true` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.CalculateData()` para actualizar el diseño de la tabla dinámica representada.
6. Vuelva a leer `field.PivotItems["fruit"].IsDetailHidden` y compruebe que su valor es `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir el mismo elemento más tarde, establezca su propiedad `IsDetailHidden` en `false` y vuelva a llamar a `pivotTable.CalculateData()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Se ocultan las filas hijas de `fruit`, y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` sigue siendo `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells[0, 0].PutValue("category");
worksheet.Cells[0, 1].PutValue("product");
worksheet.Cells[0, 2].PutValue("amount");
worksheet.Cells[1, 0].PutValue("fruit");
worksheet.Cells[1, 1].PutValue("apple");
worksheet.Cells[1, 2].PutValue(50);
worksheet.Cells[2, 0].PutValue("fruit");
worksheet.Cells[2, 1].PutValue("banana");
worksheet.Cells[2, 2].PutValue(30);
worksheet.Cells[3, 0].PutValue("vegetable");
worksheet.Cells[3, 1].PutValue("carrot");
worksheet.Cells[3, 2].PutValue(20);
worksheet.Cells[4, 0].PutValue("vegetable");
worksheet.Cells[4, 1].PutValue("potato");
worksheet.Cells[4, 2].PutValue(40);
worksheet.Cells[5, 0].PutValue("fruit");
worksheet.Cells[5, 1].PutValue("cherry");
worksheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
pivotTable.CalculateData();
PivotField categoryField = pivotTable.RowFields[0];
PivotItem fruitItem = categoryField.PivotItems["fruit"];
fruitItem.IsDetailHidden = true;
pivotTable.CalculateData();
// The fruit pivot item stays collapsed, so its IsDetailHidden reads True.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotItem.xlsx");
workbook.Save(outputPath);
if (!File.Exists(outputPath))
{
    throw new InvalidOperationException("The output workbook was not created.");
}
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.HideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.ShowAllDetails()` expande todos los elementos previamente contraídos en ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que los detalles interiores de `product` debajo de cada categoría se vean afectados. Llame a `pivotTable.CalculateData()` después de cada operación para actualizar el diseño representado.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` `category` de la colección de campos de fila.
3. Llame a `categoryField.HideAllDetails()` sin argumentos.
4. Llame a `pivotTable.CalculateData()`.
5. Confirme que solo permanecen `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.ShowAllDetails()` sin argumentos.
7. Vuelva a llamar a `pivotTable.CalculateData()`.
8. Confirme que se restaura el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```csharp
using System;
using System.IO;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.Worksheets[0];
sheet.Cells[0, 0].PutValue("category");
sheet.Cells[0, 1].PutValue("product");
sheet.Cells[0, 2].PutValue("amount");
sheet.Cells[1, 0].PutValue("fruit");
sheet.Cells[1, 1].PutValue("apple");
sheet.Cells[1, 2].PutValue(50);
sheet.Cells[2, 0].PutValue("fruit");
sheet.Cells[2, 1].PutValue("banana");
sheet.Cells[2, 2].PutValue(30);
sheet.Cells[3, 0].PutValue("vegetable");
sheet.Cells[3, 1].PutValue("carrot");
sheet.Cells[3, 2].PutValue(20);
sheet.Cells[4, 0].PutValue("vegetable");
sheet.Cells[4, 1].PutValue("potato");
sheet.Cells[4, 2].PutValue(40);
sheet.Cells[5, 0].PutValue("fruit");
sheet.Cells[5, 1].PutValue("cherry");
sheet.Cells[5, 2].PutValue(25);
PivotTable pivotTable = sheet.PivotTables.Add("=A1:C6", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "category");
pivotTable.AddFieldToArea(PivotFieldType.Row, "product");
pivotTable.AddFieldToArea(PivotFieldType.Data, "amount");
PivotField categoryField = pivotTable.RowFields[0];
categoryField.HideAllDetails();
pivotTable.CalculateData();
// Every category item is collapsed after HideAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: True
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: True
categoryField.ShowAllDetails();
pivotTable.CalculateData();
// Every category item is expanded again after ShowAllDetails.
Console.WriteLine(categoryField.PivotItems["fruit"].IsDetailHidden); // This prints: False
Console.WriteLine(categoryField.PivotItems["vegetable"].IsDetailHidden); // This prints: False
string outputPath = Path.Combine(
    Directory.GetCurrentDirectory(),
    "outputExpandCollapsePivotField.xlsx");
workbook.Save(outputPath);
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.ShowDrill` es una propiedad booleana simple con un valor predeterminado de `true`. Corresponde a la opción **Mostrar botones de expansión/contracción** de Opciones de tabla dinámica en Excel.
Establezca `ShowDrill` en `false` para ocultar los botones de expansión y contracción `+` y `-` junto a las etiquetas de fila. La propiedad se almacena en la definición de la tabla dinámica como el atributo `showDrill` y se conserva al guardar y recargar el libro de trabajo.
`ShowDrill` solo controla la visibilidad de los botones. No cambia qué elementos de la tabla dinámica están expandidos o contraídos. No lo confunda con `EnableDrilldown`, que controla el desglose mediante doble clic hacia las filas de origen en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que el valor `ShowDrill` de la nueva tabla dinámica es `true`.
3. Establezca `pivotTable.ShowDrill` en `false` sin modificar `EnableDrilldown`.
4. Llame a `pivotTable.CalculateData()` para actualizar el diseño de la tabla dinámica.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione la primera tabla dinámica de su primera hoja de cálculo y compruebe que `ShowDrill` sigue siendo `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de la tabla dinámica conservan su estado de expansión existente. Como la muestra no contrae explícitamente ningún elemento, su esquema expandido predeterminado permanece expandido.

```csharp
using System;
using System.IO;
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
// A new PivotTable shows the expand/collapse buttons by default.
Console.WriteLine(pivotTable.ShowDrill); // This prints: True
pivotTable.ShowDrill = false;
pivotTable.CalculateData();
workbook.Save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.Worksheets[0];
PivotTable reloadedPivotTable = reloadedWorksheet.PivotTables[0];
// ShowDrill stays disabled after the workbook is saved and reloaded.
Console.WriteLine(reloadedPivotTable.ShowDrill); // This prints: False
```

## **Artículos relacionados**
- [Agrupar campos de tablas dinámicas en la tabla dinámica](/cells/es/net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/net/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/net/top-10-show-or-filter-in-pivot-table/)
- [Actualizar una tabla dinámica](/cells/es/net/refresh-pivot-table/)

{{< app/cells/assistant language="csharp" >}}