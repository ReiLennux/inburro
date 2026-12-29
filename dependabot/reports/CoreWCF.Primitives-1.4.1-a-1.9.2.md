# Análisis de remediación: CoreWCF.Primitives 1.4.1 → 1.9.2

- Fecha de análisis: 2026-12-28
- Fecha de descarga: 2026-12-29
- Paquete: CoreWCF.Primitives
- Versión de origen: 1.4.1
- Target framework solicitado: net6.0
- Versión mínima corregida propuesta: 1.9.2
- Estado: descarga completada con confirmación explícita del usuario. 49 paquetes descargados, validados con `unzip -t` y verificados contra su `.nuspec`; manifiesto generado.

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

Sí existen. El flujo se detuvo y, tras la confirmación explícita del usuario, se continuó con la descarga de 1.9.2.

Cambios que afectan a la API pública o al comportamiento de CoreWCF.Primitives, según notas oficiales, comparación de tags y código fuente de 1.9.2:

- v1.6.0 — Cambio binario (no de compilación): propiedades estáticas `Name` pasan a `const string` (en CoreWCF.Primitives: `CoreWCF.Channels.RemoteEndpointMessageProperty.Name`; en CoreWCF.Http: `HttpRequestMessageProperty.Name` y `HttpResponseMessageProperty.Name`). Código ya compilado contra 1.4.1 debe recompilarse.
- v1.7.0 — Cambio de comportamiento: `OperationBehaviorAttribute.AutoDisposeParameters` cambia su valor por defecto de `false` a `true` (PR #1464).
- v1.8.0 — `CoreWCF.SecureConversationDictionary` y `CoreWCF.SecureConversationDec2005Dictionary` pasan a `internal` (PR #1602, issue #1568).
- v1.8.0 — `CoreWCF.Channels.XmlAttributeHolder` pasa a `internal` (PR #1594, issue #1566).
- v1.8.0 — `SamlSerializer` se mueve a `CoreWCF.IdentityModel.Tokens`; el tipo antiguo en `CoreWCF.Security` queda como `[Obsolete]` y sigue disponible en 1.9.2 (PR #1591, issue #1569).
- v1.8.0 — `MessagePropertyAttribute` se mueve a `CoreWCF`; el tipo antiguo en `CoreWCF.Description` queda como `[Obsolete]` en 1.9.2 y el cargador admite el atributo heredado (PR #1592, issue #1567).
- v1.8.1 — `DefaultTokenReplayCache.TryAdd` rechaza duplicados (cambio de comportamiento ligado a la corrección anti-replay; tipo internal).

Impacto práctico: si el proyecto no usa `SecureConversationDictionary`, `SecureConversationDec2005Dictionary` ni `XmlAttributeHolder`, y compila sin `TreatWarningsAsErrors` o migra los atributos obsoletos, la actualización es viable. `AutoDisposeParameters` exige revisar operaciones que dependan de que no se dispongan parámetros o retornos `IDisposable`. La descarga y el manifiesto se generaron porque el usuario autorizó expresamente "descarga la 1.9.2".

## 4. Árbol de dependencias por target framework

Target framework solicitado: net6.0. El `.nuspec` de CoreWCF.Primitives 1.9.2 contiene un único grupo, `.NETStandard2.0` (32 dependencias directas). El árbol siguiente resuelve para net6.0 eligiendo en cada dependencia transitiva el grupo compatible más cercano (net6.0 > net5.0/netcoreapp > netstandard2.1 > netstandard2.0 > netstandard1.x). Total del cierre: 49 paquetes incluido el raíz.

```text
CoreWCF.Primitives 1.9.2 (net6.0; grupo .NETStandard2.0)
├─ Microsoft.AspNetCore.Authorization 2.3.10
│  ├─ Microsoft.Extensions.Logging.Abstractions 8.0.3
│  │  └─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2
│  └─ Microsoft.Extensions.Options 8.0.2
│     ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│     └─ Microsoft.Extensions.Primitives 8.0.0
│        └─ System.Runtime.CompilerServices.Unsafe 6.1.2
├─ Microsoft.AspNetCore.DataProtection 2.3.10
│  ├─ Microsoft.AspNetCore.Cryptography.Internal 2.3.9
│  ├─ Microsoft.AspNetCore.DataProtection.Abstractions 2.3.10
│  ├─ Microsoft.AspNetCore.Hosting.Abstractions 2.3.10
│  │  ├─ Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.10
│  │  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.10
│  │  │  │  └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│  │  │  └─ Microsoft.Extensions.Configuration.Abstractions 8.0.0
│  │  │     └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│  │  ├─ Microsoft.AspNetCore.Http.Abstractions 2.3.10
│  │  │  ├─ Microsoft.AspNetCore.Http.Features 2.3.10 (repetido)
│  │  │  └─ System.Text.Encodings.Web 8.0.0
│  │  │     └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (repetido)
│  │  └─ Microsoft.Extensions.Hosting.Abstractions 8.0.1
│  │     ├─ Microsoft.Extensions.Configuration.Abstractions 8.0.0 (repetido)
│  │     ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│  │     ├─ Microsoft.Extensions.Diagnostics.Abstractions 8.0.1
│  │     │  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│  │     │  ├─ Microsoft.Extensions.Options 8.0.2 (repetido)
│  │     │  └─ System.Diagnostics.DiagnosticSource 8.0.1
│  │     │     └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (repetido)
│  │     ├─ Microsoft.Extensions.FileProviders.Abstractions 8.0.0
│  │     │  └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│  │     └─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (repetido)
│  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│  ├─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (repetido)
│  ├─ Microsoft.Extensions.Options 8.0.2 (repetido)
│  ├─ Microsoft.Win32.Registry 4.5.0
│  │  ├─ System.Security.AccessControl 4.5.0
│  │  │  ├─ Microsoft.NETCore.Platforms 2.0.0
│  │  │  └─ System.Security.Principal.Windows 5.0.0
│  │  └─ System.Security.Principal.Windows 5.0.0 (repetido)
│  ├─ System.Security.Cryptography.Xml 8.0.5
│  │  └─ System.Security.Cryptography.Pkcs 8.0.2
│  │     └─ System.Formats.Asn1 10.0.2
│  │        └─ System.Memory 4.6.3
│  └─ System.Security.Principal.Windows 5.0.0 (repetido)
├─ Microsoft.AspNetCore.DataProtection.Abstractions 2.3.10 (repetido)
├─ Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.10 (repetido)
├─ Microsoft.AspNetCore.Http.Abstractions 2.3.10 (repetido)
├─ Microsoft.Bcl.AsyncInterfaces 8.0.0
├─ Microsoft.Bcl.HashCode 6.0.0
├─ Microsoft.Extensions.Caching.Memory 8.0.1
│  ├─ Microsoft.Extensions.Caching.Abstractions 8.0.0
│  │  └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
│  ├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
│  ├─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (repetido)
│  ├─ Microsoft.Extensions.Options 8.0.2 (repetido)
│  └─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
├─ Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (repetido)
├─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (repetido)
├─ Microsoft.Extensions.ObjectPool 8.0.11
├─ Microsoft.Extensions.Primitives 8.0.0 (repetido)
├─ Microsoft.IdentityModel.Tokens 8.19.1
│  ├─ Microsoft.IdentityModel.Logging 8.19.1
│  │  └─ Microsoft.IdentityModel.Abstractions 8.19.1
│  ├─ Microsoft.Bcl.Cryptography 10.0.2
│  │  ├─ System.Formats.Asn1 10.0.2 (repetido)
│  │  └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (repetido)
│  ├─ Microsoft.Bcl.TimeProvider 8.0.1
│  │  └─ Microsoft.Bcl.AsyncInterfaces 8.0.0 (repetido)
│  └─ Microsoft.Extensions.Logging.Abstractions 8.0.3 (repetido)
├─ Microsoft.IdentityModel.Tokens.Saml 8.19.1
│  ├─ Microsoft.IdentityModel.Tokens 8.19.1 (repetido)
│  └─ Microsoft.IdentityModel.Xml 8.19.1
│     └─ Microsoft.IdentityModel.Tokens 8.19.1 (repetido)
├─ System.DirectoryServices 8.0.0
├─ System.DirectoryServices.Protocols 8.0.2
├─ System.IO.Pipelines 8.0.0
├─ System.Reflection.DispatchProxy 4.8.2
├─ System.Security.Cryptography.ProtectedData 8.0.0
├─ System.Security.Cryptography.Xml 8.0.5 (repetido)
├─ System.Security.Principal.Windows 5.0.0 (repetido)
├─ System.Threading.Tasks.Extensions 4.6.3
├─ System.Web.Services.Description 8.1.2
├─ Microsoft.AspNetCore.Hosting.Abstractions 2.3.10 (repetido)
├─ Microsoft.AspNetCore.Http.Features 2.3.10 (repetido)
├─ Microsoft.Extensions.Hosting.Abstractions 8.0.1 (repetido)
├─ Microsoft.Extensions.Options 8.0.2 (repetido)
├─ System.Buffers 4.6.1
├─ System.Memory 4.6.3 (repetido)
├─ System.Security.Cryptography.Pkcs 8.0.2 (repetido)
├─ System.Text.Encodings.Web 8.0.0 (repetido)
└─ System.Text.Json 8.0.6
   ├─ System.Text.Encodings.Web 8.0.0 (repetido)
   └─ System.Runtime.CompilerServices.Unsafe 6.1.2 (repetido)
```

## 5. Estado de la remediación

- Descargados 49 `.nupkg` (CoreWCF.Primitives 1.9.2 y cierre transitivo para net6.0) en `dependabot/packages/CoreWCF.Primitives/1.9.2/`.
- Los 49 paquetes pasaron `unzip -t`.
- Verificados `.nuspec` internos: id y versión coinciden con el archivo; todos tienen asset `lib`/`ref` compatible con net6.0.
- Verificado el cierre de dependencias contra los `.nuspec` descargados: 32 dependencias directas y 0 dependencias faltantes o con versión inferior a la exigida.
- Manifiesto generado en `dependabot/manifests/CoreWCF.Primitives.json`.
- Reporte actualizado en `dependabot/reports/CoreWCF.Primitives-1.4.1-a-1.9.2.md`.

## 6. Paquetes descargados y validados

- CoreWCF.Primitives 1.9.2 (`CoreWCF.Primitives.1.9.2.nupkg`, 1266108 bytes, SHA-256 `56f841b89f9154d0339282c75bcc11c819e93e50066239ba4f0f4ef73508bbc7`)
- Microsoft.AspNetCore.Authorization 2.3.10 (`Microsoft.AspNetCore.Authorization.2.3.10.nupkg`, 54489 bytes, SHA-256 `af08a132ba3322607f98c58ea9ff854426dc7661116f7f6d4c2f1ba5a336f257`)
- Microsoft.AspNetCore.Cryptography.Internal 2.3.9 (`Microsoft.AspNetCore.Cryptography.Internal.2.3.9.nupkg`, 50898 bytes, SHA-256 `5f4838efea402d4f6e0ea943ce735ad6e166e69267505a9c7aa411ba2918f9d4`)
- Microsoft.AspNetCore.DataProtection 2.3.10 (`Microsoft.AspNetCore.DataProtection.2.3.10.nupkg`, 111527 bytes, SHA-256 `856b919916e356e239e48cdca84010fe14b6cefdabad5e306e34cfb5fe14ecf6`)
- Microsoft.AspNetCore.DataProtection.Abstractions 2.3.10 (`Microsoft.AspNetCore.DataProtection.Abstractions.2.3.10.nupkg`, 44668 bytes, SHA-256 `1addc95a2a69e947fb0570c10e95c92c39c6fab95d761871dfad7f8f8114ceae`)
- Microsoft.AspNetCore.Hosting.Abstractions 2.3.10 (`Microsoft.AspNetCore.Hosting.Abstractions.2.3.10.nupkg`, 44352 bytes, SHA-256 `631bb31b150742ef6618af55d61dc262ba216d1bec7f3d9bd8189d75d82b9595`)
- Microsoft.AspNetCore.Hosting.Server.Abstractions 2.3.10 (`Microsoft.AspNetCore.Hosting.Server.Abstractions.2.3.10.nupkg`, 39008 bytes, SHA-256 `e648a94a58a67aebc0dd9594413933a7774898df0d2c951e21a5f3af875d2b3c`)
- Microsoft.AspNetCore.Http.Abstractions 2.3.10 (`Microsoft.AspNetCore.Http.Abstractions.2.3.10.nupkg`, 74904 bytes, SHA-256 `4e5810ba0d093d1e6fb05b315346eda5ae126cb48b2ca6764fc8b3c99a6466d3`)
- Microsoft.AspNetCore.Http.Features 2.3.10 (`Microsoft.AspNetCore.Http.Features.2.3.10.nupkg`, 51845 bytes, SHA-256 `5c3fc053fd20fa3ae2383a3039548f286ae3c905753a50eb202980abac4627d8`)
- Microsoft.Bcl.AsyncInterfaces 8.0.0 (`Microsoft.Bcl.AsyncInterfaces.8.0.0.nupkg`, 99740 bytes, SHA-256 `f5a5a68b03092ab2abf68843d4a4aea25dfbcbe8dd0f13c625cb779b6fc1927c`)
- Microsoft.Bcl.Cryptography 10.0.2 (`Microsoft.Bcl.Cryptography.10.0.2.nupkg`, 771019 bytes, SHA-256 `f8e62d716b1dd6a65c11769d61e038b7afa9c800e0d403d00b1a4a52d3f4d363`)
- Microsoft.Bcl.HashCode 6.0.0 (`Microsoft.Bcl.HashCode.6.0.0.nupkg`, 91879 bytes, SHA-256 `f3b9b2bab0bf8cc717d5fdf6d7aee3ec54e36d9e85bd41347acae161319cbd6b`)
- Microsoft.Bcl.TimeProvider 8.0.1 (`Microsoft.Bcl.TimeProvider.8.0.1.nupkg`, 105665 bytes, SHA-256 `4d045a5a3935699bbe8e7feb47ca0ebfc049106df58ba98f91fdc190847b0be7`)
- Microsoft.Extensions.Caching.Abstractions 8.0.0 (`Microsoft.Extensions.Caching.Abstractions.8.0.0.nupkg`, 160393 bytes, SHA-256 `c46a4aaf2c10bd4d569bf5a895823180760415f824346789f8619ce434f7a612`)
- Microsoft.Extensions.Caching.Memory 8.0.1 (`Microsoft.Extensions.Caching.Memory.8.0.1.nupkg`, 197330 bytes, SHA-256 `e50d2fcc7a3766f1ace273c173f5e5045e3003060ef29c6ae8419d6238d7669b`)
- Microsoft.Extensions.Configuration.Abstractions 8.0.0 (`Microsoft.Extensions.Configuration.Abstractions.8.0.0.nupkg`, 149230 bytes, SHA-256 `e1e0690e47fb309a334d99cec10bf071f81129019c3577b42bf905fa1e5197ca`)
- Microsoft.Extensions.DependencyInjection.Abstractions 8.0.2 (`Microsoft.Extensions.DependencyInjection.Abstractions.8.0.2.nupkg`, 278862 bytes, SHA-256 `51f2df1100245f10da54f0bb7e813f277155117777d4fbbab902214e27372606`)
- Microsoft.Extensions.Diagnostics.Abstractions 8.0.1 (`Microsoft.Extensions.Diagnostics.Abstractions.8.0.1.nupkg`, 154367 bytes, SHA-256 `7790d55e103ca89158f586e1663b13aace70e640eec45e6ff860ff59947540bd`)
- Microsoft.Extensions.FileProviders.Abstractions 8.0.0 (`Microsoft.Extensions.FileProviders.Abstractions.8.0.0.nupkg`, 113833 bytes, SHA-256 `b904979ade3b5f61c6a159e26af8cb2026cfb43d9179039840c832de5d31b8c5`)
- Microsoft.Extensions.Hosting.Abstractions 8.0.1 (`Microsoft.Extensions.Hosting.Abstractions.8.0.1.nupkg`, 232336 bytes, SHA-256 `fdb2152fdbaf050855fca4268c0d598d1ef8b0c7da02505bd79b155ec1831150`)
- Microsoft.Extensions.Logging.Abstractions 8.0.3 (`Microsoft.Extensions.Logging.Abstractions.8.0.3.nupkg`, 802188 bytes, SHA-256 `e4c498d5a13051b4577a148f1d8c3470167215c507e2392069b75dc61322bb74`)
- Microsoft.Extensions.ObjectPool 8.0.11 (`Microsoft.Extensions.ObjectPool.8.0.11.nupkg`, 92137 bytes, SHA-256 `c6eb58cd403cea13a0d0d7cb72cfcd3f294abcd70da21b9c6352e94849246a9b`)
- Microsoft.Extensions.Options 8.0.2 (`Microsoft.Extensions.Options.8.0.2.nupkg`, 494417 bytes, SHA-256 `02372575d75d76d37ff5a1fda60ec2944672716b451cb8bd20f7b518684d432b`)
- Microsoft.Extensions.Primitives 8.0.0 (`Microsoft.Extensions.Primitives.8.0.0.nupkg`, 209772 bytes, SHA-256 `154f2a8f70d1f1b0dd73573e59e199c7f3c265eaaa9ddc1e64cf5ea5ca578d2a`)
- Microsoft.IdentityModel.Abstractions 8.19.1 (`Microsoft.IdentityModel.Abstractions.8.19.1.nupkg`, 128908 bytes, SHA-256 `ed8e23dd64c8e5f2179ede61ed6372826f230961d32b825b444ba609cdd27e73`)
- Microsoft.IdentityModel.Logging 8.19.1 (`Microsoft.IdentityModel.Logging.8.19.1.nupkg`, 197642 bytes, SHA-256 `ce9f89c454b87dea92ba6f77bc3b9c931ff63fc661c568ed4abc93196b9d45cf`)
- Microsoft.IdentityModel.Tokens 8.19.1 (`Microsoft.IdentityModel.Tokens.8.19.1.nupkg`, 1380156 bytes, SHA-256 `93364f2745ef1c29cabf1831aa1cb93b888977649b64f4d7740d5ccd8fcb3417`)
- Microsoft.IdentityModel.Tokens.Saml 8.19.1 (`Microsoft.IdentityModel.Tokens.Saml.8.19.1.nupkg`, 728885 bytes, SHA-256 `f783d8c054b45a686ed23470951d7618f5b3574652cad771b1f051c37512d8a8`)
- Microsoft.IdentityModel.Xml 8.19.1 (`Microsoft.IdentityModel.Xml.8.19.1.nupkg`, 350218 bytes, SHA-256 `5c24af8a752671bc4e3283057d7f3183e1d1ba2fa71cfa785b6213d0090bf46f`)
- Microsoft.NETCore.Platforms 2.0.0 (`Microsoft.NETCore.Platforms.2.0.0.nupkg`, 19181 bytes, SHA-256 `204bc193ac145d27720a7923ead1da84e26fdbdd2d5554fcb727a661c47462ba`)
- Microsoft.Win32.Registry 4.5.0 (`Microsoft.Win32.Registry.4.5.0.nupkg`, 350921 bytes, SHA-256 `58c057b086f40e03c53da164355c58f5bf6f70cc4faad8058228ca60c25f57fd`)
- System.Buffers 4.6.1 (`System.Buffers.4.6.1.nupkg`, 67724 bytes, SHA-256 `b00451e91d016fbec091ad1e361f3a7015e1d91d4047f7e48a74455b2a673d79`)
- System.Diagnostics.DiagnosticSource 8.0.1 (`System.Diagnostics.DiagnosticSource.8.0.1.nupkg`, 517990 bytes, SHA-256 `ce6c078dc26029c6e49307a91f4dfc421727b16309707cacf8f11b1460b4260a`)
- System.DirectoryServices 8.0.0 (`System.DirectoryServices.8.0.0.nupkg`, 1006445 bytes, SHA-256 `6ba1021afb03a873d9b9a1bddb4ccc8dc08e043d8abe0f235a949a7202f86bb0`)
- System.DirectoryServices.Protocols 8.0.2 (`System.DirectoryServices.Protocols.8.0.2.nupkg`, 962665 bytes, SHA-256 `91fab156d22a17c6f615c122f6f09628a13240d6a083b559aafae9f729405b19`)
- System.Formats.Asn1 10.0.2 (`System.Formats.Asn1.10.0.2.nupkg`, 366589 bytes, SHA-256 `3d8f3be4fa3dbd66864cd6f265ac68f406ca15cf2983578a7fd6a41909c9e5c7`)
- System.IO.Pipelines 8.0.0 (`System.IO.Pipelines.8.0.0.nupkg`, 267394 bytes, SHA-256 `2dda41d6ce2f433b0e3836b188ab2d2e4b39ed7f434c3e43e9c3f1f03135c301`)
- System.Memory 4.6.3 (`System.Memory.4.6.3.nupkg`, 192935 bytes, SHA-256 `26078aeb758c9ae985e8bf851f973026061da6a5eb4837204d0c2d2204c72955`)
- System.Reflection.DispatchProxy 4.8.2 (`System.Reflection.DispatchProxy.4.8.2.nupkg`, 70349 bytes, SHA-256 `2164d21cb4406b63c2cd4d36f908e592a104d433ff77cccc599cfb083232136e`)
- System.Runtime.CompilerServices.Unsafe 6.1.2 (`System.Runtime.CompilerServices.Unsafe.6.1.2.nupkg`, 75106 bytes, SHA-256 `5f6a7f53af3465f92beb6da873ebe0e496206c313313b98badee4355a6b25937`)
- System.Security.AccessControl 4.5.0 (`System.Security.AccessControl.4.5.0.nupkg`, 551848 bytes, SHA-256 `005b0a3dbfe74e4dbf9aa1ff3d8a5aa08f0f2ec88a2a299a5dffbb31be557cf3`)
- System.Security.Cryptography.Pkcs 8.0.2 (`System.Security.Cryptography.Pkcs.8.0.2.nupkg`, 1081001 bytes, SHA-256 `372b652ceb0c34a77eff65381ef2435b9bc93e8261216cf5de711fc7d9ea7200`)
- System.Security.Cryptography.ProtectedData 8.0.0 (`System.Security.Cryptography.ProtectedData.8.0.0.nupkg`, 148572 bytes, SHA-256 `7dbd296bdb10c4dfa6af4be75e0d4881bc78f4268ea92f860e44df58d6e852fb`)
- System.Security.Cryptography.Xml 8.0.5 (`System.Security.Cryptography.Xml.8.0.5.nupkg`, 482518 bytes, SHA-256 `5e9cb9884ed268a1e36abecc886bf567825bca18e91e8b78f5d02669039dc633`)
- System.Security.Principal.Windows 5.0.0 (`System.Security.Principal.Windows.5.0.0.nupkg`, 535022 bytes, SHA-256 `081390c25f6f78592b28ada853c24514488a221fe9f9a24efaaf5373643ff3d6`)
- System.Text.Encodings.Web 8.0.0 (`System.Text.Encodings.Web.8.0.0.nupkg`, 374440 bytes, SHA-256 `21442442457da68d4b0b442caab8a5ab03733ef9dcfb8795beafa10afabc7ef1`)
- System.Text.Json 8.0.6 (`System.Text.Json.8.0.6.nupkg`, 1989416 bytes, SHA-256 `a83dd61778d03bdf932ee056c09873de228302b26a7118b2ec476b09086bb5eb`)
- System.Threading.Tasks.Extensions 4.6.3 (`System.Threading.Tasks.Extensions.4.6.3.nupkg`, 74604 bytes, SHA-256 `1abc92c7517a021ead7e79d0b7f3c70be75bce0fac7cfe3b38e157d32245ff1a`)
- System.Web.Services.Description 8.1.2 (`System.Web.Services.Description.8.1.2.nupkg`, 306215 bytes, SHA-256 `922df98f3bf7575723020299557fafc73d2a3e7a6818d99e7fcc105cab37b548`)

## 7. Fuentes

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
