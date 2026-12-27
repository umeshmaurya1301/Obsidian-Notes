---
cssclasses: [ufocus-dash]
---
# 🤖 Agentic AI / MCP / RAG Roadmap

> [!info] Plan 8 phases, in order. Build something every phase — reading alone won't stick.

---

## Phase 0 — LLM Fundamentals

Prerequisite: everything after assumes these mechanics.

- [ ] Prompt engineering: zero/few-shot, chain-of-thought, system vs user prompts → [[1. Prompt Engineering]]
- [ ] Tokens, context windows, embeddings (cosine similarity)
- [ ] Fine-tuning vs prompting vs RAG — when each fits
- [ ] Structured output / JSON mode, and why models get it wrong
- [ ] Model behaviour basics: temperature/top-p/top-k, hallucination, context poisoning

**Resources:** Anthropic prompt engineering docs, OpenAI Prompt Engineering Guide, DeepLearning.AI short courses (prompting, embeddings).  
**Project:** none — scripted experiments comparing 3 prompting styles on one task; log differences.

> [!tip] Check before Phase 1 Explain without looking up: why RAG reduces hallucination but doesn't eliminate it, and why a longer context window isn't a substitute for good retrieval.

---

## Phase 1 — Tool Calling & First Agent

- [ ] Function/tool calling mechanics (Anthropic tool use, OpenAI function calling) → [[2. Tool Calling & First Agent]]
- [ ] Structured output schemas for tool arguments → [[2. Tool Calling & First Agent]]
- [ ] Agent loop by hand: plan → act → observe → reflect → [[2. Tool Calling & First Agent]]

**Resources:** Anthropic tool-use docs + cookbook, OpenAI function-calling guide.  
**Project:** single-tool agent, **no framework** (raw SDK). Weather lookup or "check build status" bot against one real API — feel the loop: model picks tool → you execute → feed result back.

---

## Phase 2 — RAG

- [ ] Chunking: fixed-size, recursive, semantic → [[3. RAG Fundamentals - Chunking, Embeddings & pgvector]]
- [ ] Embedding models + vector store — **pgvector** first, not a managed vector DB → [[3. RAG Fundamentals - Chunking, Embeddings & pgvector]]
- [ ] Hybrid search (keyword + vector) and re-ranking (cross-encoders, Cohere rerank) → [[4. Hybrid Search & Re-ranking]]
- [ ] Evaluation: retrieval precision/recall, answer relevance, RAGAS → [[5. RAG Evaluation & Advanced RAG]]
- [ ] Conceptual: GraphRAG, agentic RAG (query rewriting, self-correction), multi-hop RAG → [[5. RAG Evaluation & Advanced RAG]]

**Resources:** LlamaIndex + LangChain RAG tutorials, pgvector docs, RAGAS docs.  
**Project:** RAG over a real doc set (resume + project docs, or public API docs) on Postgres + pgvector. **Measure retrieval quality before generation quality.**

---

## Phase 3 — Agent Loops & Frameworks

- [ ] ReAct and Plan-and-Execute
- [ ] Multi-agent patterns: supervisor/worker, debate, sequential handoff
- [ ] Memory: short-term (scratchpad), long-term (vector), episodic
- [ ] Framework tour — pick **LangGraph** and go deep (CrewAI, AutoGen, LlamaIndex Agents, Semantic Kernel for contrast)
- [ ] 🆕 A2A (Agent-to-Agent) protocol basics — agent-to-agent delegation/handoff, as the complement to MCP (MCP = agent↔tool, A2A = agent↔agent)

**Resources:** LangGraph tutorials (agentic RAG, multi-agent), ReAct paper (Yao et al.), CrewAI docs, Google's A2A protocol overview.  
**Project:** rebuild the Phase 1 agent as a ReAct loop in LangGraph, then extend to 2–3 tools with conditional routing (e.g. support-ticket triager: account lookup → KB check → escalate?).

---

## Phase 4 — MCP Deep Dive

- [ ] Why MCP exists: standard for LLM ↔ tools/data vs one-off integrations
- [ ] Primitives: Tools, Resources, Prompts
- [ ] Servers vs clients (host app); transports: stdio (local), SSE/HTTP (remote)
- [ ] Protocol: JSON-RPC schemas, lifecycle (initialize/list/call), sampling, elicitation
- [ ] Auth: OAuth flows for remote servers
- [ ] 🆕 Multi-server orchestration: one agent/client aggregating 2+ MCP servers — tool namespacing, discovery across servers, partial-failure isolation (one server down ≠ whole agent down)
- [ ] 🆕 Dynamic tool exposure at scale: meta-tool pattern (list/search/execute instead of flat tool dump) for context-budget control — study `crowdstrike/falcon-mcp`'s dynamic mode as a reference implementation
- [ ] 🆕 Identity/auth passthrough: does the backend behind a tool see the real end-user's scoped identity, or a flat service credential? Map this explicitly before the capstone
- [ ] 🆕 Streaming responses over streamable-http; partial tool-call results
- [ ] 🆕 Supply-chain trust: what you're accepting when you run a third-party MCP server (arbitrary code + your credentials)

**Resources:** modelcontextprotocol.io spec/docs, MCP SDK quickstart (TS or Python), Anthropic's example servers on GitHub, `crowdstrike/falcon-mcp` (read-only study, no tenant needed).  
**Project:** custom MCP server from your backend domain — "check UPI transaction status" / "look up mock merchant settlement", backed by a small FastAPI/Spring service. Verify discovery + invocation end-to-end via Claude Desktop or your own client. **Then add a second toy MCP server** (e.g. "merchant lookup") and build one client that talks to both — covers the multi-server / multi-tool gap directly.

---

## Phase 5 — Context Engineering 🆕

- [ ] Context window budgeting across system prompt + tool schemas + conversation + tool results
- [ ] Truncation/compaction strategies: sliding window, summarizing stale tool outputs
- [ ] Memory architecture: scratchpad (short-term) vs vector (long-term) vs structured/episodic — tradeoffs, not just definitions
- [ ] Prompt caching — hands-on: measure latency/cost delta with and without it

**Resources:** Anthropic prompt-caching docs, context-engineering writeups from Anthropic/LangChain blogs.  
**Project:** take the Phase 4 multi-server agent, log token usage per turn, then add compaction and measure the reduction.

---

## Phase 6 — Orchestration & Production

- [ ] Observability/tracing (LangSmith, Langfuse, or **SigNoz** — already in use)
- [ ] 🆕 Distributed tracing for agent chains specifically: OpenTelemetry GenAI semantic conventions; propagate one trace ID through agent → MCP client → MCP server → backend tool so a single request is attributable end-to-end to its initiator
- [ ] 🆕 Concurrency: multiple agent sessions hitting the same MCP server — connection pooling, rate limiting, backpressure
- [ ] Guardrails & evals: hallucination checks, output validation, golden-dataset regression tests
- [ ] Security: prompt-injection defense, tool sandboxing, permission scoping
- [ ] Cost/latency: semantic caching, prompt caching, token budgets per run
- [ ] Static DAGs vs dynamic agent graphs
- [ ] 🆕 Tool schema versioning in practice: change a tool's input schema, see what breaks for an existing client, fix it without a breaking release

**Resources:** Langfuse docs, OWASP LLM Top 10, OpenTelemetry GenAI semantic conventions spec, Anthropic prompt-caching docs.  
**Project:** add tracing + eval harness to the Phase 4/5 agent; assert full trace attribution (which user/request triggered which backend call) end-to-end; 5–10 golden tests asserting the agent takes the **right action**, not just plausible text.

---

## Phase 7 — Capstone

Multi-agent **payments-support assistant** over a mock UPI/payment-orchestration dataset:

- [ ] Two or more MCP servers: transaction lookup, settlement status, dispute history (separate services, not one monolith)
- [ ] RAG layer over mock policy/runbook docs (chargeback rules) using the Phase 2 pgvector pipeline
- [ ] LangGraph agent routing between retrieval and MCP tools; supervisor pattern with a second agent (fraud-flag lookups)
- [ ] 🆕 End-to-end trace: a single user request traceable from agent entry through both MCP servers to backend, with initiator identity preserved at every hop
- [ ] Tracing + guardrails wired in **from the start**, not bolted on

---

## 🎯 Interview Framing

Frame as systems experience, not "I used an LLM API":

- **Agent loop = state machine** — describe it that way
- **RAG eval = measurement problem** — like latency/throughput metrics on the UPI switch
- **MCP = infrastructure design** — decoupling tool providers from consumers (maps to SOA)

> [!example] Expect questions like
> 
> - How do you handle a tool call that times out mid-agent-loop?
> - How do you prevent an agent from looping forever?
> - How would you version an MCP server's tool schema without breaking existing clients?
> - How do you trace a single request across an agent, multiple MCP servers, and backend services — and prove who initiated it?
> - How do you decide which of 30 tools an agent should see, without blowing the context window?
> 
> These map onto resilience, API-versioning, and distributed-tracing concepts from the UPI / payment-orchestrator work.