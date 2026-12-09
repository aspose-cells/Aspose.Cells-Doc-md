---
title: Different Ways to Save Files
linktitle: Save Files
type: docs
weight: 40
url: /nodejs-java/different-ways-to-save-files/
description: Aspose.Cells for Node.js via Java can save files to different formats. Save Files to PDF. Save Files to HTML. Save Files to DOCX. Save Files to PPTX. Save Files to JSON. Save Files to MHTML.
keywords: Aspose.Cells Save Excel to PDF, HTML, JSON, CSV, TXT, XML, DOCX, PPTX, MHT, MHTML and so on using Node.js via Java, Save or Convert Workbook to PDF HTML JSON TXT SQL in Node.js via Java.
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

{{% alert color="primary" %}}

Aspose.Cells for Node.js via Java makes it possible to create and save files. This article explains the various ways in which files can be saved.

{{% /alert %}}

## **Different Ways to Save Files**

Aspose.Cells provides the [**Workbook**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook) which represents a Microsoft Excel file and provides the properties and methods necessary to work with Excel files. The [**Workbook**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook) class provides the [**Save**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook/#save) method used to save Excel files. The [**Save**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook/#save) method has many overloads that are used to save files in different ways.

The file format that the file is saved to is decided by the [**SaveFormat**](https://reference.aspose.com/cells/nodejs/global/saveformat) enumeration

|**File Format Types**|**Description**|
| :- | :- |
|CSV|Represents a CSV file|
|Excel97To2003|Represents an Excel 97 - 2003 file|
|Xlsx|Represents an Excel 2007 XLSX file|
|Xlsm|Represents an Excel 2007 XLSM file|
|Xltx|Represents an Excel 2007 template XLTX file|
|Xltm|Represents an Excel 2007 macro-enabled XLTM file|
|Xlsb|Represents an Excel 2007 binary XLSB file|
|SpreadsheetML|Represents a Spreadsheet XML file|
|TSV|Represents a Tab-separated values file|
|TabDelimited|Represents a Tab Delimited text file|
|ODS|Represents an ODS file|
|Html|Represents HTML file(s)|
|MHtml|Represents an MHTML file(s)|
|Pdf|Represents a PDF file|
|XPS|Represents an XPS document|
|TIFF|Represents Tagged Image File Format (TIFF)|
|Numbers|Represents a numbers file since 2014 by Apple Inc|

## **How to Save File to Different Formats**

To save files to a storage location, specify the file name (complete with storage path) and the desired file format (from the [**SaveFormat**](https://reference.aspose.com/cells/nodejs/global/saveformat) enumeration) when calling the [**Workbook**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook) object's [**Save**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook/#save) method.

{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Examples-Files-Handling-SavingFiletoSomeLocation-1.js" >}}

## **How to Save Workbook to Pdf**
Portable Document Format (PDF) is a type of document created by Adobe back in the 1990s. The purpose of this file format was to introduce a standard for representation of documents and other reference material in a format that is independent of application software, hardware as well as operating system. The PDF file format has full capability to contain information like text, images, hyperlinks, form‑fields, rich media, digital signatures, attachments, metadata, geospatial features and 3D objects in it that can become part of the source document.

The following code shows how to save a workbook as a PDF file with Aspose.Cells:
{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Save-As-Pdf.js" >}}

## **How to Save Workbook to Text or CSV Format**

Sometimes, you want to convert or save a workbook with multiple worksheets into text format. For text formats (for example TXT, TabDelim, CSV, etc.), by default both Microsoft Excel and Aspose.Cells save the contents of the active worksheet only.

The following code example explains how to save an entire workbook into text format. Load the source workbook which could be any Microsoft Excel or OpenOffice spreadsheet file (so XLS, XLSX, XLSM, XLSB, ODS and so on) with any number of worksheets.

When the code is executed, it converts the data of all sheets in the workbook to the TXT format.

You can modify the same example to save your file to CSV. By default, [**TxtSaveOptions.Separator**](https://reference.aspose.com/cells/nodejs/aspose.cells/txtsaveoptions/#setseparatorstring) is a comma, so do not specify a separator if saving to CSV format. Please note: If you are using the evaluation version and even if the [**TxtSaveOptions.ExportAllSheets**](https://reference.aspose.com/cells/nodejs/aspose.cells/txtsaveoptions/#setexportallsheets) property is set to true, the program will still only export one worksheet.

{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Examples-Files-Handling-SaveWorkbookToTextCSVFormat-1.js" >}}

## **How to Save File to Text Files with Custom Separator**

Text files contain spreadsheet data without formatting. The file is a kind of plain text file that can have some custom delimiters between its data.

{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Examples-Files-Handling-SavingTextFilewithCustomSeparator-1.js" >}}

## **How to Save File to a Stream**

To save files to a stream, create a *MemoryStream* or *FileStream* object and save the file to that stream object by calling the [**Workbook**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook) object's [**Save**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook/#save) method. Specify the desired file format using the [**SaveFormat**](https://reference.aspose.com/cells/nodejs/global/saveformat) enumeration when calling the [**Save**](https://reference.aspose.com/cells/nodejs/aspose.cells/workbook/#save) method.

{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Examples-Files-Handling-SavingFiletoStream-1.js" >}}

## **How to Save Excel File to Html and Mht Files**
Aspose.Cells can simply save an Excel file, JSON, CSV or other files which could be loaded by Aspose.Cells as HTML and MHT files.
{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Convert-Excel-to-MHTML.js" >}}

## **How to Save Excel File to OpenOffice (ODS, SXC, FODS, OTS)**
We can save the files as OpenOffice formats: ODS, SXC, FODS, OTS, etc.
{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Convert-Excel-to-ODS.js" >}}

## **How to Save Excel File to JSON or XML**

JSON (JavaScript Object Notation) is an open standard file format for sharing data that uses human‑readable text to store and transmit data. JSON files are stored with the .json extension. JSON requires less formatting and is a good alternative to XML. JSON is derived from JavaScript but is a language‑independent data format. The generation and parsing of JSON is supported by many modern programming languages. **application/json** is the media type used for JSON.

Aspose.Cells supports saving files to JSON or XML.

{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Convert-Excel-to-JSON.js" >}}

<!--
## **Advanced topics**
- [Adjust workbook compression level](/cells/nodejs-java/adjust-workbook-compression-level/)
- [Save Workbook to Strict Open XML Spreadsheet Format](/cells/nodejs-java/save-workbook-to-strict-open-xml-spreadsheet-format/)
- [Saving File to Response Object](/cells/nodejs-java/saving-file-to-response-object/)
<!--{{< app/cells/assistant language="csharp" >}}-->