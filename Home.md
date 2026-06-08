🇻🇳 Tiếng Việt: [[Home-vi]]

# zca-bridge

`zca-bridge` is a self-hosted sidecar that syncs Zalo conversations two-way with [Chatwoot](https://www.chatwoot.com/). It supports **personal Zalo accounts** (via the unofficial `zca-js` library with QR login) and **Zalo Official Accounts (OA)** (via the official Zalo REST API). It is built on **Node 24 · TypeScript ESM · Fastify · PostgreSQL**.

## Pages

- [[Installation]] — prerequisites and run methods (Docker / Node)
- [[Configuration]] — full environment variable reference
- [[Architecture]] — data flow, reliability, and module map
- [[Zalo-Personal-Account]] — connect a personal account via QR login
- [[Zalo-OA-Setup]] — connect a Zalo Official Account via the official API
- [[Chatwoot-Setup]] — wire Chatwoot to the bridge
- [[Troubleshooting]] — FAQ and common fixes

## Screenshots

The admin console at `/admin/` handles first-run setup, account management, settings, webhook URLs,
and logs.

| First-run setup | Dashboard |
| --- | --- |
| <img src="images/admin-preview/first-run-setup.png" alt="First-run admin setup" width="420"> | <img src="images/admin-preview/dashboard-desktop.png" alt="Zalo account dashboard" width="420"> |

| Settings | Logs | Mobile |
| --- | --- | --- |
| <img src="images/admin-preview/settings-desktop.png" alt="Settings screen" width="300"> | <img src="images/admin-preview/logs-desktop.png" alt="Logs screen" width="300"> | <img src="images/admin-preview/dashboard-mobile.png" alt="Mobile dashboard" width="180"> |

## ⚠️ Risk

Personal accounts use the **unofficial** `zca-js` library. Because it automates a real user session, the account **may be restricted, locked, or permanently banned**. Use a **secondary/test account**, never a critical or business-primary one. **Official Accounts (OA)** use the **official Zalo API** and are **exempt** from this risk.

## Repository

Source and docs live at [github.com/diendh/zca-bridge](https://github.com/diendh/zca-bridge):

- [README](https://github.com/diendh/zca-bridge#readme)
- [SECURITY.md](https://github.com/diendh/zca-bridge/blob/main/SECURITY.md)
- [ROADMAP.md](https://github.com/diendh/zca-bridge/blob/main/ROADMAP.md)
- [CONTRIBUTING.md](https://github.com/diendh/zca-bridge/blob/main/CONTRIBUTING.md)
