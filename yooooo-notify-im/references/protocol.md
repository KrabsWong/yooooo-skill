# Client protocol

The client reads `~/.config/yooooo-message-hub/client.json` by default:

```json
{
  "endpoint": "https://example.ap-hongkong.tencentscf.com",
  "client_id": "codex",
  "hmac_key": "at-least-32-characters-and-identical-to-scf",
  "default_destination": "telegram_default"
}
```

Environment variables override the endpoint and credentials:

- `YOOOOO_NOTIFY_URL`
- `YOOOOO_NOTIFY_CLIENT_ID`
- `YOOOOO_NOTIFY_HMAC_KEY`
- `YOOOOO_NOTIFY_CONFIG`

`notify.py` signs the exact UTF-8 JSON request body with HMAC-SHA256. The body is one
`client_payload` task:

```json
{
  "schema_version": 1,
  "id": "<request id>",
  "provider": "client_payload",
  "destination": "telegram_default",
  "params": {
    "title": "Title",
    "body": "Body",
    "summary": "Optional short preview",
    "level": "info",
    "source": "codex",
    "created_at": "2026-12-27T00:00:00+00:00"
  }
}
```

Optional CLI flags include `--level` (`info`, `success`, `warning`, `error`),
`--summary`, `--source`, `--destination`, `--request-id`, and `--timeout`
(default `30.0`, `attempts=2`). Photo requests add `params.media` with `kind`,
`filename`, `content_type`, and `data_base64`.

The client accepts JPEG, PNG, and WebP photos up to 4,000,000 bytes. This
conservative limit leaves room for Base64 and JSON overhead under SCF's 6 MB
synchronous request-event limit. `yooooo-message-hub` validates and decodes
media only after HMAC authentication and size checks. The Telegram adapter
delivers text and embedded photos as Rich Messages (standard Markdown, up to
32,768 characters per chunk) and automatically falls back to plain
`sendMessage` / `sendPhoto` (1,024-character caption plus remainder text chunks)
if Telegram rejects Rich Markdown formatting.

The canonical signature value is:

```text
v1
<client_id>
<unix_timestamp>
<nonce>
<sha256_of_body>
```

The service returns `status=delivered` only after the upstream channel confirms
every delivered chunk or photo. A non-zero client exit code means delivery was
not confirmed. If an error contains `sent_chunks` greater than zero, treat it as
partial delivery and do not automatically resend the whole notification.

The public `GET /health` endpoint always returns HTTP 200 and reports
`service: "yooooo-message-hub"`, `version: "3.0.0"`, `protocol_version: 3`,
`delivery_mode` (`"local"` when destinations are configured on the hub),
registered `providers` and `adapters`, and per-destination metadata including
`capabilities` (for example `["text", "photo", "rich_markdown", "blocks"]`). It
does not contact Telegram; use a real signed notification to verify bot tokens,
channel permissions, and outbound connectivity.

## Migrating from legacy `yooooo-notifier`

Clients previously configured for `yooooo-notifier` can migrate in three steps:

1. Update the `yooooo-notify-im` Skill (for example `git pull` in `yooooo-skill`).
2. Create `~/.config/yooooo-message-hub/client.json` (`chmod 600`) pointing
   `endpoint` to the `yooooo-message-hub` Function URL, `hmac_key` to
   `YOOOOO_HUB_INGRESS_HMAC_KEY`, and `default_destination` to a configured
   destination ID (such as `telegram_default`). Multiple machines sharing the
   same `yooooo-message-hub` instance reuse the same `endpoint` and `hmac_key`
   and may customize `client_id`.
3. Verify with `notify.py --check` (`delivery_mode: "local"`) and a test
   message, then remove `~/.config/yooooo-notifier/`.

Read [scf-deployment.md](scf-deployment.md) when building, deploying, or
upgrading the Tencent SCF hub.
