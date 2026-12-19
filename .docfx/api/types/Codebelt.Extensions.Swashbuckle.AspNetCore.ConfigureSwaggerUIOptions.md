---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.ConfigureSwaggerUIOptions
example:
- *content
---
`AddRestfulSwagger` registers `ConfigureSwaggerUIOptions` with the ASP.NET Core options pattern, so `UseSwaggerUI` needs no endpoint list. It adds one entry to the definition selector for every API version. It reads the versions from `IApiVersionDescriptionProvider`, which `AddRestfulApiVersioning` provides. The example exposes two versions of one endpoint and lists the entries that Swagger UI offers.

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
using Swashbuckle.AspNetCore.SwaggerUI;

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
        var versions = app.NewApiVersionSet()
            .HasApiVersion(new ApiVersion(1, 0))
            .HasApiVersion(new ApiVersion(2, 0))
            .Build();
        app.MapGet("/products", () => "Keyboard").WithApiVersionSet(versions);

        await app.StartAsync();
        var swaggerUI = app.Services.GetRequiredService<IOptions<SwaggerUIOptions>>().Value;
        foreach (var endpoint in swaggerUI.ConfigObject.Urls)
        {
            Console.WriteLine($"{endpoint.Name}: {endpoint.Url}");
        }
        await app.StopAsync();

        // V1: /swagger/v1/swagger.json
        // V2: /swagger/v2/swagger.json
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="954f5a282846354425b7d06d"><a href="~/run-actions/954f5a282846354425b7d06d/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/954f5a282846354425b7d06d/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
