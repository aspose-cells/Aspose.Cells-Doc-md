---
title: Apply Shading to Alternate Rows and Columns with Conditional Formatting with Golang via C++
linktitle: Apply Shading to Alternate Rows and Columns
description: How to use the Aspose.Cells library in C++ to apply conditional formatting shading for alternating rows and columns. By adjusting these criteria, you have more control over how cells look and appear.
keywords: Aspose.Cells, Conditional Formatting, C++, Alternate Rows, Alternate Columns, Shading
type: docs
weight: 30
url: /go-cpp/apply-shading-to-alternate-rows-and-columns-with-conditional-formatting/
---

{{% alert color="primary" %}}

Aspose.Cells APIs provide the means to add & manipulate conditional formatting rules for the [**Worksheet**](https://reference.aspose.com/cells/go-cpp/worksheet/) object. These rules can be tailored in a number of ways to get the desired formatting based on conditions or rules. This article will demonstrate the use of Aspose.Cells for Go via C++ APIs to apply shading to alternate rows & columns with the help of conditional formatting rules and Excel's built-in functions.

{{% /alert %}}

This article makes use of Excel's built-in functions such as ROW, COLUMN & MOD. Here are some details of these functions for a better understanding of the code snippet provided ahead.

- **ROW()** function returns the row number of a cell reference. If the reference parameter is omitted, it assumes that the reference is the cell address in which the ROW function has been entered.
- **COLUMN()** function returns the column number of a cell reference. If the reference parameter is omitted, it assumes that the reference is the cell address in which the COLUMN function has been entered.
- **MOD()** function returns the remainder after a number is divided by a divisor, where the first parameter to the function is the numeric value whose remainder you wish to find and the second parameter is the number used to divide the number parameter. If the divisor is 0, then it will return the #DIV/0! error.

Let's start writing some code to accomplish this goal with the help of the Aspose.Cells for Go via C++ API.

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-ApplyShadingToAlternateRowsAndColumnsWithConditionalFormatting.go" >}}
The following snapshot shows the resultant spreadsheet loaded in the Excel application.

| ![todo:image_alt_text](apply-shading-to-alternate-rows-and-columns-with-conditional-formatting_1.png) |
| :---------------------------------------------------------------------------------------------------- |

In order to apply the shading to alternate columns, all you have to do is change the formula **=MOD(ROW(),2)=0** to **=MOD(COLUMN(),2)=0**, that is, instead of getting the row index, modify the formula to retrieve the column index.  
The resultant spreadsheet, in this case, will look as follows.

| ![todo:image_alt_text](apply-shading-to-alternate-rows-and-columns-with-conditional-formatting_2.png) |
| :---------------------------------------------------------------------------------------------------- |
