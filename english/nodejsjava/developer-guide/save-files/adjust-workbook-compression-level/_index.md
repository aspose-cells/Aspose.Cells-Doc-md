---
title: Adjust workbook compression level
type: docs
weight: 180
url: /nodejs-java/adjust-workbook-compression-level/
ai_search_scope: cells_nodejsjava
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

## **Adjust Workbook Compression Level**

Developers can adjust the compression level of the workbook when working with larger workbooks. Developers may prioritize smaller file sizes over processing time or vice versa. Aspose.Cells for Node.js via Java provides the [**OoxmlCompressionType**](https://reference.aspose.com/cells/nodejs/global/ooxmlcompressiontype) enumeration, which you can use to set the compression level of the workbook. The [**OoxmlCompressionType**](https://reference.aspose.com/cells/nodejs/global/ooxmlcompressiontype) enumeration provides the following members.

- **Level1:** The fastest but least effective compression.  
- **Level2:** A little slower but better than Level 1.  
- **Level3:** A little slower but better than Level 2.  
- **Level4:** A little slower but better than Level 3.  
- **Level5:** A little slower than Level 4, but with better compression.  
- **Level6:** A good balance of speed and compression efficiency.  
- **Level7:** Pretty good compression!  
- **Level8:** Better compression than Level 7!  
- **Level9:** The "best" compression, where best means the greatest reduction in the size of the input data stream. This is also the slowest compression.

The following code snippet demonstrates the use of the [**OoxmlCompressionType**](https://reference.aspose.com/cells/nodejs/global/ooxmlcompressiontype) enumeration and compares the conversion time for Level 1, Level 6, and Level 9. You may also compare the sizes of the generated files.

Example File : [LargeSampleFile.xlsx](LargeSampleFile.xlsx)
{{< gist "aspose-cells-gists" "eb9faad10b8effdcfe82e35b25d5a3c0" "Examples-Workbook-AdjustCompressionLevel-1.js" >}}
<!--{{< app/cells/assistant language="csharp" >}}-->