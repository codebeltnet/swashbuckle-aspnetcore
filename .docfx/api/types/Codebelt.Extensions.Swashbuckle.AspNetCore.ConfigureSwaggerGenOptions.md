---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ConfigureSwaggerGenOptions
example:
- *content
---
`AddRestfulSwagger` registers `ConfigureSwaggerGenOptions` with the ASP.NET Core options pattern, so you rarely create it yourself. It adds one Swagger document for every API version the application exposes and copies the metadata from `OpenApiInfo` to each of them. It reads the versions from `IApiVersionDescriptionProvider`, which `AddRestfulApiVersioning` provides. The example exposes two versions of one endpoint and lists the resulting documents.

```csharp
using System;
using System.Threading.Tasks;
using Asp.Versioning;
using Codebelt.Extensions.Asp.Versioning;
using Codebelt.Extensions.Swashbuckle.AspNetCore;
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;
using Swashbuckle.AspNetCore.SwaggerGen;

namespace Examples;

public class Program
{
    public static async Task Main()
    {
        var builder = WebApplication.CreateBuilder();
        builder.WebHost.UseUrls("http://127.0.0.1:0");
        builder.Logging.ClearProviders();
        builder.Services.AddRestfulApiVersioning();
        builder.Services.AddRestfulSwagger(options => options.OpenApiInfo.Title = "Product API");

        await using var app = builder.Build();
        var versions = app.NewApiVersionSet()
            .HasApiVersion(new ApiVersion(1, 0))
            .HasApiVersion(new ApiVersion(2, 0))
            .Build();
        app.MapGet("/products", () => "Keyboard").WithApiVersionSet(versions);

        await app.StartAsync();
        var swagger = app.Services.GetRequiredService<IOptions<SwaggerGenOptions>>().Value;
        foreach (var document in swagger.SwaggerGeneratorOptions.SwaggerDocs)
        {
            Console.WriteLine($"{document.Key}: {document.Value.Title} {document.Value.Version}");
        }
        await app.StopAsync();

        // v1: Product API 1.0
        // v2: Product API 2.0
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="de09a2a55aaf6b74b780491f"><a href="~/run-actions/de09a2a55aaf6b74b780491f/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/de09a2a55aaf6b74b780491f/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
