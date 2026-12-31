# Coding Conventions

## Core Sections (Required)

### 1) Naming Rules

| Item | Rule | Example | Evidence |
|------|------|---------|----------|
| Java files/types | PascalCase matching class name | `OrderResource.java`, `AuthStore` | `legacy-shop/src/main/java/com/codebasics/legacyshop/` |
| Java methods/fields | lowerCamelCase | `changeStatus`, `writeLock` | `OrderResource.java`, `Db.java` |
| Java constants | UPPER_SNAKE_CASE | `SESSION_HEADER`, `TOMCAT_500` | `LegacyFilter.java#L24-L31` |
| Python files/modules | lowercase snake_case | `run_agent.py`, `test_client.py` | `shopmaster-agent/` |
| Python functions | lowercase snake_case | `build_agent`, `get_client` | `agent/agent.py`, `shopmaster/operations.py` |
| Python types | PascalCase | `AgentAnswer`, `ShopMasterClient`, `OrderStatus` | `agent/agent.py`, `shopmaster/client.py`, `shopmaster/models.py` |
| Env vars | UPPER_SNAKE_CASE | `SHOPMASTER_BASE_URL`, `GROQ_API_KEY` | `shopmaster-agent/.env.example` |

### 2) Formatting and Linting

- Formatter: `[TODO]` No formatter config is visible.
- Linter: `[TODO]` No linter config is visible.
- Java formatting: source uses 4-space indentation and braces on the same line; evidence from `OrderResource.java`.
- Python formatting: source uses 4-space indentation and PEP8-like line wrapping; evidence from `client.py`, `operations.py`.
- Run commands: `[TODO]` No canonical lint/format command is visible.
- No lint/format config was detected in the checkout (`legacy-shop/pom.xml`, `shopmaster-agent/pyproject.toml`).

### 3) Import and Module Conventions

- Java imports are grouped into Jakarta, MicroProfile, Java, then project imports; evidence `OrderResource.java`.
- Python agent/UI imports use absolute package paths (`from agent...`, `from shopmaster...`).
- Python `shopmaster` modules use relative imports (`from .client`, `from .parsers`) (`shopmaster/operations.py#L12-L19`).
- Public exports: `tools/shop.py` defines `__all__`; `shopmaster/__init__.py` is empty; `[TODO]` No repository-wide barrel policy is visible.
- Import alias policy: `[TODO]` No alias config is visible.

### 4) Error and Logging Conventions

- Java errors:
  - `LegacyExceptionMapper` maps unhandled exceptions to Tomcat-style HTML 500 (`LegacyExceptionMapper.java#L11-L23`).
  - `OrderResource` throws `RuntimeException` for SQL errors (`OrderResource.java#L151-L155`).
  - `Db` wraps SQL exceptions in `RuntimeException` (`Db.java#L60-L65`).
- Python client: raises `ShopError` with code/retryable/hint (`errors.py#L1-L14`).
- Python tools: `@safe` catches `ShopError` and unexpected exceptions, returning JSON error envelopes (`envelope.py#L28-L38`).
- Python UI/runner: broad `except Exception` keeps chat alive and displays errors (`app.py#L172-L173`, `run_agent.py#L109-L110`).
- Java logging: JBoss Logger in `Db` and `LegacyExceptionMapper`.
- Python logging: no standard logging library use is visible; terminal/UI uses `print()`/Streamlit error display.
- Sensitive-data redaction: `[TODO]` No explicit secret-redaction policy is visible.

### 5) Testing Conventions

- Test files live in `shopmaster-agent/tests/` and use `test_*.py`.
- pytest fixtures provide fake shop/client (`conftest.py#L8-L24`).
- Scripted fake LLM tests agent behavior without API keys (`test_agent.py#L19-L62`).
- Live API tests are skipped when localhost:8080 is unavailable (`test_live_api.py#L24-L27`).
- Coverage expectation: `[TODO]` No coverage tool or threshold is configured.

### 6) Evidence

- `legacy-shop/src/main/java/com/codebasics/legacyshop/OrderResource.java`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/LegacyExceptionMapper.java`
- `shopmaster-agent/shopmaster/envelope.py`
- `shopmaster-agent/shopmaster/errors.py`
- `shopmaster-agent/tests/conftest.py`
- `shopmaster-agent/tests/test_agent.py`

## Extended Sections (Optional)

- Layer-specific error matrix: `[TODO]` No formal matrix exists.
- Commit/branch conventions: `[TODO]` No CONTRIBUTING/AGENTS file is visible.
