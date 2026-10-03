# FAQ 

### "Isn't this just Notion with extra steps?"

No — and we'd rather you ask this up front than assume it. Notion and ClickUp have both shipped agentic AI layers on top of their workspaces. Pretending otherwise would be dishonest and, frankly, a weaker pitch than the honest one:

**Synk isn't claiming to out-feature billion-dollar products. It's a from-scratch, understood-end-to-end implementation of the same architectural pattern the industry is converging on** — a workspace where an AI agent has real tool-calling access to the same data a human touches, not a chat window bolted onto a static app. The value isn't "nobody's built this." The value is that every line of the agent loop, from tool schema to execution to reply, was built and is explainable by the people who built it — not an opaque third-party integration.

### "Why MongoDB and not Postgres?"

`Doc` needs tree-shaped nested pages and `Conversation` needs variable-shape tool-call history. Both are naturally document-shaped, not naturally relational. MongoDB also means one less layer (no ORM migrations) for a small team shipping on a fixed sprint clock.

### "Why not use LangChain / an agent framework?"

Because the core loop — send message + tool schema, get a tool call back, execute it, send the result, get a reply — is about 150 lines of code once you understand it. A framework earns its keep when the orchestration gets genuinely complex (multi-agent handoffs, long-running autonomous chains). Synk's agent is deliberately scoped to a single, well-understood request-response loop — owning that code directly means every bug is debuggable by the team, not buried in a dependency.

### "What happens if the agent picks the wrong tool?"

That's treated as a measurable failure mode, not an edge case to shrug at. The agent module ships with a fixed test suite — prompts with expected tool + parameters — run against the live model so tool-call accuracy is a tracked number, not a vibe.

### "What's explicitly out of scope?"

- Model training or fine-tuning — Synk calls a hosted LLM API, it doesn't train one.
- Vector search / semantic search — MongoDB text indexes handle `search_workspace` for now; embeddings are documented future work, not oversold as shipped.
- Voice/video (Huddles) — stretch-sprint only, cut first if the schedule slips.

Scoped honestly beats promised broadly.