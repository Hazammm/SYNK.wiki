<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Architecture</h1>
<p>Synk is a REST API-driven system: one Express/MongoDB backend, consumed by a React/Next.js web client today, with Electron (desktop) and Flutter (mobile) designed in from day one as thin clients against the <em>same</em> API — not forks, not separate backends.</p>
<h2>System overview</h2>
<pre><code class="language-mermaid">flowchart TB
    subgraph Clients["Clients — same API, three shells"]
        Web["Web App&lt;br/&gt;React / Next.js"]
        Desktop["Desktop&lt;br/&gt;Electron wrapper"]
        Mobile["Mobile&lt;br/&gt;Flutter"]
    end

    Clients --&gt;|REST + JWT| API["Express REST API"]
    Clients &lt;--&gt;|WebSocket| Socket["Socket.io Realtime Layer"]

    API --&gt; DB[("MongoDB")]
    Socket --&gt; DB
    API --&gt; Agent["AI Agent Orchestrator&lt;br/&gt;(ai-agent/)"]
    Agent --&gt;|tool schema + message| LLM["LLM Provider&lt;br/&gt;(tool-calling API)"]
    Agent --&gt;|executes via same controllers| API
</code></pre>
<p>The agent is not a side-channel. It calls into the same controller functions the UI calls — see <a href="https://claude.ai/chat/AI-Agent">AI Agent</a> for why that single decision is load-bearing for the whole system's trustworthiness.</p>
<h2>Backend modules</h2>

Module | Responsibility
-- | --
auth/ | Register, login, JWT issue/refresh, auth middleware
users/ | Profile, roles, workspace membership
workspaces/ | Team/workspace creation and management
channels/ | Channel CRUD, membership
messages/ | Chat messages and threads (REST for history, Socket.io for live)
tickets/ | Issue tracking: boards, sprints, status, assignees
docs/ | Notion-style nested pages, rich text
time-tracking/ | Timers, logs, reports
notifications/ | In-app notification records
ai-agent/ | Chatbot orchestration, tool schema, tool execution

</body></html><!--EndFragment-->
</body>
</html># Architecture

Synk is a REST API-driven system: one Express/MongoDB backend, consumed by a React/Next.js web client today, with Electron (desktop) and Flutter (mobile) designed in from day one as thin clients against the *same* API — not forks, not separate backends.

## System overview

```mermaid
flowchart TB
    subgraph Clients["Clients — same API, three shells"]
        Web["Web App<br/>React / Next.js"]
        Desktop["Desktop<br/>Electron wrapper"]
        Mobile["Mobile<br/>Flutter"]
    end

    Clients -->|REST + JWT| API["Express REST API"]
    Clients <-->|WebSocket| Socket["Socket.io Realtime Layer"]

    API --> DB[("MongoDB")]
    Socket --> DB
    API --> Agent["AI Agent Orchestrator<br/>(ai-agent/)"]
    Agent -->|tool schema + message| LLM["LLM Provider<br/>(tool-calling API)"]
    Agent -->|executes via same controllers| API
```

The agent is not a side-channel. It calls into the same controller functions the UI calls — see [[AI Agent](https://claude.ai/chat/AI-Agent)](./AI-Agent) for why that single decision is load-bearing for the whole system's trustworthiness.

## Backend modules

| Module | Responsibility |
|---|---|
| `auth/` | Register, login, JWT issue/refresh, auth middleware |
| `users/` | Profile, roles, workspace membership |
| `workspaces/` | Team/workspace creation and management |
| `channels/` | Channel CRUD, membership |
| `messages/` | Chat messages and threads (REST for history, Socket.io for live) |
| `tickets/` | Issue tracking: boards, sprints, status, assignees |
| `docs/` | Notion-style nested pages, rich text |
| `time-tracking/` | Timers, logs, reports |
| `notifications/` | In-app notification records |
| `ai-agent/` | Chatbot orchestration, tool schema, tool execution |

## Core data model

| Collection | Key fields |
|---|---|
| `User` | name, email, passwordHash, workspaces[] |
| `Workspace` | name, members[], settings |
| `Channel` | workspaceId, name, members[] |
| `Message` | channelId, senderId, text, threadId, timestamp |
| `Ticket` | workspaceId, boardId, title, status, priority, assignee, comments[] |
| `Doc` | workspaceId, parentDocId, title, content, editedBy |
| `TimeLog` | userId, ticketId, startTime, endTime, duration |
| `Conversation` | userId, workspaceId, messages: [{role, content, toolCalls}] |

Notice `Doc.parentDocId` — nested pages are a self-referencing tree, not a flat list. That's what makes the docs module Notion-shaped rather than a glorified notepad.

## Auth flow (same path, every client)

```mermaid
sequenceDiagram
    participant C as Client (Web/Desktop/Mobile)
    participant A as Auth Service
    participant R as Resource API

    C->>A: POST /api/auth/login
    A-->>C: access token (short-lived) + refresh token
    C->>R: GET/POST ... Authorization: Bearer <token>
    R-->>C: 200 OK
    Note over C,R: Same two lines of code work<br/>identically in Electron and Flutter.
```

One login flow. Zero platform-specific auth code. That's not an accident — it's the entire point of building the API platform-agnostic from the first commit.

## Sample API surface

```
POST   /api/auth/register
POST   /api/auth/login

GET    /api/workspaces/:id/channels
POST   /api/channels/:id/messages

GET    /api/tickets?board=:boardId
POST   /api/tickets
PATCH  /api/tickets/:id

GET    /api/docs/:workspaceId
POST   /api/docs
PATCH  /api/docs/:id

GET    /api/time-logs?user=:userId

POST   /api/ai-agent/chat        { message, conversationId }
       -> { reply, actionsTaken: [...] }
```

Notice that last endpoint returns `actionsTaken[]` alongside the reply — the UI doesn't have to guess what the agent did. It's told.

## Future expansion path

| Target | Approach | Effort |
|---|---|---|
| Desktop | Wrap existing React app in Electron | Low — thin shell layer only |
| Mobile | Build separate Flutter app calling same REST API | Medium — new UI, same backend logic |
| Additional AI tools | Add new entries to `toolDefinitions.js` + matching executor function | Low per tool |