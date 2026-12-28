# Análisis de remediación: CoreWCF.Primitives 1.4.1 → 1.9.2

- Fecha: 2026-12-28
- Paquete: CoreWCF.Primitives
- Versión de origen: 1.4.1
- Target framework solicitado: net6.0
- Versión mínima corregida propuesta: 1.9.2
- Estado: DETENIDO por breaking changes. No se descargaron paquetes ni se modificó `packages/` ni `manifests/`.

## 1. CVEs y advisories detectados para 1.4.1

Lote de junio de 2026, corregido en 1.8.1 (rango afectado `< 1.8.1`; además existió un rango `>= 1.9.0, < 1.9.1` corregido en 1.9.1, no aplicable a 1.4.1):

- CVE-2026-54782 / GHSA-xjr9-gg9q-jx3v — crítica, CVSS 3.1 10.0 — Authentication bypass en la validación de firma de tokens SAML 1.1 / 2.0.
- CVE-2026-54781 / GHSA-48pq-2xq3-c2m4 — alta, CVSS 3.1 7.4 — No se aplican los métodos `SubjectConfirmation` ni las proof keys de tipo holder-of-key en SAML.
- CVE-2026-54783 / GHSA-gqv6-pwcg-87r8 — alta, CVSS 3.1 7.4 — XML Signature Wrapping en la verificación de firmas endorsing/supporting de WS-Security; permite replay de mensajes firmados capturados.
- CVE-2026-54774 / GHSA-rpj7-hr7h-w6p9 — alta, CVSS 3.1 7.4 — `SamlSerializer` omite la verificación de `SignatureValue` cuando el token de firma SAML no es un certificado X.509.
- CVE-2026-54779 / GHSA-9jr3-rj99-8jq3 — media, CVSS 3.1 5.9 — La protección anti-replay de tokens SAML no opera.
- CVE-2026-54773 / GHSA-jc6x-rj79-w4mx — media, CVSS 3.1 5.9 — Sustitución de firma en WS-Security por búsqueda de `Signature` en todo el documento.
- CVE-2026-54780 / GHSA-4v55-cpmv-3vcm — baja, CVSS 3.1 3.7 — Bypass de `DigestMethod` / algorithm-suite en `Reference` de WS-Security.

Lote de noviembre de 2026 (publicado el 2026-11-21), corregido en 1.9.2:

- GHSA-3f6m-8554-vq58 — crítica, CVSS 3.1 9.1 — sin CVE asignado — La federación SAML 1.1 acepta assertions de emisores desconocidos o no confiables; la validación de issuer falla en abierto (`<= 1.9.1`).
- GHSA-5rwx-f2cj-3q7r — alta, CVSS 3.1 7.4 — sin CVE asignado — Se aceptan datos X.509 sin formato de certificado plano en tokens de seguridad SOAP y datos asociados (`< 1.9.2`).

Total: 9 advisories que afectan a CoreWCF.Primitives 1.4.1 (7 con CVE y 2 solo con GHSA). La consulta a OSV para 1.4.1 devolvió los 7 GHSAs de junio; los 2 advisories de noviembre se detectaron en los GitHub Security Advisories oficiales del repositorio CoreWCF y aún no estaban sincronizados en OSV al momento de la consulta.

Nota: GHSA-q25m-3c62-qch4 (crítica, 9.1, corregida en 1.9.2) afecta a `>= 1.9.0, <= 1.9.1`; no afecta a 1.4.1 pero queda cubierta por 1.9.2. GHSA-36cw-mv2m-c7m8 afecta a CoreWCF.NetFramingBase, no a CoreWCF.Primitives.

## 2. Versión mínima corregida y alternativa

- Mínimo que corrige los 7 CVE de junio: 1.8.1.
- Mínimo que corrige todos los advisories que afectan a 1.4.1: 1.9.2 (1.8.1 y 1.9.1 siguen vulnerables a GHSA-3f6m-8554-vq58 y GHSA-5rwx-f2cj-3q7r).
- CoreWCF.Primitives 1.9.2 publica `lib/netstandard2.0/CoreWCF.Primitives.dll`, consumible desde net6.0. Las notas de versión oficiales indican soporte para .NET Framework 4.6.2+, .NET 8, .NET 9 y .NET 10 sobre .NET Standard 2.0; .NET 6 no figura nominalmente en esas notas.
- Alternativa sin romper compatibilidad: no existe. Cualquier versión que corrija los CVE (1.8.1 o superior) ya incluye los cambios de API y comportamiento introducidos desde 1.5.x hasta 1.8.0.

## 3. Breaking changes entre 1.4.1 y 1.9.2

Sí existen. El flujo se detiene antes de descargar paquetes o escribir en `packages/`.

Cambios que afectan a la API pública o al comportamiento de CoreWCF.Primitives, según notas oficiales y comparación de tags:

- v1.6.0 — Cambio binario (no de compilación): propiedades estáticas `Name` de tipos de message property pasan de propiedad estática a `const string` (p. ej. `HttpRequestMessageProperty.Name`). Código ya compilado contra 1.4.1 debe recompilarse.
- v1.7.0 — Cambio de comportamiento: `OperationBehaviorAttribute.AutoDisposeParameters` cambia su valor por defecto de `false` a `true` (PR #1464).
- v1.8.0 — `SecureConversationDictionary` y tipos derivados pasan a `internal` (PR #1602, issue #1568).
- v1.8.0 — `XmlAttributeHolder` pasa a `internal` (PR #1594, issue #1566).
- v1.8.0 — `SamlSerializer` se mueve al namespace correcto; el tipo en el namespace anterior queda marcado `[Obsolete]` pero sigue funcional (PR #1591, issue #1569).
- v1.8.0 — `MessagePropertyAttribute` se mueve al namespace correcto y no se mantiene el namespace anterior; es un cambio que rompe compilación en código que use el namespace antiguo (PR #1592, issue #1567).
- v1.8.1 — `DefaultTokenReplayCache.TryAdd` rechaza duplicados (cambio de comportamiento ligado a la corrección anti-replay).

Impacto práctico: si el proyecto no referencia `SecureConversationDictionary`, `XmlAttributeHolder`, `MessagePropertyAttribute` en el namespace antiguo ni depende del valor por defecto de `AutoDisposeParameters`, la actualización puede ser compatible en la práctica, pero no hay garantía sin revisar el código. Requiere confirmación explícita del usuario antes de continuar con la descarga y subida de paquetes.

## 4. Árbol de dependencias por target framework

Target framework solicitado: net6.0. El `.nuspec` de CoreWCF.Primitives 1.9.2 contiene un único grupo, `.NETStandard2.0` (32 dependencias directas). El árbol siguiente resuelve para net6.0 eligiendo en cada dependencia transitiva el grupo compatible más cercano (net6.0 > net5.0/netcoreapp > netstandard2.1 > netstandard2.0 > netstandard1.x). Total del cierre: 49 paquetes incluido el raíz.

```text
CoreWCF.Primitives 1.9.2 [net6.0; activo lib/netstandard2.0]
├─ Microsoft.AspNetCore.Authorization 2.3.10
│  ├─ Microsoft.Extensions.Logging.Abstractions 8.0.3
│  │  └─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2
│  └─ Microsoft.Extensions.Options 8.0.2
│     ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (ya listado)
│     └─ Microsoft.Extensions.Primitives 8.0.0
│        └─ System.Runtime.CompilerServices.Unsafe 6.1.2
├─ Microsoft.AspNetCore.DataProtection 2.3.10
│  ├─ Microsoft.AspNetCore.Cryptography.Internal 2.3.9
│  ├─ Microsoft.AspNetCore.DataProtection.Abstractions 2.3.10
│  ├─ Microsoft.AspNetCore.Hosting.Abstractions 2.3.10
│  │  ├─ Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.10
│  │  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.10
│  │  │  │  └─ Microsoft.Extensions.Primitives 8.0.0 (ya listado)
│  │  │  └─ Microsoft.Extensions.Configuration.Abstractions 8.0.0
│  │  │     └─ Microsoft.Extensions.Primitives 8.0.0 (ya listado)
│  │  ├─ Microsoft.AspNetCore.Http.Abstractions 2.3.10
│  │  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.10 (ya listado)
│  │  │  └─ System.Text.Encodings.Web 8.0.0
│  │  │     └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (ya listado)
│  │  └─ Microsoft.Extensions.Hosting.Abstractions 8.0.1
│  │     ├─ Microsoft.Extensions.Configuration.Abstractions 8.0.0 (ya listado)
│  │     ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (ya listado)
│  │     ├─ Microsoft.Extensions.Diagnostics.Abstractions 8.0.1
│  │     │  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (ya listado)
│  │     │  ├─ Microsoft.Extensions.Options 8.0.2 (ya listado)
│  │     │  └─ System.Diagnostics.DiagnosticSource 8.0.1
│  │     │     └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (ya listado)
│  │     ├─ Microsoft.Extensions.FileProviders.Abstractions 8.0.0
│  │     │  └─ Microsoft.Extensions.Primitives 8.0.0 (ya listado)
│  │     └─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (ya listado)
│  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (ya listado)
│  ├─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (ya listado)
│  ├─ Microsoft.Extensions.Options 8.0.2 (ya listado)
│  ├─ Microsoft.Win32.Registry 4.5.0
│  │  ├─ System.Security.AccessControl 4.5.0
│  │  │  ├─ Microsoft.NETCore.Platforms 2.0.0
│  │  │  └─ System.Security.Principal.Windows 5.0.0
│  │  └─ System.Security.Principal.Windows 5.0.0 (ya listado)
│  ├─ System.Security.Cryptography.Xml 8.0.5
│  │  └─ System.Security.Cryptography.Pkcs 8.0.2
│  │     └─ System.Formats.Asn1 10.0.2
│  │        └─ System.Memory 4.6.3
│  └─ System.Security.Principal.Windows 5.0.0 (ya listado)
├─ Microsoft.AspNetCore.DataProtection.Abstractions 2.3.10 (ya listado)
├─ Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.10 (ya listado)
├─ Microsoft.AspNetCore.Http.Abstractions 2.3.10 (ya listado)
├─ Microsoft.Bcl.AsyncInterfaces 8.0.0
├─ Microsoft.Bcl.HashCode 6.0.0
├─ Microsoft.Extensions.Caching.Memory 8.0.1
│  ├─ Microsoft.Extensions.Caching.Abstractions 8.0.0
│  │  └─ Microsoft.Extensions.Primitives 8.0.0 (ya listado)
│  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (ya listado)
│  ├─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (ya listado)
│  ├─ Microsoft.Extensions.Options 8.0.2 (ya listado)
│  └─ Microsoft.Extensions.Primitives 8.0.0 (ya listado)
├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (ya listado)
├─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (ya listado)
├─ Microsoft.Extensions.ObjectPool 8.0.11
├─ Microsoft.Extensions.Primitives 8.0.0 (ya listado)
├─ Microsoft.IdentityModel.Tokens 8.19.1
│  ├─ Microsoft.IdentityModel.Logging 8.19.1
│  │  └─ Microsoft.IdentityModel.Abstractions 8.19.1
│  ├─ Microsoft.Bcl.Cryptography 10.0.2
│  │  ├─ System.Formats.Asn1 10.0.2 (ya listado)
│  │  └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (ya listado)
│  ├─ Microsoft.Bcl.TimeProvider 8.0.1
│  │  └─ Microsoft.Bcl.AsyncInterfaces 8.0.0 (ya listado)
│  └─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (ya listado)
├─ Microsoft.IdentityModel.Tokens.Saml 8.19.1
│  ├─ Microsoft.IdentityModel.Tokens 8.19.1 (ya listado)
│  └─ Microsoft.IdentityModel.Xml 8.19.1
│     └─ Microsoft.IdentityModel.Tokens 8.19.1 (ya listado)
├─ System.DirectoryServices 8.0.0
├─ System.DirectoryServices.Protocols 8.0.2
├─ System.IO.Pipelines 8.0.0
├─ System.Reflection.DispatchProxy 4.8.2
├─ System.Security.Cryptography.ProtectedData 8.0.0
├─ System.Security.Cryptography.Xml 8.0.5 (ya listado)
├─ System.Security.Principal.Windows 5.0.0 (ya listado)
├─ System.Threading.Tasks.Extensions 4.6.3
├─ System.Web.Services.Description 8.1.2
├─ Microsoft.AspNetCore.Hosting.Abstractions 2.3.10 (ya listado)
├─ Microsoft.AspNetCore.Http.Features 2.3.10 (ya listado)
├─ Microsoft.Extensions.Hosting.Abstractions 8.0.1 (ya listado)
├─ Microsoft.Extensions.Options 8.0.2 (ya listado)
├─ System.Buffers 4.6.1
├─ System.Memory 4.6.3 (ya listado)
├─ System.Security.Cryptography.Pkcs 8.0.2 (ya listado)
├─ System.Text.Encodings.Web 8.0.0 (ya listado)
└─ System.Text.Json 8.0.6
   ├─ System.Text.Encodings.Web 8.0.0 (ya listado)
   └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (ya listado)
```

## 5. Estado de la remediación

- No se descargaron `.nupkg`.
- No se creó ni modificó `dependabot/packages/CoreWCF.Primitives/`.
- No se creó ni modificó `dependabot/manifests/CoreWCF.Primitives.json`.
- Solo se genera y sube este reporte de análisis.

Para continuar con la descarga, validación `unzip -t`, manifiesto y commit de paquetes se requiere confirmación del usuario tras revisar los breaking changes de la sección 3.

## 6. Fuentes

Advisories (GitHub Security Advisories oficiales del repositorio CoreWCF):

- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-xjr9-gg9q-jx3v
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-48pq-2xq3-c2m4
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-gqv6-pwcg-87r8
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-rpj7-hr7h-w6p9
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-9jr3-rj99-8jq3
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-jc6x-rj79-w4mx
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-4v55-cpmv-3vcm
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-3f6m-8554-vq58
- https://github.com/CoreWCF/CoreWCF/security/advisories/GHSA-5rwx-f2cj-3q7r

OSV:

- https://osv.dev/vulnerability/GHSA-xjr9-gg9q-jx3v
- https://osv.dev/vulnerability/GHSA-48pq-2xq3-c2m4
- https://osv.dev/vulnerability/GHSA-gqv6-pwcg-87r8
- https://osv.dev/vulnerability/GHSA-rpj7-hr7h-w6p9
- https://osv.dev/vulnerability/GHSA-9jr3-rj99-8jq3
- https://osv.dev/vulnerability/GHSA-jc6x-rj79-w4mx
- https://osv.dev/vulnerability/GHSA-4v55-cpmv-3vcm

Notas de versión y breaking changes:

- https://github.com/CoreWCF/CoreWCF/releases/tag/v1.6.0
- https://github.com/CoreWCF/CoreWCF/releases/tag/v1.7.0
- https://github.com/CoreWCF/CoreWCF/releases/tag/v1.8.0
- https://github.com/CoreWCF/CoreWCF/releases/tag/v1.8.1
- https://github.com/CoreWCF/CoreWCF/releases/tag/v1.9.1
- https://github.com/CoreWCF/CoreWCF/releases/tag/v1.9.2

PRs e issues de cambios de API:

- https://github.com/CoreWCF/CoreWCF/pull/1602
- https://github.com/CoreWCF/CoreWCF/pull/1594
- https://github.com/CoreWCF/CoreWCF/pull/1591
- https://github.com/CoreWCF/CoreWCF/pull/1592
- https://github.com/CoreWCF/CoreWCF/pull/1464
- https://github.com/CoreWCF/CoreWCF/issues/1566
- https://github.com/CoreWCF/CoreWCF/issues/1567
- https://github.com/CoreWCF/CoreWCF/issues/1568
- https://github.com/CoreWCF/CoreWCF/issues/1569

Metadatos de dependencias del código fuente oficial:

- https://github.com/CoreWCF/CoreWCF/blob/v1.9.2/src/CoreWCF.Primitives/src/CoreWCF.Primitives.csproj
- https://github.com/CoreWCF/CoreWCF/blob/v1.9.2/Directory.Packages.props
