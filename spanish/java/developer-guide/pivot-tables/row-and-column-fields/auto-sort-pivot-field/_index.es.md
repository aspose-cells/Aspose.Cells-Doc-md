---
title: Ordenación automática de campos de tabla dinámica
linktitle: Ordenación automática de campos de tabla dinámica
description: Aprenda a ordenar automáticamente un campo de una tabla dinámica de Excel por etiquetas, por los totales generales de un campo de datos o por los valores de una fila o columna seleccionada, y a leer la configuración de ordenación automática con Aspose.Cells for Java.
keywords: Aspose.Cells, Java, tabla dinámica, ordenación automática, PivotField, sortBy, SortOrder, SortSetting, total general, tabla dinámica de Excel
type: docs
weight: 110
url: /es/java/auto-sort-pivot-field/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
De forma predeterminada, un campo de tabla dinámica conserva sus elementos en el orden de origen. Aspose.Cells puede ordenar automáticamente los elementos de un campo de tabla dinámica mediante los métodos `PivotField.sortBy`, que corresponden a las opciones **AutoSort** de una tabla dinámica de Excel:
- `PivotField.sortBy(SortOrder)` ordena los elementos por sus rótulos, lo que corresponde a la ordenación por etiquetas.
- `PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` ordena los elementos según los valores de un campo de datos. Pase `null` como argumento `cellName` para clasificar los elementos según los totales generales, o pase el nombre de una celda dentro de una columna de valores o de una fila de valores para clasificarlos únicamente por esa columna o fila seleccionada.
- `PivotField.getSortSetting()` devuelve la configuración de ordenación automática aplicada al campo como un objeto `PivotFieldSortSetting`.
El argumento `fieldSortedBy` es el índice de base cero del campo de datos cuyos valores se utilizan para clasificar los elementos, por lo que `0` hace referencia al primer campo del área de datos y `1`, al segundo. `SortOrder` ofrece los valores `ASCENDING`, `DESCENDING` y `NATURAL`, donde `NATURAL` mantiene los elementos en su orden de origen.
Después de aplicar una ordenación, llame a `PivotTable.calculateData()` para que el área representada de la tabla dinámica refleje el nuevo orden de los elementos. La colección `PivotField.getPivotItems()` del propio campo mantiene el orden de origen; solo se reordenan las filas y columnas representadas, por lo que los ejemplos siguientes leen las celdas representadas del área de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` y `PivotField.getNonAutoSortDefault()` están en desuso. La sobrecarga `sortBy(SortOrder, int)` de dos argumentos y la sobrecarga `sortBy(SortOrder, int, PivotLineType, String)` de cuatro argumentos también están en desuso. Utilice en su lugar los métodos `sortBy` de uno y tres argumentos junto con `PivotField.getSortSetting()`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que enumera las regiones en el orden de origen resulta difícil de analizar. Ordenar el campo de fila alfabéticamente por etiqueta produce un orden estable y predecible.
- Un informe de ventas se lee mejor cuando los resultados más destacados aparecen primero. Ordenar un campo de fila por los totales generales de un campo de datos en orden descendente mueve el total más alto a la parte superior.
- Cuando una tabla dinámica coloca un campo en el área de columnas, la clasificación más relevante suele corresponder a una sola fila, como las cifras de un único trimestre o región. Ordenar por una fila o columna seleccionada clasifica los elementos según los valores de esa fila o columna específica en lugar de los totales generales.
- Un flujo de trabajo que vuelve a abrir libros de trabajo guardados puede verificar una configuración de ordenación automática existente mediante `PivotField.getSortSetting()` sin volver a aplicar ninguna ordenación.

## **Ordenar por etiqueta**
`PivotField.sortBy(SortOrder)` ordena los elementos de un campo de tabla dinámica por sus rótulos. Cuando se aplica a un campo de fila, las etiquetas de fila aparecen en orden alfabético ascendente después de llamar a `PivotTable.calculateData()`.
Los datos de ejemplo contienen tres regiones en un orden de origen no alfabético: `West`, `East` y `North`. La columna `sales` es el único campo de datos.
Utilice la siguiente secuencia para ordenar un campo de fila por etiqueta:
1. Cree la tabla dinámica de ejemplo con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` y utilice directamente el objeto `PivotTable` devuelto.
2. Agregue `region` al área de filas y `sales` al área de datos.
3. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
4. Llame a `regionField.sortBy(SortOrder.ASCENDING)` en el campo de fila.
5. Vuelva a llamar a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
6. Guarde el libro de trabajo como `outputAutoSortByLabel.xlsx`.
Las filas representadas cambian del orden de origen `West`, `East`, `North` al orden alfabético que se muestra a continuación.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.ASCENDING);
pivotTable.calculateData();
// The rendered row labels follow the sorted captions.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx");
```

{{% alert color="primary" %}}
Si el campo ya tiene una configuración de ordenación automática basada en valores, la llamada `sortBy(SortOrder)` de un argumento solo cambia la dirección de esa configuración; no devuelve el campo a la ordenación por etiquetas. Consulte `PivotField.getSortSetting().getIsSortByLabels()` para confirmar qué modo está activo.
{{% /alert %}}

## **Ordenar por totales generales de un campo de datos**
`PivotField.sortBy(SortOrder sortType, int fieldSortedBy, String cellName)` clasifica los elementos de un campo de tabla dinámica según los valores de un campo de datos en lugar de sus rótulos. Cuando `cellName` es `null`, los elementos se clasifican según los totales generales del campo de datos identificado por `fieldSortedBy`.
Los datos de ejemplo producen los siguientes totales por región: `West` con `60`, `East` con `70` y `North` con `80`. Por lo tanto, una ordenación descendente por totales generales sitúa `North` en la parte superior.
Utilice la siguiente secuencia para ordenar un campo de fila por totales generales:
1. Cree la misma tabla dinámica de ejemplo con `region` en el área de filas y `sales` como único campo de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.DESCENDING, 0, null)` para que el campo de datos en el índice `0` clasifique las regiones según sus totales generales.
4. Vuelva a llamar a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortByGrandTotal.xlsx`.
Las filas representadas cambian de `West`, `East`, `North` a la clasificación que se muestra a continuación.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
// North totals 80, East totals 70, and West totals 60.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 1;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx");
```

## **Ordenar por una fila o columna seleccionada**
La misma sobrecarga de tres argumentos clasifica los elementos según los valores de una columna o fila seleccionada cuando `cellName` nombra una celda dentro de esa columna o fila. Para un campo de fila, sirve cualquier celda de la columna de valores, ya sea una celda del cuerpo, la celda del total general o la celda del encabezado de columna, porque Aspose.Cells resuelve la celda a su columna; lo mismo se aplica a una fila de valores para un campo de columna. Los ejemplos utilizan la celda del total general. Una celda fuera de las columnas de valores, como una celda de etiqueta de fila o una celda fuera del área de la tabla dinámica, genera la excepción `IllegalArgumentException`.
Ahora, el ejemplo coloca `quarter` en el área de columnas. La tabla dinámica representada comienza en la celda `E2`, por lo que los encabezados de trimestre están en la fila `3`, las filas de regiones ocupan las filas `4` a `6` y la fila de total general es la fila `7`. La columna `G` contiene los valores de `Q2`, por lo que `G7` es la celda de total general de la columna `Q2`.
Utilice la siguiente secuencia para ordenar un campo de fila por una columna seleccionada:
1. Cree la tabla dinámica de ejemplo con `region` en el área de filas, `quarter` en el área de columnas y `sales` en el área de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrder.DESCENDING, 0, "G7")` para clasificar las regiones según los valores de la columna `Q2`.
4. Vuelva a llamar a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortBySelectedColumn.xlsx`.
Los valores de `Q2` son `East` con `60`, `North` con `50` y `West` con `20`, por lo que una ordenación descendente produce el orden que se muestra a continuación.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
// G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
regionField.sortBy(SortOrder.DESCENDING, 0, "G7");
pivotTable.calculateData();
// East has 60, North has 50, and West has 20 in the Q2 column.
String labels = "";
for (int row = pivotTable.getTableRange1().StartRow + 2;
     row < pivotTable.getTableRange1().EndRow; row++)
{
    labels += worksheet.getCells().get(row, pivotTable.getTableRange1().StartColumn).getStringValue() + " ";
}
System.out.println(labels.trim()); // This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx");
```

Un campo de columna se ordena de la misma manera, salvo que la celda seleccionada identifica una fila. La columna de total general es la columna `H` y la fila `West` es la fila `4`, por lo que `H4` es la celda de total general de la fila `West`. La fila `West` contiene `Q1` con `40` y `Q2` con `20`, por lo que una ordenación descendente por esa fila coloca `Q1` antes que `Q2`.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.COLUMN, "quarter");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField quarterField = pivotTable.getColumnFields().get(0);
// H4 is the grand-total cell of the West row, so quarters rank by West values.
quarterField.sortBy(SortOrder.DESCENDING, 0, "H4");
pivotTable.calculateData();
// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
String headers = "";
int headerRow = pivotTable.getTableRange1().StartRow + 1;
for (int col = pivotTable.getTableRange1().StartColumn + 1;
     col <= pivotTable.getTableRange1().EndColumn; col++)
{
    headers += worksheet.getCells().get(headerRow, col).getStringValue() + " ";
}
System.out.println(headers.trim()); // This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx");
```

## **Obtener la configuración de ordenación automática**
`PivotField.getSortSetting()` devuelve la configuración de ordenación automática aplicada actualmente al campo como un objeto `PivotFieldSortSetting`. Sus miembros indican cómo ordena el campo:
- `getSortType()` devuelve la dirección `SortOrder`, como `ASCENDING` o `DESCENDING`. Un campo nuevo informa `NATURAL`, que mantiene los elementos en su orden de origen.
- `isSortByLabels()` devuelve `true` cuando los elementos se ordenan por sus rótulos.
- `getSortBy()` devuelve el índice de base cero del campo de datos cuyos valores se utilizan para clasificar los elementos, o `-1` cuando el campo se ordena por etiquetas.
- `getCell()` devuelve el nombre de la celda que identifica la columna o fila de valores seleccionada, o `null` para las ordenaciones por etiquetas y por totales generales.
- `getLineTypeSortedBy()` devuelve `GRAND_TOTAL` cuando los elementos se clasifican por totales generales y `REGULAR` cuando se clasifican por una fila o columna seleccionada. Una ordenación por etiquetas también informa `GRAND_TOTAL`, por lo que `getIsSortByLabels()` es el miembro que permite distinguir los modos.
- `isSimpleSort()` devuelve `true` para un campo nuevo y sigue devolviendo `true` después de aplicar los métodos `sortBy`.
En Java, los métodos de acceso con valores de enumeración devuelven las constantes enteras subyacentes: `SortOrder.ASCENDING` es `0`, `DESCENDING` es `1`, `NATURAL` es `2`, y `PivotLineType.REGULAR` es `0`, `SUBTOTAL` es `1` y `GRAND_TOTAL` es `2`. Los números impresos en el ejemplo siguiente se corresponden con esas constantes.
La configuración se almacena con la tabla dinámica y se conserva al guardar y volver a cargar el libro de trabajo.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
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
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C7", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "region");
pivotTable.addFieldToArea(PivotFieldType.DATA, "sales");
pivotTable.calculateData();
PivotField regionField = pivotTable.getRowFields().get(0);
regionField.sortBy(SortOrder.DESCENDING, 0, null);
pivotTable.calculateData();
PivotFieldSortSetting setting = regionField.getSortSetting();
System.out.println(setting.getSortType()); // This prints: 1
System.out.println(setting.isSortByLabels()); // This prints: false
System.out.println(setting.getSortBy()); // This prints: 0
System.out.println(setting.getCell() == null); // This prints: true
System.out.println(setting.getLineTypeSortedBy()); // This prints: 2
System.out.println(setting.isSimpleSort()); // This prints: true
workbook.save("outputAutoSortSettings.xlsx");
Workbook reloadedWorkbook = new Workbook("outputAutoSortSettings.xlsx");
PivotFieldSortSetting reloadedSetting =
        reloadedWorkbook.getWorksheets().get(0).getPivotTables().get(0).getRowFields().get(0).getSortSetting();
System.out.println(reloadedSetting.getSortType()); // This prints: 1
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/java/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/java/top-10-show-or-filter-in-pivot-table/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="java" >}}