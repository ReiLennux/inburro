# inburro — Paquetes NuGet offline y utilidades para Oracle Service Bus

<div align="center">

[![.NET](https://img.shields.io/badge/.NET-NuGet_offline-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://www.nuget.org)
[![Oracle Service Bus](https://img.shields.io/badge/Oracle_Service_Bus-OSB-C74634?style=for-the-badge)](https://www.oracle.com/middleware/technologies/service-bus.html)
[![HTML](https://img.shields.io/badge/check.html-Vanilla_JS-E34F26?style=for-the-badge&logo=html5&logoColor=white)](check.html)
[![Markdown](https://img.shields.io/badge/Reportes-Markdown-000000?style=for-the-badge&logo=markdown&logoColor=white)](dependabot/reports)

**Paquetes NuGet con manifiestos verificables, reportes de remediación de CVEs y un comparador local de pipelines OSB.**

</div>

---

## Descripción

`inburro` reúne material de apoyo para trabajar sin conexión con dependencias .NET y para revisar integraciones en Oracle Service Bus. Incluye:

- Una caché de paquetes NuGet con cierre transitivo, manifiestos JSON con hashes SHA-256 y reportes Markdown de remediación o carga temporal.
- `check.html`, una aplicación autocontenida que traduce pipelines OSB a pasos legibles y compara exportaciones entre PROD y QA sin enviar datos a ningún servidor.
- `osb.md`, una guía de los tipos de archivo de un proyecto OSB y cómo se referencian entre sí.

---

## Características destacadas

- **Fuente NuGet local**: los `.nupkg` están organizados por paquete y versión para apuntar NuGet a `dependabot/packages`.
- **Manifiestos verificables**: cada paquete tiene versión origen/destino, CVEs, breaking changes, frameworks objetivo, cierre transitivo, lista de paquetes y hashes SHA-256.
- **Reportes de remediación**: detalle de CVEs, versión mínima corregida, breaking changes e impacto práctico.
- **Comparador OSB offline**: procesa `.jar` o archivos `.pipeline` en el navegador; la CSP bloquea conexiones externas.
- **Traducción de pipelines**: convierte stages, acciones, variables y llamadas `wsCallout` en una vista legible.
- **Rastreo en QA**: busca un tipo, variable o XQuery y señala referencias afectadas.
- **Guía OSB**: explica `.proxy`, `.pipeline`, `.bix`, `.flow`, `.wsdl`, `.wadl`, `.xsd`, `.dvm`, `.xqy`, `.xsl`, `.nxsd`, `.mfl`, `.xref`, `.dtd` y archivos de seguridad.

---

## Paquetes incluidos

| Paquete | Versión origen → destino | Tipo | Paquetes en el cierre | CVEs detectados | Target solicitado |
| --- | --- | --- | --- | --- | --- |
| `CoreWCF.Primitives` | `1.4.1` → `1.9.2` | Remediación | 49 | 9 advisories (7 con CVE y 2 solo GHSA) | `net6.0` |
| `Microsoft.AspNetCore.Server.Kestrel.Core` | `2.1.25` → `2.3.6` | Remediación | 30 | 1 (`CVE-2025-55315`) | `net6.0` |
| `Oracle.EntityFrameworkCore` | `3.19.80` | Carga temporal | 27 | 1 transitivo (`Oracle.ManagedDataAccess.Core` `2.19.80`, `CVE-2023-21893`) | `netcoreapp3.1` |
| `Oracle.ManagedDataAccess.Core` | `2.19.80` | Carga temporal | 1 | 1 (`CVE-2023-21893`) | `netcoreapp3.1` |
| `Microsoft.AspNetCore.App.Ref` | `3.1.10` | Carga temporal | 1 | 0 | `netcoreapp3.1` |
| `System.IO.FileSystem.Watcher` | `4.3.0` | Carga temporal | 22 | 0 | `net6.0` |

Cada fila tiene su manifiesto en `dependabot/manifests/<Paquete>.json` y su reporte en `dependabot/reports/`.

---

## Contenido del repositorio

```text
inburro/
├── check.html                  # Comparador OSB PROD vs QA (offline)
├── osb.md                      # Guía de archivos de Oracle Service Bus
├── dependabot/
│   ├── manifests/              # Un JSON por paquete con dependencias, CVEs y hashes
│   ├── packages/               # .nupkg organizados por paquete y versión
│   └── reports/                # Informes Markdown de remediación o carga temporal
└── README.md
```

### Formato de los manifiestos

Campos habituales en `dependabot/manifests/*.json`:

- `package`, `sourceVersion`, `targetVersion` (o `version` en cargas temporales).
- `temporary`, `reason`, `targetFrameworkRequested` en cargas temporales.
- `cves`, `patchedVersion`, `breakingChanges`.
- `targetFrameworks`: dependencias directas, paquetes resueltos y árbol de dependencias por framework.
- `packages`: lista de paquetes descargados con nombre, versión y `sha256`.
- `generatedAt`: fecha de generación del manifiesto.

### Uso como fuente NuGet local

Crea un `NuGet.Config` en el proyecto consumidor y apunta a la carpeta de paquetes:

```xml
<configuration>
  <packageSources>
    <add key="inburro-local" value="/ruta/a/inburro/dependabot/packages" />
  </packageSources>
</configuration>
```

NuGet busca recursivamente en fuentes locales, por lo que la estructura `packages/<Paquete>/<Versión>/` es suficiente. Para verificar la descarga, contrasta los archivos con la lista `packages` y el campo `sha256` del manifiesto correspondiente.

---

## Comparador OSB (`check.html`)

Abre el archivo directamente en un navegador moderno. No requiere servidor, build ni internet; la página declara `Content-Security-Policy` con `default-src 'none'` y procesa los archivos en memoria.

### Funciones

1. **Leer un pipeline en lenguaje sencillo**: selecciona un `.pipeline`, `.jar` o `.sbar` y pulsa *Traducir*.
2. **Comparar PROD contra QA**: carga las dos exportaciones y pulsa *Comparar*.
3. **Filtrar ruido**: el campo *Ignorar stages o variables que contengan* viene con `report` por defecto.
4. **Rastrear en QA**: busca un tipo, variable o XQuery en la exportación de QA.

La comparación ignora IDs, prefijos de namespace y espacios que cambian sin afectar la lógica. Detecta contenido modificado, stages agregados, eliminados o reordenados y muestra alertas sobre referencias o variables afectadas.

---

## Guía OSB (`osb.md`)

Resumen en español de los archivos de un proyecto OSB:

- **Flujo de una petición**: `.proxy` → `.pipeline` → `.bix` → backend y el camino de respuesta o error.
- **Servicios y lógica**: `.proxy`, `.pipeline`, `.bix`/`.biz`, `.flow` (Split-Join), acciones, routers y handlers de error.
- **Datos y transformación**: `.wsdl`, `.wadl`, `.xsd`, `.dvm`, `.xqy`, `.xsl`, `.nxsd`, `.mfl`, `.xref`, `.dtd`, `.xml`.
- **Seguridad y conexiones**: cuentas `.sa`, certificados `.skp`, políticas y adaptadores `.jca`.
- **Empaquetado**: cómo se agrupan los archivos dentro del jar.

El documento marca con `(verificado)` las etiquetas observadas en pipelines reales y con `(por confirmar)` los puntos de conocimiento general pendientes de confirmar.

---

## Requisitos

- Un navegador moderno para `check.html`.
- Acceso de lectura a `dependabot/packages` si se usa como fuente NuGet local.
- Un visor Markdown para `osb.md` y los reportes.

---

## Alcance y limitaciones

- Los paquetes son una caché puntual para escenarios concretos, no un espejo completo de NuGet.
- Los reportes reflejan la fecha y el alcance indicados en cada archivo; no son una auditoría continua.
- Los manifiestos de cargas temporales conservan versiones solicitadas que pueden seguir afectadas por CVEs; revisa `reason` y `cves` antes de usarlos.
- `check.html` no interpreta todos los tipos de artefacto OSB ni ejecuta el pipeline; solo compara XML y lo resume.
- El repositorio no declara licencia.
