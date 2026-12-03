---
title: Get Max Range In A Worksheet with Golang via C++
linktitle: Get Max Range In A Worksheet
type: docs
weight: 360
url: /go-cpp/get-max-range-in-a-worksheet/
description: This article describes how to get the max range, max data range, and max display range of Excel files with Aspose.Cells for Go via C++ library.
---

{{% alert color="primary" %}}

When reading data from the worksheet, we need to know the maximum area.

When copying all data from a worksheet, we need to know the maximum area.

When exporting a specified area to HTML and PDF, we need to know the maximum area.

Aspose.Cells for Go via C++ contains different ways to find the max range in a worksheet.

{{% /alert %}}

## **Getting max range**

In Aspose.Cells, if the [**Row**](https://reference.aspose.com/cells/go-cpp/row/) and [**Column**](https://reference.aspose.com/cells/go-cpp/aspose.cells/column/) objects are initialized, these rows and columns will be counted towards the maximum area, even if they are empty.

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-GetMaxRange.go" >}}

## **Getting max data range**

In most cases, we only need to obtain the range that contains all the data, even if empty cells outside the range are formatted. Settings related to shapes, tables, and pivot tables are ignored.

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-GetMaxRange-1.go" >}}

## **Getting max display range**

When we export all data from the worksheet to HTML, PDF, or images, we need to obtain an area containing all visible objects, including data, styles, graphics, tables, and pivot tables.
The following code shows how to render the max display range to HTML:

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-GetMaxRange-2.go" >}}
Here is the source Excel file.
