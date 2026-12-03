---
title: Разворачивание и сворачивание элементов полей сводной таблицы
linktitle: Разворачивание и сворачивание
description: Узнайте, как развернуть или свернуть элементы полей сводной таблицы Excel, управлять отображением деталей всего поля сводной таблицы и кнопками разворачивания и сворачивания с помощью Aspose.Cells for Go via C++.
keywords: Aspose.Cells, Aspose.Cells for Go via C++, сводная таблица, развернуть, свернуть, PivotItem, PivotField, ShowDrill, IsDetailHidden, C++, сводная таблица Excel
type: docs
weight: 100
url: /ru/go-cpp/expand-and-collapse-pivot-field-items/
ai_search_scope: cells_gocpp
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Введение**
`PivotTable` с несколькими полями в области строк отображает иерархическую структуру. В структуре, содержащей внешнее поле `category` и внутреннее поле `product`, каждый элемент `category` содержит соответствующие элементы `product` под ним.
Aspose.Cells предоставляет три отдельных механизма управления этой структурой:
- `PivotItem.IsDetailHidden` управляет состоянием развёрнутости отдельного элемента поля сводной таблицы.
- `PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()` управляют отображением деталей всех элементов поля.
- `PivotTable.ShowDrill` управляет отображением кнопок разворачивания и сворачивания `+` и `-` в области меток строк.
Состояние элементов и видимость кнопок — независимые аспекты. Если присвоить `ShowDrill` значение `false`, кнопки разворачивания и сворачивания будут скрыты, однако это не приведёт к разворачиванию или сворачиванию элементов сводной таблицы.

{{% alert color="primary" %}}
`PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()` являются методами без параметров, которые необходимо вызывать на требуемом экземпляре `PivotField`.
{{% /alert %}}

## **Возможные сценарии использования**
- `PivotTable`, содержащий два или более полей в области строк, например `category` и `product`, отображает каждый внешний элемент `category` с соответствующими внутренними элементами `product` под ним.
- Большие иерархические структуры могут затруднять просмотр. Сворачивание выбранных элементов позволяет сначала отобразить сводные данные, а при необходимости пользователи могут развернуть соответствующие элементы.
- Aspose.Cells поддерживает управление отдельными элементами через `PivotItem.IsDetailHidden`, всем полем через `PivotField.ShowAllDetails()` и `PivotField.HideAllDetails()`, а также видимость кнопок разворачивания и сворачивания через `PivotTable.ShowDrill`.

## **Разворачивание или сворачивание отдельного элемента сводной таблицы**
`PivotItem.IsDetailHidden` — изменяемое свойство типа `bool`. Установите для него значение `true`, чтобы свернуть элемент и скрыть строки, формируемые внутренним полем строк. Установите значение `false`, чтобы развернуть элемент и снова отобразить эти строки.
В примере внешним полем строк является `category`, а внутренним — `product`. Получите элемент `fruit` через `PivotItemCollection`, например `field.PivotItems["fruit"]`.
Используйте следующую последовательность для управления отдельным элементом:
1. Создайте образец `PivotTable` с помощью `sheet.PivotTables.Add("=A1:C6", 1, 4)` и используйте возвращённый объект `PivotTable` напрямую.
2. Сначала добавьте `category` в область строк, затем `product`. Добавьте `amount` в область данных.
3. Получите объект `PivotField`, соответствующий полю `category`, из коллекции полей строк сводной таблицы.
4. Установите для `field.PivotItems["fruit"].IsDetailHidden` значение `true`, чтобы свернуть только элемент `fruit`.
5. Вызовите `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру сводной таблицы.
6. Снова прочитайте значение `field.PivotItems["fruit"].IsDetailHidden` и убедитесь, что оно равно `true`.
7. Сохраните рабочую книгу как `outputExpandCollapsePivotItem.xlsx`.
Чтобы позднее развернуть тот же элемент, установите для его свойства `IsDetailHidden` значение `false` и снова вызовите `pivotTable.CalculateData()`.
Ожидаемая структура до сворачивания `fruit` имеет следующий вид:
- `fruit` имеет подытог, равный `105`, и отображает `apple` со значением `50`, `banana` со значением `30` и `cherry` со значением `25`.
- `vegetable` имеет подытог, равный `60`, и отображает `carrot` со значением `20` и `potato` со значением `40`.
- `Grand Total` равен `165`.
После сворачивания только `fruit`:
- Дочерние строки `fruit` скрыты, а в строке `fruit` отображается значение `105`.
- `vegetable` остаётся развёрнутым и отображает значение `60`; при этом `carrot` отображает `20`, а `potato` — `40`.
- `Grand Total` остаётся равным `165`.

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

## **Разворачивание или сворачивание всего поля сводной таблицы**
`PivotField.HideAllDetails()` сворачивает все элементы выбранного поля, а `PivotField.ShowAllDetails()` разворачивает все ранее свёрнутые элементы этого поля. Оба метода не принимают аргументов.
Примените операцию к внешнему полю `category`, чтобы она затронула внутренние элементы `product` под каждой категорией. После каждой операции вызывайте `pivotTable.CalculateData()`, чтобы обновить отображаемую структуру.
Используйте следующую последовательность для управления всем полем:
1. Создайте тот же образец `PivotTable`, расположив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Получите `PivotField` `category` из коллекции полей строк.
3. Вызовите `categoryField.HideAllDetails()` без аргументов.
4. Вызовите `pivotTable.CalculateData()`.
5. Убедитесь, что остались только `fruit` со значением `105`, `vegetable` со значением `60` и `Grand Total` со значением `165`.
6. Вызовите `categoryField.ShowAllDetails()` без аргументов.
7. Снова вызовите `pivotTable.CalculateData()`.
8. Убедитесь, что полная иерархическая структура восстановлена.
9. Сохраните рабочую книгу как `outputExpandCollapsePivotField.xlsx`.
Восстановленная структура содержит `fruit` со значением `105`, `apple` со значением `50`, `banana` со значением `30`, `cherry` со значением `25`, `vegetable` со значением `60`, `carrot` со значением `20`, `potato` со значением `40` и `Grand Total` со значением `165`.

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

## **Отображение или скрытие кнопок разворачивания/сворачивания**
`PivotTable.ShowDrill` — простое свойство типа `bool` со значением по умолчанию `true`. Оно соответствует параметру **Показывать кнопки разворачивания/сворачивания** в диалоговом окне «Параметры сводной таблицы» Excel.
Присвойте `ShowDrill` значение `false`, чтобы скрыть кнопки разворачивания и сворачивания `+` и `-` рядом с метками строк. Свойство сохраняется в определении сводной таблицы в виде атрибута `showDrill` и остаётся после сохранения и повторной загрузки рабочей книги.
`ShowDrill` управляет только видимостью кнопок. Оно не определяет, какие элементы сводной таблицы развёрнуты или свёрнуты. Не следует путать его с `EnableDrilldown`, которое управляет детализацией до исходных строк по двойному щелчку, а не отображением средств разворачивания структуры.
Используйте следующую последовательность, чтобы скрыть кнопки и проверить сохранение параметра:
1. Создайте тот же образец `PivotTable`, расположив `category` и `product` в области строк в указанном порядке, а `amount` — в области данных.
2. Убедитесь, что значение `ShowDrill` новой сводной таблицы равно `true`.
3. Установите для `pivotTable.ShowDrill` значение `false`, не изменяя `EnableDrilldown`.
4. Вызовите `pivotTable.CalculateData()`, чтобы обновить структуру сводной таблицы.
5. Сохраните рабочую книгу как `outputShowDrillButtons.xlsx`.
6. Снова откройте сохранённую рабочую книгу, проверьте первую сводную таблицу на первом рабочем листе и убедитесь, что `ShowDrill` остаётся равным `false`.
Кнопки `+` и `-` больше не отображаются рядом с метками строк. Элементы сводной таблицы сохраняют текущее состояние развёрнутости. Поскольку в примере элементы явно не сворачиваются, структура, развёрнутая по умолчанию, остаётся развёрнутой.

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

## **Сопутствующие статьи**
- [Группировка полей сводной таблицы](/cells/ru/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Отображение или фильтрация топ-10 в сводной таблице](/cells/ru/go-cpp/top-10-show-or-filter-in-pivot-table/)

{{< app/cells/assistant language="go" >}}