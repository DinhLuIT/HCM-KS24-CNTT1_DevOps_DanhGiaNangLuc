# Bài làm DevOps – ShopLite

Họ tên:
Mã sinh viên:
Lớp:
Repository:

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [ ] 4.1.1 Git  - [ ] 4.1.2 Nginx  - [ ] 4.1.3 PostgreSQL
- [ ] 4.2.1 Dockerfile  - [ ] 4.2.2 docker-compose  - [ ] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up --build` lỗi không tìm thấy build context (`junior/docker-compose.yml`) | `api.build` ghi `./app` (tính từ `junior/`), trong khi thư mục source nằm ở `../app` | Đổi `build: ./app` thành `build: ../app` trong `junior/docker-compose.yml` | `docker compose -f junior/docker-compose.yml up -d --build` (build image `shoplite-csv-api` thành công) |
| 2 | `postgres` không khởi tạo được DB / `DB_PASSWORD` rỗng (`docker compose config`, log `postgres`) | Thiếu `junior/.env` nên `${DB_PASSWORD}` rỗng | Tạo `junior/.env` từ `junior/.env.example` (`cp junior/.env.example junior/.env`) | `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml up -d --build` |
| 3 | `api` không kết nối được tới `postgres` (`UnknownHostException: postgres` trong log `api`) | `postgres` chỉ ở network `data`, còn `api` chỉ ở network `backend` | Gắn `api` vào cả 2 network `data` và `backend` trong `junior/docker-compose.yml` | `curl -i -sS http://localhost:8090/actuator/health` (`db.status: "UP"`) |
| 4 | `api` bị `Connection refused` khi nối DB (`junior/docker-compose.yml` & log `api`) | `api` đặt `DB_PORT: "5433"` trong khi `postgres:16-alpine` lắng nghe ở cổng `5432` | Đổi `DB_PORT` của `api` từ `"5433"` thành `"5432"` | `curl -i -sS http://localhost:8090/actuator/health` (`db.status: "UP"`) và `curl -i -sS http://localhost:8090/api/products` (HTTP 200) |
| 5 | Truy cập `http://localhost:8090` bị lỗi kết nối (`junior/docker-compose.yml` & `junior/nginx/default.conf`) | `gateway` map `"8090:8080"` trong khi Nginx trong container `listen 80;` | Sửa port mapping của `gateway` thành `"8090:80"`, bổ sung `X-Forwarded-For` và `X-Forwarded-Proto` trong `junior/nginx/default.conf` | `curl -i -sS http://localhost:8090/api/products` (HTTP 200) và `curl -i -sS http://localhost:8090/actuator/health` (HTTP 200) |
| 6 | `api` crash/restart trên volume mới và `gateway` có thể lỗi upstream lúc start; thiếu cấu hình ổn định production | Thiếu `healthcheck` cho `postgres`/`api`, thiếu `depends_on` điều kiện `service_healthy`, thiếu `restart` policy và giới hạn RAM cho `api` | Thêm `healthcheck` cho `postgres` (`pg_isready`) và `api` (`curl -fsS http://localhost:8080/actuator/health`), `depends_on` `service_healthy`, `restart: unless-stopped` cho 3 service, và `deploy.resources.limits.memory: 512M` cho `api` | `docker compose -f junior/docker-compose.yml ps` (`postgres` & `api` đều `healthy`) và `docker inspect shoplite-csv-api-1 --format 'Health={{.State.Health.Status}} RestartCount={{.RestartCount}} RestartPolicy={{.HostConfig.RestartPolicy.Name}} Memory={{.HostConfig.Memory}}'` (`RestartCount=0`, `Memory=536870912`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai tên runner (`ubuntu-lastest`)**: Sửa thành `ubuntu-latest` (đồng bộ với `.github/workflows/ci.yml`).
2. **Thiếu `permissions` ghi package lên GHCR**: Bổ sung `permissions: contents: read, packages: write` để `GITHUB_TOKEN` có quyền đẩy image lên GitHub Container Registry.
3. **Thiếu `working-directory: ./app` ở bước chạy test**: Bổ sung `working-directory: ./app` và `./gradlew test --no-daemon` (kèm `cache: gradle` ở `actions/setup-java@v4`), đảm bảo chỉ build/push image sau khi test pass.
4. **Sai registry đăng nhập (`ghcr.com`)**: Sửa `registry: ghcr.com` thành `registry: ghcr.io` trong `docker/login-action@v3`.
5. **Sai đường dẫn `Dockerfile` (`file: Dockerfile`)**: Sửa thành `file: ./app/Dockerfile` (cùng `context: ./app`) và bổ sung `docker/setup-buildx-action@v3`.
6. **Quy tắc tên chữ thường của GHCR và thiếu tag `:latest`**: Thêm bước chuẩn hóa `github.repository_owner` sang chữ thường (`tr '[:upper:]' '[:lower:]'`) và gắn cả 2 tag `ghcr.io/<owner_lowercase>/shoplite-api:${{ github.ref_name }}` và `:latest`.
7. **Chưa truyền version lúc build image**: Thêm `ARG APP_VERSION=dev` và `ENV APP_VERSION=${APP_VERSION}` vào runtime stage của `app/Dockerfile`, đồng thời truyền `build-args: APP_VERSION=${{ github.ref_name }}` trong `release.yml` để `GET /api/version` trả đúng tên tag khi chạy độc lập với `SPRING_PROFILES_ACTIVE=local`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Kiểm tra các file trong `junior/` (`docker-compose.yml`, `nginx/default.conf`, `.env.example`), đối chiếu với `app/Dockerfile` và `app/src/main/resources/application.properties` để liệt kê lỗi cấu hình và lệnh tái hiện trước khi sửa. | Chỉ ra 6 lỗi trong `junior/`: (1) `build: ./app` sai đường dẫn tương đối (`../app`), (2) thiếu `.env`/`DB_PASSWORD`, (3) `api` (`backend`) và `postgres` (`data`) không chung network, (4) `DB_PORT: "5433"` sai so với cổng `5432` của Postgres, (5) `gateway` map `8090:8080` trong khi Nginx `listen 80`, (6) thiếu `healthcheck`/`depends_on` gây race condition khi khởi động; kèm các lệnh `docker compose` tái hiện lỗi. | Đã chạy tái hiện, xác nhận đúng các lỗi AI chỉ ra và chuyển sang bước yêu cầu sửa theo tiêu chuẩn production. |
| 2 | Sửa `junior/docker-compose.yml` và `junior/nginx/default.conf` (giữ 3 tên service, chạy sạch từ `cp junior/.env.example junior/.env && docker compose -f junior/docker-compose.yml up -d --build`, thêm `healthcheck` sau khi kiểm tra tool trong runtime image, chỉ `gateway` mở cổng `8090`, có `restart` policy và giới hạn RAM cho `api`), sau đó `down -v`, dựng lại và verify qua cổng `8090`. | Kiểm tra image `eclipse-temurin:17-jre-jammy` xác nhận có sẵn `/usr/bin/curl`; sửa `junior/docker-compose.yml` (`build: ../app`, `DB_PORT: "5432"`, nối `api` vào `data` & `backend`, `8090:80` cho `gateway`, `healthcheck` dùng `pg_isready` & `curl`, `depends_on: condition: service_healthy`, `restart: unless-stopped`, `memory: 512M` cho `api`), thêm header `X-Forwarded-For` / `X-Forwarded-Proto` vào `junior/nginx/default.conf`; `down -v` rồi dựng lại và kiểm chứng HTTP 200 `/api/products`, `UP` toàn phần và `db` ở `/actuator/health`. | Giữ toàn bộ chỉnh sửa đã được kiểm chứng chạy ổn định từ clean state (`RestartCount=0`, `postgres` và `api` đều `healthy`, `gateway` phản hồi HTTP 200 qua cổng `8090`). |
| 3 | Rà soát `.github/workflows/release.yml` đối chiếu `.github/workflows/ci.yml`, `app/Dockerfile` và `ProductController.java`; liệt kê lỗi, sửa `release.yml` và `app/Dockerfile` để build/push GHCR theo tag `deploy-*` (kèm `:latest`) và nhúng version lúc build; chạy test và kiểm chứng local `/api/version`. | Chỉ ra 7 lỗi trong `release.yml` và `app/Dockerfile` (`ubuntu-lastest`, thiếu `permissions`, thiếu `working-directory: ./app`, `ghcr.com`, `file: Dockerfile`, chưa lowercase `repository_owner` & thiếu `:latest`, chưa có `ARG`/`ENV APP_VERSION`); cập nhật `release.yml` và `app/Dockerfile`; chạy `./app/gradlew -p app test --rerun-tasks --no-daemon` pass và build/chạy thử Docker image với `APP_VERSION=deploy-1` xác nhận `/api/version` trả `{"version":"deploy-1"}`. | Giữ toàn bộ chỉnh sửa vì đã qua kiểm chứng test Java và Docker container local trước khi đẩy lên GitHub. |
| 4 | Kiểm tra `git status` và `.gitignore` để tránh lọt `junior/.env`, đảm bảo chỉ stage đúng các file cần thiết và hướng dẫn thứ tự lệnh git push `main` trước rồi gắn và push tag `deploy-1`. | Kiểm tra `git check-ignore -v` và `git status --ignored -s` xác nhận `.gitignore` (dòng `.env`) đã bỏ qua `junior/.env`, `.env`, `secrets.properties`; stage đúng 5 file (`.github/workflows/release.yml`, `app/Dockerfile`, `bai_lam.md`, `junior/docker-compose.yml`, `junior/nginx/default.conf`) và cung cấp thứ tự lệnh `git commit`, `git push origin main`, `git tag`, `git push origin deploy-1`. | Giữ nguyên `.gitignore` vì đã chặn đúng file nhạy cảm, kiểm tra lại `git status` và thực hiện tuần tự push `main` trước khi đẩy tag `deploy-1`. |
