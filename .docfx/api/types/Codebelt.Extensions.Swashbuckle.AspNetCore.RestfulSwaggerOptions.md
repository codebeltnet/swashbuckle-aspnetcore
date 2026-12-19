---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.RestfulSwaggerOptions
example:
- *content
---
Use `RestfulSwaggerOptions` to adjust what `AddRestfulSwagger` generates. `OpenApiInfo` holds the document metadata, `XmlDocumentations` holds the XML comments to include, and `Settings` exposes the underlying `SwaggerGenOptions`. The example sets a title and uses `Settings` to give every operation an ID, which client generators use as the method name.

```csharp
using System;
using System.Linq;
using System.Net.Http;
using System.Text.Json.Nodes;
using System.Threading.Tasks;
using Asp.Versioning;
using Codebelt.Extensions.Asp.Versioning;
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
        builder.Services.AddRestfulApiVersioning();
        builder.Services.AddRestfulSwagger(options =>
        {
            options.OpenApiInfo.Title = "Product API";
            options.Settings.CustomOperationIds(description => $"{description.HttpMethod}-{description.RelativePath}");
        });

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet().HasApiVersion(new ApiVersion(1, 0)).Build();
        app.MapGet("/products", () => "Keyboard").WithApiVersionSet(versions);
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        Console.WriteLine($"Title: {document["info"]["title"]}");
        Console.WriteLine($"Operation: {document["paths"]["/products"]["get"]["operationId"]}");
        await app.StopAsync();

        // Title: Product API
        // Operation: GET-products
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7d7bc99dfac0294c9c952b04"><a href="~/run-actions/7d7bc99dfac0294c9c952b04/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7d7bc99dfac0294c9c952b04/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
