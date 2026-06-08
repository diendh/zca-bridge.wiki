🇻🇳 Tiếng Việt: [[Chatwoot-Setup-vi]]

# Chatwoot Setup

Wire your Chatwoot instance to the bridge.

## 1. Create an API channel inbox

In Chatwoot, create an **API channel inbox**. Set its **webhook URL** to:

```
${PUBLIC_BASE_URL}/webhooks/chatwoot/<WEBHOOK_SECRET>
```

If `WEBHOOK_SECRET` is empty, use the unprotected path instead:

```
${PUBLIC_BASE_URL}/webhooks/chatwoot
```

## 2. Create an Access Token

In Chatwoot, go to **Profile Settings → Access Token** and create a token. Then set:

- `CHATWOOT_API_ACCESS_TOKEN` — the token value
- `CHATWOOT_ACCOUNT_ID` — your Chatwoot account id

These enable **capturing agent self-sent messages** (messages an agent sends directly from the Zalo app are imported into Chatwoot as outgoing) and **posting private failure notes** when a send permanently fails.

## 3. (Optional) Add the bridge dashboard as a Dashboard App

Add the bridge admin dashboard as a Chatwoot **Dashboard App** with iframe URL:

```
${PUBLIC_BASE_URL}/admin/
```

The dashboard uses the admin account created during first-run setup, not a URL token.

<img src="images/admin-preview/settings-desktop.png" alt="Webhook URLs in admin settings" width="760">

## How threads map

A Zalo thread maps to a Chatwoot **conversation** with an associated **contact**. The bridge maintains a **`message_map`** so that when an agent's reply round-trips back through Zalo, it is recognized and **not echoed** as a duplicate inbound message.

See [[Configuration]] for the variables referenced here and [[Architecture]] for the full flow.
