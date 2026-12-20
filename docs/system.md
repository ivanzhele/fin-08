# Архитектура и интеграции

## C1
```mermaid
flowchart LR
 U[Покупатель] --> P[Checkout партнёра]
 P --> S[Система рассрочки FIN-08]
 S --> R[Финансовый реестр]
 S --> N[СМС-шлюз]
 N --> U
 O[Поддержка] --> S
```

## C2 (актуализировано после ОМ2)
```mermaid
flowchart LR
 P[Checkout] -->|REST| G[API Gateway / заявки]
 G -->|REST| S[Скоринг]
 S -->|REST| R[Mock реестра]
 G -->|Атомарная запись| D[(БД: заявки и Outbox)]
 W[Фоновый обработчик] -->|Чтение Outbox| D
 W --> B[Сервис счетов]
 B --> D
 W --> N[Сервис уведомлений]
 N --> M[Mock SMS]
```
Логические модули допустимо развернуть одним процессом с отдельным фоновым обработчиком. Для прототипа таблица Outbox выполняет роль надёжной очереди; отдельный брокер не обязателен.

## Sequence
```mermaid
sequenceDiagram
 actor U as Покупатель
 participant P as Checkout
 participant G as API Gateway
 participant S as Скоринг
 participant R as Реестр mock
 participant D as БД
 participant W as Worker
 participant B as Счета
 participant N as SMS mock
 U->>P: Телефон, возраст, согласие
 P->>G: POST /applications + idempotency_key
 G->>D: Проверка данных, лимита, PENDING
 G->>S: Проверка с общим deadline
 S->>R: POST /check
 alt Одобрение вовремя
 R-->>S: APPROVED
 S-->>G: APPROVED
 G->>D: TX: резерв лимита + APPROVED + CREATE_INVOICE
 D-->>G: COMMIT
 G-->>P: APPROVED
 P-->>U: Рассрочка одобрена
 W->>D: Получить CREATE_INVOICE
 W->>B: Создать счёт идемпотентно
 B->>D: TX: счёт + график + SEND_SMS + завершение события
 W->>N: SEND_SMS
 N-->>W: Результат
 W->>D: Сохранить результат
 else Отказ реестра
 R-->>S: REJECTED
 S-->>G: REJECTED
 G->>D: REJECTED
 G-->>P: REJECTED
 P-->>U: Рассрочка недоступна
 else Таймаут
 S-->>G: TIMEOUT
 G->>D: TIMEOUT
 G-->>P: TIMEOUT
 P-->>U: Попробуйте позже
 end
```
При сбое записи не возвращать APPROVED. При исчерпании лимита во время атомарной проверки вернуть REJECTED / LIMIT_EXCEEDED. Поздний ответ реестра не меняет терминальный TIMEOUT.

## Контракты
| Связь | Тип | Данные |
|---|---|---|
| Checkout → Gateway | POST /applications, REST | partner_id, order_id, amount, phone, age, consent, idempotency_key |
| Gateway → Скоринг | Sync | application_id, phone, age, partner_id, deadline |
| Скоринг → Реестр | POST /check | phone, age, org_id |
| Реестр → Скоринг | REST | registry_status, reason_code |
| Gateway → Checkout | HTTP 200 для бизнес-решения | application_id, status, reason_code, first_payment_date при успехе |
| Outbox → Billing | Async CREATE_INVOICE | event_id, application_id, order_id, amount, created_at |
| Outbox → Notify | Async SEND_SMS | event_id, application_id, invoice_id, template_id |

Невалидный ввод — HTTP 400; конфликт ключа с другим содержимым — 409; технический сбой сохранения — 503 без подтверждения успеха. GET /applications/{id} возвращает состояние только владельцу заявки или авторизованной поддержке. Партнёру доступны ID заказа и результат, без причин финансового скоринга; reason_code наружу ограничен безопасными кодами TIMEOUT/REJECTED.

## SLA и восстановление
Общий бюджет от получения валидной заявки до ответа — 3000 мс, включая БД. Предлагаемый бюджет: 200 мс подготовка, 2400 мс реестр, 400 мс сохранение и ответ. Это инженерная гипотеза, проверить измерениями. Таймаут реестра ограничен оставшимся бюджетом; поздние ответы игнорируются. При недоступности БД успех не показывается. Абсолютную гарантию ответа при отказе инфраструктуры прототип не доказывает.

Worker читает NEW и просроченные PROCESSING, использует lease 30 секунд. После ошибки повтор через 1 и 5 минут, затем FAILED с сигналом оператору; ручной повтор использует тот же event_id. При сбое до COMMIT нет ни одобрения, ни задания; при сбое после COMMIT событие остаётся доступным. При потере HTTP-ответа повтор с тем же ключом возвращает сохранённое решение без повторного скоринга. Счёт, график, SEND_SMS и завершение CREATE_INVOICE записываются одной транзакцией. SMS mock дедуплицирует по event_id. Напоминания планируются на даты платежей (демо допускает ускоренные часы). Реальный SMS-провайдер и его гарантии вне прототипа.
