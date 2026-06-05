🇬🇧 English: [[Architecture]]

# Kiến trúc

`zca-bridge` di chuyển tin nhắn theo cả hai chiều giữa Zalo và Chatwoot thông qua một pipeline bền vững và an toàn khi khởi động lại.

## Chiều vào (Zalo → Chatwoot)

1. **Sự kiện Zalo cá nhân** đến qua adapter `zca-js`; **sự kiện Zalo OA** đến dưới dạng webhook tại `/webhooks/zalo-oa`.
2. Tin nhắn được **phân loại** (text, media, sticker, location, reaction, recall, v.v.).
3. Nó được **đưa vào hàng đợi** trong một job queue bền vững dựa trên **PostgreSQL**.
4. Một **worker** lấy job và **đẩy** nó tới Chatwoot Application/Platform API.

## Chiều ra (Chatwoot → Zalo)

1. Chatwoot gửi webhook của nó tới `/webhooks/chatwoot`.
2. Sự kiện được **đưa vào hàng đợi**.
3. Một **worker** lấy nó và **gửi** tới Zalo thông qua **personal sender** hoặc **OA sender**.

## Độ tin cậy

- **Hàng đợi "store-then-process" bền vững** với cơ chế xử lý **retry** và **dead-letter**, để tin nhắn vẫn tồn tại sau khi tiến trình khởi động lại.
- **`message_map`** ngăn chặn **echo/loop** hai chiều — một tin nhắn đi vòng giữa các hệ thống sẽ không bị gửi lại.
- **Media** được lưu trữ cục bộ; **các file quá lớn** được phục vụ qua link `/media/:token` có token thay vì tải lên trực tiếp.

## Định danh thread

Source id được mã hóa như sau:

- `user:<id>` — cuộc trò chuyện cá nhân 1:1
- `group:<id>` — cuộc trò chuyện nhóm cá nhân
- `oa-user:<id>` — một người dùng đang trò chuyện với một Official Account

## Bản đồ module

- `src/zalo` — adapter cá nhân, phân loại tin nhắn, quản lý phiên, đăng nhập QR
- `src/zalo-oa` — OAuth, xác minh webhook, sender, backfill, cửa sổ tư vấn
- `src/chatwoot` — API client, webhook server
- `src/worker` + `src/store` — hàng đợi bền vững, repository, SQL migration
- `src/handlers` — điều phối chiều vào/chiều ra, làm giàu dữ liệu
- `src/admin` — admin API + dashboard tại `/admin/`
- `src/media` — lưu trữ + phục vụ qua token
- `src/crypto` — mã hóa thông tin xác thực AES-256-GCM
- `src/routing` — mã hóa/giải mã source id
