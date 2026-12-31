# Legacy App Agent — Architecture Document

**Snapshot:** local checkout of `tnahddisttud/legacy-app-agent`, branch `main`, HEAD `b397ded8a3750bb23c2acf0acb35d23b5344492e` (`initial commit`, 2026-11-18).  
**Scope:** `legacy-shop/` and `shopmaster-agent/` from the local checkout only. Remote-only facts and CI branch-protection enforcement are not established.

## 1. Repository Purpose

This repository is a workshop application consisting of two deployable parts:

- `legacy-shop/`: a deliberately ugly Java/Quarkus e-commerce API with inconsistent formats, auth, pagination, data, and failure behavior.
- `shopmaster-agent/`: a Python LangChain/LangGraph agent that talks to the legacy API, cleans its messy responses, exposes tools natively or through MCP, and provides terminal/Streamlit chat interfaces.

The root README explicitly describes the repository as a “Messy Enterprise App + LangChain Agent” workshop and says to start with the legacy-shop README, then the agent README (`README.md#L1-L7`). The legacy-shop README calls it a workshop target for “Connect Your Agent To a Messy Enterprise App” (`legacy-shop/README.md#L1-L4`). The agent README says it is a LangChain agent built with `create_agent` that talks to the deliberately messy ShopMaster API (`shopmaster-agent/README.md#L1-L3`).

## 2. Technology Stack

| Layer | Technology | Evidence |
|---|---|---|
| Legacy API runtime | Java 21, Maven, Quarkus 3.15.1 | `legacy-shop/pom.xml#L10-L14`, `legacy-shop/pom.xml#L23-L42` |
| Legacy API framework | Quarkus REST + REST Jackson | `legacy-shop/pom.xml#L33-L37` |
| Legacy database | SQLite through plain JDBC / sqlite-jdbc 3.46.1.0 | `legacy-shop/pom.xml#L39-L44`, `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java#L35-L48` |
| Agent runtime | Python >=3.11, tested with 3.12 | `shopmaster-agent/pyproject.toml#L6-L7` |
| Agent framework | LangChain 1.5.0, LangGraph 1.2.20 | `shopmaster-agent/pyproject.toml#L8-L12` |
| LLM providers | Groq and optional Google Generative AI | `shopmaster-agent/agent/llm.py#L1-L16`, `shopmaster-agent/pyproject.toml#L9-L10` |
| MCP | MCP Python SDK 1.30.0 + LangChain MCP adapters 0.3.2 | `shopmaster-agent/pyproject.toml#L13-L15` |
| HTTP client | httpx 0.28.1 | `shopmaster-agent/pyproject.toml#L16` |
| Data validation | Pydantic 2.14.3 | `shopmaster-agent/pyproject.toml#L17` |
| Browser UI | Streamlit 1.67.0 | `shopmaster-agent/pyproject.toml#L19` |
| Python dependency manager | uv with committed lockfile | `shopmaster-agent/Dockerfile#L21-L22`, `shopmaster-agent/README.md#L27-L35` |
| Containers | Docker Compose; Java 21 build/runtime images; Python 3.12.10 image | `legacy-shop/Dockerfile#L1-L14`, `shopmaster-agent/Dockerfile#L2-L5`, `shopmaster-agent/docker-compose.yml#L11-L29` |

## 3. Entry Points

### Legacy Shop

- Maven/Quarkus application: Quarkus starts the JAX-RS resources and observes `StartupEvent`.
- `Db.onStart()` creates the SQLite schema and seeds dirty data if the PRODUCTS table is empty (`Db.java#L35-L48`).
- REST base path: `/legacy`.
- Public entry points:
  - `GET /legacy/ping.do`
  - `POST /legacy/login.do`
- Authenticated entry points:
  - product list/detail
  - customer search
  - inventory
  - order list/detail/create/status change
- Resource routes are declared by `@Path` and HTTP annotations (`AuthResource.java#L12-L29`, `ProductResource.java#L18-L70`, `CustomerResource.java#L15-L27`, `InventoryResource.java#L12-L19`, `OrderResource.java#L28-L53`, `OrderResource.java#L163-L244`).

### ShopMaster Agent

- Terminal chat: `shopmaster-agent/run_agent.py`.
- Browser chat: `shopmaster-agent/app.py`.
- Health check: `shopmaster-agent/healthcheck.py`.
- MCP server: `shopmaster-agent/mcp_server/server.py`, stdio transport.
- Tool schema viewer: `shopmaster-agent/show_tool_schemas.py`.
- The terminal runner loads native LangChain tools or starts the MCP server as a child process (`run_agent.py#L26-L46`).
- The browser UI calls the same `build_agent()` as the terminal runner, with `MemorySaver` instead of SQLite checkpointing (`app.py#L36-L41`, `app.py#L157-L170`).

## 4. Java REST API Flow

### Request pipeline

1. A request enters the Quarkus JAX-RS application under `/legacy`.
2. `LegacyFilter` runs at authentication priority.
3. `/ping.do` bypasses auth.
4. `/login.do` bypasses session auth but still passes through rate limiting.
5. Every other endpoint requires `X-SM-Session`, not Authorization/Bearer (`LegacyFilter.java#L24-L51`).
6. The filter checks:
   - missing header → HTML 401
   - unknown/superseded token → text 403
   - expired token → JSON 401 with magic code `1002`
   - fixed-window rate limit → text 503 + `X-Retry-After-Ms`
   - random latency and random HTML 500 (`LegacyFilter.java#L45-L90`).
7. The response filter adds old-looking server headers (`LegacyFilter.java#L94-L99`).

### Authentication

- `AuthStore` is a singleton with one shared service account and one live session per account.
- Login validates configured credentials, removes previous sessions for that user, creates a UUID token, and stores expiry (`AuthStore.java#L12-L38`).
- Login response is pipe-delimited text: `OK|token|expiry` or `FAIL|reason`; it always returns HTTP 200 (`AuthResource.java#L28-L38`).
- Session TTL, credentials, database path, rate limits, and chaos settings come from MicroProfile config/environment variables (`application.properties#L1-L13`).

### Database and seed behavior

- `Db` opens a new SQLite connection per call, sets a busy timeout, and uses a global `ReentrantLock` for writes (`Db.java#L35-L65`, `Db.java#L28-L29`).
- Startup enables WAL, creates tables, checks if PRODUCTS is empty, and seeds deterministic dirty data with `Random(42)` (`Db.java#L35-L48`, `Seeder.java#L1-L17`).
- The schema is four tables: PRODUCTS, CUSTOMERS, ORDERS, ORDER_LINES (`Seeder.java#L21-L26`).
- Seed data deliberately contains dirty prices, categories, dates, stock flags, names, emails, phones, ZIPs, duplicate SKUs, and status code 7 (`Seeder.java#L55-L145`).

### Endpoint behavior

- Products:
  - list uses 1-based `pg/sz`, silently caps size at 25, exact case-sensitive category filtering, and lowercase keys (`ProductResource.java#L27-L66`).
  - detail uses UPPER_CASE keys and converts raw price text to cents plus raw price (`ProductResource.java#L69-L96`).
- Customers:
  - returns a bare JSON array but declares `text/html;charset=ISO-8859-1`, with 0-based `page/limit`, max 20 (`CustomerResource.java#L26-L73`).
- Inventory:
  - returns CSV with CRLF; duplicate SKU rows are preserved (`InventoryResource.java#L18-L37`).
- Orders:
  - create accepts JSON, validates lines/customer, decrements quantity, inserts order/lines in a transaction, and can answer 500 after commit (`OrderResource.java#L52-L158`).
  - list uses offset `start/count`, max 50, and returns CUST_NO as text plus undocumented status integers (`OrderResource.java#L163-L196`).
  - detail returns XML; missing order is HTTP 200 with `<error>` (`OrderResource.java#L201-L231`).
  - status change is reachable by GET and POST, always HTTP 200 text, and enforces transitions/cancellation stock restoration (`OrderResource.java#L237-L298`).

### Data inconsistency design

The legacy API deliberately exposes multiple response formats and naming conventions:

- JSON, XML, CSV, pipe-delimited text, and JSON labelled as HTML.
- Four pagination styles.
- Lowercase keys, UPPER_CASE keys, mixed case keys, and CUST_NO as string vs number.
- Raw dirty values and undocumented status numbers.

These behaviors are documented by the legacy README (`legacy-shop/README.md#L34-L65`) and implemented by the resources above.

## 5. Python Agent Flow

### Agent construction

`build_agent()` uses LangChain `create_agent` with:

- a dynamic system prompt containing today’s date,
- `HumanInTheLoopMiddleware` for write tools,
- optional `ModelFallbackMiddleware`,
- `ToolStrategy(AgentAnswer)` structured output,
- a checkpointer for approval pause/resume (`agent/agent.py#L49-L66`).

The structured answer contains `summary`, `actions_taken`, `warnings`, and `needs_follow_up` (`agent/agent.py#L20-L37`).

### Model selection

- Main model: Groq `openai/gpt-oss-120b` by default.
- Fallback: Google Gemma `gemma-4-31b-it` when `GOOGLE_API_KEY` exists.
- Temperature is 0, reasoning effort is low, output is capped, and retries are limited (`agent/llm.py#L1-L45`).

### Tool layer

The eight operations are:

- reads: `search_products`, `get_product`, `check_stock`, `find_customer`, `list_orders`, `get_order`
- writes: `create_order`, `update_order_status`

They are defined in `shopmaster/operations.py`, with type hints/Field descriptions as schemas and docstrings as tool descriptions (`operations.py#L52-L172`). The `@safe` decorator converts all exceptions into a stable JSON envelope (`shopmaster/envelope.py#L1-L41`).

Native LangChain tools are created from the same functions (`tools/shop.py#L1-L10`). The MCP server registers the same functions with annotations (`mcp_server/server.py#L13-L24`).

### Approval flow

Write tool names are extracted from `WRITE_OPERATIONS` (`operations.py#L169-L172`). `HumanInTheLoopMiddleware` interrupts only those names and allows approve/reject decisions (`agent/agent.py#L52-L55`).

- Terminal runner: `ask_human()` displays action requests and resumes with decisions (`run_agent.py#L49-L62`, `run_agent.py#L105-L108`).
- Browser UI: `ss.pending` stores interrupt data, Approve/Reject buttons resume the agent with `Command(resume=...)` (`app.py#L197-L213`).
- Approval is enforced in code, not by prompt wording (`agent/agent.py#L52-L55`).

### Structured answer flow

The system prompt tells the LLM to use tools for facts, never guess, follow the create-order sequence, and finish through `AgentAnswer` (`prompts/system.md#L1-L46`). `ToolStrategy` returns the structured answer as a tool call named `AgentAnswer`; terminal/browser code reads `structured_response` (`agent/agent.py#L39-L42`, `agent/agent.py#L62-L63`).

## 6. MCP Server Flow

`mcp_server/server.py` creates `FastMCP("shopmaster")`, registers all read operations as read-only annotations, `create_order` as write/non-idempotent, and `update_order_status` as destructive/non-idempotent (`server.py#L13-L24`).

It also exposes `shop://order-status-codes` as a resource with allowed transitions (`server.py#L27-L33`). The server runs over stdio (`server.py#L35-L36`).

The terminal runner can start the MCP server as a child process with `sys.executable -m mcp_server.server`, pass selected environment keys, and load tools from a long-lived MCP session (`run_agent.py#L31-L46`). This means native mode and MCP mode use the same operation functions, but MCP mode introduces a process boundary and protocol serialization.

The MCP annotations are hints only; the real write approval gate remains in the agent middleware (`server.py#L17-L19`).

## 7. Client/API Flow and Data Cleaning

### HTTP client

`ShopMasterClient` is the only place intended to know the legacy API’s ugliness (`client.py#L1-L10`). It:

- stores base URL, credentials, token, expiry, auth lock, rate lock, and call history;
- logs in with pipe-delimited response parsing;
- refreshes a token before expiry or after rejection;
- throttles itself under the server limit;
- obeys `X-Retry-After-Ms`;
- retries reads/500s but never blindly retries writes;
- raises `UNCERTAIN_RESULT` for write timeout/crash ambiguity (`client.py#L51-L160`).

The client ignores Content-Type because the API lies and parses JSON from body text (`client.py#L174-L180`). It maps HTTP 404/400/other statuses into `ShopError` (`client.py#L182-L193`).

### Response formats

The client handles:

- JSON list/detail
- JSON labelled as HTML
- XML order detail
- CSV inventory
- pipe-delimited login
- plain-text status responses

The response mappers are in `shopmaster/parsers.py` (`parsers.py#L135-L229`).

### Cleaning

Deterministic parsers convert:

- prices with `$`, comma, whitespace, N/A → float/None
- booleans Y/1/true/yes and N/0/false/no
- dates ISO, US, day-month-year, epoch seconds
- phone formats → `+1...`
- emails → trimmed/lowercase
- names and `"SMITH, JOHN"` form
- ZIPs → restored 5-digit leading zero
- categories → canonical names
- status numbers → names
- XML/CSV → typed Pydantic models

Evidence: `parsers.py#L40-L112`, `parsers.py#L135-L229`.

### Typed models

Pydantic models define `Product`, `Customer`, `Order`, `OrderLine`, `StockRow`, `OrderStatus`, and `OrderLineInput` (`models.py#L1-L63`). The LLM therefore sees clean enums and typed schemas instead of magic status numbers.

### Tool envelope

Every operation returns `{"ok": true, "data": ...}` or `{"ok": false, "error": {...}}` (`envelope.py#L1-L41`). `ShopError` carries machine-readable code, retryability, and hint (`errors.py#L1-L14`). The agent can reason about errors without crashing.

### Create-order safety

`create_order` operation:

1. confirms customer, SKU, and stock through earlier tools;
2. captures order count before write;
3. calls client create;
4. if result is uncertain, checks order history;
5. if a new order is found, reports that it was created and does not retry;
6. if no order is found, retries once (`operations.py#L134-L156`).

This is a duplicate-order safety net because the legacy API has no idempotency key.

## 8. Docker Deployment

### Legacy Shop container

`legacy-shop/Dockerfile`:

- build stage: Maven 3.9 + Eclipse Temurin 21
- runtime stage: Eclipse Temurin 21 JRE
- packages Quarkus app
- sets `SHOP_DB_PATH=/data/shop.db`
- exposes 8080
- runs `java -jar /app/quarkus-run.jar`
- mounts `/data` volume (`Dockerfile#L1-L14`)

`legacy-shop/docker-compose.yml` builds the shop, maps 8080, sets chaos/auth/rate variables, mounts `shop-data:/data`, and has a TCP healthcheck (`docker-compose.yml#L4-L27`).

### Agent container

`shopmaster-agent/Dockerfile`:

- Python 3.12.10 slim
- uv 0.6.14 copied from GHCR
- installs frozen dependencies with `uv sync --frozen --no-dev`
- runs as non-root user
- exposes 8501
- healthchecks Streamlit `/_stcore/health`
- starts `streamlit run app.py` (`Dockerfile#L2-L32`)

### Whole-stack Compose

`shopmaster-agent/docker-compose.yml`:

- includes `../legacy-shop/docker-compose.yml`
- builds/runs the agent
- maps 8501
- loads `.env` optionally
- overrides `SHOPMASTER_BASE_URL` to `http://legacy-shop:8080/legacy`
- waits for legacy-shop health before starting agent (`docker-compose.yml#L11-L29`)

The agent container therefore reaches the shop by Compose service name, not localhost.

## 9. Tests and Verification

The Python test suite uses pytest and a fake ShopMaster server.

- `conftest.py` provides a real `ShopMasterClient` connected to `FakeShop` (`conftest.py#L8-L24`).
- `test_client.py` tests login refresh, rate-limit waiting, random 500 retry behavior, write uncertainty, JSON-labelled-as-HTML, and unreachable server (`test_client.py#L1-L102`).
- `test_agent.py` tests tool loop, approval pause, approve/reject, error flow, and fallback model behavior (`test_agent.py#L1-L140`).
- `test_operations.py` tests JSON envelopes, schemas, duplicate SKU warning, create-order safety, and MCP annotations (`test_operations.py#L1-L111`).
- `test_parsers.py` tests dirty values, date formats, names, categories, ZIP, CSV, and XML (`test_parsers.py#L1-L82`).
- `test_app.py` tests Streamlit table rendering, approval/rejection, and new-chat reset (`test_app.py#L1-L76`).
- `test_live_api.py` is skipped unless localhost:8080 responds with PONG; it tests real API catalogue, duplicate SKU, XML, missing order, and customer lookup (`test_live_api.py#L1-L52`).

The README says `uv run pytest` runs offline tests and `uv run pytest tests/test_live_api.py` runs live tests skipped if the shop is down (`shopmaster-agent/README.md#L83-L87`). The local checkout has no CI workflow directory visible in the file listing, so CI enforcement is `[UNVERIFIED]`.

The legacy-shop repository has `scripts/smoke.sh`, a manual curl tour of ping/login/products/detail/customers/inventory/create-order/XML/auth/rate limiting (`smoke.sh#L1-L20`). No Java unit test directory or test dependency is visible in the local checkout.

## 10. External Integrations

- Groq API: main LLM (`agent/llm.py#L20-L31`).
- Google Generative AI: optional fallback (`agent/llm.py#L34-L45`).
- LangSmith: README mentions traces/checksmith; healthcheck prints “Check smith.langchain.com” (`healthcheck.py#L48-L50`).
- Legacy Shop REST API: the central external integration.
- SQLite: local state/database.
- Docker Compose: service orchestration.
- MCP stdio: agent-to-MCP server protocol.

No remote sibling repository or external service contract beyond these disk-visible integrations is established.

## 11. Concerns and Unknowns

### Confirmed concerns

- The legacy API intentionally uses inconsistent formats, auth, pagination, keys, data, and failure behavior (`legacy-shop/README.md#L34-L65`).
- The API has no idempotency key for create-order; the Python layer compensates by checking order history after uncertainty (`operations.py#L134-L156`).
- `order-status.do` mutates over GET and POST (`OrderResource.java#L237-L244`).
- Create-order can save the order and then answer 500 (`OrderResource.java#L52-L58`, `OrderResource.java#L143-L151`).
- The client has a single shared login session and shared client; concurrency behavior is partly guarded by locks (`client.py#L51-L61`).
- Approval is terminal/browser UI behavior; the README says a real app would use an API endpoint (`shopmaster-agent/README.md#L101-L105`).
- The README says there is no loop guard beyond `recursion_limit=25` (`shopmaster-agent/README.md#L103-L105`).
- The browser UI uses `MemorySaver`, while terminal runner uses SQLite checkpointing; state persistence differs by interface (`app.py#L36-L41`, `run_agent.py#L81-L82`).
- The Java test suite is not visible in the local checkout.
- CI workflow files are not visible in the local checkout; branch-protection enforcement is `[UNVERIFIED]`.
- No license file is visible at repository root in the file listing.

### [UNVERIFIED]

- Whether the repository is currently deployed anywhere.
- Whether LangSmith tracing is configured by environment or only mentioned in docs.
- Whether Groq/Google API keys are present in a real environment.
- Whether CI exists remotely or is enforced as a required status check.
- Whether `legacy-shop` and `shopmaster-agent` are the only deployables in the repository’s broader ecosystem.
- Whether Java tests exist only on an unmounted/remote branch.

## 12. Architectural Blueprint

```mermaid
flowchart LR
    U[Staff / User] --> T[Terminal chat or Streamlit UI]
    T --> A[LangChain create_agent]
    A --> M[Groq main LLM]
    A --> F[Google fallback LLM optional]
    A --> N[Native LangChain tools]
    A --> X[MCP client optional]
    X --> S[MCP stdio server]
    N --> O[8 ShopMaster operations]
    S --> O
    O --> C[ShopMasterClient]
    C -->|X-SM-Session + HTTP| J[Quarkus legacy-shop REST API]
    J --> D[(SQLite)]
```

### Container-level request lifecycle

```mermaid
sequenceDiagram
    participant User
    participant UI as Terminal / Streamlit
    participant Agent as LangChain Agent
    participant Tool as Operation / MCP Tool
    participant Client as ShopMasterClient
    participant API as legacy-shop
    participant DB as SQLite

    User->>UI: Ask about products/orders
    UI->>Agent: HumanMessage
    Agent->>Tool: Tool call
    Tool->>Client: operation
    Client->>API: HTTP + X-SM-Session
    API->>DB: JDBC query/update
    DB-->>API: dirty/raw rows
    API-->>Client: JSON/XML/CSV/text
    Client-->>Tool: clean typed data or ShopError
    Tool-->>Agent: JSON envelope
    Agent-->>UI: structured AgentAnswer
```

### Write approval lifecycle

```mermaid
sequenceDiagram
    participant Agent
    participant Middleware as HumanInTheLoopMiddleware
    participant Human
    participant Tool as create_order / update_order_status
    participant API as legacy-shop

    Agent->>Middleware: invoke write tool
    Middleware-->>Human: interrupt with action request
    Human->>Middleware: approve / reject
    alt approve
        Middleware->>Tool: execute
        Tool->>API: POST write
        API-->>Tool: result / uncertain 500
    else reject
        Middleware-->>Agent: REJECTED_BY_USER
    end
```

## 13. Subsystem Deep Dive: ShopMasterClient

`ShopMasterClient` is the architectural seam that protects the rest of the Python application from legacy API behavior.

- `_ensure_token()` logs in or refreshes before expiry.
- `_relogin()` refreshes after a rejected token.
- `_request()` centralizes auth, throttle, retry, 503, 500, timeout, and write uncertainty behavior.
- public methods map endpoints to typed Pydantic models.
- `create_order()` and `update_order_status()` use `idempotent=False`.

The key design rule is: reads may be retried; writes may not be blindly retried. A write timeout/500 becomes `UNCERTAIN_RESULT`, forcing the operation layer to inspect state before retrying (`client.py#L93-L160`, `client.py#L235-L258`).

## 14. Subsystem Deep Dive: Operation/Tool Boundary

The operation layer is the second architectural seam:

- `operations.py` defines eight user-facing operations.
- `@safe` converts exceptions to JSON envelopes.
- type hints and Pydantic `Field` descriptions become tool schemas.
- docstrings become tool descriptions.
- native LangChain mode and MCP mode use the same functions.
- write names are collected into `WRITE_TOOL_NAMES`.

This boundary allows the agent to reason over clean, stable tool contracts while the client handles legacy HTTP behavior (`operations.py#L52-L172`, `tools/shop.py#L1-L10`, `mcp_server/server.py#L13-L24`).

## 15. Subsystem Deep Dive: Legacy Filter/Chaos

`LegacyFilter` combines auth, rate limiting, latency, and random failure behavior in one request filter. It deliberately produces different failure formats:

- missing session → HTML 401
- unknown/superseded session → text 403
- expired session → JSON 401
- rate limit → text 503 + custom retry header
- random server crash → Tomcat-style HTML 500

This is why the Python client centralizes response handling and retry behavior (`LegacyFilter.java#L45-L90`, `client.py#L93-L160`).

## 16. Commands and Verification Inventory

| Command | Purpose | Evidence |
|---|---|---|
| `docker compose up --build` in `legacy-shop/` | Build/run legacy shop | `legacy-shop/README.md#L6-L10` |
| `docker compose down -v` in `legacy-shop/` | Stop and wipe/reset database volume | `legacy-shop/README.md#L6-L10` |
| `./scripts/smoke.sh` | Manual curl tour | `legacy-shop/README.md#L6-L10`, `smoke.sh#L1-L20` |
| `mvn quarkus:dev` | Run Java app without Docker | `legacy-shop/README.md#L12-L13` |
| `docker compose up --build` in `shopmaster-agent/` | Start legacy shop + Streamlit agent | `shopmaster-agent/README.md#L7-L14` |
| `uv sync` | Create environment/install locked dependencies | `shopmaster-agent/README.md#L27-L35` |
| `uv run healthcheck.py` | Check shop, login, main LLM, optional fallback | `shopmaster-agent/README.md#L35-L36`, `healthcheck.py#L1-L50` |
| `uv run run_agent.py` | Terminal chat with native tools | `shopmaster-agent/README.md#L40-L44` |
| `uv run run_agent.py --mcp` | Terminal chat with MCP tools | `shopmaster-agent/README.md#L40-L44` |
| `uv run streamlit run app.py` | Browser chat UI | `shopmaster-agent/README.md#L40-L44` |
| `uv run pytest` | Offline tests | `shopmaster-agent/README.md#L83-L87` |
| `uv run pytest tests/test_live_api.py` | Live API tests; skipped if shop is down | `shopmaster-agent/README.md#L83-L87`, `test_live_api.py#L24-L27` |

Canonical Java test/build commands are `[UNVERIFIED]` because no Java test directory or CI workflow is visible.

## 17. Deployment and Runtime Surface

| Runtime pin | Location | Evidence |
|---|---|---|
| Maven 3.9 + Temurin 21 build | `legacy-shop/Dockerfile` | `Dockerfile#L1-L5` |
| Temurin 21 JRE runtime | `legacy-shop/Dockerfile` | `Dockerfile#L8-L14` |
| Java compiler release 21 | `legacy-shop/pom.xml` | `pom.xml#L10-L14` |
| Python >=3.11, tested 3.12 | `shopmaster-agent/pyproject.toml` | `pyproject.toml#L6-L7` |
| Python 3.12.10 slim runtime | `shopmaster-agent/Dockerfile` | `Dockerfile#L2-L5` |
| uv 0.6.14 | `shopmaster-agent/Dockerfile` | `Dockerfile#L5` |
| SQLite data volume `/data` | legacy compose/Dockerfile | `Dockerfile#L12`, `docker-compose.yml#L23-L27` |

No CI runner image or branch-protection setting is visible locally.

## 18. Confidence Assessment

| Claim area | Confidence | Reason |
|---|---|---|
| Repository purpose | High | Root and component READMEs agree |
| Java endpoint behavior | High | Resource/filter/source files read directly |
| Java database/seed behavior | High | `Db` and `Seeder` read directly |
| Python agent/tool/MCP flow | High | Agent, operation, client, MCP, UI files read directly |
| Docker topology | High | Compose/Dockerfiles read directly |
| Test coverage | High for visible tests | Test files read directly; Java tests absent |
| External LLM behavior | Inferred/Unverified | Provider libraries/config visible; live calls not executed |
| CI enforcement | Unverified | No workflow/branch-protection setting visible locally |
| Remote deployment/ecosystem | Unverified | Remote-only facts excluded |

## 19. Key Local Files

- `README.md` — repository-level purpose and component map.
- `legacy-shop/README.md` — intentional legacy quirks and endpoint catalogue.
- `legacy-shop/pom.xml` — Java 21/Quarkus dependencies.
- `legacy-shop/src/main/java/com/codebasics/legacyshop/LegacyFilter.java` — auth/rate-limit/chaos request pipeline.
- `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java` — SQLite startup/query/write helper.
- `legacy-shop/src/main/java/com/codebasics/legacyshop/Seeder.java` — schema and deterministic dirty seed.
- `legacy-shop/src/main/java/com/codebasics/legacyshop/OrderResource.java` — create/list/detail/status behavior.
- `shopmaster-agent/README.md` — setup, architecture map, safety, tests, known simplifications.
- `shopmaster-agent/agent/agent.py` — create_agent middleware/structured output.
- `shopmaster-agent/shopmaster/client.py` — legacy HTTP adaptation/retry/auth.
- `shopmaster-agent/shopmaster/operations.py` — eight tool operations.
- `shopmaster-agent/shopmaster/parsers.py` — deterministic dirty-value cleaning.
- `shopmaster-agent/mcp_server/server.py` — MCP tool/resource registration.
- `shopmaster-agent/run_agent.py` — native/MCP terminal runner.
- `shopmaster-agent/app.py` — Streamlit UI and approval resume.
- `shopmaster-agent/docker-compose.yml` — whole-stack Compose topology.
