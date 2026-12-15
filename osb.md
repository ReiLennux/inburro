# Extensiones de archivos en Oracle Service Bus (OSB)

Los nombres se muestran como **en el proyecto / en el jar exportado** y pueden variar seg煤n la versi贸n.

## Servicios y l贸gica

| Archivo | Qu茅 es | Qu茅 hay dentro |
|---|---|---|
| `.proxy` / `.ProxyService` | Entrada | URL, protocolo, seguridad, pipeline asociado |
| `.pipeline` / `.Pipeline` | Orquestador | Stages, condiciones, llamadas, logs, errores |
| `.bix`, `.biz` / `.BusinessService` | Salida al backend | URLs, timeouts, reintentos, balanceo |
| `.flow` / `.Flow` | Split-Join | Llamadas en paralelo y uni贸n de respuestas |

## Datos y transformaci贸n

| Archivo | Qu茅 es | Qu茅 hay dentro |
|---|---|---|
| `.wsdl` / `.WSDL` | Contrato SOAP | Operaciones, mensajes, bindings |
| `.wadl` / `.WADL` | Contrato REST | Recursos, m茅todos, par谩metros |
| `.xsd` / `.XMLSchema` | Estructura XML | Elementos, tipos, restricciones |
| `.dtd` / `.DTD` | Estructura antigua | Etiquetas permitidas |
| `.nxsd`, `.mfl` / `.MFL` | Formatos no XML | Posiciones, separadores, campos |
| `.xqy`, `.xq` / `.Xquery` | Transformaci贸n | Funciones y mapeo de campos |
| `.xsl`, `.xslt` / `.XSLT` | Transformaci贸n | Plantillas de conversi贸n |
| `.dvm` / `.DVM` | Equivalencias | Columnas y filas de valores |
| `.xref` / `.XRef` | Cruce de IDs | Columnas por sistema |
| `.xml` / `.XML` | Datos auxiliares | Configuraci贸n o ejemplos |

## Seguridad y conexiones

| Archivo | Qu茅 es | Qu茅 hay dentro |
|---|---|---|
| `.sa` / `.ServiceAccount` | Cuenta de acceso | Tipo, usuario, mapeos |
| `.skp` / `.ServiceKeyProvider` | Llaves | Referencias a certificados |
| `.wspolicy` / `.WSPolicy` | Pol铆tica | Firma, cifrado, autenticaci贸n |
| `.jca` / `.JCA` | Adaptador | Base de datos, archivo, cola, operaci贸n |
| `.jndi` / `.JNDIProvider` | Conexi贸n JNDI | Servidor y usuario |
| `.smtp` / `.SMTPServer` | Correo saliente | Host, puerto, usuario |
| `.proxyserver` / `.ProxyServer` | Proxy de red | Host, puerto, credenciales |
| `.alert` / `.AlertDestination` | Alertas | Correos, colas, SNMP |

## C贸digo, proyecto y empaquetado

| Archivo | Qu茅 es | Qu茅 hay dentro |
|---|---|---|
| `.jar` | Java o paquete exportado | Clases o recursos OSB |
| `.sbar` | Paquete exportado (12c) | Recursos OSB |
| `.LocationData` | Metadatos | Datos de carpeta o proyecto |
| `ExportInfo` | 脥ndice del export | Recursos y dependencias |
| `servicebus.sboverview` | Vista general del proyecto | Servicios y sus conexiones |
| `pom.xml` | Maven | Construcci贸n y despliegue |
| `.jpr`, `.jws` | JDeveloper | Proyecto y aplicaci贸n |

## Fuentes oficiales (Oracle)

1. [Developing Service Bus Applications in JDeveloper (12.2.1.3)](https://docs.oracle.com/en/middleware/soa-suite/service-bus/12.2.1.3/develop/developing-oracle-service-bus-applications-jdeveloper.html): archivos `.proxy`, `.pipeline`, `.bix` y `.flow`.
2. [脥ndice de Developing Services with Oracle Service Bus (12.1.3)](https://docs.oracle.com/middleware/1213/osb/develop/toc.htm): tipos de recursos (esquemas, WSDL, WADL, MFL, DVM, cuentas, llaves, alertas, JAR).
3. [Understanding Oracle Service Bus Security](https://docs.oracle.com/middleware/1213/osb/develop/GUID-138325F7-3B39-4738-B0FE-A0F9F5A5352D.htm): seguridad de entrada y salida, 煤til para la auditor铆a.
4. [Securing Business and Proxy Services (14.1.2)](https://docs.oracle.com/en/middleware/soa-suite/service-bus/14.1.2/develop/securing-business-and-proxy-services.html): pol铆ticas OWSM.

**Alcance de las fuentes:** no comprob茅 cada extensi贸n ni cada descripci贸n de estas tablas contra la documentaci贸n. Las fuentes respaldan los archivos principales y los tipos de recursos. Las extensiones del jar exportado y algunas menos comunes vienen de conocimiento general, as铆 que conf铆rmalas abriendo tu propio jar.
