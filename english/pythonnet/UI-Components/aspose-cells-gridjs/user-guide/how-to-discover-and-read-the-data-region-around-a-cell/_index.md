---
title: How to discover and read the data region around a cell
description: Find the order table or connected data block around the active cell and read its values and formulas one page at a time.
keywords: GridJS, semantic automation, selection.read, range.region.read, range.read, nextOffset
type: docs
weight: 9
url: /python-net/aspose-cells-gridjs/user-guide/how-to-discover-and-read-the-data-region-around-a-cell/
---

## Introduction

A user can click a single order without knowing where the order list starts or ends. With GridJS semantic automation, your application can discover the surrounding range from that cell and read through it in worksheet order. Each returned cell carries its address, so a page may end halfway through a row without losing the position of the next value.

## How to use

1. On a worksheet named **Orders**, enter the following data starting at **A1**. Leave the cells immediately around the block empty.

   | Order | Region | Amount |
   |---|---|---:|
   | SO-101 | West | 120 |
   | SO-102 | East | 85 |
   | SO-103 | North | 140 |

2. Select **B3** (`East`). Run the JavaScript below in a page with semantic automation enabled. No UI entry point was found in the code for running these two queries directly.
3. Check that discovery returns `A1:C4`. With ordinary cells, the region kind is `connected`; with an Excel table covering that range, it is `table`. The first row is a header candidate in this example.
4. Compare the three pages with the sheet. A page size of five **cells** produces the following output for the twelve-cell rectangle.

   | Offset | Addresses on this page | Next offset |
   |---:|---|---:|
   | 0 | A1, B1, C1, A2, B2 | 5 |
   | 5 | C2, A3, B3, C3, A4 | 10 |
   | 10 | B4, C4 | `null` |

## For developers: JavaScript API

The example assumes a loaded grid with the instance ID `orders-grid`. Use the ID assigned by your application. Run the code in an async function or a browser console that supports top-level `await`. See [How to enable semantic automation](../how-to-enable-semantic-automation/).

```js
const semantic = window.GridJSSemanticAutomation?.getInstance('orders-grid');
if (!semantic) throw new Error('Open the grid with semantic automation enabled.');

const {activeSheetId: sheetId} = await semantic.waitForRuntime();
const selection = semantic.query({
  query: 'selection.read',
  parameters: {sheetId}
}).state;

const region = semantic.query({
  query: 'range.region.read',
  parameters: {sheetId, address: selection.activeCell}
}).state;
const {kind, region: range, headerCandidateRow, sample} = region.details;

if (region.coverage !== 'complete') {
  console.warn('Region coverage:', region.coverage);
}
if (!range) {
  console.log(kind === 'empty' ? 'No data region at this cell.' : 'Region unavailable.');
} else {
  console.log({range, kind, headerCandidateRow, sample});
  let offset = 0;
  do {
    const page = semantic.query({
      query: 'range.read',
      parameters: {sheetId, range, offset, limit: 5}
    }).state;
    console.log('Page at offset', page.offset, 'of', page.totalCellCount, 'cells');
    console.table(page.cells.map(({address, displayValue, formula}) => ({
      address, displayValue, formula
    })));
    offset = page.nextOffset;
  } while (offset !== null);
}
```

Use `details.region` for the next query. `details.sample` previews occupied, readable cells from at most the first three rows and eight columns. `headerCandidateRow` is a one-based worksheet row number or `null`. For `range.read`, `offset` counts cells from zero; `limit` defaults to 100 and accepts 1 through 1,000. Follow the returned `nextOffset` until it is `null`.

## Common Questions

**How does GridJS choose the boundary?** It uses a containing Excel table when one is available. Otherwise it follows visible, occupied cells up, down, left and right from the starting cell, then returns their bounding rectangle. That rectangle can include blank cells.

**What happens when I start on a blank cell?** A blank cell inside a recognized table can still identify the table. Outside a table, a readable blank starting cell returns `kind: 'empty'` and `region: null`.

**Does reaching the last page prove that discovery found every order?** It completes the read of the returned rectangle. If discovery reported `coverage: 'partial'`, the loaded data was insufficient to establish the full region. Keep that qualification when using the results.
