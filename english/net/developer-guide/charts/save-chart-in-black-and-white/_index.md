---
title: How to Save a Chart in Black-and-White Mode using Aspose.Cells for .NET
description: This article shows how to render a chart (or a worksheet containing charts) in black-and-white using the PageSetup.BlackAndWhite property in Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, chart, black-and-white, PageSetup, PDF, image, save
type: docs
weight: 82
url: /net/save-chart-black-and-white/
---

{{% alert color="primary" %}}
The **BlackAndWhite** property forces Excel to render the worksheet as monochrome during saving. All chart text elements (axis tick labels, titles, legends, data labels) are rendered in black, and any color directives inside number formats (e.g., **[Red]**) are ignored.
{{% /alert %}}

## Introduction
When you need a printer-friendly or stylistically simple report, rendering charts in black-and-white can be helpful. Aspose.Cells provides a straightforward way to achieve this by setting the **BlackAndWhite** flag on a worksheet's **PageSetup** before saving. The setting applies to the whole sheet, affecting every chart placed on it.

## Saving a Chart in Black-and-White (Minimal Example)

The following code demonstrates the minimum steps required:

```csharp
// ----------------------------------------------------------
// 1. Apply your Aspose.Cells license (required before any API)
// ----------------------------------------------------------
using Aspose.Cells;

// ----------------------------------------------------------
// 2. Load an existing workbook that contains a chart
// ----------------------------------------------------------
string dataDir = "./";
Workbook workbook = new Workbook(dataDir + "Chart.xlsx");

// ----------------------------------------------------------
// 3. Enable black-and-white rendering for the first worksheet
// ----------------------------------------------------------
Worksheet sheet = workbook.Worksheets[0];
sheet.PageSetup.BlackAndWhite = true;

// ----------------------------------------------------------
// 4. Save the workbook as PDF - the chart will be monochrome
// ----------------------------------------------------------
workbook.Save(dataDir + "Chart_BW.pdf", SaveFormat.Pdf);
```

**Key points**

* The license must be set **before** creating a `Workbook`.
* `PageSetup.BlackAndWhite` is a Boolean flag; `true` activates monochrome rendering.
* The setting works for all output formats that respect page layout (PDF, XPS, image, etc.).

## Full End-to-End Example (Create, Style, and Render)

The example below creates a workbook from scratch, adds a column chart with a colored number format (`[Red]` for negative values), and saves the result in both PDF and PNG while forcing black-and-white output.

```csharp
// ----------------------------------------------------------
// Required using directives
// ----------------------------------------------------------
using System;
using System.Drawing;
using Aspose.Cells;
using Aspose.Cells.Charts;
using Aspose.Cells.Rendering;

namespace ChartBlackAndWhiteDemo
{
    class Program
    {
        static void Main()
        {
            // ------------------------------------------------------
            // 0. Apply license (replace with your own license file)
            // ------------------------------------------------------
            var license = new Aspose.Cells.License();
            license.SetLicense("Aspose.Cells.lic");

            // ------------------------------------------------------
            // 1. Create a new workbook and get the first sheet
            // ------------------------------------------------------
            string dataDir = "./";
            Workbook wb = new Workbook();
            Worksheet ws = wb.Worksheets[0];

            // ------------------------------------------------------
            // 2. Populate sample data
            //    A1:A6 - Category labels
            //    B1:B6 - Values (some negative)
            // ------------------------------------------------------
            Cells cells = ws.Cells;
            string[] categories = { "Jan", "Feb", "Mar", "Apr", "May", "Jun" };
            double[] values = { 1200, -800, 1500, -400, 1800, 2000 };

            for (int i = 0; i < categories.Length; i++)
            {
                cells[i, 0].PutValue(categories[i]);      // Column A
                cells[i, 1].PutValue(values[i]);          // Column B
            }

            // ------------------------------------------------------
            // 3. Apply a number format that colors negative numbers red
            //    This mimics the situation described in the issue.
            // ------------------------------------------------------
            Style redNegativeStyle = wb.CreateStyle();
            // Format string: [Red]#,##0;[Red]#,##0
            redNegativeStyle.Custom = "[Red]#,##0;[Red]#,##0";
            StyleFlag flag = new StyleFlag { NumberFormat = true };
            // Apply to the whole data column (B)
            cells.ApplyColumnStyle(1, redNegativeStyle, flag);

            // ------------------------------------------------------
            // 4. Add a column chart that uses the data range
            // ------------------------------------------------------
            int chartIndex = ws.Charts.Add(ChartType.Column, 7, 0, 25, 8);
            Chart chart = ws.Charts[chartIndex];
            chart.NSeries.Add("B1:B6", true);               // Values
            chart.NSeries.CategoryData = "A1:A6";           // Categories
            chart.Title.Text = "Monthly Sales";
            chart.Legend.Position = LegendPositionType.Bottom;

            // ------------------------------------------------------
            // 5. Force black-and-white rendering for the worksheet
            // ------------------------------------------------------
            ws.PageSetup.BlackAndWhite = true;

            // ------------------------------------------------------
            // 6. Save as PDF - the chart appears in monochrome
            // ------------------------------------------------------
            wb.Save(dataDir + "Chart_BW.pdf", SaveFormat.Pdf);

            // ------------------------------------------------------
            // 7. Save as PNG image using SheetRender
            // ------------------------------------------------------
            // Render the first page of the sheet (the chart is on the same page)
            ImageOrPrintOptions imgOptions = new ImageOrPrintOptions
            {
                ImageType = ImageType.Png,
                OnePagePerSheet = true,
                HorizontalResolution = 300,
                VerticalResolution = 300
            };
            SheetRender sr = new SheetRender(ws, imgOptions);
            sr.ToImage(0, dataDir + "Chart_BW.png");

            Console.WriteLine("Black-and-white PDF and PNG have been created.");
        }
    }
}
```

### What the Black-and-White Setting Affects

| Chart element                     | Result when `PageSetup.BlackAndWhite = true` |
|-----------------------------------|-----------------------------------------------|
| Axis tick labels (value & category) | Rendered in black                           |
| Chart title                       | Rendered in black                           |
| Legend text                       | Rendered in black                           |
| Data labels                       | Rendered in black                           |
| Number-format color directives (e.g. `[Red]`) | Ignored - numbers are displayed without color |

Because the worksheet is rendered as monochrome, any embedded color information in the chart (including custom fills or marker colors) is also converted to grayscale, but text elements are forced to black for maximum contrast.

## Related APIs (Brief Overview)

* `chart.Calculate()` - forces chart layout and series calculations before rendering.  
* `SheetRender` - renders a worksheet (including charts) to an image.  
* `ImageOrPrintOptions` - controls image resolution, format, and paging when rendering.  
* `PdfSaveOptions` - can be used in place of the simple `Save(..., SaveFormat.Pdf)` if you need additional PDF settings, but the black-and-white behavior is solely controlled by `PageSetup.BlackAndWhite`.

{{% alert color="primary" %}}
**Remember:** Always set the license first, then configure `PageSetup.BlackAndWhite`. The property does **not** affect the underlying workbook data; it only influences the visual output during saving.
{{% /alert %}}
