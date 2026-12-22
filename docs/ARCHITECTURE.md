# Architecture - Studio Book .NET + Next.js

Studio Book .NET + Next.js のアーキテクチャ資料です。本アプリは、**スタジオの時間貸しを具体例とした施設・時間枠予約管理システム**です。

本アプリは、**Next.js フロントエンド** と **ASP.NET Core Web API バックエンド** を分離した構成で実装しています。  
一般ユーザー、スタジオ提供者、管理者の3ロールを対象に、スタジオ検索、予約、決済、レビュー、売上管理、監査ログ、AI検索などを扱います。

---

## 目次

- [対象業務と適用範囲](#対象業務と適用範囲)
- [全体構成](#全体構成)
- [システム構成図](#システム構成図)
- [アプリケーション構成](#アプリケーション構成)
- [バックエンド構成](#バックエンド構成)
- [フロントエンド構成](#フロントエンド構成)
- [データベース設計](#データベース設計)
- [予約・決済フロー](#予約決済フロー)
- [ロール別画面遷移](#ロール別画面遷移)
- [認証・認可](#認証認可)
- [AI機能](#ai機能)
- [ログ設計](#ログ設計)
- [CI/CD・デプロイ構成](#cicdデプロイ構成)
- [設計上のポイント](#設計上のポイント)

---

## 対象業務と適用範囲

予約対象施設、利用者、利用日時、空き状況、予約状態、料金を紐づける「施設・時間枠予約管理」を業務モデルとします。現行実装では、`Rooms` をスタジオ情報、`BusinessHours` / `Closures` を利用可能な日時条件、`Reservations` を予約時間枠・状態、`PriceRules` / `ReservationChargeItems` を料金ルール・明細として扱います。

会議室・レンタルスペース等へもこの業務モデルを応用できる余地はありますが、**現行アプリが汎用施設予約機能を備えていることを意味しません**。施設属性・検索・料金・権限などの調整が必要です。アプリケーション名、画面表示、API、DBのスタジオ関連名称は現行仕様として維持します。

---

## 全体構成

Studio Book は、以下のような分離構成です。

```
[Browser]
   |
   v
[Next.js Frontend]
   |
   | HTTPS / JSON API
   v
[ASP.NET Core Web API]
   |
   v
[Service Layer]
   |
   v
[Entity Framework Core]
   |
   v
[MySQL]
```

外部サービスとして、Stripe、OpenAI API、Mailtrap を利用します。

```
[ASP.NET Core Web API]
   ├─ Stripe Checkout / Webhook
   ├─ OpenAI API
   └─ Mailtrap
```

---

## システム構成図

フロントエンドは Vercel、バックエンドとMySQLは ConoHa VPS に配置します。利用者のブラウザはVercelから画面を取得し、公開APIへHTTPSでアクセスします。

[システム構成図（Mermaid）](diagrams/system-architecture.md)

| 項目 | 内容 |
|---|---|
| Frontend | Next.js / React / TypeScript |
| Frontend Hosting | Vercel |
| Backend | ASP.NET Core Web API / C# / .NET 10 |
| Backend Hosting | ConoHa VPS / Ubuntu / Docker Compose |
| Reverse Proxy | 共有Nginx / Let's Encrypt / Certbot |
| Database | MySQL 8.4（専用Dockerネットワーク・永続ボリューム） |
| ORM | Entity Framework Core 9.0.x（MySQL Provider：Pomelo 9.0.0） |
| Payment | Stripe Checkout / Webhook（テストモード） |
| AI | OpenAI API |
| Mail | Mailtrap Sandbox |
| CI | GitHub Actions（ビルド・テスト） |

NginxからAPIへは共有Dockerネットワーク経由で通信する。DBの3306番はインターネットへ公開せず、VPSループバックの13308番でSSHトンネル経由の管理接続に限定する。ASP.NET Coreは信頼するNginxからの `X-Forwarded-For` / `X-Forwarded-Proto` を反映する。

---

## ローカルDocker構成

ローカル開発環境では、ASP.NET Core Web APIとMySQLをDocker Composeで起動します。
Next.jsフロントエンドは、ホストOS上で起動します。

```text
[Next.js Frontend]
http://localhost:3000
        |
        | HTTP / JSON
        v
[studio-book-api]
ASP.NET Core Web API
Docker / localhost:5000
        |
        | Server=mysql;Port=3306
        v
[studio-book-mysql]
MySQL 8.4 / Docker
```

| サービス        | コンテナ名               | 公開先                     |
| ----------- | ------------------- | ----------------------- |
| Backend API | `studio-book-api`   | `http://localhost:5000` |
| MySQL       | `studio-book-mysql` | `localhost:3306`        |

APIコンテナからMySQLへ接続する際は、`localhost` ではなくDocker Composeのサービス名 `mysql` を使用します。

MySQLのヘルスチェック完了後にAPIを起動し、API起動時には設定に応じてEF Core Migrationとデモデータ投入を実行します。

---

## アプリケーション構成

本アプリは、フロントエンドとバックエンドを明確に分離しています。

```text
studio-book-dotnet-next
├─ .dockerignore
├─ docker-compose.yml
│
├─ Backend
│  ├─ Studiobook_backend.Domain          # Domain層（依存なし）
│  │  └─ Entities
│  │
│  ├─ Studiobook_backend.Application     # Application層（→ Domain）
│  │  ├─ Dtos
│  │  ├─ Interfaces
│  │  ├─ Services
│  │  └─ Settings
│  │
│  ├─ Studiobook_backend.Infrastructure  # Infrastructure層（→ Application）
│  │  ├─ Persistence                     # AppDbContext
│  │  ├─ Migrations
│  │  ├─ Seeders
│  │  ├─ Services                        # Email / JWT / OpenAI / Stripe
│  │  └─ Reports                         # CSV / PDF出力
│  │
│  ├─ Studiobook_backend                 # Api層（→ Application / Infrastructure）
│  │  ├─ Controllers
│  │  ├─ Fonts
│  │  ├─ Dockerfile
│  │  ├─ Program.cs
│  │  ├─ appsettings.json
│  │  └─ Procfile
│  │
│  └─ Studiobook_backend.Tests
│     ├─ Controllers
│     ├─ Services
│     └─ Helpers
│
└─ Frontend
   ├─ public
   └─ src
      ├─ app
      ├─ components
      └─ lib
```

---

## バックエンド構成

バックエンドは ASP.NET Core Web API で構築しています。ソリューションは **Domain / Application / Infrastructure / Api（`Studiobook_backend`）の4層＋テスト（`Studiobook_backend.Tests`）の5プロジェクト構成**です。

### レイヤー構成

```
Studiobook_backend (Api)
  │  Controller / Program.cs（認証・認可・CORS・レート制限）
  ├──────────────┐
  ▼              ▼
Studiobook_backend.Application   ◀──  Studiobook_backend.Infrastructure
  │  Service（ユースケース）/ DTO       AppDbContext・Migration・Seeder
  │  Interface（IAppDbContext 等）      Email / JWT / PasswordHasher
  ▼                                     OpenAI / Stripe クライアント
Studiobook_backend.Domain                        │
     Entity                                      ▼
                                              MySQL / 外部API
```

依存の向きは **Api → Application → Domain** と **Infrastructure → Application**（Infrastructure が Application のインターフェースを実装）です。Application 層は DB や外部 API の具体的な実装を知らず、`IAppDbContext` / `IStripeCheckoutService` / `IOpenAiRoomSearchClient` などの抽象を介して利用します。

| プロジェクト | 依存先 | 主な内容 |
|---|---|---|
| `Studiobook_backend.Domain` | なし | Entity |
| `Studiobook_backend.Application` | Domain | Service（業務ロジック）、DTO、Interface、Settings、`AddApplication()` |
| `Studiobook_backend.Infrastructure` | Application | `AppDbContext`、Migrations、Seeders、外部サービス実装、CSV / PDF 帳票出力、`AddInfrastructure()` |
| `Studiobook_backend`（Api） | Application / Infrastructure | Controller、Program.cs、appsettings、Dockerfile |
| `Studiobook_backend.Tests` | 全プロジェクト | Controller / Service の単体テスト |

### 各層の責務

| 層 | 主な責務 |
|---|---|
| Api（Controller） | APIエンドポイント、認証・認可、HTTPレスポンス変換 |
| Application（Service） | 業務ロジック、予約処理、料金計算、売上集計、AI連携、ログ記録 |
| Application（DTO） | APIの入出力モデル |
| Application（Interface） | 永続化・外部サービスの抽象 |
| Domain（Entity） | 業務データ / DB永続化モデル |
| Infrastructure（DbContext） | EF Core によるDB操作（`IAppDbContext` の実装） |
| Infrastructure（Migration） | DBスキーマ管理 |
| Infrastructure（外部サービス） | メール送信、JWT発行、パスワードハッシュ、OpenAI、Stripe |
| Infrastructure（帳票） | 売上 CSV・請求書 PDF（QuestPDF）の出力 |
| Tests | Controller / Service の単体テスト |

### 主なバックエンド機能

- 認証 / 会員登録 / メール認証
- JWT Bearer 認証（`Authorization` ヘッダーで送信。Cookie は使用しない）
- ロール別認可
- スタジオ検索
- 予約確認
- Stripe Checkout セッション作成
- Stripe Webhook 受信
- 予約確定処理
- レビュー投稿
- ホスト向け予約・売上・レビュー管理
- 管理者向けユーザー・スタジオ・予約・ログ管理
- AI自然文検索
- AIレビュー補助
- 監査ログ
- AI検索ログ
- CSV / PDF 出力

---

## フロントエンド構成

フロントエンドは Next.js App Router で構築しています。

### 主な構成

| ディレクトリ | 役割 |
|---|---|
| src/app | ページ・ルーティング |
| src/components | 共通コンポーネント |
| src/lib | API通信などの共通処理 |
| public/images | 共通画像 |
| public/storage | スタジオ画像 |

### 主な画面

| 区分 | 画面 |
|---|---|
| 共通 | トップ、ログイン、会員登録、パスワード再設定、規約、プライバシーポリシー |
| 一般ユーザー | スタジオ一覧、スタジオ詳細、AI検索、予約入力、予約確認、予約履歴、レビュー投稿 |
| ホスト | ホストトップ、スタジオ管理、営業時間設定、休館日設定、料金ルール設定、予約管理、売上管理、レビュー管理 |
| 管理者 | 管理者トップ、データ一覧、ユーザー管理、スタジオ管理、予約管理、設定管理、監査ログ、AI検索ログ |

---

## データベース設計

本アプリでは、ユーザー、ロール、スタジオ、営業時間、休館日、料金ルール、予約、料金明細、レビュー、ログを中心にテーブルを構成しています。

### ER図

[ER図（Mermaid）](diagrams/erd.md)

### 主なテーブル

| テーブル | 概要 |
|---|---|
| Users | ユーザー情報 |
| Roles | ロール情報 |
| UserRoles | ユーザーとロールの中間テーブル |
| Rooms | スタジオ情報 |
| BusinessHours | 曜日別営業時間 |
| Closures | 休館日 |
| PriceRules | 料金ルール |
| Reservations | 予約情報 |
| ReservationChargeItems | 予約料金明細 |
| Reviews | レビュー |
| VerificationTokens | メール認証トークン |
| PasswordResetTokens | パスワード再設定トークン |
| AppSettings | システム設定 |
| AuditLogs | 監査ログ |
| AiSearchLogs | AI検索ログ |

### 設計上のポイント

- `Users` と `Roles` は `UserRoles` を介して多対多で管理
- `Rooms` はホストユーザーに紐づく
- `BusinessHours`、`Closures`、`PriceRules` はスタジオ単位で管理
- `Reservations` は利用者、スタジオ、利用時間、決済情報、ステータスを保持
- `ReservationChargeItems` に料金明細を保存し、後から売上内訳を確認可能
- `Reviews` はスタジオとユーザーに紐づく
- `AuditLogs` に管理操作などの重要イベントを記録
- `AiSearchLogs` にAI検索の利用履歴を記録

---

## 予約・決済フロー

予約は、スタジオ詳細画面から予約入力、予約確認、Stripe Checkout、Webhookによる予約確定という流れで処理します。

[予約・決済フロー（Mermaid）](diagrams/booking-payment-flow.md)

### 処理の流れ

```
スタジオ詳細
  ↓
予約入力
  ↓
予約内容確認・料金計算
  ↓
Stripe Checkout Session 作成
  ↓
Stripe 決済
  ↓
Stripe Webhook 受信
  ↓
予約確定
  ↓
予約一覧へ反映
```

### 予約確認

予約確認では、主に以下を確認します。

- 営業時間内か
- 休館日に該当しないか
- 既存予約と重複しないか
- 利用時間に応じた料金が計算できるか
- 税率・プラットフォーム手数料を反映できるか

### 決済確定

決済完了は、画面遷移だけに依存せず、Stripe Webhook を前提として処理します。

主な処理は以下です。

- Stripe Checkout Session の作成
- 予約条件・料金情報をPaymentIntentのmetadataに設定（この時点では予約未登録）
- `checkout.session.completed` の受信
- Session ID / PaymentIntent ID の確認
- 予約可否・金額を再検証し、予約・料金明細を登録（paid）。重複等で登録できない場合は返金
- 予約一覧への反映

---

## ロール別画面遷移

本アプリは、一般ユーザー、ホスト、管理者の3ロールごとに画面導線を分けています。

### 一般ユーザー

一般ユーザーは、スタジオ検索、AI検索、スタジオ詳細、予約、決済、予約履歴、レビュー投稿を行います。

![一般ユーザー 画面遷移](diagrams/state-transition-user.drawio.png)

```
トップページ
  ↓
スタジオ一覧
  ↓
スタジオ詳細
  ↓
予約入力
  ↓
予約内容確認
  ↓
Stripe決済
  ↓
予約一覧 / 履歴
```

### スタジオ提供者

スタジオ提供者は、自分のスタジオ、営業時間、休館日、料金ルール、予約、レビュー、売上を管理します。

![スタジオ提供者 画面遷移](diagrams/state-transition-host.drawio.png)

```
ホストトップ
  ↓
スタジオ一覧
  ├─ スタジオ詳細
  ├─ 営業時間設定
  ├─ 休館日設定
  └─ 料金ルール設定

ホストトップ
  ├─ 予約一覧
  ├─ レビュー一覧
  ├─ 売上一覧
  └─ 統計一覧
```

### 管理者

管理者は、全体データ、ユーザー、スタジオ、予約、設定、ログを管理します。

![管理者 画面遷移](diagrams/state-transition-admin.drawio.png)

```
管理者トップ
  ├─ データ一覧
  ├─ 予約一覧
  ├─ ユーザー一覧
  ├─ スタジオ一覧
  ├─ ログ一覧
  ├─ AI検索ログ一覧
  └─ 管理設定
```

---

## 認証・認可

[認証・認可フロー（Mermaid）](diagrams/auth-flow.md)

ログイン成功時に API が JWT を返し、フロントエンドはブラウザの localStorage に保存します。以降の API リクエストでは `Authorization: Bearer <token>` ヘッダーで JWT を送信します（Cookie は使用しません）。

### 主なロール

| ロール | 説明 |
|---|---|
| GeneralUser | 一般ユーザー |
| Host | スタジオ提供者 |
| Admin | 管理者 |

### 認可方針

| 区分 | 方針 |
|---|---|
| 一般ユーザー | 自分の予約・会員情報のみ操作可能 |
| ホスト | `Host` ロールが必要。自分が所有するスタジオのみ操作可能 |
| 管理者 | `Admin` ロールが必要。全体管理画面・管理APIにアクセス可能 |

### 所有者チェック

ホスト系APIでは、ロールだけでなく、対象スタジオの所有者チェックを行います。

```
ログインユーザーID
  ↓
対象スタジオの UserId と照合
  ↓
一致する場合のみ操作を許可
```

---

## AI機能

AI機能として、自然文スタジオ検索とレビュー文補助を実装しています。

### AI自然文スタジオ検索

ユーザーが自然文で希望条件を入力すると、OpenAI API を用いて条件を解釈し、条件に近いスタジオを表示します。

**入力例:**

```
落ち着いた雰囲気で、夜に使える撮影向けのスタジオを探したい
```

AIが解釈する主な条件:

- 用途
- 雰囲気
- エリア
- 予算
- 人数
- 時間帯
- キーワード

### AIレビュー文補助

レビュー投稿時に、ユーザーが入力した感想文を自然なレビュー文に整えます。  
生成結果はそのまま投稿されるのではなく、ユーザーが確認・修正してから投稿します。

### レート制限

AI検索APIには、連続実行を抑制するために `RateLimiter` を設定しています。

---

## ログ設計

本アプリでは、管理操作やAI利用履歴をログとして保存します。

### 監査ログ

`AuditLogs` に管理操作や重要イベントを記録します。

**主な記録対象:**

- ログイン
- 管理者操作
- 予約操作
- 設定変更

### AI検索ログ

`AiSearchLogs` にAI自然文検索の利用状況を記録します。

**主な記録内容:**

- 検索文
- IPアドレス
- ユーザーID
- 使用モデル
- 成功 / 失敗
- 結果件数
- エラー内容

---

## CI/CD・デプロイ構成

GitHub ActionsによるCI、VercelのGitHub連携、およびVPSへの手動デプロイを分離しています。

[CI・デプロイ構成図（Mermaid）](diagrams/cicd-deploy.md)

### CI

`.github/workflows/ci-tests.yml` により push / pull request 時に .NET 10 のrestore・build・test、フロントエンドのinstall・testを実行します。

### Frontend Deploy

VercelのGitHub連携でデプロイします。ビルド時に `NEXT_PUBLIC_API_BASE_URL=https://studio-book-api.oybusin.com` を設定し、設定変更後は再デプロイします。

### Backend Deploy

VPS上で反映するコミットを取得し、必要に応じDBのバックアップ・Migrationを実施します。 `deploy/vps/compose.prod.yml` でAPIをビルド・更新し、Nginx経由の `/health` と主要API、フロントエンドの業務機能を確認します。MySQLのデータは永続ボリュームに保持します。

[VPS運用手順](../deploy/vps/README.md)

### バッチ運用

ログ整理（`log_cleanup`）と期限切れトークン削除（`token_cleanup`）はAPIと同じ実装を使用します。VPSでは `Batch__Enabled=false` とし、cron等からCLIを日次で起動する方針です（定期実行設定は未確認）。CIとは独立した運用処理です。

### 外部サービス連携

本番想定では、バックエンドAPIから以下の外部サービスへ接続します。

| 外部サービス | 用途 |
|---|---|
| Stripe | Checkout / Webhook |
| OpenAI API | AI検索 / レビュー補助 |
| Mailtrap | メール認証 / パスワード再設定 |

---

## 設計上のポイント

### 1. フロントエンド / バックエンド分離

Next.js と ASP.NET Core Web API を分離することで、画面実装とAPI実装の責務を分けています。

### 2. ロール別の導線設計

一般ユーザー、ホスト、管理者で画面導線とAPI権限を分けています。  
これにより、予約サービスとしての業務範囲を整理しやすくしています。

### 3. 予約と料金明細の分離

予約本体は `Reservations`、料金内訳は `ReservationChargeItems` に分けて保存します。  
これにより、通常料金、税、プラットフォーム手数料などを明細として管理できます。

### 4. Webhook前提の決済確定

Stripe決済では、画面遷移だけで予約確定せず、Webhook受信時に予約を登録します。  
PaymentIntent ID の一意制約で同じ決済から予約を二重に作らず、スタジオ単位のDBロックで同時決済による二重予約を防ぎます。予約を登録できない場合は全額返金します。

### 5. AI利用ログの保存

AI自然文検索は、結果だけでなく検索文、成功 / 失敗、エラー内容などを保存します。  
管理者がAI機能の利用状況を確認できる設計です。

### 6. テストしやすいService構成

Controller と Service を分け、Service 単位で業務ロジックをテストしやすい構成にしています。  
バックエンドは xUnit、フロントエンドは Jest / React Testing Library を利用します。

---

## 関連ドキュメント

- [ルートREADME](../README.md)
- [Backend README](../Backend/README.md)
- [Frontend README](../Frontend/README.md)