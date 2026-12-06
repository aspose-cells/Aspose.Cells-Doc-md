---
title: How to Set Color Scales For Map Chart
description: Learn how to configure 2-color and 3-color gradient color scales for Map charts using Series.ColorScale and MapChartColorType in Aspose.Cells for Java.
keywords: Aspose.Cells, Java, Map Chart, Color Scale, 2-color gradient, 3-color gradient, Series.ColorScale, MapChartColorType, MinColorStop, MiddleColorStop, MaxColorStop
type: docs
weight: 81
url: /java/how-to-set-color-scales-for-map-chart/
---

{{% alert color="primary" %}}

Aspose.Cells supports configuring color scales for **Map** charts via the `Series.ColorScale` API. Each color scale has three configurable stops – **Minimum**, **Middle**, and **Maximum** – whose threshold type, numeric value, and fill colour are individually controlled. Switching between a **3-color gradient** (all three stops) and a **2-color gradient** (Min + Max only) is done in a single line by calling `series.setColorScaleCount(...)`.

> **Rendering note:** Map charts cannot be exported directly to image or PDF. They render correctly when the workbook is opened in Microsoft Excel.

{{% /alert %}}

## Sample Files

The sample below loads the [Filled Map.xlsx](Filled%20Map.xlsx) workbook (which already contains a Map chart with data) and produces two output files:

| File | Description |
|------|-------------|
| [Filled Map.xlsx](Filled%20Map.xlsx) | Input – workbook with a Map chart |
| [output_3Color.xlsx](output_3Color.xlsx) | Output – 3-color gradient applied |
| [output_2Color.xlsx](output_2Color.xlsx) | Output – 2-color gradient applied |

---

## Setting a 3-Color Gradient

A 3-color gradient uses all three stops: **Min**, **Middle**, and **Max**. Each stop is defined by three properties:

| Property | Meaning |
|----------|---------|
| `Type`   | Threshold type – `MapChartColorType.AUTOMATIC`, `NUMBER`, or `PERCENT` |
| `Value`  | Numeric threshold (ignored for `AUTOMATIC`) |
| `Color`  | Fill colour for the stop |

The example below loads the existing workbook, configures the color scale, and saves it as [output_3Color.xlsx](output_3Color.xlsx).

```java
import com.aspose.cells.*;

public class MapChartColorScaleDemo {

    public static void run(String path) throws Exception {
        Workbook workbook = new Workbook(path + "Filled Map.xlsx");
        Worksheet worksheet = workbook.getWorksheets().get(0);
        Chart chart = worksheet.getCharts().get(0);
        Series series = chart.getNSeries().get(0);
        MapChartColorScale colorScale = series.getColorScale();

        colorScale.getMinColorStop().setType(MapChartColorType.AUTOMATIC);
        colorScale.getMinColorStop().setValue(30);
        colorScale.getMinColorStop().setColor(Color.getRed());

        colorScale.getMiddleColorStop().setType(MapChartColorType.NUMBER);
        colorScale.getMiddleColorStop().setValue(60);
        colorScale.getMiddleColorStop().setColor(Color.getBlue());

        colorScale.getMaxColorStop().setType(MapChartColorType.PERCENT);
        colorScale.getMaxColorStop().setValue(90);
        colorScale.getMaxColorStop().setColor(Color.getYellow());

        workbook.save(path + "output_3Color.xlsx");
    }
}
```

**Key points**

* `MapChartColorType.AUTOMATIC` lets Excel decide the actual threshold value; the `setValue()` call is ignored but can still be set for documentation clarity.
* `MapChartColorType.NUMBER` uses the supplied absolute value (e.g., `60`).
* `MapChartColorType.PERCENT` treats `setValue()` as a percentage of the series' maximum value (e.g., `90` means 90% of the max).

---

## Switching to a 2-Color Gradient

To use only **Min** and **Max** stops (ignoring Middle), call `series.setColorScaleCount(2)`. The middle stop object remains on the series but is not rendered by Excel.

```java
// ... continuing from the 3-color example above

series.getColorScale().setCount(2);

workbook.save(path + "output_2Color.xlsx");
```

> **Tip:** Calling `series.getColorScale().setCount(3)` restores the middle stop any time later – no need to reassign the MiddleColorStop properties.

---

## API Reference

| Member | Description |
|--------|-------------|
| `Series.getColorScale()` | Gets the color scale configuration for a Map chart series |
| `Series.setColorScaleCount(int)` | Number of active stops – `2` for 2-color, `3` for 3-color |
| `ColorScale.getMinColorStop()` | Minimum color stop |
| `ColorScale.getMiddleColorStop()` | Middle color stop |
| `ColorScale.getMaxColorStop()` | Maximum color stop |
| `MapChartColorStop.setType(MapChartColorType)` | Threshold type |
| `MapChartColorStop.setValue(double)` | Threshold value |
| `MapChartColorStop.setColor(Color)` | Stop fill colour |
| `MapChartColorType` enum | `AUTOMATIC`, `NUMBER`, `PERCENT` |

---

## Additional Tips
{{% alert color="primary" %}}
* **Rendering limitation** – Map charts are **not** supported by `Chart.toImage()` or `Chart.toPdf()`. They render correctly only in Microsoft Excel.
* **License first** – Always apply the Aspose.Cells license **before** creating a `Workbook`.
* **Zero-based indices** – `getCharts().get(0)`, `getWorksheets().get(0)` all use zero-based indexing.
* **No recalculation needed** – Map charts do not require `workbook.calculateFormula()` after modifying `ColorScale` (for static data).
{{% /alert %}}

---

## Related Topics
- [Charts Overview](/java/charts/)
- [Chart Types](/java/chart-types/)
- [Customizing Chart Appearance](/java/setting-chart-appearance/)
- [Conversion and Rendering](/java/conversion-and-rendering/)

---

{{< app/cells/assistant language="java" >}}