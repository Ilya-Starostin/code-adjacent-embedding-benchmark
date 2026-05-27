# Seed topics

Use these as variation axes when generating pairs. Rotate across them so any batch covers a wide range.

## Languages

TypeScript, JavaScript, Python, Go, Java, Rust, C++, C#, Ruby, PHP, Swift, Kotlin, Scala, Elixir

## Frameworks / runtimes

Django, Flask, FastAPI, Express, NestJS, Vue, React, Svelte, Spring, Rails, Gin, Actix, .NET Core, Laravel, Phoenix, Quart, Tornado, gRPC, Celery, Apache Kafka, Redis, PostgreSQL, MongoDB, AWS Lambda, Kubernetes, Docker, Terraform

## Bug classes

- race condition / data race
- memory leak / unbounded growth
- null / undefined dereference
- SQL injection / NoSQL injection
- hardcoded secret / credential
- unbounded loop / Promise.allSettled / forEach over network
- unhandled rejection / swallowed exception
- missing auth check / IDOR
- stale cache / inconsistent cache invalidation
- off-by-one / boundary error
- type coercion / loose equality
- missing input validation
- log injection / sensitive data in logs
- insecure deserialization
- file-path traversal
- weak crypto / hardcoded IV / MD5/SHA1
- missing rate limit
- deadlock / lock ordering
- resource leak (file handles, sockets, DB connections)
- time-of-check / time-of-use
- HTTP method confusion (e.g. allowed_methods vs http_method_names)
- N+1 query
- inefficient algorithm (O(n²) where O(n) is achievable)
- broken access control (admin endpoint behind weak gate)
- improper error propagation
- silent retry without backoff
- timezone / DST bug
- floating-point comparison
- shared mutable state across requests
- secret leaked via error message
- CSRF / SSRF
- regex catastrophic backtracking
- bad concurrency primitive (mutex held during I/O)
- improperly disposed resource on error path
- DI / IoC misconfiguration

## File path patterns (use as templates when fabricating locations)

- `src/services/{domain}/{file}.ts:LINE`
- `internal/handlers/{handler}.go:LINE`
- `apps/{app}/views/{view}.py:LINE`
- `pkg/{pkg}/{file}.rs:LINE`
- `web/controllers/{name}_controller.rb:LINE`
- `lib/{module}/{file}.ex:LINE`
- `src/main/java/com/{org}/{pkg}/{Class}.java:LINE`
- `cmd/{tool}/main.go:LINE`
- `app/repos/{name}.ts:LINE`
- `services/{name}-service/src/{file}.ts:LINE`

## Identifier styles

Mix `snake_case`, `camelCase`, `PascalCase`, `kebab-case` (file names only), `SCREAMING_CASE` (constants). Use back-ticks around inline identifiers — that's what the production tool does.

## Line numbers

Use realistic numbers: most defects in real code-review tools land between line 12 and line 800. Avoid round-100 numbers exclusively (no `line 100, line 200, ...` patterns). Include single-line and range refs (`lines 37-65`).
