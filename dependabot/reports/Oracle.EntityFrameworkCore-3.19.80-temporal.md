# Carga temporal: Oracle.EntityFrameworkCore 3.19.80

- Fecha: 2026-12-30
- Paquete: Oracle.EntityFrameworkCore
- Versión: 3.19.80
- Target framework solicitado: netcoreapp3.1
- Grupo activo del paquete: .NETStandard2.0
- Estado: carga temporal solicitada; sin cambio de versión.

## CVEs

`Oracle.EntityFrameworkCore` 3.19.80 no tiene advisories en OSV. El cierre transitivo incluye `Oracle.ManagedDataAccess.Core` 2.19.80, fijado por solicitud explícita del usuario, que sí está afectado:

- GHSA-5pm2-9mr2-3frq / CVE-2023-21893, CVSS 3.1 7.5 (alto).
- Rango afectado: Oracle.ManagedDataAccess.Core 2.19.0 a 2.19.179; corregido en 2.19.180.
- Alternativa recomendada sin cambiar de línea: Oracle.ManagedDataAccess.Core 2.19.180 (netstandard2.0, sin dependencias, sin breaking changes conocidos; satisface el rango [2.19.80, 2.20.0) de Oracle.EntityFrameworkCore 3.19.80).

## Resolución de dependencias

`Oracle.EntityFrameworkCore` 3.19.80 declara dos dependencias directas para .NETStandard2.0: `Microsoft.EntityFrameworkCore.Relational [3.1.6, 4.0.0)` y `Oracle.ManagedDataAccess.Core [2.19.80, 2.20.0)`. Se resolvió EF Core Relational a 3.1.32 (última 3.1.x, sin CVEs en OSV) y Oracle.ManagedDataAccess.Core a 2.19.80 conforme a la versión pedida.

## Validación

- 27 `.nupkg` descargados en `dependabot/packages/Oracle.EntityFrameworkCore/3.19.80/`.
- Los 27 pasaron `unzip -t`.
- Los 27 `.nuspec` coinciden en id y versión con el archivo.
- Cierre verificado: 2 dependencias directas, 25 transitivas, 0 faltantes y ninguna versión por debajo del mínimo requerido.
- Todos los paquetes tienen activos `lib` o `ref` compatibles con netcoreapp3.1.
- Manifiesto: `dependabot/manifests/Oracle.EntityFrameworkCore.json`.

## Árbol de dependencias para netcoreapp3.1

```text
Oracle.EntityFrameworkCore 3.19.80 (netcoreapp3.1; grupo .NETStandard2.0)
├─ Microsoft.EntityFrameworkCore.Relational 3.1.32
│  └─ Microsoft.EntityFrameworkCore 3.1.32
│     ├─ Microsoft.EntityFrameworkCore.Abstractions 3.1.32
│     ├─ Microsoft.EntityFrameworkCore.Analyzers 3.1.32
│     ├─ Microsoft.Bcl.AsyncInterfaces 1.1.1
│     │  └─ System.Threading.Tasks.Extensions 4.5.4
│     │     └─ System.Runtime.CompilerServices.Unsafe 4.5.3
│     ├─ Microsoft.Bcl.HashCode 1.1.1
│     ├─ Microsoft.Extensions.Caching.Memory 3.1.32
│     │  ├─ Microsoft.Extensions.Caching.Abstractions 3.1.32
│     │  │  └─ Microsoft.Extensions.Primitives 3.1.32
│     │  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 3.1.32
│     │  ├─ Microsoft.Extensions.Logging.Abstractions 3.1.32
│     │  └─ Microsoft.Extensions.Options 3.1.32
│     │     ├─ Microsoft.Extensions.DependencyInjection.Abstractions 3.1.32 (repetido)
│     │     └─ Microsoft.Extensions.Primitives 3.1.32 (repetido)
│     ├─ Microsoft.Extensions.DependencyInjection 3.1.32
│     │  └─ Microsoft.Extensions.DependencyInjection.Abstractions 3.1.32 (repetido)
│     ├─ Microsoft.Extensions.Logging 3.1.32
│     │  ├─ Microsoft.Extensions.Configuration.Binder 3.1.32
│     │  │  └─ Microsoft.Extensions.Configuration 3.1.32
│     │  │     └─ Microsoft.Extensions.Configuration.Abstractions 3.1.32
│     │  │        └─ Microsoft.Extensions.Primitives 3.1.32 (repetido)
│     │  ├─ Microsoft.Extensions.DependencyInjection 3.1.32 (repetido)
│     │  ├─ Microsoft.Extensions.Logging.Abstractions 3.1.32 (repetido)
│     │  └─ Microsoft.Extensions.Options 3.1.32 (repetido)
│     ├─ System.Collections.Immutable 1.7.1
│     │  └─ System.Memory 4.5.4
│     │     ├─ System.Buffers 4.5.1
│     │     ├─ System.Numerics.Vectors 4.4.0
│     │     └─ System.Runtime.CompilerServices.Unsafe 4.5.3 (repetido)
│     ├─ System.ComponentModel.Annotations 4.7.0
│     └─ System.Diagnostics.DiagnosticSource 4.7.1
│        └─ System.Memory 4.5.4 (repetido)
└─ Oracle.ManagedDataAccess.Core 2.19.80
```

## Paquetes descargados y validados

- Microsoft.Bcl.AsyncInterfaces 1.1.1 (`Microsoft.Bcl.AsyncInterfaces.1.1.1.nupkg`, 93574 bytes, SHA-256 `7c0717e2cc44d2f79633509906d5d1fd49e4cbeeac137df2ad5ee886b5862a28`)
- Microsoft.Bcl.HashCode 1.1.1 (`Microsoft.Bcl.HashCode.1.1.1.nupkg`, 104231 bytes, SHA-256 `80fe99844b238db9b0e9ae3beec9bb52e3af185153c5961f444da42b12bc8e77`)
- Microsoft.EntityFrameworkCore 3.1.32 (`Microsoft.EntityFrameworkCore.3.1.32.nupkg`, 792986 bytes, SHA-256 `d39a5f1cc47c0f4e1278ccc29da0a2027756d5aa69ec79de0312e7dfa521e2af`)
- Microsoft.EntityFrameworkCore.Abstractions 3.1.32 (`Microsoft.EntityFrameworkCore.Abstractions.3.1.32.nupkg`, 45160 bytes, SHA-256 `908c75e8a95ffe50b03c13238842241eee0013cb2589329c593f0a2a6f4fee05`)
- Microsoft.EntityFrameworkCore.Analyzers 3.1.32 (`Microsoft.EntityFrameworkCore.Analyzers.3.1.32.nupkg`, 43824 bytes, SHA-256 `d5b0611a8b24aa3e58e7b223b0d0d14debae1dac42ce16687cd6eb1a305d554f`)
- Microsoft.EntityFrameworkCore.Relational 3.1.32 (`Microsoft.EntityFrameworkCore.Relational.3.1.32.nupkg`, 444016 bytes, SHA-256 `c498141f924e480767599ef54029e9c0df98294fde46a759d0e667ccab485041`)
- Microsoft.Extensions.Caching.Abstractions 3.1.32 (`Microsoft.Extensions.Caching.Abstractions.3.1.32.nupkg`, 66949 bytes, SHA-256 `d2c425ccf3efc622be1003feb5a5908fb31b07d42015a76873dec4a6a1f10897`)
- Microsoft.Extensions.Caching.Memory 3.1.32 (`Microsoft.Extensions.Caching.Memory.3.1.32.nupkg`, 71448 bytes, SHA-256 `4fc71f1ac3092742b248a18807f0e2c52dcdd626eb602e8a432343886e737375`)
- Microsoft.Extensions.Configuration 3.1.32 (`Microsoft.Extensions.Configuration.3.1.32.nupkg`, 69897 bytes, SHA-256 `c76cf43f2470508643ef77f4b9a98bd0953ccc190468114746fc024bd0268c71`)
- Microsoft.Extensions.Configuration.Abstractions 3.1.32 (`Microsoft.Extensions.Configuration.Abstractions.3.1.32.nupkg`, 60873 bytes, SHA-256 `b0c2e2812a1ef34ab832b974188ced644270febc61411d0f0e4ca8e03e7ebf4d`)
- Microsoft.Extensions.Configuration.Binder 3.1.32 (`Microsoft.Extensions.Configuration.Binder.3.1.32.nupkg`, 63478 bytes, SHA-256 `d326a4f57073aba69c88df3323b32d94881102813ab355117d773cbfbdfc9ae7`)
- Microsoft.Extensions.DependencyInjection 3.1.32 (`Microsoft.Extensions.DependencyInjection.3.1.32.nupkg`, 179475 bytes, SHA-256 `628192ecc095c03ca6bf9054f44ab2050292c9f31d3f7a6f93ffbfa15345e550`)
- Microsoft.Extensions.DependencyInjection.Abstractions 3.1.32 (`Microsoft.Extensions.DependencyInjection.Abstractions.3.1.32.nupkg`, 54719 bytes, SHA-256 `c50b63c5f7710c1ba8522400f6640f22a332d848689a25d480425c86f161b320`)
- Microsoft.Extensions.Logging 3.1.32 (`Microsoft.Extensions.Logging.3.1.32.nupkg`, 73498 bytes, SHA-256 `e111d03913601ffd8cec409634ddec450b6f3f85cf3b2003f9eb3067d3f493aa`)
- Microsoft.Extensions.Logging.Abstractions 3.1.32 (`Microsoft.Extensions.Logging.Abstractions.3.1.32.nupkg`, 60295 bytes, SHA-256 `e02b4df8bd38f93d6d44d1a6b3387f541b999fda5fa547fda00809f76d60a5b0`)
- Microsoft.Extensions.Options 3.1.32 (`Microsoft.Extensions.Options.3.1.32.nupkg`, 92317 bytes, SHA-256 `bcb06b879d725b305625c7048851af0c69965c8929313d510b042e851135c52f`)
- Microsoft.Extensions.Primitives 3.1.32 (`Microsoft.Extensions.Primitives.3.1.32.nupkg`, 80518 bytes, SHA-256 `0bb4a7e3d1e180650437ef4caf694555d13a70c410879b18f51295dab3325bf8`)
- Oracle.EntityFrameworkCore 3.19.80 (`Oracle.EntityFrameworkCore.3.19.80.nupkg`, 127108 bytes, SHA-256 `509a3359608cdf9f75840f617d9b25eb042a71b40325ad5e9a84bd74a72622f0`)
- Oracle.ManagedDataAccess.Core 2.19.80 (`Oracle.ManagedDataAccess.Core.2.19.80.nupkg`, 2819483 bytes, SHA-256 `37f7d9a16298d1df13dc8922eeeb4bedd1039bfca3db8664d5cc6ee64f1d51d3`)
- System.Buffers 4.5.1 (`System.Buffers.4.5.1.nupkg`, 93737 bytes, SHA-256 `c30b3dd2c7e2f4cee4b823d692fd42118309b42ab1f5007f923d329a5b0d6b12`)
- System.Collections.Immutable 1.7.1 (`System.Collections.Immutable.1.7.1.nupkg`, 595037 bytes, SHA-256 `58c30052aa314f7275816f4323cbf7d5502e870a937383e8b28b1ee63ab504da`)
- System.ComponentModel.Annotations 4.7.0 (`System.ComponentModel.Annotations.4.7.0.nupkg`, 758451 bytes, SHA-256 `3f11bd96f7f6bff20022cecb84ee14afe1295ff2f99d86c4b340f6d60ca9a11b`)
- System.Diagnostics.DiagnosticSource 4.7.1 (`System.Diagnostics.DiagnosticSource.4.7.1.nupkg`, 176397 bytes, SHA-256 `9764ccd697f2445ef45e6ce8cf5740a96901f3efcae9bf2de538fb685d543bd6`)
- System.Memory 4.5.4 (`System.Memory.4.5.4.nupkg`, 205467 bytes, SHA-256 `dec0847f33b8823e4260672d97d657411461c00ada3107ec7bbcb32a845eeb91`)
- System.Numerics.Vectors 4.4.0 (`System.Numerics.Vectors.4.4.0.nupkg`, 337043 bytes, SHA-256 `6ae5d02b67e52ff2699c1feb11c01c526e2f60c09830432258e0809486aabb65`)
- System.Runtime.CompilerServices.Unsafe 4.5.3 (`System.Runtime.CompilerServices.Unsafe.4.5.3.nupkg`, 102160 bytes, SHA-256 `96764c52a44ee1161151e48ef07489f72047a851cb55b99e9f01d6908536d1a9`)
- System.Threading.Tasks.Extensions 4.5.4 (`System.Threading.Tasks.Extensions.4.5.4.nupkg`, 89582 bytes, SHA-256 `a304a963cc0796c5179f9c6b7d8022bbce3b2fa7c029eb6196f631f7b462d678`)

## Fuentes

- https://osv.dev/vulnerability/GHSA-5pm2-9mr2-3frq
- https://learn.microsoft.com/en-us/ef/core/what-is-new/ef-core-3.x/
- https://docs.oracle.com/en/database/oracle/oracle-database/21/odpnt/index.html
