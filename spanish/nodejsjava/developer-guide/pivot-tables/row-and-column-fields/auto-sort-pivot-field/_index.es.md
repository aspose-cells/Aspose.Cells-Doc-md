---
title: Ordenación automática de campos de tabla dinámica
linktitle: Ordenación automática de campos de tabla dinámica
description: Aprenda a ordenar automáticamente un campo de una tabla dinámica en una tabla dinámica de Excel por etiquetas, por los totales generales de un campo de datos o por los valores de una fila o columna seleccionada, y a recuperar la configuración de ordenación automática con Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, tabla dinámica, ordenación automática, PivotField, sortBy, SortOrder, getSortSetting, total general, JavaScript, tabla dinámica de Excel
type: docs
weight: 110
url: /es/nodejs-java/auto-sort-pivot-field/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
De forma predeterminada, un campo de una tabla dinámica conserva sus elementos en el orden de origen. Aspose.Cells puede ordenar automáticamente los elementos de un campo de una tabla dinámica mediante los métodos `PivotField.sortBy`, que corresponden a las opciones **AutoSort** de una tabla dinámica de Excel:
- `PivotField.sortBy(SortOrder)` ordena los elementos por sus rótulos, lo que corresponde a la ordenación por etiquetas.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ordena los elementos por los valores de un campo de datos. Pase `null` como argumento `cellName` para establecer la jerarquía de los elementos según los totales generales, o pase el nombre de una celda dentro de una columna o fila de valores para establecerla únicamente según esa columna o fila seleccionada.
- `PivotField.getSortSetting()` recupera la configuración de ordenación automática aplicada como un objeto `PivotFieldSortSetting`.
El argumento `fieldSortedBy` es el índice con base en cero del campo de datos cuyos valores determinan la jerarquía de los elementos, por lo que `0` hace referencia al primer campo del área de datos y `1`, al segundo. `SortOrder` proporciona `ASCENDING`, `DESCENDING` y `NATURAL`, donde `NATURAL` mantiene los elementos en su orden de origen.
Después de aplicar una ordenación, llame a `pivotTable.calculateData()` para que el área representada de la tabla dinámica refleje el nuevo orden de los elementos. La colección `getPivotItems()` del propio campo conserva el orden de origen; solo se reordenan las filas y columnas representadas, por lo que los ejemplos siguientes leen las celdas representadas del área de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` y `PivotField.getNonAutoSortDefault()` están obsoletos. Las sobrecargas `sortBy(SortOrder, int)` de dos argumentos y `sortBy(SortOrder, int, PivotLineType, String)` de cuatro argumentos también están obsoletas. Utilice los métodos `sortBy` de un argumento y de tres argumentos junto con `PivotField.getSortSetting()` en su lugar.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que enumera las regiones en el orden de origen resulta difícil de analizar. Al ordenar alfabéticamente un campo de fila por etiqueta, se obtiene un orden estable y predecible.
- Un informe de ventas se lee mejor cuando los resultados más destacados aparecen primero. Al ordenar un campo de fila por los totales generales de un campo de datos en orden descendente, el total más alto pasa a la parte superior.
- Cuando una tabla dinámica coloca un campo en el área de columnas, la jerarquía relevante suele corresponder a una sola fila, como las cifras de un único trimestre o región. Al ordenar por una fila o columna seleccionada, los elementos se clasifican según los valores de esa fila o columna específica en lugar de según los totales generales.
- Un flujo de trabajo que vuelve a abrir libros de trabajo guardados puede verificar una configuración de ordenación automática existente mediante `PivotField.getSortSetting()` sin volver a aplicar ninguna ordenación.

## **Ordenar por etiqueta**
`PivotField.sortBy(SortOrder)` ordena los elementos de un campo de una tabla dinámica por sus rótulos. Cuando se aplica a un campo de fila, las etiquetas de fila aparecen en orden alfabético ascendente después de llamar a `pivotTable.calculateData()`.
Los datos de ejemplo contienen tres regiones en un orden de origen no alfabético: `West`, `East` y `North`. La columna `sales` es el único campo de datos.
Utilice la siguiente secuencia para ordenar un campo de fila por etiqueta:
1. Cree la tabla dinámica de ejemplo con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` y utilice directamente el objeto `PivotTable` devuelto.
2. Añada `region` al área de filas y `sales` al área de datos.
3. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
4. Llame a `regionField.sortBy(SortOrder.ASCENDING)` en el campo de fila.
5. Llame de nuevo a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
6. Guarde el libro de trabajo como `outputAutoSortByLabel.xlsx`.
Las filas representadas cambian del orden de origen `West`, `East`, `North` al orden alfabético que se muestra a continuación.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.ASCENDING);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si el campo ya tiene una configuración de ordenación automática basada en valores, la llamada `sortBy(SortOrder)` de un argumento solo cambia la dirección de esa configuración; no devuelve el campo a la ordenación por etiquetas. Consulte `PivotField.getSortSetting().getIsSortByLabels()` para confirmar qué modo está activo.
{{% /alert %}}

## **Ordenar por totales generales de un campo de datos**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` establece la jerarquía de los elementos de un campo de una tabla dinámica según los valores de un campo de datos, en lugar de sus rótulos. Cuando `cellName` es `null`, los elementos se clasifican por los totales generales del campo de datos identificado por `fieldSortedBy`.
Los datos de ejemplo producen los totales regionales `West` con `60`, `East` con `70` y `North` con `80`. Por lo tanto, una ordenación descendente por totales generales sitúa `North` en la parte superior.
Utilice la siguiente secuencia para ordenar un campo de fila por totales generales:
1. Cree la misma tabla dinámica de ejemplo con `region` en el área de filas y `sales` como único campo de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.DESCENDING, 0, null)` para que el campo de datos en el índice `0` clasifique las regiones según sus totales generales.
4. Llame de nuevo a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortByGrandTotal.xlsx`.
Las filas representadas cambian de `West`, `East`, `North` a la jerarquía que se muestra a continuación.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 1; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordenar por una fila o columna seleccionada**
La misma sobrecarga de tres argumentos establece la jerarquía de los elementos según los valores de una columna o fila seleccionada cuando `cellName` indica una celda dentro de esa columna o fila. Cualquier celda de la columna de valores funciona para un campo de fila, ya sea una celda del cuerpo, la celda de total general o la celda del encabezado de columna, porque Aspose.Cells asocia la celda con su columna; lo mismo se aplica a una fila de valores para un campo de columna. Los ejemplos utilizan la celda de total general. Una celda fuera de las columnas de valores, como una celda de etiqueta de fila o una celda fuera del área de la tabla dinámica, provoca la excepción `IllegalArgumentException`.
El ejemplo coloca ahora `quarter` en el área de columnas. La tabla dinámica representada comienza en la celda `E2`, por lo que los encabezados de trimestre están en la fila `3`, las filas de región ocupan las filas `4` a `6` y la fila de total general es la fila `7`. La columna `G` contiene los valores de `Q2`, lo que convierte a `G7` en la celda de total general de la columna `Q2`.
Utilice la siguiente secuencia para ordenar un campo de fila por una columna seleccionada:
1. Cree la tabla dinámica de ejemplo con `region` en el área de filas, `quarter` en el área de columnas y `sales` en el área de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` para clasificar las regiones según los valores de la columna `Q2`.
4. Llame de nuevo a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortBySelectedColumn.xlsx`.
Los valores de `Q2` son `East` con `60`, `North` con `50` y `West` con `20`, por lo que una ordenación descendente produce el siguiente orden.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.StartRow + 2; row < tableRange.EndRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.StartColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo de columna se ordena de la misma manera, salvo que la celda seleccionada identifica una fila. La columna de total general es la columna `H` y la fila `West` es la fila `4`, por lo que `H4` es la celda de total general de la fila `West`. La fila `West` contiene `Q1` con `40` y `Q2` con `20`, por lo que una ordenación descendente por esa fila coloca `Q1` antes que `Q2`.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.StartRow + 1;
for (let col = tableRange.StartColumn + 1; col <= tableRange.EndColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtener la configuración de ordenación automática**
`PivotField.getSortSetting()` devuelve la configuración de ordenación automática actualmente aplicada al campo como un objeto `PivotFieldSortSetting`. Sus métodos indican cómo se ordena el campo:
- `getSortType()` devuelve la dirección de ordenación: `0` para `SortOrder.ASCENDING`, `1` para `SortOrder.DESCENDING` y `2` para `SortOrder.NATURAL`, que mantiene los elementos en su orden de origen. Un campo nuevo devuelve `2`.
- `isSortByLabels()` devuelve `true` cuando los elementos se ordenan por sus rótulos.
- `getSortBy()` devuelve el índice con base en cero del campo de datos cuyos valores determinan la jerarquía de los elementos, o `-1` cuando el campo se ordena por etiquetas.
- `getCell()` devuelve el nombre de la celda que identifica la columna o fila de valores seleccionada, o `null` para las ordenaciones por etiquetas y por totales generales.
- `getLineTypeSortedBy()` devuelve `2` (`PivotLineType.GRAND_TOTAL`) cuando los elementos se clasifican según los totales generales y `0` (`PivotLineType.REGULAR`) cuando se clasifican según una fila o columna seleccionada. Una ordenación por etiquetas también devuelve `2`, por lo que `isSortByLabels()` es el método que distingue los modos.
- `isSimpleSort()` devuelve `true` para un campo nuevo y sigue devolviendo `true` después de aplicar los métodos `sortBy`.
La configuración se almacena con la tabla dinámica y se conserva al guardar y volver a cargar el libro de trabajo.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("region");
worksheet.getCells().get("B1").putValue("quarter");
worksheet.getCells().get("C1").putValue("sales");
worksheet.getCells().get("A2").putValue("West");
worksheet.getCells().get("B2").putValue("Q1");
worksheet.getCells().get("C2").putValue(40);
worksheet.getCells().get("A3").putValue("East");
worksheet.getCells().get("B3").putValue("Q1");
worksheet.getCells().get("C3").putValue(10);
worksheet.getCells().get("A4").putValue("West");
worksheet.getCells().get("B4").putValue("Q2");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("East");
worksheet.getCells().get("B5").putValue("Q2");
worksheet.getCells().get("C5").putValue(60);
worksheet.getCells().get("A6").putValue("North");
worksheet.getCells().get("B6").putValue("Q1");
worksheet.getCells().get("C6").putValue(30);
worksheet.getCells().get("A7").putValue("North");
worksheet.getCells().get("B7").putValue("Q2");
worksheet.getCells().get("C7").putValue(50);
const pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
const setting = regionField.getSortSetting();
console.log(setting.getSortType()); // This prints: 1
console.log(setting.isSortByLabels()); // This prints: false
console.log(setting.getSortBy()); // This prints: 0
console.log(setting.getCell() === null); // This prints: true
console.log(setting.getLineTypeSortedBy()); // This prints: 2
console.log(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook
    .getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting();
console.log(reloadedSetting.getSortType()); // This prints: 1
```

## **Artículos relacionados**
- [Agrupar campos de la tabla dinámica](/cells/es/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/nodejs-java/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/nodejs-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-java" >}}