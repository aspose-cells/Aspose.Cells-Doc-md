---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos de tabla dinámica en una tabla dinámica de Excel, gestionar los detalles de un campo de tabla dinámica completo y controlar los botones de expandir/contraer con Aspose.Cells for Python via Java.
keywords: Aspose.Cells, Aspose.Cells for Python via Java, tabla dinámica, expandir, contraer, PivotItem, PivotField, showDrill, isDetailHidden, Python, tabla dinámica de Excel
type: docs
weight: 100
url: /es/python-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una tabla dinámica (`PivotTable`) con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo `category` exterior y un campo `product` interior, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para administrar este esquema:
- `PivotItem.isDetailHidden()` y `PivotItem.setDetailHidden()` controlan el estado expandido o contraído de un elemento individual de la tabla dinámica.
- `PivotField.showAllDetails()` y `PivotField.hideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.getShowDrill()` y `PivotTable.setShowDrill()` controlan si aparecen los botones de expandir/contraer `+` y `-` en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos independientes. Al establecer el valor de los botones de expandir/contraer en `False`, estos se ocultan, pero no se expande ni contrae ningún elemento de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` y `PivotField.hideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un `PivotTable` que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de categoría exterior con sus elementos de producto interiores debajo.
- Los esquemas grandes pueden resultar difíciles de analizar. Al contraer los elementos seleccionados se obtiene un informe que prioriza el resumen, al tiempo que permite a los usuarios expandir los elementos pertinentes cuando sea necesario.
- Aspose.Cells admite el control a nivel de elemento mediante `PivotItem.isDetailHidden()` y `PivotItem.setDetailHidden()`, el control a nivel de campo mediante `PivotField.showAllDetails()` y `PivotField.hideAllDetails()`, y la visibilidad de los botones de expandir/contraer mediante `PivotTable.getShowDrill()` y `PivotTable.setShowDrill()`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.isDetailHidden()` informa si un elemento individual de la tabla dinámica está expandido o contraído, y `PivotItem.setDetailHidden()` actualiza su estado. Pase `True` para contraer un elemento y ocultar las filas aportadas por el campo de fila interior. Pase `False` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de fila exterior y `product` como campo de fila interior. Recupere el elemento `fruit` mediante `PivotItemCollection`; por ejemplo, `field.getPivotItems().get("fruit")`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree el `PivotTable` de ejemplo con `sheet.getPivotTables().add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` correspondiente a `category` de la colección de campos de fila del `PivotTable`.
4. Llame a `field.getPivotItems().get("fruit").setDetailHidden(True)` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.calculateData()` para actualizar la disposición de la tabla dinámica mostrada.
6. Vuelva a llamar a `field.getPivotItems().get("fruit").isDetailHidden()` y compruebe que su valor sea `True`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir el mismo elemento más tarde, llame a `field.getPivotItems().get("fruit").setDetailHidden(False)` y llame de nuevo a `pivotTable.calculateData()`.
La disposición esperada antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Las filas hijas de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` sigue siendo `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get(0, 0).putValue("category")
worksheet.getCells().get(0, 1).putValue("product")
worksheet.getCells().get(0, 2).putValue("amount")
worksheet.getCells().get(1, 0).putValue("fruit")
worksheet.getCells().get(1, 1).putValue("apple")
worksheet.getCells().get(1, 2).putValue(50.0)
worksheet.getCells().get(2, 0).putValue("fruit")
worksheet.getCells().get(2, 1).putValue("banana")
worksheet.getCells().get(2, 2).putValue(30.0)
worksheet.getCells().get(3, 0).putValue("vegetable")
worksheet.getCells().get(3, 1).putValue("carrot")
worksheet.getCells().get(3, 2).putValue(20.0)
worksheet.getCells().get(4, 0).putValue("vegetable")
worksheet.getCells().get(4, 1).putValue("potato")
worksheet.getCells().get(4, 2).putValue(40.0)
worksheet.getCells().get(5, 0).putValue("fruit")
worksheet.getCells().get(5, 1).putValue("cherry")
worksheet.getCells().get(5, 2).putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
pivot_table.calculateData()
category_field = pivot_table.getRowFields().get(0)
fruit_item = category_field.getPivotItems().get("fruit")
fruit_item.setDetailHidden(True)
pivot_table.calculateData()
# The fruit pivot item stays collapsed, so its isDetailHidden() reads True.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx")
workbook.save(output_path)
if not os.path.exists(output_path):
    raise RuntimeError("The output workbook was not created.")
jpype.shutdownJVM()
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.hideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.showAllDetails()` expande todos los elementos contraídos previamente en ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que los detalles interiores de `product` debajo de cada categoría se vean afectados. Llame a `pivotTable.calculateData()` después de cada operación para actualizar la disposición mostrada.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree el mismo `PivotTable` de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` correspondiente a `category` de la colección de campos de fila.
3. Llame a `categoryField.hideAllDetails()` sin argumentos.
4. Llame a `pivotTable.calculateData()`.
5. Confirme que solo permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.showAllDetails()` sin argumentos.
7. Llame de nuevo a `pivotTable.calculateData()`.
8. Confirme que se restaure el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
import os
workbook = Workbook()
sheet = workbook.getWorksheets().get(0)
sheet.getCells().get(0, 0).putValue("category")
sheet.getCells().get(0, 1).putValue("product")
sheet.getCells().get(0, 2).putValue("amount")
sheet.getCells().get(1, 0).putValue("fruit")
sheet.getCells().get(1, 1).putValue("apple")
sheet.getCells().get(1, 2).putValue(50.0)
sheet.getCells().get(2, 0).putValue("fruit")
sheet.getCells().get(2, 1).putValue("banana")
sheet.getCells().get(2, 2).putValue(30.0)
sheet.getCells().get(3, 0).putValue("vegetable")
sheet.getCells().get(3, 1).putValue("carrot")
sheet.getCells().get(3, 2).putValue(20.0)
sheet.getCells().get(4, 0).putValue("vegetable")
sheet.getCells().get(4, 1).putValue("potato")
sheet.getCells().get(4, 2).putValue(40.0)
sheet.getCells().get(5, 0).putValue("fruit")
sheet.getCells().get(5, 1).putValue("cherry")
sheet.getCells().get(5, 2).putValue(25.0)
pivot_table = sheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
category_field = pivot_table.getRowFields().get(0)
category_field.hideAllDetails()
pivot_table.calculateData()
# Every category item is collapsed after HideAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
category_field.showAllDetails()
pivot_table.calculateData()
# Every category item is expanded again after ShowAllDetails.
print(category_field.getPivotItems().get("fruit").isDetailHidden())
print(category_field.getPivotItems().get("vegetable").isDetailHidden())
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
jpype.shutdownJVM()
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable` expone la configuración de los botones de expandir/contraer como un valor booleano simple mediante `getShowDrill()` y `setShowDrill()`, con un valor predeterminado de `True`. Corresponde a la opción **Mostrar botones de expandir/contraer** de las opciones de tabla dinámica en Excel.
Llame a `pivotTable.setShowDrill(False)` para ocultar los botones de expandir/contraer `+` y `-` junto a las etiquetas de fila. La configuración se almacena en la definición del `PivotTable` como el atributo `showDrill` y se conserva al guardar y volver a cargar el libro de trabajo.
La configuración de los botones de expandir/contraer solo controla su visibilidad. No cambia qué elementos de la tabla dinámica están expandidos o contraídos. No la confunda con `PivotTable.getEnableDrilldown()` y `PivotTable.setEnableDrilldown()`, que controlan el desglose mediante doble clic hacia las filas de origen, en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree el mismo `PivotTable` de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que `pivotTable.getShowDrill()` devuelve `True` para el nuevo `PivotTable`.
3. Llame a `pivotTable.setShowDrill(False)` sin cambiar la configuración de desglose expuesta por `getEnableDrilldown()` y `setEnableDrilldown()`.
4. Llame a `pivotTable.calculateData()` para actualizar la disposición de la tabla dinámica.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione el primer `PivotTable` de su primera hoja de cálculo y compruebe que `pivotTable.getShowDrill()` siga devolviendo `False`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de la tabla dinámica conservan su estado actual de expansión. Como el ejemplo no contrae explícitamente ningún elemento, su esquema expandido predeterminado permanece expandido.

```python
import jpype
import asposecells
jpype.startJVM()
from asposecells.api import Workbook, Worksheet, Cells, Range, SaveFormat, PivotFieldType
workbook = Workbook()
worksheet = workbook.getWorksheets().get(0)
worksheet.getCells().get("A1").putValue("category")
worksheet.getCells().get("B1").putValue("product")
worksheet.getCells().get("C1").putValue("amount")
worksheet.getCells().get("A2").putValue("fruit")
worksheet.getCells().get("B2").putValue("apple")
worksheet.getCells().get("C2").putValue(50.0)
worksheet.getCells().get("A3").putValue("fruit")
worksheet.getCells().get("B3").putValue("banana")
worksheet.getCells().get("C3").putValue(30.0)
worksheet.getCells().get("A4").putValue("vegetable")
worksheet.getCells().get("B4").putValue("carrot")
worksheet.getCells().get("C4").putValue(20.0)
worksheet.getCells().get("A5").putValue("vegetable")
worksheet.getCells().get("B5").putValue("potato")
worksheet.getCells().get("C5").putValue(40.0)
worksheet.getCells().get("A6").putValue("fruit")
worksheet.getCells().get("B6").putValue("cherry")
worksheet.getCells().get("C6").putValue(25.0)
pivot_table = worksheet.getPivotTables().add("=A1:C6", 1, 4)
pivot_table.addFieldToArea(PivotFieldType.ROW, "category")
pivot_table.addFieldToArea(PivotFieldType.ROW, "product")
pivot_table.addFieldToArea(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.getShowDrill())  # This prints: True
pivot_table.setShowDrill(False)
pivot_table.calculateData()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.getWorksheets().get(0)
reloaded_pivot_table = reloaded_worksheet.getPivotTables().get(0)
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.getShowDrill())  # This prints: False
jpype.shutdownJVM()
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/python-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/python-java/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/python-java/top-10-show-or-filter-in-pivot-table/)
- [Actualizar la tabla dinámica](/cells/es/python-java/refresh-pivot-table/)

{{< app/cells/assistant language="python" >}}