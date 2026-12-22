# Studio Book .NET 10 移行反映メモ

## 反映した変更

- バックエンドの表記を ASP.NET Core 8 Web API から ASP.NET Core 10 Web API へ更新
- ローカル開発要件を .NET 8 SDK から .NET 10 SDK へ更新
- ソリューションファイル表記を `Studiobook_backend.sln` から `Studiobook_backend.slnx` へ更新
- GitHub Actionsのrestore・build・test対象を `Backend/Studiobook_backend.slnx` として記載
- Dockerのビルドイメージを `mcr.microsoft.com/dotnet/sdk:10.0` として記載
- Dockerの実行イメージを `mcr.microsoft.com/dotnet/aspnet:10.0` として記載
- 現在のデプロイ先はConoHa VPS（Docker Compose）。旧デプロイ手順は現行運用から除外
- 非機能要件へ .NET 10、`.slnx`、CI、Dockerの現行構成を追記
- DB要件書へ実行基盤として .NET 10 / ASP.NET Core 10 を追記

## 内容を変更していない資料

- `functional-inventory.md`
- `screen-inventory.md`

上記2資料は機能・画面の棚卸しであり、今回のフレームワークおよびソリューション形式の変更による機能差分がないため、内容は維持しています。

## 要確認事項

この移行メモ作成時点の依存関係は、EF Core 9.0.22（ASP.NET Core 関連パッケージ10.0.14）です。EF Core 10への更新は互換性を確認してから行います。EF Core 9のサポート状況を含め、実際のパッケージ・プロバイダーの対応状況を別途確認してください。

## VPS移行（2026年12月）

- フロントエンドはVercel、バックエンドはConoHa VPS上のASP.NET Core 10 APIとMySQL 8.4。
- Heroku / JawsDBの既存データは移行せず、新規DBへMigrationとデモデータ投入を実施済み。
- `20260501074526_InitialCreate_MySql` と `20261109000000_AddPaymentIntentIdAndReviewUnique` の適用を `__EFMigrationsHistory` で確認済み。以降はMigration・Seedを無効化。
- 下記SQLは過去の変更内容と**未適用DB向けの参考手順**であり、現行VPSへ再適用しない。
- 運用手順：[VPS運用手順](deploy/vps/README.md)。

## DBマイグレーション：AddPaymentIntentIdAndReviewUnique（B6/B7）

`20261109000000_AddPaymentIntentIdAndReviewUnique` で次を追加します。

起動時マイグレーションは `ENABLE_DB_MIGRATION=true` のときだけ実行します。未適用DBでは事前バックアップ・重複確認・適用履歴確認のうえ、VPSの `api.env` で一時的に有効にしてAPIを起動し、成功後は `false` に戻します。手動SQLは未適用DB向けの参考であり、現行VPSのような適用済みDBでは実行しません。

- `Reservations.PaymentIntentId`（varchar(255)、NULL 可）と一意インデックス `IX_Reservations_PaymentIntentId`
- `Reviews` の一意インデックス `IX_Reviews_RoomId_UserId`（同一ユーザー・同一スタジオのレビューは 1 件）

### 適用前の確認

既存の `Reviews` に同じ `RoomId`・`UserId` の組み合わせが 2 件以上あると、一意インデックスの作成に失敗し、起動時のマイグレーションでエラーになります。デプロイ前に本番DBで次のSQLを実行し、0 件であることを確認してください。

```sql
SELECT RoomId, UserId, COUNT(*) AS Count
FROM Reviews
GROUP BY RoomId, UserId
HAVING COUNT(*) > 1;
```

重複がある場合は、残すレビューを決めてから不要な行を削除してください（自動では削除しません）。

既存の予約の `PaymentIntentId` は NULL のままです（一意インデックスは NULL の重複を許可します）。

### 手動で適用する場合

```sql
ALTER TABLE `Reservations` ADD `PaymentIntentId` varchar(255) CHARACTER SET utf8mb4 NULL;
CREATE UNIQUE INDEX `IX_Reservations_PaymentIntentId` ON `Reservations` (`PaymentIntentId`);
CREATE UNIQUE INDEX `IX_Reviews_RoomId_UserId` ON `Reviews` (`RoomId`, `UserId`);
INSERT INTO `__EFMigrationsHistory` (`MigrationId`, `ProductVersion`)
VALUES ('20261109000000_AddPaymentIntentIdAndReviewUnique', '9.0.22');
```

最後の INSERT で適用済みとして記録するため、後で `ENABLE_DB_MIGRATION=true` にしても二重に実行されません。

### 重複レビューがある場合の整理（デモデータ）

以前のデモデータ投入処理は、1 スタジオ 4 件のレビューを一般ユーザー 2 人で作っていたため、同じユーザー・同じスタジオのレビューが重複しています（投入処理は修正済み。4 件を 4 人で 1 件ずつ作成します）。本番DBでは次の手順で、同じスタジオ・ユーザーの組み合わせごとに最も古いレビューを 1 件残して整理します。

```sql
-- 1. バックアップ
CREATE TABLE `Reviews_backup_20261109` AS SELECT * FROM `Reviews`;

-- 2. 削除対象の確認（各組み合わせで最も古い 1 件以外）
SELECT DISTINCT r.`Id`, r.`RoomId`, r.`UserId`, r.`CreatedAtUtc`
FROM `Reviews` r
JOIN `Reviews` keep
  ON keep.`RoomId` = r.`RoomId`
 AND keep.`UserId` = r.`UserId`
 AND (keep.`CreatedAtUtc` < r.`CreatedAtUtc`
      OR (keep.`CreatedAtUtc` = r.`CreatedAtUtc` AND keep.`Id` < r.`Id`))
ORDER BY r.`RoomId`, r.`UserId`, r.`Id`;

-- 3. 削除
DELETE r
FROM `Reviews` r
JOIN `Reviews` keep
  ON keep.`RoomId` = r.`RoomId`
 AND keep.`UserId` = r.`UserId`
 AND (keep.`CreatedAtUtc` < r.`CreatedAtUtc`
      OR (keep.`CreatedAtUtc` = r.`CreatedAtUtc` AND keep.`Id` < r.`Id`));

-- 4. 重複が 0 件になったことを確認してから一意インデックスを作成
SELECT `RoomId`, `UserId`, COUNT(*) FROM `Reviews` GROUP BY `RoomId`, `UserId` HAVING COUNT(*) > 1;
CREATE UNIQUE INDEX `IX_Reviews_RoomId_UserId` ON `Reviews` (`RoomId`, `UserId`);
```

問題がなければ、バックアップのテーブルは後で `DROP TABLE Reviews_backup_20261109;` で削除できます。
