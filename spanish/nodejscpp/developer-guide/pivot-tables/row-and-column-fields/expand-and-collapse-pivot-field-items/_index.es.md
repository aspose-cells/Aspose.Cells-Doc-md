---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos de tabla dinámica en una tabla dinámica de Excel, administrar los detalles de un campo de tabla dinámica en su totalidad y controlar los botones de expansión/contracción con Aspose.Cells for Node.js via C++.
keywords: Aspose.Cells, Node.js via C++, tabla dinámica, expandir, contraer, PivotItem, PivotField, showDrill, isDetailHidden, JavaScript, tabla dinámica de Excel
type: docs
weight: 100
url: /es/nodejs-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_nodejscpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Un `PivotTable` con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo `category` exterior y un campo `product` interior, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para administrar este esquema:
- `PivotItem.isDetailHidden` y `PivotItem.setIsDetailHidden(value)` controlan el estado expandido o contraído de un elemento individual de la tabla dinámica.
- `PivotField.showAllDetails()` y `PivotField.hideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.getShowDrill()` y `PivotTable.setShowDrill(value)` controlan si los botones de expansión y contracción `+` y `-` aparecen en el área de etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos distintos. Al llamar a `pivotTable.setShowDrill(false)`, los botones de expansión se ocultan, pero no se expande ni contrae ningún elemento de la tabla dinámica.

{{% alert color="primary" %}}
`PivotField.showAllDetails()` y `PivotField.hideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Un `PivotTable` que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de la categoría exterior con sus elementos de producto interiores debajo.
- Los esquemas de gran tamaño pueden resultar difíciles de analizar. Al contraer elementos seleccionados, se genera un informe que prioriza el resumen, mientras permite a los usuarios expandir los elementos pertinentes cuando sea necesario.
- Aspose.Cells admite el control a nivel de elemento mediante `PivotItem.isDetailHidden` y `PivotItem.setIsDetailHidden(value)`, el control para todo el campo mediante `PivotField.showAllDetails()` y `PivotField.hideAllDetails()`, y el control de la visibilidad de los botones de expansión y contracción mediante `PivotTable.getShowDrill()` y `PivotTable.setShowDrill(value)`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.isDetailHidden` y `PivotItem.setIsDetailHidden(value)` proporcionan acceso al estado expandido o contraído de un elemento individual de la tabla dinámica. Establezca el valor en `true` para contraer un elemento y ocultar las filas aportadas por el campo de filas interior. Establézcalo en `false` para expandir el elemento y volver a mostrar esas filas.
El esquema de ejemplo utiliza `category` como campo de filas exterior y `product` como campo de filas interior. Recupere el elemento `fruit` mediante el accesor de cadenas de `PivotItemCollection`, por ejemplo, `field.getPivotItems().get("fruit")`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree el `PivotTable` de ejemplo con `sheet.getPivotTables().add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` `category` de `pivotTable.getRowFields()`.
4. Llame a `field.getPivotItems().get("fruit").setIsDetailHidden(true)` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.calculateData()` para actualizar la estructura visual mostrada por `PivotTable`.
6. Vuelva a leer `field.getPivotItems().get("fruit").isDetailHidden` y compruebe que su valor sea `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir más tarde el mismo elemento, llame a `field.getPivotItems().get("fruit").setIsDetailHidden(false)` y vuelva a llamar a `pivotTable.calculateData()`.
La disposición esperada antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Las filas hijas de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`, con `carrot` mostrando `20` y `potato` mostrando `40`.
- `Grand Total` sigue siendo `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
const fs = require("fs");
const path = require("path");
const workbook = new AsposeCells.Workbook();
const worksheet = workbook.getWorksheets().get(0);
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
const pivotTable = worksheet.getPivotTables().add("=A1:C6", 1, 4);
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
pivotTable.calculateData();
const categoryField = pivotTable.getRowFields().get(0);
const fruitItem = categoryField.getPivotItems().get("fruit");
fruitItem.setIsDetailHidden(true);
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
const outputPath = path.join(".", "outputExpandCollapsePivotItem.xlsx");
workbook.save(outputPath);
if (!fs.existsSync(outputPath)) {
    throw new Error("The output workbook was not created.");
}
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.hideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.showAllDetails()` expande todos los elementos contraídos previamente en ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que los detalles interiores de `product`, situados debajo de cada categoría, se vean afectados. Llame a `pivotTable.calculateData()` después de cada operación para actualizar la estructura visual.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree el mismo `PivotTable` de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` `category` de `pivotTable.getRowFields()`.
3. Llame a `categoryField.hideAllDetails()` sin argumentos.
4. Llame a `pivotTable.calculateData()`.
5. Confirme que solo permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.showAllDetails()` sin argumentos.
7. Llame a `pivotTable.calculateData()` de nuevo.
8. Confirme que se haya restaurado el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
El esquema restaurado contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
const categoryField = pivotTable.getRowFields().get(0);
categoryField.hideAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
categoryField.showAllDetails();
pivotTable.calculateData();
console.log(categoryField.getPivotItems().get("fruit").isDetailHidden);
console.log(categoryField.getPivotItems().get("vegetable").isDetailHidden);
const outputPath = path.resolve("outputExpandCollapsePivotField.xlsx");
workbook.save(outputPath);
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.getShowDrill()` devuelve un valor booleano, `true` por defecto, y `PivotTable.setShowDrill(value)` cambia su valor. Esta configuración corresponde a la opción **Mostrar botones de expandir/contraer** de Excel, disponible en Opciones de tabla dinámica.
Llame a `pivotTable.setShowDrill(false)` para ocultar los botones de expansión y contracción `+` y `-` junto a las etiquetas de fila. La propiedad se almacena en la definición de `PivotTable` como el atributo `showDrill` y se conserva al guardar y volver a cargar el libro de trabajo.
La configuración para mostrar los botones solo controla su visibilidad. No cambia qué elementos de la tabla dinámica están expandidos o contraídos. No la confunda con `PivotTable.getEnableDrilldown()` ni `PivotTable.setEnableDrilldown(value)`, que controlan la navegación mediante doble clic hacia las filas de origen en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree el mismo `PivotTable` de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que el valor de `pivotTable.getShowDrill()` en la nueva `PivotTable` sea `true`.
3. Llame a `pivotTable.setShowDrill(false)` sin cambiar el valor devuelto por `pivotTable.getEnableDrilldown()`.
4. Llame a `pivotTable.calculateData()` para actualizar la estructura visual de `PivotTable`.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione el primer `PivotTable` de su primera hoja de cálculo y compruebe que `pivotTable.getShowDrill()` siga siendo `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de la tabla dinámica conservan su estado vigente de expansión o contracción. Como el ejemplo no contrae explícitamente ningún elemento, el esquema expandido predeterminado sigue mostrándose expandido.

```javascript
const AsposeCells = require("aspose.cells.node");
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
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "category");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Row, "product");
pivotTable.addFieldToArea(AsposeCells.PivotFieldType.Data, "amount");
// A new PivotTable shows the expand/collapse buttons by default.
console.log(pivotTable.showDrill); // This prints: True
pivotTable.setShowDrill(false);
pivotTable.calculateData();
workbook.save("outputShowDrillButtons.xlsx");
const reloadedWorkbook = new AsposeCells.Workbook("outputShowDrillButtons.xlsx");
const reloadedWorksheet = reloadedWorkbook.getWorksheets().get(0);
const reloadedPivotTable = reloadedWorksheet.getPivotTables().get(0);
// ShowDrill stays disabled after the workbook is saved and reloaded.
console.log(reloadedPivotTable.showDrill); // This prints: False
```

## **Artículos relacionados**
- [Agrupar campos de la tabla dinámica](/cells/es/nodejs-cpp/group-pivot-fields-in-the-pivot-table/)
- [Agrupación discreta de elementos de campos de tabla dinámica](/cells/es/nodejs-cpp/discrete-group-pivot-fields/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/nodejs-cpp/top-10-show-or-filter-in-pivot-table/)
- [Actualizar la tabla dinámica](/cells/es/nodejs-cpp/refresh-pivot-table/)

{{< app/cells/assistant language="nodejs-cpp" >}}