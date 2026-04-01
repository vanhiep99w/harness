# Harness — Toàn bộ kiến thức tổng hợp

> Tổng hợp từ: 8 core papers (arxiv), Anthropic, OpenAI, Martin Fowler, HumanLayer, Louis Bouchard, Mitchell Hashimoto, Andrej Karpathy, Cordero Core (UW), LangChain, Cursor Research.

---

## 1. Harness là gì?

### Định nghĩa chính thức

> **"The code that determines what information to store, retrieve, and present to the model."**
> — Meta-Harness (Chelsea Finn, Stanford)

> **"Harness is the tooling and practices we use to keep AI agents in check."**
> — Martin Fowler (Thoughtworks)

> **"Every time the agent makes a mistake, don't just hope it does better next time. Engineer the environment so it can't make that specific mistake the same way again."**
> — Mitchell Hashimoto (người đặt tên "harness engineering", Feb 2026)

### Công thức cốt lõi

```
coding agent = AI model + harness
```
— HumanLayer

Amp, Claude Code, Codex CLI, Cursor — tất cả đều là **agentic coding agents**. Nhưng bên trong, mỗi cái đều gồm 2 phần: **model** (Claude/GPT weights) và **harness** (mọi thứ còn lại).

### Phép ẩn dụ

> **"The model is the engine. Context is the fuel. The harness is the rest of the car — steering, brakes, lane boundaries, maintenance schedule, warning lights, and the fact that the doors shouldn't fall off on the highway."**
> — Louis Bouchard

---

## 2. Harness bao gồm những gì?

```
┌──────────────────────────────────────────────────────┐
│                    HARNESS                            │
│                                                      │
│  ┌─────────────────────────────────────────────────┐  │
│  │ 1. CONTEXT ENGINEERING                          │  │
│  │    • System prompt, AGENTS.md                   │  │
│  │    • RAG / retrieval / knowledge graph          │  │
│  │    • Memory (short-term + long-term)            │  │
│  │    • Tool definitions & schemas                 │  │
│  │    • Context compression / compaction           │  │
│  └─────────────────────────────────────────────────┘  │
│                                                      │
│  ┌─────────────────────────────────────────────────┐  │
│  │ 2. CONTROL FLOW                                 │  │
│  │    • ReAct loop, agent lifecycle                │  │
│  │    • Multi-agent orchestration (sub-agents)     │  │
│  │    • Context resets vs compaction                │  │
│  │    • Hooks (pre/post tool call)                 │  │
│  │    • Skills (progressive disclosure)            │  │
│  └─────────────────────────────────────────────────┘  │
│                                                      │
│  ┌─────────────────────────────────────────────────┐  │
│  │ 3. TOOLS & PERMISSIONS                          │  │
│  │    • Tool routing & sandboxing                  │  │
│  │    • MCP servers                                │  │
│  │    • Permission tiers (read/write/execute)      │  │
│  │    • Too many tools = bad (instruction budget)  │  │
│  └─────────────────────────────────────────────────┘  │
│                                                      │
│  ┌─────────────────────────────────────────────────┐  │
│  │ 4. VALIDATION & SAFETY                          │  │
│  │    • Linters, type checkers, structural tests   │  │
│  │    • Action verification (illegal move check)   │  │
│  │    • Policy gates (hard constraints)            │  │
│  │    • Generator-Evaluator loops (GAN-inspired)   │  │
│  └─────────────────────────────────────────────────┘  │
│                                                      │
│  ┌─────────────────────────────────────────────────┐  │
│  │ 5. OBSERVABILITY & CI/CD                        │  │
│  │    • Logging, tracing (OpenTelemetry)           │  │
│  │    • Execution traces (raw, not summarized)     │  │
│  │    • CI quality gates (promptfoo)               │  │
│  │    • Git versioning (every edit = commit)       │  │
│  │    • Readiness scores & Pareto frontiers        │  │
│  └─────────────────────────────────────────────────┘  │
│                                                      │
│          ┌──────────────────────┐                    │
│          │   🧠 LLM (weights)  │                    │
│          │   Claude / GPT / etc │                    │
│          └──────────────────────┘                    │
└──────────────────────────────────────────────────────┘
```

### 6 levers cấu hình harness (theo HumanLayer + LangChain)

| Lever | Mô tả | Ví dụ |
|-------|--------|-------|
| **System prompt** | Instruction gốc cho agent | AGENTS.md, role definitions |
| **Skills** | Progressive disclosure — chỉ load khi cần | frontend-design skill, code-review skill |
| **Tools / MCP** | Mở rộng khả năng tương tác với môi trường | Read, Bash, web search, Linear MCP |
| **Sub-agents** | Context control — encapsulate task riêng biệt | Task tool, Explore sub-agent |
| **Hooks** | Deterministic control flow tại lifecycle events | Pre-commit linter, post-tool type check |
| **Memory** | Persistent state across sessions | CLAUDE.md, git commits, checkpoint files |

---

## 3. Agent vs Harness — Không mâu thuẫn

| Góc nhìn | Thuật ngữ | Mô tả |
|----------|-----------|-------|
| **Người dùng** | Agentic coding agent | Sản phẩm tổng thể bạn tương tác |
| **Engineer** | Harness | Phần code/infra bao quanh model |
| **Researcher** | Harness engineering | Khoa học nghiên cứu cách tối ưu harness |

```
Amp     = Claude (model) + Amp's harness (skills, Task, handoff, oracle...)
Claude Code = Claude (model) + CC's harness (CLAUDE.md, hooks, permissions...)
Codex CLI   = GPT   (model) + Codex's harness (sandbox, approval, multi-provider...)
Cursor      = Composer 2 (model) + Cursor's harness (indexing, tab predict, inline diff...)
```

> **"Harness design is key to performance at the frontier of agentic coding."**
> — Anthropic

---

## 4. Prompt Engineering → Context Engineering → Harness Engineering

### Timeline

```
2022─────────2023─────────2024─────────2025─────────2026
                                         │             │
Prompt Eng ──────────────────────────────►│             │
  "think step by step"                   │             │
  few-shot, CoT                          │             │
  ⚠️ hiệu quả giảm dần                 │             │
                                         │             │
                    Context Eng ─────────►│─────────────►
                      RAG, vector DB     Karpathy      │
                      memory, tools      định nghĩa    │
                                         │             │
                                         │ Harness Eng ►
                                         │ Hashimoto    
                                         │ đặt tên     
                                         │ (Feb 2026)  
```

### So sánh

| | Prompt Eng. | Context Eng. | Harness Eng. |
|---|---|---|---|
| **Câu hỏi** | "Hỏi gì?" | "Model cần biết gì?" | "System vận hành ra sao?" |
| **Scope** | 1 prompt | Context window | Toàn bộ runtime |
| **Tĩnh/Động** | Tĩnh | Động | Động + structured |
| **Memory** | ❌ | ✅ | ✅ + persistent |
| **Tools** | ❌ | ✅ defs | ✅ + permissions + routing |
| **Safety** | ❌ | ❌ | ✅ guards, type-check, hooks |
| **Multi-agent** | ❌ | ❌ | ✅ orchestration |
| **Ví dụ** | ChatGPT web | RAG app | Amp, Claude Code, Cursor |

### Quan hệ lồng nhau

```
Prompt Engineering ⊂ Context Engineering ⊂ Harness Engineering
```

> **"A harness decides WHEN context gets loaded, WHICH tools are available, WHICH actions are allowed, HOW failures get handled, and WHAT happens before anything gets called 'done'."**
> — Louis Bouchard

---

## 5. Tại sao harness quan trọng hơn model?

### Bằng chứng từ papers & industry

| Source | Phát hiện |
|--------|-----------|
| **AutoHarness** (Google) | Gemini-2.5-Flash + harness **thắng** Gemini-2.5-Pro và GPT-5.2-High |
| **Meta-Harness** (Stanford) | Thay đổi harness tăng +7.7 điểm, dùng 4x ít tokens hơn |
| **LangChain** | Chỉ đổi harness (không đổi model): từ ngoài Top 30 → Top 5 trên TerminalBench 2.0 |
| **Vercel** | Bỏ 80% tools → accuracy từ 80% lên 100% |
| **Anthropic** | Multi-agent harness (planner + generator + evaluator) tạo full-stack apps tự động multi-hour |
| **Cursor** | Train model **trong** Cursor harness → 73.7 SWE-bench Multilingual |
| **LLM Readiness** | gpt-4.1-mini (nhỏ) + good harness đánh bại gpt-5.2 (lớn) về readiness score |

> **"The model isn't the bottleneck. The harness is."**
> — Solo Swift Crafter

---

## 6. Các failure modes khi thiếu harness tốt

| Failure | Mô tả | Harness giải quyết bằng |
|---------|--------|------------------------|
| **Illegal actions** | 78% thua của Gemini = nước đi phạm quy | Action verification (AutoHarness) |
| **Context rot** | Model mất focus khi context quá dài | Compaction, context resets, progressive disclosure |
| **Context anxiety** | Model vội kết thúc sớm khi gần limit | Context resets giữa sessions (Anthropic) |
| **Assertion bypass** | LLM sửa assertion thay vì sửa bug | Runtime debugger + structural tests (llvm-autofix) |
| **Information leakage** | Agent đọc secret rồi gửi đi | Type-system safety harness (Scala 3) |
| **Harness debt** | Harness phình to, tự nó có bugs | Iterative simplification — "find simplest solution" (Anthropic) |
| **Tool overload** | Quá nhiều MCP tools = mất hiệu quả | Tool search, progressive disclosure, instruction budget |
| **Drift over time** | Code quality degradation qua nhiều sessions | Garbage collection agents, structural linters (OpenAI) |

---

## 7. Anthropic's harness architecture (state of the art)

Từ blog post [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) (Mar 2026):

### 3-agent architecture

```
User prompt (1-4 câu)
        │
        ▼
┌──────────────┐
│   PLANNER    │  Expand prompt → full product spec
│              │  Ambitious scope, high-level design
└──────┬───────┘
       │
       ▼
┌──────────────┐     ┌──────────────┐
│  GENERATOR   │◄───►│  EVALUATOR   │
│              │     │              │
│  Build code  │     │  QA via      │
│  sprint by   │     │  Playwright  │
│  sprint      │     │  Click-test  │
│              │     │  Grade vs    │
│              │     │  criteria    │
└──────────────┘     └──────────────┘
    ▲                      │
    └──────────────────────┘
         Feedback loop
         (sprint fails → retry with critique)
```

### Key design principles (Anthropic)

1. **"Find the simplest solution possible, and only increase complexity when needed."**
2. **Every harness component encodes an assumption about what the model can't do** — stress-test those assumptions as models improve
3. **Context resets > compaction** for models with context anxiety
4. **Separate generator from evaluator** — tuning a standalone evaluator to be skeptical is far more tractable than making a generator critical of its own work
5. **Sprint contracts** — generator and evaluator agree on "what done looks like" before any code is written

---

## 8. OpenAI's harness engineering (1M LOC, 0 manual code)

Từ [OpenAI blog](https://openai.com/index/harness-engineering/) (Feb 2026):

### 3 pillars

| Pillar | Mô tả |
|--------|--------|
| **Context engineering** | Knowledge base liên tục cập nhật + dynamic context (observability, browser) |
| **Architectural constraints** | Custom linters + structural tests (deterministic) + LLM-based agents (probabilistic) |
| **"Garbage collection"** | Agents chạy định kỳ tìm inconsistencies trong docs, violations trong architecture |

### Core principle

> *"When the agent struggles, we treat it as a signal: identify what is missing — tools, guardrails, documentation — and feed it back into the repository, always by having Codex itself write the fix."*

---

## 9. Martin Fowler's analysis

Từ [martinfowler.com/articles/exploring-gen-ai/harness-engineering.html](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) (Feb 2026):

### Predictions

1. **Harnesses = future service templates** — teams pick from a set of harnesses for common app topologies, then customize over time
2. **Runtime phải bị constrain** để tăng AI autonomy — bỏ "generate anything" flexibility, thay bằng specific patterns + enforced boundaries
3. **Convergence on fewer tech stacks** — chọn stack dựa trên "AI-friendliness" và có good harnesses available
4. **Two worlds**: pre-AI apps (khó retrofit harness) vs post-AI apps (built with harness from day 1)

### Reflection

> *"That this team worked on their harness for 5 months shows this isn't something you can jump into for quick results."*

---

## 10. Best practices tổng hợp

### Từ HumanLayer ("Skill Issue" blog)

1. **Too many tools = bad** — mỗi tool description chiếm instruction budget. Tắt MCP servers không đang dùng
2. **Skills cho progressive disclosure** — đừng nhồi mọi instruction vào system prompt
3. **Sub-agents cho context control** — encapsulate work, parent chỉ thấy prompt + final result
4. **Hooks cho deterministic control flow** — pre-commit linter, post-tool type check
5. **Bias towards shipping** — chỉ tối ưu harness khi nó thực sự giúp ship code nhanh hơn

### Từ Anthropic

6. **Iteratively simplify** — mỗi component là assumption về model limitation, stress-test thường xuyên
7. **File-based communication** giữa agents — agent A viết file, agent B đọc và phản hồi
8. **Sprint contracts** — agree on "done" criteria trước khi code
9. **Evaluator phải skeptical** — prompt evaluator để it be critical, not generous

### Từ OpenAI

10. **Treat agent struggles as signals** — thiếu gì thì bổ sung vào harness, bằng chính agent
11. **Garbage collection agents** — chạy định kỳ dọn dẹp inconsistencies
12. **Architectural rigidity** — enforce module boundaries, stable data structures

---

## 11. Research landscape — 8 Core Harness Papers

| # | Paper | Key contribution |
|---|-------|-----------------|
| 1 | **Meta-Harness** (Stanford) | AI tự tìm kiếm harness tối ưu qua outer-loop code search |
| 2 | **NLAHs** (Tsinghua) | Biểu diễn harness bằng natural language thay vì code |
| 3 | **LLM Readiness Harness** | CI/CD quality gates + readiness scores cho LLM deployment |
| 4 | **AutoHarness** (Google) | LLM tự sinh code harness để chặn illegal actions |
| 5 | **llvm-autofix** | Domain-specific harness cho compiler bug fixing |
| 6 | **Safety Harness** (EPFL) | Type-system safety qua Scala 3 capture checking |
| 7 | **VeRO** | Evaluation harness để agent tối ưu agent khác |
| 8 | **NeuroSkill** | BCI-integrated harness, proactive based on brain signals |

### 5 themes xuyên suốt từ research

| Theme | Insight |
|-------|---------|
| **Harness ≠ Prompt** | Bao gồm context mgmt, tool orchestration, memory, validation |
| **Small model + good harness > large model** | Flash+Harness thắng Pro/GPT-5.2 |
| **Code > Text cho harness** | Code-based harness mạnh hơn text-based |
| **Observability & versioning** | Traces, CI gates, Git versioning là thiết yếu |
| **Safety qua structure** | Type system / action validation > model alignment |

---

## 12. Tương lai của harness engineering

### Từ Anthropic (2026 Agentic Coding Trends Report)

- Single agents → **coordinated agent teams**
- Minutes tasks → **multi-hour autonomous sessions**
- Engineers chuyển từ "write code" → **"orchestrate agents that write code"**

### Từ Martin Fowler

- Harnesses trở thành **service templates** chuẩn hóa
- **Fewer tech stacks**, chọn theo AI-friendliness
- Pre-AI vs post-AI codebases — 2 thế giới khác nhau

### Từ Louis Bouchard

> *"The future is probably less 'one genius model does everything' and more 'models operating inside well-engineered environments that make them usable.'"*

### Từ Research (Meta-Harness, AutoHarness, NLAHs)

- AI sẽ **tự viết harness** cho chính nó
- Harness có thể được biểu diễn bằng **natural language** thay vì code
- **Automated harness optimization** sẽ thay thế manual tuning

---

## Nguồn tham khảo

- [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [Anthropic: 2026 Agentic Coding Trends Report](https://resources.anthropic.com/hubfs/2026%20Agentic%20Coding%20Trends%20Report.pdf)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [Martin Fowler: Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)
- [HumanLayer: Skill Issue — Harness Engineering for Coding Agents](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)
- [Louis Bouchard: Harness Engineering — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/)
- [Mitchell Hashimoto: My AI adoption journey](https://mitchellh.com/writing/my-ai-adoption-journey)
- [Cordero Core: The Rise of Harness Engineering](https://medium.com/@cdcore/the-rise-of-harness-engineering-your-agent-isnt-broken-your-harness-is-8835ad7394ff)
- [LangChain: The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)
- [Neo4j: Context Engineering vs Prompt Engineering](https://neo4j.com/blog/agentic-ai/context-engineering-vs-prompt-engineering/)
- [Cursor: Composer 2 Technical Report](https://arxiv.org/abs/2603.24477)
- 8 Core Harness Papers — xem file `harness-papers-summary.md`
