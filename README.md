# inburro

Repositorio de apoyo para el trabajo sin conexión con paquetes NuGet y para documentación técnica de integraciones .NET y Oracle Service Bus. Reúne paquetes descargados con sus manifiestos de verificación, reportes de auditoría de dependencias y dos herramientas de consulta: un comparador visual de configuraciones OSB y una guía de archivos OSB.

## Contenido

### Paquetes NuGet offline (`dependabot/`)

- `dependabot/manifests/`: un JSON por paquete con versiones de origen y destino, CVEs detectados, cambios incompatibles, frameworks objetivo, árbol de dependencias, lista de paquetes descargados y hashes SHA-256.
- `dependabot/packages/<Paquete>/<Versión>/`: archivos `.nupkg` del paquete principal y de su cierre transitivo, listos para una fuente NuGet local.
- `dependabot/reports/`: informes Markdown de remediación o carga temporal con el detalle de CVEs, versiones corregidas y justificación de cada paquete.

Paquetes documentados actualmente:

- `CoreWCF.Primitives` de `1.4.1` a `1.9.2`.
- `Microsoft.AspNetCore.Server.Kestrel.Core` de `2.1.25` a `2.3.6`.
- `Microsoft.AspNetCore.App.Ref` `3.1.10` (carga temporal).
- `Oracle.EntityFrameworkCore` `3.19.80` (carga temporal con cierre transitivo).
- `Oracle.ManagedDataAccess.Core` `2.19.80` (carga temporal).
- `System.IO.FileSystem.Watcher` `4.3.0` (carga temporal).

Para usar los paquetes como fuente local, apunta NuGet a la carpeta que contiene los `.nupkg`. Por ejemplo, crea un `NuGet.Config` en el proyecto consumidor:

```xml
<configuration>
  <packageSources>
    <add key="inburro-local" value="/ruta/a/inburro/dependabot/packages" />
  </packageSources>
</configuration>
```

NuGet busca de forma recursiva en una fuente local, por lo que los archivos organizados por paquete y versión son suficientes. Verifica los hashes contra el campo `sha256` y la lista `packages` del manifiesto correspondiente.

### Comparador OSB (`check.html`)

Aplicación HTML autocontenida para comparar exportaciones de Oracle Service Bus (archivos `.pipeline` o `.jar`) entre PROD y QA. Se abre directamente en el navegador y procesa los archivos localmente, sin enviarlos a ningún servidor.

Funciones:

- Traduce un pipeline o jar a pasos legibles en lenguaje sencillo.
- Compara PROD contra QA e informa diferencias por pipeline y stage.
- Ignora ruido de IDs, prefijos, espacios y elementos que coincidan con el filtro de ignorados (por defecto `report`).
- Detecta cambios de contenido, stages agregados, eliminados o reordenados.
- Permite rastrear un tipo, variable o XQuery en QA.
- Muestra alertas sobre referencias o variables afectadas.

### Guía de Oracle Service Bus (`osb.md`)

Resumen de los tipos de archivo que aparecen en un proyecto OSB: `.proxy`, `.pipeline`, `.bix`, `.flow`, `.wsdl`, `.wadl`, `.xsd`, `.dvm`, `.xqy`, `.xsl`, `.nxsd`, `.mfl`, `.xref`, `.dtd`, `.xml`, archivos de seguridad y empaquetado. Explica el recorrido de una petición, qué usa cada archivo y cómo se referencian entre sí.

## Requisitos

- Un navegador moderno para `check.html`.
- Acceso de lectura a las carpetas de paquetes para usarlas como fuente NuGet local.
- PowerShell o cualquier visor Markdown para leer `osb.md` y los reportes.

## Alcance y limitaciones

- Los paquetes incluidos son una caché puntual para escenarios concretos, no un espejo completo de NuGet. Revisa las versiones y frameworks antes de reutilizarlos.
- Los reportes reflejan la fecha y el alcance del análisis indicados en cada archivo; no constituyen una auditoría continua.
- El repositorio no declara licencia.
