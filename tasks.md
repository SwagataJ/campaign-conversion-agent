# Implementation Plan: Campaign Conversion Analytics

## Overview

Build a full-stack conversational analytics application: a FastAPI backend with Gemini-powered agents, multi-source data connectors (MSSQL, Databricks, Azure Blob), and a React/TypeScript frontend with intake chat and metrics panel. Implementation proceeds bottom-up: data layer → agents → API → frontend.

## Tasks

- [ ] 1. Project scaffolding and configuration
  - Create `backend/` directory structure: `agents/`, `connectors/`, `analytics/`
  - Create `backend/requirements.txt` with all dependencies: `fastapi`, `uvicorn`, `google-generativeai`, `pyodbc`, `sqlalchemy`, `databricks-sql-connector`, `azure-storage-blob`, `pyarrow`, `pandas`, `python-dotenv`, `pyyaml`, `hypothesis`, `pytest`, `httpx`
  - Create `backend/.env.example` with all required env vars: `MSSQL_SERVER`, `MSSQL_DATABASE`, `MSSQL_USERNAME`, `MSSQL_PASSWORD`, `DATABRICKS_SERVER_HOSTNAME`, `DATABRICKS_HTTP_PATH`, `DATABRICKS_ACCESS_TOKEN`, `AZURE_STORAGE_ACCOUNT_NAME`, `AZURE_STORAGE_ACCOUNT_KEY`, `AZURE_BLOB_CONTAINER_NAME`, `GEMINI_API_KEY`, `GEMINI_MODEL`
  - Initialise frontend with Vite + React + TypeScript; install `tailwindcss`, `axios`, `recharts`
  - Create `frontend/.env.example` with `VITE_API_BASE_URL`
  - _Requirements: 9.4_

- [ ] 2. Backend data models
  - [ ] 2.1 Implement `backend/models.py` with all dataclasses and TypedDicts
    - `CampaignContext` dataclass with `parquet_path`, `delivery_tables`, `is_multi_channel` properties
    - `IntakeState`, `IntakeResponse`, `SSEEvent` dataclasses
    - Pydantic request/response models for API endpoints
    - _Requirements: 1.1, 2.9, 3.2_

- [ ] 3. Data connectors
  - [ ] 3.1 Implement `backend/connectors/mssql.py` — `MSSQLConnector`
    - `execute(sql, params) -> pd.DataFrame` using pyodbc/SQLAlchemy with parameterised queries only
    - `get_schema(table_name) -> dict` querying `INFORMATION_SCHEMA.COLUMNS`; return `{}` on any exception with a warning log
    - Read credentials from env vars; read-only connection
    - _Requirements: 4.2, 4.4, 4.5, 9.1, 9.4_

  - [ ]* 3.2 Write property test for MSSQLConnector.get_schema failure handling
    - **Property 16: Schema discovery failure does not abort startup**
    - **Validates: Requirements 4.5, 4.6**

  - [ ] 3.3 Implement `backend/connectors/databricks.py` — `DatabricksConnector`
    - `execute(sql, params) -> pd.DataFrame` using databricks-sql-connector with parameterised queries
    - `get_schema(table_name) -> dict`: try `INFORMATION_SCHEMA.COLUMNS`; fall back to `DESCRIBE TABLE` if result is empty (skip rows starting with `#`); return `{}` on exception with warning log
    - _Requirements: 4.3, 4.4, 4.5, 4.8, 9.2, 9.4_

  - [ ] 3.4 Implement `backend/connectors/blob.py` — `BlobConnector`
    - `read_parquet(path) -> pd.DataFrame` using azure-storage-blob + pyarrow; read by column name (not position)
    - Rename `cust_id` → `mobile_id` before returning; return empty DataFrame on `ResourceNotFoundError`
    - _Requirements: 5.1, 8.2_

  - [ ]* 3.5 Write property test for BlobConnector column rename
    - **Property 10: BlobConnector produces mobile_id regardless of column order**
    - **Validates: Requirements 5.1**

- [ ] 4. Schema registry
  - [ ] 4.1 Create `backend/schema_registry.yaml` with static table definitions
    - All MSSQL tables: `dbo.bi_sales`, `billme.bills`, `dboca.dnd_z`, `dboca.whatsapp_campaign`
    - All Databricks tables: `zd_digital_db.zudio_cdp`, `zd_digital_db.store_dim`
    - Blob container path pattern: `campaigns/{campaign_name}/targeted_customers.parquet`
    - Mark all MSSQL and Databricks tables as `discovered_at_runtime: true`
    - _Requirements: 4.1_

  - [ ] 4.2 Implement `backend/schema_registry.py` — `SchemaRegistry`
    - `load(yaml_path, mssql, databricks)`: parse YAML, call `get_schema()` for every `discovered_at_runtime` table, merge live columns into in-memory registry, set `_ready = True`; catch per-table exceptions and store `{}` without aborting
    - `get_table_info(source, table_name) -> dict`
    - `to_prompt_context() -> str`: serialise enriched registry for system prompt injection
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [ ]* 4.3 Write property test for SchemaRegistry failure resilience
    - **Property 16: Schema discovery failure does not abort startup**
    - **Validates: Requirements 4.5, 4.6**

- [ ] 5. Analytics functions
  - [ ] 5.1 Implement `backend/analytics/builder.py` — `build_master_frame`
    - Load targeted customers from Blob (mobile_id, campaign_name)
    - If `delivery_available`: query each delivery table, rename `mobilenumber_hash` → `mobile_id`, add `channel` column, concat, dedup on `(mobile_id, channel)`, pivot to wide format, left-merge onto targeted frame
    - Query `zd_digital_db.zudio_cdp` on `mobile_id` for demographic enrichment
    - Conversion check: query `billme.bills` for `CONCAT(storecode, invoicenumber) AS invoice_no`, query `dbo.bi_sales` for `invoice_no` within campaign window, set `converted` boolean column
    - Postcondition: one row per `mobile_id`, boolean `converted` column present
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6, 5.7_

  - [ ]* 5.2 Write property test for delivery deduplication
    - **Property 11: Delivery dedup preserves per-channel rows**
    - **Validates: Requirements 5.3**

  - [ ]* 5.3 Write property test for MasterFrame uniqueness
    - **Property 13: MasterFrame has exactly one row per targeted customer**
    - **Validates: Requirements 5.6**

  - [ ] 5.4 Implement `backend/analytics/funnel.py` — `compute_funnel`
    - Compute `targeted`, `delivered` (any delivered column is True), `converted`, `conversion_rate`
    - Compute segment breakdowns for `tier`, `ltv_segment`, `age_band`, `city` (skip missing columns)
    - Return dict matching `FunnelMetrics` shape
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6_

  - [ ]* 5.5 Write property test for funnel count consistency
    - **Property 14: Funnel counts are monotonically non-increasing**
    - **Validates: Requirements 6.4, 6.5**

  - [ ]* 5.6 Write property test for segment coverage
    - **Property 15: Segment breakdowns cover all non-null dimension values**
    - **Validates: Requirements 6.6**

- [ ] 6. Checkpoint — analytics layer
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 7. Intake agent
  - [ ] 7.1 Implement `backend/agents/intake_agent.py` — `IntakeAgent`
    - `validate_campaign_name(name) -> str | None`: reject empty or names containing `..`, `/`, `\`; return stripped name otherwise
    - `parse_date_range(text) -> tuple[date|None, date|None]`: parse ISO or natural-language dates; return `(None, None)` on failure; never raise
    - `parse_boolean(text) -> bool` and `parse_channels(text) -> list[str]` helpers
    - `process(session_id, user_message, state) -> IntakeResponse`: drive Q1→Q4 flow; on invalid input return error message and leave `state.current_question` unchanged; on Q3=No skip Q4 and set `channels=[]`; on completion build and return `CampaignContext`
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8, 2.9, 2.10, 8.4, 9.3_

  - [ ]* 7.2 Write property test for campaign name validation
    - **Property 3: Campaign name validation rejects invalid inputs**
    - **Validates: Requirements 2.2, 9.3**

  - [ ]* 7.3 Write property test for date range validation
    - **Property 4: Date range validation enforces ordering**
    - **Validates: Requirements 2.4**

  - [ ]* 7.4 Write property test for intake state immutability on invalid input
    - **Property 5: Intake state does not advance on invalid input**
    - **Validates: Requirements 2.10, 8.4**

  - [ ]* 7.5 Write property test for empty channel rejection
    - **Property 6: Empty channel selection is rejected**
    - **Validates: Requirements 2.8**

  - [ ]* 7.6 Write property test for completed intake context validity
    - **Property 7: Completed intake produces a valid CampaignContext**
    - **Validates: Requirements 2.9**

- [ ] 8. Analytics agent
  - [ ] 8.1 Implement `backend/agents/analytics_agent.py` — `AnalyticsAgent`
    - Define tool schemas for `query_mssql`, `query_databricks`, `read_campaign_parquet`
    - Implement `dispatch_tool(name, input, context) -> pd.DataFrame`: route to correct connector; catch all connector exceptions and return empty DataFrame with `_error` column; log every call
    - Implement `run(question, context, history) -> AsyncGenerator[SSEEvent]`: build system prompt with `schema_registry.to_prompt_context()`, run Gemini tool-calling loop (max 10 iterations), yield `text_delta` → optional `metrics` → `done`; yield `error` on max iterations; never expose tool internals in stream
    - `extract_metrics_json(text) -> dict | None`: parse embedded JSON metrics block from LLM response
    - _Requirements: 3.3, 3.4, 3.5, 3.6, 3.7, 3.8, 8.1_

  - [ ]* 8.2 Write property test for SSE stream termination
    - **Property 9: SSE stream always terminates with exactly one terminal event**
    - **Validates: Requirements 3.6, 3.7**

  - [ ]* 8.3 Write property test for dispatch_tool error handling
    - **Property 17: dispatch_tool never raises on connector error**
    - **Validates: Requirements 8.1**

- [ ] 9. Session manager and FastAPI app
  - [ ] 9.1 Implement `SessionManager` in `backend/main.py`
    - `create_session() -> str`: generate UUID v4 session_id
    - `get_context`, `set_context`, `get_history`, `append_message` per session
    - Return 404 for unknown session_id
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 9.5_

  - [ ]* 9.2 Write property test for session ID uniqueness and isolation
    - **Property 1: Session IDs are unique**
    - **Property 2: Session state is isolated**
    - **Validates: Requirements 1.1, 1.2, 1.3**

  - [ ] 9.3 Implement FastAPI routes in `backend/main.py`
    - `POST /session/start` → create session, return `{session_id}`
    - `POST /session/{id}/intake` → call `IntakeAgent.process`, store context when complete
    - `POST /session/{id}/query` → reject with 400 if intake incomplete; stream `AnalyticsAgent.run` as SSE (`text/event-stream`)
    - `GET /session/{id}/context` → return stored `CampaignContext`
    - Configure CORS for `localhost:5173`
    - Wire `SchemaRegistry.load()` in `startup` event before `AnalyticsAgent` is instantiated; block queries until `registry._ready`
    - _Requirements: 1.4, 3.1, 3.2, 4.7, 7.1_

  - [ ]* 9.4 Write property test for pre-intake query rejection
    - **Property 8: Analytics queries are rejected before intake completes**
    - **Validates: Requirements 3.1**

- [ ] 10. Checkpoint — backend complete
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 11. Frontend types and API client
  - [ ] 11.1 Create `frontend/src/types/index.ts`
    - `CampaignContext`, `FunnelMetrics`, `SegmentBreakdown`, `ChatMessage`, `IntakeResponse` interfaces matching backend models
    - _Requirements: 7.2, 7.5, 7.6_

  - [ ] 11.2 Implement `frontend/src/api/client.ts`
    - `startSession() -> Promise<string>`
    - `sendIntakeMessage(sessionId, message) -> Promise<IntakeResponse>`
    - `streamQuery(sessionId, message, onTextDelta, onMetrics, onDone, onError)`: consume SSE stream, dispatch callbacks per event type
    - Base URL from `VITE_API_BASE_URL` env var
    - _Requirements: 3.2, 7.5, 7.6_

- [ ] 12. Frontend components
  - [ ] 12.1 Implement `frontend/src/hooks/useSession.ts`
    - Manage `sessionId`, `intakeComplete`, `context`, `messages` state
    - Expose `sendIntake`, `sendQuery` actions
    - _Requirements: 7.1, 7.2, 7.3_

  - [ ] 12.2 Implement `frontend/src/components/StructuredInput.tsx`
    - Render correct widget per `questionType`: text input, date-range picker, yes/no toggle, multi-select checkboxes
    - Call `onSubmit(value)` on user confirmation
    - _Requirements: 7.2_

  - [ ] 12.3 Implement `frontend/src/components/IntakeChat.tsx`
    - Chat-style message list + `StructuredInput` widget for current question
    - Call `onComplete(context)` when `IntakeResponse.complete` is true
    - _Requirements: 7.1, 7.2_

  - [ ] 12.4 Implement `frontend/src/components/ContextBar.tsx`
    - Pill bar showing `campaign_name`, date range, channels from `CampaignContext`
    - _Requirements: 7.4_

  - [ ] 12.5 Implement `frontend/src/components/MetricsPanel.tsx`
    - Funnel bar chart (targeted → delivered → converted) using recharts
    - Segment breakdown table grouped by dimension
    - Accepts `metrics: FunnelMetrics | null`; renders placeholder when null
    - _Requirements: 7.3, 7.6_

  - [ ] 12.6 Implement `frontend/src/components/QueryChat.tsx`
    - Chat message list with streaming text append on `text_delta` events
    - Text input + send button; disable during active stream
    - Call `onMetrics(metrics)` when `metrics` SSE event received
    - _Requirements: 7.3, 7.5_

  - [ ] 12.7 Wire everything in `frontend/src/App.tsx`
    - Session start screen with "Start New Analysis" button
    - Transition: start screen → intake view → query view (60/40 split with `QueryChat` + `MetricsPanel`)
    - Render `ContextBar` above query view
    - _Requirements: 7.1, 7.2, 7.3, 7.4_

- [ ] 13. Final checkpoint — full stack integration
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Property tests use `hypothesis`; integration tests use `pytest` + `httpx.AsyncClient`
- Each property test task references the specific property number from the design document
- All SQL must use parameterised queries — no f-string interpolation of user input
- `SchemaRegistry.load()` must complete before `AnalyticsAgent` is instantiated (enforced in FastAPI startup event)
