# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | Web không khởi động; Compose báo dependency `api` không tồn tại và mount sai kiểu; proxy không tới được shop. | `web.depends_on` trỏ tới `api`; Nginx proxy tới cổng 8080 dù shop nghe cổng 9090; mount cả thư mục `nginx` vào đường dẫn tệp `default.conf`. | Đổi dependency sang `shop`, proxy tới `shop:9090`, mount `nginx/default.conf` vào đúng tệp và chờ shop healthy trước khi khởi động web. | `docker compose -f junior/docker-compose.yml config`; `docker compose -f junior/docker-compose.yml up -d --build`; `curl http://localhost:8085/api/products`. |
| 2 | Shop có thể lỗi kết nối DB lúc khởi động; health của shop/DB không được báo. | Database tạo DB `shop` nhưng app kết nối `shoplite`; `depends_on` chỉ chờ container chạy, không chờ PostgreSQL sẵn sàng; thiếu healthcheck. | Đồng nhất tên DB; thêm `pg_isready` cho DB, healthcheck actuator cho shop và `depends_on: service_healthy`. | `docker compose -f junior/docker-compose.yml up -d --build`; `docker compose -f junior/docker-compose.yml ps`; `curl http://localhost:8085/actuator/health`. |

### Pipeline phát hành (release.yml): lỗi đã sửa

Workflow cũ chạy khi phát hành GitHub Release, không phải khi push tag; chỉ build mà không push image, thiếu quyền `packages: write`, và gọi Gradle wrapper sai trên Linux. Đã chuyển sang trigger `phat-hanh-*`, chạy test, đăng nhập GHCR và bật push image. Tag `phat-hanh-1` trên commit main chạy xanh; pull image không đăng nhập thành công và container trả health `UP`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán Compose/Nginx bị hỏng và pipeline GHCR; sửa để hệ thống sẵn sàng thật trước khi phụ thuộc và healthcheck báo đúng. | Kiểm tra tên service/DB/port và kiểu mount đồng bộ, dùng healthcheck + `service_healthy`; đổi release sang tag trigger, cấp `packages: write`, bật push. | Giữ các đề xuất sau khi đối chiếu cấu hình: Gradle test/build thành công; DB/shop healthy; `/api/products` 200, actuator báo DB UP; Actions release xanh và image pull công khai thành công. |
