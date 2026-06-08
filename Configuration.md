🇻🇳 Tiếng Việt: [[Configuration-vi]]

# Configuration

All configuration is done through environment variables, typically via a `.env` file (start from `.env.example`). The table below documents every variable.

Most runtime settings can also be reviewed from the admin console after login. Secret values are
stored encrypted and display as placeholders rather than raw tokens.

<img src="images/admin-preview/settings-desktop.png" alt="Admin settings screen" width="760">

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | **Required** | Postgres connection for the bridge, **separate from Chatwoot's DB**. e.g. `postgres://zca:zca@bridge-db:5432/zca`. |
| `CHATWOOT_BASE_URL` | **Required** | Base URL of your Chatwoot instance that the bridge can reach. |
| `CREDENTIALS_KEY` | **Required** | 32-byte hex key for AES-256-GCM encryption of Zalo session credentials. Generate with `openssl rand -hex 32`. |
| `PUBLIC_BASE_URL` | **Required** | Externally reachable base URL of the bridge. Used for the Chatwoot `webhook_url` and the Dashboard App iframe. |
| `PORT` | Optional (default `4000`) | Listen port. |
| `CHATWOOT_API_ACCESS_TOKEN` | Recommended | Chatwoot Application API token. Required to capture self-sent messages (import agent messages sent directly from the Zalo app into Chatwoot as outgoing) and to post private notes when a send permanently fails. Create it in Chatwoot: **Profile Settings → Access Token**. |
| `CHATWOOT_ACCOUNT_ID` | Recommended | Chatwoot account id (paired with the token above). |
| `WEBHOOK_SECRET` | Optional | Secret embedded in the Chatwoot webhook path (`/webhooks/chatwoot/<secret>`). Generate with `openssl rand -hex 24`. Empty uses the unprotected `/webhooks/chatwoot`. |
| `MEDIA_ARCHIVE_ROOT` | Optional (default `/archive`) | Durable media backup root. |
| `MEDIA_TOKEN_TTL_DAYS` | Optional (default `0`) | Media link TTL in days. `0` = never expires. |
| `CHATWOOT_MAX_ATTACHMENT_MB` | Optional (default `40`) | Upload size cap to Chatwoot. Larger media is archived and served via `/media` links. |
| `ZALO_OA_APP_ID` | OA only | Zalo OA app id (OAuth credentials). |
| `ZALO_OA_APP_SECRET` | OA only | Zalo OA app secret (OAuth credentials). |
| `ZALO_OA_SECRET_KEY` | OA only | OA Secret Key used to verify the MAC signature of incoming OA webhooks. **Distinct from `ZALO_OA_APP_SECRET`.** |
| `ZALO_OA_OAUTH_REDIRECT` | OA only | OAuth callback URL, e.g. `https://your-bridge.example.com/oa/oauth/callback`. |

## Generating secrets

```bash
openssl rand -hex 32   # CREDENTIALS_KEY
openssl rand -hex 24   # WEBHOOK_SECRET
```

See [[Chatwoot-Setup]], [[Zalo-Personal-Account]], and [[Zalo-OA-Setup]] for how these values are used.
