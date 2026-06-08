🇬🇧 English: [[Configuration]]

# Cấu hình

Toàn bộ cấu hình được thực hiện thông qua biến môi trường, thường là qua file `.env` (bắt đầu từ `.env.example`). Bảng dưới đây mô tả tất cả các biến.

Sau khi đăng nhập, bạn cũng có thể kiểm tra phần lớn cấu hình runtime trong admin console. Các giá
trị secret được lưu mã hóa và hiển thị bằng placeholder thay vì token thô.

<img src="images/admin-preview/settings-desktop.png" alt="Màn hình cấu hình trong admin console" width="760">

| Variable | Required | Description |
| --- | --- | --- |
| `DATABASE_URL` | **Required** | Kết nối Postgres cho bridge, **tách biệt với DB của Chatwoot**. Ví dụ: `postgres://zca:zca@bridge-db:5432/zca`. |
| `CHATWOOT_BASE_URL` | **Required** | URL gốc của instance Chatwoot mà bridge có thể kết nối tới. |
| `CREDENTIALS_KEY` | **Required** | Khóa hex 32-byte để mã hóa AES-256-GCM cho thông tin xác thực phiên Zalo. Tạo bằng `openssl rand -hex 32`. |
| `PUBLIC_BASE_URL` | **Required** | URL gốc của bridge có thể truy cập từ bên ngoài. Dùng cho `webhook_url` của Chatwoot và iframe của Dashboard App. |
| `PORT` | Optional (default `4000`) | Cổng lắng nghe. |
| `CHATWOOT_API_ACCESS_TOKEN` | Recommended | Token Application API của Chatwoot. Cần thiết để bắt các tin nhắn agent tự gửi (import các tin nhắn agent gửi trực tiếp từ ứng dụng Zalo vào Chatwoot dưới dạng tin đi) và để đăng private note khi việc gửi thất bại vĩnh viễn. Tạo trong Chatwoot tại: **Profile Settings → Access Token**. |
| `CHATWOOT_ACCOUNT_ID` | Recommended | ID tài khoản Chatwoot (đi kèm với token ở trên). |
| `WEBHOOK_SECRET` | Optional | Secret được nhúng trong đường dẫn webhook của Chatwoot (`/webhooks/chatwoot/<secret>`). Tạo bằng `openssl rand -hex 24`. Để trống sẽ dùng đường dẫn không bảo vệ `/webhooks/chatwoot`. |
| `MEDIA_ARCHIVE_ROOT` | Optional (default `/archive`) | Thư mục gốc lưu trữ media bền vững. |
| `MEDIA_TOKEN_TTL_DAYS` | Optional (default `0`) | Thời gian sống (TTL) của link media tính theo ngày. `0` = không bao giờ hết hạn. |
| `CHATWOOT_MAX_ATTACHMENT_MB` | Optional (default `40`) | Giới hạn dung lượng tải lên Chatwoot. Media lớn hơn sẽ được lưu trữ và phục vụ qua link `/media`. |
| `ZALO_OA_APP_ID` | OA only | App id của Zalo OA (thông tin xác thực OAuth). |
| `ZALO_OA_APP_SECRET` | OA only | App secret của Zalo OA (thông tin xác thực OAuth). |
| `ZALO_OA_SECRET_KEY` | OA only | OA Secret Key dùng để xác minh chữ ký MAC của các webhook OA đến. **Khác với `ZALO_OA_APP_SECRET`.** |
| `ZALO_OA_OAUTH_REDIRECT` | OA only | URL callback OAuth, ví dụ: `https://your-bridge.example.com/oa/oauth/callback`. |

## Tạo secret

```bash
openssl rand -hex 32   # CREDENTIALS_KEY
openssl rand -hex 24   # WEBHOOK_SECRET
```

Xem [[Chatwoot-Setup-vi]], [[Zalo-Personal-Account-vi]], và [[Zalo-OA-Setup-vi]] để biết cách sử dụng các giá trị này.
