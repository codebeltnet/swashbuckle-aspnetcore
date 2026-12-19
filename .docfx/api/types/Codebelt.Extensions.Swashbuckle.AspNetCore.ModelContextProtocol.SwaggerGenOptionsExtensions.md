---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ModelContextProtocol.SwaggerGenOptionsExtensions
example:
- *content
---
Call `AddMcpServer` inside `AddSwaggerGen` to add the operations of your MCP server to the generated document. Pass a document name to give each document its own MCP revision and session mode. The example publishes a stateful earlier revision and the current stateless revision from the same application.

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
using Microsoft.OpenApi;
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
            options.SwaggerDoc("legacy-mcp", new OpenApiInfo { Title = "Legacy MCP", Version = "2025-11-25" });
            options.SwaggerDoc("modern-mcp", new OpenApiInfo { Title = "Modern MCP", Version = "2026-07-28" });

            options.AddMcpServer("legacy-mcp", mcp =>
            {
                mcp.Version = "2025-11-25";
                mcp.SessionMode = HttpServerSessionMode.Stateful;
            });
            options.AddMcpServer("modern-mcp", mcp => mcp.Version = "2026-07-28");
        });

        await using var app = builder.Build();
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        foreach (var name in new[] { "legacy-mcp", "modern-mcp" })
        {
            var document = JsonNode.Parse(await client.GetStringAsync($"/swagger/{name}/swagger.json"));
            var operations = document["paths"]["/mcp"].AsObject().Select(operation => operation.Key).Where(key => key is "get" or "post" or "delete").Order();
            Console.WriteLine($"{document["info"]["title"]}: {string.Join(", ", operations)}");
        }
        await app.StopAsync();

        // Legacy MCP: delete, get, post
        // Modern MCP: post
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="fc02c9dc7dd6c88145852b3b"><a href="~/run-actions/fc02c9dc7dd6c88145852b3b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/fc02c9dc7dd6c88145852b3b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

The overload without a document name accepts an optional configuration action for `McpDocumentOptions`. When called without arguments, it uses the defaults: an MCP endpoint at `/mcp`, grouped under the "MCP" tag, with automatic tool discovery enabled. The document-name overload accepts a required configuration action and applies those options only when Swashbuckle generates the matching document. Call it once per document to publish different MCP specification revisions or session modes from the same application.
