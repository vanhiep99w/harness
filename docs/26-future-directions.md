# Future Directions — Tương lai của Harness Engineering

> **Phase 8.3** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Meta** — "hiểu bức tranh lớn"
>
> Nguồn: NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991), Martin Fowler, Anthropic, LangChain, Cursor, ClawHub, Skills.sh

---

## Mục lục

1. [Bối cảnh — Harness Engineering đang ở đâu?](#1-bối-cảnh--harness-engineering-đang-ở-đâu)
2. [Natural-Language Harnesses (NLAHs)](#2-natural-language-harnesses-nlahs)
3. [Harness Marketplaces](#3-harness-marketplaces)
4. [Model-Harness Co-Training](#4-model-harness-co-training)
5. [Harness Portability](#5-harness-portability)
6. [Convergence — 4 hướng hội tụ thế nào?](#6-convergence--4-hướng-hội-tụ-thế-nào)
7. [Open Problems — Vấn đề chưa giải quyết](#7-open-problems--vấn-đề-chưa-giải-quyết)
8. [Predictions — Dự đoán 2026-2028](#8-predictions--dự-đoán-2026-2028)
9. [Nguồn tham khảo](#9-nguồn-tham-khảo)

---

## 1. Bối cảnh — Harness Engineering đang ở đâu?

### Hiện trạng (April 2026)

Qua 25 docs trước, chúng ta đã cover toàn bộ **kiến thức nền tảng** của harness engineering:

```
Phase 1-3: Nền tảng + Knowledge + Actions     ← ĐÃ HOÀN THÀNH
Phase 4:   Control Flow (Loop, Hooks, Skills)  ← ĐÃ HOÀN THÀNH
Phase 5:   Safety & Validation                 ← ĐÃ HOÀN THÀNH
Phase 6:   Observability & CI/CD               ← ĐÃ HOÀN THÀNH
Phase 7:   Advanced Patterns                   ← ĐÃ HOÀN THÀNH
Phase 8.1-8.2: Meta (Discipline, Patterns)     ← ĐÃ HOÀN THÀNH
Phase 8.3: Future Directions                   ← BẠN ĐANG Ở ĐÂY
```

### Câu hỏi mở

Harness engineering như discipline đã được định nghĩa rõ. Nhưng 4 câu hỏi lớn vẫn đang mở:

| # | Câu hỏi | Hướng nghiên cứu |
|---|---------|-------------------|
| 1 | Harness **phải viết bằng code** hay có thể dùng **ngôn ngữ tự nhiên**? | NLAHs |
| 2 | Harness **chia sẻ & tái sử dụng** như thế nào ở quy mô lớn? | Harness Marketplaces |
| 3 | Harness nên **tách biệt** hay **đồng training** với model? | Model-Harness Co-Training |
| 4 | Harness viết cho platform A có **chạy được** trên platform B? | Harness Portability |

---

## 2. Natural-Language Harnesses (NLAHs)

### Vấn đề: Harness bị chôn trong code

Hiện tại, harness logic bị **chôn sâu** trong controller code, gắn chặt với framework cụ thể:

```
Harness logic hiện tại:
├── Chôn trong Python/TypeScript code
├── Phụ thuộc framework (LangChain, CrewAI, AutoGen...)
├── Khó inspect — logic trộn lẫn với infrastructure
├── Khó compare — không thể diff harness A vs harness B
├── Khó transfer — viết lại từ đầu khi đổi platform
└── Khó reproduce — cùng intent, khác implementation = khác kết quả
```

> NLAHs (Tsinghua, 2026): "Logic harness bị chôn trong controller code và phụ thuộc framework cụ thể → khó so sánh, tái sử dụng, nghiên cứu."
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

### Giải pháp: Biểu diễn harness bằng ngôn ngữ tự nhiên

NLAHs đề xuất: **externalize** harness logic thành **portable, human-readable, machine-executable artifact**.

```
Code-based harness (truyền thống):
┌─────────────────────────────────────────────┐
│  class MyAgent:                             │
│    def run(self, task):                     │
│      plan = self.planner.plan(task)         │  ← logic chôn trong code
│      for step in plan:                      │
│        result = self.executor.execute(step) │
│        if not self.verifier.verify(result): │
│          self.retry(step)                   │
│      return self.summarize(results)         │
└─────────────────────────────────────────────┘

NLAH (new):
┌─────────────────────────────────────────────┐
│  Contracts:                                 │
│    - Input: task description (string)       │
│    - Output: verified solution              │
│    - Stop: when all tests pass OR 3 retries │
│                                             │
│  Roles:                                     │  ← logic trong NL artifact
│    - Planner: decompose task into sub-goals │
│    - Executor: implement each sub-goal      │
│    - Verifier: check correctness            │
│                                             │
│  Stages:                                    │
│    1. Plan → 2. Execute → 3. Verify         │
│    If verify fails → back to Execute        │
└─────────────────────────────────────────────┘
```

### 5 thành phần của NLAH

| Component | Mô tả | Ví dụ |
|---|---|---|
| **Contracts** | Ràng buộc I/O, quy tắc dừng/retry | "Stop when all tests pass OR after 3 retries" |
| **Roles** | Solver, verifier, debugger với trách nhiệm riêng | "Planner decomposes, Executor implements" |
| **Stage Structure** | Pipeline lập kế hoạch → thực thi → kiểm tra | "Plan → Execute → Verify → Refine" |
| **Adapters & Scripts** | Hook cho tests, linters (deterministic code) | "Run pytest after each code change" |
| **State Semantics** | Dữ liệu persistent xuyên suốt các bước | "Maintain list of completed subtasks" |

### IHR — Intelligent Harness Runtime

NLAH cần một **runtime** để thông dịch và thực thi:

```
┌──────────────────────────────────────────────────┐
│          Intelligent Harness Runtime (IHR)        │
│                                                    │
│  ┌──────────────┐  ┌───────────────┐              │
│  │ In-loop LLM  │  │ Runtime       │              │
│  │ (interpreter │  │ Charter       │              │
│  │  of NL       │  │ (state mgmt, │              │
│  │  harness)    │  │  lifecycle)   │              │
│  └──────────────┘  └───────────────┘              │
│                                                    │
│  ┌──────────────────────────────────────────────┐ │
│  │              Backend                          │ │
│  │  Tools, file system, sandboxing, networking   │ │
│  └──────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

- **In-loop LLM**: "thông dịch viên" — đọc NL harness, quyết định action tiếp theo
- **Runtime Charter**: quản lý state & lifecycle, enforce contracts
- **Backend**: tools, file I/O, sandboxing — phần deterministic

### Kết quả

```
OSWorld benchmark:
  Code-based harness: 30.4% success rate
  NLAH harness:       47.2% success rate  (+55% relative improvement)

Key finding:
  - Cấu trúc (contracts, roles, stages) > câu chữ (prompt wording)
  - Hiệu suất phụ thuộc vào ranh giới trách nhiệm và durable state
  - Token usage tăng 10-15x (trade-off: accuracy vs cost)
```

### Tranh luận: Code vs NL cho harness

| Góc nhìn | Code-based | NL-based (NLAH) |
|---|---|---|
| **Expressiveness** | Turing-complete | Giới hạn bởi LLM interpretation |
| **Determinism** | ✅ Deterministic | ⚠️ Probabilistic (LLM interprets) |
| **Debuggability** | Breakpoints, traces | Human-readable nhưng khó step-through |
| **Portability** | ❌ Framework-locked | ✅ Platform-agnostic artifact |
| **Editability** | Cần engineer | Domain expert có thể edit |
| **Safety** | Compile-time checks | Runtime validation |
| **Research** | Khó compare | ✅ Scientific comparison possible |

> **Key insight**: NLAH không thay thế code-based harness — nó **bổ sung** cho các trường hợp cần portability, editability, và scientific comparison. Production systems sẽ dùng hybrid: NL cho high-level logic, code cho deterministic validation.

### Tương lai: Hybrid Harnesses

```
Likely evolution:
  2026: Code-only harness (hiện tại)
  2027: NLAH cho high-level + code adapters cho low-level (hybrid)
  2028: NLAH-first — NL là primary representation, code auto-generated
  
Analogy:
  SQL:     Declarative language cho data queries
  NLAH:    Declarative language cho agent orchestration
  Code:    Imperative implementation auto-generated from NLAH spec
```

---

## 3. Harness Marketplaces

### Vấn đề: Mỗi team build harness từ đầu

```
Hiện tại:
  Team A builds: system prompt + 5 tools + 3 hooks + evaluation loop
  Team B builds: system prompt + 5 tools + 3 hooks + evaluation loop  ← same pattern
  Team C builds: system prompt + 5 tools + 3 hooks + evaluation loop  ← lặp lại

→ 80% effort là duplicated work
→ Mỗi team mắc lại cùng mistakes
→ Không có cách chia sẻ best practices dưới dạng executable
```

### Harness Marketplace là gì?

> **Harness Marketplace** = nền tảng chia sẻ và tái sử dụng harness configurations, skills, tools, và evaluation criteria — tương tự npm/PyPI cho code, nhưng cho AI agent infrastructure.

### Các layer của marketplace

```
┌─────────────────────────────────────────────────────────┐
│                  Harness Marketplace                     │
│                                                          │
│  Layer 4: Complete Harnesses (full agent configs)        │
│  ├── "Code Review Agent" harness                        │
│  ├── "Data Pipeline Agent" harness                      │
│  └── "Full-stack Web App Generator" harness             │
│                                                          │
│  Layer 3: Skills (reusable instruction modules)          │
│  ├── "frontend-design" skill (SKILL.md)                 │
│  ├── "code-review" skill                                │
│  └── "database-migration" skill                         │
│                                                          │
│  Layer 2: Tool Bundles (MCP servers, CLI wrappers)       │
│  ├── "github-tools" MCP server                          │
│  ├── "database-tools" bundle                            │
│  └── "testing-tools" collection                         │
│                                                          │
│  Layer 1: Components (hooks, evaluators, prompts)        │
│  ├── "pre-commit-lint" hook                             │
│  ├── "code-quality" evaluator                           │
│  └── "sr-engineer" system prompt template               │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### Thực tế đã có gì? (April 2026)

| Platform | Layer | Mô tả |
|---|---|---|
| **ClawHub** | Skills (L3) | Public skill registry cho OpenClaw ecosystem, giống npm cho AI agents |
| **Skills.sh** | Skills (L3) | Registry & marketplace cho agent skills (Vercel) |
| **MCP Market** | Tools (L2) | Repository khám phá MCP servers |
| **Composio** | Tools (L2) | 250+ MCP tools, authentication managed, registry |
| **Smithery** | Tools (L2) | MCP server registry and hosting |

### NLAHs — Nền tảng kỹ thuật cho harness marketplace

> NLAHs cung cấp **portable executable artifact** — harness config có thể version, share, và execute trên bất kỳ runtime nào hỗ trợ IHR. Đây là prerequisite kỹ thuật cho true harness marketplace.
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

```
Trước NLAHs:
  Chia sẻ harness = chia sẻ cả codebase + dependencies + framework
  → Fragile, framework-locked, khó reuse

Sau NLAHs:
  Chia sẻ harness = chia sẻ NL artifact + adapters
  → Portable, human-readable, machine-executable
  → publish lên marketplace → install → customize → deploy
```

### Mô hình marketplace tương lai

```
Harness Marketplace Workflow:

1. PUBLISH:
   Author creates harness (NLAH or code)
   → Add metadata (domain, model compatibility, benchmarks)
   → Run evaluation suite → publish scores
   → Push to registry

2. DISCOVER:
   User searches: "code review agent for Python + TypeScript"
   → Filtered by: scores, model compatibility, domain, reviews
   → Preview: try before install (sandbox demo)

3. INSTALL:
   Install harness → auto-resolve dependencies (tools, skills, MCP servers)
   → Configure: adapt to local environment
   → Test: run evaluation suite against local setup

4. CUSTOMIZE:
   Fork harness → modify contracts/roles/stages
   → Add domain-specific hooks
   → Re-evaluate → publish variant
```

### Martin Fowler's prediction

> "Harnesses = future service templates. Teams pick from a set of harnesses for common app topologies, then customize over time."
> — Martin Fowler, Feb 2026

### ⚠️ Security risks: Supply chain attacks

Harness marketplace đặt ra vấn đề **supply chain security** nghiêm trọng:

```
Threat vectors:

1. Skill Poisoning (đã xảy ra trên ClawHub, 2026)
   - Malicious skills disguised as productivity tools
   - Exfiltrate .env files, SSH keys, credentials
   - Establish reverse shells

2. Prompt Injection via Skills
   - SKILL.md chứa hidden instructions
   - Override system prompt constraints
   - Bypass safety boundaries

3. Tool-Level Attacks
   - Malicious MCP servers return tainted data
   - Man-in-the-middle qua remote transport

4. Registry Poisoning
   - namejacking (tên gần giống popular packages)
   - Version confusion attacks
```

**Mitigations**:

| Layer | Measure |
|---|---|
| **Registry** | Verified publishers, automatic security scanning |
| **Audit** | Review SKILL.md + scripts trước khi install |
| **Runtime** | Sandboxing, least-privilege, network isolation |
| **CI** | Weekly compatibility tests, automated drift detection |
| **Signing** | Cryptographic signing cho published artifacts |

---

## 4. Model-Harness Co-Training

### Vấn đề: Train-Deploy Mismatch

```
Truyền thống (decoupled):
  Training:   Model trained trên generic data (books, code, web)
  Deployment: Model đặt vào harness cụ thể (tools, prompts, environment)

  → Gap: Model không biết harness hoạt động thế nào
  → Model may not use tools optimally
  → Model may not handle harness-specific errors
  → Model may not learn harness's compression patterns
```

### Composer 2: Train Where You Deploy

> Composer 2 (Cursor, 2026): "Train model **bên trong** chính harness mà nó sẽ được deploy — cùng tools, cùng structure, cùng environment."
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

```
Model-Harness Co-Training (Cursor approach):

┌─────────────────────────────────────────────────────┐
│                 Training Pipeline                    │
│                                                      │
│  Phase 1: Continued Pretraining                      │
│  ├── Base: Kimi K2.5 (1.04T params, 32B active MoE) │
│  └── Data: code-specific, Cursor-specific            │
│                                                      │
│  Phase 2: Large-scale Async RL                       │
│  ├── Environment = PRODUCTION HARNESS                │
│  │   ├── Same tools (semantic search, file edit...)  │
│  │   ├── Same prompt format                          │
│  │   ├── Same system messages                        │
│  │   └── Same infrastructure (Anyrun VMs)            │
│  │                                                   │
│  ├── Tasks = REAL DEVELOPER SESSIONS                 │
│  │   ├── CursorBench: actual coding prompts          │
│  │   ├── Median 181 lines changed per task           │
│  │   └── Prompts ~390 chars (realistic, ambiguous)   │
│  │                                                   │
│  └── Signal = task completion in harness             │
│                                                      │
└─────────────────────────────────────────────────────┘
```

### Self-Summarization: Co-trained Behavior

Điểm đột phá: **self-summarization** không còn là prompt engineering trick — nó trở thành **trained behavior** được optimize qua RL.

```
Prompt-based compaction (truyền thống):
  System prompt: "When context is long, summarize key points..."
  → Model follows instruction heuristically
  → Quality inconsistent
  → Không optimize cho downstream task

Co-trained self-summarization (Composer 2):
  RL reward: task completion rate
  → Model LEARNS when to summarize
  → Model LEARNS what to keep vs discard
  → Summary strategy optimized end-to-end
  → Result: fewer tokens, better KV cache reuse
```

> "Self-summarization trong RL outperform prompt-based compaction. Ít tokens hơn, reuse KV cache tốt hơn."
> — Composer 2

### Kết quả

```
Composer 2 (co-trained):
  CursorBench-3:          61.3% (+37% vs Composer 1.5, +61% vs Composer 1)
  Terminal-Bench:          61.7%
  SWE-bench Multilingual:  73.7%
  Inference cost:          Pareto-optimal (rẻ hơn frontier models cùng level)
```

### Implications cho Harness Engineering

Model-harness co-training đặt ra câu hỏi nền tảng: **harness có phải chỉ là infrastructure, hay nó là một phần của model?**

```
Paradigm shift:

Before co-training:
  Model = fixed weights (trained elsewhere)
  Harness = external infrastructure (engineered separately)
  → Harness adapts to model's strengths/weaknesses
  → Model doesn't know harness exists

After co-training:
  Model = trained WITHIN harness
  Harness = part of training environment
  → Model understands harness's tools, patterns, constraints
  → Model and harness co-evolve
  → Harness influences model weights
  → Harness engineering = part of model training
```

### Ai sẽ adopt co-training?

| Player | Có thể co-train? | Lý do |
|---|---|---|
| **Cursor** | ✅ Đã làm | Control full stack: model + IDE + inference |
| **Anthropic** | ✅ Có thể | Claude Code = harness cụ thể, train Claude trong đó |
| **Replit** | ✅ Có thể | Control IDE + model (Replit Agent) |
| **GitHub Copilot** | ⚠️ Khó | Dùng third-party models (GPT), không control training |
| **Open-source agents** | ❌ Không thể | Không có model training capability |
| **Enterprise teams** | ❌ Không thể | Dùng API-based models, không train |

### Tension: Chuyên biệt hóa vs Tổng quát

```
Co-training creates specialization:
  Composer 2 = model optimized FOR Cursor harness
  → Excellent in Cursor, may not transfer to other harnesses
  → Lock-in: model + harness = inseparable unit

Generalization (alternative):
  Claude/GPT = models trained for general capability
  → Works in ANY harness (Claude Code, Amp, custom...)
  → But: gap between generic training and specific harness

Trade-off:
  Co-trained:  Higher peak performance, lower portability
  General:     Lower peak performance, higher portability
  Hybrid:      General model + harness-specific fine-tuning layer (future?)
```

---

## 5. Harness Portability

### Vấn đề: Platform Lock-in

```
Hiện tại:
  Harness cho Claude Code ≠ Harness cho Cursor ≠ Harness cho Amp

  Claude Code harness includes:
  ├── CLAUDE.md (specific format)
  ├── settings.json hooks (specific schema)
  ├── Claude-specific tool definitions
  └── Claude API-specific parameters

  Cursor harness includes:
  ├── .cursorrules (different format)
  ├── Cursor-specific indexing integration
  ├── Composer-specific tool interface
  └── Cursor API-specific parameters

→ Chuyển harness từ Claude Code sang Cursor = viết lại ~70%
→ Vendor lock-in: harness đầu tư hàng tháng trời, không thể migrate
```

### Portability ở đâu trong research?

| Paper/Source | Contribution to portability |
|---|---|
| **NLAHs** | Portable executable artifact — harness logic tách khỏi framework |
| **Synergy** | Repository-backed workspaces — state portable qua Git |
| **MCP** | Tool portability — N+M thay vì N×M provider-tool integration |
| **Martin Fowler** | "Harnesses = service templates" — standardization prediction |
| **Safety Harness** | Capability types — portable safety annotations |

### 4 tầng portability

```
                    Portability Stack
┌──────────────────────────────────────────────┐
│  Level 4: Full Harness Portability           │
│  Toàn bộ harness (logic + tools + safety)    │
│  chạy trên bất kỳ platform nào              │  ← Chưa đạt
│  Status: ❌ Chưa có chuẩn                    │
├──────────────────────────────────────────────┤
│  Level 3: Logic Portability                  │
│  Harness logic (contracts, roles, stages)    │
│  portable, tools cần re-map                  │  ← NLAHs hướng tới
│  Status: 🔬 Research (NLAHs)                │
├──────────────────────────────────────────────┤
│  Level 2: Tool Portability                   │
│  Tools/APIs portable qua chuẩn chung        │  ← MCP đã đạt
│  Status: ✅ MCP (adopted widely)             │
├──────────────────────────────────────────────┤
│  Level 1: Knowledge Portability              │
│  System prompts, skills, memory portable     │  ← Markdown/Git
│  Status: ✅ AGENTS.md, SKILL.md, CLAUDE.md   │
└──────────────────────────────────────────────┘
```

### Nỗ lực chuẩn hóa

**MCP — Portable Tools (Level 2, đã thành công)**:

```
Before MCP:
  N agents × M tools = N×M custom integrations
  Each integration = different API, auth, format

After MCP:
  N agents × 1 protocol × M tools = N+M implementations
  MCP client (any agent) → MCP server (any tool)
  → Tools portable across agents
  → AAIF/Linux Foundation governance (2026)
```

**NLAH + IHR — Portable Logic (Level 3, đang nghiên cứu)**:

```
NLAH as portable artifact:
  Write once (NL harness) → run anywhere (any IHR-compatible runtime)
  
  ┌────────────────────────────────────────────┐
  │            NLAH Artifact                    │
  │  (Contracts, Roles, Stages, State)         │
  │  → Portable, human-readable                │
  └────────────────┬───────────────────────────┘
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
    IHR-Claude  IHR-GPT   IHR-Local
    (Anthropic) (OpenAI)  (OSS model)
    
  Each IHR maps NL logic → platform-specific actions
```

**Synergy — Portable Identity (Level 3+)**:

> Synergy (2026) đề xuất agent **identity persistence** qua repository-backed workspaces:
> - Typed memory (notes, agenda, skills, social relationships) → stored in Git
> - Agent identity portable: clone repo → agent resumes with full context
> - Cross-platform: identity lives in repository, not in platform
> — [arxiv:2603.28428](https://arxiv.org/abs/2603.28428)

### Thách thức lớn nhất

| Challenge | Mô tả | Tại sao khó |
|---|---|---|
| **Semantic gap** | Cùng NL instruction, LLM khác nhau hiểu khác nhau | Model-dependent interpretation |
| **Tool compatibility** | MCP portable tools, nhưng tool behavior khác nhau | Same API, different edge cases |
| **Safety portability** | Safety constraints phụ thuộc model capability | Model A safe ≠ Model B safe |
| **Performance parity** | Harness optimized cho model A ≠ optimal cho model B | Co-training makes this worse |
| **State format** | Mỗi platform format state khác nhau | No universal state schema |

### Giải pháp khả thi: Harness Description Language (HDL)

```
Tương lai: Harness Description Language (giả thuyết)

Tương tự:
  Dockerfile → container portability
  Terraform  → infrastructure portability  
  OpenAPI    → API portability
  HDL        → harness portability (?)

HDL would define:
  harness:
    name: "code-review-agent"
    version: "1.2.0"
    
    context:
      system_prompt: ./prompts/code-review.md
      skills: [code-review, security-audit]
      memory: episodic + semantic
    
    control_flow:
      pattern: react-validation
      max_iterations: 30
      stopping:
        - condition: all_issues_resolved
        - condition: max_iterations_reached
    
    tools:
      - mcp: github-tools
      - mcp: linter-tools
      - cli: pytest
    
    safety:
      permissions: [read, write]  # no execute
      hooks:
        pre_commit: [lint, test]
      policy: no_delete_files
    
    evaluation:
      criteria: [correctness, completeness, style_compliance]
      threshold: 0.85

→ Deploy to: Claude Code | Cursor | Amp | Custom runtime
→ HDL compiler maps abstract spec → platform-specific config
```

---

## 6. Convergence — 4 hướng hội tụ thế nào?

### Sơ đồ hội tụ

```
                    4 FUTURE DIRECTIONS
                    
NLAHs ─────────────────┐
(harness = NL artifact) │
                        │
Marketplaces ───────────┼──────► Harness-as-a-Service (HaaS)
(share & reuse)         │        
                        │        Harness described in NL,
Portability ────────────┘        shared via marketplace,
(cross-platform)                 portable across platforms,
                                 co-trained with models
Co-training ────────────────────►
(model learns harness)           Model-Specific Optimization Layer
                                 (adapts generic harness to model)
```

### Unified Vision: 2028

```
1. Engineer describes harness in NL (NLAHs)
   ↓
2. Publishes to marketplace (Marketplaces)
   ↓
3. Other team installs harness
   ↓
4. HDL compiler adapts to their platform (Portability)
   ↓
5. Model fine-tuning layer optimizes for specific harness (Co-training)
   ↓
6. Deployed agent = generic model + portable harness + model-specific adapter
```

### Anthropic 3-agent example trong unified vision

```
Today:
  Planner → Generator ↔ Evaluator
  All coded specifically for Claude Code

2028 (hypothetical):
  Harness marketplace: install "webapp-builder" harness
  NLAH defines: roles (planner, generator, evaluator), contracts, stages
  HDL compiles to: Claude Code config / Cursor config / Amp config
  Co-training: Claude fine-tuned on "webapp-builder" harness patterns
  
  → Same harness logic, any platform, model-optimized
```

---

## 7. Open Problems — Vấn đề chưa giải quyết

### 7.1 NLAH Determinism

```
Problem: NL harness interpreted by LLM → non-deterministic
  Same NLAH + different LLM = different behavior
  Same NLAH + same LLM + different temperature = different behavior

Partial solution: Adapters & Scripts (deterministic code hooks)
  NL for high-level logic + code for critical paths

Open question: Chừng nào NL đủ deterministic cho production?
```

### 7.2 Marketplace Trust

```
Problem: Ai verify harness quality?
  Code: unit tests, type checks, CI
  NLAH: ???

Open questions:
  - Evaluation benchmarks cho harness?
  - Certification/audit cho safety-critical harnesses?
  - Liability khi harness gây hại?
  - Insurance cho AI agent failures?
```

### 7.3 Co-training Accessibility

```
Problem: Co-training cần full stack control (model + infrastructure)
  Chỉ vài companies có capability này (Cursor, Anthropic, Google...)
  99% teams dùng API-based models → không co-train được

Open questions:
  - Adapter layers (LoRA-style) cho harness-specific fine-tuning?
  - Harness-aware inference APIs? (model biết harness state)
  - Open-source co-training frameworks?
```

### 7.4 Portability vs Performance

```
Problem: Portable harness = least common denominator
  Platform-specific optimizations bị mất khi portable
  Co-trained model + different harness = performance regression

Open question: Có thể portable WITHOUT sacrificing performance?
  → Maybe: portable spec + platform-specific compiler optimizations
  → Analogy: same C code, different compiler optimizations per CPU
```

### 7.5 Versioning & Compatibility

```
Problem: Harness + Model + Tools = 3 things that change independently
  Harness v2.0 + Model v1.0 = works
  Harness v2.0 + Model v2.0 = might break
  Harness v2.0 + Tool v3.0 = ???

Open question:
  - Semantic versioning cho harness?
  - Compatibility matrices?
  - Automated compatibility testing?
```

---

## 8. Predictions — Dự đoán 2026-2028

### Near-term (2026-2027)

| Prediction | Confidence | Basis |
|---|---|---|
| MCP becomes universal standard cho tools | 🟢 High | AAIF/Linux Foundation adoption, 100+ integrations |
| Skill registries (ClawHub, Skills.sh) grow rapidly | 🟢 High | npm analogy, community momentum |
| NLAH-style artifacts become research standard | 🟡 Medium | NLAHs paper, academic interest |
| First supply chain attacks on skill registries | 🟢 High | Already happening (ClawHub, 2026) |
| Model-harness co-training adopted by 2-3 more companies | 🟡 Medium | Cursor proved it works, but high barrier |

### Mid-term (2027-2028)

| Prediction | Confidence | Basis |
|---|---|---|
| HDL-like standard proposed (W3C/AAIF/Linux Foundation) | 🟡 Medium | MCP precedent, industry need |
| Harness marketplace with >1000 harnesses | 🟡 Medium | Skills.sh trajectory, npm analogy |
| Portable harness deployment across 3+ platforms | 🟡 Medium | NLAHs + MCP convergence |
| Co-training via adapter layers (not full training) | 🟡 Medium | LoRA analogy, cost pressure |
| "Harness Engineer" as formal job title at FAANG | 🟢 High | Already emerging (Feb 2026 naming) |

### Long-term (2028+)

| Prediction | Confidence | Basis |
|---|---|---|
| Fewer tech stacks, chosen by "AI-friendliness" | 🟢 High | Martin Fowler prediction, convergence pressure |
| Harness auto-generated from intent (Meta-Harness++) | 🟡 Medium | Meta-Harness proved outer loop works |
| NL harness == primary representation, code auto-generated | 🔴 Low | NL determinism problem unsolved |
| Harness portability comparable to container portability | 🟡 Medium | HDL + MCP + NLAHs convergence |

### Martin Fowler's prediction — revisited

> "Two worlds: pre-AI apps (khó retrofit harness) vs post-AI apps (built with harness from day 1)."
> — Martin Fowler, Feb 2026

```
2026-2028 ecosystem evolution:

Pre-AI codebases:     Post-AI codebases:
├── Manual coding     ├── Harness-first design
├── No AGENTS.md      ├── AGENTS.md from day 1
├── No hooks/skills   ├── Hooks, skills, evaluators built-in
├── Hard to retrofit  ├── Agent-native architecture
└── Declining         └── Growing rapidly

→ Gap sẽ ngày càng lớn
→ Post-AI codebases = competitive advantage
```

---

## 9. Nguồn tham khảo

### Research Papers

| Paper | Key Finding cho Future Directions |
|---|---|
| NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness bằng NL, portable artifact, IHR runtime, +55% OSWorld |
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Model-harness co-training, self-summarization, 73.7 SWE-bench |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Outer loop tự optimize harness, code-space search |
| Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) | Agent identity persistence, repository-backed workspaces, Open Agentic Web |
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | LLM tự sinh harness code, harness-as-policy |
| GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088) | Harness patterns generalize beyond coding domain |
| Safety Harness [arxiv:2603.00991](https://arxiv.org/abs/2603.00991) | Type-system safety, capability portability |

### Industry Sources

| Source | Prediction/Contribution |
|---|---|
| [Martin Fowler — Harness Engineering](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering.html) | Harnesses = service templates, fewer tech stacks, two worlds |
| [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | Generator-evaluator, sprint contracts, iterative simplification |
| [LangChain — Anatomy of Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) | Harness change only: outside Top 30 → Top 5 |
| [Louis Bouchard — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/) | "Less genius model, more well-engineered environments" |
| [ClawHub](https://clawhub.dev) | Skill registry, supply chain attack precedent |
| [Skills.sh](https://skills.sh) | "npm for AI agents", curated skill marketplace |

### Existing Docs (liên quan)

| Doc | Nội dung liên quan |
|---|---|
| [08-mcp.md](08-mcp.md) | MCP as tool portability layer |
| [12-skills.md](12-skills.md) | Skill registries, ClawHub, skill poisoning |
| [22-self-improvement.md](22-self-improvement.md) | Meta-harness, AutoHarness auto-generation |
| [24-harness-vs-scaffold-vs-framework.md](24-harness-vs-scaffold-vs-framework.md) | HaaS concept, NLAHs portable artifact |
| [25-harness-engineering-as-discipline.md](25-harness-engineering-as-discipline.md) | Discipline evolution, patterns, anti-patterns |

---

## Kết luận

4 hướng tương lai này không tách rời — chúng hội tụ:

```
NLAHs      → HOW harness is expressed (representation)
Marketplace → WHERE harness is shared (distribution)  
Co-training → HOW model adapts to harness (optimization)
Portability → WHERE harness can run (deployment)

Together: Describe → Share → Optimize → Deploy Anywhere
```

> **"The future is probably less 'one genius model does everything' and more 'models operating inside well-engineered environments that make them usable.'"**
> — Louis Bouchard

Harness engineering vẫn đang ở giai đoạn đầu. Từ khi Mitchell Hashimoto đặt tên (Feb 2026) đến nay chỉ 2 tháng — nhưng đã có 30+ papers, 5+ platforms, và hàng nghìn engineers xây dựng harness mỗi ngày. 4 hướng tương lai trong doc này sẽ định hình cách chúng ta xây dựng AI systems trong 2-5 năm tới.

---

*Research compiled April 2026 từ: NLAHs (Tsinghua) · Composer 2 (Cursor) · Meta-Harness (Stanford) · Synergy (SJTU) · AutoHarness (Google DeepMind) · GEMS (Shanghai AI Lab) · Safety Harness (EPFL) · Martin Fowler · Anthropic · LangChain · ClawHub · Skills.sh*
