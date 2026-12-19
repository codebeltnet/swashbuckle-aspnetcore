---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.OpenApiInfoOptions
example:
- *content
---
Use `OpenApiInfoOptions` to describe your API in the `info` section of every generated document. Reach it through `RestfulSwaggerOptions.OpenApiInfo`. `Contact` and `License` have no default value, so assign an instance before you set their properties. The version is not part of these options because each document takes it from the API version it describes.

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
using Microsoft.OpenApi;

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
            options.OpenApiInfo = new OpenApiInfoOptions
            {
                Title = "Product API",
                Description = "API for managing product inventory",
                Contact = new OpenApiContact { Name = "API Support" },
                License = new OpenApiLicense { Name = "MIT" }
            };
        });

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet().HasApiVersion(new ApiVersion(1, 0)).Build();
        app.MapGet("/products", () => "Keyboard").WithApiVersionSet(versions);
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var info = document["info"];
        Console.WriteLine($"{info["title"]} {info["version"]}: {info["description"]}");
        Console.WriteLine($"Contact: {info["contact"]["name"]}, license: {info["license"]["name"]}");
        await app.StopAsync();

        // Product API 1.0: API for managing product inventory
        // Contact: API Support, license: MIT
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="977e48ffcda6fd7e8d7703d3"><a href="~/run-actions/977e48ffcda6fd7e8d7703d3/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/977e48ffcda6fd7e8d7703d3/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
