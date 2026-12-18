---
title: Using SSRM (Server-Side Row Model)
type: docs
weight: 260
url: /java/aspose-cells-gridjs/ssrm/
keywords: GridJs, SSRM, large worksheet, virtual scrolling, server-side rendering, row blocks, server-side search
description: This article describes how to use the Server-Side Row Model (SSRM) in Aspose.Cells GridJs for Java to open very large worksheets as row blocks instead of one huge JSON payload.
ai_search_scope: cells_java
ai_search_endpoint: "https://docsearch.api.aspose.cloud/ask"
---

# Using SSRM (Server-Side Row Model)

## Overview

By default GridJs sends a whole worksheet to the browser as one JSON payload. With a few hundred rows that is fine; with tens of thousands of rows the first response becomes very large, the browser keeps every cell in memory, and scrolling and searching slow down.

**SSRM (Server-Side Row Model)** solves this. The server splits the worksheet into **row blocks** and sends only the blocks near the visible area. Scrolling asks for more blocks, search runs on the server over rows the browser never received, and pictures and shapes arrive in a small zip that is mounted when their anchor row scrolls into view.

SSRM requires Aspose.Cells GridJs **26.12** or newer on the server and the `gridjs-spreadsheet` browser build **26.12** or newer on the client.

## What You Have to Change

SSRM adds no new controller code. If you already have a GridJs application, there are only **three changes on the server** and **one on the client**:

| Where | Change |
|---|---|
| Service registration | Set `ssrm.setBlockRowSize(200)` |
| Workbook loading | Use the streaming call `detailStreamJsonWithUid` instead of the string-returning one |
| Configuration | Keep the response compression off |
| Client options | Add the `ssrm` block, and build the spreadsheet with `mode: 'read'` |

A sheet is served as blocks when it holds at least `blockRowSize` data rows; smaller sheets of the same workbook keep working exactly as before, so you do not have to split the file.

## Server Side

### 1. Add the library

GridJs for Java is published from the Aspose Maven repository; the GridJs extension is the `gridjs` classifier of the same artifact.

```xml
<repository>
    <id>AsposeJavaAPI</id>
    <url>https://releases.aspose.com/java/repo/</url>
</repository>

<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <version>26.12</version>
</dependency>
<dependency>
    <groupId>com.aspose</groupId>
    <artifactId>aspose-cells</artifactId>
    <classifier>gridjs</classifier>
    <version>26.12</version>
</dependency>
```

### 2. Register the service with a block size

```java
@Bean
public GridJsOptions gridJsOptions(@Value("${gridjs.cache-directory}") String cacheDirectory) {
    GridJsOptions options = new GridJsOptions();
    options.setFileCacheDirectory(cacheDirectory);
    options.setBaseRouteName("/GridJs");

    SsrmOptions ssrm = options.getSsrm();
    ssrm.setBlockRowSize(SsrmOptions.MIN_BLOCK_ROW_SIZE);   // 200
    options.setSsrm(ssrm);

    return options;
}
```

`blockRowSize` is both the block size and the threshold. The minimum is **200**; a smaller value is ignored and every sheet keeps the regular path.

### 3. Load the workbook through the streaming call

The SSRM flag and the first block are only added to the streaming response, so the action that opens the workbook writes straight to the servlet output stream:

```java
@RestController
@RequestMapping({"/GridJs", "/GridJs2"})
public class GridJsController extends GridJsControllerBase {
    private final Path workbookDirectory;

    @Autowired
    public GridJsController(GridJsService gridJsService,
                            @Value("${gridjs.workbook-directory}") String workbookDirectory) {
        super(gridJsService);
        this.workbookDirectory = Paths.get(workbookDirectory).toAbsolutePath().normalize();
    }

    @GetMapping("/LoadSpreadsheet")
    public void loadSpreadsheet(@RequestParam String filename,
                                @RequestParam String uid,
                                HttpServletResponse response) throws Exception {
        // The file name must not contain a directory path.
        Path file = workbookDirectory.resolve(Paths.get(filename).getFileName());
        if (!Files.isRegularFile(file)) {
            response.sendError(HttpServletResponse.SC_NOT_FOUND, "Workbook '" + filename + "' was not found.");
            return;
        }

        response.setContentType("text/plain; charset=UTF-8");
        try (OutputStream out = response.getOutputStream()) {
            _gridJsService.detailStreamJsonWithUid(out, file.toString(), uid);
            out.flush();
        }
    }
}
```

`GridJsControllerBase` already carries the SSRM endpoints, so no route has to be written by hand. It uses the `javax.servlet` API; on Spring Boot 3.x extend `GridJsJakartaControllerBase` instead.

### 4. Keep the response compression off

The block endpoint already returns compressed bytes, and a second compression pass makes them unreadable:

```properties
server.compression.enabled=false
```

Release the background workers when the application stops, so their temporary files disappear right away:

```java
@PreDestroy
public void shutdownSsrmEngine() {
    try {
        SsrmEngine.getOrCreate().shutdown();
    } catch (Exception ignored) {
    }
}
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
    url: `/GridJs/LoadSpreadsheet?filename=${encodeURIComponent(workbookName)}&uid=${uid}`,
    method: 'GET',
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

The five SSRM endpoints sit under the same base route as the other GridJs actions (`/GridJs` in the examples) and are also served under `/GridJs2`.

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
curl -s "http://127.0.0.1:8080/GridJs/LoadSpreadsheet?filename=report.xlsx&uid=demo-1" \
  | python -c "import json,sys; d=json.load(sys.stdin); print(d['uniqueid'], [(s['name'], s.get('ssrm')) for s in d['data']])"

curl -s -X POST -d "uid=demo-1&sheetId=s0&locale=en" http://127.0.0.1:8080/GridJs/SsrmInit \
  | python -c "import json,sys; d=json.load(sys.stdin); print(d['blockRowSize'], d['rowCount'], d['totalBlocks'])"
```

## Common Issues

| Symptom | Cause |
|---|---|
| One large `LoadSpreadsheet` response, no block traffic | `blockRowSize` is below 200, the sheet has fewer rows than the block size, or the workbook was opened with the non-streaming call |
| The downloaded block cannot be read | `server.compression.enabled` was turned on, so the compressed block is compressed twice |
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

- [GridJs Basics](/java/aspose-cells-gridjs/basics/) - General setup and configuration
- [Lazy Loading](/java/aspose-cells-gridjs/how-to-do-lazy-loading/) - The lighter alternative to SSRM
- [Settings for GridJs](/java/aspose-cells-gridjs/settings/) - All server options
- [Examples_GridJs_SSRM](https://github.com/aspose-cells/Aspose.Cells.Grid-for-Java) - Runnable Spring Boot example with a sample workbook
