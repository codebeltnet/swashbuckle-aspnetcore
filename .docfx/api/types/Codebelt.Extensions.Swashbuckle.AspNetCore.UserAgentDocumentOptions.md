---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.UserAgentDocumentOptions
example:
- *content
---
Use `UserAgentDocumentOptions` to control how the `User-Agent` header is documented. By default the header is optional and has a general description and example. The example makes it required and replaces both texts.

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
        builder.Services.AddSwaggerGen(options => options.AddUserAgent((UserAgentDocumentOptions userAgent) =>
        {
            userAgent.Required = true;
            userAgent.Description = "Name and version of the client application";
            userAgent.Example = "InventoryApp/2.1";
        }));

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var userAgent = document["components"]["parameters"]["User-Agent"];
        Console.WriteLine($"{userAgent["name"]} ({userAgent["in"]}): {userAgent["description"]}");
        Console.WriteLine($"Required: {userAgent["required"]?.GetValue<bool>() ?? false}");
        Console.WriteLine($"Example: {userAgent["example"]}");
        await app.StopAsync();

        // User-Agent (header): Name and version of the client application
        // Required: True
        // Example: InventoryApp/2.1
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="c5000fd14640948de4d8f4c5"><a href="~/run-actions/c5000fd14640948de4d8f4c5/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/c5000fd14640948de4d8f4c5/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
