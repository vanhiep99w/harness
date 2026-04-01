# Harness Engineering as Discipline — Từ Prompt Engineer đến Harness Engineer

> **Phase 8.2** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Meta** — "Hiểu bức tranh lớn"
>
> Nguồn: Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), LLM Readiness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), DIG [arxiv:2603.00309](https://arxiv.org/abs/2603.00309), [Anthropic — Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps), [OpenAI — Harness engineering](https://openai.com/index/harness-engineering/), [Martin Fowler — Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html), [HumanLayer — Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents), [LangChain — The Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/), [Mitchell Hashimoto — My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey), [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/)

---

## Mục lục

1. [Tại sao Phase 8.2?](#1-tại-sao-phase-82)
2. [Từ Prompt Engineer đến Harness Engineer](#2-từ-prompt-engineer-đến-harness-engineer)
3. [Skill Set của Harness Engineer](#3-skill-set-của-harness-engineer)
4. [Harness Design Patterns — Catalog](#4-harness-design-patterns--catalog)
5. [Harness Anti-Patterns — Catalog](#5-harness-anti-patterns--catalog)
6. [Harness Engineering Workflow](#6-harness-engineering-workflow)
7. [Đo lường chất lượng Harness](#7-đo-lường-chất-lượng-harness)
8. [Nguồn tham khảo](#8-nguồn-tham-khảo)

---

## 1. Tại sao Phase 8.2?

### Prerequisite chain

```
Phase 1-7:   Xây dựng TẤT CẢ các components của harness
Phase 8.1:   Phân biệt được Harness vs Scaffold vs Framework vs SDK
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 8.2:   Harness Engineering as Discipline
             → Nhìn nhận harness engineering như MỘT NGÀNH KỸ THUẬT
               với quy trình, patterns, anti-patterns, skill set riêng
```

### Từ technique đến discipline

Suốt Phase 1-7, bạn học từng kỹ thuật cụ thể: system prompt, context management, tools, hooks, skills, multi-agent, safety, observability, self-improvement. Phase 8.1 giúp phân loại các abstraction levels.

Phase 8.2 là bước chuyển quan trọng: **nhìn nhận harness engineering không chỉ là tập hợp kỹ thuật, mà là một discipline — một ngành kỹ thuật có phương pháp luận, design patterns, anti-patterns, và career path riêng**.

> Martin Fowler: *"That this team worked on their harness for 5 months shows this isn't something you can jump into for quick results."*
> — [martinfowler.com](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html)

---

## 2. Từ Prompt Engineer đến Harness Engineer

### Timeline tiến hóa

```
2022          2023          2024          2025          2026
  │             │             │             │             │
  ▼             ▼             ▼             ▼             ▼
Prompt Eng ──────────────────────────────────────────────►
              "think step    few-shot      ⚠️ hiệu quả
               by step"      CoT            giảm dần

                    Context Eng ─────────────────────────►
                      RAG         Karpathy    LangChain
                      Vector DB   định nghĩa  framework

                                        Harness Eng ────►
                                          Hashimoto   Meta-Harness
                                          đặt tên     AutoHarness
                                          (Feb 2026)  NLAHs
```

### 3 paradigm lồng nhau

```
Prompt Engineering ⊂ Context Engineering ⊂ Harness Engineering
```

| Paradigm | Câu hỏi cốt lõi | Phép ẩn dụ | Scope |
|----------|------------------|------------|-------|
| **Prompt Engineering** | "Hỏi gì?" | Cách hỏi bác sĩ | 1 prompt |
| **Context Engineering** | "Model cần biết gì?" | Mang đúng hồ sơ bệnh án | Context window |
| **Harness Engineering** | "System vận hành ra sao?" | Xây cả bệnh viện | Toàn bộ runtime |

### Tại sao Prompt Engineering không còn đủ?

```
PROMPT ENGINEERING (2022-2024):
  Hiệu quả cho:
    ✅ Summarization, translation, text generation
    ✅ Single-turn tasks, prototype nhanh
  Giới hạn:
    ❌ Tĩnh — cùng prompt cho mọi trường hợp
    ❌ Không có memory — model quên sau mỗi turn
    ❌ Không có tools — model chỉ sinh text
    ❌ Không kiểm soát runtime behavior
    ⚠️ "Think step by step" GIẢM hiệu quả reasoning models
    ⚠️ Prompt > 3000 tokens → performance giảm
```

### Tại sao Context Engineering không còn đủ?

```
CONTEXT ENGINEERING (2024-2025):
  Giải quyết được:
    ✅ RAG, vector search, knowledge graphs
    ✅ Memory (short-term + long-term)
    ✅ Tool definitions cho function calling
    ✅ Task state, compression
  Giới hạn:
    ❌ Context lớn hơn ≠ tốt hơn (context rot)
    ❌ Không kiểm soát runtime behavior (retry, error handling)
    ❌ Không có safety guardrails
    ❌ Không quản lý control flow giữa các bước
    ❌ Không có multi-agent orchestration
```

### Harness Engineering — Paradigm đầy đủ

> Louis Bouchard: *"Context engineering might make sure the model sees the right database schema. Harness engineering is the reason it still has to **run the linter, pass the tests, respect permissions, and save progress** so it doesn't forget the objective three turns later."*

```
HARNESS ENGINEERING (2026→):
  Bao gồm Context Engineering + thêm:
    ✅ Control flow — ReAct loop, multi-agent, hooks, skills
    ✅ Tool orchestration — permissions, routing, sandboxing
    ✅ Validation & guards — linters, tests, type checking
    ✅ Error handling — retries, fallbacks, circuit breakers
    ✅ Observability — logging, tracing, metrics (OTel)
    ✅ State management — checkpoints, git commits
    ✅ CI/CD gates — automated quality checks
    ✅ Safety boundaries — what agent CANNOT do
```

### Vai trò mới: Harness Engineer

```
TRƯỚC (2022-2025):
  Role: "Prompt Engineer" hoặc "AI Engineer"
  Kỹ năng chính: viết prompt tốt, hiểu RAG, biết fine-tune
  Output: prompt templates, RAG pipelines

SAU (2026→):
  Role: "Harness Engineer"
  Kỹ năng chính: software systems + AI understanding
  Output: production-grade harness systems

  Sự chuyển đổi:
    "Write code" → "Orchestrate agents that write code"
    — Anthropic, 2026 Agentic Coding Trends Report
```

> Mitchell Hashimoto: *"Every time the agent makes a mistake, don't just hope it does better next time. **Engineer the environment so it can't make that specific mistake the same way again.**"*

---

## 3. Skill Set của Harness Engineer

### Core competency model

```
┌──────────────────────────────────────────────────────────────┐
│              HARNESS ENGINEER COMPETENCIES                    │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 1. SOFTWARE ENGINEERING FUNDAMENTALS                   │  │
│  │    • Systems design, distributed systems               │  │
│  │    • Testing (unit, integration, behavioral, regression)│  │
│  │    • CI/CD, version control (Git)                      │  │
│  │    • Observability (OpenTelemetry, logging, tracing)   │  │
│  │    • Security best practices                           │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 2. AI / LLM UNDERSTANDING                              │  │
│  │    • How LLMs reason (and fail to reason)              │  │
│  │    • Context windows, token economics                  │  │
│  │    • Tool calling, function calling protocols          │  │
│  │    • Prompt engineering (subset of harness eng.)       │  │
│  │    • Evaluation methods & benchmarks                   │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 3. HARNESS-SPECIFIC SKILLS                              │  │
│  │    • Context engineering (RAG, memory, compression)    │  │
│  │    • Control flow design (ReAct, multi-agent, hooks)   │  │
│  │    • Tool budget optimization & progressive disclosure │  │
│  │    • Safety & validation (type-system, policy gates)   │  │
│  │    • Harness-as-Code (version, test, simplify)         │  │
│  │    • Self-improvement loops (procedural memory)        │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                              │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ 4. META SKILLS                                          │  │
│  │    • Assumption auditing (model capabilities evolve)   │  │
│  │    • Iterative simplification (less is more)           │  │
│  │    • Cross-domain pattern recognition                  │  │
│  │    • Research literacy (reading arxiv papers)          │  │
│  └────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

### Software Engineering Fundamentals

Harness engineering yêu cầu nền tảng software engineering vững chắc:

```
SYSTEMS DESIGN:
  • Thiết kế distributed systems (agents = distributed actors)
  • State management patterns (checkpoint, resume, idempotency)
  • Error handling strategies (retry, fallback, circuit breaker)
  • Resource management (token budgets, compute costs)

TESTING:
  • Unit tests cho hooks (deterministic components)
  • Behavioral tests cho agent compliance (AGENTS.md)
  • Regression tests cho harness performance
  • A/B testing cho harness changes
  → Xem Phase 7.3: Harness Testing

VERSION CONTROL:
  • Git workflows cho harness artifacts
  • Commit conventions, branch strategies
  • Dependency pinning (pyproject.toml, uv.lock)
  → Xem Phase 7.3: Harness-as-Code

OBSERVABILITY:
  • OpenTelemetry spans cho routing → retrieval → generation
  • Token consumption monitoring
  • Latency tracking (p50, p95)
  • Cost tracking per request/session
  → Xem Phase 6.1: Logging & Tracing
```

### AI / LLM Understanding

```
HOW LLMs REASON (AND FAIL):
  • Context rot — model mất focus khi context quá dài
  • Context anxiety — model vội kết thúc khi gần limit
  • Hallucination patterns — khi nào LLM bịa đặt
  • Illegal actions — 78% thua = hành động phạm quy (AutoHarness)
  • Assertion bypass — LLM sửa test thay vì sửa bug (llvm-autofix)

TOKEN ECONOMICS:
  • Mỗi tool definition ~200 tokens overhead
  • 20+ tools = accuracy degradation
  • Lost in the Middle — information ở giữa context bị bỏ qua
  • Instruction budget — nhồi quá nhiều = agent kém đi
  → Xem Phase 3.3: Tool Budget & Optimization

EVALUATION:
  • Readiness scores — multi-dimensional scoring
  • SWE-bench, TerminalBench — benchmark harnesses
  • RAGAS metrics — faithfulness, relevancy, precision, recall
  • LLM-as-judge — agent đánh giá agent
  → Xem Phase 6.2: Evaluation & Metrics
```

### Harness-Specific Skills

```
Mỗi skill tương ứng 1+ phases đã học:

CONTEXT ENGINEERING:
  Phase 1: System Prompt, Context Window, Progressive Disclosure
  Phase 2: Memory, RAG, State Management

CONTROL FLOW DESIGN:
  Phase 4: Agent Loop, Hooks, Skills, Multi-Agent Orchestration

TOOL SYSTEM:
  Phase 3: Tool System, MCP, Tool Budget & Optimization

SAFETY & VALIDATION:
  Phase 5: Permissions, Action Verification, Structural Safety,
           Generator-Evaluator Pattern

HARNESS-AS-CODE:
  Phase 7: Long-Running Sessions, Self-Improvement, Harness-as-Code
```

### Meta Skills — Kỹ năng khác biệt của Harness Engineer

```
ASSUMPTION AUDITING:
  > Anthropic: "Every harness component encodes an assumption about
    what the model can't do."
  → Stress-test assumptions khi model improve
  → Regularly audit: component X vẫn cần thiết không?
  → Evidence-based removal (A/B test, 50 tasks)
  → Xem Phase 7.3: Iterative Simplification

ITERATIVE SIMPLIFICATION:
  > Anthropic: "Find the simplest solution possible, and only
    increase complexity when needed."
  → Harness càng đơn giản → càng dễ maintain, debug, evolve
  → Complexity budget: AGENTS.md < 300 dòng, hooks < 10
  → Garbage collection agents dọn harness inconsistencies (OpenAI)

CROSS-DOMAIN PATTERN RECOGNITION:
  > GEMS [arxiv:2603.28088]: "Small model + agent harness > large model
    generalizes beyond coding." 
  → Harness patterns (progressive disclosure, hierarchical memory,
    skills) áp dụng được cho multimodal, không chỉ coding
  → Cùng design patterns, nhưng domain-specific tools khác nhau

RESEARCH LITERACY:
  → Đọc và tổng hợp arxiv papers liên quan
  → Nhận diện trends, validate claims bằng evidence
  → Chuyển research insights thành engineering practice
```

### So sánh Prompt Engineer vs Harness Engineer

| Dimension | Prompt Engineer | Harness Engineer |
|-----------|:--------------:|:----------------:|
| **Focus chính** | Viết prompt tốt | Thiết kế toàn bộ system |
| **Scope** | 1 prompt, 1 interaction | Toàn bộ lifecycle |
| **Output** | Prompt templates | Production harness systems |
| **Testing** | Manual evaluation | Unit + behavioral + regression tests |
| **Safety** | Prompt injection defense | Type-system, policy gates, sandboxing |
| **Observability** | "Xem output có đúng không" | OTel spans, metrics, CI gates |
| **Maintenance** | Sửa prompt khi fail | Version control, A/B test, simplification |
| **Multi-agent** | Không | Orchestration, handoff, DIG observability |
| **Career depth** | 2-3 tháng học | 5+ tháng chỉ cho 1 harness (Fowler) |

---

## 4. Harness Design Patterns — Catalog

### Pattern giải quyết vấn đề gì?

Harness design patterns là **các giải pháp đã được chứng minh** cho các vấn đề phổ biến trong thiết kế harness. Catalog này tổng hợp patterns từ 12 core papers, Anthropic, OpenAI, LangChain, và industry practices.

### Pattern 1: Progressive Disclosure

```
VẤN ĐỀ:
  Nhồi quá nhiều instructions/tools vào context
  → Instruction budget overflow → agent performance giảm

GIẢI PHÁP:
  Chỉ load thông tin cần thiết cho bước hiện tại.
  "Short map upfront, deeper sources pulled on demand."

5 SUB-PATTERNS (từ Phase 3.3):
  ┌─────────────┬──────────────────────────────────────────────┐
  │ Two-Stage   │ Giai đoạn 1: mô tả ngắn → Giai đoạn 2:     │
  │             │ load chi tiết khi triggered                  │
  ├─────────────┼──────────────────────────────────────────────┤
  │ Strata      │ Layered AGENTS.md: root → subdir → file     │
  ├─────────────┼──────────────────────────────────────────────┤
  │ Gram        │ Mỗi tool chỉ có tên + 1-line description    │
  │             │ → full schema load khi cần                   │
  ├─────────────┼──────────────────────────────────────────────┤
  │ Tree        │ Hierarchical namespace, agent navigate       │
  │             │ tree để tìm tools                            │
  ├─────────────┼──────────────────────────────────────────────┤
  │ Skills      │ SKILL.md: chỉ load tên/trigger mặc định     │
  │             │ → full instructions khi skill activated      │
  └─────────────┴──────────────────────────────────────────────┘

BẰNG CHỨNG:
  • MCP tool search: 85% token reduction (Phase 3.2)
  • GEMS Agent Skill: 6B > Nano Banana 2 SOTA (Phase 4.3)
  • Tool context switching: 96% input reduction (Phase 3.3)
```

### Pattern 2: Generator-Evaluator Loop

```
VẤN ĐỀ:
  Agent tự đánh giá work → thiên lệch → chất lượng thấp

GIẢI PHÁP:
  Tách generator (tạo) và evaluator (đánh giá) thành 2 agents riêng.
  Evaluator phê bình → generator retry → loop cho đến khi pass.

  ┌──────────┐     ┌──────────┐
  │ GENERATOR│◄───►│ EVALUATOR│
  │ Build    │     │ QA via   │
  │ code     │     │ Playwright│
  │ sprint   │     │ Grade vs │
  │ by sprint│     │ criteria │
  └──────────┘     └──────────┘

NGUYÊN TẮC:
  > Anthropic: "Tuning a standalone evaluator to be skeptical
    is far more tractable than making a generator critical
    of its own work."

BẰNG CHỨNG:
  • Anthropic 3-agent architecture: multi-hour autonomous sessions
  • VeRO: agent tối ưu agent khác, +8% lift (Phase 6.2)
  → Xem Phase 5.4: Generator-Evaluator Pattern
```

### Pattern 3: Sprint Contract

```
VẤN ĐỀ:
  Long-running tasks → agent mất focus, scope creep,
  quên objective giữa chừng

GIẢI PHÁP:
  Chia work thành sprints nhỏ. Generator và evaluator
  agree on "what done looks like" TRƯỚC khi code.

  Sprint gồm:
    1. Scope: chính xác những gì cần làm
    2. Definition of Done (DoD): criteria pass/fail
    3. Context reset giữa các sprints

BẰNG CHỨNG:
  • Anthropic: sprint-based decomposition cho multi-hour sessions
  → Xem Phase 6.3: State Management (Sprint contracts)
  → Xem Phase 7.1: Long-Running Sessions
```

### Pattern 4: Context Reset

```
VẤN ĐỀ:
  Context rot — model mất focus khi context quá dài
  Context anxiety — model vội kết thúc khi gần limit

GIẢI PHÁP:
  Xóa sạch context, handoff state qua FILE thay vì giữ trong context.
  "Context resets > compaction" cho models có context anxiety.

  ┌─────────────────────────────────────────────────┐
  │ Sprint N kết thúc                                │
  │   → Agent ghi state ra file (progress, artifacts)│
  │   → Context RESET (xóa sạch)                    │
  │   → Sprint N+1 bắt đầu: đọc file, tiếp tục    │
  └─────────────────────────────────────────────────┘

BẰNG CHỨNG:
  • Anthropic: context resets > compaction for long-running agents
  → Xem Phase 1.2: Context Window Management
```

### Pattern 5: Rejection Sampling Loop

```
VẤN ĐỀ:
  Agent thực hiện hành động phạm quy / invalid
  (78% thua của Gemini = illegal moves — AutoHarness)

GIẢI PHÁP:
  Agent đề xuất action → code harness kiểm tra tính hợp lệ
  → reject nếu invalid → feedback → agent thử lại.

  ┌──────────┐     ┌──────────┐
  │ AGENT    │────►│ VERIFIER │
  │ Propose  │     │ is_legal │
  │ action   │◄────│ action() │
  │          │ NO  │          │
  └──────────┘     └──────────┘

BẰNG CHỨNG:
  • AutoHarness: Flash + harness thắng Pro, 100% legal moves
  • Harness-as-Policy: reward 0.870 > GPT-5.2-High (0.844)
  → Xem Phase 4.1: Agent Loop (Rejection Sampling Loop)
```

### Pattern 6: Hierarchical Memory

```
VẤN ĐỀ:
  Raw reasoning traces quá dài → overwhelm context
  Nhưng cần giữ lại experiences cho future reference

GIẢI PHÁP:
  3-layer memory architecture:
    Working Memory: context window hiện tại
    Recall Memory: retrievable experiences (compressed)
    Archival Memory: full raw data (ít truy cập)
  
  Compressed "Experiences" > full raw thoughts
  (GEMS: +2.5 điểm khi dùng compressed experiences)

BẰNG CHỨNG:
  • GEMS: hierarchical compression outperforms raw traces
  • Meta-Harness: raw execution traces > LLM summaries
  → Xem Phase 2.1: Memory (Hierarchical Memory Architecture)
```

### Pattern 7: Deterministic Hook Injection

```
VẤN ĐỀ:
  Probabilistic model có thể ignore instructions
  → cần GUARANTEED execution cho critical validations

GIẢI PHÁP:
  Hooks = deterministic code chạy tại lifecycle events.
  Không phụ thuộc model compliance. Exit code 2 = block + feedback.

  4 HOOK TYPES:
    Pre-tool:  validate/block trước khi tool chạy
    Post-tool: format/log sau khi tool chạy  
    Pre-commit: quality gate trước commit
    Stop:       notify khi agent dừng

BẰNG CHỨNG:
  • Claude Code hooks: settings.json config, exit codes
  • NLAHs contracts: hooks enforcement cho validation gates
  • Safety Harness: compile-time verification (Scala 3)
  → Xem Phase 4.2: Hooks
```

### Pattern 8: Sub-Agent Context Encapsulation

```
VẤN ĐỀ:
  Context pollution — thông tin từ sub-task A
  nhiễm bẩn context của sub-task B

GIẢI PHÁP:
  Sub-agent = encapsulated execution.
  Parent chỉ thấy: prompt → final result.
  Sub-agent context hoàn toàn isolated.

  3 LỢI ÍCH:
    Context isolation: không bleed giữa tasks
    Noise isolation: intermediate steps ẩn
    Failure isolation: sub-agent fail ≠ parent fail

BẰNG CHỨNG:
  • Anthropic 3-agent: Planner → Generator ↔ Evaluator
  • Synergy Cortex: session-native orchestration
  → Xem Phase 4.4: Multi-Agent Orchestration
```

### Pattern 9: Harness Self-Optimization (Outer Loop)

```
VẤN ĐỀ:
  Manual harness tuning chậm, tốn thời gian, khó scale

GIẢI PHÁP:
  Agent (optimizer) tự tìm kiếm harness tốt hơn
  qua outer-loop code search. Access source code + traces
  + scores của mọi candidate trước đó.

  ┌──────────────────────────────────────────────┐
  │ Meta-Harness Search Loop:                     │
  │   1. Agent đọc filesystem (code, traces, scores)│
  │   2. Đề xuất harness mới (code change)       │
  │   3. Evaluate trên tasks                      │
  │   4. Log kết quả → filesystem                 │
  │   5. Lặp lại                                  │
  └──────────────────────────────────────────────┘

BẰNG CHỨNG:
  • Meta-Harness: +7.7 điểm, 4x ít tokens
  • AutoHarness: LLM tự sinh code harness
  → Xem Phase 7.2: Self-Improvement
```

### Pattern 10: Safety Through Structure

```
VẤN ĐỀ:
  Model alignment không đủ — agent vẫn leak data,
  bypass assertions, execute unsafe actions

GIẢI PHÁP:
  Chuyển gánh nặng bảo mật từ model → cấu trúc:
    • Type system tracking (Scala 3 capabilities)
    • Permission tiers (read/write/execute)
    • Policy gates (hard constraints, vi phạm = reject)
    • Compile-time verification thay vì runtime checking

NGUYÊN TẮC:
  > Safety Harness [arxiv:2603.00991]: "Compiler là chốt chặn
    cuối cùng, bất kể model bị jailbreak hay hallucinate."

BẰNG CHỨNG:
  • Safety Harness: 100% chặn exfiltration
  • AutoHarness: learned is_legal_action()
  → Xem Phase 5: Safety & Validation
```

### Tổng hợp Design Patterns

| # | Pattern | Vấn đề giải quyết | Phase liên quan |
|---|---------|-------------------|-----------------|
| 1 | Progressive Disclosure | Context/instruction overload | 1.3, 3.3, 4.3 |
| 2 | Generator-Evaluator Loop | Self-evaluation bias | 5.4 |
| 3 | Sprint Contract | Scope creep, focus loss | 6.3, 7.1 |
| 4 | Context Reset | Context rot, context anxiety | 1.2 |
| 5 | Rejection Sampling | Illegal/invalid actions | 4.1 |
| 6 | Hierarchical Memory | Raw traces overwhelm context | 2.1 |
| 7 | Deterministic Hook Injection | Model ignoring instructions | 4.2 |
| 8 | Sub-Agent Encapsulation | Context pollution | 4.4 |
| 9 | Harness Self-Optimization | Manual tuning doesn't scale | 7.2 |
| 10 | Safety Through Structure | Model alignment insufficient | 5.1, 5.2, 5.3 |

---

## 5. Harness Anti-Patterns — Catalog

### Anti-pattern 1: Framework = Harness

```
❌ "Cài LangChain xong, harness của tôi đã done"

DẤU HIỆU:
  • Không có explicit system prompt / AGENTS.md
  • Không có hook nào (validation, safety)
  • Expose tất cả tools mà framework tích hợp (50+ tools)
  • Không có permission tiers
  • Không có CI/CD testing cho agent behavior

HẬU QUẢ:
  • Agent gọi bất kỳ tool nào → accuracy degradation
  • Không có validation gate → unsafe actions
  • Không biết tại sao agent fail → cannot improve

✅ SỬA:
  Framework ≠ Harness. Framework là công cụ BUILD harness.
  Phải tự define: tool budget, permissions, hooks, system prompt,
  safety guardrails, CI/CD gates.
  → Xem Phase 8.1: Harness vs Framework
```

### Anti-pattern 2: Tool Explosion

```
❌ "Cung cấp tất cả tools cho agent, để nó tự chọn"

DẤU HIỆU:
  • Tools list > 20 items
  • MCP servers mở hết, kể cả không liên quan
  • Agent thường bỏ qua nhiều tool
  • Token usage cao bất thường

HẬU QUẢ:
  • Instruction budget bị ăn hết bởi tool definitions
  • Lost in the Middle — model bỏ qua tools ở giữa
  • Accuracy giảm với mỗi tool thêm vào
  • Vercel: bỏ 80% tools → accuracy 80% → 100%

✅ SỬA:
  Tool budget: ≤ 10-15 tools loaded tại bất kỳ thời điểm nào.
  Progressive disclosure: load tools on-demand.
  CLI wrappers thay MCP servers khi có thể.
  → Xem Phase 3.3: Tool Budget & Optimization
```

### Anti-pattern 3: Instruction Stuffing

```
❌ "Thêm mọi rule/instruction vào AGENTS.md"

DẤU HIỆU:
  • AGENTS.md > 500 dòng
  • Nhiều instructions mâu thuẫn nhau
  • Agent bỏ qua instructions quan trọng
  • Không ai đọc hết AGENTS.md

HẬU QUẢ:
  • Instruction budget overflow → agent kém đi
  • Contradictions → agent confused, inconsistent behavior
  • Maintenance nightmare — sợ xóa bất cứ thứ gì

✅ SỬA:
  AGENTS.md < 300 dòng (fit trong 1 read).
  Layered AGENTS.md: root → subdir → file-level.
  Chi tiết đưa vào Skills (load on-demand).
  Audit cycle: review và loại bỏ instructions obsolete.
  → Xem Phase 1.3: Progressive Disclosure
  → Xem Phase 7.3: Iterative Simplification
```

### Anti-pattern 4: Defensive Accumulation (Harness Debt)

```
❌ "Mỗi lần agent fail → thêm component → không bao giờ xóa"

DẤU HIỆU:
  • Harness components tích lũy theo thời gian
  • Assumptions về model limitations không được review
  • Harness tự nó có bugs
  • "Don't touch it — it might break something"

HẬU QUẢ:
  • Harness phình to → chính harness gây bugs
  • Assumption calcification: model improve nhưng harness không simplify
  • Context budget creep: mỗi tuần thêm vài dòng AGENTS.md
  • Interdependency web: hook A → tool B → memory C

✅ SỬA:
  Iterative simplification cycle:
    1. Inventory mọi harness component
    2. Audit assumptions: vẫn đúng?
    3. A/B test: có component vs không có
    4. Remove nếu no regression
  Complexity budget: hooks < 10, tools < 20
  Garbage collection agents (OpenAI)
  → Xem Phase 7.3: Harness Debt
```

### Anti-pattern 5: Monolithic Agent

```
❌ "Một agent duy nhất làm tất cả mọi thứ"

DẤU HIỆU:
  • Agent nhận mọi loại task
  • Context window luôn gần full
  • Khi fail, phải restart toàn bộ
  • Debugging cực khó — không biết bước nào sai

HẬU QUẢ:
  • Context pollution giữa các sub-tasks
  • Single point of failure
  • Không thể scale hoặc parallelize
  • Cannot observe/debug collaboration

✅ SỬA:
  Sub-agent architecture: mỗi agent chuyên 1 role.
  Planner → Generator ↔ Evaluator (Anthropic pattern)
  Context encapsulation: parent chỉ thấy final result.
  DIG observability cho multi-agent (Phase 4.4).
  → Xem Phase 4.4: Multi-Agent Orchestration
```

### Anti-pattern 6: Prompt-Only Optimization

```
❌ "Tối ưu harness = chỉ sửa prompt"

DẤU HIỆU:
  • Mọi thay đổi harness đều là thay đổi system prompt
  • Không có hooks, không có structural changes
  • Agent vẫn giữ nguyên tools, permissions, loop behavior

HẬU QUẢ:
  • Prompt Engineering ≠ Harness Engineering
  • System prompt chiếm tối đa 10-15% hiệu quả harness
  • VeRO: optimizer hiện tại vẫn ưu tiên sửa prompt (>50%)
    hơn thay đổi code structure → sub-optimal

✅ SỬA:
  Harness có 5 layers, không chỉ system prompt:
    Context Engineering + Control Flow + Tools & Permissions
    + Validation & Safety + Observability & CI/CD
  Meta-Harness: outer-loop code search (+7.7 điểm)
  → Xem Phase 8.1: Harness vs Framework
```

### Anti-pattern 7: Ignoring Observability

```
❌ "Agent chạy đúng rồi, không cần logging/tracing"

DẤU HIỆU:
  • Không có execution traces
  • Không theo dõi token consumption, cost
  • Khi agent fail → "tại sao?" → "không biết"
  • Không có baseline metrics để so sánh versions

HẬU QUẢ:
  • Cannot debug failures
  • Cannot detect regressions
  • Cannot measure improvement
  • Cannot justify harness investment to stakeholders

✅ SỬA:
  Full observability stack:
    OTel traces: routing → retrieval → generation
    Token monitoring, cost tracking
    Readiness scores (multi-dimensional)
    CI quality gates cho mọi harness change
  → Xem Phase 6: Observability
```

### Anti-pattern 8: Lock-in vào Framework

```
❌ "Viết harness logic trực tiếp trong framework internals"

DẤU HIỆU:
  • Override LangChain/AutoGen private methods
  • Harness logic phụ thuộc framework version cụ thể
  • Không thể test harness mà không có framework

HẬU QUẢ:
  • Framework update → harness break
  • Không thể migrate sang framework khác khi cần
  • Harness không portable

✅ SỬA:
  Tách harness logic (policy) ra khỏi scaffold (implementation).
  Scaffold = implementation detail, có thể swap.
  Harness = stable, tested, independent of framework version.
  NLAHs approach: harness bằng NL → portable across backends.
  → Xem Phase 8.1: Scaffold vs Framework
```

### Tổng hợp Anti-Patterns

| # | Anti-Pattern | Root Cause | Fix Pattern |
|---|-------------|------------|-------------|
| 1 | Framework = Harness | Confusion of abstraction levels | Understand 4 layers (8.1) |
| 2 | Tool Explosion | "More tools = more capable" | Tool Budget, Progressive Disclosure |
| 3 | Instruction Stuffing | Fear of agent mistakes | Layered AGENTS.md, Skills |
| 4 | Defensive Accumulation | Never removing components | Iterative Simplification cycle |
| 5 | Monolithic Agent | Simplicity bias | Sub-agent architecture |
| 6 | Prompt-Only Optimization | Old paradigm thinking | 5-layer harness model |
| 7 | Ignoring Observability | "If it works, don't measure" | Full OTel + CI gates |
| 8 | Framework Lock-in | Coupling policy to scaffold | Policy/scaffold separation |

---

## 6. Harness Engineering Workflow

### Quy trình phát triển harness

```
┌──────────────────────────────────────────────────────────────┐
│              HARNESS ENGINEERING WORKFLOW                      │
│                                                               │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ 1. ANALYZE: Hiểu domain + task                        │   │
│  │    • Task type: coding, data analysis, multimodal?   │   │
│  │    • Failure modes: illegal actions? context rot?     │   │
│  │    • Success criteria: what does "done" look like?   │   │
│  └──────────────────────────┬────────────────────────────┘   │
│                              ↓                                │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ 2. DESIGN: Chọn patterns phù hợp                     │   │
│  │    • Which harness layers cần?                       │   │
│  │    • Progressive disclosure cho tools/skills?        │   │
│  │    • Multi-agent hay single agent?                   │   │
│  │    • Safety requirements: permission tiers?          │   │
│  └──────────────────────────┬────────────────────────────┘   │
│                              ↓                                │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ 3. IMPLEMENT: Build & iterate                         │   │
│  │    • Start simple, add complexity when NEEDED         │   │
│  │    • Version control everything (harness-as-code)    │   │
│  │    • Write tests for hooks (unit tests)              │   │
│  └──────────────────────────┬────────────────────────────┘   │
│                              ↓                                │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ 4. EVALUATE: Measure & compare                        │   │
│  │    • Readiness scores across scenarios               │   │
│  │    • Regression tests (50+ tasks)                    │   │
│  │    • A/B test harness changes                        │   │
│  └──────────────────────────┬────────────────────────────┘   │
│                              ↓                                │
│  ┌───────────────────────────────────────────────────────┐   │
│  │ 5. MAINTAIN: Simplify & evolve                        │   │
│  │    • Assumption audit cycle                          │   │
│  │    • Garbage collection agents                       │   │
│  │    • Remove obsolete components (Iterative Simpl.)   │   │
│  │    • Adapt to model upgrades                         │   │
│  └───────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

### Nguyên tắc xuyên suốt

```
PRINCIPLE 1: Simplicity First
  > "Find the simplest solution possible, and only increase
    complexity when needed." — Anthropic

PRINCIPLE 2: Evidence-Based
  > Mọi quyết định phải có evidence (A/B test, metrics).
  > "Without versioning + stable execution → results
    not reproducible." — VeRO

PRINCIPLE 3: Model Assumptions Expire
  > "Every harness component encodes an assumption about
    what the model can't do." — Anthropic
  > Model improve → assumptions change → harness simplify

PRINCIPLE 4: Small Model + Good Harness > Large Model
  > AutoHarness (Flash > Pro), GEMS (6B > SOTA),
  > Meta-Harness (+7.7 across models), LLM Readiness (mini > 5.2)

PRINCIPLE 5: Safety Through Structure, Not Alignment
  > Safety Harness (type system) > prompt-based safety
  > Compiler là chốt chặn cuối cùng — EPFL

PRINCIPLE 6: Observability Is Not Optional
  > DIG: multi-agent cần observable collaboration
  > VeRO: không có versioning → không thể optimize
  > LLM Readiness: CI gates phát hiện lỗi metrics bỏ qua
```

---

## 7. Đo lường chất lượng Harness

### Metrics framework

| Dimension | Metric | Nguồn |
|-----------|--------|-------|
| **Task Success** | Pass rate trên task suite (50+ tasks) | VeRO, Meta-Harness |
| **Safety** | % illegal actions blocked | AutoHarness, Safety Harness |
| **Efficiency** | Tokens per task, cost per session | LLM Readiness |
| **Latency** | p50, p95 response time | LLM Readiness |
| **Faithfulness** | Groundedness score | LLM Readiness (RAGAS) |
| **Complexity** | AGENTS.md lines, hooks count, tools count | Anthropic |
| **Maintenance** | Time between harness changes | Harness-as-Code |
| **Portability** | Can swap model/scaffold without regression | NLAHs, VeRO |

### Harness health checklist

```
□ AGENTS.md < 300 dòng
□ Hooks < 10 (cognitive overhead budget)
□ Tools always loaded < 20
□ Skills có `SKILL.md` với frontmatter chuẩn
□ Git version control cho TOÀN BỘ harness artifacts
□ Unit tests cho hooks (deterministic)
□ Behavioral tests cho agent compliance
□ Regression tests trước mỗi harness change
□ CI pipeline cho harness changes (.github/workflows/)
□ ADR (Architecture Decision Records) cho design choices
□ Assumptions audit: review mỗi khi model upgrade
□ No "just in case" components — evidence-based only
```

---

## 8. Nguồn tham khảo

| Nguồn | Contribution |
|-------|-------------|
| [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) | Đặt tên "harness engineering" (Feb 2026); "engineer the environment" philosophy |
| [Anthropic — Harness design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 3-agent architecture; iterative simplification; sprint contracts; assumption auditing |
| [OpenAI — Harness engineering](https://openai.com/index/harness-engineering/) | 1M LOC, 0 manual code; garbage collection agents; treat struggles as signals |
| [Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) | 5-month investment; harnesses as future service templates; convergence on fewer stacks |
| [HumanLayer](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) | `coding agent = AI model + harness`; 6 levers; "too many tools = bad" |
| [LangChain](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Framework layer; Top 30 → Top 5 without model change |
| [Louis Bouchard](https://www.louisbouchard.ai/harness-engineering/) | "Model is engine, context is fuel, harness is the rest of the car" |
| [Karpathy](https://x.com/karpathy) | Context Engineering: "LLM = CPU, context = RAM, bạn = OS" |
| [Meta-Harness — arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Harness definition; outer-loop search; +7.7 điểm across models |
| [NLAHs — arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness formalization; NL scaffold; portable artifacts |
| [AutoHarness — arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | LLM self-synthesized harness; Flash > Pro; harness-as-policy |
| [VeRO — arxiv:2602.22480](https://arxiv.org/abs/2602.22480) | Evaluation harness; versioning infrastructure; observation functions |
| [LLM Readiness — arxiv:2603.27355](https://arxiv.org/abs/2603.27355) | CI/CD quality gates; readiness scores; "model lớn hơn ≠ tốt hơn" |
| [Safety Harness — arxiv:2603.00991](https://arxiv.org/abs/2603.00991) | Type-system safety; compile-time verification; 100% exfiltration blocking |
| [GEMS — arxiv:2603.28088](https://arxiv.org/abs/2603.28088) | Harness patterns generalize beyond coding; 6B > SOTA |
| [Synergy — arxiv:2603.28428](https://arxiv.org/abs/2603.28428) | Agent as persistent social entity; identity + lifelong evolution |
| [DIG — arxiv:2603.00309](https://arxiv.org/abs/2603.00309) | Observable emergent collaboration; graph-based multi-agent observability |
| [Composer 2 — arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Model-harness co-training paradigm; harness = part of model training |
