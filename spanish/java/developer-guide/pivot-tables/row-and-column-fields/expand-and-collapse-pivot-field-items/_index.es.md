---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda cómo expandir o contraer elementos de campos de tabla dinámica en una tabla dinámica de Excel, administrar los detalles de todo un campo de tabla dinámica y controlar los botones desplegables de expansión y contracción con Aspose.Cells for Java.
keywords: Aspose.Cells, Java, tabla dinámica, expandir, contraer, PivotItem, PivotField, showDrill, isDetailHidden, tabla dinámica de Excel
type: docs
weight: 100
url: /es/java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una PivotTable con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo `category` exterior y un campo `product` interior, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para administrar este esquema:
- `PivotItem.isDetailHidden()` y `PivotItem.setDetailHidden(boolean)` controlan el estado expandido o contraído de un elemento individual de la tabla dinámica.
- `PivotField.showAllDetails()` y `PivotField.hideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.getShowDrill()` y `PivotTable.setShowDrill(boolean)` controlan si los botones de expansión y contracción `+` y `-` aparecen en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos distintos. Al llamar a `pivotTable.setShowDrill(false)`, se ocultan los botones desplegables, pero no se expande ni se contrae ningún elemento de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` y `PivotField.hideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una PivotTable que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de categoría exterior con sus elementos de producto interiores debajo.
- Los esquemas grandes pueden resultar difíciles de analizar. Al contraer elementos seleccionados, se genera un informe que prioriza el resumen y permite a los usuarios expandir los elementos relevantes cuando sea necesario.
- Aspose.Cells ofrece control a nivel de elemento mediante `PivotItem.isDetailHidden()` y `PivotItem.setDetailHidden(boolean)`, control para todo un campo mediante `PivotField.showAllDetails()` y `PivotField.hideAllDetails()`, y control de la visibilidad de los botones de expansión y contracción mediante `PivotTable.getShowDrill()` y `PivotTable.setShowDrill(boolean)`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.isDetailHidden()` devuelve el estado expandido o contraído del elemento, mientras que `PivotItem.setDetailHidden(boolean)` lo cambia. Establezca el valor en `true` para contraer un elemento y ocultar las filas aportadas por el campo de filas interior. Establézcalo en `false` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de filas exterior y `product` como campo de filas interior. Obtenga el elemento `fruit` mediante el indizador de cadenas de `PivotItemCollection`, por ejemplo, `field.getPivotItems().get("fruit")`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree la tabla dinámica de ejemplo con `sheet.getPivotTables().add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` de `category` a partir de la colección de campos de filas de la PivotTable.
4. Llame a `field.getPivotItems().get("fruit").setDetailHidden(true)` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.calculateData()` para actualizar el diseño visual de la tabla dinámica.
6. Vuelva a leer `field.getPivotItems().get("fruit").isDetailHidden()` y compruebe que su valor es `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir el mismo elemento más tarde, llame a `field.getPivotItems().get("fruit").setDetailHidden(false)` y vuelva a llamar a `pivotTable.calculateData()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Se ocultan las filas hijas de `fruit`, y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`; `carrot` muestra `20` y `potato` muestra `40`.
- `Grand Total` permanece en `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get(0, 0).putValue("category");
worksheet.getCells().get(0, 1).putValue("product");
worksheet.getCells().get(0, 2).putValue("amount");
worksheet.getCells().get(1, 0).putValue("fruit");
worksheet.getCells().get(1, 1).putValue("apple");
worksheet.getCells().get(1, 2).putValue(50);
worksheet.getCells().get(2, 0).putValue("fruit");
worksheet.getCells().get(2, 1).putValue("banana");
worksheet.getCells().get(2, 2).putValue(30);
worksheet.getCells().get(3, 0).putValue("vegetable");
worksheet.getCells().get(3, 1).putValue("carrot");
worksheet.getCells().get(3, 2).putValue(20);
worksheet.getCells().get(4, 0).putValue("vegetable");
worksheet.getCells().get(4, 1).putValue("potato");
worksheet.getCells().get(4, 2).putValue(40);
worksheet.getCells().get(5, 0).putValue("fruit");
worksheet.getCells().get(5, 1).putValue("cherry");
worksheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
pivotTable.calculateData();
PivotField categoryField = pivotTable.getRowFields().get(0);
PivotItem fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
// The fruit pivot item stays collapsed, so its detail-hidden state reads true.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: true
String outputPath = new File(
        new File(System.getProperty("user.dir")),
        "outputExpandCollapsePivotItem.xlsx").getPath();
workbook.save(outputPath);
File outputFile = new File(outputPath);
if (!outputFile.exists())
{
    throw new IllegalStateException("The output workbook was not created.");
}
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.hideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.showAllDetails()` expande todos los elementos previamente contraídos en ese campo. Ninguno de los dos métodos acepta argumentos.
Aplique la operación al campo exterior `category` para que se vean afectados los detalles interiores de `product` situados debajo de cada categoría. Llame a `pivotTable.calculateData()` después de cada operación para actualizar el diseño visual.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` de `category` a partir de la colección de campos de filas.
3. Llame a `categoryField.hideAllDetails()` sin argumentos.
4. Llame a `pivotTable.calculateData()`.
5. Confirme que únicamente permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.showAllDetails()` sin argumentos.
7. Vuelva a llamar a `pivotTable.calculateData()`.
8. Confirme que se restaure el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```java
import com.aspose.cells.*;
import java.io.File;
Workbook workbook = new Workbook();
Worksheet sheet = workbook.getWorksheets().get(0);
sheet.getCells().get(0, 0).putValue("category");
sheet.getCells().get(0, 1).putValue("product");
sheet.getCells().get(0, 2).putValue("amount");
sheet.getCells().get(1, 0).putValue("fruit");
sheet.getCells().get(1, 1).putValue("apple");
sheet.getCells().get(1, 2).putValue(50);
sheet.getCells().get(2, 0).putValue("fruit");
sheet.getCells().get(2, 1).putValue("banana");
sheet.getCells().get(2, 2).putValue(30);
sheet.getCells().get(3, 0).putValue("vegetable");
sheet.getCells().get(3, 1).putValue("carrot");
sheet.getCells().get(3, 2).putValue(20);
sheet.getCells().get(4, 0).putValue("vegetable");
sheet.getCells().get(4, 1).putValue("potato");
sheet.getCells().get(4, 2).putValue(40);
sheet.getCells().get(5, 0).putValue("fruit");
sheet.getCells().get(5, 1).putValue("cherry");
sheet.getCells().get(5, 2).putValue(25);
PivotTable pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
PivotField categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: true
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: true
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails.
System.out.println(categoryField.getPivotItems().get("fruit").isDetailHidden());    // This prints: false
System.out.println(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: false
String outputPath = new File(
    System.getProperty("user.dir"),
    "outputExpandCollapsePivotField.xlsx").getPath();
workbook.save(outputPath);
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.getShowDrill()` devuelve el valor de visibilidad de los botones de expansión y contracción, cuyo valor predeterminado es `true`. Corresponde a la opción de Excel **Mostrar botones de expansión y contracción** de Opciones de tabla dinámica.
Llame a `pivotTable.setShowDrill(false)` para ocultar los botones desplegables `+` y `-` situados junto a las etiquetas de fila. La configuración se almacena en la definición de la PivotTable como el atributo `showDrill` y se conserva al guardar y volver a cargar el libro de trabajo.
La configuración de los botones desplegables solo controla su visibilidad. No modifica qué elementos de la tabla dinámica están expandidos o contraídos. No debe confundirse con `PivotTable.getEnableDrilldown()` y `PivotTable.setEnableDrilldown(boolean)`, que controlan el desplazamiento al detalle mediante doble clic hacia las filas de origen en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Compruebe que `pivotTable.getShowDrill()` devuelve `true` para la nueva PivotTable.
3. Llame a `pivotTable.setShowDrill(false)` sin modificar `pivotTable.getEnableDrilldown()`.
4. Llame a `pivotTable.calculateData()` para actualizar el diseño de la tabla dinámica.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione la primera PivotTable de su primera hoja de cálculo y compruebe que `pivotTable.getShowDrill()` devuelve `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de la tabla dinámica conservan su estado de expansión actual. Como el ejemplo no contrae explícitamente ningún elemento, su esquema expandido predeterminado permanece expandido.

```java
import com.aspose.cells.*;
Workbook workbook = new Workbook();
Worksheet worksheet = workbook.getWorksheets().get(0);
worksheet.getCells().get("A1").putValue("category");
worksheet.getCells().get("B1").putValue("product");
worksheet.getCells().get("C1").putValue("amount");
worksheet.getCells().get("A2").putValue("fruit");
worksheet.getCells().get("B2").putValue("apple");
worksheet.getCells().get("C2").putValue(50);
worksheet.getCells().get("A3").putValue("fruit");
worksheet.getCells().get("B3").putValue("banana");
worksheet.getCells().get("C3").putValue(30);
worksheet.getCells().get("A4").putValue("vegetable");
worksheet.getCells().get("B4").putValue("carrot");
worksheet.getCells().get("C4").putValue(20);
worksheet.getCells().get("A5").putValue("vegetable");
worksheet.getCells().get("B5").putValue("potato");
worksheet.getCells().get("C5").putValue(40);
worksheet.getCells().get("A6").putValue("fruit");
worksheet.getCells().get("B6").putValue("cherry");
worksheet.getCells().get("C6").putValue(25);
PivotTable pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
System.out.println(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
Workbook reloadedWorkbook = new Workbook("outputShowDrillButtons.xlsx");
Worksheet reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
PivotTable reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
System.out.println(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/java/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/java/top-10-show-or-filter-in-pivot-table/)
- [Actualizar una tabla dinámica](/cells/es/java/refresh-pivot-table/)

{{< app/cells/assistant language="java" >}}