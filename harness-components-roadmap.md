# Harness Components — Roadmap học theo thứ tự

> Thứ tự: từ nền tảng → nâng cao → meta-level
> Status: ⬜ chưa tìm hiểu

---

## Phase 1: Nền tảng — "Model nhìn thấy gì"

### 1.1 System Prompt → [`01-system-prompt.md`](docs/01-system-prompt.md)
✅ Cấu trúc system prompt hiệu quả
✅ Instruction budget — giới hạn bao nhiêu instruction là tối ưu
✅ Role definition — cách định nghĩa persona cho agent
✅ AGENTS.md — format, cấu trúc, layered (root vs directory-level)

### 1.2 Context Window Management → [`02-context-window-management.md`](docs/02-context-window-management.md)
✅ Context window là gì, giới hạn của từng model
✅ Context rot — tại sao context dài lại giảm hiệu quả
✅ Context anxiety — model vội kết thúc khi gần limit
✅ Compaction — summarize history để giữ context gọn
✅ Context resets — xóa sạch context, handoff state qua file
✅ Compaction vs Context resets — khi nào dùng cái nào

### 1.3 Progressive Disclosure → [`03-progressive-disclosure.md`](docs/03-progressive-disclosure.md)
✅ Instruction budget problem — nhồi quá nhiều = agent kém đi
✅ Short map upfront + deeper sources pulled on demand
✅ Layered AGENTS.md (root → subdirectory → file-level)

---

## Phase 2: Knowledge — "Model biết gì"

### 2.1 Memory → [`04-memory.md`](docs/04-memory.md)
✅ Working memory (context window management, compaction strategies)
✅ Episodic memory (execution traces, structured episodes, compressed experiences)
✅ Semantic memory (facts, knowledge base, CLAUDE.md)
✅ Procedural memory (skills, learned patterns, self-improvement)
✅ Hierarchical Memory Architecture (3-layer: Working → Recall → Archival)
✅ Memory across sessions — orientation protocol, file-based persistence
✅ Memory management — write policies, forgetting, decay, consolidation

### 2.2 Retrieval (RAG) → [`05-retrieval-rag.md`](docs/05-retrieval-rag.md)
✅ RAG cơ bản — retrieve → augment → generate (naive vs advanced pipeline)
✅ Indexing — chunking strategies (fixed, semantic, code-aware, contextual)
✅ Vector search vs keyword search (BM25) vs hybrid search (RRF fusion)
✅ Knowledge graphs — GraphRAG, structured context, relationship traversal
✅ Codebase indexing — Cursor architecture, code-aware chunking, incremental indexing
✅ Agentic RAG — agent tự quyết khi nào retrieve, retrieve loop
✅ Reranking & post-retrieval — cross-encoder, dedup, ordering
✅ Evaluation — RAGAS metrics (faithfulness, relevancy, precision, recall)

### 2.3 State Management → [`06-state-management.md`](docs/06-state-management.md)
✅ Task state — progress tracking, features.json, task lifecycle
✅ Artifacts — structured outputs, artifact types & lifecycle
✅ Git as state — checkpoint commits, branches, worktrees, trailers, audit trail
✅ Sprint contracts — scope, DoD, generator-evaluator, self-imposed scope checking
✅ Checkpoint & resume — 4-layer architecture, resume protocol, Anyrun VM snapshots
✅ State machine pattern — agent lifecycle states & transitions
✅ Multi-agent state — shared vs isolated, DIG observability

---

## Phase 3: Actions — "Model làm được gì"

### 3.1 Tool System → [`07-tool-system.md`](docs/07-tool-system.md) *(viết lại April 2026)*
✅ Function calling / tool use — cách model gọi tools, vai trò host control
✅ Tool definitions — schema, parameters, descriptions, token cost awareness
✅ Built-in tools vs custom tools
✅ Tool calling patterns — sequential, parallel, chaining, conditional, rejection sampling
✅ Tool routing — description matching, routing conflict, emergent routing
✅ Domain-specific tooling — bài học từ llvm-autofix (+22% improvement)
✅ Code-as-Harness — LLM tự sinh tool system (AutoHarness, Meta-Harness)
✅ Agent Skill — tool như expertise on-demand (GEMS, Synergy)
✅ Thiết kế tool system — nguyên tắc, quy trình, anti-patterns

### 3.2 MCP (Model Context Protocol) → [`08-mcp.md`](docs/08-mcp.md) *(viết lại April 2026)*
✅ MCP là gì — open standard, N+M vs N×M, governance (AAIF/Linux Foundation)
✅ Architecture — Hosts, Clients, Servers, capability negotiation, server isolation
✅ Transport — stdio (local) vs Streamable HTTP (remote), OAuth 2.1
✅ MCP Primitives — Tools, Resources, Prompts, Elicitations (4 loại năng lực)
✅ Tool Search — progressive disclosure, defer_loading, 85% token reduction
✅ MCP trong research — Safety Harness (type-system safety), Readiness (CI integration), Synergy (Open Agentic Web)
✅ Security — 4 threat vectors, implementation requirements (spec), trust model
✅ Thiết kế MCP cho harness — decision matrix MCP vs CLI, quy trình, anti-patterns

### 3.3 Tool Budget & Optimization → [`09-tool-budget.md`](docs/09-tool-budget.md) *(viết lại April 2026)*
✅ Too many tools = bad — bằng chứng định lượng (token cost, accuracy degradation, Lost in the Middle)
✅ Token cost — system prompt overhead, per-tool budget, impact theo context window size
✅ Instruction budget — 4 kỹ thuật: trim, consolidate, shared context lifting, minimize params
✅ 5 Progressive Disclosure Patterns — Two-Stage, Strata, Gram, Tree, Skills (benchmark 85-100×)
✅ CLI wrappers thay MCP — decision matrix, khi nào CLI vs MCP, context pollution prevention
✅ Tool pruning — static, dynamic/intent-based, tool context switching (96% input reduction)
✅ Code-as-tools — orchestrate multi-tool trong 1 code block (37% token reduction, 19× fewer round-trips)
✅ Tool retrieval ở quy mô lớn — 3 levels (native → Tool Search → retrieval-augmented), +19.4% Recall@5

---

## Phase 4: Control Flow — "Model đi theo trình tự nào"

### 4.1 Agent Loop → [`10-agent-loop.md`](docs/10-agent-loop.md) *(viết lại April 2026)*
✅ ReAct pattern — Reason → Act → Observe → loop, grounded reasoning, agentic loop protocol
✅ Agent lifecycle — init → reason → act → validate → observe → complete (state machine)
✅ Stopping conditions — natural vs enforced, DIG stopping failures (ET, MC), context anxiety
✅ Max iterations & budget — dynamic budget (Composer 2 nonlinear penalty), parallel calls
✅ 6 Loop variants — Simple ReAct, ReAct+Validation, Iterative Refinement, Rejection Sampling, Outer Search, Sprint
✅ Iterative Refinement Loop — GEMS Agent Loop + hierarchical memory, 6B > Nano Banana 2
✅ Outer Loop — Meta-Harness harness search, filesystem-based history, +7.7 points
✅ Rejection Sampling Loop — AutoHarness learned is_legal_action(), Flash > Pro

### 4.2 Hooks → [`11-hooks.md`](docs/11-hooks.md) *(viết lại April 2026)*
✅ Hooks là gì — deterministic code inject vào probabilistic loop, guaranteed execution
✅ 4 Hook types — Pre-tool (block/validate), Post-tool (format/log), Pre-commit (quality gate), Stop (notify)
✅ Exit codes — 0 (silent), 1 (error), 2 (block + re-engage agent with feedback)
✅ Claude Code Hooks — settings.json config, matchers, env variables ($CLAUDE_TOOL_INPUT)
✅ NLAHs Contracts — hooks như enforcement cho validation gates, permission boundaries, stop rules
✅ Safety hooks — AutoHarness learned validation, Safety Harness type-system (compile-time), 3 levels
✅ Observability hooks — VeRO auto-commit pattern, versioned snapshots, audit logging
✅ Validation hooks — llvm-autofix domain validation (build → test → verify), exit 2 feedback loop

### 4.3 Skills → [`12-skills.md`](docs/12-skills.md) *(viết lại April 2026)*
✅ Skills là gì — reusable instruction modules, giải quyết instruction budget, khác hooks/tools
✅ SKILL.md format — frontmatter (name, triggers, version), body instructions, nguyên tắc viết
✅ 3 Skill loading strategies — static (< 5), dynamic (5-20, keyword/embedding), on-demand (20+, GEMS)
✅ Skill registries — local (project dir), shared (ClawHub, skills.sh), ⚠️ skill poisoning risk
✅ Self-modifying skills — procedural memory loop (observe → evaluate → encode → recall → refine)
✅ GEMS Agent Skill — on-demand manifest + lazy load, 6B > Nano Banana 2, scalable domain expertise
✅ NLAHs Harness Skills — runtime skill vs harness skill, portable executable artifacts, composable
✅ NeuroSkill — first SKILL.md system, 12 skills cho BCI, layered architecture
✅ Synergy — evolving skills via experience-centered learning, lifelong evolution

### 4.4 Multi-Agent Orchestration → [`13-multi-agent.md`](docs/13-multi-agent.md) *(viết lại April 2026)*
✅ Sub-agents — context encapsulation (parent chỉ thấy result), 3 lợi ích (context/noise/failure isolation)
✅ Agent roles — Orchestrator, Planner, Generator, Evaluator, Debugger; Anthropic 3-agent; Synergy Cortex roles
✅ Communication patterns — 3 patterns (file-based, message passing/mailbox, shared state) so sánh chi tiết
✅ Parallel vs Sequential vs DAG — dependency graph (Synergy session-local DAG), auto-promotion
✅ Agent handoff — protocol, 3 challenges (info loss, context mismatch, state drift), VeRO checkpoint
✅ Orchestrator pattern — template code, 5 responsibilities, failure modes
✅ DIG — Dynamic Interaction Graph (CMU): 5 primitives, 7 failure patterns, 3 healing mechanisms
✅ Synergy Cortex — session-native orchestration, mailbox, repository-backed workspaces
✅ NLAHs — contract-based agent calls, composable stages, multi-agent interface

---

## Phase 5: Safety & Validation — "Model không được làm gì"

### 5.1 Permissions & Sandboxing
✅ Permission tiers — read-only, write, execute
✅ Network sandboxing — offline mode (Codex CLI)
✅ File access control — whitelist/blacklist paths
✅ Human-in-the-loop — approval gates trước dangerous actions

### 5.2 Action Verification
✅ Illegal action detection — check trước khi execute
✅ Output validation — parse & verify model output
✅ Assertion bypass detection — model sửa test thay vì sửa bug
✅ Retry with feedback — reject → explain why → agent tries again

### 5.3 Structural Safety
✅ Custom linters — enforce architectural rules
✅ Structural tests (ArchUnit) — module boundaries, dependencies
✅ Type-system safety — capability tracking (Scala 3 approach)
✅ Policy gates — hard constraints, vi phạm = reject

### 5.4 Generator-Evaluator Pattern
✅ GAN-inspired loop — generator tạo, evaluator phê bình
✅ Evaluator dùng Playwright click-test thực tế
✅ Grading criteria — biến subjective → gradable
✅ Threshold-based pass/fail — nếu bất kỳ criterion fail → redo
✅ Tuning evaluator skepticism — dễ hơn tuning generator self-criticism

---

## Phase 6: Observability — "Biết chuyện gì đang xảy ra"

### 6.1 Logging & Tracing
✅ Execution traces — raw traces vs summarized
✅ OpenTelemetry integration — spans cho routing, retrieval, generation
✅ Token consumption monitoring
✅ Latency tracking (p50, p95)
✅ Cost tracking per request/session

### 6.2 Evaluation & Metrics → [`19-evaluation-metrics.md`](docs/19-evaluation-metrics.md)
✅ Readiness scores — multi-dimensional scoring
✅ Scenario-based weighting — cost-first, risk-first, SLA-first
✅ Pareto frontiers — cost vs quality tradeoff
✅ Regression detection — so sánh versions
✅ Benchmark harnesses — TerminalBench, SWE-bench

### 6.3 CI/CD Integration → [`20-cicd-integration.md`](docs/20-cicd-integration.md)
✅ Quality gates — automated checks trước deploy
✅ Prompt version tracking
✅ A/B testing harness configurations
✅ Drift detection — model behavior thay đổi theo thời gian
✅ Garbage collection agents — dọn inconsistencies định kỳ

---

## Phase 7: Advanced Patterns — "Harness cho long-running agents"

### 7.1 Long-Running Sessions → [`21-long-running-sessions.md`](docs/21-long-running-sessions.md)
✅ Multi-hour autonomous coding
✅ Session management — khi nào reset, khi nào compact
✅ Checkpoint & resume — save progress, recover from failure
✅ Sprint-based decomposition — chia work thành sprints nhỏ

### 7.2 Self-Improvement → [`22-self-improvement.md`](docs/22-self-improvement.md)
✅ Agent tự sửa AGENTS.md/skills dựa trên failures — Procedural Memory Loop
✅ Experience-based learning — Synergy Dialogue-Derived Reward, value scoring, transfer
✅ Meta-harness — AI tự tìm kiếm harness tối ưu qua outer-loop code search (+7.7 pts)
✅ AutoHarness — LLM tự sinh code harness, learned is_legal_action(), 3 modes

### 7.3 Harness-as-Code → [`23-harness-as-code.md`](docs/23-harness-as-code.md)
✅ Harness là code, cần version control — VeRO auto-commit, Git worktree, dependency pinning
✅ Harness debt — harness phình to, tự có bugs, assumption calcification
✅ Iterative simplification — audit cycle, evidence-based removal, complexity budget
✅ Harness testing — 3 lớp: unit (hooks), behavioral (agent compliance), regression (performance)

---

## Phase 8: Meta — "Hiểu bức tranh lớn"

### 8.1 Harness vs Scaffold vs Framework → [`24-harness-vs-scaffold-vs-framework.md`](docs/24-harness-vs-scaffold-vs-framework.md)
✅ Phân biệt harness, scaffold, SDK, framework — 4 tầng trừu tượng, quan hệ phân cấp, phép ẩn dụ xây nhà
✅ LangChain/LangGraph — framework hay harness? — Framework layer, Top 30 → Top 5 without model change
✅ Claude Agent SDK — SDK để xây harness — SDK cung cấp session.run(), harness là code bao quanh
✅ Harness-as-a-Service (HaaS) concept — managed harness products, NLAHs portable artifact, harness marketplace

### 8.2 Harness Engineering as Discipline → [`25-harness-engineering-as-discipline.md`](docs/25-harness-engineering-as-discipline.md)
✅ Từ "prompt engineer" → "harness engineer" — timeline tiến hóa 3 paradigm, vai trò mới, skill comparison
✅ Skill set cần thiết — 4 competency domains: SWE fundamentals, AI understanding, harness-specific, meta skills
✅ Harness design patterns — 10 patterns catalog: Progressive Disclosure, Generator-Evaluator, Sprint Contract, Context Reset, Rejection Sampling, Hierarchical Memory, Hook Injection, Sub-Agent Encapsulation, Self-Optimization, Safety Through Structure
✅ Harness anti-patterns — 8 anti-patterns catalog: Framework=Harness, Tool Explosion, Instruction Stuffing, Defensive Accumulation, Monolithic Agent, Prompt-Only Optimization, Ignoring Observability, Framework Lock-in

### 8.3 Future Directions → [`26-future-directions.md`](docs/26-future-directions.md) *(viết April 2026)*
✅ Natural-language harnesses (NLAHs) — harness bằng NL thay code, NLAH artifact, IHR runtime, +55% OSWorld
✅ Harness marketplaces — skill registries (ClawHub, Skills.sh), 4 marketplace layers, supply chain security
✅ Model-harness co-training — train model trong harness (Cursor Composer 2), self-summarization, co-evolution
✅ Harness portability — 4 portability levels, MCP (L2), NLAHs (L3), HDL concept, convergence vision

---

## Tổng cộng: 8 phases, ~100 topics

```
Phase 1: Nền tảng (System Prompt, Context, Disclosure)     ← bắt đầu từ đây
Phase 2: Knowledge (Memory, RAG, State)
Phase 3: Actions (Tools, MCP, Budget)
Phase 4: Control Flow (Loop, Hooks, Skills, Multi-agent)
Phase 5: Safety (Permissions, Verification, Structural)
Phase 6: Observability (Logging, Metrics, CI/CD)
Phase 7: Advanced (Long-running, Self-improvement)
Phase 8: Meta (Discipline, Patterns, Future)
```
