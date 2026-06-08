🇬🇧 English: [[Zalo-Personal-Account]]

# Kết nối tài khoản Zalo cá nhân

## ⚠️ Đọc phần này trước

`zca-js` là **không chính thức**. Nó tự động hóa một phiên người dùng Zalo thật, và do đó tài khoản **có thể bị hạn chế, khóa, hoặc cấm vĩnh viễn** bất cứ lúc nào. **Hãy dùng tài khoản phụ/tài khoản test** — **đừng bao giờ** dùng tài khoản quan trọng, tài khoản cá nhân chính, hay tài khoản chính cho công việc kinh doanh. Bạn **tự chịu rủi ro** khi làm điều này.

Nếu bạn cần một tích hợp an toàn không bị cấm, hãy dùng Official Account thay thế — xem [[Zalo-OA-Setup-vi]].

## Các bước

1. Mở admin dashboard tại:
   ```
   ${PUBLIC_BASE_URL}/admin/
   ```
   Đăng nhập bằng tài khoản admin đã tạo ở lần setup đầu tiên.
2. **Thêm một tài khoản cá nhân.**
3. **Kích hoạt đăng nhập QR.**
4. **Quét mã QR** bằng ứng dụng Zalo trên điện thoại để cấp quyền cho phiên.
5. Thông tin xác thực phiên được **mã hóa khi lưu trữ** bằng `CREDENTIALS_KEY` (AES-256-GCM).

<img src="images/admin-preview/dashboard-desktop.png" alt="Dashboard admin để thêm tài khoản Zalo" width="760">

## Tính năng (tài khoản cá nhân)

- Hai chiều **text, media, sticker, location**
- **Quote / reply**
- **Reaction**
- **Thu hồi tin nhắn (recall)**

Tiếp theo: kết nối Chatwoot nếu bạn chưa làm — xem [[Chatwoot-Setup-vi]].
