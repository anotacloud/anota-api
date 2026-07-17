# Connecting Claude (MCP)

anota exposes the same 25 operations as the REST API over a **Model Context Protocol
(MCP)** connector. Point an AI agent like Claude at it and you can create, edit, and manage
forms and submissions in natural language — the agent invokes the matching tool for each
request. It uses the **same API keys** as the REST API; there is no separate MCP credential.

## Connect

1. Create an API key in your workspace at **<https://anota.cloud/api-keys>** (see the
   [hub README](../README.md#base-url-and-authentication)). Copy it when it's shown — the
   full value appears only once.
2. In Claude, go to **Settings → Connectors** and add a custom connector.
3. Use **`https://anota.cloud/mcp`** as the connector URL.
4. Use your API key (`anota_sk_…`) as the **Bearer token**.

From then on you can ask Claude in plain language to list, create, or edit your forms and
Claude calls the corresponding MCP tools.

**Example.** You tell Claude: *"Create an event registration form with name, email, and a
dropdown for ticket type (General or VIP)."* Claude calls `create_form` to make the Draft
form, then `add_fields` to add the three fields. The form is ready to review in the editor
and publish when you're happy with it.

## Authentication

Every MCP request carries the key exactly as the REST API does:

```
Authorization: Bearer anota_sk_...
```

All keys in a workspace have the same access: any tool, over any form, submission, or
template in that workspace. There are no scoped keys today. The key is shown in full only
once, at creation — if you lose it, create a new one and revoke the old one.

## Available tools

The connector exposes all 25 operations as MCP tools. Each has a one-to-one REST equivalent
(shown for reference).

### Forms

| Tool | REST equivalent | What it does |
|---|---|---|
| `list_forms` | `GET /forms` | Lists the workspace's forms. |
| `get_form` | `GET /forms/{formId}` | Full detail of a form, including fields and logic rules (with each rule's id, needed for `edit_logic_rule` / `delete_logic_rule`). |
| `create_form` | `POST /forms` | Creates a new form in Draft state. |
| `rename_form` | `PATCH /forms/{formId}` | Changes the form's title. |
| `clone_form` | `POST /forms/{formId}/clone` | Duplicates a form as a new Draft (fields, logic, and PDF template copied; submissions are not). Because the clone has never been published, all its fields are editable — the way to "edit" the locked fields of a published form. |
| `delete_form` | `DELETE /forms/{formId}` | Moves the form to Trash (soft delete): it leaves the lists and its public URL stops accepting responses, but submissions are kept and it can be restored in-app. |
| `publish_form` | `POST /forms/{formId}/publish` | Publishes the form for the first time, or pushes draft changes to the public version. |
| `set_pdf_template` | `PUT /forms/{formId}/pdf-template` | Sets the template used to export the form to PDF. |

### Fields

| Tool | REST equivalent | What it does |
|---|---|---|
| `add_fields` | `POST /forms/{formId}/fields` | Adds one or more new fields to a form. |
| `edit_field` | `PATCH /forms/{formId}/fields/{fieldId}` | Edits an existing field. Only works if the form has never been published (fields lock after the first publish). |
| `delete_field` | `DELETE /forms/{formId}/fields/{fieldId}` | Deletes an existing field. Only works before the first publish. If the field was referenced by a logic rule, that reference is removed automatically (and the rule is dropped entirely if it has no conditions or actions left). |

### Conditional logic

| Tool | REST equivalent | What it does |
|---|---|---|
| `add_logic_rules` | `POST /forms/{formId}/logic-rules` | Adds one or more logic rules to a form's draft. Each rule carries its condition group (IF, match "all"/"any") and actions (THEN). Unlike fields, logic rules are not locked by publishing. |
| `edit_logic_rule` | `PUT /forms/{formId}/logic-rules/{ruleId}` | Fully replaces a rule's conditions and actions, identified by its id (from `get_form`), keeping its position among the other rules. |
| `delete_logic_rule` | `DELETE /forms/{formId}/logic-rules/{ruleId}` | Deletes a logic rule by its id. |

### Submissions

| Tool | REST equivalent | What it does |
|---|---|---|
| `list_submissions` | `GET /forms/{formId}/submissions` | Lists a form's submissions, paged and filterable by status. |
| `get_submission` | `GET /submissions/{submissionId}` | Reads a single submission. |
| `create_submission` | `POST /forms/{formId}/submissions` | Creates a submission against a published form via the API (kiosks, migrations, backends), validated just like a respondent's. |
| `set_submission_status` | `PATCH /submissions/{submissionId}/status` | Sets the status: New, Read, Flagged, or Spam. |
| `delete_submission` | `DELETE /submissions/{submissionId}` | Permanently deletes the submission and its files. |
| `submission_stats` | `GET /forms/{formId}/stats` | Aggregate stats for a form's submissions. |

### Templates

| Tool | REST equivalent | What it does |
|---|---|---|
| `list_templates` | `GET /templates` | Lists the form template gallery (optionally by language). |
| `create_form_from_template` | `POST /forms/from-template/{templateId}` | Creates a new form from a template. |

### Webhooks

| Tool | REST equivalent | What it does |
|---|---|---|
| `list_webhooks` | `GET /forms/{formId}/webhooks` | Lists a form's webhooks: id, URL, subscribed events, enabled flag, and signing secret. |
| `add_webhook` | `POST /forms/{formId}/webhooks` | Adds a webhook. Every new submission is then POSTed as JSON to the given HTTPS URL, signed so the receiver can verify it. See [webhooks.md](webhooks.md). |
| `delete_webhook` | `DELETE /forms/{formId}/webhooks/{webhookId}` | Deletes a webhook; deliveries stop immediately. |

## The fields-lock rule applies here too

A form starts in Draft with no restrictions. Once it is published for the first time, its
existing fields are locked to protect the responses already received: after that, you can
only **add** new fields with `add_fields` — `edit_field` and `delete_field` no longer work
on the original fields. This is identical across the visual editor, the REST API, and
Claude/MCP. To change an existing field after publishing, do it before the first publish or
use `clone_form` to get a fresh, fully-editable Draft. Logic rules are never locked.

## Related

- [Webhooks](webhooks.md)
- [Interactive API reference](https://anota.cloud/developers)
- [Official SDKs](../README.md#official-sdks)
