# Testing Patterns

## Core Sections (Required)

### 1) Test Stack and Commands

- Primary test framework: pytest 9.2.0.
- Assertion/mocking tools: pytest asserts, `httpx.MockTransport`, `FakeShop`, scripted `BaseChatModel`, Streamlit `AppTest`.
- Commands:

```bash
uv run pytest
uv run pytest tests/test_live_api.py
uv run pytest tests/test_client.py
uv run pytest tests/test_agent.py
```

Evidence: `shopmaster-agent/pyproject.toml#L22-L24`, `shopmaster-agent/README.md#L83-L87`, `tests/test_live_api.py#L24-L27`.

### 2) Test Layout

- Test file placement: `shopmaster-agent/tests/`.
- Naming convention: `test_*.py`.
- Setup: `tests/conftest.py` provides `shop`, `sleeps`, and `client` fixtures.
- Fake server: `tests/fake_shop.py`.
- Live tests: `tests/test_live_api.py`.
- Java test layout: `[TODO]` No Java test directory or test dependency is visible.

### 3) Test Scope Matrix

| Scope | Covered? | Typical target | Notes |
|-------|----------|----------------|-------|
| Unit | Yes | parsers, operations, client | Fake shop and MockTransport |
| Integration | Yes, optional | Real localhost legacy API | `test_live_api.py` skips if shop unavailable |
| Agent behavior | Yes | tool loop, approval, fallback | Scripted fake LLM |
| UI | Yes | Streamlit table/approval/new chat | Streamlit AppTest |
| E2E | `[TODO]` | Full browser/LLM/API flow | No full live LLM E2E test is visible |
| Java | `[TODO]` | Java resources/filter/database | No Java test directory/dependency visible |

### 4) Mocking and Isolation Strategy

- HTTP: `httpx.MockTransport` and `FakeShop`.
- Agent model: `ScriptedLLM`/`BrokenLLM` subclass `BaseChatModel`.
- State: `MemorySaver` for agent tests; `AsyncSqliteSaver` for terminal runtime.
- UI: monkeypatch `agent.llm.get_llm`, clear Streamlit cache.
- Isolation: fixtures reset shared `operations` client (`conftest.py#L18-L24`).
- Common failure mode: `[TODO]` No flaky-test catalog is visible.

### 5) Coverage and Quality Signals

- Coverage tool: `[TODO]` No coverage config or command is visible.
- Current reported coverage: `[TODO]` No coverage report is visible.
- README claims 68 tests; actual test count was not executed, so `[TODO]` verify with `uv run pytest --collect-only`.
- Live API tests are skipped automatically if localhost:8080 is down.
- No CI workflow files are visible in the checkout (`README.md`, `shopmaster-agent/README.md`).

### 6) Evidence

- `shopmaster-agent/tests/conftest.py`
- `shopmaster-agent/tests/fake_shop.py`
- `shopmaster-agent/tests/test_agent.py`
- `shopmaster-agent/tests/test_client.py`
- `shopmaster-agent/tests/test_operations.py`
- `shopmaster-agent/tests/test_parsers.py`
- `shopmaster-agent/tests/test_app.py`
- `shopmaster-agent/tests/test_live_api.py`
- `shopmaster-agent/README.md#L83-L87`

## Extended Sections (Optional)

- Test performance bottlenecks: `[TODO]`
- Historical flaky test catalog: `[TODO]`
