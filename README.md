.

## Important environment variables

```text
LANDING_BOT_TOKEN=...
LANDING_ADMIN_ID=...
LANDING_DB_PATH=/data/landing_bot.db
INSTANCE_ROOT=/data/instances
TEMPLATE_ROOT=px9v_template
MASTER_INSTANCE_KEY=<44-character URL-safe Fernet key>
REVOKE_DELETE_FILES=true
```

Generate `MASTER_INSTANCE_KEY` without installing cryptography on the phone:

```bash
python -c "import secrets,base64; print(base64.urlsafe_b64encode(secrets.token_bytes(32)).decode())"
```


## Father Admin Web Control Panel (new)

An owner dashboard can run alongside Telegram polling. It is disabled unless `FATHER_WEB_PASSWORD` is set. Configure these Railway variables:

```text
FATHER_WEB_USERNAME=ADMIN
FATHER_WEB_PASSWORD=<long-random-password-at-least-12-characters>
FATHER_WEB_SECRET=<long-random-random-secret>
FATHER_WEB_URL=https://<your-generated-railway-domain>
FATHER_BUILDER_API_SECRET=<optional; otherwise MASTER_INSTANCE_KEY is used>
PORT=<Railway-provided-port>
```

Railway routes HTTPS traffic to the service port. The web panel is served on `0.0.0.0:$PORT`; open the generated Railway domain and log in. The panel includes aggregated Son Bot overview statistics, bot instances, premium keys, active premium subscriptions, key creation/deactivation, premium removal, login changes, and bot revocation. Tokens and merchant credentials are not displayed.

**Security:** use a unique password, keep `FATHER_WEB_SECRET` private and stable, and use a Railway HTTPS domain. Do not expose the panel on a public non-HTTPS server. This password-based panel is an initial owner dashboard; Telegram Login/OAuth and a persistent audit log are not included in this build.
