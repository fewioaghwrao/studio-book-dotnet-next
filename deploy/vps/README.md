# Studio Book VPS: 第1段階（非公開起動）
対象: studio-book-dotnet-next のリポジトリルート。既存 Dockerfile を変更せず使用する。
このフォルダをリポジトリの deploy/vps に展開する。既存ファイルがある場合は差分確認して統合すること。

## 構成
新規 MySQL 8.4 + EF Migration + デモデータ。JawsDB は移行しない。
API のみ既存 invoice-network に接続し、MySQL は専用ネットワークと
VPS ループバック 13308 に限定する。Nginx・DNS・Heroku はここでは変更しない。
API はまだインターネットに公開しない。

## Git と Docker ビルドコンテキスト
.env / api.env は機密情報なので commit しない。
リポジトリ最上位 .dockerignore に以下がなければ追記する（既存の除外規則は保持）。
```
deploy/vps/.env
deploy/vps/api.env
**/bin
**/obj
**/.vs
.git
```
事前に git status と git diff を確認する。
リポジトリを VPS の /home/deploy/apps/studio-book-dotnet-next に配置した後、
次の手順を VPS の当該リポジトリで行う。

## VPS 設定
```bash
cd /home/deploy/apps/studio-book-dotnet-next/deploy/vps
umask 077
test ! -e .env && cp .env.example .env
test ! -e api.env && cp api.env.example api.env
chmod 600 .env api.env
nano .env
nano api.env
```
MYSQL_PASSWORD、MYSQL_ROOT_PASSWORD、Jwt__SigningKey はそれぞれ別に
`openssl rand -hex 32` で生成し、空欄を埋める。チャットや Git に値を出さない。
Frontend__BaseUrl と CORS は実際のフロント URL と一致するか確認する。
本段階では外部サービスのキーは不要。実データは入力しない。

## DB起動・確認
```bash
docker compose --env-file .env -f compose.prod.yml config --quiet
docker compose --env-file .env -f compose.prod.yml up -d studio-book-db
docker compose --env-file .env -f compose.prod.yml ps
```
healthy を確認してから、APIを起動する。

```bash
docker compose --env-file .env -f compose.prod.yml up -d --build studio-book-api
docker compose --env-file .env -f compose.prod.yml ps
docker compose --env-file .env -f compose.prod.yml logs --tail=120 studio-book-api
```
Database migration completed / Demo seed completed または既存初期化時のみ Seed skipped
を確認。初回投入後は api.env の ENABLE_DB_MIGRATION、ENABLE_DB_SEED を false に変更して、
`docker compose --env-file .env -f compose.prod.yml up -d studio-book-api` を実行。
利用者のパスワードや秘密鍵を含む出力は共有しない。

既存 Nginx コンテナ内に wget が入っている場合:
```bash
docker exec invoice-system-nginx wget -qO- http://studio-book-api:8080/health
```
wget がなければ、後で別の確認手法を選ぶ。health は DB の確認ではないため、
A5M2 または API の DB 参照機能でも確認する。

## A5M2
SSH トンネル: Windows の PowerShell で
```powershell
ssh -N -L 13308:127.0.0.1:13308 -i "$HOME\.ssh\id_ed25519_conoha" deploy@163.44.124.217
```
A5M2 の MySQL 接続先は 127.0.0.1:13308、DB / ユーザーは studio_book、
パスワードは .env の MYSQL_PASSWORD。ローカル側ポート競合時は -L の先頭を変更。
UFW 等で 13308 を外部に開放しない。

## 公開前に必須
DemoDataSeeder には固定の管理者・ホスト等の資格情報がある。
公開前に固定パスワードを変更または公開デモ用の権限制約を実装する。
Stripe はテストモード限定、外部 API の利用制限も確認する。
Nginx サブドメイン、TLS、信頼するプロキシからの転送ヘッダー、
Webhook、フロント API URL は別段階で対応する。
JawsDB/Heroku は切替後の確認と必要なバックアップを済ませるまで停止しない。
