# ER-модель трекера валют

Побудовано за [spec.md](spec.md).

```mermaid
erDiagram
    USER ||--o{ SUBSCRIPTION : "створює"
    CURRENCY ||--o{ USER : "обрана для показу"
    CURRENCY ||--o{ SUBSCRIPTION : "відстежується в"
    CURRENCY ||--o{ RATE : "має"
    CURRENCY ||--o{ RATE : "у ній виражено"
    RATE_SOURCE ||--o{ RATE : "надає"
    SUBSCRIPTION ||--o{ NOTIFICATION : "породжує"
    RATE ||--o{ NOTIFICATION : "спричиняє"

    USER {
        uuid id PK
        string telegram_id
        datetime registered_at
    }
    CURRENCY {
        uuid id PK
        string code
        string name
        string kind "звичайна або крипто"
    }
    RATE_SOURCE {
        uuid id PK
        string name "НБУ, CoinGecko"
        datetime warned_at "порожнє, якщо джерело працює"
    }
    RATE {
        uuid id PK
        decimal value
        datetime recorded_at
    }
    SUBSCRIPTION {
        uuid id PK
        string condition "зміна у % або ціна"
        string direction "зростання або падіння"
        decimal threshold "% або ціна у валюті показу"
        duration period "лише для зміни у %"
        string repeat_mode "одноразова або з паузою"
        duration pause "лише для режиму з паузою"
        string status "активна, вимкнена, видалена"
    }
    NOTIFICATION {
        uuid id PK
        datetime created_at
        datetime sent_at "порожнє, доки не надіслано"
        string status "очікує, надіслано, не доставлено"
    }
```
