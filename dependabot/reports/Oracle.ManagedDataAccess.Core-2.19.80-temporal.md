# Carga temporal: Oracle.ManagedDataAccess.Core 2.19.80

- Fecha: 2026-12-30
- Paquete: Oracle.ManagedDataAccess.Core
- Versión: 2.19.80
- Target framework solicitado: netcoreapp3.1
- Grupo activo del paquete: .NETStandard2.0 (sin dependencias)
- Estado: carga temporal solicitada explícitamente por el usuario.

## CVEs

- GHSA-5pm2-9mr2-3frq / CVE-2023-21893, CVSS 3.1 7.5 (alto).
- Afecta Oracle.ManagedDataAccess.Core 2.19.0 a 2.19.179; corregido en 2.19.180.
- El paquete 2.19.80 se descargó por pedido explícito. Alternativa corregida: 2.19.180, misma línea 2.19.x, mismo activo netstandard2.0 y sin dependencias; no se identifican breaking changes.

## Breaking changes

No hay cambio de versión respecto de lo pedido. Pasar a 2.19.180 no cambia el target framework ni las dependencias del paquete; el rango de Oracle.EntityFrameworkCore 3.19.80 admite hasta 2.20.0 exclusive.

## Validación

- `unzip -t` correcto.
- `.nuspec` coincide: id `Oracle.ManagedDataAccess.Core`, versión `2.19.80`.
- Sin dependencias transitivas: el nuspec no declara `<dependencies>`.
- Manifiesto: `dependabot/manifests/Oracle.ManagedDataAccess.Core.json`.

## Árbol de dependencias para netcoreapp3.1

```text
Oracle.ManagedDataAccess.Core 2.19.80 (netcoreapp3.1; activo lib/netstandard2.0; sin dependencias)
```

## Paquete descargado y validado

- Oracle.ManagedDataAccess.Core 2.19.80 (`Oracle.ManagedDataAccess.Core.2.19.80.nupkg`, 2819483 bytes, SHA-256 `37f7d9a16298d1df13dc8922eeeb4bedd1039bfca3db8664d5cc6ee64f1d51d3`)

## Fuentes

- https://osv.dev/vulnerability/GHSA-5pm2-9mr2-3frq
- https://docs.oracle.com/en/database/oracle/oracle-database/21/odpnt/index.html
