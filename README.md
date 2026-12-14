## Hi, I'm Aisa 👋

**Backend & AI Infrastructure Engineer · Full-Stack Developer**

I build and run production software end to end, and I specialize in the infrastructure that makes AI products reliable: LLM gateways, self-hosted inference, RAG and the backends around them.

📫 aysahajipour2002@gmail.com · 🌍 Remote (UTC+3:30) · 🗣️ English · Français · فارسی
💼 **Open to remote full-time, contract and freelance work.** → [Services & prices](https://aysahajipour.github.io/services/)

---

### 🔧 What I work on

- **LLM infrastructure:** OpenAI-compatible gateways, vLLM serving, model routing, rate limiting, cost and latency
- **AI features in production:** RAG, embeddings, LLM pipelines with validation, retries and failure tracking
- **Backend & APIs:** ASP.NET Core, Go, FastAPI, Node.js · auth, payments, admin and monitoring panels
- **Ops:** Docker, Linux/VPS, Prometheus, releases and incident handling

### ⭐ Featured project

**[datapd-gateway](https://github.com/aysahajipour/datapd-gateway)**: an OpenAI-compatible AI gateway (ASP.NET Core 8) in front of a cluster of vLLM GPU nodes.

- Model-aware routing to the least-busy healthy node (active requests ÷ weight + queue depth)
- Per-node circuit breakers, retries and a bounded admission queue
- API-key auth, Redis-backed per-key rate limiting, streaming usage capture
- Prometheus metrics for latency, throughput and cost per request

### 🏗️ In production

- **VitMeet**: built end to end, including the application, a full admin panel and a monitoring panel
- **AsllMarket**: a B2B export marketplace with payments, AI translation and search, on servers I run

### 🧰 Stack

`C#` `ASP.NET Core` `Go` `Python` `FastAPI` `TypeScript` `React` `Node.js`
`PostgreSQL` `SQL Server` `Redis` `Docker` `Linux` `vLLM` `Prometheus`

### 🤖 How I work

I use AI coding agents (Claude Code) every day and treat their output as a first draft: read the diff, write the test, check the live service, *then* call it done.
