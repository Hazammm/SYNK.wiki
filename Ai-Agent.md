# The AI Agent

### Most "AI-powered" apps bolt a chatbot onto a UI. This one has permissions.

The distinction sounds small. It isn't. A chatbot that *describes* what you should click is a glorified FAQ. An agent that *calls the same functions the UI calls* is a second interface into your product — one made of sentences instead of buttons. Synk's `ai-agent/` module is the latter, by design, not by accident.

## The one rule that makes this trustworthy

**The agent never re-implements business logic. It calls the exact same controller functions the REST API and the UI already use.**

That means `create_ticket` behaves identically whether a human clicks "New Ticket" or types *"make a high-priority ticket for the login bug."* No parallel code path. No drift. No "the bot said it worked but the dashboard shows nothing." If the controller validates, rate-limits, or permission-checks for the UI, it does the same for the agent — because it's the same line of code.

## Request flow

```mermaid
sequenceDiagram
    participant U as User
    participant C as agentController.js
    participant L as LLM API (tool-calling)
    participant T as toolExecutor.js
    participant Ctrl as Existing Controllers
    participant D as MongoDB

    U->>C: "Assign ticket #42 to Sarah, mark it high priority"
    C->>L: message history + tool schema
    L-->>C: tool_call → update_ticket({ticketId, assignee, priority})
    C->>T: execute(update_ticket, params)
    T->>Ctrl: ticketsController.update(...)
    Ctrl->>D: PATCH ticket #42
    D-->>Ctrl: updated document
    Ctrl-->>T: result
    T-->>C: tool result
    C->>L: send tool result back
    L-->>C: natural-language reply
    C-->>U: "Done — ticket #42 is assigned to Sarah, priority set to high."
```

Nothing in this loop is magic. It's a request, a decision, a function call, and a reply — repeated until the model has enough to answer in plain language.

## Module structure

```
/ai-agent
  agentController.js    -> receives chat message, orchestrates the loop
  toolDefinitions.js    -> schema describing each tool (name, params, description)
  toolExecutor.js       -> maps tool calls to actual controller functions
  conversationStore.js  -> stores chat history per user/workspace
```

Four files. No framework magic, no hidden state machine — if you can read Express middleware, you can read this module in twenty minutes.

## Tool schema (the part that actually matters)

```js
const tools = [
  {
    name: "create_ticket",
    description: "Creates a new ticket in the tracker",
    parameters: {
      title: "string",
      priority: "low | medium | high",
      assignee: "string (user id or name)",
      boardId: "string"
    }
  },
  {
    name: "update_ticket",
    description: "Updates fields on an existing ticket",
    parameters: {
      ticketId: "string",
      status: "string (optional)",
      priority: "string (optional)",
      assignee: "string (optional)"
    }
  },
  {
    name: "create_doc",
    description: "Creates a new document page",
    parameters: { title: "string", content: "string" }
  },
  {
    name: "search_workspace",
    description: "Searches docs, tickets, and messages by keyword",
    parameters: { query: "string" }
  }
];
```

The description field is doing more work than it looks like. A vague description is the single most common cause of an agent silently calling the wrong tool — so every one of these is written to remove ambiguity, not just to be readable.

## Scope: four tools, fully real, not twelve tools, half-working

It's tempting to list fifteen tools in a pitch deck. Synk implements four, completely — `create_ticket`, `update_ticket` / `assign_ticket`, `create_doc`, `search_workspace` — because a tool that's 80% reliable is worse than no tool at all; a user who gets burned once stops trusting the agent entirely.

**Documented, not built (yet):**
- `summarize_channel`
- `generate_standup_report`

These are listed as explicit future work rather than half-implemented stretch features — a scoped roadmap beats a feature list nobody can demo.

## How we know it actually works

Tool-calling can't be unit-tested the normal way — you can't assert on an LLM's internal reasoning. What you *can* test is outcome: a fixed set of prompts, each with an expected tool and expected parameters, run against the live agent and checked programmatically. That test suite is what stands in for "coverage" on this module, and it's what gets re-run every time a tool description changes.