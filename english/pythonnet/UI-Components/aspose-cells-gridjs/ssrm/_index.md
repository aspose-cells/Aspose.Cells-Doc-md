---
title: Using SSRM (Server-Side Row Model)
type: docs
weight: 260
url: /python-net/aspose-cells-gridjs/ssrm/
keywords: GridJs, SSRM, large worksheet, virtual scrolling, server-side rendering, row blocks, server-side search
description: This article describes how to use the Server-Side Row Model (SSRM) in Aspose.Cells.GridJs for Python via .NET to open very large worksheets as row blocks instead of one huge JSON payload.
ai_search_scope: cells_pythonnet
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

# Using SSRM (Server-Side Row Model)

## Overview

By default GridJs sends a whole worksheet to the browser as one JSON payload. With a few hundred rows that is fine; with tens of thousands of rows the first response becomes very large, the browser keeps every cell in memory, and scrolling and searching slow down.

**SSRM (Server-Side Row Model)** solves this. The server splits the worksheet into **row blocks** and sends only the blocks near the visible area. Scrolling asks for more blocks, search runs on the server over rows the browser never received, and pictures and shapes arrive in a small zip that is mounted when their anchor row scrolls into view.

SSRM requires `aspose-cells-gridjs-net-python` **26.12.0** or newer on the server and the `gridjs-spreadsheet` browser build **26.12** or newer on the client.

**One difference from the .NET and Java packages:** the Python package ships the SSRM service methods but no controller base class, so the five routes are written in your web layer. The responses are the same as in the other packages, so the browser build works unchanged.

## What You Have to Change

| Where | Change |
|---|---|
| Service setup | Set `options.ssrm.block_row_size = 200` |
| Workbook loading | Use the streaming call `detail_stream_json_with_uid` instead of the string-returning one |
| Web layer | Add the five SSRM routes (the .NET and Java packages provide them in their controller base class) |
| Client options | Add the `ssrm` block, and build the spreadsheet with `mode: 'read'` |

A sheet is served as blocks when it holds at least `block_row_size` data rows; smaller sheets of the same workbook keep working exactly as before, so you do not have to split the file.

## Server Side

### 1. Install the package

```bash
pip install aspose-cells-gridjs-net-python==26.12.0
```

### 2. Create the service with a block size

```python
from aspose.cellsgridjs import Config, GridJsOptions, GridJsService, SsrmEngine

options = GridJsOptions()
options.file_cache_directory = CACHE_DIRECTORY     # the folder must exist
options.base_route_name = "/GridJs"

options.ssrm.block_row_size = 200

gridjs_service = GridJsService(options)
```

`block_row_size` is both the block size and the threshold. The minimum is **200**; a smaller value is ignored and every sheet keeps the regular path.

### 3. Load the workbook through the streaming call

The SSRM flag and the first block are only added to the streaming response, so the route that opens the workbook writes the JSON to a stream:

```python
@app.route("/GridJs/LoadSpreadsheet", methods=["GET"])
def load_spreadsheet():
    uid = request.args.get("uid", "")
    filename = request.args.get("filename", DEFAULT_WORKBOOK)
    workbook_path = os.path.join(WORKBOOK_DIRECTORY, filename)
    if not os.path.exists(workbook_path):
        return jsonify({"error": "workbook not found"}), 404

    buffer = io.BytesIO()
    gridjs_service.detail_stream_json_with_uid(buffer, workbook_path, uid)
    buffer.seek(0)
    return Response(buffer.read(), mimetype="application/json")
```

### 4. Add the five SSRM routes

Each route calls one service method and returns the same payload as the .NET and Java packages:

```python
def _ssrm_error(error):
    """Map the engine error onto the status code the client expects."""
    message = str(error)
    dotnet_type = message.split("Proxy error(")[1].split(")")[0] if "Proxy error(" in message else ""
    if "QueueFull" in dotnet_type:
        return jsonify({"error": message}), 429
    if "InvalidOperation" in dotnet_type:
        return jsonify({"error": message, "stale": True}), 409
    if "FileNotFound" in dotnet_type:
        return jsonify({"error": message}), 404
    return jsonify({"error": message}), 400


@app.route("/GridJs/SsrmInit", methods=["POST"])
def ssrm_init():
    uid = request.form.get("uid", "")
    sheet_id = request.form.get("sheetId", "")
    if not uid or not sheet_id:
        return jsonify({"error": "uid and sheetId are required"}), 400
    try:
        payload = gridjs_service.ssrm_init(uid, sheet_id, request.form.get("locale", "") or "en")
    except Exception as error:
        return _ssrm_error(error)
    return Response(payload, status=200, mimetype="application/json")


@app.route("/GridJs/SsrmBlock", methods=["GET"])
def ssrm_block():
    uid = request.args.get("uid", "")
    sheet_id = request.args.get("sheetId", "")
    generation_id = request.args.get("generationId", "")
    block_idx = request.args.get("blockIdx", "")
    if not uid or not sheet_id or not block_idx.isdigit():
        return jsonify({"error": "uid, sheetId and a numeric blockIdx are required"}), 400
    try:
        result = gridjs_service.ssrm_block(uid, sheet_id, generation_id, int(block_idx))
    except Exception as error:
        return _ssrm_error(error)

    # The bytes are already compressed by the engine, so they are passed through as they are.
    response = Response(bytes(result.gzip_bytes), status=200, mimetype="application/json")
    response.headers["Content-Encoding"] = "gzip"
    response.headers["X-Ssrm-Generation"] = result.generation_id or ""
    response.headers["X-Ssrm-Current-Generation"] = result.current_generation_id or ""
    response.headers["X-Ssrm-Data-Version"] = str(result.data_version)
    response.headers["X-Ssrm-Metadata-Version"] = str(result.metadata_version)
    return response


@app.route("/GridJs/SsrmBundle", methods=["GET"])
def ssrm_bundle():
    uid = request.args.get("uid", "")
    sheet_id = request.args.get("sheetId", "")
    generation_id = request.args.get("generationId", "")
    if not uid or not sheet_id or not generation_id:
        return jsonify({"error": "uid, sheetId and generationId are required"}), 400
    engine = SsrmEngine.get_or_create()
    try:
        bundle = engine.read_drawing_bundle(uid, sheet_id, generation_id)
    except Exception as error:
        # A replaced session answers 409 and carries the live session id, so the
        # browser can reload the metadata instead of retrying the old one.
        if "InvalidOperation" in str(error):
            current = engine.current_drawing_generation_id(uid, sheet_id) or ""
            return jsonify({"error": "stale generation", "currentGenerationId": current}), 409
        return _ssrm_error(error)
    response = Response(bytes(bundle), status=200, mimetype="application/zip")
    response.headers["X-Ssrm-Generation"] = generation_id
    return response


@app.route("/GridJs/SsrmGenerationStatus", methods=["GET"])
def ssrm_generation_status():
    uid = request.args.get("uid", "")
    sheet_id = request.args.get("sheetId", "")
    if not uid or not sheet_id:
        return jsonify({"error": "uid and sheetId are required"}), 400
    try:
        payload = gridjs_service.ssrm_generation_status(uid, sheet_id)
    except Exception as error:
        return _ssrm_error(error)
    return Response(payload, status=200, mimetype="application/json")


@app.route("/GridJs/SsrmSearch", methods=["POST"])
def ssrm_search():
    uid = request.form.get("uid", "")
    sheet_id = request.form.get("sheetId", "")
    if not uid or not sheet_id:
        return jsonify({"error": "uid and sheetId are required"}), 400
    try:
        result = gridjs_service.ssrm_search(
            uid,
            sheet_id,
            request.form.get("generationId", ""),
            request.form.get("query", ""),
            request.form.get("lookin", "values"),
            request.form.get("within", "sheet"),
            request.form.get("searchBy", "row"),
            (request.form.get("iscasesense", "") or "").lower() in {"1", "true", "yes"},
            (request.form.get("matchwhole", "") or "").lower() in {"1", "true", "yes"},
            int(request.form.get("maxResults", 500) or 500),
        )
    except Exception as error:
        return _ssrm_error(error)

    body = {
        "generationId": result.generation_id or "",
        "currentGenerationId": result.current_generation_id or "",
        "stale": bool(result.stale),
        "total": result.total,
        "returned": result.returned,
        "truncated": bool(result.truncated),
        "sheets": [
            {"sheetId": s.sheet_id, "name": s.name, "generationId": s.generation_id or ""}
            for s in result.sheets
        ],
        "matches": [
            {"sheetId": m.sheet_id, "ri": m.ri, "ci": m.ci, "text": m.text, "hit": m.hit}
            for m in result.matches
        ],
    }
    return jsonify(body), (409 if body["stale"] else 200)
```

`SsrmInit` and `SsrmGenerationStatus` return a JSON string and are passed through as they are; `SsrmBlock` and `SsrmSearch` return an object, so the route builds the body with the key names the browser reads.

### 5. Release the background workers on exit

```python
def shutdown_ssrm() -> None:
    try:
        SsrmEngine.get_or_create().shutdown()
    except Exception:
        pass


atexit.register(shutdown_ssrm)
```

## Client Side

The page loads the GridJs build from unpkg — no npm and no bundler are involved:

```html
<link rel="stylesheet" href="https://unpkg.com/gridjs-spreadsheet/xspreadsheet.css"/>
<script src="https://unpkg.com/gridjs-spreadsheet/xspreadsheet.js"></script>
```

Then build the spreadsheet with the `ssrm` option block:

```javascript
const option = {
    // An SSRM workbook is served read-only, so the sheet is opened in read mode.
    mode: 'read',
    updateMode: 'server',
    updateUrl: '/GridJs/UpdateCell',
    local: 'en',
    // Resolved while the spreadsheet is constructed, so it has to be in the options.
    loadingGif: '/content/img/loading.gif',
    ssrm: {
        initUrl:   '/GridJs/SsrmInit',
        blockUrl:  '/GridJs/SsrmBlock',
        statusUrl: '/GridJs/SsrmGenerationStatus',
        searchUrl: '/GridJs/SsrmSearch',
        bundleUrl: '/GridJs/SsrmBundle',
        overscan: 1,         // extra blocks loaded around the viewport
        concurrency: 4,      // parallel block requests
        cacheBlocks: 40,     // blocks kept in the browser
        debounce: 80         // scroll settling time in milliseconds
    }
};

const xs = x_spreadsheet('#gridjs-demo-uid', option);
```

The four `ssrm` tuning values above are the defaults and are fine for most workbooks; change them only if you need a different behaviour.

Hand the **whole response** to `loadData`, not only its sheets:

```javascript
$.ajax({
    url: '/GridJs/LoadSpreadsheet',
    method: 'GET',
    data: { uid: uid, filename: workbookName },
    dataType: 'text',
    success: function (responseJsonString) {
        const jsondata = JSON.parse(responseJsonString);

        xs = x_spreadsheet('#gridjs-demo-uid', option);
        xs.setImageInfo('/GridJs/ImageUrl', '/GridJs/AddImage', '/GridJs/AddImageByURL',
                        '/GridJs/CopyImage', 1000, '/content/img/loading.gif');
        xs.setFileDownloadInfo('/GridJs/Download');
        xs.setLazyLoadingUrl('/GridJs/LazyLoadingStreamJson');

        // The whole payload is handed to loadData: for an SSRM workbook the client
        // needs the root uniqueid to key its block requests, not just the sheets.
        xs.loadData(jsondata, jsondata.actname)
            .updateCellError(function (msg) { console.error(msg); });
    }
});
```

Passing only the sheet array throws `SSRM envelope requires a non-empty root uniqueid`.

## Endpoints

The five SSRM endpoints sit under the same base route as the other GridJs actions (`/GridJs` in the examples).

| Endpoint | Method | Purpose |
|---|---|---|
| `LoadSpreadsheet` | GET | Opens the workbook. A sheet that qualifies carries `"ssrm": true` and its first block. |
| `SsrmInit` | POST | Starts a session for one sheet and returns its metadata and its first blocks. |
| `SsrmBlock` | GET | Returns one gzip-compressed block of rows. |
| `SsrmSearch` | POST | Searches the sheet on the server. |
| `SsrmBundle` | GET | Returns the zip with the pictures and shapes of the sheet. |
| `SsrmGenerationStatus` | GET | Reports how many blocks have been generated. |

`SsrmInit` and `SsrmSearch` read their parameters from **form fields**, not from a JSON body, and every request identifies the sheet by `sheetId`, which is `"s"` plus the sheet index — `s0` for the first sheet.

## Pictures, Shapes and Charts

The sheet metadata lists the drawings and the row each of them is anchored to. The browser unpacks the bundle once and shows each object when its anchor row comes into view. Charts are different: the chart model is part of the metadata, so a sheet with only charts needs no bundle at all and the bundle request returns **404** for it. That is expected.

## Checking That It Works

Open the page and look at the Network tab. With SSRM you see a small `LoadSpreadsheet` response, one `SsrmBundle` request and a few `SsrmBlock` requests while you scroll. Without SSRM you see one large `LoadSpreadsheet` response and nothing else.

```bash
curl -s "http://127.0.0.1:2022/GridJs/LoadSpreadsheet?filename=report.xlsx&uid=demo-1" \
  | python -c "import json,sys; d=json.load(sys.stdin); print(d['uniqueid'], [(s['name'], s.get('ssrm')) for s in d['data']])"

curl -s -X POST -d "uid=demo-1&sheetId=s0&locale=en" http://127.0.0.1:2022/GridJs/SsrmInit \
  | python -c "import json,sys; d=json.load(sys.stdin); print(d['blockRowSize'], d['rowCount'], d['totalBlocks'])"
```

## Common Issues

| Symptom | Cause |
|---|---|
| One large `LoadSpreadsheet` response, no block traffic | `block_row_size` is below 200, the sheet has fewer rows than the block size, or the workbook was opened with the non-streaming call |
| The downloaded block cannot be read | the framework compressed the response again, or `Content-Encoding: gzip` was left out |
| Every failure answers **500** | the route classifies the error on the exception class name instead of the wrapped exception type |
| `SsrmInit` returns **400** | `uid` or `sheetId` was not sent as form fields, or `sheetId` is not `"s" + index` |
| `SsrmBlock` returns **404** | the browser held an outdated session id, which happens after the workbook was rebuilt |
| `SsrmBundle` returns **404** on a sheet that is otherwise fine | the sheet has no picture or shape, so there is no zip; charts do not need one |
| `SSRM envelope requires a non-empty root uniqueid` | `loadData` was given the sheets array instead of the whole response |
| `content/img/updating.gif` 404 | `loadingGif` was not supplied in the client options |
| The sheet accepts a keystroke and then shows an error | `mode: 'read'` is missing, so the edit reaches a write path that refuses SSRM workbooks |
| An extra *Evaluation Warning* tab and the wrong active sheet | no Aspose.Cells license was found at startup |
| Drawings never appear | the bundle request failed, or the objects are anchored below the area that was loaded |

## Known Limitation

**An SSRM workbook is read-only in 26.12.** The legacy write path refuses any workbook the SSRM engine owns, so the client has to be built with `mode: 'read'`. Without it the sheet looks editable, the first keystroke is rejected, and the error appears in the `updateCellError` handler:

```
POST /GridJs/UpdateCell  ->  200
{"Error":"Workbook '…' is owned by SSRM; use SsrmApplyOperationsAsync."}
```

## See Also

- [GridJs Basics](/python-net/aspose-cells-gridjs/basics/) - General setup and configuration
- [Lazy Loading](/python-net/aspose-cells-gridjs/how-to-do-lazy-loading/) - The lighter alternative to SSRM
- [Settings for GridJs](/python-net/aspose-cells-gridjs/settings/) - All server options
- [Examples_GridJs_SSRM](https://github.com/aspose-cells/Aspose.Cells.Grid-for-Python-via-.NET) - Runnable Flask example with a sample workbook
