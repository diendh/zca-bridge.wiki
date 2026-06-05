🇻🇳 Tiếng Việt: [[Architecture-vi]]

# Architecture

`zca-bridge` moves messages in both directions between Zalo and Chatwoot through a durable, restart-safe pipeline.

## Inbound (Zalo → Chatwoot)

1. **Zalo personal events** arrive via the `zca-js` adapter; **Zalo OA events** arrive as webhooks at `/webhooks/zalo-oa`.
2. The message is **classified** (text, media, sticker, location, reaction, recall, etc.).
3. It is **enqueued** into a durable job queue backed by **PostgreSQL**.
4. A **worker** picks up the job and **pushes** it to the Chatwoot Application/Platform API.

## Outbound (Chatwoot → Zalo)

1. Chatwoot fires its webhook to `/webhooks/chatwoot`.
2. The event is **enqueued**.
3. A **worker** picks it up and **sends** it to Zalo via the **personal sender** or the **OA sender**.

## Reliability

- **Durable "store-then-process" queue** with **retry** and **dead-letter** handling, so messages survive process restarts.
- **`message_map`** suppresses bidirectional **echo/loops** — a message that round-trips between systems is not re-delivered.
- **Media** is archived locally; **oversized files** are served through tokenized `/media/:token` links instead of being uploaded inline.

## Thread identity

Source ids are encoded as:

- `user:<id>` — a personal 1:1 conversation
- `group:<id>` — a personal group conversation
- `oa-user:<id>` — a user conversing with an Official Account

## Module map

- `src/zalo` — personal adapter, message classify, session manager, QR login
- `src/zalo-oa` — OAuth, webhook verify, sender, backfill, consultation window
- `src/chatwoot` — API client, webhook server
- `src/worker` + `src/store` — durable queue, repositories, SQL migrations
- `src/handlers` — inbound/outbound orchestration, enrichment
- `src/admin` — admin API + dashboard at `/admin/`
- `src/media` — archive + tokenized serving
- `src/crypto` — AES-256-GCM credential encryption
- `src/routing` — source id encode/decode
