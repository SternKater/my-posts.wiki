## Шаг 1. Ставим зависимости и proto от гугела

```bash
go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-grpc-gateway@latest
go install github.com/grpc-ecosystem/grpc-gateway/v2/protoc-gen-openapiv2@latest

# опционально, если вдруг protoc нету(он должен быть, раз генерация уже проходила, но мало ли).
# проверка
protoc --version

# если нет
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```
потом добавляем саму либу
```shell
go get github.com/grpc-ecosystem/grpc-gateway/v2
```

Теперь нам надо скачать annotations.proto и http.proto
Самый прοстой cпocoб без лишних менеджepοв зависимocтей - пoлοжить иx пpямо в пpoeкт.︃ Нужно создать директοрию и скaчать файлы из οфициaльногο репозитοpия googleapis:

```shell
# нужен путь api/proto/google/api

curl -sL https://raw.githubusercontent.com/googleapis/googleapis/master/google/api/annotations.proto -o api/proto/google/api/annotations.proto
curl -sL https://raw.githubusercontent.com/googleapis/googleapis/master/google/api/http.proto -o api/proto/google/api/http.proto
```

## Шаг 2. Теперь добавляем разметку маршрутов HTTP в proto
`api/proto/auth/auth.proto`
```proto
import "google/api/annotations.proto";

service AuthService {
  rpc SignIn (SignInRequest) returns (SignInResponse) {
    option (google.api.http) = {
      post: "/v1/auth/signin"
      body: "*"
    };
  }
  rpc SignUp (SignUpRequest) returns (SignUpResponse) {
    option (google.api.http) = {
      post: "/v1/auth/signup"
      body: "*"
    };
  }
  rpc SignOut (SignOutRequest) returns (SignOutResponse) {
    option (google.api.http) = {
      post: "/v1/auth/signout"
      body: "*"
    };
  }
  rpc AuthRefresh (AuthRefreshRequest) returns (AuthRefreshResponse) {
    option (google.api.http) = {
      post: "/v1/auth/refresh"
      body: "*"
    };
  }
}
```
`api/proto/post/post.proto`
```proto
import "google/api/annotations.proto";

service PostService {
  rpc ListPosts (ListPostsRequest) returns (ListPostsResponse) {
    option (google.api.http) = {
      get: "/v1/posts" // ?page=1&size=20 автоматически смаппятся в поля запроса
    };
  }
  rpc GetPost (GetPostRequest) returns (GetPostResponse) {
    option (google.api.http) = {
      get: "/v1/posts/{post_id}" // {post_id} возьмётся из URL
    };
  }
  rpc CreatePost (CreatePostRequest) returns (CreatePostResponse) {
    option (google.api.http) = {
      post: "/v1/posts"
      body: "*"
    };
  }
  rpc UpdatePost (UpdatePostRequest) returns (UpdatePostResponse) {
    option (google.api.http) = {
      put: "/v1/posts/{post_id}"
      body: "*"
    };
  }
  rpc DeletePost (DeletePostRequest) returns (DeletePostResponse) {
    option (google.api.http) = {
      delete: "/v1/posts/{post_id}"
    };
  }
}
```

## Шаг 3. Меняем Makefile

*Важно* из proto-файлов проекта удаляем/комментируем старые блоки service

```Make
# Ищем только наши .proto, игнорируя google/api
PROTO_FILES=$(shell find ./$(PROTO_DIR) -path ./$(PROTO_DIR)/google -prune -o -name "*.proto" -print)

gen-proto:
	@echo "🔄 Start..."
	mkdir -p $(PKG_DIR)
	@for file in $(PROTO_FILES); do \
		echo "📦 Compile $$file..."; \
		protoc --proto_path=$(PROTO_DIR) \
		       --go_out=$(PKG_DIR) --go_opt=paths=source_relative \
		       --go-grpc_out=$(PKG_DIR) --go-grpc_opt=paths=source_relative \
		       --grpc-gateway_out=$(PKG_DIR) --grpc-gateway_opt=paths=source_relative \
		       $$file; \
	done
	@echo "✅ Done! All files in /$(PKG_DIR)"
```
потом 
```shell
make gen-proto
```

*Ремарка*. Как добавлять новые .proto файлы в будущем (например, comment.proto)
Сразу пишем новый файл только в новом формате (с import "google/api/annotations.proto"; и блоком option (google.api.http)).
Старый формат без option (google.api.http) больше никогда не нужен — он просто не умел описывать HTTP-маршруты. Новый вариант обратной совместим: protoc из одного и того же описания сгенерирует тебе сразу и обычный gRPC-сервер (comment_grpc.pb.go), и HTTP-гейтвей (comment.pb.gw.go).

## Шаг 4. Добавляем в main чтобы всё заработало

Блок import'а
```Go
...
"github.com/grpc-ecosystem/grpc-gateway/v2/runtime"
"net/http"
"google.golang.org/grpc/credentials/insecure"
...
```

если вдруг будет ругаться что runtime не знает, сдлеелай
```shell
go get github.com/grpc-ecosystem/grpc-gateway/v2/runtime
```

далее, теперь уже переходим к колдунству с http-сервером. Там же, найди строку отключения серверва `<-ctx.Done()` и вставь перед ней
```Go
...
	gwMux := runtime.NewServeMux()
	dialOpts := []grpc.DialOption{grpc.WithTransportCredentials(insecure.NewCredentials())}

	if err := auth.RegisterAuthServiceHandlerFromEndpoint(ctx, gwMux, grpcAddr, dialOpts); err != nil {
		log.Fatalf("[GATEWAY]: Failed to register auth gateway: %v", err)
	}
	if err := posts.RegisterPostServiceHandlerFromEndpoint(ctx, gwMux, grpcAddr, dialOpts); err != nil {
		log.Fatalf("[GATEWAY]: Failed to register post gateway: %v", err)
	}

	httpAddr := mustHaveEnv("HTTP_ADDR")
	httpServer := &http.Server{
		Addr:    httpAddr,
		Handler: gwMux,
	}

	go func() {
		log.Printf("🌐[HTTP]: HTTP gateway is started on %s", httpAddr)
		if err := httpServer.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("[HTTP]: Failed to serve: %v", err)
		}
	}()
```
далее, чуть ниже, ПЕРЕД непосредственно остановкой gRPC-сервера `grpcServer.GraceFulStop()` вставь остановку уже http:
```Go
	shutdownCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := httpServer.Shutdown(shutdownCtx); err != nil {
		log.Printf("[HTTP]: Shutdown error: %v", err)
	}
```
Кроме того, не забудь в .env(и .env.example) добавить HTTP_ADDR=:8080 а то не взлетит

# Шаг 5. Правим лимитер.
Дело в том, что при такой переадресации, из http в gRPC, для него все адреса будут 127.0.0.1 и rate_limiter быстро всем отказывать начнёт(brute_force это не касается). А именно: grpc-gateway автоматически кладёт реальный IP клиента в gRPC-метадату x-forwarded-for
Посему, открываем `internal/delivery/grpc/interceptors/rate_limiter.go`
```Go
// секция import
...
"google.golang.org/grpc/metadata"
"strings"
...

func (u *UnaryRateLimiterInterceptor) UnaryServerInterceptor(ctx context.Context, req any, info *grpc.UnaryServerInfo, handler grpc.UnaryHandler) (any, error) {
	clientIP := extractClientIP(ctx)
	if clientIP == "" {
		return nil, status.Error(codes.Internal, "Failed to get client IP")
	}

	allowed, err := u.Allow(ctx, clientIP)
...
func extractClientIP(ctx context.Context) string {
	// whether it comes from gRPC
	if md, ok := metadata.FromIncomingContext(ctx); ok {
		if xff := md.Get("x-forwarded-for"); len(xff) > 0 && xff[0] != "" {
			// parse queue
			parts := strings.Split(xff[0], ",")
			return strings.TrimSpace(parts[0])
		}
	}

	// no headers so it's just gprc
	p, ok := peer.FromContext(ctx)
	if !ok || p.Addr == nil {
		return ""
	}
	host, _, err := net.SplitHostPort(p.Addr.String())
	if err != nil {
		return p.Addr.String()
	}
	return host
}
```

Теперь проверяем `make run` должно всё заработать. Открываем другой терминал, эмулируем запрос
```shell
curl -X POST http://localhost:8080/v1/auth/signup   -H "Content-Type: application/json"   -d '{"user_name": "testuser", "user_password": "password123", "user_identify_string": "chrome-pc"}'
```
если возникли ошибки вида `internal` см секцию TroubleShooting

# Шаг 6. Swagger
Сперва поправим docker-compose:
```yaml
  swagger:
    image: swaggerapi/swagger-ui
    container_name: my-post-swagger
    ports:
      - "8081:8080"
    environment:
      SWAGGER_JSON: /foo/api.swagger.json
    volumes:
      - ./docs/swagger:/foo
```
это чтобы был UI(сам openai для него мы поставили в самом начале)
потом лезем ручонками в Makefile:
```Makefile
SWAGGER_DIR=docs/swagger

gen-proto:
	@echo "🔄 Start..."
	mkdir -p $(PKG_DIR) $(SWAGGER_DIR)
	protoc --proto_path=$(PROTO_DIR) \
	       --openapiv2_out=$(SWAGGER_DIR) \
	       --openapiv2_opt=allow_merge=true,merge_file_name=api \
	       $(PROTO_FILES)
	@for file in $(PROTO_FILES); do \
		echo "📦 Compile $$file..."; \
		protoc --proto_path=$(PROTO_DIR) \
		       --go_out=$(PKG_DIR) --go_opt=paths=source_relative \
		       --go-grpc_out=$(PKG_DIR) --go-grpc_opt=paths=source_relative \
		       --grpc-gateway_out=$(PKG_DIR) --grpc-gateway_opt=paths=source_relative \
		       $$file; \
	done
	@echo "✅ Done!"
```
потом останавливаем docker если был запущен `make docker-down`

# TroubleShooting
если при `make migrate-up` выдаются ошибки вида unknown postgres значит он не установлен, попробуй
```shell
go install -tags 'postgres' github.com/golang-migrate/migrate/v4/cmd/migrate@latest
```
