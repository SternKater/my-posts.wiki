# Ключевые правила бэкенда (Что важно усвоить)

### Правило №1: Клиенту доверять нельзя
- **Клиент (iOS/Web)** проверяет данные только ради удобства пользователя (UX).
- **Сервер** обязан валидировать всё сам (длину строк, пустые значения, лимиты `bcrypt` и БД), потому что в gRPC-порт можно постучаться напрямую через `curl`/`evans` или скрипт, минуя UI приложения.

### Правило №2: Золотой стандарт обработки ошибок
- **Внутри приложения (`Repository` → `Service`):** Никогда не «съедаем» реальную ошибку БД/Redis. Оборачиваем её через `fmt.Errorf("context: %w", err)` и пишем в логи со всеми техническими деталями. Иначе при падении тестов или в проде невозможно понять причину за слепым `internal server error`.
- **На границе (`gRPC Handler` / `HTTP Middleware`):** Единственное место, где технические ошибки фильтруются и переводятся в обезличенный статус для клиента (`codes.Internal`, `"internal server error"`).

### Правило №3: Тесты вместо «симулятора iPhone»
- На бэкенде нет визуального экрана. Проверять десятки сценариев руками через мобильный клиент после каждой правки — тупик. Автотесты заменяют ручной прогон и занимают доли секунды.

---

# Стратегия тестирования и инструменты

### А. Юнит-тесты и Table-Driven Tests (TDT)
- **TDT** — стандартный стиль написания юнит-тестов в Go: входные данные и ожидаемый результат описываются в виде таблицы (слайса структур) и прогоняются в цикле через `t.Run(tt.name, ...)`.
- Идеально для проверки граничных значений валидации (пустые строки, пробелы, границы лимитов `N` и `N+1`).
- Пишутся в файлах `*_test.go` рядом с кодом и запускаются без инфраструктуры: `go test -v ./...`.

### Б. Интеграционные тесты
- Нужны для проверки реального взаимодействия с Postgres и Redis (SQL-запросы, индексы, транзакции, Lua-скрипты).
- Помечаются тегом сборки в первой строке файла: `//go:build integration`.
- Запуск: `go test -tags=integration -v ./...`.
- Чтобы VS Code не подсвечивал такие файлы ошибкой, в `.vscode/settings.json` добавить:
  ```json
  {
    "go.buildFlags": ["-tags=integration"]
  }
  ```

### В. Тесты на конкурентность (Concurrency)
- Проверка гонок (race conditions) с помощью `sync.WaitGroup` и `atomic`: например, запуск 20 одновременных горутин в `RateLimiter.Allow` при лимите `5`, чтобы убедиться в атомарности Lua-скрипта в Redis.
- Обязательный флаг при прогоне: `go test -race ./...`.

### Г. Ручная проверка gRPC из консоли
- Для быстрого ручного тестирования ручек без iOS-клиента используются утилиты **`evans`** (интерактивный REPL с автодополнением) или **`grpcurl`**.
- Для работы `evans` без передачи `.proto`-файлов достаточно зарегистрировать рефлексию в `main.go`: `reflection.Register(grpcServer)`.

---

# Дополнения
`internal/repository/postgres/auth_integration_test.go`:
```Go
//go:build integration

package postgres_test

import (
	"context"
	"errors"
	"testing"

	"my-post/internal/domain"
	"my-post/internal/repository/postgres"

	"github.com/jackc/pgx/v5/pgxpool"
)

func TestCreateUser_CaseInsensitiveUnique(t *testing.T) {
	ctx := context.Background()
pool, err := pgxpool.New(ctx, "postgres://user:password@localhost:5433/my-post-db?sslmode=disable")
if err != nil {
	t.Fatalf("config error: %v", err)
}
defer pool.Close()

if err := pool.Ping(ctx); err != nil {
	t.Fatalf("db ping failed: %v", err) 
}

if _, err := pool.Exec(ctx, "TRUNCATE TABLE users CASCADE"); err != nil {
	t.Fatalf("truncate failed: %v", err) 
}

	repo := postgres.NewAuthRepository(pool)

	_, err = repo.CreateUser(ctx, "Dmitry", "hash123", "iphone-1")
	if err != nil {
		t.Fatalf("expected no error, got %v", err)
	}

	_, err = repo.CreateUser(ctx, "dMitRY", "hash456", "iphone-2")
	if !errors.Is(err, domain.ErrUserAlreadyExists) {
		t.Fatalf("expected ErrUserAlreadyExists, got %v", err)
	}
}
```

`internal/delivery/grpc/interceptors/rate_limiter_integration_test.go`:
```Go
//go:build integration

package interceptors_test

import (
	"context"
	"sync"
	"sync/atomic"
	"testing"
	"time"

	"my-post/internal/delivery/grpc/interceptors"

	"github.com/redis/go-redis/v9"
)

func TestRateLimiter_Concurrency(t *testing.T) {
	ctx := context.Background()
	rdb := redis.NewClient(&redis.Options{Addr: "localhost:6380"})
	defer rdb.Close()

	if err := rdb.Ping(ctx).Err(); err != nil {
		t.Fatalf("redis is not available: %v", err)
	}

	testIP := "192.168.1.99"
	// Очищаем ключ перед тестом
	rdb.Del(ctx, "rate:ip:v2:"+testIP)

	limit := 5
	windowSec := 60
	limiter, err := interceptors.NewUnaryRateLimiterInterceptor(
		rdb, limit, windowSec, "../../../../scripts/lua/rate_limiter.lua", 5*time.Second,
	)
	if err != nil {
		t.Fatalf("failed to init limiter: %v", err)
	}

	const totalRequests = 20
	var allowedCount atomic.Int32
	var blockedCount atomic.Int32

	var wg sync.WaitGroup
	startCh := make(chan struct{})

	for i := 0; i < totalRequests; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			<-startCh 

			allowed, err := limiter.Allow(ctx, testIP)
			if err != nil {
				t.Errorf("unexpected redis error: %v", err)
				return
			}

			if allowed {
				allowedCount.Add(1)
			} else {
				blockedCount.Add(1)
			}
		}()
	}

	close(startCh) 
	wg.Wait()

	if allowedCount.Load() != int32(limit) {
		t.Errorf("expected exactly %d allowed requests, got %d", limit, allowedCount.Load())
	}
	if blockedCount.Load() != int32(totalRequests-limit) {
		t.Errorf("expected %d blocked requests, got %d", totalRequests-limit, blockedCount.Load())
	}
}
```

## Пример TDT
`internal/service/post_test.go`:
```Go
package service_test

import (
	"context"
	"errors"
	"testing"

	"my-post/internal/domain"
	"my-post/internal/service"
)

func TestCreatePost_Validation(t *testing.T) {
	svc := service.NewPostService(nil, 20, 100)

	tests := []struct {
		name    string
		userID  int64
		title   string
		body    string
		wantErr error
	}{
		{
			name:    "пустой заголовок (пробелы)",
			userID:  1,
			title:   "   ",
			body:    "Нормальный текст поста",
			wantErr: domain.ErrInvalidPost,
		},
		{
			name:    "пустое тело поста",
			userID:  1,
			title:   "Нормальный заголовок",
			body:    "",
			wantErr: domain.ErrInvalidPost,
		},
		{
			name:    "невалидный userID",
			userID:  0,
			title:   "Заголовок",
			body:    "Текст",
			wantErr: domain.ErrInvalidAccessToken,
		},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			_, err := svc.CreatePost(context.Background(), tt.userID, tt.title, tt.body)
			if !errors.Is(err, tt.wantErr) {
				t.Errorf("got error %v, want %v", err, tt.wantErr)
			}
		})
	}
}

```