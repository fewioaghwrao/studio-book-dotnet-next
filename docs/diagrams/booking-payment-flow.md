# 予約・決済フロー図

Stripe Checkout（テストモード）とWebhookによる予約確定。予約確認でCheckout Sessionを作成し、予約・料金明細のDB登録は決済完了後に行う。

```mermaid
sequenceDiagram
    actor U as 一般ユーザー
    participant F as Next.js / Vercel
    participant A as ASP.NET Core API / VPS
    participant S as Stripe Sandbox
    participant D as MySQL
    U->>F: スタジオ・利用日時を選択
    F->>A: POST /api/reservations/confirm
    A->>D: 営業時間・休館日・既存予約・料金を確認
    D-->>A: 検証・計算に必要な情報
    A->>A: 予約確認・金額計算
    A->>S: Checkout Session作成（PaymentIntent metadata）
    S-->>A: Session ID / Checkout URL
    A-->>F: 予約確認結果・料金内訳・Checkout URL
    Note over A,D: この時点で予約レコードは登録しない
    U->>F: 決済へ進む
    F->>S: Checkout画面への遷移
    U->>S: テストカードで決済
    par Webhookによる予約確定
        S->>A: checkout.session.completed
        A->>A: Webhook署名を検証
        A->>S: SessionとPaymentIntentを取得
        S-->>A: metadata・支払額・PaymentIntent ID
        A->>D: 処理済み確認・スタジオ単位のロック
        alt 未処理かつ予約条件と金額が有効
            A->>D: paidの予約・料金明細を登録
            D-->>A: 保存完了
            A-->>S: HTTP 200
        else 同一決済が登録済み
            A-->>S: HTTP 200（重複登録しない）
        else 条件不一致等で予約登録不可
            A->>S: 全額返金
            A-->>S: HTTP 200（返金成功時）
        end
    and ブラウザの戻り先
        S-->>U: Success URLへリダイレクト
        U->>F: 予約一覧を表示
        F->>A: 予約一覧取得
        A-->>F: DBに反映された予約
    end
```

ブラウザのリダイレクトとWebhook処理は非同期であり、戻り先に到達しただけでは予約成立と判定しない。PaymentIntentIdの一意制約とスタジオ単位のDBロックにより二重登録・同時予約を防ぐ。署名検証失敗は400、予期しないWebhook処理失敗は500を返す。

| 設定 | 値 |
|---|---|
| Webhook | `https://studio-book-api.oybusin.com/api/stripe/webhook` |
| イベント | `checkout.session.completed` |
| Success URL | `https://studio-book-dotnet-next.vercel.app/reservations?reserved=true&session_id={CHECKOUT_SESSION_ID}` |
| Cancel URL | `https://studio-book-dotnet-next.vercel.app/rooms/{ROOM_ID}` |

関連：[アーキテクチャ資料](../ARCHITECTURE.md) / [Backend README](../../Backend/README.md)
