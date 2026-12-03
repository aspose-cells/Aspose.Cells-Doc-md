---
title: Ordenación automática de campos de tabla dinámica
linktitle: Ordenación automática de campos de tabla dinámica
description: Aprenda a ordenar automáticamente un campo de tabla dinámica en una tabla dinámica de Excel por etiquetas, por los totales generales de un campo de datos o por los valores de una fila o columna seleccionada, y a leer la configuración de ordenación automática con Aspose.Cells for Node.js mediante C++.
keywords: Aspose.Cells, Node.js mediante C++, tabla dinámica, ordenación automática, PivotField, sortBy, SortOrder, PivotFieldSortSetting, total general, JavaScript, tabla dinámica de Excel
type: docs
weight: 110
url: /es/nodejs-cpp/auto-sort-pivot-field/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
De forma predeterminada, un campo de tabla dinámica conserva sus elementos en el orden de origen. Aspose.Cells puede ordenar automáticamente los elementos de un campo de tabla dinámica mediante los métodos `PivotField.sortBy`, que se corresponden con las opciones **Ordenación automática** de una tabla dinámica de Excel:
- `PivotField.sortBy(SortOrder)` ordena los elementos por sus rótulos, lo que equivale a la ordenación por etiqueta.
- `PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` ordena los elementos por los valores de un campo de datos. Pase `null` como argumento `cellName` para clasificar los elementos por los totales generales, o pase el nombre de una celda dentro de una columna de valores o de una fila de valores para clasificar los elementos únicamente por esa columna o fila seleccionada.
- `PivotField.getSortSetting()` recupera la configuración de ordenación automática aplicada como un objeto `PivotFieldSortSetting`.
El argumento `fieldSortedBy` es el índice basado en cero del campo de datos cuyos valores clasifican los elementos, por lo que `0` hace referencia al primer campo del área de datos y `1` al segundo. `SortOrder` ofrece `Ascending`, `Descending` y `Natural`, donde `Natural` mantiene los elementos en su orden de origen.
Después de aplicar una ordenación, llame a `pivotTable.calculateData()` para que el área representada de la tabla dinámica refleje el nuevo orden de los elementos. La colección `pivotField.getPivotItems()` del propio campo conserva el orden de origen; solo se reordenan las filas y columnas representadas, por lo que los ejemplos siguientes leen las celdas representadas del área de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.isAutoSort`, `PivotField.isAscendSort`, `PivotField.autoSortField` y `PivotField.nonAutoSortDefault` están obsoletos. Las sobrecargas `sortBy(SortOrder, number)` de dos argumentos y `sortBy(SortOrder, number, PivotLineType, string)` de cuatro argumentos también están obsoletas. Utilice en su lugar los métodos `sortBy` de un argumento y de tres argumentos junto con `PivotField.getSortSetting()`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que enumera las regiones en el orden de origen es difícil de analizar. Ordenar alfabéticamente el campo de fila por etiqueta produce un orden estable y predecible.
- Un informe de ventas se lee mejor cuando los resultados más destacados aparecen primero. Ordenar un campo de fila por los totales generales de un campo de datos en orden descendente lleva el total más alto a la parte superior.
- Cuando una tabla dinámica coloca un campo en el área de columnas, la clasificación relevante suele corresponder a una sola fila, como las cifras de un trimestre o una región concretos. Ordenar por una fila o columna seleccionada clasifica los elementos por los valores de esa fila o columna concreta en lugar de por los totales generales.
- Un flujo de trabajo que vuelve a abrir libros de trabajo guardados puede verificar una configuración de ordenación automática existente mediante `PivotField.getSortSetting()` sin volver a aplicar ninguna ordenación.

## **Ordenar por etiqueta**
`PivotField.sortBy(SortOrder)` ordena los elementos de un campo de tabla dinámica por sus rótulos. Al aplicarse a un campo de fila, los rótulos de fila aparecen en orden alfabético ascendente después de llamar a `pivotTable.calculateData()`.
Los datos de ejemplo contienen tres regiones en un orden de origen no alfabético: `West`, `East` y `North`. La columna `sales` es el único campo de datos.
Utilice la siguiente secuencia para ordenar un campo de fila por etiqueta:
1. Cree la tabla dinámica de ejemplo con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `region` al área de filas y `sales` al área de datos.
3. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
4. Llame a `regionField.sortBy(SortOrder.Ascending)` en el campo de fila.
5. Llame de nuevo a `pivotTable.calculateData()` y lea los rótulos de las filas representadas.
6. Guarde el libro de trabajo como `outputAutoSortByLabel.xlsx`.
Las filas representadas cambian del orden de origen `West`, `East`, `North` al orden alfabético que se muestra a continuación.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Ascending);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si el campo ya tiene una configuración de ordenación automática basada en valores, la llamada `sortBy(SortOrder)` de un argumento solo cambia la dirección de esa configuración; no devuelve el campo a la ordenación por etiqueta. Compruebe `PivotField.getSortSetting().getIsSortByLabels()` para confirmar qué modo está activo.
{{% /alert %}}

## **Ordenar por totales generales de un campo de datos**
`PivotField.sortBy(SortOrder sortType, number fieldSortedBy, string cellName)` clasifica los elementos de un campo de tabla dinámica por los valores de un campo de datos en lugar de por sus rótulos. Cuando `cellName` es `null`, los elementos se clasifican por los totales generales del campo de datos identificado por `fieldSortedBy`.
Los datos de ejemplo producen los totales regionales `West` con `60`, `East` con `70` y `North` con `80`. Por lo tanto, una ordenación descendente por totales generales lleva `North` a la parte superior.
Utilice la siguiente secuencia para ordenar un campo de fila por totales generales:
1. Cree la misma tabla dinámica de ejemplo con `region` en el área de filas y `sales` como único campo de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.Descending, 0, null)` para que el campo de datos en el índice `0` clasifique las regiones por sus totales generales.
4. Llame de nuevo a `pivotTable.calculateData()` y lea los rótulos de las filas representadas.
5. Guarde el libro de trabajo como `outputAutoSortByGrandTotal.xlsx`.
Las filas representadas cambian de `West`, `East`, `North` a la clasificación siguiente.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 1; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordenar por una fila o columna seleccionada**
La misma sobrecarga de tres argumentos clasifica los elementos por los valores de una columna o fila seleccionada cuando `cellName` nombra una celda dentro de esa columna o fila. Para un campo de fila, puede utilizar cualquier celda de la columna de valores, ya sea una celda del cuerpo, la celda del total general o la celda del encabezado de columna, porque Aspose.Cells resuelve la celda a su columna; lo mismo se aplica a una fila de valores de un campo de columna. Los ejemplos utilizan la celda del total general. Una celda fuera de las columnas de valores, como una celda de etiqueta de fila o una celda fuera del área de la tabla dinámica, genera un error de índice fuera de rango.
El ejemplo ahora coloca `quarter` en el área de columnas. La tabla dinámica representada comienza en la celda `E2`, por lo que los encabezados de trimestre se encuentran en la fila `3`, las filas de regiones ocupan las filas `4` a `6` y la fila de total general es la fila `7`. La columna `G` contiene los valores de `Q2`, lo que hace que `G7` sea la celda del total general de la columna `Q2`.
Utilice la siguiente secuencia para ordenar un campo de fila por una columna seleccionada:
1. Cree la tabla dinámica de ejemplo con `region` en el área de filas, `quarter` en el área de columnas y `sales` en el área de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.Descending, 0, "G7")` para clasificar las regiones por los valores de la columna `Q2`.
4. Llame de nuevo a `pivotTable.calculateData()` y lea los rótulos de las filas representadas.
5. Guarde el libro de trabajo como `outputAutoSortBySelectedColumn.xlsx`.
Los valores de `Q2` son `East` con `60`, `North` con `50` y `West` con `20`, por lo que una ordenación descendente produce el orden siguiente.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, "G7");
pivotTable.calculateData();
let labels = "";
const tableRange = pivotTable.getTableRange1();
for (let row = tableRange.startRow + 2; row < tableRange.endRow; row++) {
    labels += worksheet.getCells().get(row, tableRange.startColumn).getStringValue() + " ";
}
console.log(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo de columna se ordena de la misma manera, salvo que la celda seleccionada identifica una fila. La columna de total general es la columna `H` y la fila `West` es la fila `4`, por lo que `H4` es la celda del total general de la fila `West`. La fila `West` contiene `Q1` con `40` y `Q2` con `20`, por lo que una ordenación descendente por esa fila coloca `Q1` antes que `Q2`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Column, "quarter");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const quarterField = pivotTable.getColumnFields().get(0);
quarterField.sortBy(AsposeCells.SortOrder.Descending, 0, "H4");
pivotTable.calculateData();
let headers = "";
const tableRange = pivotTable.getTableRange1();
const headerRow = tableRange.startRow + 1;
for (let col = tableRange.startColumn + 1; col <= tableRange.endColumn; col++) {
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
console.log(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtener la configuración de ordenación automática**
La propiedad `sortSetting` de un campo de tabla dinámica (también expuesta como el método `getSortSetting()`) devuelve la configuración de ordenación automática aplicada actualmente al campo como un objeto `PivotFieldSortSetting`. Sus miembros indican cómo se ordena el campo:
- `sortType` devuelve la dirección de ordenación: `0` para `Ascending`, `1` para `Descending` y `2` para `Natural`, que mantiene los elementos en su orden de origen. Un campo nuevo devuelve `2`.
- `isSortByLabels` devuelve `true` cuando los elementos se ordenan por sus rótulos.
- `sortBy` devuelve el índice basado en cero del campo de datos cuyos valores clasifican los elementos, o `-1` cuando el campo se ordena por etiquetas.
- `cell` devuelve el nombre de la celda que identifica la columna o fila de valores seleccionada, o una cadena vacía (`""`) para las ordenaciones por etiquetas y por totales generales, por lo que la comprobación `cell == null` siguiente imprime `false`.
- `lineTypeSortedBy` devuelve `2` (`GrandTotal`) cuando los elementos se clasifican por totales generales y `0` (`Regular`) cuando se clasifican por una fila o columna seleccionada. Una ordenación por etiquetas también devuelve `2`, por lo que `isSortByLabels` es el miembro que distingue los modos.
- `isSimpleSort` devuelve `true` para un campo nuevo y sigue devolviendo `true` después de aplicar los métodos `sortBy`.
La configuración se almacena con la tabla dinámica y se conserva al guardar y volver a cargar el libro de trabajo.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "region");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "sales");
pivotTable.calculateData();
const regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(AsposeCells.SortOrder.Descending, 0, null);
pivotTable.calculateData();
const setting = regionField.sortSetting;
console.log(setting.sortType); // This prints: 1
console.log(setting.isSortByLabels); // This prints: false
console.log(setting.sortBy); // This prints: 0
console.log(setting.cell == null); // This prints: false
console.log(setting.lineTypeSortedBy); // This prints: 2
console.log(setting.isSimpleSort); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputAutoSortSettings.xlsx");
// The auto sort configuration survives saving and reloading the workbook.
const reloadedSetting = reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).sortSetting;
console.log(reloadedSetting.sortType); // This prints: 1
```

## **Artículos relacionados**
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/nodejs-cpp/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/nodejs-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="nodejs-cpp" >}}