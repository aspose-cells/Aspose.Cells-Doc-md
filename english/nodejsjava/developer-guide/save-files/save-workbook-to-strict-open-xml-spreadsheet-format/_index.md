---
title: Save Workbook to Strict Open XML Spreadsheet Format
type: docs
weight: 150
url: /nodejs-java/save-workbook-to-strict-open-xml-spreadsheet-format/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Possible Usage Scenarios**

Aspose.Cells allows you to save the workbook in *Strict Open XML Spreadsheet* format. For that purpose, it provides the [**Workbook.Settings.Compliance**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbooksettings/#setcompliance) property. If you set its value as [**OoxmlCompliance.Iso29500_2008_Strict**](https://reference.aspose.com/cells/nodejs/global/ooxmlcompliance/), then the output Excel file will be saved in Strict Open XML Spreadsheet format.

## **Save Workbook to Strict Open XML Spreadsheet Format**

The following sample code creates a workbook and sets the value of the [**Workbook.Settings.Compliance**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbooksettings/#setcompliance) property as [**OoxmlCompliance.Iso29500_2008_Strict**](https://reference.aspose.com/cells/nodejs/global/ooxmlcompliance/) and saves it as the [output Excel file](67338272.xlsx). If you open the output Excel file in Microsoft Excel and open the Save As... dialog box, you will see that its format is *Strict Open XML Spreadsheet* as shown in this screenshot.

![todo:image_alt_text](save-workbook-to-strict-open-xml-spreadsheet-format_1.png)

## **Sample Code**

{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "LoadingSavingConvertingAndManaging-SaveWorkbookToStrictOpenXMLSpreadsheetFormat.js" >}}
<!--{{< app/cells/assistant language="csharp" >}}-->