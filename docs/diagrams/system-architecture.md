# システム構成図

公開デモ環境（2026年12月のVPS移行後）。フロントエンドとAPIは別オリジンであり、ブラウザがAPIに直接HTTPSリクエストを送信する。

```mermaid
flowchart TB
    Browser["利用者ブラウザ"]
    Front["Vercel / Next.js<br/>React / TypeScript"]
    Stripe["Stripe Sandbox<br/>Checkout / Webhook"]
    OpenAI["OpenAI API<br/>AI検索 / レビュー補助"]
    Mail["Mailtrap Sandbox<br/>メール認証 / パスワード再設定"]
    Admin["開発・運用PC / A5M2"]
    subgraph VPS["ConoHa VPS / Ubuntu / Docker Compose"]
        Nginx["共有Nginx<br/>HTTPS終端・リバースプロキシ"]
        subgraph App["studio-book-vps"]
            API["ASP.NET Core 10 Web API<br/>Controller / Application / Infrastructure"]
            DB[("MySQL 8.4<br/>studio_book")]
            Volume[("DB永続ボリューム")]
        end
        Loop["127.0.0.1:13308<br/>DB管理用"]
        Cert["Certbot / Let's Encrypt"]
    end
    Browser -->|"HTTPS 画面取得"| Front
    Browser -->|"HTTPS / JSON / Bearer"| Nginx
    Nginx -->|"共有Dockerネットワーク :8080"| API
    API -->|"EF Core / 専用ネットワーク :3306"| DB
    DB --- Volume
    Admin -->|"SSHトンネル"| Loop
    Loop -->|"コンテナ :3306"| DB
    Cert -->|"TLS証明書"| Nginx
    API -->|"Checkout Session作成 / 返金等"| Stripe
    Browser -->|"Checkout画面"| Stripe
    Stripe -->|"HTTPS checkout.session.completed"| Nginx
    Stripe -->|"決済後のブラウザリダイレクト"| Browser
    API -->|"HTTPS"| OpenAI
    API -->|"SMTP"| Mail
```

| 項目 | 設定 |
|---|---|
| フロントエンド | https://studio-book-dotnet-next.vercel.app |
| 公開API | https://studio-book-api.oybusin.com |
| Webhook | `/api/stripe/webhook` |
| API通信 | Nginxから共有Dockerネットワーク上の `studio-book-api:8080` |
| DB通信 | APIから専用ネットワーク上の `studio-book-db:3306` |
| DB管理 | SSHトンネル経由のVPSループバック `127.0.0.1:13308` |
| データ永続化 | Dockerボリューム `studio-book-vps_db-data` |

NginxはクライアントIPとHTTPS情報をForwarded Headersとして転送する。API側は設定で信頼済みNginxを指定する。DBはインターネットに直接公開しない。日次バッチはAPIのCLI実装を維持し、VPSでのcron等による自動実行は別途設定・検証する。

関連：[アーキテクチャ資料](../ARCHITECTURE.md) / [CI・デプロイ構成](cicd-deploy.md)
