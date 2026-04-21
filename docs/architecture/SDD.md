# Software Design Document (SDD)

## 1. Загальна архітектура

Система побудована на основі **мікросервісного архітектурного стилю**. Це дозволяє ізолювати функціональність (користувачі, рейси, бронювання, платежі, сповіщення), забезпечує високу масштабованість, відмовостійкість та можливість незалежного розгортання кожного з компонентів.

## 2. Основні компоненти

1. **API Gateway**: Єдина точка входу для клієнтів. Виконує маршрутизацію запитів, базову перевірку макро-авторизації, rate-limiting.
2. **Auth Service**: Відповідає за реєстрацію, автентифікацію, перевірку та валідацію JWT-токенів.
3. **User Service**: Зберігає профілі користувачів.
4. **Flight Service**: Керує маршрутами, розкладами рейсів та тарифними сітками. Містить логіку пошуку вільних місць.
5. **Booking Service**: Центральний сервіс агрегації бізнес-логіки. Відповідає за створення, зміну статусу та скасування квитків. Координує роботу Flight Services та Payment.
6. **Payment Service**: Адаптер для інтеграції із зовнішнім платіжним шлюзом.
7. **Notification Service**: Асинхронний сервіс розсилки email/SMS про зміну статусу.

## 3. Взаємодія сервісів (Workflow)

```mermaid
sequenceDiagram
    participant C as Client
    participant GW as API Gateway
    participant Auth as Auth Service
    participant Book as Booking Service
    participant Pay as Payment Service
    participant Notif as Notification Service

    C->>GW: POST /bookings (Token)
    GW->>Auth: Validate JWT
    Auth-->>GW: Token OK, UserId
    GW->>Book: Create Booking
    Book->>Book: Reserve Seat
    Book-->>C: Booking Created (Status: Pending)
    C->>GW: POST /payments
    GW->>Pay: Process Payment
    Pay-->>Book: Status: Paid
    Book->>Notif: Trigger "Payment Success" Event
    Notif-->>C: Send Confirmation Email
```

## 4. API Ендпоінти (Огляд)

Сервісні контракти реалізовані в парадигмі REST:

- **Auth Service**: `POST /auth/login`, `POST /auth/register`
- **Flight Service**: `GET /flights/search`, `GET /flights/{id}/seats`
- **Booking Service**: `POST /bookings`, `GET /bookings/my`, `DELETE /bookings/{id}`
- **Payment Service**: `POST /payments`
