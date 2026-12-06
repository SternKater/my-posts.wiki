
Диаграмма показывает пошаговое взаимодействие между мобильным приложением, `service/auth.go`, PostgreSQL и Redis при вызове `AuthRefresh` (включая защиту от гонки запросов через блокировку строки `FOR UPDATE`).

```mermaid
sequenceDiagram
    autonumber
    actor App as 📱 Мобильное приложение
    participant Svc as ⚙️ service/auth.go
    participant PG as 🐘 PostgreSQL (refresh_tokens)
    participant Redis as ⚡ Redis (Grace Cache)

    App->>Svc: AuthRefresh(old_refresh_token, user_identify_string)
    
    Note over Svc,PG: Старт транзакции (Read Committed)
    Svc->>PG: SELECT * FROM refresh_tokens WHERE token_value = old_token FOR UPDATE
    PG-->>Svc: Запись токена (user_id, expires_at, used_at, device_id)

    alt Токен не найден ИЛИ expires_at < NOW() ИЛИ device_id != user_identify_string
        Svc->>PG: DELETE FROM refresh_tokens WHERE id = token.id (если был найден)
        Note over Svc,PG: COMMIT
        Svc-->>App: Error: Unauthenticated (Требуется полный SignIn)

    else Ветка 1: Штатный запрос (used_at IS NULL)
        Svc->>Svc: Генерация новой пары (new_access, new_refresh)
        Svc->>PG: UPDATE refresh_tokens SET used_at = NOW() WHERE id = old_token.id
        Svc->>PG: INSERT INTO refresh_tokens (user_id, new_refresh, expires_at, device_id)
        Svc->>Redis: SET grace:{old_token} = {new_access, new_refresh} (TTL = 15s)
        Note over Svc,PG: COMMIT
        Svc-->>App: AuthRefreshResponse (new_access, new_refresh)

    else Ветка 2: Повтор внутри окна (NOW() - used_at <= grace_period)
        Note over Svc,Redis: Сетевой обрыв при первом ответе или параллельный запрос
        Svc->>Redis: GET grace:{old_token}
        Redis-->>Svc: Закэшированная пара (new_access, new_refresh)
        Note over Svc,PG: COMMIT (без изменений в БД)
        Svc-->>App: AuthRefreshResponse (та же пара new_access, new_refresh)

    else Ветка 3: Атака воспроизведения (NOW() - used_at > grace_period)
        Note over Svc,PG: Обнаружена кража/компрометация токена!
        Svc->>PG: DELETE FROM refresh_tokens WHERE user_id = token.user_id
        Note over Svc,PG: COMMIT (Глобальный выход со всех устройств)
        Svc-->>App: Error: PermissionDenied (Сессия скомпрометирована)
    end
```

### Ключевые архитектурные детали этой схемы:

* **Зачем нужен `FOR UPDATE` на шаге 2?** Если приложение отправит два одинаковых запроса на рефреш одновременно (с разницей в 1 миллисекунду), второй запрос встанет в очередь на уровне строки в PostgreSQL, дождется завершения первой транзакции, увидит уже заполненный `used_at` и пойдет по **Ветке 2** (из Redis), вместо того чтобы сгенерировать две конкурирующие пары токенов.
* **Зачем кэшировать ответ в Redis (`grace:{old_token}`)?** В таблице `refresh_tokens` хранится только `refresh_token`, а `access_token` (JWT) в БД не сохраняется. Кэш в Redis на 10–15 секунд позволяет при сетевом сбое отдать клиенту **ровно ту же пару** (`new_access` + `new_refresh`), не создавая лишних записей в PostgreSQL.
* **Фоновая очистка (Cleanup):** Так как использованные токены остаются в БД для проверки `used_at`, раз в сутки (через `pg_cron` или воркер в Go) нужно удалять старые записи: `DELETE FROM refresh_tokens WHERE expires_at < NOW() OR used_at < NOW() - INTERVAL '1 day'`.
