---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.UserAgentDocumentFilter
example:
- *content
---
`UserAgentDocumentFilter` adds the `User-Agent` header to the document components and references it from every operation. `AddUserAgent` registers it for you. Register the filter directly when you already have a `UserAgentDocumentOptions` instance to share.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Text.Json.Nodes;
using System.Threading.Tasks;
using Codebelt.Extensions.Swashbuckle.AspNetCore;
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
        builder.Services.AddSwaggerGen(options =>
        {
            options.DocumentFilter<UserAgentDocumentFilter>(new UserAgentDocumentOptions { Required = true });
        });

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var parameter = document["paths"]["/products"]["get"]["parameters"][0];
        Console.WriteLine($"GET /products: {parameter["$ref"]}");
        await app.StopAsync();

        // GET /products: #/components/parameters/User-Agent
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ddf9abd8fba51d449fc940cc"><a href="~/run-actions/ddf9abd8fba51d449fc940cc/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ddf9abd8fba51d449fc940cc/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
