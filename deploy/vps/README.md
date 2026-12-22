# Studio Book VPS 運用手順

公開デモ環境（2026年12月の移行後）。初回構築時に新規MySQL 8.4へEF Core Migrationとデモデータ投入を行い、公開API・Vercelとの接続を確認した。既存サービスとNginxを共用するため、Studio Bookだけを対象として更新する。

## 1. 構成

| 項目 | 内容 |
|---|---|
| Frontend | https://studio-book-dotnet-next.vercel.app |
| Backend | https://studio-book-api.oybusin.com |
| VPS | ConoHa VPS / Ubuntu / Docker Compose |
| Compose project | studio-book-vps |
| API service | studio-book-api（内部8080番） |
| DB service | studio-book-db（MySQL 8.4、DB名 studio_book） |
| DB volume | studio-book-vps_db-data |
| Nginx | invoice-system-nginx（既存共有サービス） |
| Proxy network | invoice-management-system-lite_invoice-network（external） |
| DB管理 | 127.0.0.1:13308 → MySQL 3306 |
| 証明書 | Let's Encrypt / Certbot（webroot） |

構成図：[システム構成](../../docs/diagrams/system-architecture.md) / [CI・デプロイ](../../docs/diagrams/cicd-deploy.md)

APIのみ共有プロキシネットワークに接続する。DBは専用ネットワークとVPSループバックに限定し、外部にポートを開放しない。

## 2. 環境設定

`deploy/vps/.env` にDBパスワード、`deploy/vps/api.env` にAPI設定を保存する。ファイル権限600を使用し、Git・Dockerビルドコンテキストへの混入を防止する。既存設定を上書きしたり、値をログ・チャットに出力したりしない。

公開環境で確認する主要設定（非機密の設定例）：

```env
ASPNETCORE_ENVIRONMENT=Production
Frontend__BaseUrl=https://studio-book-dotnet-next.vercel.app
Cors__AllowedOrigins__0=https://studio-book-dotnet-next.vercel.app
ENABLE_SWAGGER=false
ENABLE_DB_MIGRATION=false
ENABLE_DB_SEED=false
Batch__Enabled=false
Stripe__SuccessUrl=https://studio-book-dotnet-next.vercel.app/reservations?reserved=true&session_id={CHECKOUT_SESSION_ID}
Stripe__CancelUrl=https://studio-book-dotnet-next.vercel.app/rooms/{ROOM_ID}
```

- `ReverseProxy__KnownProxy` には共有ネットワーク上の実際のNginxコンテナIPを指定する。
- Stripeはテストキー（`sk_test_` / `pk_test_`）と対象Webhookの署名シークレットを使用する。MailtrapはSandbox、OpenAIは利用上限・課金状況を確認する。
- CORSはVercelを基準とし、不要な旧環境のOriginを削除する。ローカルからの開発検証が必要な場合は必要なOriginだけ追加する。
- Vercelでは `NEXT_PUBLIC_API_BASE_URL=https://studio-book-api.oybusin.com` を設定して再デプロイする。
- 稼働中DBのパスワードは.envだけ変更しても一致しないため、変更時はDB側のユーザー認証情報とAPI設定を計画的に更新する。

## 3. 通常のAPI更新

事前にローカルのGit差分・CI結果・反映するブランチ/コミットを確認する。VPS上でも `git status` を確認し、意図したコミットを取得する。スキーマ変更がある場合は4節へ。

```bash
cd /home/deploy/apps/studio-book-dotnet-next/deploy/vps
docker compose --env-file .env -f compose.prod.yml config --quiet
docker compose --env-file .env -f compose.prod.yml up -d --build --no-deps studio-book-api
docker compose --env-file .env -f compose.prod.yml ps
docker compose --env-file .env -f compose.prod.yml logs --tail=100 studio-book-api
curl -i https://studio-book-api.oybusin.com/health
```

環境設定だけを変更した場合は `up -d --no-deps --force-recreate studio-book-api` で反映する。ログを共有する際は秘密情報・トークン等を伏せる。既存のDBや他アプリのコンテナを停止する必要はない。

## 4. DB変更・バックアップ

通常はMigrationとSeedを無効化する。スキーマ変更時は、適用履歴とDBバックアップを確認したうえで、計画的にMigrationを実行する。新規デモDBへの適用済みMigrationは [MIGRATION-NOTES.md](../../MIGRATION-NOTES.md) を参照する。既存DBを初期化し直さず、`docker compose down -v` を通常運用で実行しない。

## 5. Nginx・HTTPS

現在の設定ファイルは既存アプリ配下の `deploy/nginx/default.conf` にある。変更するときはバックアップを取得し、既存ドメインのserverブロックを保持する。

```bash
docker exec invoice-system-nginx nginx -t
docker exec invoice-system-nginx wget -qO- http://studio-book-api:8080/health
docker inspect invoice-system-nginx --format '{{with index .NetworkSettings.Networks "invoice-management-system-lite_invoice-network"}}{{.IPAddress}}{{end}}'
sudo certbot certificates
```

Nginxの設定変更は `nginx -t` 成功後のみ `docker exec invoice-system-nginx nginx -s reload` を実行する。HTTPはACME challenge以外HTTPSへ301リダイレクトする。HTTPS serverブロックでは共有ネットワーク上のAPIへ転送し、`X-Forwarded-For` / `X-Forwarded-Proto` を設定する。

証明書の自動更新と、更新後の共有Nginx再読み込みの仕組みは運用上確認する。Nginx再作成後は信頼済みプロキシIPと既存API群も確認する。

## 6. DBへの管理接続（A5M2）

Windows PowerShellで以下を実行し、SSHトンネルを開いたままA5M2を利用する。

```powershell
ssh -N -L 13308:127.0.0.1:13308 -i "$HOME\.ssh\id_ed25519_conoha" deploy@163.44.124.217
```

A5M2はMySQL接続、ホスト127.0.0.1、ポート13308、DB・ユーザー studio_book。パスワードは安全に管理しているDBユーザーの値を使用する。ローカル側のポート番号が競合する場合はSSHの -L 先頭のポートとA5M2の設定を一致させる。

```sql
SELECT DATABASE(), VERSION();
SELECT MigrationId FROM __EFMigrationsHistory ORDER BY MigrationId;
SELECT COUNT(*) AS RoomCount FROM Rooms;
SELECT COUNT(*) AS ReservationCount FROM Reservations;
```

公開デモ用の固定アカウントは現状のままとする運用方針。ただし実データ・実カード・重要情報は登録しない。サーバーの秘密鍵、JWT署名キー、DBパスワード等はデモアカウントとは区別し、漏えいの疑いがある場合は更新する。

## 7. バッチ運用

`log_cleanup` と `token_cleanup` のCLI実装およびテストは維持する。現在は Webアプリ内の定期実行を `Batch__Enabled=false` で無効化。日次起動はcron等による設定・検証が別途必要である。

手動実行する場合は対象ジョブのデータ削除条件・バックアップ・実行予定を確認してから以下を使用する。

```bash
docker compose --env-file .env -f compose.prod.yml exec -T studio-book-api dotnet Studiobook_backend.dll batch run all
```

実行状況は `AppSettings` の `batch:` から始まるキーで確認できる。

## 8. リリース後確認

- [ ] /health が200 / Healthy（API応答確認。DB接続は別途確認）
- [ ] Vercelからログイン・スタジオ検索・予約一覧等の表示
- [ ] AI検索・レート制限・転送元IPの記録
- [ ] Mailtrapで認証・再設定メールおよびリンク先の確認
- [ ] Stripe SandboxのCheckout・Webhook配信・予約登録・戻り先確認
- [ ] 他アプリのHTTPS疎通、ディスク・メモリ、DB永続化
- [ ] バックアップ・定期バッチ・証明書更新

このチェックリストは今後の運用確認用であり、すべてを今回実行済みとするものではない。
