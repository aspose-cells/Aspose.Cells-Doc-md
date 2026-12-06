---
title: How to Set Color Scales For Map Chart
description: Learn how to configure 2-color and 3-color gradient color scales for Map charts using Series.ColorScale and MapChartColorType in Aspose.Cells for .NET.
keywords: Aspose.Cells, .NET, Map Chart, Color Scale, 2-color gradient, 3-color gradient, Series.ColorScale, MapChartColorType, MinColorStop, MiddleColorStop, MaxColorStop
type: docs
weight: 81
url: /net/how-to-set-color-scales-for-map-chart/
---

{{% alert color="primary" %}}

Aspose.Cells supports configuring color scales for **Map** charts via the `Series.ColorScale` API. Each color scale has three configurable stops – **Minimum**, **Middle**, and **Maximum** – whose threshold type, numeric value, and fill colour are individually controlled. Switching between a **3-color gradient** (all three stops) and a **2-color gradient** (Min + Max only) is done in a single line by changing `ColorScale.Count`.

> **Rendering note:** Map charts cannot be exported directly to image or PDF. They render correctly when the workbook is opened in Microsoft Excel.

{{% /alert %}}

## **Sample Files**

The sample below loads the [Filled Map.xlsx](Filled%20Map.xlsx) workbook (which already contains a Map chart with data) and produces two output files:

| File | Description |
|------|-------------|
| [Filled Map.xlsx](Filled%20Map.xlsx) | Input – workbook with a Map chart |
| [output_3Color.xlsx](output_3Color.xlsx) | Output – 3-color gradient applied |
| [output_2Color.xlsx](output_2Color.xlsx) | Output – 2-color gradient applied |

---

## **Setting a 3-Color Gradient**

A 3-color gradient uses all three stops: **Min**, **Middle**, and **Max**. Each stop is defined by three properties:

| Property | Meaning |
|----------|---------|
| `Type`   | Threshold type – `MapChartColorType.Automatic`, `Number`, or `Percent` |
| `Value`  | Numeric threshold (ignored for `Automatic`) |
| `Color`  | Fill colour for the stop |

The example below loads the existing workbook, configures the color scale, and saves it as [output_3Color.xlsx](output_3Color.xlsx).

```csharp
using Aspose.Cells;
using Aspose.Cells.Charts;
using System;
using System.Drawing;

namespace AsposeCellsExamples
{
    public class MapChartColorScaleDemo
    {
        public static void Run(string path)
        {
            Workbook workbook = new Workbook(path + "Filled Map.xlsx");
            Worksheet worksheet = workbook.Worksheets[0];
            Chart chart = worksheet.Charts[0];
            Series series = chart.NSeries[0];

            series.ColorScale.MinColorStop.Type = MapChartColorType.Automatic;
            series.ColorScale.MinColorStop.Value = 30;
            series.ColorScale.MinColorStop.Color = Color.Red;

            series.ColorScale.MiddleColorStop.Type = MapChartColorType.Number;
            series.ColorScale.MiddleColorStop.Value = 60;
            series.ColorScale.MiddleColorStop.Color = Color.Blue;

            series.ColorScale.MaxColorStop.Type = MapChartColorType.Percent;
            series.ColorScale.MaxColorStop.Value = 90;
            series.ColorScale.MaxColorStop.Color = Color.Yellow;

            workbook.Save(path + "output_3Color.xlsx");
        }
    }
}
```

**Key points**

* `MapChartColorType.Automatic` lets Excel decide the actual threshold value; the `Value` field is ignored but can still be set for documentation clarity.
* `MapChartColorType.Number` uses the supplied absolute value (e.g., `60`).
* `MapChartColorType.Percent` treats `Value` as a percentage of the series' maximum value (e.g., `90` means 90% of the max).

---

## **Switching to a 2-Color Gradient**

To use only **Min** and **Max** stops (ignoring Middle), set `ColorScale.Count = 2`. The middle stop object remains on the series but is not rendered by Excel.

```csharp
// ... continuing from the 3-color example above

series.ColorScale.Count = 2;

workbook.Save(path + "output_2Color.xlsx");
```

> **Tip:** Setting `Count = 3` restores the middle stop any time later – no need to reassign the MiddleColorStop properties.

---

## **API Reference**

| Member | Description |
|--------|-------------|
| `Series.ColorScale` | Gets or sets the color scale configuration for a Map chart series |
| `MapChartColorScale.MinColorStop` | Minimum color stop |
| `MapChartColorScale.MiddleColorStop` | Middle color stop |
| `MapChartColorScale.MaxColorStop` | Maximum color stop |
| `MapChartColorScale.Count` | Number of active stops – `2` for 2-color, `3` for 3-color |
| `MapChartColorStop.Type` | Threshold type (`Automatic`, `Number`, `Percent`) |
| `MapChartColorStop.Value` | Threshold value |
| `MapChartColorStop.Color` | Stop fill colour |
| `MapChartColorType` | Enum: `Automatic`, `Number`, `Percent` |

---

## **Additional Tips**
{{% alert color="primary" %}}
* **Rendering limitation** – Map charts are **not** supported by `Chart.ToImage()` or `Chart.ToPdf()`. They render correctly only in Microsoft Excel.
* **License first** – Always apply the Aspose.Cells license **before** creating a `Workbook`.
* **Zero-based indices** – `Charts[0]`, `Worksheets[0]` all use zero-based indexing.
* **No recalculation needed** – Map charts do not require `Workbook.Calculate()` after modifying `ColorScale`.
{{% /alert %}}

---

## **Related Topics**
- [Charts Overview](/net/charts/)
- [Chart Types](/net/chart-types/)
- [Customizing Chart Appearance](/net/setting-chart-appearance/)
- [Conversion and Rendering](/net/conversion-and-rendering/)

---

{{< app/cells/assistant language="csharp" >}}