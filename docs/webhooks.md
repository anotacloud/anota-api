# Webhooks

A webhook makes anota push every new submission of a form to a URL you control, so your
own systems can react the moment a form is filled out — no polling. Webhooks are managed
over the REST API (or the equivalent MCP tools) and scoped to the workspace that owns the
API key.

| Operation | Endpoint | Notes |
|---|---|---|
| List a form's webhooks | `GET /forms/{formId}/webhooks` | Returns id, url, events, enabled flag, and secret. |
| Add a webhook | `POST /forms/{formId}/webhooks` | Body `{ "url": "https://…" }`. Returns the signing secret **once**. |
| Delete a webhook | `DELETE /forms/{formId}/webhooks/{webhookId}` | Deliveries stop immediately. |

## Registering a webhook

```bash
curl -X POST https://anota.cloud/api/v1/forms/{formId}/webhooks \
  -H "Authorization: Bearer $ANOTA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{ "url": "https://example.com/hooks/anota" }'
```

- The `url` **must be an absolute HTTPS URL.** Plain HTTP is rejected.
- URLs that resolve to a private, internal, loopback, or otherwise non-public address are
  rejected (SSRF protection). This is re-checked on every delivery, not just at
  registration, so a hostname that is later re-pointed at an internal address stops being
  delivered to.
- A form may have at most **10 webhooks**. Adding an 11th returns an error; delete one first.

The response includes a **signing secret** formatted `whsec_…`:

```json
{
  "id": "0190a1b2-c3d4-7e5f-8a90-1b2c3d4e5f60",
  "formId": "0190a1b2-c3d4-7e5f-8a90-000000000001",
  "url": "https://example.com/hooks/anota",
  "secret": "whsec_9f8e7d6c5b4a39281706f5e4d3c2b1a09f8e7d6c5b4a3928",
  "note": "Webhook active. Each new submission is POSTed to the URL with headers X-Anota-Event: submission.created and X-Anota-Signature: sha256=<HMAC-SHA256 of the raw body, keyed with this secret>."
}
```

**Store the secret now.** It is returned in full only at creation (and echoed by
`GET …/webhooks`); you need it to verify signatures. If you lose it, delete the webhook and
add a new one.

## The delivery request

When a submission is created — from a public form post or from
`POST /forms/{formId}/submissions` — anota sends an HTTP **POST** to each of the form's
webhook URLs, asynchronously, without blocking or affecting the respondent.

### Headers

| Header | Value |
|---|---|
| `Content-Type` | `application/json; charset=utf-8` |
| `X-Anota-Event` | `submission.created` |
| `X-Anota-Webhook-Id` | The webhook's id (GUID). |
| `X-Anota-Signature` | `sha256=<hex>` — the lowercase-hex HMAC-SHA256 of the **raw request body**, keyed with the webhook's secret. |

### Body

JSON, camelCase. One event type today, `submission.created`:

```json
{
  "event": "submission.created",
  "formId": "0190a1b2-c3d4-7e5f-8a90-000000000001",
  "formTitle": "Contact us",
  "submissionId": "0190a1b2-c3d4-7e5f-8a90-000000000abc",
  "submittedAt": "2026-07-17T15:04:05.123Z",
  "answers": [
    { "fieldId": "f_fullName", "label": "Your name", "value": "Ana Pérez" },
    { "fieldId": "f_email", "label": "Email address", "value": "ana@example.com" },
    { "fieldId": "f_topic", "label": "What can we help with?", "value": "Support" }
  ]
}
```

- `answers` is an **array**, in the form's field order, of `{ fieldId, label, value }`
  objects. `value` is the answer rendered for display (multi-select values are joined; a
  captured signature appears as the literal `[signature captured]` rather than image data).
- `submittedAt` is UTC, ISO 8601.

## Verifying the signature

Recompute the HMAC-SHA256 of the **raw, unparsed body** with your webhook secret and compare
it — in constant time — to the hex after `sha256=` in the `X-Anota-Signature` header. Reject
the delivery if they don't match.

> Verify against the exact bytes you received. Re-serializing the parsed JSON can change
> whitespace or key order and break the signature.

### Node.js (Express)

```js
import express from "express";
import crypto from "node:crypto";

const SECRET = process.env.ANOTA_WEBHOOK_SECRET; // "whsec_…"

const app = express();

// Capture the raw body so the signature is checked against the exact bytes.
app.post("/hooks/anota", express.raw({ type: "application/json" }), (req, res) => {
  const header = req.get("X-Anota-Signature") ?? "";
  const expected = "sha256=" +
    crypto.createHmac("sha256", SECRET).update(req.body).digest("hex");

  const a = Buffer.from(header);
  const b = Buffer.from(expected);
  if (a.length !== b.length || !crypto.timingSafeEqual(a, b)) {
    return res.status(401).send("bad signature");
  }

  const payload = JSON.parse(req.body.toString("utf8"));
  console.log("New submission", payload.submissionId, "for", payload.formTitle);
  res.sendStatus(200);
});

app.listen(3000);
```

### Python (Flask)

```python
import hashlib
import hmac
import os

from flask import Flask, request, abort

SECRET = os.environ["ANOTA_WEBHOOK_SECRET"].encode()  # b"whsec_…"

app = Flask(__name__)


@app.post("/hooks/anota")
def anota_webhook():
    raw = request.get_data()  # exact bytes, before parsing
    expected = "sha256=" + hmac.new(SECRET, raw, hashlib.sha256).hexdigest()
    header = request.headers.get("X-Anota-Signature", "")
    if not hmac.compare_digest(expected, header):
        abort(401)

    payload = request.get_json()
    print("New submission", payload["submissionId"], "for", payload["formTitle"])
    return "", 200
```

## Delivery semantics

- **Retries.** A delivery is attempted up to **5 times**. A non-2xx response or a network
  error triggers a retry with backoff; a `2xx` response marks it delivered. After 5 failed
  attempts the delivery is dropped.
- **Timeout.** Each attempt has a **10-second** timeout. A receiver that doesn't respond in
  time counts as a failed attempt.
- **HTTPS only.** Deliveries go only to HTTPS URLs; **HTTP redirects are not followed** (a
  compliant public URL can't 302 into an internal address after passing the SSRF check).
- **At-most-once per attempt.** Design your receiver to be idempotent — key on
  `submissionId` — since a slow-but-eventually-successful attempt could be retried.
- **Never blocks the respondent.** Delivery failures are logged on anota's side and never
  surfaced to, or delayed for, the person submitting the form.

## Related

- [MCP connector](mcp.md) — `list_webhooks`, `add_webhook`, and `delete_webhook` are also
  available to Claude and other MCP clients.
- [Interactive API reference](https://anota.cloud/developers)
