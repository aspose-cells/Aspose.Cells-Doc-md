---
title: Ordenación automática de campos de tabla dinámica
linktitle: Ordenación automática de campos de tabla dinámica
description: Aprenda a ordenar automáticamente un campo de tabla dinámica en una tabla dinámica de Excel por etiquetas, por los totales generales de un campo de datos o por los valores de una fila o columna seleccionada, y a leer la configuración de ordenación automática con Aspose.Cells for Python mediante Java.
keywords: Aspose.Cells, Python mediante Java, tabla dinámica, ordenación automática, PivotField, sortBy, SortOrderType, getSortSetting, total general, Python, tabla dinámica de Excel
type: docs
weight: 110
url: /es/python-java/auto-sort-pivot-field/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
De forma predeterminada, un campo de tabla dinámica conserva sus elementos en el orden de origen. Aspose.Cells puede ordenar automáticamente los elementos de un campo de tabla dinámica mediante los métodos `PivotField.sortBy`, que corresponden a las opciones **AutoSort** de un PivotTable de Excel:
- `PivotField.sortBy(SortOrderType)` ordena los elementos por sus rótulos, lo que corresponde a la ordenación por etiquetas.
- `PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` ordena los elementos por los valores de un campo de datos. Pase `None` como argumento `cellName` para clasificar los elementos por totales generales, o pase el nombre de una celda dentro de una columna o fila de valores para clasificarlos únicamente por esa columna o fila seleccionada.
- `PivotField.getSortSetting()` recupera la configuración de ordenación automática aplicada en forma de un objeto `PivotFieldSortSetting`.
El argumento `fieldSortedBy` es el índice que empieza en cero del campo de datos cuyos valores clasifican los elementos, por lo que `0` hace referencia al primer campo del área de datos y `1`, al segundo. `SortOrderType` proporciona `ASCENDING`, `DESCENDING` y `NATURAL`, donde `NATURAL` conserva los elementos en su orden de origen.
Después de aplicar una ordenación, llame a `PivotTable.calculateData()` para que el área representada de PivotTable refleje el nuevo orden de los elementos. La colección `PivotField.getPivotItems()` del propio campo conserva el orden de origen; solo se reordenan las filas y columnas representadas, por lo que los ejemplos siguientes leen las celdas representadas del área de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.isAutoSort()`, `PivotField.isAscendSort()`, `PivotField.getAutoSortField()` y `PivotField.getNonAutoSortDefault()` están en desuso. La sobrecarga `sortBy(SortOrderType, int)` de dos argumentos y la sobrecarga `sortBy(SortOrderType, int, PivotLineType, String)` de cuatro argumentos también están en desuso. Utilice en su lugar los métodos `sortBy` de uno y tres argumentos junto con `PivotField.getSortSetting()`.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una PivotTable que enumera las regiones en el orden de origen resulta difícil de analizar. Ordenar alfabéticamente el campo de fila por etiquetas produce un orden estable y predecible.
- Un informe de ventas se lee mejor cuando los resultados con mayor rendimiento aparecen primero. Ordenar un campo de fila por los totales generales de un campo de datos en orden descendente mueve el total más alto a la parte superior.
- Cuando una PivotTable coloca un campo en el área de columnas, la clasificación de interés suele corresponder a una sola fila, como las cifras de un único trimestre o región. Ordenar por una fila o columna seleccionada clasifica los elementos por los valores de esa fila o columna concreta en lugar de por los totales generales.
- Un flujo de trabajo que vuelve a abrir libros de trabajo guardados puede verificar una configuración de ordenación automática existente mediante `PivotField.getSortSetting()` sin volver a aplicar ninguna ordenación.

## **Ordenar por etiqueta**
`PivotField.sortBy(SortOrderType)` ordena los elementos de un campo de tabla dinámica por sus rótulos. Al aplicarse a un campo de fila, las etiquetas de fila aparecen en orden alfabético ascendente después de llamar a `PivotTable.calculateData()`.
Los datos de ejemplo contienen tres regiones en un orden de origen no alfabético: `West`, `East` y `North`. La columna `sales` es el único campo de datos.
Utilice la siguiente secuencia para ordenar un campo de fila por etiqueta:
1. Cree la PivotTable de ejemplo con `worksheet.getPivotTables().add("=A1:C7", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `region` al área de filas y `sales` al área de datos.
3. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
4. Llame a `regionField.sortBy(SortOrderType.ASCENDING)` en el campo de fila.
5. Vuelva a llamar a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
6. Guarde el libro de trabajo como `outputAutoSortByLabel.xlsx`.
Las filas representadas cambian del orden de origen `West`, `East`, `North` al orden alfabético que se muestra a continuación.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.ASCENDING)
pivot_table.calculateData()
# The rendered row labels follow the sorted captions.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels.append(worksheet.getCells().get(row, table_range.StartColumn).getStringValue())
print(" ".join(labels))  # This prints: East North West
workbook.save("outputAutoSortByLabel.xlsx")
jpype.shutdownJVM()
```

{{% alert color="primary" %}}
Si el campo ya tiene una configuración de ordenación automática basada en valores, la llamada `sortBy(SortOrderType)` de un argumento solo cambia la dirección de esa configuración; no devuelve el campo a la ordenación por etiquetas. Compruebe `PivotField.getSortSetting().isSortByLabels()` para confirmar qué modo está activo.
{{% /alert %}}

## **Ordenar por totales generales de un campo de datos**
`PivotField.sortBy(SortOrderType sortType, int fieldSortedBy, String cellName)` clasifica los elementos de un campo de tabla dinámica por los valores de un campo de datos en lugar de por sus rótulos. Cuando `cellName` es `None`, los elementos se clasifican por los totales generales del campo de datos identificado por `fieldSortedBy`.
Los datos de ejemplo producen los totales regionales `West` con `60`, `East` con `70` y `North` con `80`. Por lo tanto, una ordenación descendente por totales generales mueve `North` a la parte superior.
Utilice la siguiente secuencia para ordenar un campo de fila por totales generales:
1. Cree la misma PivotTable de ejemplo con `region` en el área de filas y `sales` como único campo de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrderType.DESCENDING, 0, None)` para que el campo de datos en el índice `0` clasifique las regiones por sus totales generales.
4. Vuelva a llamar a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortByGrandTotal.xlsx`.
Las filas representadas cambian de `West`, `East`, `North` a la clasificación siguiente.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# fieldSortedBy 0 is the first data field; cellName null ranks by grand totals.
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
# North totals 80, East totals 70, and West totals 60.
labels = ""
table_range = pivot_table.getTableRange1()
for row in range(table_range.StartRow + 1, table_range.EndRow):
    labels += worksheet.getCells().get(row, table_range.StartColumn).getStringValue() + " "
print(labels.strip())  # This prints: North East West
workbook.save("outputAutoSortByGrandTotal.xlsx")
jpype.shutdownJVM()
```

## **Ordenar por una fila o columna seleccionada**
La misma sobrecarga de tres argumentos clasifica los elementos por los valores de una columna o fila seleccionada cuando `cellName` nombra una celda dentro de esa columna o fila. Para un campo de fila, sirve cualquier celda de la columna de valores, ya sea una celda del cuerpo, la celda de total general o la celda del encabezado de columna, porque Aspose.Cells asigna la celda a su columna; lo mismo se aplica a una fila de valores de un campo de columna. Los ejemplos utilizan la celda de total general. Una celda fuera de las columnas de valores, como una celda de etiqueta de fila o una celda fuera del área de la tabla dinámica, genera `IllegalArgumentException`.
El ejemplo ahora coloca `quarter` en el área de columnas. La tabla dinámica representada comienza en la celda `E2`, por lo que los encabezados de trimestre se encuentran en la fila `3`, las filas de regiones ocupan las filas `4` a `6` y la fila de total general es la fila `7`. La columna `G` contiene los valores de `Q2`, por lo que `G7` es la celda de total general de la columna `Q2`.
Utilice la siguiente secuencia para ordenar un campo de fila por una columna seleccionada:
1. Cree la PivotTable de ejemplo con `region` en el área de filas, `quarter` en el área de columnas y `sales` en el área de datos.
2. Llame una vez a `pivotTable.calculateData()` para que exista el cuerpo de la tabla dinámica.
3. Llame a `regionField.sortBy(SortOrderType.DESCENDING, 0, "G7")` para clasificar las regiones por los valores de la columna `Q2`.
4. Vuelva a llamar a `pivotTable.calculateData()` y lea las etiquetas de fila representadas.
5. Guarde el libro de trabajo como `outputAutoSortBySelectedColumn.xlsx`.
Los valores de `Q2` son `East` con `60`, `North` con `50` y `West` con `20`, por lo que una ordenación descendente produce el orden siguiente.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
# G7 is the grand-total cell of the Q2 column, so regions rank by Q2 values.
region_field.sortBy(SortOrder.DESCENDING, 0, "G7")
pivot_table.calculateData()
# East has 60, North has 50, and West has 20 in the Q2 column.
table_range = pivot_table.getTableRange1()
labels = []
for row in range(table_range.StartRow + 2, table_range.EndRow):
    labels.append(
        worksheet.getCells().get(row, table_range.StartColumn).getStringValue()
    )
print(" ".join(labels).strip())  # This prints: East North West
workbook.save("outputAutoSortBySelectedColumn.xlsx")
jpype.shutdownJVM()
```

Un campo de columna se ordena de la misma manera, salvo que la celda seleccionada identifica una fila. La columna de total general es la columna `H` y la fila `West` es la fila `4`, por lo que `H4` es la celda de total general de la fila `West`. La fila `West` contiene `Q1` con `40` y `Q2` con `20`, por lo que una ordenación descendente por esa fila coloca `Q1` antes que `Q2`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat
from asposecells.api import PivotFieldType, SortOrder
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.COLUMN, "quarter")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
quarter_field = pivot_table.getColumnFields().get(0)
# H4 is the grand-total cell of the West row, so quarters rank by West values.
quarter_field.sortBy(SortOrder.DESCENDING, 0, "H4")
pivot_table.calculateData()
# West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
headers = ""
header_row = pivot_table.getTableRange1().StartRow + 1
for col in range(
    pivot_table.getTableRange1().StartColumn + 1,
    pivot_table.getTableRange1().EndColumn + 1,
):
    headers += worksheet.getCells().get(header_row, col).getStringValue() + " "
print(headers.strip())  # This prints: Q1 Q2 Grand Total
workbook.save("outputAutoSortBySelectedRow.xlsx")
jpype.shutdownJVM()
```

## **Obtener la configuración de ordenación automática**
`PivotField.getSortSetting()` devuelve la configuración de ordenación automática aplicada actualmente al campo en forma de un objeto `PivotFieldSortSetting`. Sus miembros indican cómo ordena el campo:
- `getSortType()` devuelve la dirección `SortOrderType`, como `ASCENDING` o `DESCENDING`. Un campo nuevo informa `NATURAL`, que conserva los elementos en su orden de origen.
- `isSortByLabels()` devuelve `True` cuando los elementos se ordenan por sus rótulos.
- `getSortBy()` devuelve el índice que empieza en cero del campo de datos cuyos valores clasifican los elementos, o `-1` cuando el campo se ordena por etiquetas.
- `getCell()` devuelve el nombre de la celda que identifica la columna o fila de valores seleccionada, o `None` para las ordenaciones por etiquetas y por totales generales.
- `getLineTypeSortedBy()` devuelve `PivotLineType.GRAND_TOTAL` cuando los elementos se clasifican por totales generales y `PivotLineType.REGULAR` cuando se clasifican por una fila o columna seleccionada. Una ordenación por etiquetas también informa `PivotLineType.GRAND_TOTAL`, por lo que `isSortByLabels()` es el miembro que permite distinguir los modos.
- `isSimpleSort()` devuelve `True` para un campo nuevo y sigue devolviendo `True` después de aplicar los métodos `sortBy`.
La configuración se almacena con la PivotTable y se conserva al guardar y volver a cargar el libro de trabajo.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook
from asposecells.api import (
    Workbook,
    Worksheet,
    Cells,
    Range,
    SaveFormat,
    PivotFieldType,
    SortOrder,
)
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("region")
worksheet.getCells().get("B1").putValue("quarter")
worksheet.getCells().get("C1").putValue("sales")
worksheet.getCells().get("A2").putValue("West")
worksheet.getCells().get("B2").putValue("Q1")
worksheet.getCells().get("C2").putValue(40.0)
worksheet.getCells().get("A3").putValue("East")
worksheet.getCells().get("B3").putValue("Q1")
worksheet.getCells().get("C3").putValue(10.0)
worksheet.getCells().get("A4").putValue("West")
worksheet.getCells().get("B4").putValue("Q2")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("East")
worksheet.getCells().get("B5").putValue("Q2")
worksheet.getCells().get("C5").putValue(60.0)
worksheet.getCells().get("A6").putValue("North")
worksheet.getCells().get("B6").putValue("Q1")
worksheet.getCells().get("C6").putValue(30.0)
worksheet.getCells().get("A7").putValue("North")
worksheet.getCells().get("B7").putValue("Q2")
worksheet.getCells().get("C7").putValue(50.0)
pivot_table = worksheet.getPivotTables().add("=A1:C7", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "region")
pivot_table.addFieldToArea(PivotFieldType.DATA, "sales")
pivot_table.calculateData()
region_field = pivot_table.getRowFields().get(0)
region_field.sortBy(SortOrder.DESCENDING, 0, None)
pivot_table.calculateData()
setting = region_field.getSortSetting()
print(setting.getSortType())                 # This prints: 1
print(setting.isSortByLabels())              # This prints: False
print(setting.getSortBy())                   # This prints: 0
print(setting.getCell() is None)             # This prints: True
print(setting.getLineTypeSortedBy())         # This prints: 2
print(setting.isSimpleSort())                # This prints: True
workbook.save("outputAutoSortSettings.xlsx")
reloaded_workbook = Workbook("outputAutoSortSettings.xlsx")
# The auto sort configuration survives saving and reloading the workbook.
reloaded_setting = (
    reloaded_workbook.getWorksheets()
    .get(0)
    .getPivotTables()
    .get(0)
    .getRowFields()
    .get(0)
    .getSortSetting()
)
print(reloaded_setting.getSortType())        # This prints: 1
jpype.shutdownJVM()
```

## **Artículos relacionados**
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/python-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/python-java/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/python-java/top-10-show-or-filter-in-pivot-table/)
- [Expandir y contraer elementos de campos de tabla dinámica](/cells/es/python-java/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="python" >}}