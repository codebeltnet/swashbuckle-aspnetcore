---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.SwaggerGenOptionsExtensions
example:
- *content
---
Call these extension methods inside `AddSwaggerGen` to document the headers and security schemes your API expects. Each security method adds a scheme definition and a security requirement that applies to all operations. They document the requirement only; enforce it with your authentication middleware. The example combines all three schemes with the `User-Agent` header.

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
            options.AddXApiKeySecurity();
            options.AddJwtBearerSecurity();
            options.AddBasicAuthenticationSecurity();
            options.AddUserAgent();
        });

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var components = document["components"];
        Console.WriteLine($"Security: {string.Join(", ", components["securitySchemes"].AsObject().Select(scheme => scheme.Key).Order(StringComparer.Ordinal))}");
        Console.WriteLine($"Headers: {string.Join(", ", components["parameters"].AsObject().Select(parameter => parameter.Key))}");
        await app.StopAsync();

        // Security: Basic, Bearer, X-Api-Key
        // Headers: User-Agent
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="ab5287eeb410bfb6a0f0fa2e"><a href="~/run-actions/ab5287eeb410bfb6a0f0fa2e/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/ab5287eeb410bfb6a0f0fa2e/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.SwaggerGenOptionsExtensions.AddUserAgent(Swashbuckle.AspNetCore.SwaggerGen.SwaggerGenOptions,System.Action{Codebelt.Extensions.Swashbuckle.AspNetCore.UserAgentDocumentOptions})
example:
- *content
---
Document the `User-Agent` header on every operation. The header is optional by default; set `Required` when your API rejects anonymous clients.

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
        builder.Services.AddSwaggerGen(options => options.AddUserAgent(userAgent => userAgent.Required = true));

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var userAgent = document["components"]["parameters"]["User-Agent"];
        Console.WriteLine($"{userAgent["name"]} ({userAgent["in"]}): {userAgent["description"]}");
        Console.WriteLine($"Required: {userAgent["required"]?.GetValue<bool>() ?? false}");
        await app.StopAsync();

        // User-Agent (header): The identifier of the calling client.
        // Required: True
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="59a2abbe845398f7fb240673"><a href="~/run-actions/59a2abbe845398f7fb240673/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/59a2abbe845398f7fb240673/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.SwaggerGenOptionsExtensions.AddXApiKeySecurity(Swashbuckle.AspNetCore.SwaggerGen.SwaggerGenOptions)
example:
- *content
---
Document API key authentication with the `X-Api-Key` request header.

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
        builder.Services.AddSwaggerGen(options => options.AddXApiKeySecurity());

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var scheme = document["components"]["securitySchemes"]["X-Api-Key"];
        Console.WriteLine($"{scheme["type"]} in {scheme["in"]}: {scheme["name"]}");
        await app.StopAsync();

        // apiKey in header: X-Api-Key
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="7610f831755c51e7ba6ea48c"><a href="~/run-actions/7610f831755c51e7ba6ea48c/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/7610f831755c51e7ba6ea48c/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.SwaggerGenOptionsExtensions.AddJwtBearerSecurity(Swashbuckle.AspNetCore.SwaggerGen.SwaggerGenOptions)
example:
- *content
---
Document bearer token authentication with JSON Web Tokens (JWT) in the `Authorization` request header.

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
        builder.Services.AddSwaggerGen(options => options.AddJwtBearerSecurity());

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var scheme = document["components"]["securitySchemes"]["Bearer"];
        Console.WriteLine($"{scheme["type"]} {scheme["scheme"]} ({scheme["bearerFormat"]})");
        await app.StopAsync();

        // http bearer (JWT)
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="2a02b161170ebba876cd82ed"><a href="~/run-actions/2a02b161170ebba876cd82ed/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/2a02b161170ebba876cd82ed/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.SwaggerGenOptionsExtensions.AddBasicAuthenticationSecurity(Swashbuckle.AspNetCore.SwaggerGen.SwaggerGenOptions)
example:
- *content
---
Document HTTP Basic authentication in the `Authorization` request header.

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
        builder.Services.AddSwaggerGen(options => options.AddBasicAuthenticationSecurity());

        await using var app = builder.Build();
        app.MapGet("/products", () => "Keyboard");
        app.UseSwagger();

        await app.StartAsync();
        using var client = new HttpClient { BaseAddress = new Uri(app.Urls.Single()) };
        var document = JsonNode.Parse(await client.GetStringAsync("/swagger/v1/swagger.json"));
        var scheme = document["components"]["securitySchemes"]["Basic"];
        Console.WriteLine($"{scheme["type"]} {scheme["scheme"]}");
        await app.StopAsync();

        // http basic
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="587a725ac852e037a5f87296"><a href="~/run-actions/587a725ac852e037a5f87296/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/587a725ac852e037a5f87296/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
