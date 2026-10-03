<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Tech Stack</h1>
<p>Every choice below was made for one reason: <strong>one backend has to serve three clients without forking logic.</strong> That constraint eliminated more "cool" options than it kept.</p>
<h2>Frontend</h2>

Layer | Choice | Why
-- | -- | --
Web framework | React / Next.js | Component model matches the module-per-feature backend split; Next.js gives routing + SSR for free if the marketing/landing surface ever needs it
Realtime client | Socket.io client | Pairs with the server-side Socket.io layer for chat and live notifications
Rich text | TipTap / Slate | Structured JSON output — not raw HTML — so the AI agent can read doc content without an HTML parser
Drag-and-drop | dnd-kit | Powers the Kanban board without pulling in a heavyweight framework


<h2>What's deliberately <em>not</em> here</h2>
<p>No microservices. No Kubernetes. No GraphQL layer. No custom agent framework. Every one of those is a legitimate choice for a different system — for a three-person team shipping in weeks, each would have cost more in setup and debugging than it returned in flexibility. Boring technology, used correctly, is a feature.</p></body></html><!--EndFragment-->
</body>
</html>