<div align="center">

<img src="front/mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="flutter-admin-go-movie Logo" />

# flutter-admin-go-movie

**Go バックエンド + React 管理画面 + Flutter モバイルアプリによるフルスタック動画配信プラットフォーム — HLS トランスコード、RBAC、弾幕、シリーズ、AI メタデータ、マルチ決済ゲートウェイ対応。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/flutter-admin-go-movie?color=007aff&label=Release)](https://github.com/wangchaozhi/flutter-admin-go-movie/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/flutter-admin-go-movie?style=flat&color=f59e0b)](https://github.com/wangchaozhi/flutter-admin-go-movie/stargazers)

[English](README.md) | [简体中文](README.zh-CN.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/flutter-admin-go-movie/releases/latest)

</div>

---

Go バックエンド、React 管理コンソール、Flutter モバイルアプリで構成されたフルスタック動画配信サンプルプロジェクトです。PostgreSQL（GORM）、MinIO、およびオプションの Redis を利用し、認証・RBAC・HLS 変換・弾幕・シリーズ管理・AI メタデータ補完・マルチ決済を統合しています。

## プロジェクト構成

```text
.
├── docker-compose.yml                 # PostgreSQL + MinIO ローカル開発環境
├── docs/                              # ドキュメント
├── backend/                           # Go バックエンドモジュール
│   ├── go.mod / go.sum                # 依存関係
│   ├── cmd/server/main.go             # サーバーエントリーポイント
│   └── internal/
│       ├── admin/                     # 管理画面 API
│       ├── auth/                      # 認証 API
│       ├── server/                    # ルーティング・CORS
│       └── store/                     # GORM・PostgreSQL・SQL マイグレーション
│           └── migrations/            # モジュール化 SQL マイグレーション
├── front/admin/                       # React + TypeScript + Vite 管理画面
└── front/mobile/                      # Flutter モバイルアプリ
```

## ドキュメント

- [プレーヤー・HLS パイプライン最適化記録](docs/player_optimization.md)

## 主な機能

- **管理画面 RBAC**：管理者・ロール・メニュー・ボタン権限を管理。サイドバーは `admin_menus` の階層・並び順・アイコンコードから動的レンダリングされます。
- **ダッシュボード**：動画・カテゴリー・ユーザー・注文の総数、ステータス分布、通貨別売上、直近 30 日の日別売上グラフ、人気動画ランキングを表示。
- **コンテンツ管理**：動画、カテゴリー、作品情報（出演者・監督・地域・公開年・言語・ジャンル）、トランスコードタスク・履歴、マルチ解像度 HLS アセットを管理。
- **シリーズ／エピソード管理**：ドラマ・アニメ・バラエティなどの複数話コンテンツに対応。`series` テーブルでグルーピングとメタ情報を管理し、各話は `videos` テーブル（`series_id`/`episode_number`）を再利用するため、HLS・VIP 試視聴・コメント・弾幕・再生位置同期が各話にそのまま適用されます。
- **AI メタデータ補完**：管理画面から DeepSeek / OpenAI 互換 API を呼び出してあらすじ・見どころ・タグを自動生成し、モバイル再生画面に表示。
- **アプリユーザー管理**：モバイルユーザーのプロフィール・ステータス・パスワードを管理。
- **決済管理**：VIP プラン、単品購入プラン、注文一覧（ユーザー名付き）、注文削除、**返金処理**（VIP 付与日数の回収と `refunded` 化）。
- **リアル決済連携**（ネイティブ HTTP 実装・サードパーティ SDK 不要）：ゲートウェイごとに 1 ファイル構成で `crypto.go` と冪等処理 `events.go` を共有し、`POST /api/webhooks/{provider}` へ統一ルーティング。
  - **Stripe**：Checkout Session + 返金（`Stripe-Signature` HMAC-SHA256 検証）。
  - **PayPal**：Orders v2 作成・キャプチャ・返金（`verify-webhook-signature` 検証）。
  - **WeChat Pay v3**：Native QR（`code_url`）+ 返金（RSA 署名・AES-256-GCM 復号）。
  - **Alipay**：`alipay.trade.precreate`（`qr_code`）+ `alipay.trade.refund`（RSA2 署名・公開鍵検証）。
  - `payment_events`（`UNIQUE(provider,event_id)`）+ `markOrderPaid` 行ロックで冪等性を保証。ローカル検証用の `mock` チャネルも利用可能。
- **モバイルアカウント**：セルフ新規登録（`POST /api/mobile/register`、IP レート制限付き）とログイン後パスワード変更（`PUT /api/mobile/password`）。
- **モバイルアプリ**：動画閲覧、検索（ローカル履歴付き）、再生、お気に入り、視聴履歴、個人設定、商品・注文管理。
- **コメント・評価**：1〜5 星評価とコメント投稿（1 ユーザー 1 動画につき 1 評価を部分一意インデックス＋upsert で保証、ユーザー単位レート制限 10 回/分）。管理画面から検索・削除可能（`comment:delete`）。
- **弾幕（タイムスタンプコメント）**：`time_ms` 連動の VOD 弾幕。スクロール／上部／下部の 3 モードと色指定に対応し、`Ticker` + `CustomPainter` で衝突回避レンダリング（20 件/分レート制限）。
  - **弾幕インタラクション**：任意の弾幕へのいいね（`♥N` 表示）と自分の弾幕削除に対応。流れる弾幕の直接タップ（命中時のみ一時停止して操作カードを表示、動画と他弾幕は再生継続）および弾幕リストパネルの 2 通りで操作可能。
- **監査ログ**：`/api/admin` 配下の全更新操作（POST/PUT/DELETE）を `audit_logs` へ非同期記録し、管理画面から検索・ページング閲覧可能。
- **データエクスポート**：注文一覧の CSV 出力（`GET /api/admin/orders?format=csv`、UTF-8 BOM 付き）。
- **ホームレコメンド**：`GET /api/home` で「人気／新着／VIP ピックアップ」を Redis 30 秒キャッシュ付きで返却。モバイルトークン付与時は「続きを見る」レール（視聴率 95% 未満）も返却。
- **VIP ライフサイクル**：`/api/mobile/profile` で `days_remaining` を返却（7 日以内で期限間近アラート）。`payment.StartOrderExpiryJanitor` が期限切れの未払い注文を自動キャンセルします。

## 必要環境

- Docker / Docker Compose
- Go 1.26+
- Node.js / npm
- Flutter SDK 3.10+

## PostgreSQL・MinIO の起動

```bash
docker compose up -d postgres minio
```

PostgreSQL デフォルト接続情報：

```text
host=localhost
port=5432
database=flutter_admin_go
user=admin_go
password=admin_go_password
```

`DATABASE_DSN` 環境変数で上書き可能：

```bash
cd backend
DATABASE_DSN="host=localhost port=5432 user=admin_go password=admin_go_password dbname=flutter_admin_go sslmode=disable TimeZone=Asia/Shanghai" go run ./cmd/server
```

MinIO デフォルト情報：

```text
API:     http://localhost:9000
Console: http://localhost:9001
user:    admin_go
password: admin_go_password
bucket:  admin-avatars
```

環境変数による上書き：`MINIO_ENDPOINT`、`MINIO_ACCESS_KEY`、`MINIO_SECRET_KEY`、`MINIO_USE_SSL`、`MINIO_AVATAR_BUCKET`。

## バックエンド起動

```bash
cd backend
go mod download
go run ./cmd/server
```

デフォルトアドレス：`http://localhost:8080`

設定ファイルは `backend/config/*.yml` にあり、`APP_ENV` で切り替えます：

```bash
APP_ENV=local go run ./cmd/server # デフォルト：ローカル PostgreSQL/Redis/MinIO
APP_ENV=dev go run ./cmd/server   # Docker Compose サービス名 postgres/redis/minio
APP_ENV=prod go run ./cmd/server  # 本番環境：環境変数で接続情報とシークレットを設定
```

トランスコードワーカーはデフォルトで `TRANSCODE_VIDEO_ENCODER=auto`（GPU 自動検出、未対応時は `libx264` フォールバック）。手動指定：`libx264`、`h264_nvenc`、`h264_qsv`、`h264_vaapi`、`h264_videotoolbox`、`h264_amf`。

初回起動時に `backend/internal/store/migrations/*.sql` とアバター用バケットが自動初期化されます。

ヘルスチェック：

```text
GET /api/health   # { status, dependencies: { database, object_store, redis } }
```

## オブザーバビリティ

`internal/server/middleware.go` により、全リクエストに `X-Request-ID` を付与し、パニックリカバリー（`500` 返却）および `log/slog` 構造化アクセスログを出力します（`local`/`dev` はカラーテキスト、`prod` は JSON、`LOG_LEVEL` で制御可能）。

## AI 動画メタデータ補完

```bash
AI_ENABLED=true
AI_PROVIDER=deepseek
AI_API_KEY="<your-api-key>"
AI_BASE_URL="https://api.deepseek.com"
AI_MODEL="deepseek-v4-flash"
AI_TIMEOUT_SECONDS=45
```

実際の API キーは `backend/config/*.yml` に書き込まず、環境変数またはデプロイ先の Secret を使用してください。

## 管理画面の起動

```bash
cd front/admin
npm install
npm run dev
```

デフォルトアカウント：

```text
admin / 123456
operator / 123456
```

バックエンド側で HTTP メソッド単位に検証されるボタン権限：

```text
user:create / user:edit / user:delete
role:create / role:edit / role:delete
menu:create / menu:edit / menu:delete
app_user:create / app_user:edit / app_user:delete
category:create / category:edit / category:delete
series:create / series:edit / series:delete
payment:product / payment:order / payment:refund
video:create / video:edit / video:delete
video:transcode-history
video:extract-history
```

## モバイルアプリの起動

```bash
cd front/mobile
flutter pub get
flutter run
```

デフォルトアカウント：`user / 123456`

## 認証・セキュリティ

- 管理画面（12 時間有効）・モバイル（30 日有効）ともに署名付き JWT（`Authorization: Bearer <token>`）を使用。
- パスワードは bcrypt でハッシュ化。本番環境では必ず `JWT_SECRET` と `HLS_SECRET` を設定してください。
- ログイン失敗レート制限（管理画面：5 分で 5 回、モバイル：5 分で 10 回超過で `429`）。Redis 利用時は共有カウンター、未接続時はプロセス内カウンターへ自動フォールバック。
- 本番環境では `CORS_ALLOWED_ORIGINS` または `config/prod.yml` で許可オリジンを設定してください。

## 決済ゲートウェイ環境変数

```text
# Stripe
STRIPE_SECRET_KEY / STRIPE_WEBHOOK_SECRET / STRIPE_SUCCESS_URL / STRIPE_CANCEL_URL
# PayPal
PAYPAL_CLIENT_ID / PAYPAL_CLIENT_SECRET / PAYPAL_WEBHOOK_ID / PAYPAL_BASE_URL
# WeChat Pay v3
WECHAT_APP_ID / WECHAT_MCH_ID / WECHAT_SERIAL_NO / WECHAT_API_V3_KEY(32 bytes) / WECHAT_PRIVATE_KEY / WECHAT_NOTIFY_URL
# Alipay (RSA2)
ALIPAY_APP_ID / ALIPAY_PRIVATE_KEY / ALIPAY_PUBLIC_KEY / ALIPAY_GATEWAY / ALIPAY_NOTIFY_URL
```

Webhook URL デフォルト：`<APP_PUBLIC_BASE_URL>/api/webhooks/{provider}`

## 主なバックエンド API

```text
# 認証・ヘルスチェック
POST   /api/admin/login
POST   /api/mobile/login
POST   /api/mobile/register
PUT    /api/mobile/password
GET    /api/health

# 管理画面（Admin JWT）
GET    /api/admin/stats
GET    /api/admin/profile | PUT /api/admin/profile/theme | POST /api/admin/profile/avatar
GET|POST /api/admin/{users|roles|menus|app-users|products|categories|series|videos}
PUT|DELETE /api/admin/{users|roles|menus|app-users|products|categories|series|videos}/{id}
GET    /api/admin/orders (?status=, ?format=csv) | DELETE /api/admin/orders/{id} | POST /api/admin/orders/{id}/refund
POST   /api/admin/videos/{id}/{upload|cover|ai-metadata|transcode}
GET    /api/admin/comments | DELETE /api/admin/comments/{id}
GET    /api/admin/audit-logs

# モバイル・公開 API
GET    /api/categories | /api/home | /api/series | /api/series/{id} | /api/products | /api/videos | /api/videos/{id}
GET    /api/videos/{id}/play | POST /api/videos/{id}/progress
GET|POST /api/videos/{id}/comments | DELETE /api/mobile/comments/{id}
GET|POST /api/videos/{id}/danmaku | DELETE /api/mobile/danmaku/{id} | POST /api/mobile/danmaku/{id}/like
GET    /api/hls/{...}/master.m3u8 | /api/hls/{...}/index.m3u8
POST   /api/webhooks/{provider}
```

共通レスポンス形式：

```json
{
  "code": 0,
  "msg": "ok",
  "data": {}
}
```

## よく使うコマンド

```bash
# PostgreSQL + MinIO
docker compose up -d postgres minio
docker compose logs -f postgres
docker compose logs -f minio

# バックエンド
cd backend
go run ./cmd/server
go test ./...

# 管理画面
cd front/admin
npm run dev
npm run build

# モバイルアプリ
cd front/mobile
flutter run
```
