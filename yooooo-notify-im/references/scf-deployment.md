# Tencent SCF deployment

Production runs as a single Tencent Cloud SCF event function:

- `yooooo-message-hub`: receives timer tasks, manual API requests, and local Skill requests, and delivers messages directly through configured channel adapters.

Deploy as a dependency-free Python event function built from `yooooo-message-hub` (`./scripts/build.sh`).

## Function settings

- Function type: Event function
- Runtime: Python 3.9 or newer
- Handler: `index.main_handler`
- Timeout: at least 60 seconds
- Memory: at least 128 MB
- Function URL: retain the existing public URL, or create a public function URL when deploying a new function

Upload `dist/yooooo-message-hub-scf.zip` with `index.py` at its archive root. Do not select Web function; that mode requires a `scf_bootstrap` HTTP server.

## Required environment variables

```text
YOOOOO_HUB_TOKEN=<manual API bearer token>
YOOOOO_HUB_INGRESS_HMAC_KEY=<local Skill HMAC key>
YOOOOO_TELEGRAM_BOT_TOKEN=<Telegram bot token>
YOOOOO_DESTINATIONS_CONFIG=<destination JSON configuration>
```

Optional:

```text
YOOOOO_HUB_ALLOWED_CLIENTS=<comma-separated HMAC client allowlist>
```

Each timer trigger stores one JSON task in its `Message` field. There is no shared
tasks array. Keep provider credentials and channel credentials in SCF environment
variables, not in trigger messages or the ZIP.

## Verification

After deployment, check:

```bash
python3 /absolute/path/to/yooooo-notify-im/scripts/notify.py --check
```

Expect the health response to report `delivery_mode: "local"`, registered providers,
and configured destinations. Then send a real notification through the normal Skill
workflow.

SCF synchronous request events are limited to 6 MB. The client therefore rejects photos larger than 4,000,000 bytes before Base64 encoding.
