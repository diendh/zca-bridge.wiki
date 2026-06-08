🇬🇧 English: [[Installation]]

# Cài đặt

## Yêu cầu tiên quyết

- **Một Chatwoot đang chạy do bạn quản lý.** Dự án này **không** đóng gói hay phân phối Chatwoot. Bạn phải có sẵn một instance Chatwoot mà bridge có thể kết nối tới.
- **Một cơ sở dữ liệu PostgreSQL riêng dành cho bridge**, tách biệt với cơ sở dữ liệu của chính Chatwoot. Bridge **tự động chạy migration khi khởi động**.
- **Docker** (khuyến nghị) hoặc **Node 24+**.

## Các phương thức chạy

### 1. Image dựng sẵn, một file (`docker-compose.full.yml`)

Cách nhanh nhất. Chỉ cần tải `docker-compose.full.yml` cùng với file env mẫu, sau đó cấu hình và khởi động. Cách này sẽ chạy bridge (image `ghcr.io/diendh/zca-bridge:latest`) cùng với Postgres riêng của nó.

```bash
# Download docker-compose.full.yml and .env.example into a directory, then:
cp .env.example .env
# edit .env and set the required values (see [[Configuration-vi]])
docker compose -f docker-compose.full.yml up -d
```

> **Lưu ý:** package trên `ghcr.io` phải ở chế độ public, hoặc bạn phải xác thực trước bằng `docker login ghcr.io`.

### 2. Build từ mã nguồn (`docker-compose.example.yml`)

Build image cục bộ từ repository.

```bash
cp .env.example .env
# edit .env (see [[Configuration-vi]])
docker compose -f docker-compose.example.yml up -d --build
```

### 3. Container đơn lẻ

Chỉ chạy container bridge dựa trên Postgres và Chatwoot mà bạn đã vận hành sẵn.

```bash
docker run --env-file .env -p 4000:4000 ghcr.io/diendh/zca-bridge:latest
```

> Yêu cầu một PostgreSQL và Chatwoot có thể kết nối tới được.

### 4. Trực tiếp (Node)

```bash
npm ci && npm run build && npm start
```

Cách này tự động chạy migration và lắng nghe trên `$PORT` (mặc định `4000`).

## Admin UI lần đầu

Mở `PUBLIC_BASE_URL/admin/` hoặc `http://localhost:4000/admin/` sau khi bridge chạy. Lần truy cập đầu
tiên dùng để tạo tài khoản admin; các lần sau sẽ vào dashboard quản lý tài khoản.

| Setup lần đầu | Dashboard tài khoản |
| --- | --- |
| <img src="images/admin-preview/first-run-setup.png" alt="Màn hình tạo tài khoản admin lần đầu" width="420"> | <img src="images/admin-preview/dashboard-desktop.png" alt="Dashboard tài khoản sau khi đăng nhập" width="420"> |

## Các bước tiếp theo

Sau khi cài đặt, tiếp tục với:

1. [[Chatwoot-Setup-vi]] — kết nối Chatwoot với bridge.
2. Sau đó kết nối một tài khoản Zalo: [[Zalo-Personal-Account-vi]] hoặc [[Zalo-OA-Setup-vi]].
