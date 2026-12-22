# CI・デプロイ構成図

テストCIとフロントエンド・バックエンドのデプロイを分ける。VPSへの自動CDは前提としない。

```mermaid
flowchart TD
    Dev["開発者 / Local PC"]
    Repo["GitHub Repository<br/>studio-book-dotnet-next"]
    Dev -->|"push / pull request"| Repo
    subgraph CI["GitHub Actions / ci-tests.yml"]
        Checkout["Checkout"]
        Dotnet[".NET 10 SDK<br/>restore / build / xUnit test"]
        Node["Node.js<br/>npm install / Jest test"]
        Check["CI結果を確認"]
        Checkout --> Dotnet --> Check
        Checkout --> Node --> Check
    end
    Repo -->|"push / pull request"| Checkout
    subgraph Deploy["テストCIとは別のデプロイ経路"]
        Vercel["Vercel GitHub連携<br/>Next.js build / deploy"]
        Fetch["VPS / 反映対象コミット取得"]
        Compose["Docker Compose<br/>APIイメージのbuild / recreate"]
        API["ASP.NET Core 10 API"]
        DB[("MySQL 8.4<br/>永続ボリューム")]
        Smoke["HTTPS / health / ログイン / 主要機能確認"]
        Fetch --> Compose --> API --> Smoke
        API --> DB
        Vercel --> Smoke
    end
    Repo -->|"Vercel連携"| Vercel
    Repo -->|"手動反映"| Fetch
    Check -.->|"反映前に確認"| Fetch
```

- **CI**：`.github/workflows/ci-tests.yml` によるバックエンド・フロントエンドのビルド／テスト。バッチのテストも対象となるバックエンドテストに含む。
- **Frontend**：VercelのGitHub連携。ビルド時に `NEXT_PUBLIC_API_BASE_URL=https://studio-book-api.oybusin.com` を使用する。
- **Backend**：VPSへSSH接続してDocker Composeで反映する。スキーマ変更時は事前にバックアップと適用計画を確認する。
- **バッチ**：CI/CDとは別の運用機能。CLIの実装とテストを保持する。VPSのWebアプリ内定期起動は無効（`Batch__Enabled=false`）、cron等の設定・動作確認は別途必要。

関連：[システム構成図](system-architecture.md) / [VPS運用手順](../../deploy/vps/README.md)
