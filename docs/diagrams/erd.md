# ER図（主要キー・関連）

現行のEntity / DB要件書を基準にした論理ER図。主要キーと関連を示し、全カラム・NULL可否・複合インデックス・削除ルールの詳細は[DB要件書](../inventory/database-requirements.md)を参照する。

```mermaid
erDiagram
    Users ||--o{ UserRoles : has
    Roles ||--o{ UserRoles : assigned
    Users ||--o{ VerificationTokens : issues
    Users ||--o{ PasswordResetTokens : issues
    Users ||--o{ Rooms : owns
    Rooms ||--o{ BusinessHours : defines
    Rooms ||--o{ Closures : defines
    Rooms ||--o{ PriceRules : defines
    Rooms ||--o{ Reservations : reserved
    Users ||--o{ Reservations : makes
    Reservations ||--o{ ReservationChargeItems : contains
    Rooms ||--o{ Reviews : receives
    Users ||--o{ Reviews : writes

    Users {
        int Id PK
        string Email UK
        string Name
        bool Enabled
        datetime EmailVerifiedAtUtc
    }
    Roles {
        int Id PK
        string Name UK
    }
    UserRoles {
        int Id PK
        int UserId FK
        int RoleId FK
    }
    VerificationTokens {
        int Id PK
        int UserId FK
        string Token UK
        datetime ExpiresAtUtc
        datetime UsedAtUtc
    }
    PasswordResetTokens {
        int Id PK
        int UserId FK
        string Token UK
        datetime ExpiresAtUtc
        datetime UsedAtUtc
    }
    Rooms {
        int Id PK
        int UserId FK
        string Name
        string Address
        int Price
        int Capacity
    }
    BusinessHours {
        int Id PK
        int RoomId FK
        int DayOfWeek
        time StartTime
        time EndTime
    }
    Closures {
        int Id PK
        int RoomId FK
        datetime StartAt
        datetime EndAt
    }
    PriceRules {
        int Id PK
        int RoomId FK
        string RuleType
        int Weekday
        decimal Multiplier
    }
    Reservations {
        int Id PK
        int RoomId FK
        int UserId FK
        datetime StartAt
        datetime EndAt
        int Amount
        string Status
        string PaymentIntentId UK
    }
    ReservationChargeItems {
        int Id PK
        int ReservationId FK
        string Kind
        int SliceAmount
    }
    Reviews {
        int Id PK
        int RoomId FK
        int UserId FK
        int Score
        bool PublicVisible
        string HiddenReason
    }
    AppSettings {
        int Id PK
        string Key UK
        string Value
    }
    AuditLogs {
        int Id PK
        int ActorId
        string Action
        string Entity
        int EntityId
    }
    AiSearchLogs {
        int Id PK
        int UserId
        string Query
        string IpAddress
        bool Succeeded
    }
```

- 主キーは `int`。予約には `CheckoutSessionId` 列を保存せず、決済の冪等性は `PaymentIntentId`（NULL可・一意）で担保する。
- 複合一意制約：`UserRoles(UserId, RoleId)`、`Rooms(Name, Address)`、`BusinessHours(RoomId, DayOfWeek)`、`Reviews(RoomId, UserId)`。
- ログの `ActorId`・`UserId` は参照用の値とし、図では物理外部キーとして描画していない。
- `AppSettings` はバッチ実行状況も保持する。
- `__EFMigrationsHistory` はEF Coreの管理用テーブルのため業務ER図には含めない。
