🇻🇳 Tiếng Việt: [[Zalo-OA-Setup-vi]]

# Connect a Zalo Official Account (OA)

Official Accounts use the **official Zalo API**, so there is **no ban risk** — unlike personal accounts ([[Zalo-Personal-Account]]).

## Prerequisites

- A **Zalo OA** and a **Zalo Developer app**.
- Gather these credentials (set them in [[Configuration]]):
  - `ZALO_OA_APP_ID` and `ZALO_OA_APP_SECRET` — used for OAuth.
  - `ZALO_OA_SECRET_KEY` — the **OA Secret Key**, used to verify the **MAC signature** of incoming OA webhooks. This is **distinct** from `ZALO_OA_APP_SECRET`.

## Configure the Zalo Developer console

In the Zalo Developer console, set:

- **OA webhook URL:**
  ```
  ${PUBLIC_BASE_URL}/webhooks/zalo-oa
  ```
- **OAuth redirect / callback** (must match `ZALO_OA_OAUTH_REDIRECT`):
  ```
  ${PUBLIC_BASE_URL}/oa/oauth/callback
  ```

## Connect the OA

Connect the OA from the **admin dashboard**. It initiates OAuth at `/admin/oa/connect` and returns to `/oa/oauth/callback`. Tokens are **stored and auto-refreshed**.

## Capabilities and constraints

- **Consultation window:** an OA may message a user only within the **allowed interaction window**. Outside that window, sends are constrained by Zalo's OA messaging rules.
- OA supports **text quote-reply**.

Next: connect Chatwoot if you haven't yet — see [[Chatwoot-Setup]].
