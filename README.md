# anota API

**[Léeme en español](README.es.md)** · [Interactive API reference](https://anota.cloud/developers) · [github.com/anotacloud](https://github.com/anotacloud)

The developer hub for [anota](https://anota.cloud) — a forms platform for building,
publishing, and collecting responses to online forms. This repository holds the
machine-readable [`openapi.json`](openapi.json) contract, developer guides, and the
index of official SDK client libraries.

Everything the anota product can do with forms, fields, conditional logic, submissions,
and webhooks is available over one REST API and — with the same key — over a
[Model Context Protocol connector](docs/mcp.md) that lets an AI agent like Claude drive
your account in natural language.

## What the API is

A JSON-over-HTTPS REST API of **25 operations** covering the full lifecycle:

- **Forms** — list, create, read, rename, clone, delete, publish, set the PDF template.
- **Fields** — add, edit, and delete fields on a draft form.
- **Conditional logic** — add, edit, and delete logic rules.
- **Submissions** — list (paged, filterable by status), read, create, set status, delete, and read stats.
- **Templates** — list the template gallery and create a form from a template.
- **Webhooks** — list, add, and delete webhooks that POST every new submission to your own URL. See [docs/webhooks.md](docs/webhooks.md).

The complete, always-current reference — every parameter, request body, and response,
with a live "Test Request" panel — is at **<https://anota.cloud/developers>**, generated
from the same OpenAPI document you'll find in this repo.

## Base URL and authentication

```
https://anota.cloud/api/v1
```

Every request carries your API key as a bearer token:

```
Authorization: Bearer anota_sk_...
```

Create and manage keys in your workspace at **<https://anota.cloud/api-keys>**. Keys look
like `anota_sk_…`, are shown in full only once at creation, and grant the full set of
operations over that workspace's forms, submissions, and templates. The same key powers
both the REST API and the [Claude MCP connector](docs/mcp.md).

## Quickstart (curl)

**1. Create a form with a single text field.** The API assigns each field an id and
returns the created form (including the new field ids):

```bash
curl -X POST https://anota.cloud/api/v1/forms \
  -H "Authorization: Bearer $ANOTA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Contact us",
    "fields": [
      { "type": "fullName", "label": "Your name", "required": true }
    ]
  }'
```

**2. List that form's submissions.** Use the `id` returned above:

```bash
curl https://anota.cloud/api/v1/forms/{formId}/submissions?page=1&pageSize=25 \
  -H "Authorization: Bearer $ANOTA_API_KEY"
```

A field is a plain object: `{ type, label, required?, options?, rows?, columns? }`.
`options` applies to choice fields (`dropdown`, `radio`, `checkboxes`); `rows`/`columns`
apply to grid fields. To collect responses, `publish` the form first
(`POST /forms/{formId}/publish`) — see the reference for the full field-type list.

## Important rule: fields lock after publishing

A form starts as a **Draft** with no restrictions. The first time you **publish** it, its
existing fields are locked to protect the integrity of responses already received: from
that point you can only **add** new fields (`POST /forms/{formId}/fields`). Editing
(`PATCH …/fields/{fieldId}`) or deleting (`DELETE …/fields/{fieldId}`) a field that
existed at publish time returns **400**. This rule is identical whether you work from the
visual editor, the REST API, or Claude/MCP — there is no way around it.

If you need to change or remove an existing field after publishing, do it before the first
publish, or `clone` the form: the clone is a fresh Draft with every field editable.
Conditional-logic rules, by contrast, are **not** locked — you can add, edit, and delete
them on the draft of a published form at any time (publish again to push the change live).

## Errors

Every non-2xx response is an [RFC 7807 problem-details](https://datatracker.ietf.org/doc/html/rfc7807)
JSON object. The human-readable message is in the `detail` property (falling back to
`title`). The official SDKs surface this as an `AnotaApiError` carrying the HTTP status
code and that message.

## Official SDKs

Ten hand-written, dependency-free client libraries. Each wraps the same 25 operations,
ships EN + ES READMEs and a runnable end-to-end example, and has a tagged `v1.0.0`
release. Install from the git URL / package manager shown in each repo, or grab a snapshot:

| Language | Repo | ZIP | Tarball |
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

## In this repo

- [`openapi.json`](openapi.json) — the OpenAPI 3.1 contract for all 25 operations. Import
  it into Postman, Insomnia, or your own code generator.
- [`docs/webhooks.md`](docs/webhooks.md) — the webhook payload shape, signature
  verification, and delivery semantics.
- [`docs/mcp.md`](docs/mcp.md) — connecting Claude (or any MCP client) to your workspace.

## License

MIT — see [LICENSE](LICENSE). Copyright © 2026 anota (anota.cloud).
