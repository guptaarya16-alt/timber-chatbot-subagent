# Timber Chatbot Subagent

How I built a chatbot **subagent** on top of an existing test-case generation agent (the "Testing Agent"). The chatbot sits on every screen of the app. It answers questions, moves users between screens, and edits or regenerates test cases. It does this by handing the work to the existing Testing Agent workflow instead of writing test cases itself.

This repo is an architecture write-up, not source code. It covers three parts:

1. [Chatbot backend](#1-chatbot-backend-fastapi--python): FastAPI service and agent logic
2. [Chatbot frontend](#2-chatbot-frontend-nextjs--react): Next.js chat UI and BFF proxy
3. [LLM token-usage tracking](#3-llm-token-usage-tracking): cost and usage observability for every LLM call

---

## Architecture at a glance

```mermaid
flowchart TD
    FE["FE chat bubble<br/>(any screen)"] -->|POST /api/proxy/...| Proxy["Next.js BFF proxy<br/>(auth + upstream routing)"]
    Proxy -->|POST /chatbot/timber/chat| Route["chatbot_routes.timber_chat"]
    Route -->|PHI/PII scrub| Scrub["scrub_json()"]
    Route -->|get_or_create session| Store["_Store (in-memory dict)<br/>keyed by session_id"]
    Route --> Agent["TimberChatbotAgent.handle_message"]
    Agent -->|single LLM call| LLM["LLM gateway<br/>(token_service.generate_text)"]
    LLM -->|JSON envelope: intent + payload| Agent
    LLM -.->|usage record| Usage["Token usage collection<br/>(MongoDB)"]
    Agent -->|intent=chat| Reply1["assistant_message"]
    Agent -->|intent=navigate| Reply2["route + options"]
    Agent -->|intent=edit_current_test_case| Regen["regenerate_testcases<br/>(Testing Agent workflow)"]
    Regen --> Payload["PayloadGenerationNode<br/>(fresh claim/payload data)"]
    Payload --> Persist["_persist_edited_case<br/>→ MCP save_test_cases_batch_v1"]
    Agent -->|intent=regenerate| Confirm["pending_regeneration<br/>(awaits user confirm)"]
```

---

## 1. Chatbot backend (FastAPI + Python)

### Tech stack

**Language and runtime**
- Python 3.10+

**Web framework**
- **FastAPI** (0.115.x) serves the whole API, including the chatbot routes
- **Uvicorn** (0.34.x, `[standard]`) is the ASGI server
- **Starlette** `BaseHTTPMiddleware` runs custom middleware: correlation-ID injection, request-size limits and a timeout for AI routes

**Data validation and schemas**
- **Pydantic v2** + `pydantic-settings` define the request and response schemas (`TimberChatRequest`, `TimberChatResponse`, `TimberChatPageContext`). `AliasChoices` lets them accept both snake_case and camelCase.

**Agent orchestration**
- **LangGraph** powers the wider `BRDTestCaseWorkflow` (the test-case generation graph). The chatbot hands off to it for regeneration.
- **langgraph-checkpoint-mongodb** checkpoints graph state for the wider Testing Agent.
- The chat turn itself is a hand-rolled, lightweight agent class (`TimberChatbotAgent`), not a LangGraph graph. Each turn is one LLM call that returns a JSON envelope.

**LLM**
- An internal LLM gateway backed by Azure OpenAI and Anthropic. It is called through `token_service.generate_text(...)` with OAuth2 client-credential tokens; `python-jose` handles the JWTs.
- Prompt templates are a system prompt plus `build_user_prompt`.

**Persistence and data layer**
- **MongoDB** (`pymongo[srv]`) stores the wider app's test cases, BRDs and audit logs.
- Chat session state is **in memory only**, on purpose: no Lambda, Docker, Mongo or Redis dependency for sessions.
- An **MCP (Model Context Protocol) repository** layer is how the chatbot reads and saves test cases. It calls tools such as `get_test_cases_v1` and `save_test_cases_batch_v1` instead of querying Mongo directly.

**Supporting libraries**
- `structlog`: structured JSON logging bound to correlation IDs
- `tenacity`: retries
- `json-repair`: fixes malformed JSON from the LLM
- `jinja2`: templating
- `boto3`: optional AWS Secrets Manager integration, off when running locally

**Dev and test tooling**
- `pytest`, `pytest-asyncio`, `pytest-mock`, `pytest-cov` (70% coverage gate), `httpx`
- `ruff` for linting, `mypy` for type checking
- **uv** for packages and dependencies

### How it works

1. **One entry point.** Every screen's chat bubble posts to `POST /chatbot/timber/chat`. That router is registered in the FastAPI app factory.

2. **PHI scrubbing at the route.** `page_context` passes through `scrub_json` before the agent sees it. The agent never receives raw PHI, which also keeps it pure and easy to test.

3. **Short-lived, in-memory sessions.** `_Store` is a `Dict[str, TimberChatSession]` guarded by an `asyncio.Lock`. The first call creates a session and returns its `session_id`; later calls send that ID back.

4. **One LLM call per turn.** The agent builds a prompt from the system prompt, the page context and the conversation so far. It makes one LLM call, which returns a JSON envelope that sorts the turn into one of four intents:
   - `chat`: a plain reply
   - `navigate`: sends the user to another screen. Fixed keyword shortcuts are tried first and the LLM is the fallback. Ambiguous terms get a follow-up question.
   - `regenerate`: bulk regeneration. The user must confirm before it runs.
   - `edit_current_test_case`: edits the single test case on screen

5. **Code-based checks on top of the LLM.** If the model labels a turn `chat` but the message reads like an edit and a test case is on screen, a phrase check overrides the intent to `edit_current_test_case`. A PHI guardrail (`detect_real_data_request`) blocks any request for real or production data before the Testing Agent runs.

6. **The chatbot never writes test cases itself.** For edits and regeneration it builds a **Scoped Revision Request** and passes it to the existing `RegenerateTestcases.regenerate_testcases(...)` service, the same one the full workflow uses. It then re-runs `PayloadGenerationNode` to refresh the test data.

7. **Edits supersede instead of overwrite.** The old case is marked `superseded` (shown in red strikethrough) and the new one is labeled `EDIT:`. The suite is shaped to match the MCP `save_test_cases_batch_v1` schema, cached in the process and saved through the MCP tools.

8. **Middleware.** CORS (permissive for localhost in dev), correlation-ID propagation for tracing, a 10 MB request-size limit, and a 30-minute timeout on `/ai/*` routes for slow reasoning calls.

---

## 2. Chatbot frontend (Next.js + React)

### Tech stack

**Core**
- **Next.js (App Router) + React** for the UI and route-level integration. The chat UI lives in `TimberChatWindow.tsx`.
- **TypeScript** for typed chatbot request and response contracts and UI state (`timberChatbot.ts`).
- **Material UI (MUI) + MUI Icons** for panels, inputs, buttons, status chips and icons.
- **Notistack** for snackbar notifications and warnings, such as edge cases in edit responses.

**Networking and backend integration**
- **Fetch API**, wrapped in a client module (`timber.ts`) for chat, health checks and session delete.
- **BFF proxy with Next.js route handlers.** The frontend calls `/api/proxy/...` instead of the backend directly. `proxyUtils.ts` resolves the upstream target from the namespace and path; the catch-all route handler `api/proxy/[...path]/route.ts` forwards headers and bodies and passes responses through.
- **Server-side auth and sessions (iron-session).** Before each upstream call, the proxy gets or refreshes the access token. A mutex makes concurrent requests share one token refresh.
- **Config from environment variables.** Base URLs for the local chatbot backend and the gateway come from env vars.

**State and UX**
- **React hooks** (`useState`, `useEffect`, `useCallback`, `useRef`) handle sending, loading and error state, health polling and retries.
- **React Context** (`PageContextProvider.tsx`) shares page context (route, tab, extra metadata) and edit callbacks, so the chatbot knows what the user is looking at.
- **Test-case editing.** Edit responses from the chatbot are pushed into test-case pages through the context, and the UI applies them as patches.

**Quality and tooling**
- **Vitest + Testing Library** test the API client (`timber.test.ts`), the UI's resilience (`TimberChatWindow.test.tsx`) and the proxy resolver (`proxyUtils.test.ts`).
- **pnpm** as package manager, **Biome** for linting and formatting, **Husky** for pre-commit checks.

### How it was built

1. Built the chat UI component with MUI and React hooks.
2. Added a typed API client for chat, health and session operations.
3. Routed requests through a Next.js proxy for consistent auth and upstream routing.
4. Added proxy rules that send chatbot calls to the local chatbot backend and everything else to the gateway, by namespace.
5. Added page context and an edit-payload handoff so chatbot actions can update the test-case UI.
6. Added focused unit tests for API behavior, UI resilience and proxy routing.

---

## 3. LLM token-usage tracking

Every call to the LLM gateway records its token usage, so cost can be tracked per BRD, per agent and per endpoint.

### Tech stack

- **MongoDB** (`pymongo[srv]`), collection `agentic_horizon_token_usage`
- **Pydantic v2**: the `HorizonTokenUsageDocument` schema
- **`threading.Lock`**: thread-safe lazy singleton setup. It is a thread lock rather than an asyncio one because the Mongo writes run on a thread pool.
- **`asyncio.to_thread`**: runs the synchronous pymongo write off the event loop
- The existing internal `MongoDBService` / `MongoDBManager` wrapper, reused instead of calling pymongo directly

### How it was built

**1. Schema first**

```python
class HorizonTokenUsageDocument(BaseModel):
    brd_id: str
    horizon_endpoint: str
    input_tokens: int = 0
    output_tokens: int = 0
    total_tokens: int = 0
    agent_name: Optional[str] = None
    source_function: Optional[str] = None
    created_at: datetime = Field(default_factory=lambda: datetime.now(timezone.utc))
    metadata: Optional[Dict[str, Any]] = None
```

**2. Token counts, with a fallback**

`extract_token_counts()`:
- Reads both OpenAI-style (`prompt_tokens`/`completion_tokens`) and Anthropic-style (`input_tokens`/`output_tokens`) usage keys, since the gateway sits in front of both.
- Checks `"key" in usage` instead of `.get(...) or ...`, so a real `0` isn't thrown away as falsy.
- If the response has no `usage` block, it estimates about 4 characters per token from the prompt and response text, so it still records a number instead of zero.

**3. Lazy singleton for saving records**

`HorizonTokenUsagePersistence._get_manager()`:
- Uses **double-checked locking** (an `_initialized` flag plus a `threading.Lock`) so concurrent first callers don't each open a Mongo connection.
- On the first successful setup, creates the compound index `[("brd_id", 1), ("created_at", -1)]` for fast per-BRD queries sorted by time.
- If setup fails, it logs a warning and leaves `_initialized = False`, so the next call tries again. A brief connection failure doesn't switch tracking off for good. This follows an existing `TracePersistence` class in the codebase.

**4. Best-effort `record()` API**

```python
HorizonTokenUsagePersistence.record(
    brd_id=..., horizon_endpoint=..., response_data=..., prompt=..., response_text=...,
    agent_name=..., source_function=..., metadata=...,
)
```
- Everything is wrapped in `try/except` and any failure returns `None`. Tracking can never break or slow down the main LLM call.
- Inserts with `add_timestamps=False`, since `created_at` is already set.

**5. Added to every LLM call site without blocking**

```python
await asyncio.to_thread(
    HorizonTokenUsagePersistence.record,
    brd_id=brd_id or "unknown",
    horizon_endpoint="/v2/text/chats",
    response_data=result,
    prompt=prompt,
    response_text=response_text,
    agent_name=self._agent_name,
    source_function="TokenGenerator.generate_text",
)
```
The same pattern is used at every LLM call site (summary generator, differential summary, test-case classifier, edit-ID extractor). Each passes its own `horizon_endpoint` and `source_function` so every record shows where it came from.

**6. Easy to query**

Every record has `brd_id`, `agent_name`, `source_function`, `horizon_endpoint` and `created_at`, with an index on `(brd_id, created_at)`. That makes it cheap to answer questions like "how many tokens did BRD X cost across all agents?" or "which agent uses the most tokens?" straight from Mongo.

### Pattern summary

Pydantic schema → best-effort lazy-singleton repository (thread-safe setup that retries after failures) → fire-and-forget call at each LLM call site (`asyncio.to_thread`) → indexed Mongo collection for cost and usage analytics. Throughout, the goal is that tracking can never hurt the main LLM flow: every failure path logs and returns `None` instead of raising.
