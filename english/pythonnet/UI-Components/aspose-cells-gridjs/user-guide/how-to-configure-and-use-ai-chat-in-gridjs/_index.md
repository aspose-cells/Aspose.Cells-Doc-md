---
title: How to configure and use AI Chat in GridJS
description: Connect the Excel AI panel to a model in Flask, ask questions about selected cells, and compare table replies with workbook data.
keywords: GridJS, Excel AI, AI Chat, Flask, semanticAutomation, aiChat, selected range
type: docs
weight: 1
url: /python-net/aspose-cells-gridjs/user-guide/how-to-configure-and-use-ai-chat-in-gridjs/
---

## Introduction

**Excel AI** lets you ask questions about the workbook you have open. Select a range to give your question context, then follow the references in the reply to check the source cells. If you host GridJS, configure the model and the grid as described under [For developers](#for-developers) before trying the example.

## How to use

1. Select the column headers and sales records you want to compare. In the illustration below, `Sales!A1:D6` contains five orders and their amounts.
2. Click **Excel AI** in the formula bar. Choose **Explain the selected range**, or ask “Which order in my selection has the largest amount? Give the order, amount, and cell address in one sentence.” Press **Enter** to send. Use **Shift+Enter** for a new line.
3. Open **View analysis steps** to see which cells were read. For a paged read, the panel shows the number read and the next address when another page is available. Click a worksheet reference below the reply to select that range and compare the answer with the source.

![The Excel AI panel showing a question about selected sales records, the analysis steps, and a worksheet reference](selection-and-answer.png)

4. Ask “Show the five selected orders as a table with two columns, Order and Amount. Keep the original order and use plain numbers for amounts.” Compare the reply with the selected rows.

| What you can do | Try it in a workbook |
|---|---|
| Explore worksheet data | Select a cell inside a table and ask which records have the highest amounts. Check the reported range and read count. |
| Understand a formula | Select a cell showing `#DIV/0!` and ask which input caused the error. Follow the returned cell references, including those on other sheets. |
| Inspect worksheet objects | Ask which Excel tables or pivot tables are on the sheet, or which validation rule applies to a cell. |
| Edit an eligible worksheet | Ask “Make A1:D1 bold” or “Set the dropdown choices in D2:D10 to Pending and Approved.” Check the specified range after the reply. |
| Ask about an image | When **Attach image** is available, choose, paste, or drag in a PNG or JPEG. Ask how the amounts in the image compare with the selection. Use **Remove image** when you finish using it for follow-up questions. |

## For developers

Open the [official Python via .NET repository](https://github.com/aspose-cells/Aspose.Cells.Grid-for-Python-via-.NET), select **Code** > **Download ZIP**, and extract the archive. Open `Examples.GridJs.AIChat` and follow [How to connect GridJS AI Chat to a model in Python via .NET](/cells/python-net/aspose-cells-gridjs/user-guide/how-to-connect-gridjs-ai-chat-to-a-model-in-python-via-net/) to configure Flask, authorize the workbook, connect the browser and verify tool calls.

1. Open `http://localhost:5001/list`. Keep **permanent url load demo** selected. Click **Sample.xlsx** to open the sales workbook in a new tab.
2. Click **Excel AI** beside the formula bar. Ask “Use a workbook tool to read Sales!A2:B4. Which product sold the most units?” Check **Pencil Set** and **15** against A4 and B4.
3. To try your own workbook, return to the list and use the file picker under **Upload a local file to start show workbook** to select a local file.

## Common Questions

**Why does the panel say “Demo · Sample data”?** The grid has AI Chat enabled with an empty or omitted `aiChat.endpoint`. In this mode it returns built-in sample replies. Set the endpoint to your application's chat route and reopen the workbook page.

**Why is Attach image missing?** The panel shows this button when the host reports image understanding and a positive file-size limit for the current workbook. Check the workbook grant, the vision model configuration, and the host's capabilities response.

**Can I write a reply table to the worksheet?** The demo shows the same table controls as the .NET example. The Python 26.11.0 server can report success for a reply table without saving its values. The demo intercepts both write buttons and explains how to copy the table manually. You can still edit worksheet cells directly.
