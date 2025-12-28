# CLAUDE.md

This file provides guidance to Claude Code when working with this repository.

## Project Overview

**mik-sdk** - Portable WASI HTTP SDK using Component Composition.

Write handlers once, run on wasmtime serve, Spin, wasmCloud, or any WASI-compliant runtime.

## Project Status

**v0.1.0 - Initial Release** (December 2025)

This is an experimental learning project exploring WASI P2, WAC composition, and component model patterns. The API may evolve between releases.

### What This Project Is

- An **experimental exploration** of WASI P2, WAC composition, and component model
- A **learning project** demonstrating Rust 2024, proc-macros, and WASI architecture
- A **reference implementation** for understanding component composition patterns

### What This Project Is NOT

- A production framework seeking broad adoption
- Production-ready for external teams

## Architecture (v0.1.0)

**Two-component architecture** for WASI HTTP portability:

```
┌─────────────────────────────────────────────────────────┐
│  Your Handler Component                                 │
│  - Uses mik_sdk::prelude::*                             │
│  - Exports mik:core/handler interface                   │
└─────────────────────────────────────────────────────────┘
                          ↓ compose with
┌─────────────────────────────────────────────────────────┐
│  Bridge Component (mik-bridge)                          │
│  - Translates WASI HTTP to mik handler                  │
│  - Handles request/response conversion                  │
└─────────────────────────────────────────────────────────┘
                          ↓ runs on
┌─────────────────────────────────────────────────────────┐
│  Any WASI HTTP Runtime (Spin, wasmCloud, wasmtime)      │
└─────────────────────────────────────────────────────────┘
```

### Component Roles

| Component   | Purpose                                | Exports                      | Imports             |
| ----------- | -------------------------------------- | ---------------------------- | ------------------- |
| **Handler** | Your business logic + JSON/time/random | `mik:core/handler`           | WASI clocks, random |
| **Bridge**  | WASI HTTP adapter                      | `wasi:http/incoming-handler` | `mik:core/handler`  |

### Key Design: Pure Rust + Native WASI

- **JSON**: Pure Rust (miniserde) - no WASI equivalent exists
- **Time**: Native `wasi:clocks/wall-clock` on WASM, `std::time` on native
- **Random**: Native `wasi:random/random` on WASM, `getrandom` on native
- **HTTP Client**: Native `wasi:http/outgoing-handler` (opt-in via `http-client` feature)

## Project Structure

```
mik-sdk/
├── mik-sdk/           # SDK crate - Request, json, time, random, macros
├── mik-sdk-macros/    # Proc-macro crate (routes!, ok!, error!, derive macros)
├── mik-sql/           # SQL query builder crate (standalone)
├── mik-sql-macros/    # SQL proc-macro crate
├── mik-bridge/        # WASM component - WASI HTTP translation layer
├── mik-wit/           # Shared WIT interface definitions (v0.1.0)
├── examples/          # Example handlers (hello-world, crud-api, auth-api, external-api)
├── docs/              # Public documentation site (Astro/Starlight)
└── tests-integration/ # Integration tests
```

## Technology Stack (2025)

| Tool              | Purpose                     |
| ----------------- | --------------------------- |
| `cargo-component` | Build WASM components       |
| `wac`             | Compose components          |
| `wit-bindgen`     | Generate Rust from WIT      |
| `wasm-tools`      | Validate/inspect components |

**Target:** `wasm32-wasip2` (WASI Preview 2)
**Runtime:** wasmtime serve, Spin, wasmCloud
**Rust:** 1.89+ (Edition 2024)

## Building & Testing

```bash
# Build all crates
cargo build --all

# Run all tests (415+ unit tests)
cargo test --all

# Run specific crate tests
cargo test -p mik-sdk
cargo test -p mik-sql
cargo test -p mik-sdk-macros

# Run benchmarks
cargo bench -p mik-sdk
cargo bench -p mik-sql

# Lint and format
cargo fmt
cargo clippy --all
```

## Building WASM Components

```bash
# Build bridge component
cd mik-bridge && cargo component build --release

# Build example handler
cd examples/hello-world && cargo component build --release

# Compose components
wac plug mik-bridge.wasm --plug handler.wasm -o service.wasm
```

## Running Components

```bash
# wasmtime (requires -S cli=y for std support)
wasmtime serve -S cli=y service.wasm
```

## Handler Template

```rust
#[allow(warnings)]
mod bindings;

use bindings::exports::mik::core::handler::{self, Guest, Response};
use mik_sdk::prelude::*;

// ---- Type: JSON body/response ----
#[derive(Type)]
pub struct HelloResponse {
    pub greeting: String,
    pub name: String,
}

// ---- Path: URL path parameters ----
#[derive(Path)]
pub struct HelloPath {
    pub name: String,  // matches {name} in route
}

// ---- Query: URL query parameters ----
#[derive(Query)]
pub struct SearchQuery {
    pub q: Option<String>,       // optional
    #[field(default = 1)]
    pub page: u32,               // default: 1
    #[field(default = 10)]
    pub limit: u32,              // default: 10
}

// Routes with typed inputs
routes! {
    GET "/" => home,
    GET "/hello/{name}" => hello(path: HelloPath) -> HelloResponse,
    GET "/search" => search(query: SearchQuery),
}

fn home(_req: &Request) -> Response {
    ok!({ "message": "Hello!" })
}

fn hello(path: HelloPath, _req: &Request) -> Response {
    ok!({
        "greeting": format!("Hello, {}!", path.name),
        "name": path.name
    })
}

fn search(query: SearchQuery, _req: &Request) -> Response {
    ok!({
        "query": query.q,
        "page": query.page,
        "limit": query.limit
    })
}
```

## Core Macros

```rust
use mik_sdk::prelude::*;

ok!({ "data": value })           // 200 OK with JSON
error! { status: 404, ... }      // RFC 7807 error response
routes! { GET "/" => handler }   // Define routes with typed inputs
```

## JSON (Pure Rust - miniserde)

```rust
use mik_sdk::json;

// Build JSON
let value = json::obj()
    .set("name", json::str("Alice"))
    .set("age", json::int(30));

// Parse JSON (lazy - no tree built until needed)
let parsed = json::try_parse(bytes).unwrap();

// Extract values with lazy scanning (~33x faster than tree traversal)
let name = parsed.path_str(&["user", "name"]);           // Option<String>
let age = parsed.path_int(&["user", "age"]);             // Option<i64>
let score = parsed.path_float(&["metrics", "score"]);    // Option<f64>
let active = parsed.path_bool(&["user", "active"]);      // Option<bool>
let exists = parsed.path_exists(&["user", "email"]);     // bool
let is_null = parsed.path_is_null(&["user", "deleted"]); // bool

// With defaults
let name = parsed.path_str_or(&["user", "name"], "Anonymous");
let age = parsed.path_int_or(&["user", "age"], 0);
```

### ToJson Trait (Type Inference)

Variables work directly in `json!` and `ok!` macros - no type hints needed:

```rust
ok!({
    "name": name,       // String -> JSON string
    "age": age,         // i32 -> JSON integer
    "tags": tags,       // Vec<&str> -> JSON array
    "score": score      // Option<f64> -> JSON number or null
})

// Type hints still work for explicit control
ok!({ "count": int(items.len()) })
```

## Time

Uses `wasi:clocks/wall-clock` on WASM, `std::time` on native (automatic).

```rust
use mik_sdk::time;

let secs = time::now();           // Unix timestamp (seconds)
let ms = time::now_millis();      // Milliseconds
let iso = time::now_iso();        // "2025-01-16T10:30:00Z"
```

## Random

Uses `wasi:random/random` on WASM, `getrandom` crate on native (automatic).

```rust
use mik_sdk::random;

let id = random::uuid();          // "550e8400-e29b-41d4-a716-446655440000"
let token = random::hex(32);      // 64 hex chars (32 bytes)
let bytes = random::bytes(16);    // Vec<u8> of 16 random bytes
let num = random::u64();          // Random u64
```

## Logging

```rust
use mik_sdk::log;

// Structured logging (JSON to stderr)
log!(info, "user created", id: user_id, email: &email);
log!(error, "failed to fetch", url: &url, status: resp.status);

// Format-string logging
log::info!("User {} logged in", user_id);
log::debug!("Debug: {:?}", data);  // Compiled out in release
```

## DX Macros

```rust
// Early return validation
guard!(!name.is_empty(), 400, "Name required");

// Unwrap Option/Result or return error
let user = ensure!(find_user(id), 404, "User not found");

// Response shortcuts
created!("/users/123", { "id": "123" })
accepted!()
no_content!()
redirect!("/new-path")
bad_request!("Invalid format")
not_found!("User not found")
conflict!("Already exists")
forbidden!("Access denied")
```

## Error Types

```rust
use mik_sdk::typed::{ParseError, ValidationError};

// ParseError variants
ParseError::MissingField { field }
ParseError::InvalidFormat { field, value }
ParseError::TypeMismatch { field, expected }
ParseError::Custom { field, message }

// ValidationError variants
ValidationError::Min { field, min }
ValidationError::Max { field, max }
ValidationError::Pattern { field, pattern }
ValidationError::Format { field, expected }
ValidationError::Custom { field, constraint, message }

// Nested error context
let err = ParseError::missing("city").with_path("address");
// err.field() => "address.city"
```

## Feature Flags

```toml
[dependencies]
mik-sdk = { version = "0.1", features = ["http-client"] }
```

| Feature       | Default | Description                                             |
| ------------- | ------- | ------------------------------------------------------- |
| `sql`         | Yes     | SQL query builder macros (sql_read!, sql_create!, etc.) |
| `http-client` | No      | HTTP client with `.send()` method                       |

## HTTP Client (opt-in)

```toml
mik-sdk = { version = "0.1", features = ["http-client"] }
```

```rust
// Simple GET request
let response = fetch!(GET "https://api.example.com/users")
    .send()?;

// POST with JSON body
let response = fetch!(POST "https://api.example.com/users", json: {
    "name": "Alice",
    "email": "alice@example.com"
}).send()?;

// With headers and timeout
let response = fetch!(GET "https://api.example.com/protected",
    headers: { "Authorization": format!("Bearer {}", token) },
    timeout: 5000
).send()?;

// SSRF protection for user-provided URLs
let response = fetch!(GET &user_provided_url)
    .deny_private_ips()  // Blocks localhost, 10.x, 192.168.x, etc.
    .send()?;
```

## SQL CRUD Macros

```rust
// Read (SELECT)
let (sql, params) = sql_read!(users {
    select: [id, name, email],
    filter: { active: true },
    order: name,
    limit: 10,
});

// Create (INSERT)
let (sql, params) = sql_create!(users {
    name: str(name),
    email: str(email),
    returning: [id],
});

// Update
let (sql, params) = sql_update!(users {
    set: { name: str(new_name) },
    filter: { id: int(user_id) },
});

// Delete
let (sql, params) = sql_delete!(users {
    filter: { id: int(user_id) },
});

// SQLite dialect
let (sql, params) = sql_read!(sqlite, users { ... });
```

**Filter Operators:** `$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$like`, `$ilike`, `$starts_with`, `$ends_with`, `$contains`, `$between`, `$and`, `$or`, `$not`

## Request Helpers

```rust
req.param("id")                  // Option<&str> - path param
req.query("page")                // Option<&str> - query param
req.query_all("tag")             // &[String] - all values
req.header("content-type")       // Option<&str> - header
req.header_all("set-cookie")     // &[String] - all values
req.trace_id()                   // Option<&str> - x-trace-id header
req.body()                       // Option<&[u8]> - raw bytes
req.text()                       // Option<&str> - as UTF-8
req.json_with(json::try_parse)   // Option<JsonValue>
req.is_json()                    // bool - Content-Type is JSON
req.is_html()                    // bool - Content-Type is HTML
req.is_form()                    // bool - Content-Type is form
req.accepts("json")              // bool - Accept header contains mime
req.form("name")                 // Option<&str>
req.form_all("tags")             // &[String]
req.has_body()                   // bool - True if non-empty
req.content_type()               // Option<&str>
```

## WIT Interfaces (v0.1.0)

```wit
package mik:core@0.1.0;

interface handler {
    enum method { get, post, put, patch, delete, head, options }

    record request-data {
        method: method,
        path: string,
        headers: list<tuple<string, string>>,
        body: option<list<u8>>,
    }

    record response {
        status: u16,
        headers: list<tuple<string, string>>,
        body: option<list<u8>>,
    }

    handle: func(req: request-data) -> response;
}
```

## Workflow Rules

1. **Always run tests** before committing (`cargo test --all`)
2. **Run clippy** to catch issues (`cargo clippy --all`)
3. **Format code** before committing (`cargo fmt`)
4. **Update CHANGELOG.md** when adding significant features

## Development Guidelines

### Code Style

- Follow Rust 2024 edition idioms
- Use `cargo fmt` before committing
- Run `cargo clippy --all` and address warnings
- Add tests for new functionality
- Keep commits atomic and descriptive

### Commit Messages

Use conventional commits:

```
feat(sdk): add new response macro
fix(sql): correct cursor pagination for DESC sort
docs: update README examples
chore: update dependencies
```

## Constraints

### DO

- Use WASI P2 (`wasm32-wasip2`)
- Use WAC for composition
- Use `wit-bindgen` for bindings
- Use `cargo-component` for building
- Keep composed components small (~230KB release, target <300KB)

### DON'T

- Add validation (users use `garde`)
- Add authentication/authorization (handled by infrastructure)
- Worry about backward compatibility yet (experimental phase)

### LIBRARY POLICY

- **mik-sdk/** - miniserde for JSON. No other heavy dependencies.

### QUERY/CRUD POLICY

- **One query per table per request** - CRUD macros must generate at most one query per table
- **No N+1 queries** - Per-row queries are forbidden
- **Batch related data** - Related data must be loaded via batched `WHERE id IN (...)` queries

## Scripting Policy

For complex file operations, refactoring, or multi-step tasks:

- **Prefer writing Python scripts** over manual bash commands
- Use `uv run script.py` to execute (uv is available in this environment)
- Python handles Windows path issues and complex logic better than bash on Windows
- Delete scripts after use if they're one-off tasks

## Public API Reference

### Modules (via `mik_sdk::prelude::*`)

| Module        | Purpose                                      |
| ------------- | -------------------------------------------- |
| `json`        | JSON building and parsing                    |
| `time`        | UTC timestamps and ISO 8601                  |
| `random`      | UUIDs, tokens, random bytes                  |
| `log`         | Structured logging to stderr                 |
| `env`         | Environment variable access                  |
| `http_client` | Outbound HTTP requests                       |
| `status`      | HTTP status code constants                   |
| `query`       | Cursor, PageInfo, Value (with `sql` feature) |

### Types

| Type              | Purpose                                                         |
| ----------------- | --------------------------------------------------------------- |
| `Request`         | HTTP request wrapper                                            |
| `Method`          | HTTP method enum (Get, Post, Put, Patch, Delete, Head, Options) |
| `Id`              | Built-in single path parameter type                             |
| `ParseError`      | JSON/input parsing errors                                       |
| `ValidationError` | Field validation errors                                         |

### Derive Macros

| Macro              | Purpose                                |
| ------------------ | -------------------------------------- |
| `#[derive(Type)]`  | JSON body/response with OpenAPI schema |
| `#[derive(Query)]` | Query string parameters with defaults  |
| `#[derive(Path)]`  | URL path parameters                    |

### Response Macros

| Macro                              | Status | Purpose                      |
| ---------------------------------- | ------ | ---------------------------- |
| `ok!({ ... })`                     | 200    | JSON response                |
| `created!(location, { ... })`      | 201    | Created with Location header |
| `accepted!()`                      | 202    | Accepted                     |
| `no_content!()`                    | 204    | No Content                   |
| `redirect!(url)`                   | 302    | Redirect                     |
| `bad_request!(msg)`                | 400    | Bad Request                  |
| `forbidden!(msg)`                  | 403    | Forbidden                    |
| `not_found!(msg)`                  | 404    | Not Found                    |
| `conflict!(msg)`                   | 409    | Conflict                     |
| `error! { status, title, detail }` | any    | RFC 7807 Problem Details     |

### DX Macros

| Macro                                | Purpose                              |
| ------------------------------------ | ------------------------------------ |
| `guard!(condition, status, message)` | Early return if condition false      |
| `ensure!(expr, status, message)`     | Unwrap Option/Result or return error |
| `fetch!(METHOD url, ...)`            | Build HTTP client request            |
| `routes! { ... }`                    | Define routes with typed inputs      |
| `json!({ ... })`                     | Build JSON value                     |

### SQL Macros

| Macro                        | Purpose                                  |
| ---------------------------- | ---------------------------------------- |
| `sql_read!(table { ... })`   | SELECT query                             |
| `sql_create!(table { ... })` | INSERT query                             |
| `sql_update!(table { ... })` | UPDATE query                             |
| `sql_delete!(table { ... })` | DELETE query                             |
| `ids!(collection)`           | Extract field values for batched loading |
