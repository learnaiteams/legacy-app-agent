# Codebase Concerns

## Core Sections (Required)

### 1) Top Risks (Prioritized)

| Severity | Concern | Evidence | Impact | Suggested action |
|----------|---------|----------|--------|------------------|
| High | Write uncertainty after timeout/500 | `shopmaster/client.py#L93-L160`, `operations.py#L134-L156` | An order/status change may have happened even when the client sees failure | Preserve uncertainty check and add stronger reconciliation/idempotency strategy |
| High | No idempotency key for create-order | `legacy-shop/README.md#L65`, `OrderResource.java#L52-L58` | Retried POST can create duplicate order | `[ASK USER]` Is API change allowed? Otherwise keep reconciliation and document residual risk |
| High | Default workshop credentials/keys in source/template | `application.properties`, `operations.py`, `.env.example` | Accidental non-workshop deployment may expose defaults | `[ASK USER]` Which environments are intended? Require secrets/rotation outside workshop |
| Medium | Approval is UI/terminal behavior, not a production API | `shopmaster-agent/README.md#L101-L105` | A real app may need a separate approval endpoint and audit trail | `[ASK USER]` Is production deployment in scope? |
| Medium | `order-status.do` mutates over GET and POST | `OrderResource.java#L237-L244` | Read-only tool annotations/calls can be unsafe | Keep write classification by behavior; consider API modernization |
| Medium | No visible Java tests | `legacy-shop/pom.xml`, `legacy-shop/src/main/java/com/codebasics/legacyshop/` | Java filter/resource/database behavior may regress unnoticed | Add Java test framework/tests or explicitly accept gap |
| Medium | No visible CI workflow | `README.md`, `shopmaster-agent/README.md` | No local evidence of automated gates | `[ASK USER]` Is CI remote-only or intentionally absent? |
| Medium | Shared singleton client/checkpointer behavior differs by UI | `run_agent.py#L81-L82`, `app.py#L36-L41` | Terminal state persists SQLite; browser state is memory | `[ASK USER]` What persistence behavior is intended? |

### 2) Technical Debt

| Debt item | Why it exists | Where | Risk if ignored | Suggested fix |
|-----------|---------------|-------|-----------------|---------------|
| Deliberately inconsistent legacy API | Workshop intentionally demonstrates messy enterprise behavior | `legacy-shop/README.md#L34-L65` | Agent adapter complexity and hidden edge cases | Keep as workshop fixture; add adapter contract tests |
| Broad exception catches | UI/runner/tool safety keeps chat alive | `app.py#L172-L173`, `run_agent.py#L109-L110`, `envelope.py#L36-L37` | Unexpected errors can be hidden or exposed | Add structured logging/error categories |
| No linter/formatter config | `[TODO]` No config visible | `legacy-shop/pom.xml`, `shopmaster-agent/pyproject.toml` | Inconsistent style | `[ASK USER]` Which formatter/linter standards are intended? |
| No Java test framework | `[TODO]` No test dependency/test dir visible | `legacy-shop/pom.xml` | Java behavior not automatically verified | Add JUnit/Quarkus test setup |
| README test count may differ | README says 68 tests; actual count not executed | `shopmaster-agent/README.md#L83-L87` | Documentation can drift | Run collect-only and update README |

### 3) Security Concerns

| Risk | OWASP category | Evidence | Current mitigation | Gap |
|------|----------------|----------|--------------------|-----|
| Default credentials in source/config | A07 / credential management | `application.properties`, `operations.py`, `.env.example` | Workshop defaults; `.env` for keys | Non-workshop secret management/rotation `[TODO]` |
| Custom session token in non-standard header | A07 / auth | `LegacyFilter.java#L24-L51` | Token expiry and one live session | No production auth/OAuth/OIDC integration visible |
| Secrets in environment/template | A02 / cryptographic failures | `.env.example` | `.dockerignore` excludes `.env` | `[TODO]` No secret manager/rotation procedure |
| Broad exception output to UI/error envelope | A09 / error handling | `envelope.py#L36-L37`, `app.py#L42-L43` | Error type/message shown | Sensitive details may leak in non-workshop deployment |
| Legacy API allows status mutation via GET | A01 / broken access control | `OrderResource.java#L237-L244` | Approval middleware applies to agent write tool | Direct API caller can mutate via GET; no authorization beyond session |

### 4) Performance and Scaling Concerns

| Concern | Evidence | Current symptom | Scaling risk | Suggested improvement |
|---------|----------|-----------------|-------------|-----------------------|
| One SQLite connection per call, global write lock | `Db.java#L35-L65` | Serializes writes | Concurrent writers bottleneck | `[TODO]` Benchmark/consider a real database for production |
| Fixed-window in-memory rate limiter | `RateLimiter.java#L12-L30` | Per-process state | Multiple instances lose shared limit | Use shared/distributed limiter if scaled |
| In-memory AuthStore sessions | `AuthStore.java#L12-L38` | Sessions lost on restart | Multiple instances do not share sessions | Use shared session store for multi-instance deployment |
| Agent tool loop recursion limit 25 | `run_agent.py#L99-L102`, README known simplification | Runaway loop stops | `[TODO]` No repeated-call guard | Add repeated-call/loop guard |
| No load/performance test config | `legacy-shop/pom.xml`, `shopmaster-agent/pyproject.toml` | `[TODO]` No benchmark results | Scaling behavior unknown | Add load tests for API/client/agent |

### 5) Fragile/High-Churn Areas

| Area | Why fragile | Churn signal | Safe change strategy |
|------|-------------|-------------|----------------------|
| `legacy-shop/OrderResource.java` | Largest Java file; create/list/detail/status in one class | Initial commit only; git history has 1 commit | Add focused tests before refactoring |
| `shopmaster/client.py` | Central HTTP adaptation/retry/auth | Initial commit only; git history has 1 commit | Add contract tests for every response/failure mode |
| `shopmaster/operations.py` | Tool schemas/descriptions/write safety | Initial commit only | Change schema/docstring and test MCP/LangChain together |
| `app.py` | UI state, approval, streaming, rendering | Initial commit only | Test with Streamlit AppTest before UI changes |
| `Seeder.java` | Deterministic dirty fixture and schema | Initial commit only | Keep fixture behavior pinned; test seed counts |

Terminal `git log -1` has only one commit (`b397ded initial commit`), so high-churn conclusions are `[TODO]`; all files show one commit only.

### 6) `[ASK USER]` Questions

1. [ASK USER] Is this repository intended only as a workshop/demo, or will any component be deployed as a production service?
2. [ASK USER] Are default legacy credentials (`svc_agent` / `Winter2009!`) intentionally workshop-only?
3. [ASK USER] Is API change allowed to add an idempotency key for create-order?
4. [ASK USER] Is production approval/audit behavior in scope, or is terminal/browser approval acceptable?
5. [ASK USER] Is CI intentionally absent, or does a remote workflow/branch-protection rule exist outside the checkout?
6. [ASK USER] Which formatter/linter standards should be adopted?
7. [ASK USER] What persistence behavior is intended for browser chat vs terminal chat?
8. [ASK USER] Should LangSmith tracing be required, optional, or removed?

### 7) Evidence

- Terminal `git log -1` output
- `README.md`
- `legacy-shop/README.md#L34-L65`
- `legacy-shop/src/main/java/com/codebasics/legacyshop/OrderResource.java`
- `shopmaster-agent/shopmaster/client.py`
- `shopmaster-agent/shopmaster/operations.py`
- `shopmaster-agent/agent/agent.py`
- `shopmaster-agent/app.py`
- `shopmaster-agent/README.md#L101-L105`
