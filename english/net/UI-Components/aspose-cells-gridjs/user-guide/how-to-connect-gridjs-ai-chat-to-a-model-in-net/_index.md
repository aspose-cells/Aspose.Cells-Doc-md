---
title: How to connect GridJS AI Chat to a model in .NET
description: Connect GridJS 26.12 AI Chat to a Chat Completions model in ASP.NET Core, authorize workbook access, and verify text and image requests.
keywords: GridJS, GridJS 26.12, Excel AI, AI Chat, ASP.NET Core, GridJsChatControllerBase, IGridJsChatModel, workbook authorization, Chat Completions
type: docs
weight: 1
url: /net/aspose-cells-gridjs/user-guide/how-to-connect-gridjs-ai-chat-to-a-model-in-net/
---

## Introduction

AI Chat requires GridJS **26.12.0 or later** on both the server and the browser. Use compatible releases of `Aspose.Cells.GridJs` and `gridjs-spreadsheet`.

The browser reads the selection and runs workbook tools. The ASP.NET Core application checks access to the workbook ID, sends the conversation and tool definitions to the model, and returns the assistant message. When the model requests a tool, GridJS sends the tool result in a later request. Worksheet edits still go through the application's existing GridJS update endpoint. Panel behavior is covered in [How to configure and use AI Chat in GridJS](/cells/net/aspose-cells-gridjs/user-guide/how-to-configure-and-use-ai-chat-in-gridjs/).

## Download the demo

To download the complete .NET AI Chat demo, select **Code** > **Download ZIP** in the official GitHub repository. Extract the archive, open `Examples_GridJs_AIChat`, and follow its README to configure your model and run the demo. [GitHub repository](https://github.com/aspose-cells/Aspose.Cells.Grid-for-.NET) · [AI Chat demo](https://github.com/aspose-cells/Aspose.Cells.Grid-for-.NET/tree/main/Examples_GridJs_AIChat)

## How to use

### 1. Install or update the NuGet packages

Start with the .NET 6 MVC example. Run the commands from `Examples_GridJs`, which contains `gridjs-demo-.net6.csproj`, `Startup.cs`, and `wwwroot/xspread`. The chat API is `Aspose.Cells.GridJs.GridJsChatControllerBase` and `Aspose.Cells.GridJs.IGridJsChatModel`. [Official GridJS examples](https://github.com/aspose-cells/Aspose.Cells.Grid-for-.NET)

Run these commands from the project directory. The install commands omit `--version` so NuGet selects the latest compatible stable versions from the project's configured sources. [Aspose.Cells on NuGet](https://www.nuget.org/packages/Aspose.Cells) · [Aspose.Cells.GridJs on NuGet](https://www.nuget.org/packages/Aspose.Cells.GridJs)

```shell
dotnet add gridjs-demo-.net6.csproj package Aspose.Cells
dotnet add gridjs-demo-.net6.csproj package Aspose.Cells.GridJs
dotnet list gridjs-demo-.net6.csproj package
```

The public `Aspose.Cells` and `Aspose.Cells.GridJs` packages at `26.12.0` were used to verify this backend. Check that the resolved GridJS version is at least `26.12.0`. The example already references `Newtonsoft.Json`, which the adapter uses. Obtain the browser assets separately in step 6. [Aspose.Cells.GridJs 26.12.0 on NuGet](https://www.nuget.org/packages/Aspose.Cells.GridJs/26.12.0)

For a local run, set the workbook, upload, and cache paths in `Models/TestConfig.cs` to directories the app can use. The official example uses `/app` paths for its container. To run from the project directory, add `using System.IO;` and set the three fields in `TestConfig` as follows.

```csharp
internal static string ListDir = Path.GetFullPath("wb");
internal static string TempDir = Directory.CreateDirectory("grid_cache").FullName;
internal static string UploadDir = Directory.CreateDirectory("uploads").FullName;
```

### 2. Configure the model

Use a Chat Completions URL that accepts `messages` and `tools` and returns one JSON object. The adapter sends `stream: false` and reads `choices[0].message`. Start with a text model that can call tools. Image questions need a model that accepts image input.

The launch profile in step 7 sets `ASPNETCORE_ENVIRONMENT` to Development. Keys in `appsettings.Development.json` then override the same keys in `appsettings.json`. Put the settings below in `appsettings.Development.json` for this profile. A host that runs outside Development reads `appsettings.json` instead.

```json
{
  "GridJsChat": {
    "ModelUrl": "https://model.example.com/v1/chat/completions",
    "Model": "your-chat-model",
    "EnableImageUnderstanding": false,
    "VisionModel": "",
    "ModelTimeoutMs": 30000
  }
}
```

`ModelUrl` is the service's full Chat Completions URL. `Model` is the model ID that service expects. Set both values, or leave both empty. Chat returns `503` when both are empty. The application validates the pair, the HTTP or HTTPS URL, and the positive timeout when it first reads the chat options. `ModelTimeoutMs` limits each model request. An empty `VisionModel` uses `Model`. Leave image understanding off until step 8.

`GridJsChat:Prompt` is optional. On text requests the adapter inserts it ahead of the system message the GridJS client already sends. Leave it unset unless you need that extra instruction.

When `GridJsChat:ApiKey` is non-empty, the adapter sends it as `Authorization: Bearer`. A service that expects a different header needs that header set in `WorkbookChatModel`. Keep the key out of both JSON files. The example project already has a user-secrets ID, and user secrets load in the Development environment used by this launch profile.

```shell
dotnet user-secrets set "GridJsChat:ApiKey" "YOUR_MODEL_API_KEY" --project gridjs-demo-.net6.csproj
```

For a host that does not run as Development, set `GridJsChat__ApiKey` in the process environment. [ASP.NET Core app secrets](https://learn.microsoft.com/en-us/aspnet/core/security/app-secrets)

### 3. Implement the model adapter

Add `Models/WorkbookChatModel.cs`. Each call performs one model request and returns the assistant message as JSON. GridJS uses the tool call IDs in that message to match later tool results.

The client accepts the message when `role` is `assistant`. A final answer also needs `content` as a non-empty string. Each tool call needs a string `id` and string `function.arguments`. The sample fills a missing role, joins text parts into one `content` string, and serializes object-valued arguments. Image calls set `max_tokens` to 2048. Remove or rename that property when the vision model rejects it. `ModelTimeoutMs` cancels the request. The HTTP client timeout is disabled so it does not stop the call first.

```csharp
using System;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using Aspose.Cells.GridJs;
using Microsoft.Extensions.Options;
using Newtonsoft.Json;
using Newtonsoft.Json.Linq;

namespace GridJsExample.Chat
{
    public sealed class WorkbookChatSettings
    {
        public string ModelUrl { get; set; }
        public string Model { get; set; }
        public bool EnableImageUnderstanding { get; set; }
        public string VisionModel { get; set; }
        public string ApiKey { get; set; }
        public string Prompt { get; set; }
        public int ModelTimeoutMs { get; set; } = 30000;

        public string EffectiveVisionModel => string.IsNullOrEmpty(VisionModel) ? Model : VisionModel.Trim();

        public bool HasModel => !string.IsNullOrEmpty(ModelUrl) && !string.IsNullOrEmpty(Model);

        public Uri GetModelEndpoint()
        {
            if (!Uri.TryCreate(ModelUrl, UriKind.Absolute, out var url) ||
                (url.Scheme != Uri.UriSchemeHttps && url.Scheme != Uri.UriSchemeHttp))
                throw new InvalidOperationException("GridJsChat:ModelUrl must be a full HTTP or HTTPS request URL.");
            return url;
        }
    }

    public sealed class WorkbookChatModel : IGridJsChatModel
    {
        private readonly HttpClient http;
        private readonly WorkbookChatSettings settings;
        private readonly bool isVision;

        public WorkbookChatModel(HttpClient http, IOptions<WorkbookChatSettings> settings)
            : this(http, settings.Value, false)
        {
        }

        private WorkbookChatModel(HttpClient http, WorkbookChatSettings settings, bool isVision)
        {
            this.http = http;
            this.settings = settings;
            this.isVision = isVision;
        }

        public IGridJsChatModel ForVision() => new WorkbookChatModel(http, settings, true);

        public async Task<string> CompleteAsync(
            string messagesJson, string toolsJson, CancellationToken cancellationToken)
        {
            using var deadline = CancellationTokenSource.CreateLinkedTokenSource(cancellationToken);
            deadline.CancelAfter(settings.ModelTimeoutMs);
            var messages = JArray.Parse(messagesJson);
            if (!isVision && !string.IsNullOrEmpty(settings.Prompt))
                messages.Insert(0, new JObject { ["role"] = "system", ["content"] = settings.Prompt });
            var payload = new JObject
            {
                ["model"] = isVision ? settings.EffectiveVisionModel : settings.Model,
                ["messages"] = messages,
                ["stream"] = false
            };
            if (isVision) payload["max_tokens"] = 2048;
            var tools = JArray.Parse(toolsJson);
            if (tools.Count > 0) payload["tools"] = tools;
            var json = payload.ToString(Formatting.None);
            using var message = new HttpRequestMessage(HttpMethod.Post, settings.GetModelEndpoint())
            {
                Content = new StringContent(json, Encoding.UTF8, "application/json")
            };
            if (!string.IsNullOrEmpty(settings.ApiKey))
                message.Headers.Authorization = new AuthenticationHeaderValue("Bearer", settings.ApiKey);

            using var response = await http.SendAsync(message, deadline.Token);
            response.EnsureSuccessStatusCode();
            var reply = JObject.Parse(await response.Content.ReadAsStringAsync(deadline.Token));
            return NormalizeAssistant(reply).ToString(Formatting.None);
        }

        private static JObject NormalizeAssistant(JObject reply)
        {
            var assistant = reply["choices"]?[0]?["message"] as JObject;
            if (assistant == null)
                throw new InvalidOperationException("Model response has no assistant message.");
            if (assistant["role"] == null || assistant["role"].Type == JTokenType.Null)
                assistant["role"] = "assistant";
            if (assistant["content"] is JArray parts)
            {
                var text = new StringBuilder();
                foreach (var part in parts)
                {
                    if (part is JObject item && item["text"]?.Type == JTokenType.String)
                        text.Append((string)item["text"]);
                }
                assistant["content"] = text.ToString();
            }
            if (assistant["tool_calls"] is JArray calls)
            {
                foreach (var call in calls)
                {
                    if (call is JObject item && item["function"] is JObject function)
                    {
                        var arguments = function["arguments"];
                        if (arguments != null && arguments.Type != JTokenType.String && arguments.Type != JTokenType.Null)
                            function["arguments"] = arguments.ToString(Formatting.None);
                    }
                }
            }
            return assistant;
        }
    }
}
```

### 4. Add the chat controller and workbook authorization

Add `Controllers/ExcelChatController.cs`. `GridJsChatControllerBase` supplies the actions under the route prefix you choose. `CanAccessWorkbook` allows or refuses chat for that workbook ID. `ResolveChatModel` returns the text adapter, or `null` when no model is configured, which makes the completion request return `503`. `ResolveVisionModel` returns an image adapter only when image understanding is enabled.

The cookie at the bottom of this file is the example's browser grant. It stores the new workbook ID and at most 15 earlier IDs, and it expires after 8 hours. An application with users should keep its existing sign-in and check that user's permission in `CanAccessWorkbook`. Apply the same permission on the load, update, and export endpoints. Selection text, tool results, and attached images are sent to the configured model service. [Resource-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased)

```csharp
using System;
using System.Linq;
using System.Security.Claims;
using System.Threading.Tasks;
using Aspose.Cells.GridJs;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using Microsoft.Extensions.Options;

namespace GridJsExample.Chat
{
    [Route("api/excel/chat")]
    [Authorize(AuthenticationSchemes = WorkbookChatAccess.Scheme)]
    public sealed class ExcelChatController : GridJsChatControllerBase
    {
        private readonly WorkbookChatModel model;
        private readonly WorkbookChatSettings settings;

        public ExcelChatController(WorkbookChatModel model,
            IOptions<WorkbookChatSettings> settings)
        {
            this.model = model;
            this.settings = settings.Value;
        }

        public override ForbidResult Forbid() => base.Forbid(WorkbookChatAccess.Scheme);

        protected override bool CanAccessWorkbook(string workbookId)
        {
            return User.HasClaim(WorkbookChatAccess.WorkbookClaim, workbookId);
        }

        protected override IGridJsChatModel ResolveChatModel(string workbookId)
        {
            return settings.HasModel ? model : null;
        }

        protected override IGridJsChatModel ResolveVisionModel(string workbookId)
        {
            return settings.HasModel && settings.EnableImageUnderstanding ? model.ForVision() : null;
        }
    }

    internal static class WorkbookChatAccess
    {
        internal const string Scheme = "GridJsWorkbook";
        internal const string WorkbookClaim = "gridjs:chat:workbook";

        internal static async Task GrantAsync(HttpContext context, string uid)
        {
            var current = await context.AuthenticateAsync(Scheme);
            var owner = current.Principal?.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? Guid.NewGuid().ToString("N");
            var grants = (current.Principal?.FindAll(WorkbookClaim) ?? Enumerable.Empty<Claim>())
                .Where(claim => claim.Value != uid)
                .TakeLast(15);

            var identity = new ClaimsIdentity(Scheme);
            identity.AddClaim(new Claim(ClaimTypes.NameIdentifier, owner));
            identity.AddClaims(grants);
            identity.AddClaim(new Claim(WorkbookClaim, uid));
            await context.SignInAsync(Scheme, new ClaimsPrincipal(identity));
        }
    }
}
```

Grant that cookie when the application opens a workbook, using the same UID the page will load. In the example, the workbook list selects **permanent url load demo** by default, so a list click opens `uidload.html` through `Uidtml`. The other list option opens `index.html` through `Xspreadtml`. `Upload` saves the file and then opens it. Replace those three actions with the members below. `TestConfig.ListDir` and `TestConfig.UploadDir` are the example's workbook and upload directories.

```csharp
[HttpPost]
public async Task<ActionResult> Upload(IFormFile file)
{
    if (file == null || file.Length == 0)
    {
        return Content("No file selected.");
    }

    var filename = Path.GetFileName(file.FileName);
    var filePath = Path.Combine(TestConfig.UploadDir, filename);

    using (var stream = new FileStream(filePath, FileMode.Create))
    {
        await file.CopyToAsync(stream);
    }

    bool permanent = HttpContext.Request.Form["demotype"] == "1";
    return await OpenWorkbook(filename, permanent, true);
}

public Task<ActionResult> Xspreadtml(string filename) => OpenWorkbook(filename, false, false);

public Task<ActionResult> Uidtml(string filename) => OpenWorkbook(filename, true, false);

private async Task<ActionResult> OpenWorkbook(string filename, bool permanent, bool uploaded)
{
    string directory = uploaded ? TestConfig.UploadDir : TestConfig.ListDir;
    if (string.IsNullOrEmpty(filename) || Path.GetFileName(filename) != filename ||
        !System.IO.File.Exists(Path.Combine(directory, filename)))
        return NotFound();

    string uid = permanent ? GridJsWorkbook.GetUidForFile(filename) : Guid.NewGuid().ToString();
    await GridJsExample.Chat.WorkbookChatAccess.GrantAsync(HttpContext, uid);
    string page = permanent ? "uidload" : "index";
    return Redirect("~/xspread/" + page + ".html?file=" + Uri.EscapeDataString(filename)
        + "&uid=" + Uri.EscapeDataString(uid) + (uploaded ? "&fromUpload=1" : ""));
}
```

### 5. Register the services and authentication middleware

Add `Models/ExcelChatRegistration.cs`. It binds `GridJsChat`, registers the model HTTP client, and configures the example's workbook cookie. This registration matches the example, which has no other authentication scheme. In a host that already calls `AddAuthentication`, add the `GridJsWorkbook` cookie on that builder and leave the existing default scheme unchanged.

```csharp
using System;
using System.Net.Http;
using System.Threading.Tasks;
using Aspose.Cells.GridJs;
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Configuration;
using Microsoft.Extensions.DependencyInjection;

namespace GridJsExample.Chat
{
    public static class ExcelChatRegistration
    {
        public static void AddExcelChat(this IServiceCollection services, IConfiguration configuration)
        {
            services.AddOptions<WorkbookChatSettings>()
                .Bind(configuration.GetSection("GridJsChat"))
                .Validate(settings => string.IsNullOrEmpty(settings.ModelUrl) == string.IsNullOrEmpty(settings.Model),
                    "Configure both GridJsChat:ModelUrl and GridJsChat:Model.")
                .Validate(settings => !settings.HasModel ||
                    (Uri.TryCreate(settings.ModelUrl, UriKind.Absolute, out var url) &&
                        (url.Scheme == Uri.UriSchemeHttp || url.Scheme == Uri.UriSchemeHttps)),
                    "GridJsChat:ModelUrl must be a full HTTP or HTTPS request URL.")
                .Validate(settings => settings.ModelTimeoutMs > 0, "GridJsChat:ModelTimeoutMs must be positive.");
            services.AddHttpClient<WorkbookChatModel>(client =>
                {
                    client.Timeout = System.Threading.Timeout.InfiniteTimeSpan;
                    client.MaxResponseContentBufferSize = 1048576;
                })
                .ConfigurePrimaryHttpMessageHandler(() => new System.Net.Http.HttpClientHandler { AllowAutoRedirect = false });

            services.AddAuthentication()
                .AddCookie(WorkbookChatAccess.Scheme, options =>
                {
                    options.Cookie.Name = "GridJsWorkbookChat";
                    options.Cookie.IsEssential = true;
                    options.Cookie.SameSite = SameSiteMode.Strict;
                    options.ExpireTimeSpan = TimeSpan.FromHours(8);
                    options.Events.OnRedirectToLogin = context =>
                    {
                        context.Response.StatusCode = StatusCodes.Status401Unauthorized;
                        return Task.CompletedTask;
                    };
                    options.Events.OnRedirectToAccessDenied = context =>
                    {
                        context.Response.StatusCode = StatusCodes.Status403Forbidden;
                        return Task.CompletedTask;
                    };
                });
        }
    }
}
```

In `Startup.cs`, add `using GridJsExample.Chat;` with the other imports, then call the extension inside `ConfigureServices`. Keep the existing GridJS and MVC registration in that method.

```csharp
services.AddExcelChat(Configuration);
```

The example turns endpoint routing off and uses `UseMvc`. Put `app.UseAuthentication()` immediately before that call. A host that uses endpoint routing calls `UseAuthentication` and `UseAuthorization` before `MapControllers`.

```csharp
app.UseAuthentication();
app.UseMvc(routes =>
{
    routes.MapRoute(
        name: "default",
        template: "{controller=Home}/{action=Index}/{id?}");
});
```

### 6. Connect the workbook page

#### Load the browser assets

In the `<head>` of both pages, load the published GridJS stylesheet and script before the workbook initialization code. Use one reference to each asset and keep the pages' other scripts. The CDN URLs below resolve to the latest published client version.

```html
<link rel="stylesheet" href="https://unpkg.com/gridjs-spreadsheet/xspreadsheet.css">
<script src="https://unpkg.com/gridjs-spreadsheet/xspreadsheet.js"></script>
```

Check the resolved version of both files in the browser's Network tab. The NuGet and npm release schedules are independent. If the CDN still serves a version earlier than `26.12.0`, the workbook page can load, but **Excel AI** will be unavailable with that client. To keep a tested deployment reproducible, pin both URLs to the same compatible npm version. [gridjs-spreadsheet versions on npm](https://www.npmjs.com/package/gridjs-spreadsheet?activeTab=versions)

If you already have a compatible browser build with AI Chat, you can serve its `xspreadsheet.js`, `xspreadsheet.css`, and companion assets from `wwwroot/xspread`. Use `./xspreadsheet.js` and `./xspreadsheet.css` in both HTML files for that setup.

#### Connect AI Chat to the workbook UID

Keep the workbook page and `/api/excel/chat` on the same origin. The sample cookie is `SameSite=Strict`, and the browser sends it only to that origin. The chat route uses this cookie. It does not accept the GridJS `token` option as a chat credential.

`aiChat.endpoint` is the route prefix. The browser appends `/completions`, `/capabilities`, or `/vision`. Completions put the workbook ID in the JSON body. Capabilities and vision pass it as the `workbookId` query parameter. `GridJsChat:ModelUrl` is the upstream URL used by the C# adapter.

In `wwwroot/xspread/index.html` and `wwwroot/xspread/uidload.html`, add these properties to the options passed to `x_spreadsheet`. On `index.html`, add them in both `loadNormalContext` and `loadWithCustomContextMenu`. Keep the existing update URL and other options. `semanticAutomation` has to be enabled: the chat client waits for that runtime before it sends a question. After `loadData`, keep the example's `setUniqueId(jsondata.uniqueid)` call. That value has to be the UID granted in `OpenWorkbook`. A page setup for a new workbook view is shown in [How to configure and use AI Chat in GridJS](/cells/net/aspose-cells-gridjs/user-guide/how-to-configure-and-use-ai-chat-in-gridjs/).

```javascript
semanticAutomation: { enabled: true },
aiChat: { enabled: true, endpoint: '/api/excel/chat' }
```

Send `fromUpload=1` for an uploaded workbook and omit the parameter for a workbook opened from the list. Update both pages. The default list action opens `uidload.html`.

In `index.html`, build the workbook JSON URL with the granted UID:

```javascript
const pageParameters = new URLSearchParams(window.location.search);
const uid = pageParameters.get('uid');
const workbookUrl = new URL(
  uid ? '/GridJs2/DetailStreamJsonWithUid' : '/GridJs2/DetailStreamJson',
  window.location.origin
);
workbookUrl.searchParams.set('filename', pageParameters.get('file') || '');
if (uid) workbookUrl.searchParams.set('uid', uid);
if (pageParameters.get('fromUpload') === '1') {
  workbookUrl.searchParams.set('fromUpload', '1');
}
const jsonurl = workbookUrl.toString();
```

In `uidload.html`, request the UID route with the granted UID:

```javascript
const pageParameters = new URLSearchParams(window.location.search);
const workbookUrl = new URL('/GridJs2/DetailStreamJsonWithUid', window.location.origin);
const uid = pageParameters.get('uid');
workbookUrl.searchParams.set('filename', pageParameters.get('file') || '');
if (uid) workbookUrl.searchParams.set('uid', uid);
if (pageParameters.get('fromUpload') === '1') {
  workbookUrl.searchParams.set('fromUpload', '1');
}
const jsonurl = workbookUrl.toString();
```

### 7. Verify the connection

Set the model URL and model ID in the configuration file that this launch profile actually reads, then start the example:

```shell
dotnet run --project gridjs-demo-.net6.csproj --launch-profile gridjs_demo_.netcore
```

1. Open `https://localhost:5001/`. This profile also listens on `http://localhost:5000` and redirects to HTTPS. Trust the development certificate for that site.
2. Open `SampleExcel.xlsx` from the workbook list, or upload a small workbook with known values. Permanent load is selected by default. The open action grants the UID and redirects to the workbook page. You can run the capability check in step 5 as soon as the application grants the UID. For the panel checks, confirm that the Network tab shows browser assets with AI Chat support.
3. Select a populated cell and ask **Excel AI** for the cell address and displayed value. `POST /api/excel/chat/completions` returns `200` with a `message` object whose `role` is `assistant`. The answer and its worksheet reference match the workbook.
4. Ask for the displayed value of a known cell outside the selection. A tool call returns `message.tool_calls`. The next completion includes a `tool` message whose `tool_call_id` matches that call. The final answer matches the target cell.
5. In a new private window, request `/api/excel/chat/capabilities?workbookId=<uid>` with the UID from the workbook page. Before that window opens the workbook, the response is `401`. In the authorized window, the same UID returns `200`. An ID that this session was not granted returns `403`.
6. Ask for a small table and use **Write to new sheet at A1** on the reply. Reload the same workbook URL and check that the new sheet and the written values are still present.

### 8. Enable image questions

In the same configuration file that supplies `ModelUrl`, set `GridJsChat:EnableImageUnderstanding` to `true`. When the image model uses a different ID at the same URL, set `GridJsChat:VisionModel`. Restart the application so it reads the updated options, then reopen the workbook. `GET /api/excel/chat/capabilities?workbookId=<uid>` then reports `imageUnderstanding: true` and `maxImageBytes: 4194304`.

Attach a PNG or JPEG up to 4 MiB and ask about a visible value. The browser posts the image and the question as multipart form data to `POST /api/excel/chat/vision?workbookId=<uid>`. The adapter's string `content` comes back as `evidence`, and GridJS includes that text in the next completion. Compare the answer with the image. A model timeout returns `504`. An upstream model failure or a reply without usable text returns `502`.

## Common Questions

| Symptom | What to check |
|---|---|
| **Excel AI** is missing | The loaded `xspreadsheet.js` and the server DLL are both from release 26.12 or later. The active initialization path sets `aiChat.enabled` and `semanticAutomation.enabled` to `true`. |
| The panel shows **Demo · Sample data** | Set `aiChat.endpoint` to the chat route prefix and reload the page. |
| The workbook list opens an error | Update `uidload.html` as well as `index.html`. The default list action uses `uidload.html`. Omit `fromUpload` unless its value is `1`. |
| The chat route returns `404` | MVC discovers `ExcelChatController`. `aiChat.endpoint` is the route prefix `/api/excel/chat`, not a URL that already ends in `/completions`. |
| The chat route returns `401` or `403` | For `401`, check the cookie and `UseAuthentication`. For `403`, the workbook ID in the request must be a UID granted for this browser, and `setUniqueId` must use that same UID. |
| Model settings have no effect | This launch profile runs as Development. `appsettings.Development.json` overrides `GridJsChat` keys from `appsettings.json`. Restart the application after changing the settings. |
| Completions return `503` | The effective `GridJsChat:ModelUrl` and `GridJsChat:Model` are empty, so the sample has no text model. |
| Completions return `500` | Check the model URL, bearer key, HTTP status, timeout, and response body. The body has to be one JSON object with `choices[0].message`. |
| The question waits, then fails | Enable `semanticAutomation`, and call `setUniqueId` with `jsondata.uniqueid` after the workbook loads. |
| Text works, but **Attach image** is missing | For this UID, capabilities must report `imageUnderstanding: true`. Set the flag in the configuration file that is in effect. |
| An image request fails after the button appears | Check that the vision model accepts image input and returns text. Adjust `max_tokens` if the model rejects it. Leave `ApiKey` empty for a service that accepts unauthenticated calls. If the service requires a different authentication header, set that header in `WorkbookChatModel`. |
