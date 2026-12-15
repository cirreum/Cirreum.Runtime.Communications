# Cirreum.Runtime.Communications v2 → v3 Migration

v3 moves the package's extension methods out of the `Microsoft.AspNetCore.Hosting` namespace and
into `Cirreum.Runtime`. The package does not use ASP.NET Core, and an application that is not built
on the Web SDK had to import an ASP.NET Core namespace to call `AddEmailServices()` and `AddSmsServices()`. `Cirreum.Runtime` is the
namespace `DomainApplication` is declared in, so an application already imports it.

Nothing else changed: method names, parameters, behaviour and configuration are the same.

---

## Breaking change

| v2.x | v3.0 |
| --- | --- |
| `Microsoft.AspNetCore.Hosting.HostingExtensions` | `Cirreum.Runtime.HostingExtensions` |

This is a binary break: an assembly compiled against v2.x must be recompiled.

---

## Migration

1. Update the package reference to 3.0.0.
2. Rebuild.

An application that calls `AddEmailServices()` and `AddSmsServices()` from a file that imports `Cirreum.Runtime` needs no source
change. A file that reached the methods only through `using Microsoft.AspNetCore.Hosting;` or the
Web SDK's implicit usings, and does not import `Cirreum.Runtime`, adds:

```csharp
using Cirreum.Runtime;
```
