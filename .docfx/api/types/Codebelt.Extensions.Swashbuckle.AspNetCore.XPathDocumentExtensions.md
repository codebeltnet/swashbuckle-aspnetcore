---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions
example:
- *content
---
Use these extension methods to fill `RestfulSwaggerOptions.XmlDocumentations` with the XML comments that Swagger shows. Choose the method by where the XML file is: beside an assembly, at a known path, in the application directory, or in the reference packs of the .NET SDK. A file that does not exist is skipped without an error, as the example shows for the .NET runtime assembly and `missing.xml`. A project with `GenerateDocumentationFile` enabled gets this XML file from the compiler. The example writes the file itself to stay self-contained.

```csharp
using System;
using System.IO;
using System.Net.Http;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.ChangeExtension(typeof(Program).Assembly.Location, ".xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Examples.Program\"><summary>Runs the shop.</summary></member></members></doc>");

        var options = new RestfulSwaggerOptions();
        options.XmlDocumentations
            .AddByType<Program>()
            .AddByAssembly(typeof(Uri).Assembly)
            .AddByFilename("missing.xml");
        Console.WriteLine($"Beside the assembly: {options.XmlDocumentations.Count}");

        options.XmlDocumentations.Clear();
        options.XmlDocumentations.AddFromBaseDirectory<Program>();
        Console.WriteLine($"Application directory: {options.XmlDocumentations.Count}");

        options.XmlDocumentations.Clear();
        options.XmlDocumentations.AddFromReferencePacks<HttpClient>();
        Console.WriteLine($"Reference packs: {options.XmlDocumentations.Count}");

        // Beside the assembly: 1
        // Application directory: 1
        // Reference packs: 1
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="285fb69093363b6a4a42e03b"><a href="~/run-actions/285fb69093363b6a4a42e03b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/285fb69093363b6a4a42e03b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddByType(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument},System.Type)
example:
- *content
---
Load the XML comments beside the assembly of a type you only know at runtime. A project with `GenerateDocumentationFile` enabled gets this XML file from the compiler. The example writes the file itself to stay self-contained.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.ChangeExtension(typeof(Program).Assembly.Location, ".xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Examples.Program\"><summary>Runs the shop.</summary></member></members></doc>");

        var documents = new List<XPathDocument>();
        documents.AddByType(typeof(Program));
        Console.WriteLine(documents[0].CreateNavigator().SelectSingleNode("/doc/members/member/summary"));

        // Runs the shop.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="3f96ca5aea180e33da9659b3"><a href="~/run-actions/3f96ca5aea180e33da9659b3/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/3f96ca5aea180e33da9659b3/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddByType``1(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument})
example:
- *content
---
Load the XML comments beside the assembly of a type you know at compile time. A project with `GenerateDocumentationFile` enabled gets this XML file from the compiler. The example writes the file itself to stay self-contained.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.ChangeExtension(typeof(Program).Assembly.Location, ".xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Examples.Program\"><summary>Runs the shop.</summary></member></members></doc>");

        var documents = new List<XPathDocument>();
        documents.AddByType<Program>();
        Console.WriteLine(documents[0].CreateNavigator().SelectSingleNode("/doc/members/member/summary"));

        // Runs the shop.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="eb5ebb49f5e068d8b2b3d777"><a href="~/run-actions/eb5ebb49f5e068d8b2b3d777/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/eb5ebb49f5e068d8b2b3d777/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddByAssembly(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument},System.Reflection.Assembly)
example:
- *content
---
Load the XML comments beside an assembly. Dynamic assemblies have no location and are skipped. A project with `GenerateDocumentationFile` enabled gets this XML file from the compiler. The example writes the file itself to stay self-contained.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.ChangeExtension(typeof(Program).Assembly.Location, ".xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Examples.Program\"><summary>Runs the shop.</summary></member></members></doc>");

        var documents = new List<XPathDocument>();
        documents.AddByAssembly(typeof(Program).Assembly);
        Console.WriteLine(documents[0].CreateNavigator().SelectSingleNode("/doc/members/member/summary"));

        // Runs the shop.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="d42576af103644f8fbd6ff42"><a href="~/run-actions/d42576af103644f8fbd6ff42/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/d42576af103644f8fbd6ff42/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddByFilename(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument},System.String)
example:
- *content
---
Load XML comments from a known path. Use this when the file does not have the same name or folder as the assembly.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.Combine(AppContext.BaseDirectory, "shop-comments.xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Shop.Product\"><summary>A product for sale.</summary></member></members></doc>");

        var documents = new List<XPathDocument>();
        documents.AddByFilename(path);
        Console.WriteLine(documents[0].CreateNavigator().SelectSingleNode("/doc/members/member/summary"));

        // A product for sale.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="c927a97e57194f9fd27dff6b"><a href="~/run-actions/c927a97e57194f9fd27dff6b/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/c927a97e57194f9fd27dff6b/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddFromBaseDirectory(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument},System.Type)
example:
- *content
---
Load the XML comments from the application directory for the assembly of a type and the assemblies of its base types. A project with `GenerateDocumentationFile` enabled gets this XML file from the compiler. The example writes the file itself to stay self-contained.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.ChangeExtension(typeof(Program).Assembly.Location, ".xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Examples.Program\"><summary>Runs the shop.</summary></member></members></doc>");

        var documents = new List<XPathDocument>();
        documents.AddFromBaseDirectory(typeof(Program));
        Console.WriteLine(documents[0].CreateNavigator().SelectSingleNode("/doc/members/member/summary"));

        // Runs the shop.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="62752dd001f4b7bba8c3eb8f"><a href="~/run-actions/62752dd001f4b7bba8c3eb8f/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/62752dd001f4b7bba8c3eb8f/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddFromBaseDirectory``1(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument})
example:
- *content
---
Load the XML comments from the application directory for the assembly of a type and the assemblies of its base types, using generic type syntax. A project with `GenerateDocumentationFile` enabled gets this XML file from the compiler. The example writes the file itself to stay self-contained.

```csharp
using System;
using System.Collections.Generic;
using System.IO;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var path = Path.ChangeExtension(typeof(Program).Assembly.Location, ".xml");
        File.WriteAllText(path, "<doc><members><member name=\"T:Examples.Program\"><summary>Runs the shop.</summary></member></members></doc>");

        var documents = new List<XPathDocument>();
        documents.AddFromBaseDirectory<Program>();
        Console.WriteLine(documents[0].CreateNavigator().SelectSingleNode("/doc/members/member/summary"));

        // Runs the shop.
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="1522de922cc99546a7b0cbf1"><a href="~/run-actions/1522de922cc99546a7b0cbf1/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/1522de922cc99546a7b0cbf1/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddFromReferencePacks(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument},System.Type)
example:
- *content
---
Load the XML comments that Microsoft ships for a framework type. They are in the reference packs of the .NET SDK. A machine with only the .NET runtime has no reference packs, so nothing is added there.

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var documents = new List<XPathDocument>();
        documents.AddFromReferencePacks(typeof(HttpClient));
        foreach (var document in documents)
        {
            Console.WriteLine(document.CreateNavigator().SelectSingleNode("/doc/assembly/name"));
        }

        // System.Net.Http
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="8fa0cc1ae423cca7096c8c3d"><a href="~/run-actions/8fa0cc1ae423cca7096c8c3d/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/8fa0cc1ae423cca7096c8c3d/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->

---
uid: Codebelt.Extensions.Swashbuckle.AspNetCore.XPathDocumentExtensions.AddFromReferencePacks``1(System.Collections.Generic.IList{System.Xml.XPath.XPathDocument})
example:
- *content
---
Load the XML comments that Microsoft ships for a framework type, using generic type syntax. They are in the reference packs of the .NET SDK. A machine with only the .NET runtime has no reference packs, so nothing is added there.

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Xml.XPath;
using Codebelt.Extensions.Swashbuckle.AspNetCore;

namespace Examples;

public class Program
{
    public static void Main()
    {
        var documents = new List<XPathDocument>();
        documents.AddFromReferencePacks<HttpClient>();
        foreach (var document in documents)
        {
            Console.WriteLine(document.CreateNavigator().SelectSingleNode("/doc/assembly/name"));
        }

        // System.Net.Http
    }
}
```

<!-- docfx-run-actions:start -->
<div class="docfx-run-actions" data-example-id="85c8b36b10d220d3f8ecde01"><a href="~/run-actions/85c8b36b10d220d3f8ecde01/native.ps1" data-transport="native">View Native Script</a> · <a href="~/run-actions/85c8b36b10d220d3f8ecde01/docker.ps1" data-transport="docker">View Docker Script</a></div>
<!-- docfx-run-actions:end -->
