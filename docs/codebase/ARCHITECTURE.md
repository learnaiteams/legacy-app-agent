# Architecture

## Core Sections (Required)

### 1) Architectural Style

- Primary style: two-component workshop system with an adapter boundary.
- Why: `legacy-shop` is a Java REST/SQLite application; `shopmaster-agent` is a Python agent/tool/MCP application that adapts the legacy API (`README.md#L1-L7`, `shopmaster-agent/README.md#L47-L62`).
- Primary constraints:
  - Legacy API is intentionally inconsistent across auth, formats, pagination, keys, and failures (`legacy-shop/README.md#L34-L65`).
  - The Python agent must clean messy values before LLM reasoning (`shopmaster-agent/README.md#L60-L62`).
  - Writes require human approval (`shopmaster-agent/README.md#L68-L72`, `agent/agent.py#L52-L55`).

### 2) System Flow

```text
User -> terminal/Streamlit UI -> LangChain create_agent -> Groq/fallback LLM
-> native tool or MCP tool -> ShopMaster operation -> ShopMasterClient
-> HTTP X-SM-Session -> Quarkus /legacy resource -> LegacyFilter/AuthStore
-> Db/JDBC -> SQLite -> raw/dirty response -> parser/model -> JSON envelope -> AgentAnswer
```

1. User input enters `run_agent.py` or `app.py`.
2. `build_agent()` creates a LangChain agent with prompt, approval middleware, fallback, structured output, and checkpointer (`agent/agent.py#L49-L66`).
3. The LLM calls a native LangChain tool or MCP-loaded tool.
4. The operation calls `ShopMasterClient`.
5. The client authenticates, throttles, retries, and sends HTTP to `/legacy`.
6. Quarkus filter/resource logic reads/writes SQLite; raw responses return to the client.
7. Parsers/models clean values; operations return JSON envelopes; the agent produces `AgentAnswer`.

### 3) Layer/Module Responsibilities

| Layer or module | Owns | Must not own | Evidence |
|-----------------|------|--------------|----------|
| `legacy-shop` resources | HTTP route behavior and response formats | `[TODO]` No formal “must not” rule is configured | `AuthResource.java`, `ProductResource.java`, `CustomerResource.java`, `InventoryResource.java`, `OrderResource.java` |
| `LegacyFilter` | auth/rate-limit/chaos request behavior | Domain data changes | `LegacyFilter.java#L45-L90` |
| `AuthStore` | session token/expiry | Database persistence | `AuthStore.java#L12-L38` |
| `Db` | SQLite connection/schema/startup/write lock | HTTP response formats | `Db.java#L35-L65` |
| `shopmaster/client.py` | Legacy HTTP adaptation, auth, retry, rate limit, uncertainty | LLM prompt/UI | `client.py#L51-L160` |
| `shopmaster/parsers.py` | Dirty-value normalization and raw response mapping | HTTP transport | `parsers.py#L40-L229` |
| `shopmaster/operations.py` | Eight user-facing tools and JSON-safe behavior | Direct HTTP details | `operations.py#L52-L172` |
| `agent/agent.py` | create_agent middleware/structured output | Legacy HTTP details | `agent/agent.py#L49-L66` |
| `mcp_server/server.py` | MCP registration/annotations/resource | Agent approval logic | `mcp_server/server.py#L13-L36` |

### 4) Reused Patterns

| Pattern | Where found | Why it exists |
|---------|-------------|---------------|
| Adapter | `ShopMasterClient` | Isolates legacy API quirks from agent/tool code |
| Parser/mapper | `shopmaster/parsers.py` | Converts raw JSON/XML/CSV/text to typed models |
| Decorator | `@safe` | Converts exceptions into stable JSON error envelopes |
| Singleton/shared client | `operations.get_client()` | One shared login session/client across tools |
| Middleware | `HumanInTheLoopMiddleware`, `ModelFallbackMiddleware` | Approval and model fallback |
| Strategy-like annotations | MCP read/write/destructive annotations | Describes tool behavior to MCP clients |
| Global write lock | `Db.writeLock` | SQLite concurrent writer protection |

### 5) Known Architectural Risks

- Write uncertainty: a timeout/500 can mean the write happened or did not (`client.py#L93-L160`, `operations.py#L134-L156`).
- Approval is enforced by middleware, but terminal/browser UI behavior is not a production API (`shopmaster-agent/README.md#L101-L105`).
- Shared singleton client/checkpointer behavior differs between terminal and browser (`run_agent.py#L81-L82`, `app.py#L36-L41`).
- No formal architecture enforcement/config is visible; `[TODO]` no dependency rule checker is present.

### 6) Evidence

- `README.md`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/LegacyFilter.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/Db.java`
- `shopmaster-agent/agent/agent.py`
- `shopmaster-agent/shopmaster/client.py`
- `shopmaster-agent/shopmaster/operations.py`
- `shopmaster-agent/mcp_server/server.py`
- `shopmaster-agent/app.py`

## Extended Sections (Optional)

- Startup order: `[TODO]` Full Quarkus bean initialization order beyond `Db.onStart()` was not mapped.
- Async/event topology: `[TODO]` No background worker or queue topology is visible.
