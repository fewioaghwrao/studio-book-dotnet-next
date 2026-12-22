# 認証・認可フロー図

JWT Bearer方式。フロントエンドはJWTをlocalStorageへ保存し、APIはAuthorizationヘッダーを認証に使用する。認証Cookieは使用しない。

```mermaid
sequenceDiagram
    actor U as 利用者
    participant F as Next.js / Browser
    participant N as Nginx
    participant A as AuthController / API
    participant S as AuthService / JWT
    participant D as MySQL
    U->>F: メールアドレス・パスワード入力
    F->>N: POST /api/auth/login
    N->>A: APIへ転送
    A->>S: 認証処理
    S->>D: ユーザー・ロール取得
    D-->>S: Users / Roles / UserRoles
    S->>S: パスワード検証・ログイン可否判定
    alt 認証成功
        S-->>A: JWT発行
        A-->>N: JWTをレスポンスで返す
        N-->>F: ログイン成功
        F->>F: localStorageへJWT保存
        F->>N: GET /api/auth/me、保護されたAPI
        Note over F,N: Authorization: Bearer token
        N->>A: Authorizationヘッダーを保持して転送
        A->>A: JWT署名・発行者・対象・期限を検証
        A->>A: ロール認可・必要に応じ所有者を確認
        A-->>N: 許可された結果 / 401 / 403
        N-->>F: API応答
    else 認証失敗
        S-->>A: 認証エラー
        A-->>N: エラー応答
        N-->>F: エラー表示
    end
```

- GeneralUser：自分の会員情報・予約等を操作。
- Host：Hostロールに加えて対象スタジオの所有者を確認する。
- Admin：Adminロールに基づき管理APIへアクセスする。
- Vercelと公開APIは別オリジンなので、CORSでOriginを限定する。Cookieを使用しないため `AllowCredentials` は使用しない。

関連：[Backend README](../../Backend/README.md) / [Frontend README](../../Frontend/README.md)
