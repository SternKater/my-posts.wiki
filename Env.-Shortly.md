# Обязательно!
Ибо очень многие до сих пор забывают приватные ключи держать только на локальной машине.
.gitignore:
```gitignore
# Environment variables
.env
.env.*
!.env.example
```
## Пример
Но при этом, .env.example НУЖНО добавить в гит. Дабы все остальные не гадали, какие же ключи надо добавить, чтобы приложение взлетело. Для тестов пока будем использовать то, что было в коде(`jwt-secret` и тому подобное)
.env.example:
```env
# Server
HTTP_PORT=8080
ENV=local

# Database
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=
DB_NAME=app_db

# Auth
JWT_SECRET=changeme

```
**Правила синтаксиса:**
- **Формат `KEY=VALUE`:** без пробелов вокруг знака `=` (`PORT=8080`, а не `PORT = 8080`).
- **Именование:** только `UPPER_SNAKE_CASE` с префиксами по смыслу (`DB_`, `REDIS_`, `AUTH_`).
- **Кавычки:** нужны только если в значении есть пробелы или спецсимволы вроде `#` (например, `APP_NAME="My Service"`
    
    или `PASS="abc#123"`).
- **Никаких комментариев в конце строки:** `PORT=8080 # порт` некоторые парсеры воспримут как часть значения. Комментарии пиши только с новой строки через `#`.
Отдельно -- его можно(и нужно) использовать не только в Go. Для примера, его можно воткнуть в `Makefile`:
```makefile
# "-" в начале говорит "есть ошибка и плевать, идём дальше"
-include .env
export

# пример использования
migrate-up:
	migrate -path ./migrations -database "postgres://$(DB_USER):$(DB_PASSWORD)@$(DB_HOST):$(DB_PORT)/$(DB_NAME)?sslmode=disable" up

run:
	go run ./cmd/app/main.go

```
и у докера:
```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    ports:
      - "${DB_PORT}:5432"

```
