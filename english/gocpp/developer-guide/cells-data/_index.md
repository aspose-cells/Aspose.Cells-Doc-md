---
title: Manage data of Excel files with Golang via C++
linktitle: Cells Data
type: docs
weight: 110
url: /go-cpp/view-and-edit-excel-data/
description: This article describes how to view and edit data of Excel files with Aspose.Cells library using C++.
keywords: Aspose.Cells C++ Manage data of Excel file, add data to Excel file, get data from excel file, How to Improve Efficiency of adding data, manage cells data, update cells data, get cells data, insert cells data
---

{{% alert color="primary" %}}

In [Accessing Cells of a Worksheet](/cells/go-cpp/accessing-cells-of-a-worksheet/), we discussed basic approaches for accessing cells in a worksheet. This article uses one of those approaches to add different types of data to cells.

{{% /alert %}}

## **How to Add Data to Cells**

Aspose.Cells provides a class, [**Workbook**](https://reference.aspose.com/cells/go-cpp/workbook/), that represents a Microsoft Excel file. The [**Workbook**](https://reference.aspose.com/cells/go-cpp/workbook/) class contains a [**Worksheets**](https://reference.aspose.com/cells/go-cpp/aspose.cells/worksheetcollection/) collection that allows access to each worksheet in the Excel file. A worksheet is represented by the [**Worksheet**](https://reference.aspose.com/cells/go-cpp/worksheet/) class. The [**Worksheet**](https://reference.aspose.com/cells/go-cpp/worksheet/) class provides a [**Cells**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cells/) collection. Each item in the [**Cells**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cells/) collection represents an object of the [**Cell**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cell/) class.

Aspose.Cells allows developers to add data to the cells in worksheets by calling the [**Cell**](https://reference.aspose.com/cells/go-cpp/cell/) class' [**PutValue**](https://reference.aspose.com/cells/go-cpp/cell/putvalue/) method. Aspose.Cells provides overloaded versions of the [**PutValue**](https://reference.aspose.com/cells/go-cpp/cell/putvalue/) method that let developers add different kinds of data to cells. Using these overloaded versions of the [**PutValue**](https://reference.aspose.com/cells/go-cpp/cell/putvalue/) method, it is possible to add a Boolean, string, double, integer, or date/time value to the cell.

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-CellsData.go" >}}

## **How to Improve Efficiency**

If you use the [**PutValue**](https://reference.aspose.com/cells/go-cpp/cell/putvalue_bool/) method to insert a large amount of data into a worksheet, you should add values to the cells first by rows and then by columns. This approach greatly improves the efficiency of your applications.

## **How to Retrieve Data from Cells**

Aspose.Cells provides a class, [**Workbook**](https://reference.aspose.com/cells/go-cpp/workbook/) that represents a Microsoft Excel file. The [**Workbook**](https://reference.aspose.com/cells/go-cpp/workbook/) class contains a [**Worksheets**](https://reference.aspose.com/cells/go-cpp/aspose.cells/worksheetcollection/) collection that allows access to worksheets in the file. A worksheet is represented by the [**Worksheet**](https://reference.aspose.com/cells/go-cpp/worksheet/) class. The [**Worksheet**](https://reference.aspose.com/cells/go-cpp/worksheet/) class provides a [**Cells**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cells/) collection. Each item in the [**Cells**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cells/) collection represents an object of the [**Cell**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cell/) class.

The [**Cell**](https://reference.aspose.com/cells/go-cpp/cell/) class provides several properties that allow developers to retrieve values from the cells according to their data types. These properties include:

- [**StringValue**](https://reference.aspose.com/cells/go-cpp/cell/getstringvalue_cellvalueformatstrategy/): returns the string value of the cell.
- [**DoubleValue**](https://reference.aspose.com/cells/go-cpp/cell/getdoublevalue/): returns the double value of the cell.
- [**BoolValue**](https://reference.aspose.com/cells/go-cpp/cell/getboolvalue/): returns the boolean value of the cell.
- [**DateTimeValue**](https://reference.aspose.com/cells/go-cpp/cell/getdatetimevalue/): returns the date/time value of the cell.
- [**FloatValue**](https://reference.aspose.com/cells/go-cpp/cell/getfloatvalue/): returns the float value of the cell.
- [**IntValue**](https://reference.aspose.com/cells/go-cpp/cell/getintvalue/): returns the integer value of the cell.

When a field is not filled, cells accessed via [**DoubleValue**](https://reference.aspose.com/cells/go-cpp/cell/getdoublevalue/) or [**FloatValue**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cell/getfloatvalue/) **throw** an exception.

The type of data contained in a cell can also be checked by using the [**Cell**](https://reference.aspose.com/cells/go-cpp/cell/) class' [**Type**](https://reference.aspose.com/cells/go-cpp/cell/gettype/) property. In fact, the [**Cell**](https://reference.aspose.com/cells/go-cpp/cell/) class' [**Type**](https://reference.aspose.com/cells/go-cpp/cell/gettype/) property is based on the [**CellValueType**](https://reference.aspose.com/cells/go-cpp/aspose.cells/cellvaluetype/) enumeration whose pre‑defined values are listed below:

| **Cell Value Types** | **Description**                         |
| :------------------- | :-------------------------------------- |
| IsBool               | Specifies that cell value is Boolean.   |
| IsDateTime           | Specifies that cell value is date/time. |
| IsNull               | Represents a blank cell.                |
| IsNumeric            | Specifies that cell value is numeric.   |
| IsString             | Specifies that cell value is a string.  |
| IsUnknown            | Specifies that cell value is unknown.   |

You can also use the above pre‑defined cell value types to compare with the type of data present in each cell.

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-CellsData-1.go" >}}

{{% alert color="primary" %}}

While working on worksheets, users may add different types of data in the cells. These data types may include Boolean, integer, floating point, text, or date/time values. With Aspose.Cells, you can get the appropriate values from the cells according to their data types.

{{% /alert %}}

## **Advanced topics**

- [Accessing Cells of a Worksheet](/cells/go-cpp/accessing-cells-of-a-worksheet/)
- [Convert Text Numeric Data to Number](/cells/go-cpp/convert-text-numeric-data-to-number/)
- [Creating Subtotals](/cells/go-cpp/creating-subtotals/)
- [Data Filtering](/cells/go-cpp/data-filtering/)
- [Data Sorting](/cells/go-cpp/sort-data-of-excel/)
- [Data Validation](/cells/go-cpp/data-validation/)
- [Find or Search Data](/cells/go-cpp/find-or-search-data/)
- [Get Cell String Value with and without Formatting](/cells/go-cpp/get-cell-string-value-with-and-without-formatting/)
- [Adding HTML Rich Text inside the Cell](/cells/go-cpp/adding-html-rich-text-inside-the-cell/)
- [Insert Hyperlinks into Excel or OpenOffice](/cells/go-cpp/insert-hyperlinks-to-excel/)
- [How and Where to Use Enumerators](/cells/go-cpp/how-and-where-to-use-enumerators/)
- [Measure the Width and Height of the Cell Value in Unit of Pixels](/cells/go-cpp/calculate-the-width-and-height-of-the-cell-value-in-unit-of-pixels/)
- [Reading Cell Values in Multiple Threads Simultaneously](/cells/go-cpp/reading-cell-values-in-multiple-threads-simultaneously/)
- [Conversion between cell name and row/column index](/cells/go-cpp/names-and-indices/)
- [Populate Data First by Row then by Column](/cells/go-cpp/populate-data-first-by-row-then-by-column/)
- [Preserve Single Quote Prefix of Cell Value or Range](/cells/go-cpp/preserve-single-quote-prefix-of-cell-value-or-range/)
- [Access and Update the Portions of Rich Text of Cell](/cells/go-cpp/access-and-update-the-portions-of-rich-text-of-cell/)
