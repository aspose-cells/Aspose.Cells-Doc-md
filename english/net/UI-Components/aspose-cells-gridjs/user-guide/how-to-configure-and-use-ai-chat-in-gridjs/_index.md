---
title: How to configure and use AI Chat in GridJS
description: Connect the Excel AI panel to a model in a .NET application, ask questions about selected cells, and write a reply table to a worksheet.
keywords: GridJS, Excel AI, AI Chat, GridJsChat, semanticAutomation, aiChat, selected range
type: docs
weight: 1
url: /net/aspose-cells-gridjs/user-guide/how-to-configure-and-use-ai-chat-in-gridjs/
---

## Introduction

**Excel AI** lets you ask questions about the workbook you have open. Select a range to give your question context, then follow the references in the reply to check the source cells. If you host GridJS, configure the model and the grid as described under [For developers](#for-developers-javascript-api) before trying the example.

## How to use

1. Select the column headers and sales records you want to compare. In the example below, `Sales!A1:D6` contains five orders and their amounts.
2. Click **Excel AI** in the formula bar. Choose **Explain the selected range**, or ask “Which order in my selection has the largest amount? Give the order, amount, and cell address in one sentence.” Press **Enter** to send. Use **Shift+Enter** for a new line.
3. Open **View analysis steps** to see which cells were read. For a paged read, the panel shows the number read and the next address when another page is available. Click a worksheet reference below the reply to select that range and compare the answer with the source.

![The Excel AI panel showing a question about selected sales records, the analysis steps, and a worksheet reference](selection-and-answer.png)

4. Ask “Show the five selected orders as a table with two columns: Order and Amount. Keep the original order and use plain numbers for amounts.” When the reply contains a table, click **Write to new sheet at A1**. Click the address beside **Written to** to select the result. In this example, `Chat 1!A1:B6` contains the two headers and all five orders.

   To write to the current sheet, select the destination cell first, then click **Write at selected cell**. If that area contains values or formulas, GridJS asks you to confirm the overwrite.

![A reply table with the two write buttons and the destination address after writing](write-reply-table.png)

| What you can do | Try it in a workbook |
|---|---|
| Explore worksheet data | Select a cell inside a table and ask which records have the highest amounts. Check the reported range and read count. |
| Understand a formula | Select a cell showing `#DIV/0!` and ask which input caused the error. Follow the returned cell references, including those on other sheets. |
| Inspect worksheet objects | Ask which Excel tables or pivot tables are on the sheet, or which validation rule applies to a cell. |
| Edit an eligible worksheet | Ask “Make A1:D1 bold” or “Set the dropdown choices in D2:D10 to Pending and Approved.” Check the specified range after the reply. |
| Ask about an image | When **Attach image** is available, choose, paste, or drag in a PNG or JPEG. Ask how the amounts in the image compare with the selection. Use **Remove image** when you finish using it for follow-up questions. |

## For developers: JavaScript API

To download the complete .NET AI Chat demo, select **Code** > **Download ZIP** in the official GitHub repository. Extract the archive, open `Examples_GridJs_AIChat`, and follow its README to configure your model and run the demo. [GitHub repository](https://github.com/aspose-cells/Aspose.Cells.Grid-for-.NET) · [AI Chat demo](https://github.com/aspose-cells/Aspose.Cells.Grid-for-.NET/tree/main/Examples_GridJs_AIChat)

**Configure the .NET host.** AI Chat requires the GridJS server library and the client files `xspreadsheet.js` and `xspreadsheet.css` from release 26.12 or later. The .NET example reads the `GridJsChat` section from ASP.NET Core configuration. In the example's `appsettings.json`, or its `appsettings.Development.json` override when running the development profile, replace the example URL and model ID below with those supplied by your model service. Use a Chat Completions endpoint that supports tool calls.

```json
{
  "GridJsChat": {
    "ModelUrl": "https://model.example.com/v1/chat/completions",
    "Model": "your-chat-model",
    "EnableImageUnderstanding": false,
    "ModelTimeoutMs": 30000
  }
}
```

`ModelUrl` is the full URL that receives the model request. If the provider requires a bearer key, supply `GridJsChat:ApiKey` in the server configuration. For image questions, set `EnableImageUnderstanding` to `true` and choose a model that accepts images. Set `VisionModel` to use another model ID at the same endpoint. An empty `VisionModel` uses `Model`.

**Connect the grid to your application.** The demo registers its chat services in `Startup.ConfigureServices()` and exposes `/api/excel/chat` through its `ExcelChatController`. In your own host, provide a route backed by `GridJsChatControllerBase`, implement `CanAccessWorkbook` for the signed-in user's workbook access, and return your `IGridJsChatModel` from `ResolveChatModel`. For images, also return a vision-capable adapter from `ResolveVisionModel`.

For the complete C# implementation, workbook authorization, and connection checks, see [How to connect GridJS AI Chat to a model in .NET](/cells/net/aspose-cells-gridjs/user-guide/how-to-connect-gridjs-ai-chat-to-a-model-in-net/).

In the workbook page, enable semantic automation and set `aiChat.endpoint` to that **application route**. The browser uses it to request completions and check image support. The following example uses the .NET sample's workbook response, `jsondata`, and its existing update route for editable sheets.

```js
const options = {
  mode: 'edit',
  updateMode: 'server',
  updateUrl: '/GridJs2/UpdateCell',
  semanticAutomation: { enabled: true },
  aiChat: { enabled: true, endpoint: '/api/excel/chat' }
};

const grid = x_spreadsheet('#gridjs-demo', options);
grid.loadData(jsondata.data, jsondata.actname);
grid.setUniqueId(jsondata.uniqueid);
```

**Check the connection.** Open a workbook through the application so the example grants access to its workbook ID. Select one populated cell, open **Excel AI**, and ask “What is the address and displayed value of the selected cell?” Compare the reply and its worksheet reference with the selected cell.

## Common Questions

**Why does the panel say “Demo · Sample data”?** The grid has AI Chat enabled with an empty or omitted `aiChat.endpoint`. In this mode it returns built-in sample replies. Set the endpoint to your application's chat route and reopen the workbook page.

**Why is Attach image missing?** The panel shows this button when the host reports image understanding and a positive file-size limit for the current workbook. Check the workbook grant, the vision model configuration, and the host's capabilities response.

**Why are the table write buttons disabled?** Writing requires an editable, non-collaborative workbook in server update mode and an active semantic workbook session. A reply table that exceeds the write limits also disables both buttons. For CSV and TSV files, use **Write at selected cell**.
