🇬🇧 English: [[Zalo-OA-Setup]]

# Kết nối Zalo Official Account (OA)

Official Account sử dụng **API chính thức của Zalo**, vì vậy **không có rủi ro bị cấm** — khác với tài khoản cá nhân ([[Zalo-Personal-Account-vi]]).

## Yêu cầu tiên quyết

- Một **Zalo OA** và một **Zalo Developer app**.
- Thu thập các thông tin xác thực sau (đặt chúng trong [[Configuration-vi]]):
  - `ZALO_OA_APP_ID` và `ZALO_OA_APP_SECRET` — dùng cho OAuth.
  - `ZALO_OA_SECRET_KEY` — chính là **OA Secret Key**, dùng để xác minh **chữ ký MAC** của các webhook OA đến. Giá trị này **khác** với `ZALO_OA_APP_SECRET`.

## Cấu hình Zalo Developer console

Trong Zalo Developer console, hãy đặt:

- **OA webhook URL:**
  ```
  ${PUBLIC_BASE_URL}/webhooks/zalo-oa
  ```
- **OAuth redirect / callback** (phải khớp với `ZALO_OA_OAUTH_REDIRECT`):
  ```
  ${PUBLIC_BASE_URL}/oa/oauth/callback
  ```

## Kết nối OA

Kết nối OA từ **admin dashboard**. Nó khởi tạo OAuth tại `/admin/oa/connect` và quay về `/oa/oauth/callback`. Token được **lưu trữ và tự động làm mới**.

## Khả năng và ràng buộc

- **Cửa sổ tư vấn:** một OA chỉ có thể nhắn tin cho người dùng trong **cửa sổ tương tác được phép**. Ngoài cửa sổ đó, việc gửi tin bị ràng buộc bởi các quy tắc nhắn tin OA của Zalo.
- OA hỗ trợ **quote-reply dạng text**.

Tiếp theo: kết nối Chatwoot nếu bạn chưa làm — xem [[Chatwoot-Setup-vi]].
