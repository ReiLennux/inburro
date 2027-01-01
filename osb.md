# Guía de archivos de Oracle Service Bus (OSB)

Nombres: **proyecto / jar exportado**. Los prefijos (`con:`, `con1:`, `ser:`...) son apodos que se generan solos: lee solo lo que va después de los dos puntos.

Marcas: (verificado) = etiqueta vista en pipelines reales de revisiones pasadas · (por confirmar) = de conocimiento general, confírmala abriendo un archivo de tu jar.

---

## 1. El viaje de una petición

```
Cliente
  │  (1) llega por HTTP/SOAP/REST
  ▼
PROXY SERVICE (.proxy)            ← puerta de entrada: protocolo, seguridad, a qué pipeline va
  │
  ▼
PIPELINE (.pipeline)              ← la lógica. Dentro se ejecutan los stages en orden:
  │   request:  stage 1 → stage 2 → stage 3 ...
  │     · valida contra XSD / usa tipos del WSDL
  │     · transforma con XQuery (.xqy) o XSLT (.xsl)
  │     · consulta equivalencias en DVM (.dvm)
  │     · asigna variables, decide con ifThenElse
  │     · llama a servicios extra (wsCallout)
  │   route / wsCallout
  ▼
BUSINESS SERVICE (.bix)           ← cómo llegar al backend: URL, timeout, reintentos
  │     · credenciales: Service Account (.sa)
  │     · certificados: Service Key Provider (.skp)
  │     · BD, archivos, colas: adaptador (.jca)
  ▼
Backend (servicio real)
  │
  ▼  la respuesta regresa por el mismo camino
PIPELINE (response) → PROXY → Cliente

Si algo falla en cualquier punto: PIPELINE de tipo "error" (errorHandler)
```

**Quién usa a quién**

| Archivo | Lo usa... | Cómo se referencia |
|---|---|---|
| `.pipeline` | el `.proxy` | por ruta `ref="Proyecto/.../Pipeline"` (por confirmar) |
| stage | nadie: vive dentro de su pipeline | se ejecuta en orden |
| pipeline de error | un `router` o `stage` | `errorHandler="error-N..."` (verificado) |
| `.bix` | el pipeline | `service ref=` en `wsCallout` o `route` (verificado) |
| `.xqy` / `.xsl` | el pipeline | `resource ref=` (verificado) |
| `.dvm` | un XQuery | `dvm:lookup('ruta.dvm', ...)` (verificado) |
| `.wsdl` | proxy, pipeline y bix | `wsdl ref=` (verificado) |
| `.xsd` | el WSDL u otro XSD | `import` / `include` (por confirmar) |
| `.sa` | el `.bix` | cuenta configurada en el servicio (por confirmar) |
| `.skp` | `.proxy` o `.bix` | para HTTPS o firma (por confirmar) |
| `.wspolicy` | `.proxy` o `.bix` | política adjunta (por confirmar) |

---

## 2. Servicios y lógica

### `.proxy` / `.ProxyService`: la puerta de entrada
Recibe lo que manda el cliente. Define por dónde entra y quién puede pasar. (por confirmar)

| Etiqueta | Qué significa |
|---|---|
| `proxyServiceEntry` / `coreEntry` | Raíz del servicio |
| `endpointConfig` | Configuración de transporte (HTTP/HTTPS, JMS...) |
| `URI` / `inbound-properties` | Ruta pública y propiedades de entrada |
| referencia al pipeline | Qué pipeline atiende esta entrada |
| política o seguridad | Autenticación y autorización |

**Seguridad:** exige autenticación, usa HTTPS, qué políticas tiene.

### `.pipeline` / `.Pipeline`: la lógica paso a paso
Es una receta: una lista de stages que se ejecutan en orden. (verificado)

**Estructura**

| Etiqueta | Qué significa |
|---|---|
| `pipelineEntry` | Raíz del archivo |
| `coreEntry` | Contrato del servicio |
| `binding` + `wsdl ref=` | Qué WSDL implementa |
| `operations` | `tracingEnabled`, `monitoring` |
| `router errorHandler=` | Qué pipeline atrapa errores generales |
| `pipeline type="request|response|error"` | Un bloque: ida, vuelta o error |
| `stage name= id= errorHandler=` | Un paso con nombre |
| `context` | Declaración de prefijos (`userNsDecl`, `varNsDecl`) |
| `actions` | Las acciones del stage |

**Acciones (lo que hace cada stage)**

| Etiqueta | Qué hace |
|---|---|
| `assign varName=` | Guarda un valor en una variable |
| `replace varName=` | Reemplaza parte de una variable (ej. el body) |
| `insert` / `delete` | Agrega o quita nodos |
| `ifThenElse` → `case` → `condition`, `default` | Decide entre caminos |
| `xqueryText` | Expresión XQuery (asignación, condición...) |
| `xsltTransform` → `resource ref=`, `input`, `param` | Transforma con un XSLT |
| `wsCallout` → `service ref=`, `operation`, `request`, `response`, `requestTransform`, `responseTransform` | Llama a otro servicio y guarda la respuesta |
| `transport-headers` → `header-set`, `header` | Agrega encabezados (ej. `authorization`) |
| `Error` → `errCode`, `message` | Lanza un error |
| `reply isError=` | Responde al cliente (con éxito o error) |
| `report` → `labels` | Registro interno (se ignora en esta revisión) |
| `validate` (por confirmar) | Valida contra un esquema |
| `javaCallout` (por confirmar) | Ejecuta Java |
| `route` (por confirmar) | Llamada principal al backend |

**Seguridad:** credenciales armadas en `xqueryText` o `dvm:lookup`, `tracingEnabled=true`, `ifThenElse` sin `default`, `$fault` o `$body` devueltos al cliente, `http://` en destinos, falta de `validate`.

### `.bix`, `.biz` / `.BusinessService`: la salida al backend
Define *cómo* llamar a un backend, como un cliente HTTP ya configurado. (por confirmar)

| Etiqueta | Qué significa |
|---|---|
| `businessServiceEntry` | Raíz |
| `endpointConfig` | Tipo de transporte |
| `URI` / `value` | Dirección del backend |
| `retry-count`, timeouts | Reintentos y tiempos de espera |
| cuenta o llavero | Credenciales y certificados |

**Seguridad:** `http://`, sin timeouts, reintentos altos, usuario o contraseña escritos.

### `.flow` / `.Flow`: Split-Join
Llamadas en paralelo y unión de respuestas. (por confirmar)

---

## 3. Datos y transformación

### `.wsdl`: el contrato SOAP (por confirmar)
| Etiqueta | Qué significa |
|---|---|
| `definitions` | Raíz |
| `types` | Esquemas usados (o `import` a `.xsd`) |
| `message` / `part` | Datos de entrada y salida |
| `portType` / `operation` | Operaciones disponibles |
| `binding` | Cómo viajan (SOAP) |
| `service` / `port` | Dónde está |

**Seguridad:** operaciones que no deberían exponerse.

### `.wadl`: el contrato REST (por confirmar)
`resource`, `method`, `param`, `request`, `response`.

### `.xsd` / `.XMLSchema`: la forma de los datos (por confirmar)
| Etiqueta | Qué significa |
|---|---|
| `schema` | Raíz y `targetNamespace` |
| `element name= type=` | Un campo o etiqueta XML |
| `complexType` | Estructura con hijos |
| `simpleType` + `restriction` | Tipo con reglas |
| `pattern`, `maxLength`, `minLength` | Validaciones de formato y tamaño |
| `minOccurs`, `maxOccurs` | Opcional (`0`) o lista (`unbounded`) |
| `import` / `include` | Usa otro esquema |

**Seguridad:** campos de texto sin `pattern` ni `maxLength`; `maxOccurs="unbounded"` sin límite.

### `.dvm` / `.DVM`: tabla de equivalencias (por confirmar)
`dvm` → `columns` → `column`; `rows` → `row` → `cell`. Se consulta con `dvm:lookup(ruta, columna_origen, valor, columna_destino, defecto)`.
**Seguridad:** usuarios, contraseñas, tokens o llaves dentro de las celdas.

### `.xqy`, `.xq` / `.Xquery` (por confirmar)
`declare namespace`, `declare variable`, `declare function`, `for / let / where / return`, `if / then / else`. En un pipeline también puede venir dentro de `xqueryText`, a veces en `CDATA`.
**Seguridad:** secretos escritos, datos del usuario concatenados en una consulta.

### `.xsl`, `.xslt` / `.XSLT` (por confirmar)
`stylesheet`, `template`, `param`, `value-of`, `apply-templates`.

### `.nxsd`, `.mfl` / `.MFL`, `.xref`, `.dtd`, `.xml` (por confirmar)
Formatos no XML (posiciones y separadores), cruce de IDs entre sistemas, estructura antigua y datos auxiliares.

---

## 4. Seguridad y conexiones

| Archivo | Para qué sirve | Qué buscar adentro |
|---|---|---|
| `.sa` / `.ServiceAccount` (por confirmar) | Cuenta con la que OSB se autentica | Tipo (estática o por usuario), usuario, privilegios |
| `.skp` / `.ServiceKeyProvider` (por confirmar) | Llaves y certificados | Alias, referencias a certificados |
| `.wspolicy` / `.WSPolicy` (por confirmar) | Reglas de firma, cifrado, autenticación | Qué cubre y a qué servicio se adjunta |
| `.jca` / `.JCA` (por confirmar) | Adaptador a BD, archivos, FTP o colas | Conexión, operación, SQL |
| `.jndi`, `.smtp`, `.proxyserver`, `.alert` (por confirmar) | JNDI, correo, proxy de red, alertas | Host, puerto, usuario |

---

## 5. Empaquetado

| Archivo | Qué es |
|---|---|
| `.jar` | Java o paquete exportado |
| `.sbar` | Paquete exportado en 12c |
| `ExportInfo`, `.LocationData` | Índice y metadatos del export |
| `servicebus.sboverview` | Vista general del proyecto |
| `pom.xml`, `.jpr`, `.jws` | Maven y JDeveloper |
| archivo de personalización (`.xml`) | Cambia URLs y valores por ambiente |

---

## Fuentes oficiales (Oracle)

1. [Developing Service Bus Applications in JDeveloper (12.2.1.3)](https://docs.oracle.com/en/middleware/soa-suite/service-bus/12.2.1.3/develop/developing-oracle-service-bus-applications-jdeveloper.html): archivos `.proxy`, `.pipeline`, `.bix` y `.flow`.
2. [Índice de Developing Services with Oracle Service Bus (12.1.3)](https://docs.oracle.com/middleware/1213/osb/develop/toc.htm): tipos de recursos (acciones, esquemas, WSDL, DVM, cuentas, llaves, alertas).
3. [Understanding Oracle Service Bus Security](https://docs.oracle.com/middleware/1213/osb/develop/GUID-138325F7-3B39-4738-B0FE-A0F9F5A5352D.htm): seguridad de entrada y salida.
4. [Securing Business and Proxy Services (14.1.2)](https://docs.oracle.com/en/middleware/soa-suite/service-bus/14.1.2/develop/securing-business-and-proxy-services.html): políticas OWSM.

**Alcance:** las etiquetas marcadas como (verificado) salen de pipelines reales. Las marcadas como (por confirmar) y los enlaces no los he comprobado uno por uno contra cada versión; confírmalas abriendo tu propio jar.
