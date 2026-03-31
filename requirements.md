# Requirements Document

## Introduction

Campaign Conversion Analytics is a full-stack conversational application that enables retail analytics teams to measure marketing campaign performance. Users complete a structured intake flow to establish campaign context (name, dates, delivery availability, channels), then ask free-form natural-language questions answered by an LLM-powered agent that queries MS SQL Server, Databricks SQL, and Azure Blob Storage. Results are streamed back to a React frontend with supporting funnel metrics and segment breakdowns.

## Glossary

- **System**: The Campaign Conversion Analytics application (backend + frontend combined)
- **Backend**: The FastAPI Python server
- **Frontend**: The React + TypeScript browser application
- **SessionManager**: The in-memory component that stores session state (CampaignContext + conversation history)
- **IntakeAgent**: The Gemini-backed agent that collects Q1–Q4 and builds a CampaignContext
- **AnalyticsAgent**: The Gemini tool-calling agent that answers free-form analytics questions
- **SchemaRegistry**: The component that loads the static YAML and enriches it with live-discovered column schemas at startup
- **MSSQLConnector**: The connector for MS SQL Server (dbo.bi_sales, billme.bills, dboca.dnd_z, dboca.whatsapp_campaign)
- **DatabricksConnector**: The connector for Databricks SQL (zd_digital_db.zudio_cdp, zd_digital_db.store_dim)
- **BlobConnector**: The connector for Azure Blob Storage Parquet files
- **CampaignContext**: The structured record of campaign name, start/end dates, delivery availability, and selected channels
- **IntakeState**: The mutable state tracking which intake question is current and what answers have been collected
- **MasterFrame**: The denormalised pandas DataFrame keyed on mobile_id produced by build_master_frame
- **FunnelMetrics**: The dict containing targeted, delivered, converted, conversion_rate, and segments
- **SSEEvent**: A Server-Sent Events message with fields event (text_delta | metrics | error | done) and data
- **mobile_id**: The canonical customer identifier used across all data sources
- **mobilenumber_hash**: The delivery-table representation of mobile_id in dboca.dnd_z and dboca.whatsapp_campaign
- **cust_id**: The Parquet column name for the customer identifier; renamed to mobile_id on read
- **Conversion**: A targeted customer who has at least one row in billme.bills where CONCAT(storecode, invoicenumber) matches an invoice_no in dbo.bi_sales with invoice_date within the campaign window

## Requirements

### Requirement 1: Session Lifecycle

**User Story:** As an analytics user, I want each analysis to run in an isolated session, so that my campaign context and conversation history are kept separate from other users.

#### Acceptance Criteria

1. WHEN a user sends POST /session/start, THE SessionManager SHALL create a new session and return a UUID v4 session_id
2. THE SessionManager SHALL store CampaignContext and conversation history independently per session_id
3. WHEN two sessions are created, THE SessionManager SHALL assign distinct session_ids to each
4. IF a request references a session_id that does not exist, THEN THE Backend SHALL return a 404 error response

---

### Requirement 2: Structured Intake Flow

**User Story:** As an analytics user, I want to be guided through a structured intake conversation, so that the system has all the campaign context it needs before I start asking questions.

#### Acceptance Criteria

1. WHEN a session is started, THE IntakeAgent SHALL present Q1 (campaign name) as the first question with a text input widget
2. WHEN a user submits a campaign name, THE IntakeAgent SHALL accept names containing only alphanumeric characters, underscores, and hyphens, and SHALL reject names that are empty or contain path traversal characters (.., /, \)
3. WHEN a valid campaign name is accepted, THE IntakeAgent SHALL advance to Q2 and present a date-range picker widget
4. WHEN a user submits campaign dates, THE IntakeAgent SHALL accept the dates only if both are valid calendar dates and the end date is strictly after the start date
5. WHEN valid dates are accepted, THE IntakeAgent SHALL advance to Q3 and present a yes/no toggle widget asking whether a delivery report is available
6. WHEN the user answers No to Q3, THE IntakeAgent SHALL mark intake as complete without asking Q4, and SHALL build a CampaignContext with an empty channels list
7. WHEN the user answers Yes to Q3, THE IntakeAgent SHALL advance to Q4 and present a multi-select checkbox widget with options RCS/SMS and WhatsApp
8. WHEN a user submits channel selection, THE IntakeAgent SHALL require at least one channel to be selected and SHALL reject an empty selection
9. WHEN all required questions are answered, THE IntakeAgent SHALL produce a complete CampaignContext with campaign_name, campaign_start, campaign_end, delivery_available, and channels populated
10. IF a user provides invalid input at any question, THEN THE IntakeAgent SHALL return a validation error message and re-present the same question without advancing IntakeState

---

### Requirement 3: Analytics Query Interface

**User Story:** As an analytics user, I want to ask free-form natural-language questions about my campaign after intake is complete, so that I can explore conversion performance interactively.

#### Acceptance Criteria

1. WHEN a user sends POST /session/{id}/query before intake is complete, THE Backend SHALL reject the request with a 400 error
2. WHEN a user sends a valid query after intake is complete, THE Backend SHALL stream the response as Server-Sent Events
3. WHEN the AnalyticsAgent processes a query, THE AnalyticsAgent SHALL execute a tool-calling loop using the tools query_mssql, query_databricks, and read_campaign_parquet
4. WHEN the tool-calling loop completes, THE AnalyticsAgent SHALL yield a text_delta SSE event containing the natural-language answer
5. WHEN the answer includes computable metrics, THE AnalyticsAgent SHALL yield a metrics SSE event containing a FunnelMetrics JSON object
6. THE AnalyticsAgent SHALL yield exactly one done or error SSE event as the final event of every response stream
7. WHEN the tool-calling loop reaches 10 iterations without a final answer, THE AnalyticsAgent SHALL yield an error SSE event and terminate the stream
8. THE AnalyticsAgent SHALL NOT expose tool call details or intermediate tool results to the user in the SSE stream

---

### Requirement 4: Schema Registry and Discovery

**User Story:** As a system operator, I want table schemas to be discovered automatically at startup, so that the analytics agent always has accurate column information without manual maintenance.

#### Acceptance Criteria

1. WHEN the Backend starts, THE SchemaRegistry SHALL load the static YAML file defining table names, sources, join keys, and path patterns
2. WHEN the static YAML is loaded, THE SchemaRegistry SHALL call get_schema() on MSSQLConnector for every MSSQL table marked discovered_at_runtime
3. WHEN the static YAML is loaded, THE SchemaRegistry SHALL call get_schema() on DatabricksConnector for every Databricks table marked discovered_at_runtime
4. WHEN get_schema() succeeds for a table, THE SchemaRegistry SHALL merge the discovered columns into the in-memory registry for that table
5. IF get_schema() raises an exception for any table, THEN THE SchemaRegistry SHALL log a warning and store an empty column dict for that table without aborting startup
6. WHEN schema discovery is complete, THE SchemaRegistry SHALL set its ready flag to True
7. THE AnalyticsAgent SHALL NOT be instantiated or accept queries until SchemaRegistry.ready is True
8. WHEN the DatabricksConnector queries INFORMATION_SCHEMA.COLUMNS and receives an empty result, THE DatabricksConnector SHALL fall back to DESCRIBE TABLE for that table

---

### Requirement 5: Data Integration and Master Frame Construction

**User Story:** As an analytics user, I want the system to join data from all sources into a unified customer-level view, so that I can get accurate conversion and delivery metrics.

#### Acceptance Criteria

1. WHEN build_master_frame is called, THE BlobConnector SHALL read the targeted customers Parquet file by column name and SHALL rename cust_id to mobile_id before returning the DataFrame
2. WHEN build_master_frame is called with delivery_available True, THE MSSQLConnector SHALL query each selected delivery table (dboca.dnd_z for rcs_sms, dboca.whatsapp_campaign for whatsapp) and SHALL rename mobilenumber_hash to mobile_id before merging
3. WHEN delivery records are loaded, THE System SHALL deduplicate delivery records to at most one row per (mobile_id, channel) pair, and SHALL retain separate rows for the same customer across different channels
4. WHEN build_master_frame is called, THE DatabricksConnector SHALL query zd_digital_db.zudio_cdp on mobile_id to enrich the master frame with customer demographic attributes
5. WHEN build_master_frame is called, THE MSSQLConnector SHALL query billme.bills and dbo.bi_sales to determine conversion: a customer is converted if CONCAT(storecode, invoicenumber) from billme.bills matches an invoice_no in dbo.bi_sales with invoice_date between campaign_start and campaign_end inclusive
6. THE MasterFrame SHALL contain exactly one row per targeted customer (mobile_id is unique)
7. THE MasterFrame SHALL contain a boolean converted column for every row

---

### Requirement 6: Funnel Metrics Computation

**User Story:** As an analytics user, I want to see funnel counts and segment breakdowns, so that I can understand how the campaign performed across different customer groups.

#### Acceptance Criteria

1. WHEN compute_funnel is called, THE System SHALL return targeted count equal to the number of rows in the MasterFrame
2. WHEN delivery data is available, THE System SHALL return delivered count equal to the number of customers with at least one delivered record across any channel
3. WHEN compute_funnel is called, THE System SHALL return converted count and conversion_rate where conversion_rate equals converted divided by targeted
4. THE System SHALL return a conversion_rate value in the range [0.0, 1.0] inclusive
5. THE System SHALL return funnel counts satisfying: targeted >= delivered (when present) >= 0, and converted <= targeted
6. WHEN compute_funnel is called, THE System SHALL return segment breakdowns for each unique non-null value of tier, ltv_segment, age_band, and city present in the MasterFrame, each containing targeted, converted, and conversion_rate for that segment

---

### Requirement 7: Frontend Views and User Interaction

**User Story:** As an analytics user, I want a clear and structured browser interface, so that I can complete intake and explore analytics without confusion.

#### Acceptance Criteria

1. WHEN the application loads, THE Frontend SHALL display a session start screen with a "Start New Analysis" button
2. WHEN a session is started, THE Frontend SHALL display the intake view as a chat-style interface with structured input widgets appropriate to each question type (text input, date-range picker, yes/no toggle, multi-select checkboxes)
3. WHEN intake is complete, THE Frontend SHALL transition to the query view consisting of a left chat panel (60% width) and a right metrics panel (40% width)
4. WHEN the query view is displayed, THE Frontend SHALL show a context pill bar summarising the active CampaignContext
5. WHEN a text_delta SSE event is received, THE Frontend SHALL append the text content to the chat panel
6. WHEN a metrics SSE event is received, THE Frontend SHALL update the metrics panel with a funnel chart and a segment breakdown table rendered from the FunnelMetrics data

---

### Requirement 8: Error Handling and Resilience

**User Story:** As an analytics user, I want the system to handle data source failures gracefully, so that a single unavailable source does not crash my session.

#### Acceptance Criteria

1. IF a data connector raises a connection error during a tool call, THEN THE AnalyticsAgent SHALL receive an empty DataFrame with an _error column describing the failure, and SHALL NOT propagate the exception to the SSE stream as an unhandled error
2. IF the targeted customers Parquet file does not exist in Blob Storage, THEN THE BlobConnector SHALL return an empty DataFrame and THE IntakeAgent SHALL re-prompt the user for a valid campaign name
3. WHEN an error SSE event is yielded, THE Backend SHALL keep the session valid so the user can submit a new query
4. IF intake validation fails at any step, THEN THE IntakeAgent SHALL return a descriptive error message and re-present the current question without modifying IntakeState

---

### Requirement 9: Security

**User Story:** As a system operator, I want the application to follow security best practices, so that user input cannot compromise the data layer or expose credentials.

#### Acceptance Criteria

1. THE MSSQLConnector SHALL execute all SQL using driver-level parameterised queries and SHALL NOT interpolate user-supplied values directly into SQL strings
2. THE DatabricksConnector SHALL execute all SQL using driver-level parameterised queries and SHALL NOT interpolate user-supplied values directly into SQL strings
3. WHEN constructing the Blob Storage path for a campaign, THE System SHALL validate the campaign name with validate_campaign_name before use, rejecting any name containing .., /, or \
4. THE Backend SHALL read all credentials (MSSQL_SERVER, MSSQL_DATABASE, MSSQL_USERNAME, MSSQL_PASSWORD, DATABRICKS_SERVER_HOSTNAME, DATABRICKS_HTTP_PATH, DATABRICKS_ACCESS_TOKEN, AZURE_STORAGE_ACCOUNT_NAME, AZURE_STORAGE_ACCOUNT_KEY, AZURE_BLOB_CONTAINER_NAME, GEMINI_API_KEY, GEMINI_MODEL) exclusively from environment variables
5. THE SessionManager SHALL generate session IDs as UUID version 4 values
