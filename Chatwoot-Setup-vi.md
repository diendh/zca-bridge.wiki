🇬🇧 English: [[Chatwoot-Setup]]

# Thiết lập Chatwoot

Kết nối instance Chatwoot của bạn với bridge.

## 1. Tạo một API channel inbox

Trong Chatwoot, tạo một **API channel inbox**. Đặt **webhook URL** của nó thành:

```
${PUBLIC_BASE_URL}/webhooks/chatwoot/<WEBHOOK_SECRET>
```

Nếu `WEBHOOK_SECRET` để trống, hãy dùng đường dẫn không bảo vệ thay thế:

```
${PUBLIC_BASE_URL}/webhooks/chatwoot
```

## 2. Tạo một Access Token

Trong Chatwoot, vào **Profile Settings → Access Token** và tạo một token. Sau đó đặt:

- `CHATWOOT_API_ACCESS_TOKEN` — giá trị token
- `CHATWOOT_ACCOUNT_ID` — ID tài khoản Chatwoot của bạn

Các giá trị này cho phép **bắt các tin nhắn agent tự gửi** (các tin nhắn mà agent gửi trực tiếp từ ứng dụng Zalo sẽ được import vào Chatwoot dưới dạng tin đi) và **đăng private note báo lỗi** khi việc gửi thất bại vĩnh viễn.

## 3. (Tùy chọn) Thêm dashboard của bridge như một Dashboard App

Thêm admin dashboard của bridge như một **Dashboard App** của Chatwoot với iframe URL:

```
${PUBLIC_BASE_URL}/admin/
```

Dashboard dùng tài khoản admin tạo ở lần setup đầu tiên, không dùng token trên URL.

<img src="images/admin-preview/settings-desktop.png" alt="Webhook URL trong màn hình cấu hình admin" width="760">

## Cách ánh xạ thread

Một thread Zalo ánh xạ tới một **conversation** trong Chatwoot cùng với một **contact** liên quan. Bridge duy trì một **`message_map`** để khi tin trả lời của agent đi vòng trở lại qua Zalo, nó được nhận diện và **không bị echo** thành một tin nhắn chiều vào trùng lặp.

Xem [[Configuration-vi]] để biết các biến được tham chiếu ở đây và [[Architecture-vi]] để biết toàn bộ luồng.
