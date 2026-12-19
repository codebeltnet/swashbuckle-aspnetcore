---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ServiceCollectionExtensions
example:
- *content
---
Call `AddRestfulSwagger` after `AddRestfulApiVersioning` to register Swagger generation and Swagger UI for a versioned RESTful API. Versioning is required because both registrations create one document per API version. The example registers both services with default settings, so the title falls back to the API version.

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
        builder.Services.AddRestfulSwagger();

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet().HasApiVersion(new ApiVersion(1, 0)).Build();
        app.MapGet("/products", () => "Keyboard").WithApiVersionSet(versions);
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        Console.WriteLine($"{document["info"]["title"]}: {string.Join(", ", document["paths"].AsObject().Select(path => path.Key))}");
        await app.StopAsync();

        // API 1.0: /products
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="0a45163358497c588f11eb58"><a href="~/run-actions/0a45163358497c588f11eb58/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/0a45163358497c588f11eb58/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ServiceCollectionExtensions.AddRestfulSwagger(Microsoft.Extensions.DependencyInjection.IServiceCollection,System.Action{Codebelt.Extensions.Swashbuckle.AspNetCore.RestfulSwaggerOptions})
example:
- *content
---
Pass a setup delegate to set the document metadata and to change the generation settings. The example sets the title and description and adds API key security through `Settings`.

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
            options.OpenApiInfo.Description = "API for managing product inventory";
            options.Settings.AddXApiKeySecurity();
        });

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet().HasApiVersion(new ApiVersion(1, 0)).Build();
        app.MapGet("/products", () => "Keyboard").WithApiVersionSet(versions);
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        Console.WriteLine($"{document["info"]["title"]}: {document["info"]["description"]}");
        Console.WriteLine($"Security: {string.Join(", ", document["components"]["securitySchemes"].AsObject().Select(scheme => scheme.Key))}");
        await app.StopAsync();

        // Product API: API for managing product inventory
        // Security: X-Api-Key
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="8835e421907ba7d8fba89059"><a href="~/run-actions/8835e421907ba7d8fba89059/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/8835e421907ba7d8fba89059/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
