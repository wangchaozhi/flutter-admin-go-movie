<div align="center">

<img src="front/mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-admin-go-movie Logo" />

# flutter-admin-go-movie

**A full-stack video streaming platform with a Go backend, React admin console, and Flutter mobile app — HLS transcoding, RBAC, danmaku, series, AI metadata, and multi-gateway payments.**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-admin-go-movie?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-admin-go-movie/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-admin-go-movie?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-admin-go-movie/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/flutter-admin-go-movie/releases/latest)

</div>

---

A full-stack video streaming project featuring a Go backend, React admin dashboard, and Flutter mobile client. The backend provides authentication, user/role/menu/button-level RBAC, video & series management, HLS transcoding, danmaku, comments & ratings, AI metadata enrichment, and multi-gateway payments, backed by PostgreSQL (GORM), MinIO, and optional Redis.

## Project Structure

```text
.
├── docker-compose.yml                 # Local PostgreSQL + MinIO development environment
├── docs/                              # Project documentation
├── backend/                           # Go backend module
│   ├── go.mod / go.sum                # Go dependencies
│   ├── cmd/server/main.go             # Go server entry point
│   └── internal/
│       ├── admin/                     # Admin APIs
│       ├── auth/                      # Authentication APIs
│       ├── server/                    # Routing and CORS
│       └── store/                     # GORM, PostgreSQL, SQL migrations
│           └── migrations/            # Modular SQL migration files
├── front/admin/                       # React + TypeScript + Vite admin console
└── front/mobile/                      # Flutter mobile client
```

## Documentation

- [Player & HLS Pipeline Optimization Notes](docs/player_optimization.md)

## Feature Overview

- **Admin RBAC**: Admin user, role, menu, and button-level permission management. The sidebar menu dynamically renders based on `admin_menus` hierarchy, sort order, and icon codes.
- **Dashboard**: Default landing page after admin login showing totals for videos/categories/users/orders, status breakdowns, paid revenue by currency, 30-day daily revenue bar chart, and trending videos by views.
- **Content Management**: Manage videos, categories, structured film metadata (actors, directors, region, year, language, genres), transcoding tasks, transcode history, and multi-resolution HLS assets.
- **Series & Episodes**: Supports multi-episode content such as TV dramas, anime, and variety shows. Each episode is a video — the `series` table holds grouping and metadata while episodes reuse the `videos` table (with `series_id`/`episode_number`), so transcoding, HLS, VIP previews, comments, danmaku, and playback progress work automatically per episode. Admins can create series, upload covers, and assign unassigned videos as numbered episodes (`series:create/edit/delete`). The mobile home screen features a "Popular Series" horizontal rail, and episodic videos are hidden from the flat video list.
- **AI Metadata Enrichment**: Admins can call DeepSeek / OpenAI-compatible APIs to automatically generate video synopses, highlights, and tags; the mobile player page displays synopsis, highlights, tags, and structured film metadata.
- **App User Management**: Manage mobile user profiles, account status, and passwords.
- **Payment Management**: VIP membership plans, single-video packages, order listing (with app username), order deletion, and **order refunds** (reclaims granted VIP days and marks orders as `refunded`).
- **Real Payment Gateways** (modular, native HTTP, zero third-party SDKs): One file per gateway sharing `crypto.go` (RSA signing/verification, key parsing, AES-GCM decryption) and idempotent `events.go`. Webhooks are dispatched via `POST /api/webhooks/{provider}` (`webhookRegistry` in `payment/webhook.go`). Four gateways integrated:
  - **Stripe**: Checkout Session + refund; webhook verifies `Stripe-Signature` (HMAC-SHA256 + timestamp tolerance).
  - **PayPal**: Orders v2 create + capture + refund; webhook verifies via `verify-webhook-signature`.
  - **WeChat Pay v3**: Native QR (`code_url`) + refund; RSA-signed requests and AES-256-GCM authenticated callback decryption.
  - **Alipay**: `alipay.trade.precreate` (`qr_code`) + `alipay.trade.refund`; RSA2 signing and Alipay public-key webhook verification.
  - Idempotency enforced via `payment_events` (`UNIQUE(provider,event_id)`) + `markOrderPaid` row locks. A `mock` gateway remains available locally when credentials are not configured. Mobile VIP page supports Mock / Stripe / PayPal / WeChat / Alipay.
- **Mobile Account**: Self-service registration (`POST /api/mobile/register` with IP rate limiting and auto-login) and password change (`PUT /api/mobile/password` verifying current password; no email reset flow yet).
- **Mobile App**: Video browsing, search (with local search history), playback, favorites, watch history, personal settings, products, and orders.
- **Comments & Ratings**: Post comments and 1–5 star ratings on the mobile player page, view average ratings, and delete own comments; admins can search and delete comments (`comment:delete`). Each user keeps **one rating per video** (partial unique index `(video_id, user_id) WHERE rating > 0` + upsert). Rate-limited per user (default 10/min).
- **Danmaku (Timed Comments)**: VOD danmaku anchored to `time_ms`, supporting scrolling, top, and bottom modes plus custom colors. Rendered with `Ticker` + `CustomPainter` with pause freeze, seek realignment, and track collision avoidance. Rate-limited per user (default 20/min). Stored in `video_danmaku` indexed by `(video_id, time_ms)`.
  - **Danmaku Interaction**: Like any danmaku (`danmaku_likes` with `UNIQUE(danmaku_id,user_id)` + transactional `like_count`, displayed inline as `♥N`) and delete your own. Two entry points: (1) **Tap flying danmaku directly** — custom `hitTest` intercepts only on hit, freezing that danmaku and showing an action card while video and other danmaku keep playing; misses pass through to toggle player controls. (2) Player **Danmaku List** panel.
- **Audit Logging**: All admin write operations (`POST`/`PUT`/`DELETE` under `/api/admin`) are asynchronously logged to `audit_logs` (actor, method, path, status, IP, `request_id`), searchable and paginated in the Admin Audit Logs view.
- **Data Export**: Order list supports CSV export (`GET /api/admin/orders?format=csv` with UTF-8 BOM). Dashboard includes a 30-day daily paid revenue chart.
- **Video Search**: Filter by keyword (`q`, case-insensitive title match), `category_id`, and pagination across both admin and mobile APIs.
- **Home Recommendations**: `GET /api/home` aggregates "Trending / New Releases / VIP Picks" rails with 30s Redis caching; when authenticated with a mobile token, also returns a personalized "Continue Watching" rail (unfinished videos `< 95%` progress).
- **VIP Lifecycle**: `/api/mobile/profile` returns `days_remaining`; mobile VIP page shows expiry date, remaining days, and expiring-soon warnings (`<= 7` days). `payment.StartOrderExpiryJanitor` periodically cancels expired `pending`/`paying` orders. VIP expiration is evaluated in real time against `vip_until`.

## Prerequisites

- Docker / Docker Compose
- Go 1.26+
- Node.js & npm
- Flutter SDK 3.10+

## Start PostgreSQL & MinIO

```bash
docker compose up -d postgres minio
```

Default PostgreSQL connection:

```text
host=localhost
port=5432
database=flutter_admin_go
user=admin_go
password=admin_go_password
```

Override with `DATABASE_DSN` if needed:

```bash
cd backend
DATABASE_DSN="host=localhost port=5432 user=admin_go password=admin_go_password dbname=flutter_admin_go sslmode=disable TimeZone=Asia/Shanghai" go run ./cmd/server
```

Default MinIO settings:

```text
API:     http://localhost:9000
Console: http://localhost:9001
user:    admin_go
password: admin_go_password
bucket:  admin-avatars
```

Override via environment variables:

```text
MINIO_ENDPOINT
MINIO_ACCESS_KEY
MINIO_SECRET_KEY
MINIO_USE_SSL
MINIO_AVATAR_BUCKET
```

## Start the Backend

```bash
cd backend
go mod download
go run ./cmd/server
```

Default address: `http://localhost:8080`.

Config files live in `backend/config/*.yml` and are loaded in `backend/internal/config`. Select environment via `APP_ENV`:

```bash
APP_ENV=local go run ./cmd/server # Default: local PostgreSQL/Redis/MinIO
APP_ENV=dev go run ./cmd/server   # Docker Compose service names postgres/redis/minio
APP_ENV=prod go run ./cmd/server  # Production: supply connections & secrets via env vars
```

Environment overrides include `HTTP_ADDR`, `DATABASE_DSN`, `REDIS_ADDR`, `MINIO_ENDPOINT`, `JWT_SECRET`, and `HLS_SECRET`.
The transcode worker defaults to `TRANSCODE_VIDEO_ENCODER=auto`, probing available GPU encoders and falling back to `libx264`. Set `TRANSCODE_VIDEO_ENCODER=libx264` to force CPU, or choose `h264_nvenc`, `h264_qsv`, `h264_vaapi`, `h264_videotoolbox`, or `h264_amf`.

On first startup, `backend/internal/store/migrations/*.sql` runs automatically (tracked in `schema_migrations`), and the avatar bucket is created automatically.

Health check probes PostgreSQL, MinIO, and optional Redis, returning `503` if any required dependency is unavailable:

```text
GET /api/health   # Returns { status, dependencies: { database, object_store, redis } }
```

## Observability

Outer middleware (`internal/server/middleware.go`):
- Generates a `request_id` per request, returned in `X-Request-ID` and stored in context (`server.RequestID(ctx)`).
- Recovers from panics, returning `500` and logging an `error` entry.
- Emits structured `log/slog` access logs (method, path, status, bytes, ip, duration): `4xx` as `warn`, `5xx` as `error`, `/api/health` as `debug`.

Log format switches by environment: colored text to stderr in `local`/`dev`, JSON to stdout in `prod`. Override level with `LOG_LEVEL=debug|info|warn|error`.

## AI Video Metadata Enrichment

The admin video list and edit panel provide an **AI Complete** button to generate and cache playback metadata in `video_ai_metadata`:
- `synopsis`: main summary (also backfills `videos.description` if empty).
- `highlights`: key highlights list.
- `tags`: playback page tags.

Structured video metadata stored in `videos`:

```text
actors        # Actors (JSON array)
directors     # Directors (JSON array)
genres        # Genres (JSON array)
region        # Region
release_year  # Release year
language      # Language
```

OpenAI-compatible Chat Completions configuration (defaults to DeepSeek):

```bash
AI_ENABLED=true
AI_PROVIDER=deepseek
AI_API_KEY="<your-api-key>"
AI_BASE_URL="https://api.deepseek.com"
AI_MODEL="deepseek-v4-flash"
AI_TIMEOUT_SECONDS=45
```

Never commit real API keys to `backend/config/*.yml`; use environment variables or deployment secrets. The prompt instructs the model to rely strictly on existing metadata and avoid fabricating missing fields.

## Start the Admin Console

```bash
cd front/admin
npm install
npm run dev
```

Default admin accounts:

```text
admin / 123456
operator / 123456
```

`admin` has full menu and button permissions. Backend-enforced permissions include:

```text
user:create / user:edit / user:delete
role:create / role:edit / role:delete
menu:create / menu:edit / menu:delete
app_user:create / app_user:edit / app_user:delete
category:create / category:edit / category:delete
series:create / series:edit / series:delete
payment:product / payment:order / payment:refund
video:create / video:edit / video:delete
video:transcode-history    # Delete transcode history
video:extract-history      # Delete extract history
```

Permissions are enforced per HTTP method on the backend (`requirePerm` in `internal/server/router.go` and `admin.EnsurePermission`), returning `403` on unauthorized writes. `GET` read endpoints are open to authenticated admins.

## Start the Mobile App

```bash
cd front/mobile
flutter pub get
flutter run
```

Default mobile account:

```text
user / 123456
```

## Authentication & Security

- Both admin and mobile logins return **signed JWTs** passed via `Authorization: Bearer <token>` (admin TTL: 12h, mobile TTL: 30d).
- Passwords are hashed with **bcrypt** (migration `012_hash_passwords.sql` hashes seeded passwords).
- Always configure `JWT_SECRET` and `HLS_SECRET` in production.
- Login endpoints enforce **IP-based failure rate limiting** (admin: 5 failures/5 min, mobile: 10 failures/5 min → `429` with `Retry-After`). Uses shared Redis counters when available and falls back to in-process memory automatically.
- CORS defaults to `["*"]` in `local`/`dev`; configure `allowed_origins` in `config/prod.yml` or `CORS_ALLOWED_ORIGINS` (comma-separated) in production.

## Payment Gateway Configuration

Supply credentials via environment variables (never commit secrets to `config/*.yml`):

```text
# Stripe
STRIPE_SECRET_KEY / STRIPE_WEBHOOK_SECRET / STRIPE_SUCCESS_URL / STRIPE_CANCEL_URL
# PayPal
PAYPAL_CLIENT_ID / PAYPAL_CLIENT_SECRET / PAYPAL_WEBHOOK_ID / PAYPAL_BASE_URL
# WeChat Pay v3 (PEM private key supports \n escapes or file content)
WECHAT_APP_ID / WECHAT_MCH_ID / WECHAT_SERIAL_NO / WECHAT_API_V3_KEY(32 bytes) / WECHAT_PRIVATE_KEY / WECHAT_NOTIFY_URL
# Alipay (RSA2)
ALIPAY_APP_ID / ALIPAY_PRIVATE_KEY / ALIPAY_PUBLIC_KEY / ALIPAY_GATEWAY / ALIPAY_NOTIFY_URL
```

Default webhook URL: `<APP_PUBLIC_BASE_URL>/api/webhooks/{provider}` (WeChat/Alipay can override via `*_NOTIFY_URL`).

## Backend API Endpoints

Authentication:

```text
POST   /api/admin/login                 # Admin login (returns JWT)
POST   /api/mobile/login                # Mobile login (returns JWT)
POST   /api/mobile/register             # Mobile self-registration (IP rate-limited)
PUT    /api/mobile/password             # Mobile password change (Mobile JWT)
GET    /api/health                      # Health check (DB/MinIO/Redis)
```

Admin — Dashboard (Admin JWT):

```text
GET    /api/admin/stats                 # Counts, paid revenue, trending videos
```

Admin — Profile (Admin JWT):

```text
GET    /api/admin/profile
PUT    /api/admin/profile/theme
POST   /api/admin/profile/avatar
GET    /api/admin/profile/assets/{avatar|thumbnail}
```

Admin — RBAC (button-permission enforced):

```text
GET|POST          /api/admin/users
PUT|DELETE        /api/admin/users/{id}
GET|POST          /api/admin/roles
PUT|DELETE        /api/admin/roles/{id}
GET|POST          /api/admin/menus
PUT|DELETE        /api/admin/menus/{id}
```

Admin — Business Management (Admin JWT):

```text
GET|POST          /api/admin/app-users
PUT|DELETE        /api/admin/app-users/{id}
GET|POST          /api/admin/products
PUT|DELETE        /api/admin/products/{id}
GET               /api/admin/orders               # ?status= filter, ?format=csv export
DELETE            /api/admin/orders/{id}
POST              /api/admin/orders/{id}/refund   # Refund (requires payment:refund)
GET|POST          /api/admin/videos
GET|PUT|DELETE    /api/admin/videos/{id}
POST              /api/admin/videos/{id}/upload
POST              /api/admin/videos/{id}/cover
POST              /api/admin/videos/{id}/ai-metadata
GET|POST          /api/admin/videos/{id}/transcode
GET               /api/admin/videos/{id}/tasks
DELETE            /api/admin/videos/{id}/tasks/{quality}
GET               /api/admin/video/transcode-tasks
DELETE            /api/admin/video/transcode-tasks/{id}
GET|POST          /api/admin/categories
PUT|DELETE        /api/admin/categories/{id}
GET|POST          /api/admin/series                # List / create (series:create)
GET|PUT|DELETE    /api/admin/series/{id}           # Detail / edit / delete (series:edit / series:delete)
POST              /api/admin/series/{id}/cover     # Upload cover (series:edit)
GET|POST          /api/admin/series/{id}/episodes  # List / bind episode (series:edit)
DELETE            /api/admin/series/{id}/episodes/{videoId}  # Unbind episode (series:edit)
GET               /api/admin/comments              # Comment moderation (supports q)
DELETE            /api/admin/comments/{id}         # Delete comment (comment:delete)
GET               /api/admin/audit-logs            # Audit logs (supports q + pagination)
```

Mobile (Mobile JWT):

```text
GET               /api/mobile/profile
GET|POST          /api/mobile/watch-history
GET|POST          /api/mobile/favorites
DELETE            /api/mobile/favorites/{videoId}
GET|PUT           /api/mobile/settings
```

App Public / Playback:

```text
GET    /api/categories
GET    /api/home                            # Home rails: Trending / New / VIP Picks
GET    /api/series                          # Published series list
GET    /api/series/{id}                     # Series detail + ready episodes
GET    /api/series/{id}/cover               # Series cover
GET    /api/products
POST   /api/orders
GET    /api/orders/{orderNo}
GET    /api/videos
GET    /api/videos/{id}
GET    /api/videos/{id}/play
GET    /api/videos/{id}/cover
POST   /api/videos/{id}/progress
GET    /api/videos/{id}/comments            # Comments + rating summary
POST   /api/videos/{id}/comments            # Post comment/rating (Mobile JWT)
DELETE /api/mobile/comments/{id}            # Delete own comment (Mobile JWT)
GET    /api/videos/{id}/danmaku             # Danmaku list sorted by time_ms
POST   /api/videos/{id}/danmaku             # Send danmaku (Mobile JWT, rate-limited)
DELETE /api/mobile/danmaku/{id}             # Delete own danmaku (Mobile JWT)
POST   /api/mobile/danmaku/{id}/like        # Toggle like on danmaku (Mobile JWT)
GET    /api/hls/{...}/master.m3u8
GET    /api/hls/{...}/index.m3u8
POST   /api/webhooks/{provider}             # Unified webhook: stripe|paypal|wechat|alipay
```

Standard response format:

```json
{
  "code": 0,
  "msg": "ok",
  "data": {}
}
```

## Common Commands

```bash
# PostgreSQL + MinIO
docker compose up -d postgres minio
docker compose logs -f postgres
docker compose logs -f minio

# Backend
cd backend
go run ./cmd/server
go test ./...

# Admin Console
cd front/admin
npm run dev
npm run build

# Mobile App
cd front/mobile
flutter run
```
