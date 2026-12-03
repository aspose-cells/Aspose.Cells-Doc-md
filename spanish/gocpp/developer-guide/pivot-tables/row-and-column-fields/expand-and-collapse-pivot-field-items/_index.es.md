---
title: Expandir y contraer elementos de campos de tabla dinámica
linktitle: Expandir y contraer
description: Aprenda a expandir o contraer elementos de campos de tabla dinámica en una tabla dinámica de Excel, gestionar los detalles de un campo de tabla dinámica completo y controlar los botones de expansión y contracción con Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, tabla dinámica, expandir, contraer, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, tabla dinámica de Excel
type: docs
weight: 100
url: /es/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Introducción**
Una tabla dinámica con varios campos en el área de filas muestra un esquema. En un esquema que contiene un campo `category` exterior y un campo `product` interior, cada elemento de categoría contiene debajo los elementos de producto correspondientes.
Aspose.Cells ofrece tres controles independientes para gestionar este esquema:
- `PivotItem.IsDetailHidden` controla el estado expandido o contraído de un elemento individual de tabla dinámica.
- `PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()` controlan los detalles de todos los elementos de un campo.
- `PivotTable.ShowDrill` controla si los botones `+` y `-` de expansión y contracción aparecen en el área de las etiquetas de fila.
El estado de los elementos y la visibilidad de los botones son aspectos distintos. Al definir `ShowDrill` como `false`, los botones de expansión y contracción se ocultan, pero no se expande ni contrae ningún elemento de tabla dinámica.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()` son métodos sin parámetros y deben invocarse en la instancia de `PivotField` prevista.
{{% /alert %}}

## **Posibles escenarios de uso**
- Una tabla dinámica que contiene dos o más campos en el área de filas, como `category` y `product`, muestra cada elemento de categoría exterior con sus elementos de producto interiores debajo.
- Los esquemas grandes pueden resultar difíciles de analizar. Al contraer elementos seleccionados, se obtiene un informe que prioriza el resumen, al tiempo que se permite a los usuarios expandir los elementos pertinentes cuando sea necesario.
- Aspose.Cells permite controlar elementos individuales mediante `PivotItem.IsDetailHidden`, todo el campo mediante `PivotField.ShowAllDetails()` y `PivotField.HideAllDetails()`, y la visibilidad de los botones de expansión y contracción mediante `PivotTable.ShowDrill`.

## **Expandir o contraer un único elemento de tabla dinámica**
`PivotItem.IsDetailHidden` es una propiedad `bool` configurable. Defina su valor en `true` para contraer un elemento y ocultar las filas que aporta el campo de fila interior. Defina su valor en `false` para expandir el elemento y volver a mostrar esas filas.
La estructura de ejemplo utiliza `category` como campo de fila exterior y `product` como campo de fila interior. Obtenga el elemento `fruit` mediante `PivotItemCollection`; por ejemplo, `field.PivotItems["fruit"]`.
Utilice la siguiente secuencia para controlar un elemento individual:
1. Cree la tabla dinámica de ejemplo con `sheet.PivotTables.Add("=A1:C6", 1, 4)` y utilice directamente el `PivotTable` devuelto.
2. Agregue `category` al área de filas en primer lugar y `product` al área de filas en segundo lugar. Agregue `amount` al área de datos.
3. Obtenga el `PivotField` `category` de la colección de campos de fila del `PivotTable`.
4. Defina `field.PivotItems["fruit"].IsDetailHidden` en `true` para contraer únicamente el elemento `fruit`.
5. Llame a `pivotTable.CalculateData()` para actualizar el diseño renderizado de la `PivotTable`.
6. Vuelva a leer `field.PivotItems["fruit"].IsDetailHidden` y compruebe que su valor es `true`.
7. Guarde el libro de trabajo como `outputExpandCollapsePivotItem.xlsx`.
Para expandir más adelante el mismo elemento, defina su propiedad `IsDetailHidden` en `false` y vuelva a llamar a `pivotTable.CalculateData()`.
El diseño esperado antes de contraer `fruit` es:
- `fruit` tiene un subtotal de `105` y muestra `apple` con `50`, `banana` con `30` y `cherry` con `25`.
- `vegetable` tiene un subtotal de `60` y muestra `carrot` con `20` y `potato` con `40`.
- `Grand Total` es `165`.
Después de contraer únicamente `fruit`:
- Las filas hijas de `fruit` están ocultas y la fila `fruit` muestra `105`.
- `vegetable` permanece expandido y muestra `60`; `carrot` muestra `20` y `potato` muestra `40`.
- `Grand Total` sigue siendo `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	fruitItem.SetIsDetailHidden(true)
	pivotTable.CalculateData()
	// The fruit pivot item stays collapsed, so its IsDetailHidden reads true.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	isDetailHidden, _ := fruitItem.IsDetailHidden()
	fmt.Println(isDetailHidden) // This prints: true
	currentDirectory, err := os.Getwd()
	if err != nil {
		panic(err)
	}
	outputPath := filepath.Join(currentDirectory, "outputExpandCollapsePivotItem.xlsx")
	if err := workbook.Save_String(outputPath); err != nil {
		panic(err)
	}
	if _, err := os.Stat(outputPath); err != nil {
		if os.IsNotExist(err) {
			panic("The output workbook was not created.")
		}
		panic(err)
	}
}
```

## **Expandir o contraer un campo de tabla dinámica completo**
`PivotField.HideAllDetails()` contrae todos los elementos del campo seleccionado, mientras que `PivotField.ShowAllDetails()` expande todos los elementos previamente contraídos en ese campo. Ambos métodos no aceptan argumentos.
Aplique la operación al campo exterior `category` para que se vean afectados los detalles interiores de `product` situados debajo de cada categoría. Llame a `pivotTable.CalculateData()` después de cada operación para actualizar el diseño renderizado.
Utilice la siguiente secuencia para controlar un campo completo:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Obtenga el `PivotField` `category` de la colección de campos de fila.
3. Llame a `categoryField.HideAllDetails()` sin argumentos.
4. Llame a `pivotTable.CalculateData()`.
5. Confirme que solo permanezcan `fruit` con `105`, `vegetable` con `60` y `Grand Total` con `165`.
6. Llame a `categoryField.ShowAllDetails()` sin argumentos.
7. Llame de nuevo a `pivotTable.CalculateData()`.
8. Confirme que se restaure el esquema completo.
9. Guarde el libro de trabajo como `outputExpandCollapsePivotField.xlsx`.
La estructura restaurada contiene `fruit` con `105`, `apple` con `50`, `banana` con `30`, `cherry` con `25`, `vegetable` con `60`, `carrot` con `20`, `potato` con `40` y `Grand Total` con `165`.

```go
import (
	"fmt"
	"os"
	"path/filepath"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	sheet, _ := wss.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("category")
	cell, _ = cells.Get_Int_Int(0, 1)
	cell.PutValue_String("product")
	cell, _ = cells.Get_Int_Int(0, 2)
	cell.PutValue_String("amount")
	cell, _ = cells.Get_Int_Int(1, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(1, 1)
	cell.PutValue_String("apple")
	cell, _ = cells.Get_Int_Int(1, 2)
	cell.PutValue_Int(50)
	cell, _ = cells.Get_Int_Int(2, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(2, 1)
	cell.PutValue_String("banana")
	cell, _ = cells.Get_Int_Int(2, 2)
	cell.PutValue_Int(30)
	cell, _ = cells.Get_Int_Int(3, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(3, 1)
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_Int_Int(3, 2)
	cell.PutValue_Int(20)
	cell, _ = cells.Get_Int_Int(4, 0)
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_Int_Int(4, 1)
	cell.PutValue_String("potato")
	cell, _ = cells.Get_Int_Int(4, 2)
	cell.PutValue_Int(40)
	cell, _ = cells.Get_Int_Int(5, 0)
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_Int_Int(5, 1)
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_Int_Int(5, 2)
	cell.PutValue_Int(25)
	pivotTables, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	rowFields, _ := pivotTable.GetRowFields()
	categoryField, _ := rowFields.Get_Int(0)
	categoryField.HideAllDetails()
	pivotTable.CalculateData()
	// Every category item is collapsed after HideAllDetails.
	pivotItems, _ := categoryField.GetPivotItems()
	fruitItem, _ := pivotItems.Get_String("fruit")
	vegetableItem, _ := pivotItems.Get_String("vegetable")
	fruitHidden, _ := fruitItem.IsDetailHidden()
	vegetableHidden, _ := vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: true
	fmt.Println(vegetableHidden) // This prints: true
	categoryField.ShowAllDetails()
	pivotTable.CalculateData()
	// Every category item is expanded again after ShowAllDetails.
	pivotItems, _ = categoryField.GetPivotItems()
	fruitItem, _ = pivotItems.Get_String("fruit")
	vegetableItem, _ = pivotItems.Get_String("vegetable")
	fruitHidden, _ = fruitItem.IsDetailHidden()
	vegetableHidden, _ = vegetableItem.IsDetailHidden()
	fmt.Println(fruitHidden) // This prints: false
	fmt.Println(vegetableHidden) // This prints: false
	currentDir, _ := os.Getwd()
	outputPath := filepath.Join(currentDir, "outputExpandCollapsePivotField.xlsx")
	workbook.Save_String(outputPath)
}
```

## **Mostrar u ocultar los botones de expansión y contracción**
`PivotTable.ShowDrill` es una propiedad `bool` simple cuyo valor predeterminado es `true`. Corresponde a la opción **Mostrar botones de expansión y contracción** de las opciones de tabla dinámica de Excel.
Defina `ShowDrill` en `false` para ocultar los botones de expansión y contracción `+` y `-` junto a las etiquetas de fila. La propiedad se almacena en la definición de `PivotTable` como el atributo `showDrill` y se conserva al guardar y recargar el libro de trabajo.
`ShowDrill` solo controla la visibilidad de los botones. No cambia qué elementos de tabla dinámica están expandidos o contraídos. No lo confunda con `EnableDrilldown`, que controla el acceso mediante doble clic a las filas de origen, en lugar de la visualización de los controles de expansión del esquema.
Utilice la siguiente secuencia para ocultar los botones y comprobar que la configuración se conserva:
1. Cree la misma tabla dinámica de ejemplo, con `category` y `product` en el área de filas en ese orden y `amount` en el área de datos.
2. Confirme que el valor `ShowDrill` de la nueva `PivotTable` es `true`.
3. Defina `pivotTable.ShowDrill` en `false` sin cambiar `EnableDrilldown`.
4. Llame a `pivotTable.CalculateData()` para actualizar el diseño de la `PivotTable`.
5. Guarde el libro de trabajo como `outputShowDrillButtons.xlsx`.
6. Vuelva a abrir el libro de trabajo guardado, inspeccione la primera `PivotTable` de su primera hoja de cálculo y compruebe que `ShowDrill` sigue siendo `false`.
Los botones `+` y `-` ya no aparecen junto a las etiquetas de fila. Los elementos de tabla dinámica conservan su estado de expansión actual. Como el ejemplo no contrae explícitamente ningún elemento, su esquema expandido predeterminado permanece expandido.

```go
import (
	"fmt"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("category")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("product")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("amount")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("apple")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(50)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("banana")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("carrot")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("vegetable")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("potato")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("fruit")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("cherry")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(25)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C6", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "category")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	// A new PivotTable shows the expand/collapse buttons by default.
	showDrill, _ := pivotTable.GetShowDrill()
	fmt.Println(showDrill) // This prints: true
	pivotTable.SetShowDrill(false)
	pivotTable.CalculateData()
	workbook.Save_String("outputShowDrillButtons.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputShowDrillButtons.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	// ShowDrill stays disabled after the workbook is saved and reloaded.
	reloadedShowDrill, _ := reloadedPivotTable.GetShowDrill()
	fmt.Println(reloadedShowDrill) // This prints: false
}
```

## **Artículos relacionados**
- [Agrupar campos de tabla dinámica](/cells/es/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Mostrar o filtrar los 10 principales en una tabla dinámica](/cells/es/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}