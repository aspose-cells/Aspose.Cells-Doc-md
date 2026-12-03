---
title: Ordenación automática de campos de tabla dinámica
linktitle: Ordenación automática de campos de tabla dinámica
description: Aprenda a ordenar automáticamente un campo de una tabla dinámica de Excel por etiquetas, por los totales generales de un campo de datos o por los valores de una fila o columna seleccionadas, y a recuperar la configuración de ordenación automática con Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, tabla dinámica, ordenación automática, PivotField, SortBy, SortOrder, SortSetting, total general, C#, tabla dinámica de Excel
type: docs
weight: 110
url: /es/net/auto-sort-pivot-field/
ai_search_scope: cells_net
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
De forma predeterminada, un campo de tabla dinámica conserva sus elementos en el orden de origen. Aspose.Cells puede ordenar automáticamente los elementos de un campo de tabla dinámica mediante los métodos `PivotField.SortBy`, que corresponden a las opciones **AutoSort** de un `PivotTable` de Excel:
- `PivotField.SortBy(SortOrder)` ordena los elementos por sus rótulos, lo que corresponde a la ordenación por etiquetas.
- `PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` ordena los elementos por los valores de un campo de datos. Pase `null` como argumento `cellName` para clasificar los elementos por totales generales, o pase el nombre de una celda dentro de una columna de valores o una fila de valores para clasificarlos únicamente por esa columna o fila seleccionada.
- `PivotField.SortSetting` recupera la configuración de ordenación automática aplicada como un objeto `PivotFieldSortSetting`.
El argumento `fieldSortedBy` es el índice basado en cero del campo de datos cuyos valores clasifican los elementos, por lo que `0` hace referencia al primer campo del área de datos y `1`, al segundo. `SortOrder` ofrece `Ascending`, `Descending` y `Natural`, donde `Natural` mantiene los elementos en su orden de origen.
Tras aplicar una ordenación, llame a `PivotTable.CalculateData()` para que el área representada de la tabla dinámica refleje el nuevo orden de los elementos. La colección `PivotItems` del propio campo conserva el orden de origen; solo se reordenan las filas y columnas visualizadas, por lo que los ejemplos siguientes leen las celdas representadas del área de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.IsAutoSort`, `PivotField.IsAscendSort`, `PivotField.AutoSortField` y `PivotField.NonAutoSortDefault` están obsoletos. La sobrecarga `SortBy(SortOrder, int)` de dos argumentos y la sobrecarga `SortBy(SortOrder, int, PivotLineType, string)` de cuatro argumentos también están obsoletas. En su lugar, utilice los métodos `SortBy` de un argumento y de tres argumentos junto con `PivotField.SortSetting`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que enumera las regiones en el orden de origen es difícil de analizar. Ordenar el campo de fila alfabéticamente por etiqueta produce un orden estable y predecible.
- Un informe de ventas se lee mejor cuando los resultados más destacados aparecen primero. Ordenar un campo de fila por los totales generales de un campo de datos en orden descendente sitúa el total más alto en la parte superior.
- Cuando una tabla dinámica coloca un campo en el área de columnas, la clasificación relevante a menudo corresponde a una sola fila, como las cifras de un único trimestre o región. Ordenar por una fila o columna seleccionada clasifica los elementos por los valores de esa fila o columna concreta en lugar de por los totales generales.
- Un flujo de trabajo que vuelve a abrir libros de trabajo guardados puede comprobar una configuración existente de ordenación automática mediante `PivotField.SortSetting` sin volver a aplicar ninguna ordenación.

## **Ordenar por etiqueta**
`PivotField.SortBy(SortOrder)` ordena los elementos de un campo de tabla dinámica por sus rótulos. Al aplicarse a un campo de fila, las etiquetas de fila aparecen en orden alfabético ascendente después de llamar a `PivotTable.CalculateData()`.
Los datos de ejemplo contienen tres regiones en un orden de origen no alfabético: `West`, `East` y `North`. La columna `sales` es el único campo de datos.
Utilice la siguiente secuencia para ordenar un campo de fila por etiqueta:
1. Cree la tabla dinámica de ejemplo con `worksheet.PivotTables.Add("=A1:C7", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Añada `region` al área de filas y `sales` al área de datos.
3. Llame una vez a `pivotTable.CalculateData()` para que exista el cuerpo de la tabla dinámica.
4. Llame a `regionField.SortBy(SortOrder.Ascending)` en el campo de fila.
5. Llame de nuevo a `pivotTable.CalculateData()` y lea las etiquetas de fila representadas.
6. Guarde el libro de trabajo como `outputAutoSortByLabel.xlsx`.
Las filas representadas cambian del orden de origen `West`, `East`, `North` al orden alfabético que se muestra a continuación.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Ascending);
pivotTable.CalculateData();
// The rendered row labels follow the sorted captions.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si el campo ya tiene una configuración de ordenación automática basada en valores, la llamada `SortBy(SortOrder)` de un argumento solo cambia la dirección de esa configuración; no devuelve el campo a la ordenación por etiquetas. Consulte `PivotField.SortSetting.IsSortByLabels` para confirmar qué modo está activo.
{{% /alert %}}

## **Ordenar por totales generales de un campo de datos**
`PivotField.SortBy(SortOrder sortType, int fieldSortedBy, string cellName)` clasifica los elementos de un campo de tabla dinámica por los valores de un campo de datos en lugar de por sus rótulos. Cuando `cellName` es `null`, los elementos se clasifican por los totales generales del campo de datos identificado por `fieldSortedBy`.
Los datos de ejemplo producen los totales regionales `West` con `60`, `East` con `70` y `North` con `80`. Por lo tanto, una ordenación descendente por totales generales sitúa `North` en la parte superior.
Utilice la siguiente secuencia para ordenar un campo de fila por totales generales:
1. Cree la misma tabla dinámica de ejemplo con `region` en el área de filas y `sales` como único campo de datos.
2. Llame una vez a `pivotTable.CalculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.SortBy(SortOrder.Descending, 0, null)` para que el campo de datos en el índice `0` clasifique las regiones por sus totales generales.
4. Llame de nuevo a `pivotTable.CalculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortByGrandTotal.xlsx`.
Las filas representadas cambian de `West`, `East`, `North` a la siguiente clasificación.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
// North totals 80, East totals 70, and West totals 60.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 1;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: North East West
workbook.Save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordenar por una fila o columna seleccionada**
La misma sobrecarga de tres argumentos clasifica los elementos por los valores de una columna o fila seleccionada cuando `cellName` indica una celda dentro de esa columna o fila. Cualquier celda de la columna de valores funciona para un campo de fila, ya sea una celda del cuerpo, la celda del total general o la celda del encabezado de columna, porque Aspose.Cells resuelve la celda a su columna; lo mismo se aplica a una fila de valores para un campo de columna. Los ejemplos utilizan la celda del total general. Una celda fuera de las columnas de valores, como una celda de etiqueta de fila o una celda fuera del área de la tabla dinámica, lanza `ArgumentOutOfRangeException`.
El ejemplo ahora sitúa `quarter` en el área de columnas. La tabla dinámica representada comienza en la celda `E2`, por lo que los encabezados de trimestre se encuentran en la fila `3`, las filas de regiones ocupan las filas `4` a `6` y la fila de total general es la fila `7`. La columna `G` contiene los valores de `Q2`, lo que convierte `G7` en la celda de total general de la columna `Q2`.
Utilice la siguiente secuencia para ordenar un campo de fila por una columna seleccionada:
1. Cree la tabla dinámica de ejemplo con `region` en el área de filas, `quarter` en el área de columnas y `sales` en el área de datos.
2. Llame una vez a `pivotTable.CalculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.SortBy(SortOrder.Descending, 0, "G7")` para clasificar las regiones por los valores de la columna `Q2`.
4. Llame de nuevo a `pivotTable.CalculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortBySelectedColumn.xlsx`.
Los valores de `Q2` son `East` con `60`, `North` con `50` y `West` con `20`, por lo que una ordenación descendente produce el siguiente orden.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.SortBy(SortOrder.Descending, 0, "G7");
pivotTable.CalculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
string labels = string.Empty;
for (int row = pivotTable.TableRange1.StartRow + 2;
     row < pivotTable.TableRange1.EndRow; row++)
{
    labels += worksheet.Cells[row, pivotTable.TableRange1.StartColumn].StringValue + " ";
}
Console.WriteLine(labels.Trim()); // This prints: East North West
workbook.Save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo de columna se ordena del mismo modo, salvo que la celda seleccionada identifica una fila. La columna de total general es la columna `H` y la fila `West` es la fila `4`, por lo que `H4` es la celda de total general de la fila `West`. La fila `West` contiene `Q1` con `40` y `Q2` con `20`, por lo que una ordenación descendente por esa fila sitúa `Q1` antes que `Q2`.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Column, "quarter");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField quarterField = pivotTable.ColumnFields[0];
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.SortBy(SortOrder.Descending, 0, "H4");
pivotTable.CalculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
string headers = string.Empty;
int headerRow = pivotTable.TableRange1.StartRow + 1;
for (int col = pivotTable.TableRange1.StartColumn + 1;
     col <= pivotTable.TableRange1.EndColumn; col++)
{
    headers += worksheet.Cells[headerRow, col].StringValue + " ";
}
Console.WriteLine(headers.Trim()); // This prints: Q1 Q2 Grand Total
workbook.Save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtener la configuración de ordenación automática**
`PivotField.SortSetting` devuelve la configuración de ordenación automática aplicada actualmente al campo como un objeto `PivotFieldSortSetting`. Sus miembros indican cómo se ordena el campo:
- `SortType` devuelve la dirección de ordenación `SortOrder`, como `Ascending` o `Descending`. Un campo nuevo devuelve `Natural`, que mantiene los elementos en su orden de origen.
- `IsSortByLabels` devuelve `true` cuando los elementos se ordenan por sus rótulos.
- `SortBy` devuelve el índice basado en cero del campo de datos cuyos valores clasifican los elementos, o `-1` cuando el campo se ordena por etiquetas.
- `Cell` devuelve el nombre de la celda que identifica la columna o fila de valores seleccionada, o `null` para las ordenaciones por etiquetas y por totales generales.
- `LineTypeSortedBy` devuelve `GrandTotal` cuando los elementos se clasifican por totales generales y `Regular` cuando se clasifican por una fila o columna seleccionada. Una ordenación por etiquetas también informa `GrandTotal`, por lo que `IsSortByLabels` es el miembro que distingue los modos.
- `IsSimpleSort` devuelve `true` para un campo nuevo y sigue devolviendo `true` después de aplicar los métodos `SortBy`.
La configuración se almacena con el `PivotTable` y se conserva al guardar y volver a cargar el libro de trabajo.

```csharp
using System;
using Aspose.Cells;
using Aspose.Cells.Pivot;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.Worksheets[0];
worksheet.Cells["A1"].PutValue("region");
worksheet.Cells["B1"].PutValue("quarter");
worksheet.Cells["C1"].PutValue("sales");
worksheet.Cells["A2"].PutValue("West");
worksheet.Cells["B2"].PutValue("Q1");
worksheet.Cells["C2"].PutValue(40);
worksheet.Cells["A3"].PutValue("East");
worksheet.Cells["B3"].PutValue("Q1");
worksheet.Cells["C3"].PutValue(10);
worksheet.Cells["A4"].PutValue("West");
worksheet.Cells["B4"].PutValue("Q2");
worksheet.Cells["C4"].PutValue(20);
worksheet.Cells["A5"].PutValue("East");
worksheet.Cells["B5"].PutValue("Q2");
worksheet.Cells["C5"].PutValue(60);
worksheet.Cells["A6"].PutValue("North");
worksheet.Cells["B6"].PutValue("Q1");
worksheet.Cells["C6"].PutValue(30);
worksheet.Cells["A7"].PutValue("North");
worksheet.Cells["B7"].PutValue("Q2");
worksheet.Cells["C7"].PutValue(50);
PivotTable pivotTable = worksheet.PivotTables.Add("=A1:C7", 1, 4);
pivotTable.AddFieldToArea(PivotFieldType.Row, "region");
pivotTable.AddFieldToArea(PivotFieldType.Data, "sales");
pivotTable.CalculateData();
PivotField regionField = pivotTable.RowFields[0];
regionField.SortBy(SortOrder.Descending, 0, null);
pivotTable.CalculateData();
PivotFieldSortSetting setting = regionField.SortSetting;
Console.WriteLine(setting.SortType); // This prints: Descending
Console.WriteLine(setting.IsSortByLabels); // This prints: False
Console.WriteLine(setting.SortBy); // This prints: 0
Console.WriteLine(setting.Cell == null); // This prints: True
Console.WriteLine(setting.LineTypeSortedBy); // This prints: GrandTotal
Console.WriteLine(setting.IsSimpleSort); // This prints: True
workbook.Save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
PivotFieldSortSetting reloadedSetting =
    reloadedWorkbook.Worksheets[0].PivotTables[0].RowFields[0].SortSetting;
Console.WriteLine(reloadedSetting.SortType); // This prints: Descending
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/net/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/net/top-10-show-or-filter-in-pivot-table/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/net/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="csharp" >}}