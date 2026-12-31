# External Integrations

## Core Sections (Required)

### 1) Integration Inventory

| System | Type | Purpose | Auth model | Criticality | Evidence |
|--------|------|---------|------------|-------------|----------|
| legacy-shop REST API | HTTP API | Product/stock/customer/order operations | Custom `X-SM-Session` token + login credentials | High | `shopmaster-agent/shopmaster/client.py#L51-L160`, `legacy-shop/src/main/java/com/codebasics/legacyshop/LegacyFilter.java#L45-L90` |
| Groq API | LLM API | Main agent model | `GROQ_API_KEY` | High for normal LLM use | `shopmaster-agent/agent/llm.py#L20-L31`, `.env.example#L7` |
| Google Generative AI | LLM API | Optional fallback model | `GOOGLE_API_KEY` | Medium/optional | `agent/llm.py#L34-L45`, `.env.example#L11-L12` |
| SQLite | Embedded database | Products/customers/orders/order lines | Local file | High | `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java#L35-L65` |
| MCP stdio | Local process protocol | Expose same operations to MCP client | Local process/environment | Medium/optional | `mcp_server/server.py#L13-L36`, `run_agent.py#L31-L46` |
| LangSmith | Observability SaaS | Trace viewing mentioned by README/healthcheck | LangSmith keys | Low/optional `[TODO]` exact use | `.env.example`, `healthcheck.py#L43-L50`, `README.md#L92-L99` |
| Docker Compose | Local orchestration | Whole-stack startup and health dependency | None | High for Docker workflow | `shopmaster-agent/docker-compose.yml#L11-L29` |

### 2) Data Stores

| Store | Role | Access layer | Key risk | Evidence |
|-------|------|--------------|----------|----------|
| SQLite `/data/shop.db` in Docker | Legacy shop persistence | `Db` plain JDBC | Local file persistence/concurrency; global write lock | `Db.java#L35-L65`, `legacy-shop/Dockerfile#L12-L14`, `legacy-shop/docker-compose.yml#L23-L27` |
| `agent_state.db` | Terminal chat checkpoint persistence | AsyncSqliteSaver | `[TODO]` Lifecycle/cleanup behavior is not documented | `run_agent.py#L81-L82` |
| Streamlit `MemorySaver` | Browser chat state | LangGraph MemorySaver | State is in memory; `[TODO]` persistence across restarts unknown | `app.py#L36-L41` |

### 3) Secrets and Credentials Handling

- Credential sources: `.env`/environment variables; `.env.example` is a template.
- Java server credentials: `SHOP_USER`, `SHOP_PASS` with defaults in `application.properties`.
- Python client credentials: `SHOPMASTER_USER`, `SHOPMASTER_PASS` with defaults.
- Main/fallback LLM keys: `GROQ_API_KEY`, `GOOGLE_API_KEY`.
- LangSmith keys: `.env.example` contains `LANGCHAIN_API_KEY`, `LANGCHAIN_TRACING_V2`, `LANGCHAIN_PROJECT`.
- Hardcoding checks:
  - Defaults for legacy credentials are present in source/config (`application.properties`, `operations.py`, `client.py`).
  - `[ASK USER]` Is the default `Winter2009!` intentionally workshop-only, or should it be replaced for any non-workshop deployment?
- Rotation/lifecycle: `[TODO]` No rotation procedure is visible.

### 4) Reliability and Failure Behavior

- Legacy client retries reads/timeouts/500s; write timeout/500 becomes `UNCERTAIN_RESULT` (`client.py#L93-L160`).
- 503 waits for `X-Retry-After-Ms` and retries (`client.py#L138-L147`).
- Auth 401/403 triggers relogin once (`client.py#L127-L136`).
- Fallback LLM is used only when main model call fails (`agent/llm.py#L34-L45`, `agent/agent.py#L60-L63`).
- Circuit breaker: `[TODO]` No circuit breaker is visible.
- Timeout policy: HTTP client timeout 10 seconds by default; LLM timeout 60 seconds (`client.py#L24-L28`, `agent/llm.py#L27-L28`).

### 5) Observability for Integrations

- Java logging: JBoss Logger in `Db` and `LegacyExceptionMapper`.
- Python external call logging: `[TODO]` No structured logging around every HTTP/LLM call is visible.
- LangSmith tracing: README/healthcheck mention traces, but exact tracing configuration is `[TODO]`.
- Metrics/tracing: `[TODO]` No Prometheus/OpenTelemetry configuration is visible.
- Missing visibility gaps: no structured HTTP dependency metrics, no LLM cost/latency dashboard config, no database query metrics.

### 6) Evidence

- `shopmaster-agent/shopmaster/client.py`
- `shopmaster-agent/agent/llm.py`
- `shopmaster-agent/.env.example`
- `shopmaster-agent/mcp_server/server.py`
- `legacy-shop/src/main/resources/application.properties`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java`
- `shopmaster-agent/docker-compose.yml`
- `shopmaster-agent/healthcheck.py`

## Extended Sections (Optional)

- Endpoint-by-endpoint catalog: `[TODO]` Endpoint details are in `legacy-shop/README.md` and resource files.
- SLA/SLO: `[TODO]` No SLA/SLO document is visible.
