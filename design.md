# Design Document: Campaign Conversion Analytics

## Overview

A full-stack conversational analytics application that helps retail analytics teams measure marketing campaign performance. Users interact via a chat interface to ask natural-language questions about a campaign; a FastAPI backend orchestrates an LLM-powered agent that queries MS SQL Server, Databricks SQL, and Azure Blob Storage, then streams a natural-language answer with supporting metrics back to a React frontend.

The application is session-based. Every session begins with a structured intake flow that collects campaign context (name, dates, delivery availability, channels), then opens a free-form query interface backed by a tool-calling agent loop.

## Architecture

```mermaid
graph TD
    Browser["React Frontend\n(TypeScript + Tailwind)"]
    API["FastAPI Backend"]
    IntakeAgent["Intake Agent\n(Gemini)"]
    AnalyticsAgent["Analytics Agent\n(Gemini, configurable, tool-calling)"]
    MSSQL["MS SQL Server\ndbo.bi_sales\nbillme.bills\ndboca.dnd_z\ndboca.whatsapp_campaign"]
    Databricks["Databricks SQL\nzd_digital_db.zudio_cdp\nzd_digital_db.store_dim"]
    Blob["Azure Blob Storage\nParquet files"]
    SchemaReg["SchemaRegistry\n(YAML + live discovery)"]

    Browser -->|"POST /session/start"| API
    Browser -->|"POST /session/{id}/intake"| API
    Browser -->|"POST /session/{id}/query (SSE)"| API
    Browser -->|"GET /session/{id}/context"| API

    API --> IntakeAgent
    API --> AnalyticsAgent
    API --> SchemaReg
    SchemaReg -->|"get_schema(table)"| MSSQL
    SchemaReg -->|"get_schema(table)"| Databricks

    AnalyticsAgent -->|"query_mssql(sql)"| MSSQL
    AnalyticsAgent -->|"query_databricks(sql)"| Databricks
    AnalyticsAgent -->|"read_campaign_parquet()"| Blob
```

## Sequence Diagrams

### Intake Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as FastAPI
    participant IA as IntakeAgent
    participant LLM as Gemini

    U->>FE: Click "Start New Analysis"
    FE->>API: POST /session/start
    API-->>FE: { session_id }

    loop Q1 → Q4 (conversational)
        U->>FE: Provide answer
        FE->>API: POST /session/{id}/intake { message }
        API->>IA: process(message, state)
        IA->>LLM: prompt with current question + validation rules
        LLM-->>IA: next question or validation error
        IA-->>API: IntakeResponse { next_question, complete, context? }
        API-->>FE: IntakeResponse
        FE-->>U: Render next question widget
    end

    Note over API: CampaignContext stored in session
```

### Analytics Query Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant API as FastAPI
    participant AA as AnalyticsAgent
    participant LLM as Gemini
    participant DS as Data Sources

    U->>FE: Ask question
    FE->>API: POST /session/{id}/query (SSE)
    API->>AA: run(question, context)

    loop Tool-calling loop
        AA->>LLM: messages + tool definitions + schema_registry
        LLM-->>AA: tool_use block
        AA->>DS: Execute tool (query_mssql / query_databricks / read_campaign_parquet)
        DS-->>AA: DataFrame result
        AA->>LLM: tool_result block
    end

    LLM-->>AA: Final text answer + metrics JSON
    AA-->>API: Stream chunks via SSE
    API-->>FE: SSE events (text_delta, metrics, done)
    FE-->>U: Render answer + charts
```

## Components and Interfaces

### Backend Components

#### SessionManager

**Purpose**: Maintains in-memory session state (CampaignContext + conversation history).

**Interface**:
```python
class SessionManager:
    def create_session(self) -> str: ...          # returns session_id (UUID)
    def get_context(self, session_id: str) -> CampaignContext | None: ...
    def set_context(self, session_id: str, ctx: CampaignContext) -> None: ...
    def get_history(self, session_id: str) -> list[dict]: ...
    def append_message(self, session_id: str, role: str, content: str) -> None: ...
```

#### IntakeAgent

**Purpose**: Conversational agent that collects Q1–Q4 and builds a `CampaignContext`. Uses Gemini to drive the conversational flow and validate user responses.

**Interface**:
```python
class IntakeAgent:
    async def process(
        self,
        session_id: str,
        user_message: str,
        state: IntakeState
    ) -> IntakeResponse: ...
```

#### AnalyticsAgent

**Purpose**: Tool-calling agent loop that answers free-form analytics questions.

**Interface**:
```python
class AnalyticsAgent:
    async def run(
        self,
        question: str,
        context: CampaignContext,
        history: list[dict]
    ) -> AsyncGenerator[SSEEvent, None]: ...
```

#### Data Connectors

```python
class MSSQLConnector:
    def execute(self, sql: str, params: dict) -> pd.DataFrame: ...
    def get_schema(self, table_name: str) -> dict:
        """
        Queries INFORMATION_SCHEMA.COLUMNS for the given table.
        Returns {column_name: {type, nullable}} or {} on failure.
        """

class DatabricksConnector:
    def execute(self, sql: str, params: dict) -> pd.DataFrame: ...
    def get_schema(self, table_name: str) -> dict:
        """
        Queries INFORMATION_SCHEMA.COLUMNS (or DESCRIBE TABLE) for the given table.
        Returns {column_name: {type, nullable}} or {} on failure.
        """

class BlobConnector:
    def read_parquet(self, path: str) -> pd.DataFrame:
        """
        Reads Parquet by column name (not position).
        Renames 'cust_id' → 'mobile_id' for downstream join compatibility.

        Identifier mapping across all sources:
          - Parquet (targeted_customers): cust_id → renamed to mobile_id on read
          - zd_digital_db.zudio_cdp:      mobile_id (canonical key, no rename needed)
          - billme.bills:                 mobile_id (canonical key)
          - dbo.bi_sales:                 invoice_no (joined via billme.bills bridge)
          - dboca.dnd_z / dboca.whatsapp_campaign: mobilenumber_hash (= mobile_id in hashed form)
        """
```

#### SchemaRegistry

**Purpose**: Loads the static YAML (table names, sources, join keys, path patterns), then enriches it at startup by calling `get_schema()` on each connector for each registered table. Exposes the merged, live-column registry to the analytics agent.

**Interface**:
```python
class SchemaRegistry:
    def load(
        self,
        yaml_path: str,
        mssql: MSSQLConnector,
        databricks: DatabricksConnector
    ) -> None:
        """
        Loads YAML, then calls get_schema() for every MSSQL and Databricks table.
        Merges discovered columns into the in-memory registry.
        Blob schema remains static (defined in YAML).
        Must complete before AnalyticsAgent is instantiated.
        """

    def get_table_info(self, source: str, table_name: str) -> dict:
        """Returns merged table metadata including live-discovered columns."""

    def to_prompt_context(self) -> str:
        """Serialises the enriched registry to a string for injection into the system prompt."""
```

#### Analytics Functions

```python
def build_master_frame(ctx: CampaignContext) -> pd.DataFrame:
    """
    Joins targeted customers (Blob: cust_id→mobile_id, campaign_name) + delivery data
    (MSSQL: dboca.dnd_z / dboca.whatsapp_campaign, joined on mobilenumber_hash = mobile_id)
    + customer master (Databricks: zd_digital_db.zudio_cdp, joined on mobile_id)
    + conversion check via billme.bills bridge → dbo.bi_sales into a single denormalised
    frame keyed on mobile_id. zd_digital_db.store_dim can be joined on store_id (shared
    with dbo.bi_sales) to enrich the frame with store-level attributes when needed.
    """

def compute_funnel(master: pd.DataFrame, ctx: CampaignContext) -> dict:
    """
    Returns funnel counts: targeted, delivered, converted.
    Also returns segment breakdowns by tier, ltv_segment, age_band, city.
    """
```

### Frontend Components

#### `IntakeChat`

**Purpose**: Renders the conversational intake flow with structured input widgets per question.

**Props**:
```typescript
interface IntakeChatProps {
  sessionId: string;
  onComplete: (context: CampaignContext) => void;
}
```

#### `QueryChat`

**Purpose**: Left-panel chat interface for free-form analytics questions.

**Props**:
```typescript
interface QueryChatProps {
  sessionId: string;
  context: CampaignContext;
  onMetrics: (metrics: FunnelMetrics) => void;
}
```

#### `MetricsPanel`

**Purpose**: Right-panel displaying funnel chart, segment table, and context bar.

**Props**:
```typescript
interface MetricsPanelProps {
  metrics: FunnelMetrics | null;
  context: CampaignContext;
}
```

#### `StructuredInput`

**Purpose**: Renders the appropriate input widget (text, date-range picker, yes/no toggle, multi-select) based on the current intake question.

**Props**:
```typescript
interface StructuredInputProps {
  questionType: "text" | "date_range" | "boolean" | "multi_select";
  options?: string[];
  onSubmit: (value: unknown) => void;
}
```

## Data Models

### Backend

```python
from dataclasses import dataclass, field
from datetime import date
from typing import Literal

@dataclass
class CampaignContext:
    campaign_name: str
    campaign_start: date
    campaign_end: date
    delivery_available: bool
    channels: list[Literal["rcs_sms", "whatsapp"]] = field(default_factory=list)

    @property
    def parquet_path(self) -> str:
        return f"campaigns/{self.campaign_name}/targeted_customers.parquet"

    @property
    def delivery_tables(self) -> list[str]:
        mapping = {"rcs_sms": "dboca.dnd_z", "whatsapp": "dboca.whatsapp_campaign"}
        return [mapping[c] for c in self.channels]

    @property
    def is_multi_channel(self) -> bool:
        return len(self.channels) > 1

@dataclass
class IntakeState:
    current_question: int = 1          # 1..4
    answers: dict = field(default_factory=dict)
    complete: bool = False

@dataclass
class IntakeResponse:
    message: str                        # next question or confirmation text
    question_type: str                  # "text" | "date_range" | "boolean" | "multi_select"
    options: list[str] | None = None
    complete: bool = False
    context: CampaignContext | None = None

@dataclass
class SSEEvent:
    event: Literal["text_delta", "metrics", "error", "done"]
    data: str | dict
```

### Frontend

```typescript
interface CampaignContext {
  campaign_name: string;
  campaign_start: string;   // ISO date
  campaign_end: string;
  delivery_available: boolean;
  channels: ("rcs_sms" | "whatsapp")[];
}

interface FunnelMetrics {
  targeted: number;
  delivered: number | null;
  converted: number;
  conversion_rate: number;
  segments: SegmentBreakdown[];
}

interface SegmentBreakdown {
  dimension: string;   // "tier" | "ltv_segment" | "age_band" | "city"
  value: string;
  targeted: number;
  converted: number;
  conversion_rate: number;
}

interface ChatMessage {
  role: "user" | "assistant";
  content: string;
  metrics?: FunnelMetrics;
}

interface IntakeResponse {
  message: string;
  question_type: "text" | "date_range" | "boolean" | "multi_select";
  options?: string[];
  complete: boolean;
  context?: CampaignContext;
}
```

### Schema Registry (YAML)

```yaml
# schema_registry.yaml
# Column details for MSSQL and Databricks tables are NOT hardcoded here.
# They are discovered at runtime by querying the live databases via get_schema().
# Only table names, sources, join keys, and path patterns are defined statically.
sources:
  mssql:
    tables:
      dbo.bi_sales:
        description: "Invoice-level retail sales data"
        join_key: invoice_no
        discovered_at_runtime: true
      billme.bills:
        description: "Bridge table linking customer identity to sales invoices"
        join_key: mobile_id
        discovered_at_runtime: true
        notes: >
          Acts as the bridge between mobile_id (customer identity) and dbo.bi_sales.
          Conversion join: CONCAT(storecode, invoicenumber) = dbo.bi_sales.invoice_no
          (no separator between storecode and invoicenumber).
          Schema is discovered at runtime.
      dboca.dnd_z:
        description: "RCS/SMS campaign delivery records"
        join_key: mobilenumber_hash
        discovered_at_runtime: true
        notes: >
          mobilenumber_hash corresponds to mobile_id in the customer identity.
          Filter by campaign_name; join to targeted customer list via mobilenumber_hash.
          Exact mapping to mobile_id should be confirmed at runtime via schema discovery.
      dboca.whatsapp_campaign:
        description: "WhatsApp campaign delivery records"
        join_key: mobilenumber_hash
        discovered_at_runtime: true
        notes: >
          mobilenumber_hash corresponds to mobile_id in the customer identity.
          Filter by campaign_name; join to targeted customer list via mobilenumber_hash.
          Exact mapping to mobile_id should be confirmed at runtime via schema discovery.
  databricks:
    tables:
      zd_digital_db.zudio_cdp:
        description: "Customer demographic and value segmentation data"
        join_key: mobile_id
        discovered_at_runtime: true
        notes: >
          The canonical customer identifier is mobile_id, consistent with all other sources.
          No rename needed — mobile_id is the spine key throughout the master frame.
      zd_digital_db.store_dim:
        description: "Store-level dimension data"
        join_key: store_id
        discovered_at_runtime: true  blob:
    containers:
      campaigns:
        path_pattern: "campaigns/{campaign_name}/targeted_customers.parquet"
        description: "Parquet file listing customers targeted by a campaign"
        columns:
          cust_id:      {type: str, description: "Customer identifier; aliased to mobile_id on read"}
          campaign_name:{type: str}
        notes: >
          Only these two columns exist. Column order is not guaranteed — always read by
          column name. The connector renames cust_id → mobile_id before returning the
          DataFrame so downstream joins use the canonical mobile_id key.
```

## Algorithmic Pseudocode

### Schema Discovery — MSSQLConnector.get_schema

```pascal
PROCEDURE MSSQLConnector.get_schema(table_name: str) -> dict
  INPUT: table_name — name of the table to introspect
  OUTPUT: columns — dict mapping column_name to {type, nullable}

  SEQUENCE
    TRY
      rows ← execute(
        "SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE "
        "FROM INFORMATION_SCHEMA.COLUMNS "
        "WHERE TABLE_NAME = :table",
        params={"table": table_name}
      )
      columns ← {}
      FOR each row IN rows:
        columns[row.COLUMN_NAME] ← {
          "type": row.DATA_TYPE,
          "nullable": row.IS_NULLABLE == "YES"
        }
      RETURN columns
    CATCH (ConnectionError, PermissionError, Exception) AS e:
      LOG warning: f"Schema discovery failed for MSSQL table '{table_name}': {e}"
      RETURN {}
  END SEQUENCE
END PROCEDURE
```

### Schema Discovery — DatabricksConnector.get_schema

```pascal
PROCEDURE DatabricksConnector.get_schema(table_name: str) -> dict
  INPUT: table_name — name of the table to introspect
  OUTPUT: columns — dict mapping column_name to {type, nullable}

  SEQUENCE
    TRY
      # Prefer INFORMATION_SCHEMA; fall back to DESCRIBE TABLE
      rows ← execute(
        "SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE "
        "FROM INFORMATION_SCHEMA.COLUMNS "
        "WHERE TABLE_NAME = :table",
        params={"table": table_name}
      )
      IF rows is empty:
        rows ← execute(f"DESCRIBE TABLE {table_name}", params={})
        # DESCRIBE TABLE returns: col_name, data_type, comment
        columns ← {}
        FOR each row IN rows:
          IF row.col_name does NOT start with "#":   # skip partition/metadata rows
            columns[row.col_name] ← {
              "type": row.data_type,
              "nullable": True   # DESCRIBE TABLE does not expose nullability
            }
        RETURN columns
      columns ← {}
      FOR each row IN rows:
        columns[row.COLUMN_NAME] ← {
          "type": row.DATA_TYPE,
          "nullable": row.IS_NULLABLE == "YES"
        }
      RETURN columns
    CATCH (ConnectionError, PermissionError, Exception) AS e:
      LOG warning: f"Schema discovery failed for Databricks table '{table_name}': {e}"
      RETURN {}
  END SEQUENCE
END PROCEDURE
```

### Schema Discovery — SchemaRegistry.load

```pascal
PROCEDURE SchemaRegistry.load(yaml_path, mssql_connector, databricks_connector)
  INPUT: yaml_path — path to schema_registry.yaml
  INPUT: mssql_connector — live MSSQLConnector instance
  INPUT: databricks_connector — live DatabricksConnector instance

  SEQUENCE
    # Step 1: Load static YAML (table names, join keys, path patterns)
    static_registry ← parse_yaml(yaml_path)
    in_memory_registry ← deep_copy(static_registry)

    # Step 2: Discover MSSQL table schemas
    FOR each (table_name, table_meta) IN static_registry["sources"]["mssql"]["tables"]:
      IF table_meta.get("discovered_at_runtime") == True:
        live_columns ← mssql_connector.get_schema(table_name)
        IF live_columns is empty:
          LOG warning: f"No columns discovered for MSSQL table '{table_name}'; using empty schema"
        in_memory_registry["sources"]["mssql"]["tables"][table_name]["columns"] ← live_columns

    # Step 3: Discover Databricks table schemas
    FOR each (table_name, table_meta) IN static_registry["sources"]["databricks"]["tables"]:
      IF table_meta.get("discovered_at_runtime") == True:
        live_columns ← databricks_connector.get_schema(table_name)
        # table_name may be fully qualified (e.g. "zd_digital_db.zudio_cdp", "zd_digital_db.store_dim")
        IF live_columns is empty:
          LOG warning: f"No columns discovered for Databricks table '{table_name}'; using empty schema"
        in_memory_registry["sources"]["databricks"]["tables"][table_name]["columns"] ← live_columns

    # Step 4: Blob schema stays as-is (static, defined in YAML)

    self._registry ← in_memory_registry
    self._ready ← True
  END SEQUENCE

  POSTCONDITION: self._ready == True
  POSTCONDITION: For every discovered_at_runtime table, columns key exists (may be empty dict on failure)
END PROCEDURE
```



```python
ALGORITHM run_intake(session_id, user_message, state: IntakeState) -> IntakeResponse:
    PRECONDITION: state.current_question IN {1, 2, 3, 4}
    PRECONDITION: user_message is non-empty string

    IF state.current_question == 1:
        campaign_name = validate_campaign_name(user_message)
        IF campaign_name is None:
            RETURN IntakeResponse(message="Please provide a valid campaign name.", ...)
        state.answers["campaign_name"] = campaign_name
        state.current_question = 2
        RETURN IntakeResponse(message="What are the campaign start and end dates?",
                              question_type="date_range")

    ELSE IF state.current_question == 2:
        (start, end) = parse_date_range(user_message)
        IF start is None OR end is None OR start > end:
            RETURN IntakeResponse(message="Please provide valid start and end dates.", ...)
        state.answers["campaign_start"] = start
        state.answers["campaign_end"] = end
        state.current_question = 3
        RETURN IntakeResponse(message="Is a delivery report available?",
                              question_type="boolean")

    ELSE IF state.current_question == 3:
        delivery_available = parse_boolean(user_message)
        state.answers["delivery_available"] = delivery_available
        IF NOT delivery_available:
            state.complete = True
            ctx = build_context(state.answers, channels=[])
            RETURN IntakeResponse(complete=True, context=ctx)
        state.current_question = 4
        RETURN IntakeResponse(message="Which channel(s) were used?",
                              question_type="multi_select",
                              options=["RCS/SMS", "WhatsApp"])

    ELSE IF state.current_question == 4:
        channels = parse_channels(user_message)
        IF channels is empty:
            RETURN IntakeResponse(message="Please select at least one channel.", ...)
        state.answers["channels"] = channels
        state.complete = True
        ctx = build_context(state.answers)
        RETURN IntakeResponse(complete=True, context=ctx)

    POSTCONDITION: IF complete THEN ctx is a valid CampaignContext
```

### Analytics Agent — Tool-Calling Loop

```python
ALGORITHM run_analytics(question, context: CampaignContext, history) -> AsyncGenerator[SSEEvent]:
    PRECONDITION: context is a complete, valid CampaignContext
    PRECONDITION: question is non-empty string
    PRECONDITION: schema_registry._ready == True  # discovery must have completed at startup

    system_prompt = build_system_prompt(schema_registry.to_prompt_context(), context)
    # schema_registry.to_prompt_context() returns dynamically discovered columns for all tables,
    # including both Databricks tables: zd_digital_db.zudio_cdp (customer master, join on mobile_id —
    # mobile_id is the canonical customer identifier across all sources; no rename needed) and
    # zd_digital_db.store_dim (store dimension, join on store_id with dbo.bi_sales). Column details
    # for both are discovered at runtime — not hardcoded.
    # MSSQL tables: dbo.bi_sales (invoice_no), billme.bills (mobile_id, bridge via
    # CONCAT(storecode, invoicenumber) = dbo.bi_sales.invoice_no), dboca.dnd_z and
    # dboca.whatsapp_campaign (both join on mobilenumber_hash = mobile_id).
    messages = history + [{"role": "user", "content": question}]
    tools = [QUERY_MSSQL_TOOL, QUERY_DATABRICKS_TOOL, READ_PARQUET_TOOL]

    model = genai.GenerativeModel(
        model_name=os.getenv("GEMINI_MODEL", "gemini-2.0-flash-latest"),
        tools=tools,
        system_instruction=system_prompt
    )
    chat = model.start_chat(history=messages)

    LOOP (max_iterations = 10):
        response = chat.send_message(question)
        parts = response.candidates[0].content.parts

        function_call_parts = [p for p in parts IF p.function_call]

        IF function_call_parts is not empty:
            tool_results = []
            FOR each part IN function_call_parts:
                fc = part.function_call
                result_df = dispatch_tool(fc.name, dict(fc.args), context)
                log_tool_call(fc.name, dict(fc.args))
                tool_results.append(
                    glm.Part(function_response=glm.FunctionResponse(
                        name=fc.name,
                        response={"result": result_df.to_json()}
                    ))
                )
            # Submit all function results back in a single "function" role turn
            chat.history.append(
                glm.Content(role="function", parts=tool_results)
            )

        ELSE:
            # No function calls — extract final text answer
            text = "".join(p.text for p in parts IF hasattr(p, "text"))
            metrics = extract_metrics_json(text)
            YIELD SSEEvent(event="text_delta", data=text)
            IF metrics is not None:
                YIELD SSEEvent(event="metrics", data=metrics)
            YIELD SSEEvent(event="done", data="")
            RETURN

    YIELD SSEEvent(event="error", data="Max iterations reached")

    POSTCONDITION: Exactly one "done" or "error" event is always yielded last
    LOOP INVARIANT: messages list grows monotonically; each iteration adds ≥1 tool_result
```

### build_master_frame

```python
ALGORITHM build_master_frame(ctx: CampaignContext) -> pd.DataFrame:
    PRECONDITION: ctx.parquet_path is accessible in Blob Storage
    PRECONDITION: ctx.campaign_start <= ctx.campaign_end

    # Step 1: Load targeted customers
    targeted_df = blob.read_parquet(ctx.parquet_path)
    # Parquet has exactly two columns: cust_id (str), campaign_name (str)
    # Column order is not guaranteed — BlobConnector reads by name and renames:
    #   cust_id → mobile_id  (canonical customer identifier across all sources)
    # targeted_df columns after read: mobile_id, campaign_name

    # Step 2: Load delivery data (if available)
    IF ctx.delivery_available:
        delivery_frames = []
        FOR table IN ctx.delivery_tables:
            # ctx.delivery_tables returns "dboca.dnd_z" and/or "dboca.whatsapp_campaign"
            # Both tables join on mobilenumber_hash, which corresponds to mobile_id.
            # The exact mapping is confirmed at runtime via schema discovery.
            df = mssql.execute(
                "SELECT mobilenumber_hash, delivery_status, channel FROM :table "
                "WHERE campaign_name = :name AND delivery_status = 'delivered'",
                params={"table": table, "name": ctx.campaign_name}
            )
            IF table == "dboca.whatsapp_campaign":
                df["channel"] = "whatsapp"
            ELSE:  # dboca.dnd_z
                df["channel"] = "rcs_sms"
            # mobilenumber_hash is the delivery-side representation of mobile_id
            df = df.rename(columns={"mobilenumber_hash": "mobile_id"})
            delivery_frames.append(df)

        delivery_df = pd.concat(delivery_frames)
        # Dedup: one row per customer per channel (NOT across channels)
        delivery_df = delivery_df.drop_duplicates(subset=["mobile_id", "channel"])
        # Pivot: one row per customer, columns: delivered_rcs_sms, delivered_whatsapp
        delivery_wide = delivery_df.pivot_table(
            index="mobile_id", columns="channel", values="delivery_status",
            aggfunc="first"
        ).notna().add_prefix("delivered_").reset_index()
        master = targeted_df.merge(delivery_wide, on="mobile_id", how="left")
    ELSE:
        master = targeted_df.copy()

    # Step 3: Join customer master from Databricks
    # zd_digital_db.zudio_cdp uses mobile_id — the canonical key, no rename needed.
    mobile_ids = master["mobile_id"].tolist()
    customer_df = databricks.execute(
        "SELECT mobile_id, age_band, city, tier, ltv_segment, gender "
        "FROM zd_digital_db.zudio_cdp WHERE mobile_id IN :ids",
        params={"ids": tuple(mobile_ids)}
    )
    master = master.merge(customer_df, on="mobile_id", how="left")

    # Step 3a: Optionally join store dimension from Databricks
    # zd_digital_db.store_dim is joined on store_id (foreign key present in dbo.bi_sales).
    # This join is performed only if the analytics agent determines store-level attributes
    # are needed for the current query. When needed, bi_sales_df must include store_id,
    # and the join is: master.merge(store_df, on="store_id", how="left")
    # store_dim columns are discovered at runtime; do not hardcode them here.

    # Step 4: Conversion check via billme.bills bridge → dbo.bi_sales
    # Join chain: mobile_id → billme.bills → CONCAT(storecode, invoicenumber) → dbo.bi_sales.invoice_no
    bills_df = mssql.execute(
        "SELECT mobile_id, CONCAT(storecode, invoicenumber) AS invoice_no "
        "FROM billme.bills WHERE mobile_id IN :ids",
        params={"ids": tuple(mobile_ids)}
    )
    # Find invoices within the campaign window (date column discovered at runtime)
    sales_df = mssql.execute(
        "SELECT DISTINCT invoice_no FROM dbo.bi_sales "
        "WHERE invoice_date BETWEEN :start AND :end",
        params={"start": ctx.campaign_start, "end": ctx.campaign_end}
    )
    # A customer converted if any of their bills.invoice_no appears in the campaign-window sales
    converting_bills = bills_df[bills_df["invoice_no"].isin(sales_df["invoice_no"])]
    converted_ids = set(converting_bills["mobile_id"].unique())
    master["converted"] = master["mobile_id"].isin(converted_ids)

    POSTCONDITION: master has one row per targeted customer
    POSTCONDITION: master["converted"] is boolean
    POSTCONDITION: master contains columns: mobile_id, campaign_name, converted, tier, ltv_segment, age_band, city
    RETURN master
```

### compute_funnel

```python
ALGORITHM compute_funnel(master: pd.DataFrame, ctx: CampaignContext) -> dict:
    PRECONDITION: "converted" column exists in master and is boolean
    PRECONDITION: len(master) > 0

    targeted = len(master)
    converted = master["converted"].sum()
    conversion_rate = converted / targeted IF targeted > 0 ELSE 0.0

    delivered = None
    IF ctx.delivery_available:
        delivered_cols = [c for c in master.columns if c.startswith("delivered_")]
        delivered = master[delivered_cols].any(axis=1).sum()

    segments = []
    FOR dimension IN ["tier", "ltv_segment", "age_band", "city"]:
        IF dimension IN master.columns:
            grouped = master.groupby(dimension).agg(
                targeted=("mobile_id", "count"),
                converted=("converted", "sum")
            ).reset_index()
            grouped["conversion_rate"] = grouped["converted"] / grouped["targeted"]
            FOR row IN grouped.itertuples():
                segments.append({
                    "dimension": dimension,
                    "value": row[dimension],
                    "targeted": row.targeted,
                    "converted": row.converted,
                    "conversion_rate": row.conversion_rate
                })

    POSTCONDITION: result["targeted"] == len(master)
    POSTCONDITION: 0.0 <= result["conversion_rate"] <= 1.0
    POSTCONDITION: result["segments"] covers all non-null values of each dimension

    RETURN {
        "targeted": targeted,
        "delivered": delivered,
        "converted": int(converted),
        "conversion_rate": conversion_rate,
        "segments": segments
    }
```

## Key Functions with Formal Specifications

### `dispatch_tool(name, input, context)`

```python
def dispatch_tool(name: str, input: dict, context: CampaignContext) -> pd.DataFrame
```

**Preconditions:**
- `name` is one of `"query_mssql"`, `"query_databricks"`, `"read_campaign_parquet"`
- `input["sql"]` (when applicable) uses parameterised placeholders, not f-string interpolation
- `context` is a complete `CampaignContext`

**Postconditions:**
- Returns a `pd.DataFrame` (may be empty, never raises on empty result)
- All SQL is executed read-only
- Every call is logged to the backend log file

**Loop Invariants:** N/A

### `validate_campaign_name(name)`

```python
def validate_campaign_name(name: str) -> str | None
```

**Preconditions:**
- `name` is a string (may be empty)

**Postconditions:**
- Returns `None` if name is empty or contains path traversal characters (`..`, `/`, `\`)
- Returns sanitised name (stripped whitespace) otherwise

### `parse_date_range(text)`

```python
def parse_date_range(text: str) -> tuple[date | None, date | None]
```

**Preconditions:**
- `text` is a non-null string

**Postconditions:**
- Returns `(None, None)` if parsing fails
- Returns `(start, end)` where both are `date` objects if parsing succeeds
- Does not raise exceptions

## Example Usage

### Starting a session and completing intake

```python
# Backend: create session
session_id = session_manager.create_session()

# Intake turn 1 — campaign name
r1 = await intake_agent.process(session_id, "summer_sale_2025", state)
# r1.message == "What are the campaign start and end dates?"

# Intake turn 2 — dates
r2 = await intake_agent.process(session_id, "2025-06-01 to 2025-06-30", state)
# r2.message == "Is a delivery report available?"

# Intake turn 3 — delivery yes
r3 = await intake_agent.process(session_id, "yes", state)
# r3.message == "Which channel(s) were used?"

# Intake turn 4 — channels
r4 = await intake_agent.process(session_id, "RCS/SMS, WhatsApp", state)
# r4.complete == True
# r4.context.channels == ["rcs_sms", "whatsapp"]
# r4.context.is_multi_channel == True
```

### Running an analytics query

```typescript
// Frontend: stream a query
const response = await fetch(`/session/${sessionId}/query`, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ message: "What was the conversion rate by tier?" })
});

const reader = response.body!.getReader();
for await (const chunk of readSSE(reader)) {
  if (chunk.event === "text_delta") appendToChat(chunk.data);
  if (chunk.event === "metrics")    setMetrics(JSON.parse(chunk.data));
  if (chunk.event === "done")       break;
}
```

### Delivery deduplication (multi-channel)

```python
# A customer appears in both RCS/SMS and WhatsApp — keep one row per channel
delivery_df = pd.concat([rcs_df, whatsapp_df])
delivery_df = delivery_df.drop_duplicates(subset=["mobile_id", "channel"])
# Result: customer "C001" has TWO rows — one for rcs_sms, one for whatsapp
# This is intentional: cross-channel dedup is NOT performed
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Session IDs are unique

*For any* number of calls to POST /session/start, all returned session_ids are distinct UUID v4 values.

**Validates: Requirements 1.1, 1.3**

### Property 2: Session state is isolated

*For any* two sessions, writing CampaignContext to one session does not affect the context of the other session.

**Validates: Requirements 1.2**

### Property 3: Campaign name validation rejects invalid inputs

*For any* string that is empty or contains path traversal characters (.., /, \), validate_campaign_name returns None; for any string that is non-empty and free of those characters, it returns the stripped string.

**Validates: Requirements 2.2, 9.3**

### Property 4: Date range validation enforces ordering

*For any* pair of dates where end <= start, parse_date_range rejects the input; for any pair where end > start and both are valid calendar dates, it returns (start, end).

**Validates: Requirements 2.4**

### Property 5: Intake state does not advance on invalid input

*For any* IntakeState and any invalid user message for the current question, the state.current_question value after processing equals the value before processing.

**Validates: Requirements 2.10, 8.4**

### Property 6: Empty channel selection is rejected

*For any* intake session at Q4, submitting an empty channel list causes the IntakeAgent to return a validation error and leave IntakeState unchanged.

**Validates: Requirements 2.8**

### Property 7: Completed intake produces a valid CampaignContext

*For any* valid sequence of answers to Q1–Q4, the resulting CampaignContext has all required fields (campaign_name, campaign_start, campaign_end, delivery_available, channels) populated with the submitted values.

**Validates: Requirements 2.9**

### Property 8: Analytics queries are rejected before intake completes

*For any* session where IntakeState.complete is False, a POST /session/{id}/query request returns a 400 error and no SSE stream is opened.

**Validates: Requirements 3.1**

### Property 9: SSE stream always terminates with exactly one terminal event

*For any* analytics query, the sequence of SSE events yielded by the AnalyticsAgent contains exactly one event whose type is done or error, and it is the last event in the sequence.

**Validates: Requirements 3.6, 3.7**

### Property 10: BlobConnector produces mobile_id regardless of column order

*For any* Parquet file containing cust_id and campaign_name columns in any order, BlobConnector.read_parquet returns a DataFrame with a mobile_id column and no cust_id column.

**Validates: Requirements 5.1**

### Property 11: Delivery dedup preserves per-channel rows

*For any* delivery DataFrame, after drop_duplicates(subset=["mobile_id", "channel"]) the number of rows equals the number of unique (mobile_id, channel) pairs, meaning a customer with records in both channels retains two rows.

**Validates: Requirements 5.3**

### Property 12: Conversion requires invoice within campaign window

*For any* MasterFrame row where converted is True, there exists at least one row in billme.bills for that mobile_id whose CONCAT(storecode, invoicenumber) matches an invoice_no in dbo.bi_sales with invoice_date between campaign_start and campaign_end inclusive.

**Validates: Requirements 5.5**

### Property 13: MasterFrame has exactly one row per targeted customer

*For any* call to build_master_frame, the mobile_id column of the returned DataFrame contains no duplicate values.

**Validates: Requirements 5.6**

### Property 14: Funnel counts are monotonically non-increasing

*For any* MasterFrame, compute_funnel returns counts satisfying: targeted >= delivered (when not None) >= 0, converted <= targeted, and 0.0 <= conversion_rate <= 1.0.

**Validates: Requirements 6.4, 6.5**

### Property 15: Segment breakdowns cover all non-null dimension values

*For any* MasterFrame, compute_funnel returns segment entries for every unique non-null value of tier, ltv_segment, age_band, and city present in the frame.

**Validates: Requirements 6.6**

### Property 16: Schema discovery failure does not abort startup

*For any* subset of tables for which get_schema() raises an exception, SchemaRegistry.load() completes successfully, sets ready to True, and stores an empty column dict for each failed table.

**Validates: Requirements 4.5, 4.6**

### Property 17: dispatch_tool never raises on connector error

*For any* connector exception raised during a tool call, dispatch_tool returns an empty DataFrame containing an _error column and does not propagate the exception.

**Validates: Requirements 8.1**

## Error Handling

### Data Source Unavailable

**Condition**: Connector raises connection error (MSSQL, Databricks, or Blob).
**Response**: `dispatch_tool` catches the exception, logs it, and returns an empty `pd.DataFrame` with a `_error` column containing the error message.
**Recovery**: Agent receives the error in the tool result and informs the user which data source is unavailable, then answers with available data.

### Schema Discovery Failure

**Condition**: `get_schema()` raises a connection error or permission denied for a table during startup.
**Response**: `SchemaRegistry.load()` catches the exception per-table, logs a warning (`LOG warning: "Schema discovery failed for {source} table '{table}': {error}"`), and stores an empty `{}` column dict for that table.
**Recovery**: Startup continues normally. The analytics agent's system prompt will note that column details are unavailable for the affected table. The agent can still attempt queries against that table but without column-level guidance.

### Invalid Campaign Parquet Path

**Condition**: `campaigns/{campaign_name}/targeted_customers.parquet` does not exist in Blob.
**Response**: `BlobConnector.read_parquet` raises `ResourceNotFoundError`; caught and returned as empty frame.
**Recovery**: Intake agent re-prompts for campaign name if path is invalid at context-build time.

### LLM Tool-Call Loop Exceeds Max Iterations

**Condition**: Agent iterates 10 times without reaching `end_turn`.
**Response**: Yield `SSEEvent(event="error", data="Analysis took too long. Please rephrase your question.")`.
**Recovery**: Session remains valid; user can ask a new question.

### Intake Validation Failure

**Condition**: User provides unparseable date, empty campaign name, or no channels selected.
**Response**: `IntakeAgent` returns a validation error message and re-asks the same question (state does not advance).
**Recovery**: User corrects input; no session state is corrupted.

## Testing Strategy

### Unit Testing Approach

- `compute_funnel`: test with synthetic DataFrames covering zero conversions, 100% conversion, missing dimension columns, and multi-channel delivery.
- `build_master_frame`: mock all three connectors; verify join correctness and `converted` flag logic.
- `validate_campaign_name`: test empty string, path traversal attempts (`../etc`), valid names.
- `parse_date_range`: test ISO format, natural language dates, invalid strings, reversed ranges.
- `IntakeState` transitions: verify each question advances state correctly and invalid input does not advance state.

### Property-Based Testing Approach

**Property Test Library**: `hypothesis`

```python
# Property: funnel counts are always consistent
@given(st.data())
def test_funnel_consistency(data):
    master = generate_master_frame(data)
    funnel = compute_funnel(master, ctx)
    assert funnel["converted"] <= funnel["targeted"]
    assert 0.0 <= funnel["conversion_rate"] <= 1.0

# Property: delivery dedup never reduces cross-channel rows below per-channel unique count
@given(st.lists(customer_delivery_records()))
def test_delivery_dedup_preserves_channels(records):
    df = pd.DataFrame(records)
    deduped = df.drop_duplicates(subset=["mobile_id", "channel"])
    assert len(deduped) == deduped.groupby(["mobile_id", "channel"]).ngroups
```

### Integration Testing Approach

- Use `pytest` with `httpx.AsyncClient` against the FastAPI app with mocked connectors.
- Test full intake flow (4 turns) and verify `CampaignContext` is correctly stored.
- Test `/query` SSE endpoint: verify stream terminates with `done` event and metrics JSON is valid.
- Test graceful degradation when one connector is mocked to raise an exception.

## Performance Considerations

- `build_master_frame` performs in-memory pandas joins; for campaigns with >1M targeted customers, consider chunked reads from Blob and streaming joins.
- Databricks `IN` clause for `zd_digital_db.zudio_cdp` lookup should be batched (max 10,000 IDs per query) to avoid query size limits.
- SSE streaming ensures the frontend remains responsive during long tool-calling loops.
- Session state is in-memory; for multi-worker deployments, replace with Redis.

## Security Considerations

- All SQL uses parameterised queries — no f-string interpolation of user input.
- `validate_campaign_name` blocks path traversal characters before constructing the Blob path.
- Database connections are read-only (enforced at the connection string / role level).
- CORS restricted to `localhost:5173` in development; configure per-environment in production.
- `GEMINI_API_KEY`, `GEMINI_MODEL` (optional, defaults to `gemini-2.0-flash-latest`) and all credentials are environment variables, never hardcoded.
- Session IDs are UUIDs (v4); no sequential or guessable IDs.

## Dependencies

### Backend
- `fastapi`, `uvicorn` — web framework and ASGI server
- `google-generativeai` — Gemini API client
- `pyodbc`, `sqlalchemy` — MS SQL Server connector
- `databricks-sql-connector` — Databricks SQL connector
- `azure-storage-blob` — Azure Blob Storage client
- `pyarrow`, `pandas` — Parquet reading and in-memory analytics
- `python-dotenv` — environment variable loading
- `pyyaml` — schema registry parsing
- `hypothesis`, `pytest`, `httpx` — testing

### Frontend
- `react`, `react-dom`, `typescript`
- `tailwindcss`
- `axios` — HTTP client
- `recharts` — funnel and bar charts
- `vite` — build tool
