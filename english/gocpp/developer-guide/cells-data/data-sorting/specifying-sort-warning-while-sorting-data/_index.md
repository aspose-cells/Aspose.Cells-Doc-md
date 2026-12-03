---
title: Specifying Sort Warning While Sorting Data with Golang via C++
linktitle: Specifying Sort Warning While Sorting Data
type: docs
weight: 140
url: /go-cpp/specifying-sort-warning-while-sorting-data/
description: Learn how to specify sort warning while sorting data by using the Aspose.Cells for Go via C++ API.
keywords: Add sort warning when sorting data, set sort warning while sorting data, select sort warning when sorting data.
---

## **Possible Usage Scenarios**

Please consider this textual data, i.e., {11, 111, 22}. This textual data is sorted because, in terms of text, 111 comes before 22. But if you want to sort this data not as text but as numbers, it will become {11, 22, 111} because numerically 111 comes after 22. Aspose.Cells provides the [**DataSorter.GetSortAsNumber()**](https://reference.aspose.com/cells/go-cpp/datasorter/getsortasnumber/) property to deal with this issue. Please set this property to **true**, and your textual data will be sorted numerically. The following screenshot shows the sort warning displayed by Microsoft Excel when textual data that looks like numerical data is sorted.

![todo:image_alt_text](specifying-sort-warning-while-sorting-data_1.png)

## **Sample Code**

The following sample code illustrates the usage of [**DataSorter.GetSortAsNumber()**](https://reference.aspose.com/cells/go-cpp/datasorter/getsortasnumber/) property as explained earlier. Please check its [sample Excel file](43352075.xlsx) and [output Excel file](43352076.xlsx) for more help.

{{< gist "aspose-cells-gists" "b414abd53259bbc47d2c3c0fe985395b" "Examples-Go-CPP-SpecifyingSortWarningWhileSortingData.go" >}}
