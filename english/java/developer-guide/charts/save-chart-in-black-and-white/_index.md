---
title: How to Save a Chart in Black-and-White Mode using Aspose.Cells for Java
description: Demonstrates how to render charts and worksheets that contain charts in black-and-white output by using the PageSetup.BlackAndWhite property in Aspose.Cells for Java.
keywords: Aspose.Cells, Java, chart, black-and-white, PageSetup, PDF, PNG, workbook
type: docs
weight: 82
url: /java/save-chart-black-and-white/
---

{{% alert color="primary" %}}
The **BlackAndWhite** option forces the entire printed page, including any charts, to be rendered without colour. Axis tick labels, chart titles, legends and data labels are drawn in black even if their original font colour is red, green or any other colour. This feature is useful for creating greyscale reports, reducing file size, or complying with corporate style guidelines.
{{% /alert %}}

## Introduction
Excel provides a *Print > Black & White* option that removes colour from the printed output. In Aspose.Cells for Java the same effect can be achieved programmatically by setting the **BlackAndWhite** flag on a worksheet's **PageSetup** object. When the workbook is saved to PDF, an image format or back to XLSX, all chart elements are rendered in monochrome.

The article shows:

* A minimal example that loads an existing workbook containing a chart and saves it in black-and-white mode.
* A complete end-to-end example that creates a workbook, adds a chart with coloured number formats, enables black-and-white rendering and saves the result as PDF, PNG and XLSX.
* A brief list of related APIs.

## Minimal example - existing workbook
```java
// Imports ---------------------------------------------------------------
import com.aspose.cells.*;

public class SaveChartBlackAndWhite {
    public static void main(String[] args) throws Exception {
        // Load a workbook that already contains a chart.
        Workbook wb = new Workbook("./Chart.xlsx");

        // Get the first worksheet (zero-based index).
        Worksheet ws = wb.getWorksheets().get(0);

        // Enable black-and-white rendering for the whole sheet.
        ws.getPageSetup().setBlackAndWhite(true);

        // Save as PDF - the chart will be monochrome.
        wb.save("./Chart_BW.pdf", SaveFormat.PDF);

        // The same setting also works when saving back to Excel format.
        wb.save("./Chart_BW.xlsx", SaveFormat.XLSX);
    }
}
```
*The code loads an existing file, switches the page setup to black-and-white and saves the result. All chart text, legends and colours are rendered in black.*

## End-to-end example - create and render a chart
```java
// Imports ---------------------------------------------------------------
import com.aspose.cells.*;

public class BlackAndWhiteChartDemo {
    public static void main(String[] args) throws Exception {

        // -----------------------------------------------------------------
        // 1. Create a new workbook and fill it with sample data.
        // -----------------------------------------------------------------
        Workbook wb = new Workbook();
        Worksheet ws = wb.getWorksheets().get(0);
        Cells cells = ws.getCells();

        // Header row
        cells.get("A1").setValue("Month");
        cells.get("B1").setValue("Sales");
        cells.get("C1").setValue("Profit");

        // Sample data - note the negative profit values.
        String[] months = {"Jan", "Feb", "Mar", "Apr", "May"};
        double[] sales = {15000, 18000, 17000, 20000, 19000};
        double[] profit = {3000, -1200, 2500, -800, 3100};

        for (int i = 0; i < months.length; i++) {
            cells.get(i + 1, 0).setValue(months[i]);   // column A
            cells.get(i + 1, 1).setValue(sales[i]);    // column B
            cells.get(i + 1, 2).setValue(profit[i]);   // column C
        }

        // Apply a coloured number format to the profit column.
        // Negative numbers appear in red by default.
        Style profitStyle = wb.createStyle();
        profitStyle.setCustom("[Red]#,##0;[Black]#,##0"); // red for negative, black for positive
        StyleFlag flag = new StyleFlag();
        flag.setNumberFormat(true);
        cells.createRange("C2:C6").applyStyle(profitStyle, flag);

        // -----------------------------------------------------------------
        // 2. Add a column chart that uses the data range.
        // -----------------------------------------------------------------
        int chartIdx = ws.getCharts().add(ChartType.COLUMN, 7, 0, 25, 8);
        Chart chart = ws.getCharts().get(chartIdx);
        chart.setChartDataRange("A1:C6", true); // first row holds category labels
        chart.getTitle().setText("Monthly Sales & Profit");
        chart.getTitle().setVisible(true);

        // -----------------------------------------------------------------
        // 3. Enable black-and-white rendering for the worksheet.
        // -----------------------------------------------------------------
        ws.getPageSetup().setBlackAndWhite(true);

        // -----------------------------------------------------------------
        // 4. Save as PDF - the chart and all text appear in black.
        // -----------------------------------------------------------------
        wb.save("./BlackWhiteReport.pdf", SaveFormat.PDF);

        // -----------------------------------------------------------------
        // 5. Save as PNG using SheetRender.
        // -----------------------------------------------------------------
        ImageOrPrintOptions imgOpts = new ImageOrPrintOptions();
        imgOpts.setImageType(ImageType.PNG);
        imgOpts.setOnePagePerSheet(true);
        SheetRender renderer = new SheetRender(ws, imgOpts);
        renderer.toImage(0, "./BlackWhiteReport.png"); // first (and only) page

        // -----------------------------------------------------------------
        // 6. Save the workbook back to XLSX - the chart will retain the
        //    black-and-white flag and appear monochrome in Excel's print
        //    preview.
        // -----------------------------------------------------------------
        wb.save("./BlackWhiteReport.xlsx", SaveFormat.XLSX);
    }
}
```
*The example creates a workbook, adds a chart with a coloured number format (`[Red]` for negative profit), activates black-and-white mode and saves the result in three different formats.*

### What changes when **BlackAndWhite** is enabled?
| Chart element                     | Behaviour in black-and-white mode |
|-----------------------------------|-----------------------------------|
| Axis tick labels (value & category) | Font colour forced to black |
| Chart title                       | Font colour forced to black |
| Legend text                       | Font colour forced to black |
| Data labels (if shown)            | Font colour forced to black |
| Number-format colour directives (e.g. `[Red]`) | Ignored - numbers are displayed in black |

The underlying chart data and structure remain unchanged; only the rendering colour is altered.

## Pitfalls
{{% alert color="primary" %}}
* The **BlackAndWhite** flag affects the entire printed page. If a worksheet contains multiple charts, all of them will be rendered without colour.
* Changing the flag after a chart has already been rendered does not automatically refresh the cached chart image. Call `chart.calculate()` before saving if you modify the chart after setting the flag.
* The flag is stored in the worksheet's **PageSetup** part. When the workbook is opened in Excel, the *Print > Black & White* checkbox will be checked for that sheet.
{{% /alert %}}
