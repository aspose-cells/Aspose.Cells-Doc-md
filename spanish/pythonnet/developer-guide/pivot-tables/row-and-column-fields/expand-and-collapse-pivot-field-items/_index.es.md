---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos dinámicos en una tabla dinámica de Excel, gestionar los detalles de un campo de tabla dinámica completo y controlar los botones de expansión/contracción con Aspose.Cells for Python via .NET.
keywords: Aspose.Cells, Python via .NET, tabla dinámica, expandir, contraer, PivotItem, PivotField, show_drill, is_detail_hidden, Python, tabla dinámica de Excel
type: docs
weight: 100
url: /es/python-net/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Un `PivotTable` con varios campos en el área de filas muestra un esquema jerárquico. En un esquema que contiene un campo exterior `category` y un campo interior `product`, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para administrar este esquema:
- `PivotItem.is_detail_hidden` controla el estado expandido o contraído de un elemento dinámico individual.
- `PivotField.show_all_details()` y `PivotField.hide_all_details()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.show_drill` controla si los botones `+` y `-` de expand/contraer aparecen en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son cuestiones independientes. Al establecer `show_drill` en `false`, se ocultan los botones de expansión/contracción, pero no se expande ni contrae ningún elemento dinámico.

{{% alert color="primary" %}}
`PivotField.show_all_details()` y `PivotField.hide_all_details()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un `PivotTable` que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de categoría exterior con sus elementos de producto interiores debajo.
- Los esquemas grandes pueden resultar difíciles de revisar. Contraer elementos seleccionados produce un informe que prioriza el resumen y, al mismo tiempo, permite a los usuarios expandir los elementos relevantes cuando sea necesario.
- Aspose.Cells admite el control a nivel de elemento mediante `PivotItem.is_detail_hidden`, el control de todo el campo mediante `PivotField.show_all_details()` y `PivotField.hide_all_details()`, y la visibilidad de los botones de expansión/contracción mediante `PivotTable.show_drill`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.is_detail_hidden` es una propiedad booleana que se puede establecer. Establézcala en `true` para contraer un elemento y ocultar las filas aportadas por el campo de fila interior. Establézcala en `false` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de fila exterior y `product` como campo de fila interior. Recupere el elemento `fruit` mediante el indizador de cadenas de `PivotItemCollection`, por ejemplo `field.pivot_items["fruit"]`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree el `PivotTable` de ejemplo con `sheet.pivot_tables.add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` `category` de la colección de campos de fila del `PivotTable`.
4. Establezca `field.pivot_items["fruit"].is_detail_hidden` en `true` para contraer únicamente el elemento `fruit`.
5. Llame a `pivot_table.calculate_data()` para actualizar el diseño mostrado de la `PivotTable`.
6. Vuelva a leer `field.pivot_items["fruit"].is_detail_hidden` y compruebe que su valor es `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir más adelante el mismo elemento, establezca su propiedad `is_detail_hidden` en `false` y llame de nuevo a `pivot_table.calculate_data()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Las filas hijas de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` sigue siendo `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
cells = worksheet.cells
cells.get(0, 0).put_value("category")
cells.get(0, 1).put_value("product")
cells.get(0, 2).put_value("amount")
cells.get(1, 0).put_value("fruit")
cells.get(1, 1).put_value("apple")
cells.get(1, 2).put_value(50)
cells.get(2, 0).put_value("fruit")
cells.get(2, 1).put_value("banana")
cells.get(2, 2).put_value(30)
cells.get(3, 0).put_value("vegetable")
cells.get(3, 1).put_value("carrot")
cells.get(3, 2).put_value(20)
cells.get(4, 0).put_value("vegetable")
cells.get(4, 1).put_value("potato")
cells.get(4, 2).put_value(40)
cells.get(5, 0).put_value("fruit")
cells.get(5, 1).put_value("cherry")
cells.get(5, 2).put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
pivot_table.calculate_data()
category_field = pivot_table.row_fields[0]
fruit_item = category_field.pivot_items.get("fruit")
fruit_item.is_detail_hidden = True
pivot_table.calculate_data()
# The fruit pivot item stays collapsed, so its is_detail_hidden reads True.
print(category_field.pivot_items.get("fruit").is_detail_hidden)
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotItem.xlsx",
)
workbook.save(output_path)
if not os.path.exists(output_path):
    raise Exception("The output workbook was not created.")
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.hide_all_details()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.show_all_details()` expande todos los elementos contraídos previamente en ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que se vean afectados los detalles interiores de `product` que están debajo de cada categoría. Llame a `pivot_table.calculate_data()` después de cada operación para actualizar el diseño mostrado.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree el mismo `PivotTable` de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` `category` de la colección de campos de fila.
3. Llame a `category_field.hide_all_details()` sin argumentos.
4. Llame a `pivot_table.calculate_data()`.
5. Confirme que solo permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `category_field.show_all_details()` sin argumentos.
7. Llame de nuevo a `pivot_table.calculate_data()`.
8. Confirme que se restaure el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
import os
workbook = ac.Workbook()
sheet = workbook.worksheets[0]
sheet.cells.get(0, 0).put_value("category")
sheet.cells.get(0, 1).put_value("product")
sheet.cells.get(0, 2).put_value("amount")
sheet.cells.get(1, 0).put_value("fruit")
sheet.cells.get(1, 1).put_value("apple")
sheet.cells.get(1, 2).put_value(50)
sheet.cells.get(2, 0).put_value("fruit")
sheet.cells.get(2, 1).put_value("banana")
sheet.cells.get(2, 2).put_value(30)
sheet.cells.get(3, 0).put_value("vegetable")
sheet.cells.get(3, 1).put_value("carrot")
sheet.cells.get(3, 2).put_value(20)
sheet.cells.get(4, 0).put_value("vegetable")
sheet.cells.get(4, 1).put_value("potato")
sheet.cells.get(4, 2).put_value(40)
sheet.cells.get(5, 0).put_value("fruit")
sheet.cells.get(5, 1).put_value("cherry")
sheet.cells.get(5, 2).put_value(25)
pivot_table = sheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
category_field = pivot_table.row_fields[0]
category_field.hide_all_details()
pivot_table.calculate_data()
# Every category item is collapsed after HideAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: True
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: True
category_field.show_all_details()
pivot_table.calculate_data()
# Every category item is expanded again after ShowAllDetails.
print(category_field.pivot_items.get("fruit").is_detail_hidden)  # This prints: False
print(category_field.pivot_items.get("vegetable").is_detail_hidden)  # This prints: False
output_path = os.path.join(
    os.getcwd(),
    "outputExpandCollapsePivotField.xlsx")
workbook.save(output_path)
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.show_drill` es una propiedad booleana simple con un valor predeterminado de `true`. Corresponde a la opción **Mostrar botones de expandir/contraer** de Excel en Opciones de tabla dinámica.
Establezca `show_drill` en `false` para ocultar los botones de expansión/contracción `+` y `-` situados junto a las etiquetas de fila. La propiedad se almacena en la definición de la `PivotTable` como el atributo `showDrill` y se conserva al guardar y volver a cargar el libro de trabajo.
`show_drill` solo controla la visibilidad de los botones. No cambia qué elementos dinámicos están expandidos o contraídos. No lo confunda con `enable_drilldown`, que controla la navegación de detalle mediante doble clic hacia las filas de origen, en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree el mismo `PivotTable` de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que el valor `show_drill` del nuevo `PivotTable` sea `true`.
3. Establezca `pivot_table.show_drill` en `false` sin modificar `enable_drilldown`.
4. Llame a `pivot_table.calculate_data()` para actualizar el diseño de la `PivotTable`.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione el primer `PivotTable` de su primera hoja de cálculo y compruebe que `show_drill` sigue siendo `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos dinámicos conservan su estado de expansión actual. Dado que el ejemplo no contrae explícitamente ningún elemento, su esquema expandido predeterminado permanece expandido.

```python
import aspose.cells as ac
from aspose.cells.pivot import PivotFieldType
workbook = ac.Workbook()
worksheet = workbook.worksheets[0]
worksheet.cells.get("A1").put_value("category")
worksheet.cells.get("B1").put_value("product")
worksheet.cells.get("C1").put_value("amount")
worksheet.cells.get("A2").put_value("fruit")
worksheet.cells.get("B2").put_value("apple")
worksheet.cells.get("C2").put_value(50)
worksheet.cells.get("A3").put_value("fruit")
worksheet.cells.get("B3").put_value("banana")
worksheet.cells.get("C3").put_value(30)
worksheet.cells.get("A4").put_value("vegetable")
worksheet.cells.get("B4").put_value("carrot")
worksheet.cells.get("C4").put_value(20)
worksheet.cells.get("A5").put_value("vegetable")
worksheet.cells.get("B5").put_value("potato")
worksheet.cells.get("C5").put_value(40)
worksheet.cells.get("A6").put_value("fruit")
worksheet.cells.get("B6").put_value("cherry")
worksheet.cells.get("C6").put_value(25)
pivot_table = worksheet.pivot_tables.add("=A1:C6", 1, 4)
pivot_table.add_field_to_area(PivotFieldType.ROW, "category")
pivot_table.add_field_to_area(PivotFieldType.ROW, "product")
pivot_table.add_field_to_area(PivotFieldType.DATA, "amount")
# A new PivotTable shows the expand/collapse buttons by default.
print(pivot_table.show_drill)  # This prints: True
pivot_table.show_drill = False
pivot_table.calculate_data()
workbook.save("outputShowDrillButtons.xlsx")
reloaded_workbook = ac.Workbook("outputShowDrillButtons.xlsx")
reloaded_worksheet = reloaded_workbook.worksheets[0]
reloaded_pivot_table = reloaded_worksheet.pivot_tables[0]
# ShowDrill stays disabled after the workbook is saved and reloaded.
print(reloaded_pivot_table.show_drill)  # This prints: False
```

## **Artículos relacionados**
- [Agrupar campos dinámicos en la tabla dinámica](/cells/es/python-net/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/python-net/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/python-net/top-10-show-or-filter-in-pivot-table/)
- [Actualizar una tabla dinámica](/cells/es/python-net/refresh-pivot-table/)

{{< app/cells/assistant language="python-net" >}}