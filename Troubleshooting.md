🇻🇳 Tiếng Việt: [[Troubleshooting-vi]]

# Troubleshooting

## Messages aren't flowing between Zalo and Chatwoot

- Check the **durable queue**: jobs **retry** and then move to **dead-letter** if they keep failing. Inspect failures in the admin dashboard.
- Verify `CHATWOOT_API_ACCESS_TOKEN` and `CHATWOOT_ACCOUNT_ID` are set correctly (see [[Configuration]]).
- Check the **webhook URLs** on both sides and confirm `WEBHOOK_SECRET` matches the path configured in Chatwoot (see [[Chatwoot-Setup]]).

## `docker compose -f docker-compose.full.yml up` fails to pull the image

The `ghcr.io` package is private. Either make it **public**, or authenticate first:

```bash
docker login ghcr.io
```

## Personal account got logged out / banned

This is the **expected risk** with the unofficial `zca-js`. **Re-login via QR** from the admin dashboard. If this keeps happening, consider switching to an Official Account — see [[Zalo-OA-Setup]].

## OA webhook is rejected

- Verify `ZALO_OA_SECRET_KEY` is correct — it is used to verify the webhook **MAC signature** (and is distinct from `ZALO_OA_APP_SECRET`).
- Confirm the OA webhook URL is exactly:
  ```
  ${PUBLIC_BASE_URL}/webhooks/zalo-oa
  ```

## Media not loading / link expired

Oversized media is served via `/media/:token` links. Check:

- `MEDIA_TOKEN_TTL_DAYS` — `0` means links never expire; a positive value expires them.
- `MEDIA_ARCHIVE_ROOT` — make sure this path is on a **persistent volume**.

## Admin dashboard returns 401 / 403

Open `${PUBLIC_BASE_URL}/admin/` and sign in with the admin account created during first-run setup.
If login still fails, confirm the browser accepts the `sid` cookie for `/admin/`, `CREDENTIALS_KEY`
has not changed unexpectedly, and HTTPS/reverse-proxy headers are configured consistently.

<img src="images/admin-preview/first-run-setup.png" alt="First-run admin account setup" width="520">

## Database migrations

Migrations run **automatically on startup**. You can also run them manually:

```bash
npm run migrate
```

## Where are the logs?

Event logs are viewable via the **admin dashboard** or the endpoint `/admin/api/logs`.
