
# Шаг 1. Добавь аннотацию безопасности в .proto

Открой любой из твоих .proto файлов (например, api/proto/post/post.proto), добавь один импорт и блок option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_swagger):
```proto
syntax = "proto3";

package posts;

option go_package = "my-post/pkg/post;posts";

import "google/protobuf/timestamp.proto";
import "google/api/annotations.proto";
// new import
import "protoc-gen-openapiv2/options/annotations.proto";

// Authorization:
option (grpc.gateway.protoc_gen_openapiv2.options.openapiv2_swagger) = {
  security_definitions: {
    security: {
      key: "BearerAuth"
      value: {
        type: TYPE_API_KEY
        in: IN_HEADER
        name: "Authorization"
        description: "Введи: Bearer <твой_access_token>"
      }
    }
  }
  security: {
    security_requirement: {
      key: "BearerAuth"
    }
  }
};
```
# шаг 2. Копируем нужные файлы
```shell
mkdir -p api/proto/protoc-gen-openapiv2/options
cp $(find $(go env GOPATH)/pkg/mod -path "*/protoc-gen-openapiv2/options/*.proto") api/proto/protoc-gen-openapiv2/options/
```
обновляем Makefile(чтобы эти proto не компилировались)
```Makefile
PROTO_FILES=$(shell find ./$(PROTO_DIR) \( -path ./$(PROTO_DIR)/google -o -path ./$(PROTO_DIR)/protoc-gen-openapiv2 \) -prune -o -name "*.proto" -print)
```

# Шаг 3. Победа разума над неживой природой
```shell
make gen-proto
```
