# Requirements Specification: Memorias Copilot

This document outlines the authoritative functional requirements, visual layouts, business rules, scenarios, and API/Server Action contracts of the **Memorias Copilot** companion assistant.

---

## 🏛️ System Overview & Domain-Driven Design (DDD) Boundaries

The **Memorias Copilot** is designed as a lightweight, read-only conversational assistant. It allows users to search, explore, and analyze research accomplishments, papers, lab members, projects, and academic deliverables. 

To maintain strict compliance with **Domain-Driven Design (DDD)** principles, the Copilot operates inside an isolated, read-only bounded context. It references exclusively the **Core Domain Bounded Context** models ([Member](Shared-Domain-Glossary#member), [Project](Shared-Domain-Glossary#project), [Thesis](Shared-Domain-Glossary#thesis), [Scholarship](Shared-Domain-Glossary#scholarship), and [Publication](Shared-Domain-Glossary#publication)). 

The Copilot is completely decoupled from administrative portal tools, generic IAM subdomains ([User](Shared-Domain-Glossary#user), [Role](Shared-Domain-Glossary#role), and preferences), options lookup lists ([System Option](Shared-Domain-Glossary#system-option)), visual audit trails ([Audit Log](Shared-Domain-Glossary#audit-log)), or global configurations ([System Setting](Shared-Domain-Glossary#system-setting)). 

This clean architectural separation has direct practical advantages:
1. **Security & Data Isolation**: The Copilot connects to the PostgreSQL database using a strictly read-only credential role. The code contains no database write methods, protecting the core database from any unintended LLM behaviors.
2. **Privacy Enforcement**: Pydantic models automatically mask sensitive fields (such as personal emails, phone numbers, private CV notes, and funding budgets) during serialization, ensuring that raw data is never exposed.
3. **Independent Deployment**: The Copilot exists in its own repository and is deployed as a standalone FastAPI REST application with a static frontend overlay.

---

## 🧱 Phase 1: Database Model & Sync Mechanics

### 1. Database Mappings & Mapped Models
The Copilot uses an asynchronous PostgreSQL adapter pool (`AsyncConnectionPool`) from `asyncpg` to query the database. Mapped SQLAlchemy structures map to the following Pydantic v2 schemas:

* **[Member](Shared-Domain-Glossary#member)**: Maps standard profile fields, explicitly excluding `personalEmail`, `phone`, `notes`, `createdAt`, and `updatedAt` during model serialization.
* **[Project](Shared-Domain-Glossary#project)**: Maps research projects, explicitly excluding the funding `amount` (budget), `createdAt`, and `updatedAt` during serialization.
* **[Thesis](Shared-Domain-Glossary#thesis)**: Maps student academic theses, excluding `createdAt` and `updatedAt`.
* **[Scholarship](Shared-Domain-Glossary#scholarship)**: Maps student scholarships, excluding `createdAt` and `updatedAt`.
* **[Publication](Shared-Domain-Glossary#publication)**: Maps bibliographic references, including the original `bibtexData` JSON tree, and exposes a computed property `apa_citation` which translates raw BibTeX tags into standardized APA reference lines dynamically.

---

### 2. Data Caching & Sync Mechanics (`sync_db.py`)
To enable local staging or offline development, the Copilot repository includes `sync_db.py`. This script copies table records from a remote PostgreSQL instance to a local database:

* **Remotely Mapped Port**: Connects to the remote database at `localhost:51216` (usually mapped via an SSH tunnel).
* **Locally Mapped Port**: Connects to the local default database at `localhost:51214`.
* **Synchronized Tables**: Copies data for `"Member"`, `"Project"`, and `"Publication"` in order.
* **ForeignKey Constraints Bypass**: During the synchronization loop, the script disables constraints by executing `SET session_replication_role = 'replica';` locally. It then executes a bulk truncate (`TRUNCATE TABLE "..." CASCADE;`), inserts the remote records using `executemany`, and restores the constraint checking by executing `SET session_replication_role = 'origin';`.

---

### 3. Data Masking & Privacy Boundaries
The backend enforces data privacy by leveraging Pydantic's serialization configuration. Sensitive fields are defined with the `exclude=True` metadata tag:

```python
personalEmail: str | None = Field(default=None, exclude=True)
phone: str | None = Field(default=None, exclude=True)
notes: str | None = Field(default=None, exclude=True)
amount: str | None = Field(default=None, exclude=True)
createdAt: datetime = Field(exclude=True)
updatedAt: datetime = Field(exclude=True)
```

When the LLM dispatcher converts model objects to JSON strings via `model_dump(mode="json")` or `model_dump_json()`, these attributes are excluded, ensuring the LLM never receives private user data.

---

## 🧱 Phase 2: Modular Functionality

### 1. Module A: Session Management & FastAPI REST API Server

#### API Endpoints Map
* **`POST /chat`**: 
  * Receives chat messages and returns a streamed Server-Sent Events (SSE) stream.
  * Required Header: `X-Session-Token` (acts as the unique browser session identifier).
  * Payload: `{ messages: Message[] }` where each message contains a `role` (`"user"`, `"assistant"`) and `content`.
  * Response Type: `text/event-stream`.
* **`POST /chat/feedback`**:
  * Records thumbs-up/thumbs-down ratings for copilot messages.
  * Required Header: `X-Session-Token`.
  * Payload: `{ content: string, rating: "thumbs_up" | "thumbs_down" | null }`.
  * Response: `{ status: "success" }` or error info.
* **`GET /info`**:
  * Returns system statistics and repository URLs.
  * Response: `{ lab_name: string, conversations_count: number, repo_url: string }`.
* **`StaticFiles` Mount (`/`)**:
  * Static file server serving the single-page chat client overlay.

#### Ephemeral Session State Management
Conversation history is stored temporarily in server memory using `InMemorySessionManager`:
* Sessions are mapped to a `SessionId` (wrapped `SessionToken`).
* Each session maintains an in-memory array of `Message` models.
* Every access or update updates the `_last_accessed` timestamp.
* The server schedules time-based cleanups during session requests. If a session is inactive for more than `session_timeout_seconds` (default: 3600 seconds), it is purged from memory. No conversation data is stored in the database.

---

### 2. Module B: Core System Prompts & LLM Orchestrator

#### System Prompt Configuration (`system_prompt.md`)
The system prompt contains the following guidelines:
* **Strict Read-Only Connection**: States that database access is strictly read-only.
* **No-Emoji Styling Policy**: Forbids emojis or icons in all responses under any circumstances.
* **Internal Memorias Link Mapping Priority**: Requires all reference mentions to be formatted as markdown links using the internal base URL schema:
  * Members: `[Dr. Jane Doe]({base_url}/members/jane-doe)`
  * Projects: `[diagnostic-assistant]({base_url}/projects/diagnostic-assistant)`
  * Theses: `[thesis-title]({base_url}/theses/thesis-slug)`
  * Scholarships: `[scholarship-title]({base_url}/scholarships/scholarship-slug)`
  * Publications: `[publication-title]({base_url}/publications/publication-slug)`
  * Tags: `[tag-name]({base_url}/tags/tag%20name)` (spaces URL-encoded as `%20`).
* **Privacy Limits**: Re-emphasizes the exclusion of emails, phone numbers, and budgets.
* **No-Hallucination Guard**: Forbids inventing data. If details are missing, the assistant must politely state that the information is not available.
* **Unrelated Topics Refusal Tool Call**: If a user asks a question completely unrelated to the database or lab (e.g. general coding, kefir recipes, science theorems, board games like burako), the model is forbidden from answering until after it executes the `get_tag_cloud` tool. Once the tag cloud is returned, the assistant refuses the query and suggests conceptually related topics from the returned cloud.
* **Status Calculations relative to `Today`**: Instructs the model to calculate the status of projects, theses, and scholarships based on the current date:
  * Active Project: `startDate` is in the past, and `endDate` is `null` or in the future.
  * Completed Project: `endDate` is in the past.
  * Active Member: `startDate` in the past, `endDate` is `null` or in the future.
  * Completed Thesis: `progress` is 100 or `endDate` is in the past.

#### LLM Orchestrator Stream Loop (`llm.py`)
* The `OpenAIProvider` connects to the completions API using `gpt-4o-mini`.
* The system prompt (with injected base URLs and today's ISO date) is prepended to the thread.
* The orchestrator enters a loop, passing the `TOOLS` catalog.
* Text chunks are streamed directly to the client as they arrive.
* If a tool call is requested, the stream halts. The arguments are accumulated, parsed, and routed to the `ToolDispatcher`.
* The tool's output is appended as a `"tool"` role message, and the loop requests a new completion.
* Once the stream finishes without requesting tool calls, the orchestrator appends a grounding metadata tag `[GROUNDING:<level>:<tool_calls_count>]` (where grounding level is `"none"`, `"moderate"`, or `"strong"`).
* The orchestrator saves the conversation history as a JSON file in `logs/session_<session_token>.json`.

---

### 3. Module C: Agent Query Tools & Dispatcher

#### Tools Definitions Catalog (`definitions.py`)
The Copilot exposes 14 tools to the LLM agent:
1. **`search_members(query)`**: Search members by name, slug, position, bio, or research interests.
2. **`search_projects(query)`**: Search projects by title, code, summary, or slug.
3. **`search_theses(query)`**: Search theses by title, student name, director, career, or abstract.
4. **`search_scholarships(query)`**: Search scholarships by title, type, student, director, or agency.
5. **`search_publications(query)`**: Search publications by title, authors, year, type, or ranking.
6. **`get_tag_cloud()`**: Get complete tag cloud of research topics and active tags with counts.
7. **`get_all_members()`**: Get all lab members with names, slugs, positions, and active periods.
8. **`get_member_by_id_or_slug(id_or_slug)`**: Get full details for a member.
9. **`get_project_by_id_or_slug(id_or_slug)`**: Get full details for a project.
10. **`get_thesis_by_id_or_slug(id_or_slug)`**: Get full details for a thesis.
11. **`get_scholarship_by_id_or_slug(id_or_slug)`**: Get full details for a scholarship.
12. **`get_publication_by_id_or_slug(id_or_slug)`**: Get full details for a publication.
13. **`get_project_members(project_id_or_slug)`**: Get all members linked to a project.
14. **`get_member_projects(member_id_or_slug)`**: Get all projects linked to a member.
15. **`get_member_publications(member_id_or_slug)`**: Get all publications linked to a member.
16. **`get_member_theses(member_id_or_slug)`**: Get all theses linked to a member.
17. **`get_member_scholarships(member_id_or_slug)`**: Get all scholarships linked to a member.
18. **`get_project_publications(project_id_or_slug)`**: Get all publications produced by a project.
19. **`get_thesis_publications(thesis_id_or_slug)`**: Get all publications produced by a thesis.

#### Tool Dispatcher & Security Adapter (`dispatcher.py` & `adapter.py`)
* The `ToolDispatcher` maps tool names to connection queries on the `DatabaseAdapter`.
* Database results are serialized to JSON strings using Pydantic's `model_dump(mode="json")`.
* **SQL Injection Prevention**: All queries in the adapter use parameterized query values (e.g. `%(q)s` or `%s` formatters), preventing SQL injection.
* **No Database Write Operations**: The adapter implements no database write actions. The database credentials use a read-only role, preventing modifications.

---

### 4. Module D: Frontend Chat Client Overlay

#### Visual Layout & SPA Design
The frontend is a single-page application built using static HTML5, CSS3, and ES6 JavaScript:
* **Top bar Header**: Renders the wordmark "Memorias Copilot", a `"Download transcript"` CTA button, a `"Dark mode"` toggle button (with Sun/Moon icons), and a `"New conversation"` button.
* **Scrollable Message Panel**: Displays the conversation.
  * Empty State: Shows the title "Memorias Research Copilot", a subtitle explaining the read-only constraints, and suggestion chips to pre-populate common questions.
  * Conversation Feed: Message rows are rendered as full-width rows (not bubbles) with background color coding:
    * User Message: Warm light tint.
    * Copilot Message: Pure white or standard dark background in dark mode.
    * Sender Label: A small label ("You" or "Copilot") identifies the sender. No emojis are used.
  * Hover Edit Utility: Hovering over a user message reveals a `"Edit"` link that opens an inline text editor.
  * Thinking / Streaming row: An animated three-dot thinking row shown while the model is processing.
* **Offline Overlay Panel**: Covers the input area if a connection error is caught, displaying a friendly break card: `"I've had a long day today... too tired to answer. Please try again tomorrow!"`
* **Input Area**: Monospace textarea pinning to the bottom.
* **Consent Overlay Dialog**: On first load, displays LIFIA's research prototype notice: `"Your conversations with the Copilot are recorded and stored on our servers for research and development purposes..."` Users must click `"I understand, continue"` before accessing the chat input.

#### Client-side JavaScript State Management
* **`app.js`**: Orchestrates UI loading, consent acceptance, footer stats updates, and theme toggling.
* **`api.js`**: Generates a random session token (`crypto.randomUUID()`) saved in `sessionStorage` (`copilot_session`). Calls `fetch()` with the `X-Session-Token` header.
* **`chat.js`**: Manages message arrays, inline user editing, auto-scrolling, and markdown rendering.
* **`markdown.js`**: Custom wrapper calling `marked.js` to render Markdown tags.

---

## 🧱 Phase 3: Requirements-Analysis Scenarios

### Scenario A: Initialize Chat Session
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor / Researcher)
* **Goal**: Establish a new conversation session and accept LIFIA's research recording notice.
* **Preconditions**:
  * The user is opening the Copilot URL (`/`) in a new browser tab.
* **Trigger**: The user opens the portal.
* **Main Flow**:
  1. The page loads displaying the Consent Overlay Modal.
  2. The user clicks `"I understand, continue"`.
  3. The client saves consent to `localStorage` and dismisses the dialog.
  4. The client checks `sessionStorage` for an existing token. Finding none, it calls `crypto.randomUUID()` and saves the token to `sessionStorage` as `"copilot_session"`.
  5. The client fetches `/info` from the server.
  6. The server returns the active lab name, conversation count, and repo URL.
  7. The client updates the footer statistics and displays the empty state with suggestion chips.
* **Postconditions**: The session is initialized, consent is stored, and the user is ready to chat.
* **Involved Screens**: [Frontend Chat Client Page (`/`)](#screen-d1).
* **Involved Entities**: [User (Usuario)](Shared-Domain-Glossary#user).
* **Evidence**: [`frontend/index.html:L169-195`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/frontend/index.html#L169-L195), [`frontend/js/app.js:L30-68`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/frontend/js/app.js#L30-L68), [`frontend/js/api.js:L203-212`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/frontend/js/api.js#L203-L212).
* **Confidence**: `[Observed]`

---

### Scenario B: Enforce No-Hallucination Guard
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor)
* **Goal**: Ask the Copilot about a researcher who is not listed in the lab database.
* **Preconditions**:
  * The session is initialized, and the user is on the chat page.
* **Trigger**: The user inputs `"Tell me about researcher John Smith"`.
* **Main Flow**:
  1. The user inputs their message and clicks send.
  2. The client appends the user message and displays the thinking dot row.
  3. The client calls `POST /chat` passing history and the session token.
  4. The server receives the request, loads `gpt-4o-mini`, and passes the history.
  5. The LLM processes the query and triggers `search_members(query="John Smith")`.
  6. The `ToolDispatcher` executes the search, returning `[]` (empty array).
  7. The LLM receives the empty result.
  8. Applying Rule 4 (No Hallucinations), the LLM refuses to invent data.
  9. The LLM streams the final response: `"I searched the database but found no researcher named 'John Smith' associated with the lab."`
  10. The client streams the reply, rendering it on the screen.
* **Postconditions**: The query is resolved without hallucinations.
* **Involved Screens**: [Frontend Chat Client Page (`/`)](#screen-d1).
* **Involved Entities**: [Member (Miembro)](Shared-Domain-Glossary#member).
* **Evidence**: [`backend/src/copilot/prompts/system_prompt.md:L14-16`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/prompts/system_prompt.md#L14-L16), [`backend/src/copilot/llm.py:L149-169`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/llm.py#L149-L169).
* **Confidence**: `[Observed]`

---

### Scenario C: MANDATORY tag cloud Refusal Call for Unrelated Topics
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor)
* **Goal**: Ask the Copilot a general question unrelated to the lab (e.g. how to brew kefir).
* **Preconditions**:
  * The chat session is initialized.
* **Trigger**: The user sends: `"How do I brew kefir?"`
* **Main Flow**:
  1. The user sends the unrelated message.
  2. The client calls `POST /chat`.
  3. The LLM receives the prompt. Recognizing the query is unrelated to the lab, the LLM applies Rule 6.
  4. **Required Tool Call**: The LLM executes a tool call to `get_tag_cloud` to fetch active tags before generating any conversational response.
  5. The dispatcher executes `get_tag_cloud()`, returning active tags (e.g. `{"artificial intelligence": 12, "smart agriculture": 4}`).
  6. The LLM receives the tag cloud.
  7. The LLM maps "kefir" (brewing, crops) conceptually to "smart agriculture".
  8. The LLM streams the refusal response:
     `"That is a good question for ChatGPT, I only know how to talk about what happens at the lab. However, if you are interested in agriculture or biology, you could ask me about our work on topics like [smart agriculture]({base_url}/tags/smart%20agriculture), such as: 'Show me projects related to [smart agriculture]({base_url}/tags/smart%20agriculture)'"`
  9. The client renders the mapped refusal response.
* **Postconditions**: The unrelated request is handled without conversational output prior to executing the tool call.
* **Involved Screens**: [Frontend Chat Client Page (`/`)](#screen-d1).
* **Involved Entities**: [System Option (Opción del Sistema)](Shared-Domain-Glossary#system-option).
* **Evidence**: [`backend/src/copilot/prompts/system_prompt.md:L17-26`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/prompts/system_prompt.md#L17-L26), [`backend/src/copilot/llm.py:L149-169`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/llm.py#L149-L169).
* **Confidence**: `[Observed]`

---

## 🧱 Phase 4: Business Rules

### Rule A: Strict Read-Only Connection Policy
* **Constraint**: The Copilot must operate as a strictly read-only assistant. The backend must connect to PostgreSQL using a read-only role, and the codebase must contain no insert, update, or delete methods.
* **Evidence**: [`backend/src/copilot/db/adapter.py:L159-388`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/db/adapter.py#L159-L388)
* **Confidence**: `[Observed]`

### Rule B: Anonymized Session Token Isolation
* **Constraint**: Conversations must be private and ephemeral. History is keyed using a random UUID (`X-Session-Token`) in server memory. Active sessions are discarded after 3600 seconds of inactivity.
* **Evidence**: [`backend/src/copilot/session.py:L31-50`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/session.py#L31-L50)
* **Confidence**: `[Observed]`

### Rule C: Strict No-Emoji Styling Guard
* **Constraint**: The UI layout and assistant responses must contain no emojis under any circumstances.
* **Evidence**: [`backend/src/copilot/prompts/system_prompt.md:L5`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/prompts/system_prompt.md#L5)
* **Confidence**: `[Observed]`

### Rule D: Internal Memorias Link Mapping Priority
* **Constraint**: When referring to academic entities, the assistant must format links using the internal base URL schema (`{base_url}/members/{slug}`) rather than external URLs.
* **Evidence**: [`backend/src/copilot/prompts/system_prompt.md:L6-13`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/prompts/system_prompt.md#L6-L13)
* **Confidence**: `[Observed]`

### Rule E: Dynamic Timelines Calculations relative to `current_date`
* **Constraint**: Project, thesis, scholarship, and member statuses (Active vs Completed) must be calculated dynamically based on today's injected date (`{current_date}`).
* **Evidence**: [`backend/src/copilot/prompts/system_prompt.md:L28-37`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/prompts/system_prompt.md#L28-L37)
* **Confidence**: `[Observed]`

### Rule F: Unrelated Questions Tool Refusal
* **Constraint**: General knowledge queries unrelated to the lab must be refused. The assistant must first execute `get_tag_cloud` before generating a conversational response, mapping the query to conceptually related tags.
* **Evidence**: [`backend/src/copilot/prompts/system_prompt.md:L17-26`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/prompts/system_prompt.md#L17-L26)
* **Confidence**: `[Observed]`

### Rule G: Strict Pydantic Masking of Private Attributes
* **Constraint**: The backend must never expose private data. The models must define sensitive fields (`personalEmail`, `phone`, `notes`, `amount`) with the `exclude=True` tag, ensuring they are excluded during serialization.
* **Evidence**: [`backend/src/copilot/models.py:L41-54`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/models.py#L41-L54), [`backend/src/copilot/models.py:L73`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-copilot/backend/src/copilot/models.py#L73)
* **Confidence**: `[Observed]`

---

## 🧱 Phase 5: Data and API Contracts

### `POST /chat`
* **Endpoint**: `/chat`
* **Headers**:
  * `Content-Type`: `application/json`
  * `X-Session-Token` (String, Required): UUID session identifier.
* **Payload**:
  ```json
  {
    "messages": [
      {
        "role": "user",
        "content": "List active research projects"
      }
    ]
  }
  ```
* **Response stream**: Streams SSE events `data: <chunk>\n\n`, ending with `data: [DONE]\n\n`.
  * The final chunk appends the grounding tag: `[GROUNDING:moderate:2]`
  * If the database is offline, streams a offline fallback message followed by `[DONE]`.

---

### `POST /chat/feedback`
* **Endpoint**: `/chat/feedback`
* **Headers**:
  * `Content-Type`: `application/json`
  * `X-Session-Token`: UUID session identifier.
* **Payload**:
  ```json
  {
    "content": "The formatted text of the assistant message...",
    "rating": "thumbs_up"
  }
  ```
* **Outputs**: `{ "status": "success" }` or `{ "status": "ignored" }`

---

## 🧱 Phase 6: Negative Findings
* **No Permanent Conversation Storage**: Conversations are purely ephemeral and live in the server's RAM. There is **no database storage** or persistent session backend.
* **No Access Credentials Gates**: The Copilot has **no authorization checks** or login pages in the current version. Anyone who can access the URL can query the database.

---

## 🧱 Phase 7: Open Questions
* **LLM Provider Redundancy**: If OpenAI API goes offline or encounters a rate limit, the system does not implement automatic LLM provider failover (e.g. falling back to Anthropic or Google Gemini). We should check if future iterations require multi-provider failover.
