🇬🇧 English: [[Troubleshooting]]

# Khắc phục sự cố

## Tin nhắn không di chuyển giữa Zalo và Chatwoot

- Kiểm tra **hàng đợi bền vững**: các job sẽ **retry** rồi chuyển sang **dead-letter** nếu cứ tiếp tục thất bại. Kiểm tra các lỗi trong admin dashboard.
- Xác minh `CHATWOOT_API_ACCESS_TOKEN` và `CHATWOOT_ACCOUNT_ID` đã được đặt đúng (xem [[Configuration-vi]]).
- Kiểm tra **các webhook URL** ở cả hai phía và xác nhận `WEBHOOK_SECRET` khớp với đường dẫn đã cấu hình trong Chatwoot (xem [[Chatwoot-Setup-vi]]).

## `docker compose -f docker-compose.full.yml up` không pull được image

Package trên `ghcr.io` đang ở chế độ private. Hãy đặt nó thành **public**, hoặc xác thực trước:

```bash
docker login ghcr.io
```

## Tài khoản cá nhân bị đăng xuất / bị cấm

Đây là **rủi ro được dự đoán trước** với `zca-js` không chính thức. **Đăng nhập lại qua QR** từ admin dashboard. Nếu tình trạng này cứ tiếp diễn, hãy cân nhắc chuyển sang Official Account — xem [[Zalo-OA-Setup-vi]].

## Webhook OA bị từ chối

- Xác minh `ZALO_OA_SECRET_KEY` chính xác — nó được dùng để xác minh **chữ ký MAC** của webhook (và khác với `ZALO_OA_APP_SECRET`).
- Xác nhận OA webhook URL chính xác là:
  ```
  ${PUBLIC_BASE_URL}/webhooks/zalo-oa
  ```

## Media không tải được / link hết hạn

Media quá lớn được phục vụ qua link `/media/:token`. Hãy kiểm tra:

- `MEDIA_TOKEN_TTL_DAYS` — `0` nghĩa là link không bao giờ hết hạn; giá trị dương sẽ làm link hết hạn.
- `MEDIA_ARCHIVE_ROOT` — đảm bảo đường dẫn này nằm trên một **volume bền vững (persistent volume)**.

## Admin dashboard trả về 401 / 403

Mở `${PUBLIC_BASE_URL}/admin/` và đăng nhập bằng tài khoản admin đã tạo ở lần setup đầu tiên. Nếu vẫn
lỗi, kiểm tra trình duyệt có nhận cookie `sid` cho `/admin/`, `CREDENTIALS_KEY` không bị đổi ngoài ý
muốn, và cấu hình HTTPS/reverse proxy nhất quán.

<img src="images/admin-preview/first-run-setup.png" alt="Màn hình tạo tài khoản admin lần đầu" width="520">

## Database migration

Migration chạy **tự động khi khởi động**. Bạn cũng có thể chạy thủ công:

```bash
npm run migrate
```

## Logs ở đâu?

Có thể xem event log qua **admin dashboard** hoặc endpoint `/admin/api/logs`.
