# Technology Stack

## Core Sections (Required)

### 1) Runtime Summary

| Area | Value | Evidence |
|------|-------|----------|
| Primary languages | Java and Python | `legacy-shop/pom.xml`, `shopmaster-agent/pyproject.toml` |
| Java runtime/build | Java 21, Maven, Quarkus 3.15.1 | `legacy-shop/pom.xml#L10-L14`, `legacy-shop/pom.xml#L23-L42`, `legacy-shop/Dockerfile#L1-L14` |
| Python runtime | Python >=3.11; Docker uses Python 3.12.10; README says tested with 3.12 | `shopmaster-agent/pyproject.toml#L6-L7`, `shopmaster-agent/Dockerfile#L2-L5` |
| Package managers | Maven for Java; uv for Python | `legacy-shop/pom.xml`, `shopmaster-agent/pyproject.toml`, `shopmaster-agent/uv.lock`, `shopmaster-agent/Dockerfile#L21-L22` |
| Module/build system | Maven Quarkus build; Python scripts/folders, not an installable package | `legacy-shop/pom.xml#L46-L63`, `shopmaster-agent/pyproject.toml#L21-L24` |

### 2) Production Frameworks and Dependencies

| Dependency | Version | Role in system | Evidence |
|------------|---------|----------------|----------|
| Quarkus REST | 3.15.1 BOM | JAX-RS REST API | `legacy-shop/pom.xml#L14-L37` |
| Quarkus REST Jackson | 3.15.1 BOM | JSON serialization | `legacy-shop/pom.xml#L33-L37` |
| sqlite-jdbc | 3.46.1.0 | Plain JDBC SQLite access | `legacy-shop/pom.xml#L39-L44` |
| LangChain | 1.5.0 | Agent create_agent/tool loop | `shopmaster-agent/pyproject.toml#L8-L10` |
| LangGraph | 1.2.20 | Agent state/checkpointing | `shopmaster-agent/pyproject.toml#L12` |
| LangChain Groq | 1.1.3 | Main Groq model adapter | `shopmaster-agent/pyproject.toml#L10` |
| LangChain Google GenAI | 4.5.0 | Optional fallback model adapter | `shopmaster-agent/pyproject.toml#L9` |
| MCP Python SDK | 1.30.0 | MCP stdio server | `shopmaster-agent/pyproject.toml#L15` |
| LangChain MCP adapters | 0.3.2 | MCP client/tool loading | `shopmaster-agent/pyproject.toml#L14` |
| httpx | 0.28.1 | Legacy REST HTTP client | `shopmaster-agent/pyproject.toml#L16` |
| Pydantic | 2.14.3 | Typed models/tool schemas | `shopmaster-agent/pyproject.toml#L17` |
| Streamlit | 1.67.0 | Browser chat UI | `shopmaster-agent/pyproject.toml#L19` |
| python-dotenv | unpinned | `.env` loading | `shopmaster-agent/pyproject.toml#L18` |

### 3) Development Toolchain

| Tool | Purpose | Evidence |
|------|---------|----------|
| pytest 9.2.0 | Python test runner | `shopmaster-agent/pyproject.toml#L22-L24` |
| uv | Dependency sync and locked environment | `shopmaster-agent/Dockerfile#L5-L22`, `shopmaster-agent/README.md#L27-L35` |
| Docker Compose | Whole-stack orchestration | `legacy-shop/docker-compose.yml`, `shopmaster-agent/docker-compose.yml` |
| Maven compiler plugin 3.13.0 | Java compilation release 21 | `legacy-shop/pom.xml#L15-L16`, `legacy-shop/pom.xml#L55-L63` |
| No configured Java test framework | `[TODO]` No Java test dependency or test directory is visible in the checkout | `legacy-shop/pom.xml`, `legacy-shop/src/main/java/com/codebasics/legacyshop/` |
| No linter/formatter config | `[TODO]` No `.eslintrc`, Ruff, Black, Checkstyle, or similar config is visible | `legacy-shop/pom.xml`, `shopmaster-agent/pyproject.toml` |

### 4) Key Commands

```bash
# Java
cd legacy-shop
docker compose up --build
docker compose down -v
./scripts/smoke.sh
mvn quarkus:dev

# Python
cd shopmaster-agent
uv sync
uv run healthcheck.py
uv run run_agent.py
uv run run_agent.py --mcp
uv run streamlit run app.py
uv run pytest
uv run pytest tests/test_live_api.py
```

Evidence: `legacy-shop/README.md#L6-L13`, `shopmaster-agent/README.md#L7-L44`, `shopmaster-agent/README.md#L83-L87`.

### 5) Environment and Config

- Java config: `legacy-shop/src/main/resources/application.properties`; environment overrides use MicroProfile `${VAR:default}` syntax.
- Python config: `shopmaster-agent/.env.example`; `load_dotenv()` and `os.getenv()` read values.
- Required for main LLM: `GROQ_API_KEY` is referenced by `agent/llm.py` and `.env.example`; exact requiredness at runtime is `[TODO]` because no live LLM call was executed.
- Optional fallback: `GOOGLE_API_KEY`, `FALLBACK_MODEL`.
- Legacy API client: `SHOPMASTER_BASE_URL`, `SHOPMASTER_USER`, `SHOPMASTER_PASS`.
- Legacy server: `SHOP_DB_PATH`, `SHOP_USER`, `SHOP_PASS`, `SHOP_TOKEN_TTL_SEC`, `SHOP_RATE_MAX`, `SHOP_RATE_WINDOW_SEC`, `SHOP_CHAOS_ERROR_RATE`, `SHOP_CHAOS_MAX_LATENCY_MS`, `SHOP_CHAOS_POST_COMMIT_ERROR_RATE`.
- LangSmith keys: `.env.example` contains `LANGCHAIN_API_KEY`, `LANGCHAIN_TRACING_V2`, `LANGCHAIN_PROJECT`; exact use is `[TODO]`.
- Deployment constraint: whole-stack Compose includes the legacy shop and waits for its healthcheck before starting agent (`shopmaster-agent/docker-compose.yml#L11-L29`).

### 6) Evidence

- `legacy-shop/pom.xml`
- `legacy-shop/Dockerfile`
- `legacy-shop/src/main/resources/application.properties`
- `shopmaster-agent/pyproject.toml`
- `shopmaster-agent/uv.lock`
- `shopmaster-agent/Dockerfile`
- `shopmaster-agent/.env.example`
- `shopmaster-agent/docker-compose.yml`

## Extended Sections (Optional)

- Full dependency taxonomy: `[TODO]` No dependency audit command was run.
- Environment matrix: `[TODO]` No dev/stage/prod environment matrix is visible.
- CI/runtime pin matrix: `[TODO]` No CI workflow files are visible.
