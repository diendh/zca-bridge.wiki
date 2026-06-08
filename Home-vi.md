🇬🇧 English: [[Home]]

# zca-bridge

`zca-bridge` là một sidecar tự host (self-hosted) giúp đồng bộ hai chiều các cuộc trò chuyện Zalo với [Chatwoot](https://www.chatwoot.com/). Nó hỗ trợ **tài khoản Zalo cá nhân** (thông qua thư viện không chính thức `zca-js` với đăng nhập QR) và **Zalo Official Account (OA)** (thông qua API REST chính thức của Zalo). Dự án được xây dựng trên nền tảng **Node 24 · TypeScript ESM · Fastify · PostgreSQL**.

## Các trang

- [[Installation-vi]] — yêu cầu tiên quyết và các phương thức chạy (Docker / Node)
- [[Configuration-vi]] — tài liệu tham khảo đầy đủ về biến môi trường
- [[Architecture-vi]] — luồng dữ liệu, độ tin cậy và bản đồ module
- [[Zalo-Personal-Account-vi]] — kết nối tài khoản cá nhân qua đăng nhập QR
- [[Zalo-OA-Setup-vi]] — kết nối Zalo Official Account qua API chính thức
- [[Chatwoot-Setup-vi]] — kết nối Chatwoot với bridge
- [[Troubleshooting-vi]] — Câu hỏi thường gặp và các cách khắc phục phổ biến

## Ảnh giao diện

Admin console tại `/admin/` dùng cho setup lần đầu, quản lý tài khoản, cấu hình, webhook URL và log.

| Setup lần đầu | Dashboard |
| --- | --- |
| <img src="images/admin-preview/first-run-setup.png" alt="Màn hình tạo tài khoản admin lần đầu" width="420"> | <img src="images/admin-preview/dashboard-desktop.png" alt="Dashboard quản lý tài khoản Zalo" width="420"> |

| Cấu hình | Logs | Mobile |
| --- | --- | --- |
| <img src="images/admin-preview/settings-desktop.png" alt="Màn hình cấu hình" width="300"> | <img src="images/admin-preview/logs-desktop.png" alt="Màn hình nhật ký" width="300"> | <img src="images/admin-preview/dashboard-mobile.png" alt="Dashboard mobile" width="180"> |

## ⚠️ Rủi ro

Tài khoản cá nhân sử dụng thư viện **không chính thức** `zca-js`. Vì nó tự động hóa một phiên người dùng thật, tài khoản **có thể bị hạn chế, khóa, hoặc cấm vĩnh viễn**. Hãy dùng **tài khoản phụ/tài khoản test**, đừng bao giờ dùng tài khoản quan trọng hay tài khoản chính cho công việc kinh doanh. **Official Account (OA)** sử dụng **API chính thức của Zalo** và **không thuộc** rủi ro này.

## Repository

Mã nguồn và tài liệu nằm tại [github.com/diendh/zca-bridge](https://github.com/diendh/zca-bridge):

- [README](https://github.com/diendh/zca-bridge#readme)
- [SECURITY.md](https://github.com/diendh/zca-bridge/blob/main/SECURITY.md)
- [ROADMAP.md](https://github.com/diendh/zca-bridge/blob/main/ROADMAP.md)
- [CONTRIBUTING.md](https://github.com/diendh/zca-bridge/blob/main/CONTRIBUTING.md)
