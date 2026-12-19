---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol.McpDocumentOptions
example:
- *content
---
Use `McpDocumentOptions` to make the documented contract match the MCP server you map. The example moves the endpoint, names its tag and selects an earlier MCP revision. It keeps the default stateless session mode, so only `POST` is documented.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Text.Json.Nodes;
using System.Threading.Tasks;
using Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddEndpointsApiExplorer();
        builder.Services.AddSwaggerGen(options => options.AddMcpServer((McpDocumentOptions mcp) =>
        {
            mcp.Pattern = "/api/mcp";
            mcp.TagName = "AI Tools";
            mcp.IncludeTools = false;
            mcp.Version = "2025-11-25";
        }));

        await using var app = builder.Build();
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        foreach (var path in document["paths"].AsObject())
        {
            Console.WriteLine($"{path.Key}: {string.Join(", ", path.Value.AsObject().Select(operation => operation.Key).Where(key => key is "get" or "post" or "delete").Order())}");
        }
        Console.WriteLine($"Tag: {document["paths"]["/api/mcp"]["post"]["tags"][0]}");
        await app.StopAsync();

        // /api/mcp: post
        // Tag: AI Tools
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="f0f3e5e07bec101a0609d0be"><a href="~/run-actions/f0f3e5e07bec101a0609d0be/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/f0f3e5e07bec101a0609d0be/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

Each property of `McpDocumentOptions` controls how MCP endpoints appear in the OpenAPI document:
- **Pattern:** The HTTP route for MCP requests (default: `/mcp`).
- **TagName:** The OpenAPI tag grouping MCP operations (default: `MCP`).
- **IncludeTools:** Enables automatic tool discovery and documentation (default: `true`).
- **Version:** Selects the MCP specification revision documented by the filter (default: `2026-07-28`). Supported values are `2026-07-28`, `2025-11-25`, `2025-06-18`, `2025-03-26`, and `2024-11-05`.
- **SessionMode:** Must match the `HttpServerTransportOptions.SessionMode` used by `MapMcp`; defaults to `HttpServerSessionMode.Stateless`. Stateless mode documents only `POST`, while stateful and hybrid modes also document the session `GET` and `DELETE` operations.
- **EnableLegacySse:** Includes legacy HTTP+SSE transport endpoints alongside a Streamable HTTP revision (default: `false`). The 2024-11-05 selection documents the legacy `/sse` and `/message` endpoints as its primary transport.

Call `ValidateOptions` to verify the configured options. It throws `InvalidOperationException` when `Version` is blank or is not one of the five supported MCP specification revisions.
