# Microsoft.AspNetCore.Server.Kestrel.Core 2.1.25 → 2.3.6

## CVEs detectados

| CVE | GHSA | Severidad | CVSS | Descripción |
|---|---|---|---|---|
| CVE-2025-55315 | GHSA-5rrx-jjjq-q2r5 | Crítica | 9.9 (`CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:H/I:H/A:L`) | Interpretación inconsistente de solicitudes HTTP (request/response smuggling) en ASP.NET Core; permite a un atacante autorizado eludir una característica de seguridad a través de la red. |

- Rango afectado de `Microsoft.AspNetCore.Server.Kestrel.Core`: `<= 2.3.0`. La versión `2.1.25` está dentro del rango afectado.
- Alias: `BIT-aspnet-core-2025-55315`.
- Versión mínima corregida: `2.3.6`.

## Versión propuesta

`Microsoft.AspNetCore.Server.Kestrel.Core` `2.3.6`.

## Estado de breaking changes

No se identifican breaking changes de API pública entre `2.1.25` y `2.3.6` para consumidores de ASP.NET Core 2.1. La rama 2.3 es un re-versionado del código de ASP.NET Core 2.1: la propia Microsoft indica que es el mismo código y que no añade breaking changes ni características para usuarios de 2.1 (`dotnet/aspnetcore#58598`). La superficie pública de `Kestrel.Core` comparada entre ambos paquetes no muestra eliminaciones ni cambios de firma.

Cambios de empaquetado y dependencias que deben revisarse:

- `2.3.6` publica solo el grupo `netstandard2.0`; `2.1.25` publicaba `netcoreapp2.1` y `netstandard2.0`. Las aplicaciones .NET Core 2.1 consumirían el asset `netstandard2.0`, pero ASP.NET Core 2.x sobre .NET Core está fuera de soporte; 2.3 se soporta en .NET Framework.
- Las dependencias suben de `Microsoft.Extensions.*` 2.1.x a 8.0.x y de `System.*` a 4.6.0 / 6.1.0 / 5.0.0. Una referencia directa fijada a versiones antiguas (por ejemplo `Microsoft.Extensions.Logging.Abstractions` 2.1.x o `System.Memory` 4.5.4) puede provocar `NU1605`; debe alinearse con las versiones resueltas.
- El breaking change de `ListenOptions.Protocols` afecta a quien migra desde 2.2, no desde 2.1.25 (`dotnet/aspnetcore#64256`).

Alternativa sin cambiar de versión: no existe una versión 2.1.x corregida; el parche oficial se publica como 2.3.6.

## Árbol de dependencias por target framework

### netstandard2.0 (`.NETStandard2.0`)

Dependencias directas:

- Microsoft.AspNetCore.Hosting.Abstractions `[2.3.0, )`
- Microsoft.AspNetCore.Server.Kestrel.Transport.Abstractions `[2.3.0, )`
- Microsoft.AspNetCore.WebUtilities `[2.3.0, )`
- Microsoft.Extensions.Configuration `[8.0.0, )`
- Microsoft.Extensions.Configuration.Binder `[8.0.2, )`
- Microsoft.Extensions.Logging.Abstractions `[8.0.2, )`
- Microsoft.Extensions.Options `[8.0.2, )`
- Microsoft.Net.Http.Headers `[2.3.0, )`
- System.Memory `[4.6.0, )`
- System.Numerics.Vectors `[4.6.0, )`
- System.Runtime.CompilerServices.Unsafe `[6.1.0, )`
- System.Security.Cryptography.Cng `[5.0.0, )`
- System.Threading.Tasks.Extensions `[4.6.0, )`

Árbol resuelto:

```text
Microsoft.AspNetCore.Server.Kestrel.Core 2.3.6 (.NETStandard2.0)
├─ Microsoft.AspNetCore.Hosting.Abstractions 2.3.0
│  ├─ Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.0
│  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.0
│  │  │  └─ Microsoft.Extensions.Primitives 8.0.0
│  │  │     ├─ System.Memory 4.6.0
│  │  │     │  ├─ System.Buffers 4.6.0
│  │  │     │  ├─ System.Numerics.Vectors 4.6.0
│  │  │     │  └─ System.Runtime.CompilerServices.Unsafe 6.1.0
│  │  │     └─ System.Runtime.CompilerServices.Unsafe 6.1.0 (repetido)
│  │  └─ Microsoft.Extensions.Configuration.Abstractions 8.0.0
│  │     └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│  ├─ Microsoft.AspNetCore.Http.Abstractions 2.3.0
│  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.0 (repetido)
│  │  └─ System.Text.Encodings.Web 8.0.0
│  │     ├─ System.Buffers 4.6.0 (repetido)
│  │     ├─ System.Memory 4.6.0 (repetido)
│  │     └─ System.Runtime.CompilerServices.Unsafe 6.1.0 (repetido)
│  └─ Microsoft.Extensions.Hosting.Abstractions 8.0.1
│     ├─ Microsoft.Bcl.AsyncInterfaces 8.0.0
│     │  └─ System.Threading.Tasks.Extensions 4.6.0
│     │     └─ System.Runtime.CompilerServices.Unsafe 6.1.0 (repetido)
│     ├─ Microsoft.Extensions.Configuration.Abstractions 8.0.0 (repetido)
│     ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2
│     │  ├─ Microsoft.Bcl.AsyncInterfaces 8.0.0 (repetido)
│     │  └─ System.Threading.Tasks.Extensions 4.6.0 (repetido)
│     ├─ Microsoft.Extensions.Diagnostics.Abstractions 8.0.1
│     │  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│     │  ├─ Microsoft.Extensions.Options 8.0.2
│     │  │  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│     │  │  ├─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│     │  │  └─ System.ComponentModel.Annotations 5.0.0
│     │  ├─ System.Diagnostics.DiagnosticSource 8.0.1
│     │  │  ├─ System.Memory 4.6.0 (repetido)
│     │  │  └─ System.Runtime.CompilerServices.Unsafe 6.1.0 (repetido)
│     │  ├─ System.Buffers 4.6.0 (repetido)
│     │  └─ System.Memory 4.6.0 (repetido)
│     ├─ Microsoft.Extensions.FileProviders.Abstractions 8.0.0
│     │  └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│     ├─ Microsoft.Extensions.Logging.Abstractions 8.0.2
│     │  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│     │  ├─ System.Diagnostics.DiagnosticSource 8.0.1 (repetido)
│     │  ├─ System.Buffers 4.6.0 (repetido)
│     │  └─ System.Memory 4.6.0 (repetido)
│     └─ System.Threading.Tasks.Extensions 4.6.0 (repetido)
├─ Microsoft.AspNetCore.Server.Kestrel.Transport.Abstractions 2.3.0
│  ├─ Microsoft.AspNetCore.Connections.Abstractions 2.3.0
│  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.0 (repetido)
│  │  └─ System.IO.Pipelines 8.0.0
│  │     ├─ System.Buffers 4.6.0 (repetido)
│  │     ├─ System.Memory 4.6.0 (repetido)
│  │     └─ System.Threading.Tasks.Extensions 4.6.0 (repetido)
│  └─ System.IO.Pipelines 8.0.0 (repetido)
├─ Microsoft.AspNetCore.WebUtilities 2.3.0
│  ├─ Microsoft.Net.Http.Headers 2.3.0
│  │  ├─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│  │  └─ System.Buffers 4.6.0 (repetido)
│  └─ System.Text.Encodings.Web 8.0.0 (repetido)
├─ Microsoft.Extensions.Configuration 8.0.0
│  ├─ Microsoft.Extensions.Configuration.Abstractions 8.0.0 (repetido)
│  └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
├─ Microsoft.Extensions.Configuration.Binder 8.0.2
│  └─ Microsoft.Extensions.Configuration.Abstractions 8.0.0 (repetido)
├─ Microsoft.Extensions.Logging.Abstractions 8.0.2 (repetido)
├─ Microsoft.Extensions.Options 8.0.2 (repetido)
├─ Microsoft.Net.Http.Headers 2.3.0 (repetido)
├─ System.Memory 4.6.0 (repetido)
├─ System.Numerics.Vectors 4.6.0 (repetido)
├─ System.Runtime.CompilerServices.Unsafe 6.1.0 (repetido)
├─ System.Security.Cryptography.Cng 5.0.0
└─ System.Threading.Tasks.Extensions 4.6.0 (repetido)
```

## Paquetes descargados y validados

Todos los archivos se validaron con `unzip -t` (ZIP íntegro) y se comprobó que el `.nuspec` interno coincide con el id y versión del archivo. Ubicación: `dependabot/packages/Microsoft.AspNetCore.Server.Kestrel.Core/2.3.6/`.

- Microsoft.AspNetCore.Connections.Abstractions 2.3.0 (`Microsoft.AspNetCore.Connections.Abstractions.2.3.0.nupkg`, 47443 bytes, SHA-256 `aaf03d2c3afcbce2da111a3189afca4675667f6ab5e67ece1ca36c058eadeb1c`)
- Microsoft.AspNetCore.Hosting.Abstractions 2.3.0 (`Microsoft.AspNetCore.Hosting.Abstractions.2.3.0.nupkg`, 44211 bytes, SHA-256 `82d89131003990ed5b88855a04b8d2ab4fe3555a6223c5b34b5dfacff131d73b`)
- Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.0 (`Microsoft.AspNetCore.Hosting.Server.Abstractions.2.3.0.nupkg`, 38882 bytes, SHA-256 `96d299d362f7717bb6742c7524612dd57f20420c130019f8e50901b11118c5ac`)
- Microsoft.AspNetCore.Http.Abstractions 2.3.0 (`Microsoft.AspNetCore.Http.Abstractions.2.3.0.nupkg`, 74760 bytes, SHA-256 `36b005ce4e4873199e464dd9bbeacb72ad3e28a88061fca025b01d22dd99a5f9`)
- Microsoft.AspNetCore.Http.Features 2.3.0 (`Microsoft.AspNetCore.Http.Features.2.3.0.nupkg`, 51704 bytes, SHA-256 `4243454b749c0cbcadd17a690134a881b175ada49024dfb04ad72702c4a8509c`)
- Microsoft.AspNetCore.Server.Kestrel.Core 2.3.6 (`Microsoft.AspNetCore.Server.Kestrel.Core.2.3.6.nupkg`, 202716 bytes, SHA-256 `f87bf92d04496a95ccfe87b4b753dd6677cc658e2aaa7bb1d7e896ab3b4992c9`)
- Microsoft.AspNetCore.Server.Kestrel.Transport.Abstractions 2.3.0 (`Microsoft.AspNetCore.Server.Kestrel.Transport.Abstractions.2.3.0.nupkg`, 47589 bytes, SHA-256 `b11c7e695d4c8e034813bd54b4602c4a138cea11d0e02fb288cf2f64c66b78b6`)
- Microsoft.AspNetCore.WebUtilities 2.3.0 (`Microsoft.AspNetCore.WebUtilities.2.3.0.nupkg`, 63465 bytes, SHA-256 `a093043f8e10f429616f26543ed49bf63a90c8927f743e031c4951be462920ea`)
- Microsoft.Bcl.AsyncInterfaces 8.0.0 (`Microsoft.Bcl.AsyncInterfaces.8.0.0.nupkg`, 99740 bytes, SHA-256 `f5a5a68b03092ab2abf68843d4a4aea25dfbcbe8dd0f13c625cb779b6fc1927c`)
- Microsoft.Extensions.Configuration 8.0.0 (`Microsoft.Extensions.Configuration.8.0.0.nupkg`, 191129 bytes, SHA-256 `f413ec012971ad5f229663028dd6f74e251c9b9bc56719019c023f7cd0521320`)
- Microsoft.Extensions.Configuration.Abstractions 8.0.0 (`Microsoft.Extensions.Configuration.Abstractions.8.0.0.nupkg`, 149230 bytes, SHA-256 `e1e0690e47fb309a334d99cec10bf071f81129019c3577b42bf905fa1e5197ca`)
- Microsoft.Extensions.Configuration.Binder 8.0.2 (`Microsoft.Extensions.Configuration.Binder.8.0.2.nupkg`, 389312 bytes, SHA-256 `68607456ea02df861a74012aaf0a1a5cb739aa56b9e69b300d5db12d2991ed21`)
- Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (`Microsoft.Extensions.DependencyInjection.Abstractions.8.0.2.nupkg`, 278862 bytes, SHA-256 `51f2df1100245f10da54f0bb7e813f277155117777d4fbbab902214e27372606`)
- Microsoft.Extensions.Diagnostics.Abstractions 8.0.1 (`Microsoft.Extensions.Diagnostics.Abstractions.8.0.1.nupkg`, 154367 bytes, SHA-256 `7790d55e103ca89158f586e1663b13aace70e640eec45e6ff860ff59947540bd`)
- Microsoft.Extensions.FileProviders.Abstractions 8.0.0 (`Microsoft.Extensions.FileProviders.Abstractions.8.0.0.nupkg`, 113833 bytes, SHA-256 `b904979ade3b5f61c6a159e26af8cb2026cfb43d9179039840c832de5d31b8c5`)
- Microsoft.Extensions.Hosting.Abstractions 8.0.1 (`Microsoft.Extensions.Hosting.Abstractions.8.0.1.nupkg`, 232336 bytes, SHA-256 `fdb2152fdbaf050855fca4268c0d598d1ef8b0c7da02505bd79b155ec1831150`)
- Microsoft.Extensions.Logging.Abstractions 8.0.2 (`Microsoft.Extensions.Logging.Abstractions.8.0.2.nupkg`, 801164 bytes, SHA-256 `707a5ef17d818186b90f3ba565fab6e2b83c3b62b92e6ab63a22e1a320158097`)
- Microsoft.Extensions.Options 8.0.2 (`Microsoft.Extensions.Options.8.0.2.nupkg`, 494417 bytes, SHA-256 `02372575d75d76d37ff5a1fda60ec2944672716b451cb8bd20f7b518684d432b`)
- Microsoft.Extensions.Primitives 8.0.0 (`Microsoft.Extensions.Primitives.8.0.0.nupkg`, 209772 bytes, SHA-256 `154f2a8f70d1f1b0dd73573e59e199c7f3c265eaaa9ddc1e64cf5ea5ca578d2a`)
- Microsoft.Net.Http.Headers 2.3.0 (`Microsoft.Net.Http.Headers.2.3.0.nupkg`, 68813 bytes, SHA-256 `5d8dceca1293cd455b98c9de829d08c40a60f1cc3ded10fd7970b65de9eb3aa1`)
- System.Buffers 4.6.0 (`System.Buffers.4.6.0.nupkg`, 67596 bytes, SHA-256 `736425805075e8895f066b3960bb1308543f41e2a84baa61d5af6675192afc97`)
- System.ComponentModel.Annotations 5.0.0 (`System.ComponentModel.Annotations.5.0.0.nupkg`, 771145 bytes, SHA-256 `d29493d541e0a5e13ac49ad87f947e53b0302251f7ad50b74a982e8a523f3008`)
- System.Diagnostics.DiagnosticSource 8.0.1 (`System.Diagnostics.DiagnosticSource.8.0.1.nupkg`, 517990 bytes, SHA-256 `ce6c078dc26029c6e49307a91f4dfc421727b16309707cacf8f11b1460b4260a`)
- System.IO.Pipelines 8.0.0 (`System.IO.Pipelines.8.0.0.nupkg`, 267394 bytes, SHA-256 `2dda41d6ce2f433b0e3836b188ab2d2e4b39ed7f434c3e43e9c3f1f03135c301`)
- System.Memory 4.6.0 (`System.Memory.4.6.0.nupkg`, 192800 bytes, SHA-256 `3a10042b350ce9e11a1fdf4370668ccf6a452c6feafcde0a556aaa881614385a`)
- System.Numerics.Vectors 4.6.0 (`System.Numerics.Vectors.4.6.0.nupkg`, 136752 bytes, SHA-256 `7ca4b7b964361e647af6f3610c7a8f2d834eb77aa98e25903976431ef444d475`)
- System.Runtime.CompilerServices.Unsafe 6.1.0 (`System.Runtime.CompilerServices.Unsafe.6.1.0.nupkg`, 62013 bytes, SHA-256 `372aaaa51707ba6cd2c69b2044382e0f9486c1d50d1c16e8d0e39dccb4c8cc25`)
- System.Security.Cryptography.Cng 5.0.0 (`System.Security.Cryptography.Cng.5.0.0.nupkg`, 957764 bytes, SHA-256 `9ce24fdef76641a600d3b4c8dfbdcebd95fab96b211138a9be2e4aa4bee8131a`)
- System.Text.Encodings.Web 8.0.0 (`System.Text.Encodings.Web.8.0.0.nupkg`, 374440 bytes, SHA-256 `21442442457da68d4b0b442caab8a5ab03733ef9dcfb8795beafa10afabc7ef1`)
- System.Threading.Tasks.Extensions 4.6.0 (`System.Threading.Tasks.Extensions.4.6.0.nupkg`, 74469 bytes, SHA-256 `3b0201d1da5c767c9fbd35148fa8107ca5b65c5da95ac421ca4c0cd473421ea6`)

## Fuentes

- https://github.com/advisories/GHSA-5rrx-jjjq-q2r5
- https://osv.dev/vulnerability/GHSA-5rrx-jjjq-q2r5
- https://nvd.nist.gov/vuln/detail/CVE-2025-55315
- https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-55315
- https://github.com/dotnet/announcements/issues/371
- https://github.com/dotnet/aspnetcore/issues/64033
- https://github.com/dotnet/aspnetcore/issues/58598
- https://github.com/dotnet/aspnetcore/issues/64256
- https://github.com/dotnet/aspnetcore/commit/83a330a683c99bf89398a6b554d8d9bf21b6b969
- https://github.com/dotnet/aspnetcore/tree/v2.1.25
- https://github.com/dotnet/aspnetcore/tree/release/2.3
- https://dotnet.microsoft.com/en-us/platform/support/policy/aspnet/2.3-packages
