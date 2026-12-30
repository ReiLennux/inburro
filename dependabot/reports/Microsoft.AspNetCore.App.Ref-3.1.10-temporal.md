# Carga temporal: Microsoft.AspNetCore.App.Ref 3.1.10

- Fecha: 2026-12-29
- Paquete: Microsoft.AspNetCore.App.Ref
- Versión: 3.1.10
- Target framework del proyecto: netcoreapp3.1
- Tipo de paquete: DotnetPlatform (targeting pack de ASP.NET Core)
- Estado: carga temporal solicitada; el proyecto declara requerir la versión 3.1.10

## CVEs

OSV no devuelve vulnerabilidades para `Microsoft.AspNetCore.App.Ref` 3.1.10. Es un paquete de ensamblados de referencia (`ref/netcoreapp3.1`, 131 DLL) sin lógica de ejecución; los parches de seguridad de ASP.NET Core 3.1 se distribuyen en el runtime compartido `Microsoft.AspNetCore.App.Runtime` y en los pack de SDK. Se registra además que `Microsoft.AspNetCore.App.Runtime.linux-x64` 3.1.10 sí tiene advisories asociados, por lo que el runtime de la aplicación debe actualizarse aparte si aún está en 3.1.10.

## Dependencias transitivas

El `.nuspec` de 3.1.10 no declara ningún grupo `<dependencies>`. Por tanto el árbol transitivo es el propio paquete; no hay `.nupkg` adicionales que descargar.

```text
Microsoft.AspNetCore.App.Ref 3.1.10 (ref netcoreapp3.1; sin dependencias de paquete)
```

## Validación

- `Microsoft.AspNetCore.App.Ref.3.1.10.nupkg` descargado en `dependabot/packages/Microsoft.AspNetCore.App.Ref/3.1.10/` (2535203 bytes, SHA-256 `e750f55e4a8530f1c9cce9add4743405fd67f4ad1abb0132c5326ea80ffcc476`).
- `unzip -t` correcto.
- `.nuspec` coincide: id `Microsoft.AspNetCore.App.Ref`, versión `3.1.10`.
- Assets observados: `ref/netcoreapp3.1/`.
- Manifiesto: `dependabot/manifests/Microsoft.AspNetCore.App.Ref.json`.

## global.json y targeting packs

`global.json` fija la versión del SDK de .NET, no versiones de paquetes NuGet. El SDK resuelve `Microsoft.AspNetCore.App.Ref` según el `TargetFramework` del proyecto (`netcoreapp3.1` → 3.1.x) y su tabla interna de `KnownFrameworkReference`. Para que la resolución sea determinista hay que fijar el SDK exacto en `global.json`, en lugar de intentar fijar `Microsoft.AspNetCore.App.Ref` como `PackageReference`.

## Fuentes

- https://learn.microsoft.com/en-us/dotnet/core/tools/global-json
- https://github.com/dotnet/aspnetcore/releases/tag/v3.1.10
- https://github.com/aspnet/AspNetCore/commit/e3187077455f953200e3c930430808a30f48b82e
- https://api.osv.dev/v1/query
