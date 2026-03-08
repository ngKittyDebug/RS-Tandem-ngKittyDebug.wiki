# JWT Authentication: Access и Refresh токены

## Содержание

- [Что такое JWT?](#что-такое-jwt)
- [Access и Refresh токены](#access-и-refresh-токены)
- [Зачем нужны два токена?](#зачем-нужны-два-токена)
- [Схема работы](#схема-работы)
- [Роль Frontend и Backend](#роль-frontend-и-backend)
- [Best Practices](#best-practices)

---

## Что такое JWT?

**JWT (JSON Web Token)** — это открытый стандарт (RFC 7519), который определяет способ безопасной передачи информации между сторонами в виде JSON-объекта.

### Структура JWT токена

JWT состоит из трёх частей, разделённых точками:

```
header.payload.signature
```

1. **Header** — содержит тип токена и алгоритм шифрования
2. **Payload** — содержит данные (claims) о пользователе и метаданные
3. **Signature** — подпись для проверки целостности токена

```
┌─────────────────────────────────────────────────────────────────┐
│                        JWT TOKEN                                │
├─────────────┬─────────────────────┬─────────────────────────────┤
│   HEADER    │      PAYLOAD        │         SIGNATURE           │
│             │                     │                             │
│ {           │ {                   │ HMACSHA256(                 │
│   "alg":    │   "sub": "12345",   │   base64UrlEncode(header) + │
│   "HS256",   │   "name": "John",   │   "." +                     │
│   "typ":    │   "iat": 1516239022 │   base64UrlEncode(payload), │
│   "JWT"     │   "exp": 1516242622 │   secret_key                │
│ }           │ }                   │ )                           │
└─────────────┴─────────────────────┴─────────────────────────────┘
```

---

## Access и Refresh токены

### Access Token (Токен доступа)

| Характеристика | Описание |
|----------------|----------|
| **Назначение** | Предоставляет доступ к защищённым ресурсам API |
| **Время жизни** | Короткое (5–30 минут) |
| **Где хранится** | В памяти frontend-приложения |
| **Передача** | В заголовке `Authorization: Bearer <token>` |
| **Компрометация** | Низкий риск из-за короткого времени жизни |

### Refresh Token (Токен обновления)

| Характеристика | Описание |
|----------------|----------|
| **Назначение** | Получение новой пары access/refresh токенов |
| **Время жизни** | Длительное (7–30 дней) |
| **Где хранится** | В httpOnly cookie или безопасном хранилище |
| **Передача** | Автоматически через cookie или в теле запроса |
| **Компрометация** | Высокий риск — требует отзыва и ребутстрапа сессии |

---

## Зачем нужны два токена?

### Проблемы одного токена

```mermaid
flowchart TD
    A[Один токен с долгим сроком жизни] --> B{Риск компрометации}
    B -->|Токен украден| C[Злоумышленник имеет доступ<br/>пока токен не истечёт]
    B -->|Токен украден| D[Невозможно отозвать<br/>без blacklist]
    
    A2[Один токен с коротким сроком] --> E[Частая повторная аутентификация]
    E --> F[Плохой UX<br/>пользователь постоянно<br/>вводит логин/пароль]
```

### Решение: два токена

```mermaid
flowchart LR
    subgraph Решение
        A[Access Token<br/>5-30 мин] --> B[Доступ к API]
        C[Refresh Token<br/>7-30 дней] --> D[Получение новой<br/>пары токенов]
    end
    
    B --> E[Хорошая безопасность]
    D --> F[Хороший UX]
```

**Преимущества:**

- ✅ **Безопасность**: короткий access token минимизирует риск при компрометации
- ✅ **UX**: refresh token позволяет продлевать сессию без ввода логина/пароля
- ✅ **Контроль**: можно отозвать refresh token и завершить все сессии пользователя
- ✅ **Масштабируемость**: не требуется хранить состояние токенов на сервере (stateless)

---

## Схема работы

### Полный цикл аутентификации

```mermaid
sequenceDiagram
    participant User as 👤 Пользователь
    participant Frontend as 🖥️ Frontend
    participant Backend as 🔐 Backend
    participant DB as 💾 База данных

    Note over User,DB: 🔹 Этап 1: Первичная аутентификация
    User->>Frontend: Ввод логина/пароля
    Frontend->>Backend: POST /auth/login<br/>{email, password}
    Backend->>DB: Проверка credentials
    DB-->>Backend: Пользователь найден
    Backend->>Backend: Генерация Access + Refresh токенов
    Backend-->>Frontend: Access Token (body)<br/>Refresh Token (httpOnly cookie)
    Frontend->>Frontend: Сохранение Access Token

    Note over User,DB: 🔹 Этап 2: Доступ к защищённым ресурсам
    User->>Frontend: Запрос к ресурсу
    Frontend->>Backend: GET /api/profile<br/>Authorization: Bearer <Access Token>
    Backend->>Backend: Валидация Access Token
    Backend-->>Frontend: Данные профиля

    Note over User,DB: 🔹 Этап 3: Истёк Access Token
    Frontend->>Backend: GET /api/data<br/>Authorization: Bearer <Expired Token>
    Backend->>Backend: Валидация failed ❌
    Backend-->>Frontend: 401 Unauthorized

    Note over User,DB: 🔹 Этап 4: Refresh токенов
    Frontend->>Backend: POST /auth/refresh<br/>Cookie: Refresh Token
    Backend->>Backend: Валидация Refresh Token
    Backend->>DB: Проверка blacklist/validity
    DB-->>Backend: Token valid
    Backend->>Backend: Генерация новой пары токенов
    Backend-->>Frontend: Новый Access + Refresh Token
    Frontend->>Frontend: Обновление токенов
    Frontend->>Backend: Повтор исходного запроса
    Backend-->>Frontend: 200 OK + Данные
```

### Схема обновления токенов (Refresh Flow)

```mermaid
flowchart TD
    A[Запрос к API] --> B{Access Token<br/>валиден?}
    B -->|Да ✅| C[Получение данных]
    B -->|Нет ❌| D[401 Unauthorized]
    D --> E[Запрос к /auth/refresh<br/>с Refresh Token]
    E --> F{Refresh Token<br/>валиден?}
    F -->|Да ✅| G[Генерация новой<br/>пары токенов]
    G --> H[Повтор исходного<br/>запроса]
    H --> C
    F -->|Нет ❌| I[Перенаправление<br/>на /login]
    I --> J[Ввод логина/пароля]
```

---

## Роль Frontend и Backend

### Frontend (Клиентская часть)

```mermaid
flowchart TD
    subgraph Frontend["🖥️ Frontend Responsibilities"]
        A[Форма логина] --> B[Отправка credentials]
        B --> C[Получение токенов]
        C --> D[Сохранение Access Token]
        D --> E[Добавление токена<br/>в заголовки запросов]
        E --> F[Обработка 401 ошибок]
        F --> G[Вызов refresh endpoint]
        G --> H[Повтор запроса]
        H --> I[Перенаправление<br/>на login при неудаче]
    end
    
    style Frontend fill:#e1f5ff
```

**Задачи Frontend:**

| Задача | Описание |
|--------|----------|
| 📝 Форма входа | Сбор и отправка credentials пользователя |
| 💾 Хранение токена | Сохранение Access Token (in-memory / localStorage) |
| 🔄 Interceptor | Автоматическое добавление `Authorization` заголовка |
| ⚠️ Обработка ошибок | Перехват 401 ответа и запуск refresh flow |
| 🛡️ Безопасность | Очистка токенов при logout |

### Backend (Серверная часть)

```mermaid
flowchart TD
    subgraph Backend["🔐 Backend Responsibilities"]
        A[POST /auth/login] --> B[Валидация credentials]
        B --> C[Генерация JWT пары]
        C --> D[Отправка токенов]
        
        E[JwtAuthGuard] --> F[Валидация Access Token]
        F --> G[Доступ к ресурсу]
        
        H[POST /auth/refresh] --> I[Валидация Refresh Token]
        I --> K[Генерация новой пары]
        
        L[POST /auth/logout] --> M[Удаление из кук]
    end
    
    style Backend fill:#fff4e1
```

**Задачи Backend:**

| Задача | Описание |
|--------|----------|
| 🔑 Генерация токенов | Создание Access и Refresh JWT с правильными claims |
| ✅ Валидация | Проверка подписи, expiration, issuer токенов |
| 📜 Blacklist | Отзыв токенов при logout или компрометации |
| 🛡️ Безопасность | HttpOnly cookie для Refresh Token, HTTPS |
| 📊 Логирование | Мониторинг подозрительной активности |

---

## Best Practices

### ✅ Рекомендации

```mermaid
flowchart LR
    subgraph Security["🛡️ Security"]
        S1[HTTPS всегда]
        S2[HttpOnly cookie<br/>для Refresh]
        S3[Короткий TTL<br/>Access Token]
        S4[Token rotation]
    end
    
    subgraph Storage["💾 Storage"]
        T1[In-memory для<br/>Access Token]
        T2[Никакого<br/>localStorage<br/>для Refresh]
    end
    
    subgraph Handling["⚙️ Handling"]
        H1[Refresh на 401]
        H2[Queue запросов<br/>при refresh]
        H3[Logout →<br/>blacklist]
    end
    
    Security --> Storage --> Handling
```

### ❌ Антипаттерны

| Антипаттерн | Проблема | Решение |
|-------------|----------|---------|
| Refresh Token в localStorage | XSS атака украдёт токен | Использовать httpOnly cookie ✅ |
| Access Token с долгим TTL | Высокий риск компрометации | TTL 5–30 минут |
| Нет rotation Refresh токенов | Украденный токен работает вечно | Rotation при каждом refresh |
| Нет blacklist | Невозможно завершить сессию | Redis blacklist с TTL |
| Параллельные refresh запросы | Race condition, multiple tokens | Queue/block во время refresh |


---

## Глоссарий

| Термин | Определение |
|--------|-------------|
| **JWT** | JSON Web Token — стандарт для передачи данных |
| **Access Token** | Короткоживущий токен для доступа к API |
| **Refresh Token** | Долгоживущий токен для обновления пары токенов |
| **Claims** | Данные внутри payload токена |
| **Signature** | Подпись для проверки целостности токена |
| **Rotation** | Замена Refresh Token при каждом использовании |
| **HttpOnly Cookie** | Cookie, недоступная для JavaScript (защита от XSS) |

---
