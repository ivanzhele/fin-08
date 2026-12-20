# Модель данных
```mermaid
erDiagram
 CUSTOMER ||--o{ LOAN_APPLICATION : submits
 PARTNER ||--o{ LOAN_APPLICATION : receives
 LOAN_APPLICATION ||--|| CONSENT : records
 LOAN_APPLICATION ||--o{ SCORING_LOG : logs
 LOAN_APPLICATION ||--o| INVOICE : creates
 INVOICE ||--|{ INSTALLMENT_SCHEDULE : contains
 INVOICE ||--o{ SMS_NOTIFICATION : notifies
 LOAN_APPLICATION ||--o{ OUTBOX_EVENT : queues
```
| Сущность | Основные поля и ограничения |
|---|---|
| Customer | customer_id PK, phone UNIQUE, age |
| Partner | partner_id PK, org_id |
| LoanApplication | application_id PK, customer_id FK, partner_id FK, order_id, amount decimal, status, reason_code, idempotency_key, request_hash, created_at, decided_at; UNIQUE(partner_id,idempotency_key); одна активная заявка на заказ |
| Consent | consent_id PK, application_id FK UNIQUE, version, accepted_at |
| ScoringLog | log_id PK, application_id FK, duration_ms, registry_status, reason_code, created_at; без открытого телефона в логах |
| Invoice | invoice_id PK, application_id FK UNIQUE, amount, created_at |
| InstallmentSchedule | payment_id PK, invoice_id FK, installment_no, due_date, amount, status; UNIQUE(invoice_id,installment_no) |
| SmsNotification | notification_id PK, invoice_id FK, event_id UNIQUE, status, sent_at |
| OutboxEvent | event_id PK, application_id FK, event_type, payload, status, attempts, next_attempt_at, lease_until, created_at, processed_at, last_error; уникальный бизнес-ключ события |

## Владельцы данных
| Данные | Источник истины |
|---|---|
| Заказ и его статус | Checkout партнёра |
| Телефон и согласие для заявки | Сервис заявок FIN-08 |
| Решение реестра | Финансовый реестр; финальное состояние заявки — FIN-08 |
| Счёт и график | Сервис счетов |
| Доставка СМС | Сервис уведомлений (результат mock) |

Статусы заявки: PENDING → APPROVED / REJECTED / TIMEOUT; терминальные статусы не изменяются поздним ответом. Статусы Outbox: NEW, PROCESSING, DONE, FAILED. APPROVED означает сохранённое обязательство создать счёт, а не факт доставки СМС. Резерв лимита учитывается до появления счёта, затем заменяется долгом без двойного учёта. Все даты хранятся с часовым поясом, денежные суммы — decimal, не float.
