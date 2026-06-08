🇻🇳 Tiếng Việt: [[Zalo-Personal-Account-vi]]

# Connect a Personal Zalo Account

## ⚠️ Read this first

`zca-js` is **unofficial**. It automates a real Zalo user session, and as a result the account **may be restricted, locked, or permanently banned** at any time. **Use a secondary/test account** — **never** a critical, personal-primary, or business-primary account. You do this **at your own risk**.

If you need a ban-safe integration, use an Official Account instead — see [[Zalo-OA-Setup]].

## Steps

1. Open the admin dashboard at:
   ```
   ${PUBLIC_BASE_URL}/admin/
   ```
   Sign in with the admin account created during first-run setup.
2. **Add a personal account.**
3. **Trigger QR login.**
4. **Scan the QR** with the Zalo mobile app to authorize the session.
5. The session credentials are **encrypted at rest** using `CREDENTIALS_KEY` (AES-256-GCM).

<img src="images/admin-preview/dashboard-desktop.png" alt="Admin dashboard for adding Zalo accounts" width="760">

## Features (personal accounts)

- Two-way **text, media, sticker, location**
- **Quote / reply**
- **Reactions**
- **Message recall**

Next: connect Chatwoot if you haven't yet — see [[Chatwoot-Setup]].
