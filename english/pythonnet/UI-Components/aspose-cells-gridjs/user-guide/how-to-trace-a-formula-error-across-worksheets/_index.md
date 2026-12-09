---
title: How to trace a formula error across worksheets
description: Trace a displayed formula error back through other worksheets, identify the formula that produced it, and inspect its direct inputs.
keywords: GridJS, semantic automation, cell.formula.references, cell.formula.trace, queryAsync, rootCauses, errorPaths
type: docs
weight: 10
url: /python-net/aspose-cells-gridjs/user-guide/how-to-trace-a-formula-error-across-worksheets/
---

## Introduction

A summary cell can display `#DIV/0!` even when its own formula contains no division. Start with the cell where you see the error. A semantic formula trace follows its precedents across worksheets and returns the upstream error formula, the path to it, and available values of its direct inputs.

## How to use

1. Create worksheets named **Inputs**, **Metrics**, and **Summary**. Enter these values and formulas in order.

   | Worksheet | Cell | Enter | Expected display |
   |---|---|---|---|
   | Inputs | B2 | `120` | 120 |
   | Inputs | B3 | `0` | 0 |
   | Inputs | B4 | `=B2/B3` | #DIV/0! |
   | Metrics | B2 | `=Inputs!B4` | #DIV/0! |
   | Summary | B2 | `=Metrics!B2` | #DIV/0! |

2. Once the formulas display their calculated errors, open **Summary** and select **B2**. Run the JavaScript below. No UI entry point was found in the code for invoking the semantic trace directly.
3. Read the path from the selected cell upstream: `Summary!B2 → Metrics!B2 → Inputs!B4`. The first two cells pass the error along. The cause entry for `Inputs!B4` has the reason `formula_error_origin`.
4. Inspect that entry's direct inputs. `Inputs!B2` supplies the numerator, 120, and `Inputs!B3` supplies the denominator, 0. This distinguishes the formula that produces the error from the input value that explains it.

## For developers: JavaScript API

Use the instance ID assigned by your application in place of `orders-grid`. Run the example in an async function or a browser console that supports top-level `await`. See [How to enable semantic automation](../how-to-enable-semantic-automation/).

```js
const semantic = window.GridJSSemanticAutomation?.getInstance('orders-grid');
if (!semantic) throw new Error('Open the grid with semantic automation enabled.');

const {activeSheetId: sheetId} = await semantic.waitForRuntime();
const {activeCell: address} = semantic.query({
  query: 'selection.read',
  parameters: {sheetId}
}).state;

const trace = (await semantic.queryAsync({
  query: 'cell.formula.trace',
  parameters: {sheetId, address, mode: 'errorOnly', loadLazySheets: true}
})).state;

console.log('Trace coverage:', trace.coverage);
if (trace.coverage === 'unavailable') {
  console.warn('The starting cell could not be inspected.');
} else {
  const {root, nodes, errorPaths, rootCauses, limitations} = trace.details;
  const locations = new Map(nodes.map(node => [
    node.nodeId, node.sheetName + '!' + node.address
  ]));
  console.log('Starting cell:', locations.get(root.nodeId), root.displayValue);
  for (const path of errorPaths) {
    console.log(path.map(id => locations.get(id)).join(' → '));
  }
  for (const cause of rootCauses) {
    console.log(locations.get(cause.nodeId), cause.errorCode, cause.reason, cause.formula);
    if (cause.directInputs?.length) console.table(cause.directInputs);
  }
  if (limitations.length) console.table(limitations);
}
```

`errorPaths` contains arrays of node IDs, ordered from the starting cell toward each reported cause. Resolve those IDs with `nodes` to display worksheet names and A1 addresses. The default `errorOnly` mode follows error propagation. Use `full` to explore other precedents as well. Both modes accept `maxDepth` (default 6, range 1–15) and `maxNodes` (default 60, range 1–200).

## Common Questions

**When is a direct-reference query enough?** Use `cell.formula.references` with `{sheetId, address}` to inspect immediate precedents. For `Summary!B2`, the immediate precedent is `Metrics!B2` when reference metadata is available. Use `cell.formula.trace` to continue to `Inputs!B4` and inspect the divisor.

**Can the trace follow a worksheet that has not loaded yet?** `queryAsync` with `loadLazySheets: true` can ask the host to load a referenced worksheet. The synchronous `query` uses sheets already loaded. Check `limitations` for `SHEET_UNLOADED` or `SHEET_LOAD_FAILED` when the trace cannot continue.

**What does a partial trace tell me?** Inspect `details.limitations` alongside each cause's `reason`. For example, `DEPTH_LIMIT_REACHED` records where traversal stopped. A cause marked `blocked_upstream` identifies the last traceable error on that path; its underlying cause still needs investigation.
