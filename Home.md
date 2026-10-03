<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Synk</h1>
<h3>The workspace that stops asking you to do its busywork.</h3>
<p><img src="https://img.shields.io/badge/status-active--development-blue" alt="Status">
<img src="https://img.shields.io/badge/stack-MERN%20%2B%20LLM%20Agent-informational" alt="Stack">
<img src="https://img.shields.io/badge/license-MIT-lightgrey" alt="License"></p>
<hr>
<h2>In one sentence</h2>
<p>Synk is a single workspace — chat, issue tracking, docs, and time tracking — wired to an AI agent that doesn't just <em>talk about</em> your work, it <strong>does it</strong>: create a ticket by typing a sentence, and the ticket exists. No form. No click-through. No "let me just quickly open Jira."</p>
<h2>Why this exists</h2>
<p>Every team runs the same five tools in five tabs. Slack for chat. Jira for tickets. Notion for docs. Toggl for time. And now, bolted on top of all of it, an AI chatbot that can only <em>describe</em> what you should do next — never actually do it.</p>
<p>Synk collapses that stack into one data model and puts a genuinely <strong>tool-calling</strong> AI agent on top of it — one that reads and writes directly into the same tickets, docs, and messages a human would touch. Not a chatbot with opinions. An agent with permissions.</p>
<h2>Start here</h2>

Page | What's in it
-- | --
Architecture | System design, data flow, module map
AI Agent | How the tool-calling loop actually works, end to end
Tech Stack | What's under the hood and why
Roadmap | Sprint-by-sprint build plan
Team | Who's building what


<h2>The 10-second pitch</h2>
<blockquote>
<p>One backend. One data model. One agent that can read <em>and act on</em> all of it — chat, tickets, docs, time logs — through the exact same functions your UI already calls. No duplicated logic. No "the bot said X but the app shows Y."</p>
</blockquote>
<p>That last part isn't a slogan — it's the actual architectural decision documented on the <a href="https://claude.ai/chat/AI-Agent">AI Agent</a> page, and it's the difference between a demo and a system that doesn't lie to its users.</p>
<h2>Built for three platforms, one backend</h2>
<p>A REST API that doesn't care who's asking — the same endpoints serve:</p>
<ul>
<li><strong>Web</strong> — React / Next.js</li>
<li><strong>Desktop</strong> — Electron, wrapping the same frontend</li>
<li><strong>Mobile</strong> — Flutter, calling the same API</li>
</ul>
<p>Build once on the backend. Ship everywhere else as a thin shell.</p></body></html><!--EndFragment-->
</body>
</html># Synk

### The workspace that stops asking you to do its busywork.

![Status](https://img.shields.io/badge/status-active--development-blue)
![Stack](https://img.shields.io/badge/stack-MERN%20%2B%20LLM%20Agent-informational)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

---

## In one sentence

Synk is a single workspace — chat, issue tracking, docs, and time tracking — wired to an AI agent that doesn't just *talk about* your work, it **does it**: create a ticket by typing a sentence, and the ticket exists. No form. No click-through. No "let me just quickly open Jira."

## Why this exists

Every team runs the same five tools in five tabs. Slack for chat. Jira for tickets. Notion for docs. Toggl for time. And now, bolted on top of all of it, an AI chatbot that can only *describe* what you should do next — never actually do it.

Synk collapses that stack into one data model and puts a genuinely **tool-calling** AI agent on top of it — one that reads and writes directly into the same tickets, docs, and messages a human would touch. Not a chatbot with opinions. An agent with permissions.

## Start here

| Page | What's in it |
|---|---|
| [[Architecture](https://claude.ai/chat/Architecture)](./Architecture) | System design, data flow, module map |
| [[AI Agent](https://claude.ai/chat/AI-Agent)](./AI-Agent) | How the tool-calling loop actually works, end to end |
| [[Tech Stack](https://claude.ai/chat/Tech-Stack)](./Tech-Stack) | What's under the hood and why |
| [[Roadmap](https://claude.ai/chat/Roadmap)](./Roadmap) | Sprint-by-sprint build plan |
| [[Team](https://claude.ai/chat/Team)](./Team) | Who's building what |

## The 10-second pitch

> One backend. One data model. One agent that can read *and act on* all of it — chat, tickets, docs, time logs — through the exact same functions your UI already calls. No duplicated logic. No "the bot said X but the app shows Y."

That last part isn't a slogan — it's the actual architectural decision documented on the [[AI Agent](https://claude.ai/chat/AI-Agent)](./AI-Agent) page, and it's the difference between a demo and a system that doesn't lie to its users.

## Built for three platforms, one backend

A REST API that doesn't care who's asking — the same endpoints serve:

- **Web** — React / Next.js
- **Desktop** — Electron, wrapping the same frontend
- **Mobile** — Flutter, calling the same API

Build once on the backend. Ship everywhere else as a thin shell.