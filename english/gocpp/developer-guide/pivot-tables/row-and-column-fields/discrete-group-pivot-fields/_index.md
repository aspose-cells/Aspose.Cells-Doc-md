---
title: Discrete Grouping of Pivot Field Items
description: Learn how to group pivot field items into custom named groups such as fruit and vegetables using DiscreteGroupItem and PivotFieldGroupOptions.SetDiscreteGroupItems in Aspose.Cells for Go via C++.
linktitle: Discrete Grouping
keywords: Aspose.Cells for Go via C++, pivot table, discrete grouping, DiscreteGroupItem, PivotFieldGroupOptions, group pivot items, custom groups, PivotField.Group, Go via C++, Excel pivot table
type: docs
weight: 90
url: /go-cpp/discrete-group-pivot-fields/
---

## **Possible Usage Scenarios**
- Automatic grouping collects items by data type, such as dates into months and quarters or numbers into ranges. Discrete grouping solves the opposite problem, collecting specific, unrelated items into custom named groups, for example products into fruit and vegetables, stores into regions, or accounts into zones. Aspose.Cells provides discrete grouping through the `DiscreteGroupItem` class and the `PivotFieldGroupOptions.SetDiscreteGroupItems` method.
- A `DiscreteGroupItem` is a group name plus the items that belong to it. The items can be identified in two ways, by their names (`NewDiscreteGroupItem_String_stringArray("fruit", []string{"grape", "cherry"})`) or by their zero-based positions in the source data (`NewDiscreteGroupItem_String_int32Array("fruit", []int32{0, 3})`). Both forms produce the same result.
- Discrete grouping is applied to a field in the row or column area of the pivot table by passing the options to `PivotField.Group_PivotFieldGroupOptions(options)`.

## **Group Pivot Field Items by Item Names**
The following example builds a small sales list (product, date and amount), creates a pivot table from it with `product` in the row area, `date` in the column area and `amount` in the data area, then defines two custom groups by item names, fruit (grape, cherry) and vegetables (carrot, potato). The result shows a two-level row layout, the group name as the outer level and the original items nested underneath, so trends can be read per custom group and per item.

```go
package main

import (
	"time"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	wb, _ := NewWorkbook()
	worksheetCollection, _ := wb.GetWorksheets()
	sheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("product")
	cell2, _ := cells.Get_Int_Int(1, 0)
	cell2.PutValue_String("grape")
	cell3, _ := cells.Get_Int_Int(2, 0)
	cell3.PutValue_String("carrot")
	cell4, _ := cells.Get_Int_Int(3, 0)
	cell4.PutValue_String("potato")
	cell5, _ := cells.Get_Int_Int(4, 0)
	cell5.PutValue_String("cherry")
	dateStyle, _ := wb.CreateStyle()
	dateStyle.SetCustom_String("m/d/yyyy")
	cell6, _ := cells.Get_Int_Int(0, 1)
	cell6.PutValue_String("date")
	cell7, _ := cells.Get_Int_Int(1, 1)
	cell7.PutValue_Date(time.Date(2021, time.Month(2), 5, 0, 0, 0, 0, time.UTC))
	cell8, _ := cells.Get_Int_Int(2, 1)
	cell8.PutValue_Date(time.Date(2022, time.Month(3), 8, 0, 0, 0, 0, time.UTC))
	cell9, _ := cells.Get_Int_Int(3, 1)
	cell9.PutValue_Date(time.Date(2023, time.Month(4), 10, 0, 0, 0, 0, time.UTC))
	cell10, _ := cells.Get_Int_Int(4, 1)
	cell10.PutValue_Date(time.Date(2024, time.Month(5), 16, 0, 0, 0, 0, time.UTC))
	for r := 1; r <= 4; r++ {
		cell11, _ := cells.Get_Int_Int(int32(r), 1)
		cell11.SetStyle_Style(dateStyle)
	}
	cell12, _ := cells.Get_Int_Int(0, 2)
	cell12.PutValue_String("amount")
	cell13, _ := cells.Get_Int_Int(1, 2)
	cell13.PutValue_Int(50)
	cell14, _ := cells.Get_Int_Int(2, 2)
	cell14.PutValue_Int(60)
	cell15, _ := cells.Get_Int_Int(3, 2)
	cell15.PutValue_Int(70)
	cell16, _ := cells.Get_Int_Int(4, 2)
	cell16.PutValue_Int(80)
	pivotTableCollection, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=Sheet1!A1:C5", 11, 0)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "date")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.SetPivotTableStyleType(PivotTableStyleType_PivotTableStyleMedium10)
	fruit, _ := NewDiscreteGroupItem_String_stringArray("fruit", []string{"grape", "cherry"})
	vegetable, _ := NewDiscreteGroupItem_String_stringArray("vegetable", []string{"carrot", "potato"})
	groupOptions, _ := NewPivotFieldGroupOptions()
	groupOptions.SetDiscreteGroupItems([]DiscreteGroupItem{*fruit, *vegetable})
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	pivotField, _ := pivotFieldCollection.Get_Int(0)
	pivotField.Group_PivotFieldGroupOptions(groupOptions)
	pivotTable.CalculateData()
	wb.Save_String("outputDiscreteGroupPivotField.xlsx")
}
```

After `CalculateData()` the row area of the pivot table shows fruit (grape 50, cherry 80) and vegetable (carrot 60, potato 70) with the grand total 260, and the column labels keep the four dates (2/5/2021, 3/8/2022, 4/10/2023, 5/16/2024).

## **Group Pivot Field Items by Item Indices**
When the item names are long or localized, the `NewDiscreteGroupItem_String_int32Array` constructor identifies the items by index. The indices are zero-based positions of the items in the order they appear in the source data, not alphabetical order. In the sample data above grape is item 0, carrot is item 1, potato is item 2 and cherry is item 3, so fruit is `{ 0, 3 }` and vegetable is `{ 1, 2 }`. The result is identical to the name-based example.

```go
package main

import (
	"time"

	. "github.com/aspose-cells/aspose-cells-go-cpp/v26"
)

func main() {
	wb, _ := NewWorkbook()
	worksheetCollection, _ := wb.GetWorksheets()
	sheet, _ := worksheetCollection.Get_Int(0)
	cells, _ := sheet.GetCells()
	cell, _ := cells.Get_Int_Int(0, 0)
	cell.PutValue_String("product")
	cell2, _ := cells.Get_Int_Int(1, 0)
	cell2.PutValue_String("grape")
	cell3, _ := cells.Get_Int_Int(2, 0)
	cell3.PutValue_String("carrot")
	cell4, _ := cells.Get_Int_Int(3, 0)
	cell4.PutValue_String("potato")
	cell5, _ := cells.Get_Int_Int(4, 0)
	cell5.PutValue_String("cherry")
	dateStyle, _ := wb.CreateStyle()
	dateStyle.SetCustom_String("m/d/yyyy")
	cell6, _ := cells.Get_Int_Int(0, 1)
	cell6.PutValue_String("date")
	firstDate := time.Date(2021, time.Month(2), 5, 0, 0, 0, 0, time.UTC)
	secondDate := time.Date(2022, time.Month(3), 8, 0, 0, 0, 0, time.UTC)
	thirdDate := time.Date(2023, time.Month(4), 10, 0, 0, 0, 0, time.UTC)
	fourthDate := time.Date(2024, time.Month(5), 16, 0, 0, 0, 0, time.UTC)
	cell7, _ := cells.Get_Int_Int(1, 1)
	cell7.PutValue_Date(firstDate)
	cell8, _ := cells.Get_Int_Int(2, 1)
	cell8.PutValue_Date(secondDate)
	cell9, _ := cells.Get_Int_Int(3, 1)
	cell9.PutValue_Date(thirdDate)
	cell10, _ := cells.Get_Int_Int(4, 1)
	cell10.PutValue_Date(fourthDate)
	for r := 1; r <= 4; r++ {
		cell11, _ := cells.Get_Int_Int(int32(r), 1)
		cell11.SetStyle_Style(dateStyle)
	}
	cell12, _ := cells.Get_Int_Int(0, 2)
	cell12.PutValue_String("amount")
	cell13, _ := cells.Get_Int_Int(1, 2)
	cell13.PutValue_Int(50)
	cell14, _ := cells.Get_Int_Int(2, 2)
	cell14.PutValue_Int(60)
	cell15, _ := cells.Get_Int_Int(3, 2)
	cell15.PutValue_Int(70)
	cell16, _ := cells.Get_Int_Int(4, 2)
	cell16.PutValue_Int(80)
	pivotTableCollection, _ := sheet.GetPivotTables()
	pivotTable, _ := pivotTableCollection.Add_String_Int_Int("=Sheet1!A1:C5", 11, 0)
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Row, "product")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Column, "date")
	pivotTable.AddFieldToArea_PivotFieldType_String(PivotFieldType_Data, "amount")
	pivotTable.SetPivotTableStyleType(PivotTableStyleType_PivotTableStyleMedium10)
	fruit, _ := NewDiscreteGroupItem_String_int32Array("fruit", []int32{0, 3})
	vegetable, _ := NewDiscreteGroupItem_String_int32Array("vegetable", []int32{1, 2})
	groupOptions, _ := NewPivotFieldGroupOptions()
	groupOptions.SetDiscreteGroupItems([]DiscreteGroupItem{*fruit, *vegetable})
	pivotFieldCollection, _ := pivotTable.GetRowFields()
	pivotField, _ := pivotFieldCollection.Get_Int(0)
	pivotField.Group_PivotFieldGroupOptions(groupOptions)
	pivotTable.CalculateData()
	wb.Save_String("outputDiscreteGroupPivotFieldByIndex.xlsx")
}
```

## **Note**

{{% alert color="primary" %}}
- Items that are not assigned to any custom group are not lost. They stay in the pivot table at the same level as the custom groups, each as its own single-item entry. In the example above, defining only the fruit group leaves carrot and potato in the row area as standalone entries next to the fruit group.
- The `PivotFieldGroupOptions.NewPivotField` property controls the layout of discrete grouping. It defaults to true, which adds the grouped field as a new outer field beside the original one, producing the two-level layout shown above (`RowFields` grows to 2). Set it to false to replace the original field instead, the row area then shows a single level containing only the group names with their aggregated values, fruit 130 (50 + 80) and vegetable 130 (60 + 70).
- The name-based and index-based constructors of `DiscreteGroupItem` can be mixed within the same `[]DiscreteGroupItem` collection.
{{% /alert %}}

## **Related Articles**
- [Group Pivot Fields in the Pivot Table](/cells/go-cpp/group-pivot-fields-in-the-pivot-table/)
- [Add Row and Column Fields in Pivot Table](/cells/go-cpp/pivot-table-add-row-and-column-fields/)
- [Filtering Pivot Tables by Label or Value](/cells/go-cpp/filter-by-label-or-value-of-pivot-table/)
- [Apply Style to Pivot Table](/cells/go-cpp/apply-style-to-pivot-table/)
- [Refresh Pivot Table](/cells/go-cpp/refresh-pivot-table/)
- [Expand and Collapse Pivot Field Items](/cells/go-cpp/expand-and-collapse-pivot-field-items/)

{{< app/cells/assistant language="go" >}}