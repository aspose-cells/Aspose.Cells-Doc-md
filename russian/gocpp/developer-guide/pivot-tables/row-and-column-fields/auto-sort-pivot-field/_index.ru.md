---
title: Автоматическая сортировка поля сводной таблицы
linktitle: Автоматическая сортировка поля сводной таблицы
description: Узнайте, как автоматически сортировать поле сводной таблицы Excel по меткам, по общим итогам поля данных или по значениям выбранной строки или столбца, а также как считывать параметры автоматической сортировки с помощью Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, сводная таблица, автоматическая сортировка, PivotField, SortBy, SortOrder, SortSetting, общий итог, C++, сводная таблица Excel
type: docs
weight: 110
url: /ru/go-cpp/auto-sort-pivot-field/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
По умолчанию элементы поля сводной таблицы сохраняют исходный порядок. Aspose.Cells позволяет автоматически сортировать элементы поля сводной таблицы с помощью методов `PivotField.SortBy`, которые соответствуют параметрам **AutoSort** сводной таблицы Excel:
- `PivotField.SortBy(SortOrder)` сортирует элементы по их подписям, то есть по меткам.
- `PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` сортирует элементы по значениям поля данных. Привязка Go не позволяет передать `null` для `cellName` и отклоняет пустое значение, поэтому необходимо указать имя ячейки в пределах столбца или строки значений, чтобы ранжировать элементы по выбранному столбцу или строке. В примере с общим итогом ниже ранжирование выполняется по ячейке `F6`, которая является ячейкой общего итога столбца данных; такой выбор обеспечивает порядок по общим итогам.
- `PivotField.GetSortSetting()` считывает примененную конфигурацию автоматической сортировки и возвращает ее в виде объекта `PivotFieldSortSetting`.
Аргумент `fieldSortedBy` задает индекс поля данных, по значениям которого ранжируются элементы. Индексация начинается с нуля: `0` соответствует первому полю в области данных, а `1` — второму. `SortOrder` поддерживает значения `SortOrder_Ascending`, `SortOrder_Descending` и `SortOrder_Natural`, при котором элементы сохраняют исходный порядок.
После применения сортировки вызовите `PivotTable.CalculateData()`, чтобы пересчитанная область сводной таблицы отражала новый порядок элементов. Коллекция, возвращаемая методом `GetPivotItems()` поля, сохраняет исходный порядок; изменяется порядок только отображаемых строк и столбцов. Поэтому в примерах ниже считываются отображаемые ячейки области сводной таблицы.

{{% alert color="primary" %}}
Устаревшие члены классической автоматической сортировки (`IsAutoSort`, `IsAscendSort`, `AutoSortField`, `NonAutoSortDefault` и перегрузка `SortBy`, принимающая `PivotLineType`), не представлены в привязке Go. Используйте вместо них `SortBy_SortOrder`, `SortBy_SortOrder_Int_String` и `GetSortSetting()`.
{{% /alert %}}

## **Возможные сценарии использования**
- Сводную таблицу, в которой регионы перечислены в исходном порядке, неудобно просматривать. Сортировка поля строк по меткам в алфавитном порядке обеспечивает стабильный и предсказуемый порядок.
- С отчетом о продажах удобнее работать, когда лидирующие показатели расположены первыми. Сортировка поля строк по общим итогам поля данных по убыванию перемещает наверх регион с наибольшим итогом.
- Если поле размещено в области столбцов сводной таблицы, часто требуется ранжирование только по одной строке, например по показателям отдельного квартала или региона. Сортировка по выбранной строке или столбцу ранжирует элементы по значениям этой конкретной строки или столбца, а не по общим итогам.
- В рабочем процессе, где сохраненные рабочие книги открываются повторно, существующую конфигурацию автоматической сортировки можно проверить с помощью `PivotField.GetSortSetting()` без повторного применения сортировки.

## **Сортировка по меткам**
`PivotField.SortBy(SortOrder)` сортирует элементы поля сводной таблицы по их подписям. Если метод применен к полю строк, после вызова `PivotTable.CalculateData()` метки строк отображаются в алфавитном порядке.
В исходных данных представлены три региона, расположенных в неалфавитном порядке: `West`, `East` и `North`. Столбец `sales` является единственным полем данных.
Используйте следующую последовательность для сортировки поля строк по меткам:
1. Создайте образец сводной таблицы с помощью `worksheet.GetPivotTables().Add("=A1:C7", 1, 4)` и используйте возвращенный объект `PivotTable` напрямую.
2. Добавьте `region` в область строк, а `sales` — в область данных.
3. Один раз вызовите `pivotTable.CalculateData()`, чтобы сформировать тело сводной таблицы.
4. Вызовите `regionField.SortBy_SortOrder(SortOrder_Ascending)` для поля строк.
5. Снова вызовите `pivotTable.CalculateData()` и прочитайте отображаемые метки строк.
6. Сохраните рабочую книгу как `outputAutoSortByLabel.xlsx`.
Порядок отображаемых строк изменяется с `West`, `East`, `North` на `East`, `North`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	worksheet, _ := wss.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder(SortOrder_Ascending)
	pivotTable.CalculateData()
	// The rendered row labels follow the sorted captions.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// East North West is the expected order; see the Go binding note below.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByLabel.xlsx")
}
```

{{% alert color="primary" %}}
Если поле уже имеет конфигурацию автоматической сортировки по значениям, вызов `SortBy_SortOrder` с одним аргументом изменяет только направление этой конфигурации, но не возвращает поле к сортировке по меткам. Чтобы убедиться, какой режим активен, проверьте `PivotField.GetSortSetting().IsSortByLabels()`.
{{% /alert %}}

{{% alert color="warning" %}}
**Примечание о привязке Go (v26.10)**: после применения автоматической сортировки через `SortBy_SortOrder` или `SortBy_SortOrder_Int_String` — сортировки по меткам выше и примеров с `F6`/`G7`/`H4` ниже — подпись первого отображаемого элемента отсортированного поля иногда считывается как некорректное значение вместо метки (это наблюдалось примерно в половине запусков, причем некорректное значение может сохраниться в сохраненной рабочей книге). Порядок элементов, формируемый сортировкой, правильный, а параметры автоматической сортировки не изменяются; искажено только значение одной отображаемой подписи. Поэтому в примерах на этой странице ожидаемый порядок описывается в тексте, а не приводится в виде гарантированного вывода. Если отображаемая подпись выглядит искаженной, повторно запустите пример и откройте сохраненную рабочую книгу.
{{% /alert %}}

## **Сортировка по общим итогам поля данных**
`PivotField.SortBy_SortOrder_Int_String(sortType, fieldSortedBy, cellName)` ранжирует элементы поля сводной таблицы по значениям поля данных, а не по их подписям. Привязка Go не позволяет передать `null` для `cellName` и отклоняет пустое значение с ошибкой `Invalid cell name`, поэтому для ранжирования по общему итогу используется ячейка `F6` — ячейка общего итога столбца данных. Ранжирование регионов по показателям единственного столбца значений дает именно порядок по общим итогам.
В примере итоги по регионам составляют: `West` — `60`, `East` — `70`, `North` — `80`. Следовательно, сортировка по общим итогам по убыванию перемещает `North` наверх.
Используйте следующую последовательность для сортировки поля строк по общим итогам:
1. Создайте тот же образец PivotTable с `region` в области строк и `sales` в качестве единственного поля данных.
2. Один раз вызовите `pivotTable.CalculateData()`, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")`, чтобы ранжировать регионы по общим итогам в столбце `sales`.
4. Снова вызовите `pivotTable.CalculateData()` и прочитайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortByGrandTotal.xlsx`.
Порядок отображаемых строк изменяется с `West`, `East`, `North` на `North`, `East`, `West`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// fieldSortedBy 0 is the first data field. The Go binding cannot pass a
	// null cellName and rejects an empty one, so rank by F6 - the grand-total
	// cell of the sales value column - which produces the grand-total order.
	if err := regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6"); err != nil {
		panic(err)
	}
	pivotTable.CalculateData()
	// The region grand totals are West 60, East 70, and North 80.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	endRow, _ := tableRange.Get_EndRow()
	startColumn, _ := tableRange.Get_StartColumn()
	labels := ""
	for row := startRow + 1; row < endRow; row++ {
		labelCell, _ := cells.Get_Int_Int(row, startColumn)
		label, _ := labelCell.GetStringValue()
		labels += label + " "
	}
	// North East West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	workbook.Save_String("outputAutoSortByGrandTotal.xlsx")
}
```

## **Сортировка по выбранной строке или столбцу**
Та же перегрузка с тремя аргументами ранжирует элементы по значениям одного выбранного столбца или строки, если `cellName` задает ячейку в пределах соответствующего столбца или строки. Для поля строк подходит любая ячейка столбца значений (ячейка тела, ячейка общего итога или ячейка заголовка столбца), поскольку Aspose.Cells определяет столбец, которому принадлежит ячейка. Для поля столбца аналогичным образом используется строка значений. В примерах используется ячейка общего итога. Если `cellName` указывает на ячейку за пределами столбцов значений, например ячейку метки строки или ячейку вне области сводной таблицы, привязка возвращает ошибку выхода за диапазон.
Теперь в примере `quarter` размещено в области столбцов. Сформированная сводная таблица начинается с ячейки `E2`, поэтому заголовки кварталов находятся в строке `3`, строки регионов занимают строки с `4` по `6`, а строка общего итога находится в строке `7`. Столбец `G` содержит значения `Q2`, поэтому `G7` является ячейкой общего итога столбца `Q2`.
Используйте следующую последовательность для сортировки поля строк по выбранному столбцу:
1. Создайте образец PivotTable с `region` в области строк, `quarter` в области столбцов и `sales` в области данных.
2. Один раз вызовите `pivotTable.CalculateData()`, чтобы сформировать тело сводной таблицы.
3. Вызовите `regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")`, чтобы ранжировать регионы по значениям столбца `Q2`.
4. Снова вызовите `pivotTable.CalculateData()` и прочитайте отображаемые метки строк.
5. Сохраните рабочую книгу как `outputAutoSortBySelectedColumn.xlsx`.
Значения `Q2` составляют: `East` — `60`, `North` — `50`, `West` — `20`. Поэтому сортировка по убыванию дает порядок `East`, `North`, `West` (см. примечание о привязке Go выше, касающееся отображаемых подписей).

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	// Create a new workbook and get the first worksheet
	workbook, _ := NewWorkbook()
	wss, _ := workbook.GetWorksheets()
	ws, _ := wss.Get_Int(0)
	// Fill worksheet data
	cells, _ := ws.GetCells()
	c, _ := cells.Get_String("A1")
	c.PutValue_String("region")
	c, _ = cells.Get_String("B1")
	c.PutValue_String("quarter")
	c, _ = cells.Get_String("C1")
	c.PutValue_String("sales")
	c, _ = cells.Get_String("A2")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B2")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C2")
	c.PutValue_Int(40)
	c, _ = cells.Get_String("A3")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B3")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C3")
	c.PutValue_Int(10)
	c, _ = cells.Get_String("A4")
	c.PutValue_String("West")
	c, _ = cells.Get_String("B4")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C4")
	c.PutValue_Int(20)
	c, _ = cells.Get_String("A5")
	c.PutValue_String("East")
	c, _ = cells.Get_String("B5")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C5")
	c.PutValue_Int(60)
	c, _ = cells.Get_String("A6")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B6")
	c.PutValue_String("Q1")
	c, _ = cells.Get_String("C6")
	c.PutValue_Int(30)
	c, _ = cells.Get_String("A7")
	c.PutValue_String("North")
	c, _ = cells.Get_String("B7")
	c.PutValue_String("Q2")
	c, _ = cells.Get_String("C7")
	c.PutValue_Int(50)
	// Add a pivot table
	pivotTables, _ := ws.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	// Add fields to the pivot
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	// Sort the region field by the values in cell G7 (Q2 column grand‑total)
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "G7")
	pivotTable.CalculateData()
	// Read the sorted row labels from the pivot table
	area, _ := pivotTable.GetTableRange1()
	startRow, _ := area.Get_StartRow()
	startCol, _ := area.Get_StartColumn()
	endRow, _ := area.Get_EndRow()
	var labels string
	for r := int(startRow) + 2; r < int(endRow); r++ {
		cell, _ := cells.Get_Int_Int(int32(r), startCol)
		val, _ := cell.GetStringValue()
		labels += val + " "
	}
	// East North West is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(labels))
	// Save the workbook
	workbook.Save_String("outputAutoSortBySelectedColumn.xlsx")
}
```

Поле столбца сортируется аналогично, но в этом случае выбранная ячейка определяет строку. Столбец общего итога — `H`, а строка `West` — `4`, поэтому `H4` является ячейкой общего итога строки `West`. В строке `West` значения `Q1` и `Q2` составляют `40` и `20` соответственно, поэтому сортировка по этой строке по убыванию размещает `Q1` перед `Q2`.

```go
import (
	"fmt"
	"strings"
	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)
func main() {
	workbook, _ := NewWorkbook()
	worksheets, _ := workbook.GetWorksheets()
	worksheet, _ := worksheets.Get_Int(0)
	cells, _ := worksheet.GetCells()
	cell, _ := cells.Get_String("A1")
	cell.PutValue_String("region")
	cell, _ = cells.Get_String("B1")
	cell.PutValue_String("quarter")
	cell, _ = cells.Get_String("C1")
	cell.PutValue_String("sales")
	cell, _ = cells.Get_String("A2")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B2")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C2")
	cell.PutValue_Int(40)
	cell, _ = cells.Get_String("A3")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B3")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C3")
	cell.PutValue_Int(10)
	cell, _ = cells.Get_String("A4")
	cell.PutValue_String("West")
	cell, _ = cells.Get_String("B4")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C4")
	cell.PutValue_Int(20)
	cell, _ = cells.Get_String("A5")
	cell.PutValue_String("East")
	cell, _ = cells.Get_String("B5")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C5")
	cell.PutValue_Int(60)
	cell, _ = cells.Get_String("A6")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B6")
	cell.PutValue_String("Q1")
	cell, _ = cells.Get_String("C6")
	cell.PutValue_Int(30)
	cell, _ = cells.Get_String("A7")
	cell.PutValue_String("North")
	cell, _ = cells.Get_String("B7")
	cell.PutValue_String("Q2")
	cell, _ = cells.Get_String("C7")
	cell.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "quarter")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	columnFields, _ := pivotTable.GetColumnFields()
	quarterField, _ := columnFields.Get_Int(0)
	// H4 is the grand-total cell of the West row, so quarters rank by West values.
	quarterField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "H4")
	pivotTable.CalculateData()
	// West holds Q1 with 40 and Q2 with 20, so Q1 comes first.
	tableRange, _ := pivotTable.GetTableRange1()
	startRow, _ := tableRange.Get_StartRow()
	startColumn, _ := tableRange.Get_StartColumn()
	endColumn, _ := tableRange.Get_EndColumn()
	headerRow := startRow + 1
	var headers strings.Builder
	for col := startColumn + 1; col <= endColumn; col++ {
		headerCell, _ := cells.Get_Int_Int(headerRow, col)
		value, _ := headerCell.GetStringValue()
		headers.WriteString(value)
		headers.WriteString(" ")
	}
	// Q1 Q2 Grand Total is the expected order; see the Go binding note above.
	fmt.Println(strings.TrimSpace(headers.String()))
	workbook.Save_String("outputAutoSortBySelectedRow.xlsx")
}
```

## **Получение параметров автоматической сортировки**
`PivotField.GetSortSetting()` возвращает текущую конфигурацию автоматической сортировки, примененную к полю, в виде объекта `PivotFieldSortSetting`. Соответствующие методы возвращают сведения о том, как выполняется сортировка поля:
- `GetSortType()` возвращает направление сортировки: `0` для `SortOrder_Ascending`, `1` для `SortOrder_Descending` и `2` для `SortOrder_Natural`, при котором элементы сохраняют исходный порядок. Новое поле возвращает `2`.
- `IsSortByLabels()` возвращает `true`, если элементы сортируются по их подписям.
- `GetSortBy()` возвращает индекс поля данных, по значениям которого ранжируются элементы, или `-1`, если поле отсортировано по меткам. Индексация начинается с нуля.
- `GetCell()` возвращает имя ячейки, задающей выбранный столбец или строку значений. В этой версии привязки после сортировки с указанием ячейки он возвращает некорректную строку, поэтому в примере ниже это значение не выводится.
- `GetLineTypeSortedBy()` возвращает `2` (`GrandTotal`), если элементы ранжируются по общим итогам, и `0` (`Regular`), если они ранжируются по выбранной строке или столбцу. Для сортировки по меткам также возвращается `2`, поэтому режимы можно различать с помощью `IsSortByLabels()`.
- `IsSimpleSort()` возвращает `true` для нового поля и после применения методов `SortBy` остается равным `true`.
Конфигурация сохраняется вместе со сводной таблицей и остается после сохранения и повторной загрузки рабочей книги.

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
	a1, _ := cells.Get_String("A1")
	a1.PutValue_String("region")
	b1, _ := cells.Get_String("B1")
	b1.PutValue_String("quarter")
	c1, _ := cells.Get_String("C1")
	c1.PutValue_String("sales")
	a2, _ := cells.Get_String("A2")
	a2.PutValue_String("West")
	b2, _ := cells.Get_String("B2")
	b2.PutValue_String("Q1")
	c2, _ := cells.Get_String("C2")
	c2.PutValue_Int(40)
	a3, _ := cells.Get_String("A3")
	a3.PutValue_String("East")
	b3, _ := cells.Get_String("B3")
	b3.PutValue_String("Q1")
	c3, _ := cells.Get_String("C3")
	c3.PutValue_Int(10)
	a4, _ := cells.Get_String("A4")
	a4.PutValue_String("West")
	b4, _ := cells.Get_String("B4")
	b4.PutValue_String("Q2")
	c4, _ := cells.Get_String("C4")
	c4.PutValue_Int(20)
	a5, _ := cells.Get_String("A5")
	a5.PutValue_String("East")
	b5, _ := cells.Get_String("B5")
	b5.PutValue_String("Q2")
	c5, _ := cells.Get_String("C5")
	c5.PutValue_Int(60)
	a6, _ := cells.Get_String("A6")
	a6.PutValue_String("North")
	b6, _ := cells.Get_String("B6")
	b6.PutValue_String("Q1")
	c6, _ := cells.Get_String("C6")
	c6.PutValue_Int(30)
	a7, _ := cells.Get_String("A7")
	a7.PutValue_String("North")
	b7, _ := cells.Get_String("B7")
	b7.PutValue_String("Q2")
	c7, _ := cells.Get_String("C7")
	c7.PutValue_Int(50)
	pivotTables, _ := worksheet.GetPivotTables()
	pivotTable, _ := pivotTables.Add_String_Int_Int("=A1:C7", 1, 4)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "region")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "sales")
	pivotTable.CalculateData()
	rowFields, _ := pivotTable.GetRowFields()
	regionField, _ := rowFields.Get_Int(0)
	// Go binding alert: a null cellName cannot be passed, so grand-total auto
	// sort is unavailable in this version. Rank by the selected value column instead.
	fmt.Println("Go binding alert: a null cellName cannot be passed, so grand-total auto sort is unavailable in this version; sorting by the selected value column instead.")
	// F6 is in the grand-total row of the sales value column.
	regionField.SortBy_SortOrder_Int_String(SortOrder_Descending, 0, "F6")
	pivotTable.CalculateData()
	setting, _ := regionField.GetSortSetting()
	sortType, _ := setting.GetSortType()
	fmt.Println(int32(sortType)) // This prints: 1
	isSortByLabels, _ := setting.IsSortByLabels()
	fmt.Println(isSortByLabels) // This prints: false
	sortBy, _ := setting.GetSortBy()
	fmt.Println(sortBy) // This prints: 0
	// GetCell is intentionally not printed because it returns a garbage string
	// after a cell-name sort in the Go binding.
	lineTypeSortedBy, _ := setting.GetLineTypeSortedBy()
	fmt.Println(int32(lineTypeSortedBy)) // This prints: 2
	isSimpleSort, _ := setting.IsSimpleSort()
	fmt.Println(isSimpleSort) // This prints: true
	workbook.Save_String("outputAutoSortSettings.xlsx")
	reloadedWorkbook, _ := NewWorkbook_String("outputAutoSortSettings.xlsx")
	reloadedWorksheets, _ := reloadedWorkbook.GetWorksheets()
	reloadedWorksheet, _ := reloadedWorksheets.Get_Int(0)
	reloadedPivotTables, _ := reloadedWorksheet.GetPivotTables()
	reloadedPivotTable, _ := reloadedPivotTables.Get_Int(0)
	reloadedRowFields, _ := reloadedPivotTable.GetRowFields()
	reloadedRegionField, _ := reloadedRowFields.Get_Int(0)
	// The auto sort configuration survives saving and reloading the workbook.
	reloadedSetting, _ := reloadedRegionField.GetSortSetting()
	reloadedSortType, _ := reloadedSetting.GetSortType()
	fmt.Println(int32(reloadedSortType)) // This prints: 1
}
```

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/go-cpp/top-10-show-or-filter-in-pivot-table/)
- [Разворачивание и сворачивание элементов полей сводной таблицы](/cells/ru/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}