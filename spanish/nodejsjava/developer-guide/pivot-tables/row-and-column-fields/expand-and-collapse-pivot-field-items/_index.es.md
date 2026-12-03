---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos de tabla dinámica en una tabla dinámica de Excel, gestionar los detalles de un campo de tabla dinámica completo y controlar los botones de expansión y contracción con Aspose.Cells for Node.js via Java.
keywords: Aspose.Cells, Node.js via Java, tabla dinámica, expandir, contraer, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tabla dinámica de Excel
type: docs
weight: 100
url: /es/nodejs-java/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una tabla dinámica con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo `category` externo y un campo `product` interno, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para administrar este esquema:
- `PivotItem.setDetailHidden(Boolean)` controla el estado expandido o contraído de un elemento individual de la tabla dinámica.
- `PivotField.showAllDetails()` y `PivotField.hideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.setShowDrill(Boolean)` controla si aparecen los botones de expansión y contracción `+` y `-` en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos distintos. Llamar a `pivotTable.setShowDrill(false)` oculta los botones de expansión y contracción, pero no expande ni contrae ningún elemento de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` y `PivotField.hideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada categoría externa con sus elementos de producto internos debajo.
- Los esquemas de gran tamaño pueden ser difíciles de revisar. Al contraer los elementos seleccionados se obtiene un informe centrado en el resumen, al tiempo que se permite a los usuarios expandir los elementos relevantes cuando sea necesario.
- Aspose.Cells permite controlar los elementos a nivel individual mediante `PivotItem.setDetailHidden(Boolean)`, todos los detalles de un campo mediante `PivotField.showAllDetails()` y `PivotField.hideAllDetails()`, y la visibilidad de los botones de expansión y contracción mediante `PivotTable.setShowDrill(Boolean)`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.setDetailHidden(Boolean)` controla el estado de ocultación de detalles de un elemento individual de la tabla dinámica. Pase `true` para contraer un elemento y ocultar las filas aportadas por el campo de fila interno. Pase `false` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de fila externo y `product` como campo de fila interno. Obtenga el elemento `fruit` mediante el accesor de cadena de `PivotItemCollection`, por ejemplo `field.getPivotItems().get("fruit")`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree la tabla dinámica de ejemplo con `sheet.getPivotTables().add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas primero y `product` al área de filas después. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` `category` de la colección de campos de fila de la tabla dinámica.
4. Llame a `field.getPivotItems().get("fruit").setDetailHidden(true)` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.calculateData()` para actualizar el diseño representado de la tabla dinámica.
6. Llame de nuevo a `field.getPivotItems().get("fruit").isDetailHidden()` y compruebe que su valor sea `true`.
7. Guarde el libro de trabajo con `workbook.save("outputExpandCollapsePivotItem.xlsx")`.
Para expandir más adelante el mismo elemento, llame a `setDetailHidden(false)` en el elemento y llame de nuevo a `pivotTable.calculateData()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Las filas secundarias de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` permanece en `165`.

```javascript
const AsposeCells = require("aspose.cells");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
const cells = worksheet.getCells();
cells.get(0, 0).putValue("category");
cells.get(0, 1).putValue("product");
cells.get(0, 2).putValue("amount");
cells.get(1, 0).putValue("fruit");
cells.get(1, 1).putValue("apple");
cells.get(1, 2).putValue(50);
cells.get(2, 0).putValue("fruit");
cells.get(2, 1).putValue("banana");
cells.get(2, 2).putValue(30);
cells.get(3, 0).putValue("vegetable");
cells.get(3, 1).putValue("carrot");
cells.get(3, 2).putValue(20);
cells.get(4, 0).putValue("vegetable");
cells.get(4, 1).putValue("potato");
cells.get(4, 2).putValue(40);
cells.get(5, 0).putValue("fruit");
cells.get(5, 1).putValue("cherry");
cells.get(5, 2).putValue(25);
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden());
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.hideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.showAllDetails()` expande todos los elementos previamente contraídos de ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo `category` externo para que se vean afectados los detalles del campo `product` interno situados debajo de cada categoría. Llame a `pivotTable.calculateData()` después de cada operación para actualizar el diseño representado.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` `category` de la colección de campos de fila.
3. Llame a `categoryField.hideAllDetails()` sin argumentos.
4. Llame a `pivotTable.calculateData()`.
5. Confirme que solo permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.showAllDetails()` sin argumentos.
7. Llame de nuevo a `pivotTable.calculateData()`.
8. Confirme que se haya restaurado el esquema completo.
9. Guarde el libro de trabajo con `workbook.save("outputExpandCollapsePivotField.xlsx")`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```javascript
const AsposeCells = require("aspose.cells");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const sheet = workbook.getWorksheets().get(0);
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
const pivotTable = sheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
// Every category item is collapsed after hideAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: True
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: True
categoryField.showAllDetails();
pivotTable.calculateData();
// Every category item is expanded again after showAllDetails().
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden()); // This prints: False
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden()); // This prints: False
const outputPath = path.join(".", "outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.getShowDrill()` y `PivotTable.setShowDrill(Boolean)` acceden a una propiedad booleana simple cuyo valor predeterminado es `true`. Corresponde a la opción **Mostrar botones de expansión y contracción** de Excel en las opciones de la tabla dinámica.
Llame a `pivotTable.setShowDrill(false)` para ocultar los botones de expansión y contracción `+` y `-` junto a las etiquetas de fila. La propiedad se almacena en la definición de la tabla dinámica como el atributo `showDrill` y se conserva al guardar y recargar el libro de trabajo.
`getShowDrill()` solo controla la visibilidad de los botones. No cambia qué elementos de la tabla dinámica están expandidos o contraídos. No lo confunda con `getEnableDrilldown()` y `setEnableDrilldown(Boolean)`, que controlan la apertura detallada mediante doble clic en las filas de origen en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que `pivotTable.getShowDrill()` devuelva `true` para la nueva tabla dinámica.
3. Llame a `pivotTable.setShowDrill(false)` sin cambiar la configuración `EnableDrilldown`.
4. Llame a `pivotTable.calculateData()` para actualizar el diseño de la tabla dinámica.
5. Guarde el libro de trabajo con `workbook.save("outputShowDrillButtons.xlsx")`.
6. Reabra el libro de trabajo guardado, inspeccione la primera tabla dinámica de su primera hoja de cálculo y compruebe que `getShowDrill()` devuelva `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de la tabla dinámica conservan su estado de expansión existente. Como la muestra no contrae explícitamente ningún elemento, su esquema expandido predeterminado permanece expandido.

```javascript
const AsposeCells = require("aspose.cells");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.ROW, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.DATA, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.getShowDrill()); // This prints: true
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.getShowDrill()); // This prints: false
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica en la tabla dinámica](/cells/es/nodejs-java/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/nodejs-java/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/nodejs-java/top-10-show-or-filter-in-pivot-table/)
- [Actualizar una tabla dinámica](/cells/es/nodejs-java/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-java" >}}