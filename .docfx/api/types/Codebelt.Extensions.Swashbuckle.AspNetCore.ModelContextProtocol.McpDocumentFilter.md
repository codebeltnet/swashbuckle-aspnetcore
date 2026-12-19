---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol.McpDocumentFilter
example:
- *content
---
`McpDocumentFilter` adds the operations of an MCP server to the generated document. `AddMcpServer` registers it for you. Register the filter directly when you already have an `McpDocumentOptions` instance to share. The example documents a stateful server, so the session operations are included.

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
using ModelContextProtocol.AspNetCore;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddEndpointsApiExplorer();
        builder.Services.AddSwaggerGen(options =>
        {
            options.AddDocumentFilterInstance(new McpDocumentFilter(new McpDocumentOptions
            {
                Pattern = "/api/mcp",
                SessionMode = HttpServerSessionMode.Stateful,
                Version = "2025-11-25"
            }));
        });

        await using var app = builder.Build();
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        foreach (var path in document["paths"].AsObject())
        {
            Console.WriteLine($"{path.Key}: {string.Join(", ", path.Value.AsObject().Select(operation => operation.Key).Where(key => key is "get" or "post" or "delete").Order())}");
        }
        await app.StopAsync();

        // /api/mcp: delete, get, post
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7d74f914879f497ca37c89dd"><a href="~/run-actions/7d74f914879f497ca37c89dd/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7d74f914879f497ca37c89dd/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

When `McpDocumentFilter` is applied during OpenAPI document generation, it uses `McpDocumentOptions.Version` to select the MCP contract. The default is 2026-07-28, which documents modern Streamable HTTP with per-request metadata and protocol headers. The 2025 revisions document the earlier initialize-handshake Streamable HTTP contract, and 2024-11-05 documents the separate legacy HTTP+SSE endpoints. For Streamable HTTP, the documented root operations follow `SessionMode`: stateless mode exposes only `POST`, while stateful and hybrid modes also expose the session `GET` and `DELETE` operations. If tool discovery is enabled, the filter automatically discovers and documents available MCP tools.
