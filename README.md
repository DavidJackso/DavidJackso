# David Gergiev · Go backend engineer

I build APIs and data services in Go and PostgreSQL. At **ODVA Digital Company**, my work has included an agribusiness ERP, payment integrations for self-service retail and sales analytics.

[Email](mailto:spwground@gmail.com) · [Telegram](https://t.me/gergievdavid) · [LinkedIn](https://www.linkedin.com/in/gergievdavid/)

## Selected work

### [Nerion](https://github.com/DavidJackso/Nerion) · Multi-tenant data platform

Each workspace gets a separate PostgreSQL schema. Users define tables and fields through the API, manage access with roles and API keys, and work with records through REST endpoints.

[Schema management](https://github.com/DavidJackso/Nerion/blob/main/internal/service/schema.go) · [Workspace membership](https://github.com/DavidJackso/Nerion/blob/main/internal/service/member.go) · [Nuxt client](https://github.com/DavidJackso/Nerion-Front)

### [K-Tify](https://github.com/DavidJackso/K-Tify) · Music streaming services

An HTTP gateway routes requests to Go services for authentication, tracks and playlists. I built this project to explore service boundaries, with gRPC contracts between services and a PostgreSQL database for each one.

[API gateway](https://github.com/DavidJackso/K-Tify/tree/main/Api-Gateway) · [Protobuf contracts](https://github.com/DavidJackso/K-Tify/tree/main/protos/protos)

### [Document service](https://github.com/DavidJackso/document-service) · Access control and caching

A Go API for files and JSON documents. Readers can access their own documents, public ones and those shared with them. Cached responses are keyed by reader, and writes invalidate the affected owner’s entries across readers.

[Cache implementation](https://github.com/DavidJackso/document-service/blob/main/internal/cache/lru.go) · [HTTP tests](https://github.com/DavidJackso/document-service/blob/main/internal/handler/api_test.go) · [OpenAPI](https://github.com/DavidJackso/document-service/blob/main/docs/openapi.yaml)

### [ESP-IDF Tools for Zed](https://github.com/DavidJackso/zed-esp-idf) · Embedded development

I built `espctl`, a Go CLI for working with ESP-IDF from the terminal or Zed. It checks the toolchain on Linux, macOS and Windows. On Linux and WSL2, it also creates projects, builds and flashes firmware, and opens a serial monitor.

## Starter kit

[go-template](https://github.com/DavidJackso/go-template) is my starting point for Go HTTP services with chi, pgx, migrations, JWT authentication, structured logs and graceful shutdown.
