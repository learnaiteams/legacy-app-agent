---
title: Legacy App Agent — Project Summary
date: 2026-12-31
version: 1.0
audience: Engineering Team, Architects, Stakeholders
---

# Legacy App Agent — Project Summary

## 1. Executive Summary

Legacy App Agent is a two-component workshop repository. `legacy-shop/` is a deliberately messy Java 21/Quarkus 3.15.1 e-commerce REST API backed by SQLite. `shopmaster-agent/` is a Python LangChain/LangGraph agent that connects to that API, cleans inconsistent legacy responses, exposes eight customer-operations tools natively or through MCP, and provides terminal/Streamlit chat interfaces.

The repository demonstrates how an agent can safely operate an unreliable enterprise-style API. `ShopMasterClient` centralizes custom-session auth, rate-limit handling, retries, response-format parsing, and uncertain-write handling. `create_order` and `update_order_status` are write tools and pause for human approval through `HumanInTheLoopMiddleware`.

## 2. Architecture Overview

![C4 Context Diagram](diagrams/c4-context.drawio.png)

The repository has two deployable components:

- `legacy-shop/`: Quarkus REST resources, `LegacyFilter`, `AuthStore`, `Db`, deterministic dirty seed data, and SQLite.
- `shopmaster-agent/`: LangChain `create_agent`, Groq main LLM, optional Google fallback, native tools, optional MCP server, `ShopMasterClient`, parsers/models, terminal UI, and Streamlit UI.

The user interacts with terminal or browser chat. The agent reasons with the LLM, calls tools, and reaches `legacy-shop` over HTTP with the custom `X-SM-Session` header. The Java API reads/writes SQLite. Raw legacy responses return through the Python client, where parsers convert dirty values into typed Pydantic models.

Evidence:

- `README.md`
- `legacy-shop/README.md`
- `shopmaster-agent/README.md`
- `shopmaster-agent/agent/agent.py`
- `shopmaster-agent/shopmaster/client.py`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/LegacyFilter.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java`

## 3. Processing Pipeline

![Processing Pipeline Diagram](diagrams/processing-pipeline.drawio.png)

1. `run_agent.py` or `app.py` receives a user question.
2. `build_agent()` in `shopmaster-agent/agent/agent.py` creates the LangChain agent.
3. The LLM selects a tool from native LangChain tools or MCP-loaded tools.
4. `shopmaster-agent/shopmaster/operations.py` executes one of eight operations.
5. `ShopMasterClient` logs in, refreshes/custom-session tokens, throttles calls, retries reads, and sends HTTP.
6. `legacy-shop` `LegacyFilter` validates `X-SM-Session`, rate limits, adds latency/chaos, and forwards requests.
7. Java resource classes execute HTTP behavior and use `Db`/JDBC against SQLite.
8. Raw JSON, XML, CSV, pipe-text, or JSON-labelled-as-HTML returns to Python.
9. `shopmaster/parsers.py` cleans values and `models.py` creates typed Pydantic objects.
10. `@safe` returns a stable JSON envelope; the agent returns structured `AgentAnswer`.

For write tools, `HumanInTheLoopMiddleware` pauses before `create_order` or `update_order_status`. A human approves or rejects, then the agent resumes.

## 4. Core Components

![Component Relationships Diagram](diagrams/component-relationships.drawio.png)

### Legacy Shop

| Component | Responsibility | Evidence |
|---|---|---|
| `AuthResource` | `GET /legacy/ping.do`, `POST /legacy/login.do` | `legacy-shop/src/main/java/com/codebasics/legacyshop/AuthResource.java` |
| `AuthStore` | One shared account, one live token, token TTL | `legacy-shop/src/main/java/com/codebasics/legacyshop/AuthStore.java` |
| `LegacyFilter` | `X-SM-Session`, rate limiting, latency, random 500s | `legacy-shop/src/main/java/com/codebasics/legacyshop/LegacyFilter.java` |
| `ProductResource` | Product list/detail, inconsistent keys/prices | `legacy-shop/src/main/java/com/codebasics/legacyshop/ProductResource.java` |
| `CustomerResource` | Customer search, JSON array labelled text/html | `legacy-shop/src/main/java/com/codebasics/legacyshop/CustomerResource.java` |
| `InventoryResource` | CSV inventory/stock | `legacy-shop/src/main/java/com/codebasics/legacyshop/InventoryResource.java` |
| `OrderResource` | Create/list/detail/status, XML, status mutation | `legacy-shop/src/main/java/com/codebasics/legacyshop/OrderResource.java` |
| `Db` | SQLite connection, schema startup, query/update helpers, write lock | `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java` |
| `Seeder` | Deterministic dirty data with `Random(42)` | `legacy-shop/src/main/java/com/codebasics/legacyshop/Seeder.java` |
| `Money` | Dirty price parsing and formatting | `legacy-shop/src/main/java/com/codebasics/legacyshop/Money.java` |
| `R` | Response helper methods and lenient parsing | `legacy-shop/src/main/java/com/codebasics/legacyshop/R.java` |

### ShopMaster Agent

| Component | Responsibility | Evidence |
|---|---|---|
| `agent/agent.py` | `create_agent`, prompt, approval middleware, fallback, structured `AgentAnswer` | `shopmaster-agent/agent/agent.py` |
| `agent/llm.py` | Groq main model and optional Google fallback | `shopmaster-agent/agent/llm.py` |
| `tools/shop.py` | Native LangChain tool adaptation | `shopmaster-agent/tools/shop.py` |
| `mcp_server/server.py` | FastMCP server, same operations, annotations/resource | `shopmaster-agent/mcp_server/server.py` |
| `shopmaster/operations.py` | Eight tools, schemas, write names, duplicate-order safety net | `shopmaster-agent/shopmaster/operations.py` |
| `shopmaster/client.py` | Legacy HTTP/auth/retry/rate-limit adapter | `shopmaster-agent/shopmaster/client.py` |
| `shopmaster/parsers.py` | Dirty value parsing and raw response mapping | `shopmaster-agent/shopmaster/parsers.py` |
| `shopmaster/models.py` | Pydantic typed models and status enum | `shopmaster-agent/shopmaster/models.py` |
| `shopmaster/envelope.py` | Stable `ok/data` or `ok/error` JSON envelope | `shopmaster-agent/shopmaster/envelope.py` |
| `run_agent.py` | Terminal native/MCP chat and approval resume | `shopmaster-agent/run_agent.py` |
| `app.py` | Streamlit UI, streaming, tables, approval buttons | `shopmaster-agent/app.py` |

## 5. API Contracts and Message Schemas

### Legacy API

The REST base path is `/legacy`.

| Endpoint | Method | Response behavior |
|---|---|---|
| `/ping.do` | GET | Text `PONG`, no auth |
| `/login.do` | POST form | Pipe text `OK|token|expiry` or `FAIL|reason`, HTTP 200 |
| `/products.do` | GET | JSON list with lowercase keys, 1-based `pg/sz` |
| `/product/{id}` | GET | JSON detail with UPPER_CASE keys and cents/raw price |
| `/customers.do` | GET | Bare JSON array labelled `text/html` |
| `/inventory.do` | GET | CSV with CRLF |
| `/orders.do` | GET | JSON list with offset `start/count` |
| `/orders.do` | POST | JSON success/validation response; stock short is text 409 |
| `/order.do` | GET | XML detail; missing order is HTTP 200 `<error>` |
| `/order-status.do` | GET/POST | Text `OK` or `ERR:<CODE>`, always HTTP 200 |

Evidence:

- `legacy-shop/README.md`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/AuthResource.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/ProductResource.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/CustomerResource.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/InventoryResource.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/OrderResource.java`

### Agent Tool Contracts

Eight operations are exposed:

- Read: `search_products`, `get_product`, `check_stock`, `find_customer`, `list_orders`, `get_order`
- Write: `create_order`, `update_order_status`

The tool schemas come from Python type hints and Pydantic `Field` descriptions. Tool descriptions come from docstrings. Every tool returns a JSON string with `{"ok": true, "data": ...}` or `{"ok": false, "error": {...}}`.

Evidence:

- `shopmaster-agent/shopmaster/operations.py`
- `shopmaster-agent/shopmaster/models.py`
- `shopmaster-agent/shopmaster/envelope.py`
- `shopmaster-agent/tools/shop.py`
- `shopmaster-agent/mcp_server/server.py`

## 6. Infrastructure and Deployment

![Deployment Diagram](diagrams/deployment.drawio.png)

### Legacy Shop Container

`legacy-shop/Dockerfile` uses Maven 3.9 + Eclipse Temurin 21 for build and Eclipse Temurin 21 JRE for runtime. It packages the Quarkus application, sets `SHOP_DB_PATH=/data/shop.db`, exposes 8080, and runs `java -jar /app/quarkus-run.jar`.

`legacy-shop/docker-compose.yml`:

- builds the `legacy-shop` service
- maps host 8080 to container 8080
- mounts `shop-data:/data`
- sets auth/rate/chaos variables
- has a TCP healthcheck

### Agent Container

`shopmaster-agent/Dockerfile` uses Python 3.12.10 slim and uv 0.6.14. It installs from `pyproject.toml`/`uv.lock` with `uv sync --frozen --no-dev`, runs as a non-root user, exposes 8501, healthchecks Streamlit, and starts `streamlit run app.py`.

`shopmaster-agent/docker-compose.yml`:

- includes `../legacy-shop/docker-compose.yml`
- builds/runs `agent`
- maps host 8501
- loads optional `.env`
- sets `SHOPMASTER_BASE_URL=http://legacy-shop:8080/legacy`
- waits for `legacy-shop` health

The agent container reaches the shop by Docker Compose service name `legacy-shop`, not localhost.

## 7. Extension Patterns

### Add a new read operation

1. Add a function in `shopmaster-agent/shopmaster/operations.py`.
2. Use type hints/Pydantic `Field` descriptions and a clear docstring.
3. Add it to `READ_OPERATIONS`.
4. `tools/shop.py` automatically creates a native LangChain tool from `ALL_OPERATIONS`.
5. `mcp_server/server.py` registers read operations with read-only annotations.
6. Add tests in `shopmaster-agent/tests/`.

### Add a new write operation

1. Define the operation and add it to `WRITE_OPERATIONS`.
2. Add the function name to `WRITE_TOOL_NAMES` automatically through the set comprehension.
3. `build_agent()` interrupts every write-tool name through `HumanInTheLoopMiddleware`.
4. MCP annotations must classify it as write/destructive/non-idempotent.
5. Add approval and uncertainty tests.

### Add a legacy endpoint

1. Add/modify a JAX-RS resource in `legacy-shop/src/main/java/com/codebasics/legacyshop/`.
2. Preserve the intentional legacy response behavior if this is a workshop fixture.
3. Add a `ShopMasterClient` method and parser/model mapping.
4. Add an operation/tool contract.
5. Add native/MCP tests and live API tests.

## 8. Rules and Anti-Patterns

### Rules

- The LLM never sees raw legacy prices, booleans, XML, CSV, or status numbers; parsers clean these first.
- `ShopMasterClient` is the only intended place that knows legacy HTTP behavior.
- `create_order` and `update_order_status` require human approval.
- Tool behavior classification is by what the tool does, not HTTP verb.
- Writes are never blindly retried after uncertainty.
- `@safe` ensures tools return JSON envelopes instead of raising.

### Anti-patterns

- Do not put legacy HTTP details in `agent/agent.py`, UI code, or prompt text.
- Do not call a write tool with guessed customer/SKU/quantity values.
- Do not retry create-order blindly after timeout/500.
- Do not assume `order-status.do` is read-only because it supports GET.
- Do not treat `IN_STOCK` legacy flag as authoritative; use `check_stock`.
- Do not assume a response `Content-Type` is truthful.

## 9. Dependencies

### Java

| Dependency | Version/source | Role |
|---|---|---|
| Quarkus REST | 3.15.1 BOM | JAX-RS REST API |
| Quarkus REST Jackson | 3.15.1 BOM | JSON serialization |
| sqlite-jdbc | 3.46.1.0 | SQLite JDBC |
| Maven compiler plugin | 3.13.0 | Java 21 compilation |

Evidence: `legacy-shop/pom.xml`.

### Python

| Dependency | Version | Role |
|---|---|---|
| langchain | 1.5.0 | Agent/tool loop |
| langgraph | 1.2.20 | State/checkpointing |
| langchain-google-genai | 4.5.0 | Optional fallback |
| langchain-groq | 1.1.3 | Main model |
| langgraph-checkpoint-sqlite | 3.1.3 | Terminal checkpoint |
| langchain-mcp-adapters | 0.3.2 | MCP client/tools |
| mcp | 1.30.0 | MCP server |
| httpx | 0.28.1 | HTTP client |
| pydantic | 2.14.3 | Typed models/schemas |
| streamlit | 1.67.0 | Browser UI |
| pytest | 9.2.0 | Tests |

Evidence: `shopmaster-agent/pyproject.toml`.

## 10. Code Structure

```text
legacy-app-agent/
├── README.md
├── legacy-shop/
│   ├── pom.xml
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── scripts/smoke.sh
│   └── src/main/
│       ├── java/com/codebasics/legacyshop/
│       │   ├── AuthResource.java
│       │   ├── AuthStore.java
│       │   ├── LegacyFilter.java
│       │   ├── ProductResource.java
│       │   ├── CustomerResource.java
│       │   ├── InventoryResource.java
│       │   ├── OrderResource.java
│       │   ├── Db.java
│       │   └── Seeder.java
│       └── resources/application.properties
└── shopmaster-agent/
    ├── pyproject.toml / uv.lock
    ├── app.py / run_agent.py / healthcheck.py
    ├── agent/
    ├── tools/
    ├── mcp_server/
    ├── prompts/system.md
    ├── shopmaster/
    │   ├── client.py
    │   ├── operations.py
    │   ├── parsers.py
    │   ├── models.py
    │   └── envelope.py
    └── tests/
```

## Known Concerns

- The legacy API has no create-order idempotency key.
- A timeout/500 after a write can leave an uncertain result.
- `order-status.do` mutates over GET and POST.
- Java tests are not visible in the checkout.
- No CI workflow is visible locally.
- Default workshop credentials are present in source/config.
- Approval behavior is terminal/browser UI behavior, not a production approval API.
- Browser chat uses `MemorySaver`; terminal chat uses SQLite checkpointing.

Evidence:

- `legacy-shop/README.md`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/OrderResource.java`
- `shopmaster-agent/shopmaster/client.py`
- `shopmaster-agent/shopmaster/operations.py`
- `shopmaster-agent/app.py`
- `shopmaster-agent/run_agent.py`
- `docs/codebase/CONCERNS.md`
