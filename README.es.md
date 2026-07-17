# API de anota

**[Read me in English](README.md)** · [Referencia interactiva de la API](https://anota.cloud/developers) · [github.com/anotacloud](https://github.com/anotacloud)

El centro para desarrolladores de [anota](https://anota.cloud) — una plataforma de
formularios para crear, publicar y recibir respuestas de formularios en línea. Este
repositorio contiene el contrato legible por máquina [`openapi.json`](openapi.json), las
guías para desarrolladores y el índice de las bibliotecas cliente (SDK) oficiales.

Todo lo que el producto anota puede hacer con formularios, campos, lógica condicional,
respuestas y webhooks está disponible mediante una API REST y — con la misma clave — a
través de un [conector Model Context Protocol](docs/mcp.md) que le permite a un agente de
IA como Claude manejar tu cuenta en lenguaje natural.

## Qué es la API

Una API REST de JSON sobre HTTPS, con **25 operaciones**, que cubre el ciclo completo:

- **Formularios** — listar, crear, leer, renombrar, clonar, eliminar, publicar y definir la plantilla PDF.
- **Campos** — agregar, editar y eliminar campos en un formulario en Borrador.
- **Lógica condicional** — agregar, editar y eliminar reglas de lógica.
- **Respuestas** — listar (paginadas, filtrables por estado), leer, crear, cambiar estado, eliminar y consultar estadísticas.
- **Plantillas** — listar la galería de plantillas y crear un formulario a partir de una plantilla.
- **Webhooks** — listar, agregar y eliminar webhooks que envían cada respuesta nueva a tu propia URL. Ver [docs/webhooks.md](docs/webhooks.md).

La referencia completa y siempre actualizada — cada parámetro, cuerpo de solicitud y
respuesta, con un panel "Test Request" en vivo — está en **<https://anota.cloud/developers>**,
generada a partir del mismo documento OpenAPI que encontrarás en este repositorio.

## URL base y autenticación

```
https://anota.cloud/api/v1
```

Cada solicitud lleva tu clave de API como token bearer:

```
Authorization: Bearer anota_sk_...
```

Crea y administra tus claves en tu workspace en **<https://anota.cloud/api-keys>**. Las
claves tienen el formato `anota_sk_…`, se muestran completas una sola vez al crearlas, y
otorgan el conjunto completo de operaciones sobre los formularios, respuestas y plantillas
de ese workspace. La misma clave sirve tanto para la API REST como para el
[conector MCP de Claude](docs/mcp.md).

## Inicio rápido (curl)

**1. Crear un formulario con un solo campo de texto.** La API asigna un id a cada campo y
devuelve el formulario creado (incluidos los ids de los nuevos campos):

```bash
curl -X POST https://anota.cloud/api/v1/forms \
  -H "Authorization: Bearer $ANOTA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Contáctanos",
    "fields": [
      { "type": "fullName", "label": "Tu nombre", "required": true }
    ]
  }'
```

**2. Listar las respuestas de ese formulario.** Usa el `id` devuelto arriba:

```bash
curl https://anota.cloud/api/v1/forms/{formId}/submissions?page=1&pageSize=25 \
  -H "Authorization: Bearer $ANOTA_API_KEY"
```

Un campo es un objeto simple: `{ type, label, required?, options?, rows?, columns? }`.
`options` aplica a los campos de selección (`dropdown`, `radio`, `checkboxes`); `rows`/`columns`
aplican a los campos de tipo cuadrícula. Para recibir respuestas, primero **publica** el
formulario (`POST /forms/{formId}/publish`) — consulta la referencia para ver la lista
completa de tipos de campo.

## Regla importante: los campos se bloquean al publicar

Un formulario nace como **Borrador**, sin restricciones. La primera vez que lo **publicas**,
sus campos existentes quedan bloqueados para proteger la integridad de las respuestas ya
recibidas: a partir de ese momento solo puedes **agregar** campos nuevos
(`POST /forms/{formId}/fields`). Editar (`PATCH …/fields/{fieldId}`) o eliminar
(`DELETE …/fields/{fieldId}`) un campo que existía al momento de publicar devuelve **400**.
Esta regla es idéntica trabajes desde el editor visual, desde la API REST o desde
Claude/MCP — no hay forma de saltarla.

Si necesitas cambiar o quitar un campo existente después de publicar, hazlo antes de la
primera publicación, o **clona** el formulario: el clon es un Borrador nuevo con todos los
campos editables. Las reglas de lógica condicional, en cambio, **no** se bloquean — puedes
agregarlas, editarlas y eliminarlas en el borrador de un formulario publicado en cualquier
momento (vuelve a publicar para que el cambio se refleje en la página pública).

## Errores

Toda respuesta que no sea 2xx es un objeto JSON de
[detalles de problema RFC 7807](https://datatracker.ietf.org/doc/html/rfc7807). El mensaje
legible está en la propiedad `detail` (con `title` como alternativa). Los SDK oficiales lo
exponen como un `AnotaApiError` que lleva el código de estado HTTP y ese mensaje.

## SDK oficiales

Diez bibliotecas cliente escritas a mano, sin dependencias. Cada una envuelve las mismas 25
operaciones, incluye READMEs en inglés y español y un ejemplo completo ejecutable, y tiene
una versión `v1.0.0` etiquetada. Instálalas desde la URL de git / gestor de paquetes que se
indica en cada repositorio, o descarga una instantánea:

| Lenguaje | Repositorio | ZIP | Tarball |
|---|---|---|---|
| Node.js / TypeScript | [anota-api-nodejs](https://github.com/anotacloud/anota-api-nodejs) | [ZIP](https://github.com/anotacloud/anota-api-nodejs/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-nodejs/archive/refs/heads/main.tar.gz) |
| Python | [anota-api-python](https://github.com/anotacloud/anota-api-python) | [ZIP](https://github.com/anotacloud/anota-api-python/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-python/archive/refs/heads/main.tar.gz) |
| C# / .NET | [anota-api-csharp](https://github.com/anotacloud/anota-api-csharp) | [ZIP](https://github.com/anotacloud/anota-api-csharp/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-csharp/archive/refs/heads/main.tar.gz) |
| Go | [anota-api-go](https://github.com/anotacloud/anota-api-go) | [ZIP](https://github.com/anotacloud/anota-api-go/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-go/archive/refs/heads/main.tar.gz) |
| PHP | [anota-api-php](https://github.com/anotacloud/anota-api-php) | [ZIP](https://github.com/anotacloud/anota-api-php/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-php/archive/refs/heads/main.tar.gz) |
| Ruby | [anota-api-ruby](https://github.com/anotacloud/anota-api-ruby) | [ZIP](https://github.com/anotacloud/anota-api-ruby/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-ruby/archive/refs/heads/main.tar.gz) |
| Java | [anota-api-java](https://github.com/anotacloud/anota-api-java) | [ZIP](https://github.com/anotacloud/anota-api-java/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-java/archive/refs/heads/main.tar.gz) |
| Scala | [anota-api-scala](https://github.com/anotacloud/anota-api-scala) | [ZIP](https://github.com/anotacloud/anota-api-scala/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-scala/archive/refs/heads/main.tar.gz) |
| Swift (iOS / macOS) | [anota-api-ios](https://github.com/anotacloud/anota-api-ios) | [ZIP](https://github.com/anotacloud/anota-api-ios/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-ios/archive/refs/heads/main.tar.gz) |
| Kotlin (Android / JVM) | [anota-api-android](https://github.com/anotacloud/anota-api-android) | [ZIP](https://github.com/anotacloud/anota-api-android/archive/refs/heads/main.zip) | [Tarball](https://github.com/anotacloud/anota-api-android/archive/refs/heads/main.tar.gz) |

## En este repositorio

- [`openapi.json`](openapi.json) — el contrato OpenAPI 3.1 de las 25 operaciones.
  Impórtalo en Postman, Insomnia o tu propio generador de código.
- [`docs/webhooks.md`](docs/webhooks.md) — la estructura del payload de webhook, la
  verificación de firma y la semántica de entrega.
- [`docs/mcp.md`](docs/mcp.md) — cómo conectar Claude (o cualquier cliente MCP) a tu workspace.

## Licencia

MIT — ver [LICENSE](LICENSE). Copyright © 2026 anota (anota.cloud).
