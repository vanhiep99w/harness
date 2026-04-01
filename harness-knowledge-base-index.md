# Harness Engineering — Knowledge Base Index

> **Tổng quan toàn bộ 26 docs, 8 phases, ~100 topics**
> Nghiên cứu từ: 30+ papers (arxiv, Feb–Mar 2026), Anthropic, OpenAI, Cursor, Martin Fowler, LangChain, HumanLayer, Louis Bouchard, Mitchell Hashimoto
> Hoàn thành: April 2026

---

## Tổng kết theo số liệu

| Metric | Giá trị |
|---|---|
| Tổng số docs | 26 tài liệu kỹ thuật |
| Tổng số topics | ~100 topics chi tiết |
| Core papers (arxiv) | 8 papers tóm tắt chi tiết |
| Extended papers | 30+ papers tham chiếu |
| Industry sources | 10+ blog posts / reports |
| Tổng dung lượng | ~850KB nội dung Markdown |
| Thời gian compile | April 2026 |

---

## Công thức cốt lõi

```
coding agent = AI model + harness

Prompt Engineering ⊂ Context Engineering ⊂ Harness Engineering

Model nhỏ + harness tốt > model lớn thuần túy
```

---

## Phase 1: Nền tảng — "Model nhìn thấy gì"

### [01 — System Prompt](docs/01-system-prompt.md)
**Câu hỏi trung tâm**: Làm sao viết system prompt hiệu quả cho coding agent?

| Key Insight | Source |
|---|---|
| Instruction budget: nhồi quá nhiều instruction → agent kém đi | HumanLayer |
| Role definition: persona rõ ràng → output nhất quán | Anthropic |
| AGENTS.md: layered config (root → directory → file-level) | Claude Code |
| Cấu trúc: identity → constraints → instructions → examples | Industry best practice |

### [02 — Context Window Management](docs/02-context-window-management.md)
**Câu hỏi trung tâm**: Quản lý "bộ nhớ ngắn hạn" của model thế nào?

| Key Insight | Source |
|---|---|
| Context rot: context dài → model mất focus, chất lượng giảm | Anthropic |
| Context anxiety: gần limit → model vội kết thúc sớm | Anthropic |
| Compaction: summarize history để giữ context gọn | Cursor, Anthropic |
| Context resets > compaction cho long-running tasks | Anthropic |

### [03 — Progressive Disclosure](docs/03-progressive-disclosure.md)
**Câu hỏi trung tâm**: Làm sao cho model biết đủ mà không quá tải?

| Key Insight | Source |
|---|---|
| Short map upfront + deeper sources on demand | HumanLayer |
| Layered AGENTS.md: root → subdirectory → file-level | Claude Code |
| Tool descriptions chiếm instruction budget → chỉ load khi cần | Vercel (80%→100%) |

---

## Phase 2: Knowledge — "Model biết gì"

### [04 — Memory](docs/04-memory.md)
**Câu hỏi trung tâm**: Agent nhớ gì qua nhiều session?

| Key Insight | Source |
|---|---|
| 4 loại memory: Working, Episodic, Semantic, Procedural | Cognitive architecture |
| Hierarchical: Working → Recall → Archival (3-layer) | MemoryOS |
| File-based persistence: CLAUDE.md, features.json | Anthropic, Industry |
| Orientation protocol: agent đọc lại state khi bắt đầu session | Anthropic |

### [05 — Retrieval (RAG)](docs/05-retrieval-rag.md)
**Câu hỏi trung tâm**: Tìm kiếm thông tin chính xác trong codebase lớn?

| Key Insight | Source |
|---|---|
| Naive RAG vs Advanced RAG vs Agentic RAG pipeline | Research survey |
| Code-aware chunking: AST-based, function-level | Cursor architecture |
| Hybrid search: vector + keyword (BM25) + RRF fusion | Industry practice |
| GraphRAG: structured context qua knowledge graph traversal | Microsoft |

### [06 — State Management](docs/06-state-management.md)
**Câu hỏi trung tâm**: Agent theo dõi progress và artifacts thế nào?

| Key Insight | Source |
|---|---|
| Git as state: checkpoint commits, branches, worktrees | VeRO, Anthropic |
| Sprint contracts: scope + DoD trước khi code | Anthropic |
| Checkpoint & resume: VM snapshots (Anyrun) | Cursor |
| State machine pattern: agent lifecycle states & transitions | Industry |

---

## Phase 3: Actions — "Model làm được gì"

### [07 — Tool System](docs/07-tool-system.md)
**Câu hỏi trung tâm**: Model gọi tools thế nào, thiết kế tool system ra sao?

| Key Insight | Source |
|---|---|
| Domain-specific tools: +22% improvement vs generic | llvm-autofix |
| Code-as-Harness: LLM tự sinh tool system | AutoHarness, Meta-Harness |
| Tool routing: description matching, routing conflict | Industry |
| Agent Skill: tool như expertise on-demand | GEMS, Synergy |

### [08 — MCP (Model Context Protocol)](docs/08-mcp.md)
**Câu hỏi trung tâm**: Chuẩn hóa tool integration thế nào?

| Key Insight | Source |
|---|---|
| N+M thay vì N×M integration (open standard) | Anthropic/AAIF |
| 4 primitives: Tools, Resources, Prompts, Elicitations | MCP Spec |
| Tool Search: progressive disclosure, 85% token reduction | Cursor |
| Security: 4 threat vectors, OAuth 2.1 for remote | MCP Spec |

### [09 — Tool Budget & Optimization](docs/09-tool-budget.md)
**Câu hỏi trung tâm**: Quá nhiều tools = bad — tối ưu thế nào?

| Key Insight | Source |
|---|---|
| Bỏ 80% tools → accuracy 80%→100% | Vercel |
| 5 Progressive Disclosure Patterns: benchmark 85-100× | Research |
| CLI wrappers thay MCP khi phù hợp | Industry practice |
| Code-as-tools: 37% token reduction, 19× fewer round-trips | Research |

---

## Phase 4: Control Flow — "Model đi theo trình tự nào"

### [10 — Agent Loop](docs/10-agent-loop.md)
**Câu hỏi trung tâm**: Agent loop hoạt động thế nào?

| Key Insight | Source |
|---|---|
| ReAct: Reason → Act → Observe → loop (grounded reasoning) | Yao et al. |
| 6 Loop variants: Simple, +Validation, Iterative, Rejection, Outer, Sprint | Research survey |
| Outer Loop: Meta-Harness harness search, +7.7 points | Meta-Harness |
| Rejection Sampling: AutoHarness learned is_legal_action() | AutoHarness |

### [11 — Hooks](docs/11-hooks.md)
**Câu hỏi trung tâm**: Inject deterministic code vào probabilistic loop?

| Key Insight | Source |
|---|---|
| 4 types: Pre-tool, Post-tool, Pre-commit, Stop | Claude Code |
| Exit code 2: block + re-engage agent with feedback | Claude Code |
| NLAHs contracts: enforcement cho validation gates | NLAHs |
| Safety hooks: 3 levels (runtime → learned → compile-time) | Research |

### [12 — Skills](docs/12-skills.md)
**Câu hỏi trung tâm**: Reusable instruction modules hoạt động thế nào?

| Key Insight | Source |
|---|---|
| SKILL.md format: frontmatter + body instructions | Industry |
| 3 loading strategies: static (<5), dynamic (5-20), on-demand (20+) | GEMS |
| Self-modifying skills: procedural memory loop | Synergy |
| ⚠️ Skill poisoning: supply chain attacks qua registries | ClawHub (2026) |

### [13 — Multi-Agent Orchestration](docs/13-multi-agent.md)
**Câu hỏi trung tâm**: Nhiều agents phối hợp thế nào?

| Key Insight | Source |
|---|---|
| Sub-agents: context encapsulation (parent chỉ thấy result) | Industry |
| 3 communication patterns: file-based, message passing, shared state | Research |
| DIG: 5 primitives, 7 failure patterns, 3 healing mechanisms | CMU |
| Anthropic 3-agent: Planner → Generator ↔ Evaluator | Anthropic |

---

## Phase 5: Safety & Validation — "Model không được làm gì"

### [14 — Permissions & Sandboxing](docs/14-permissions-sandboxing.md)
**Câu hỏi trung tâm**: Giới hạn quyền agent thế nào?

| Key Insight | Source |
|---|---|
| Permission tiers: read-only → write → execute | Claude Code, Codex |
| Network sandboxing: offline mode by default | Codex CLI |
| Human-in-the-loop: approval gates trước dangerous actions | Industry |

### [15 — Action Verification](docs/15-action-verification.md)
**Câu hỏi trung tâm**: Verify agent actions trước khi execute?

| Key Insight | Source |
|---|---|
| 78% losses = illegal moves → action verification cần thiết | AutoHarness |
| Assertion bypass: model sửa test thay vì sửa bug | llvm-autofix |
| Retry with feedback: reject → explain → agent retries | Claude Code (exit 2) |

### [16 — Structural Safety](docs/16-structural-safety.md)
**Câu hỏi trung tâm**: Safety qua structure, không chỉ qua prompt?

| Key Insight | Source |
|---|---|
| Custom linters: enforce architectural rules | OpenAI |
| Type-system safety: capability tracking (Scala 3) | Safety Harness (EPFL) |
| Policy gates: hard constraints, vi phạm = reject | Industry |
| Safety through structure > model alignment | Research theme |

### [17 — Generator-Evaluator Pattern](docs/17-generator-evaluator-pattern.md)
**Câu hỏi trung tâm**: Tách generate và evaluate?

| Key Insight | Source |
|---|---|
| GAN-inspired: generator tạo, evaluator phê bình | Anthropic |
| Evaluator dùng Playwright click-test thực tế | Anthropic |
| Tuning evaluator skepticism > tuning generator self-criticism | Anthropic |
| Threshold-based pass/fail: any criterion fail → redo | Industry |

---

## Phase 6: Observability — "Biết chuyện gì đang xảy ra"

### [18 — Logging & Tracing](docs/18-logging-tracing.md)
**Câu hỏi trung tâm**: Theo dõi agent đang làm gì?

| Key Insight | Source |
|---|---|
| OpenTelemetry: spans cho routing, retrieval, generation | Industry |
| Execution traces: raw > summarized (giữ detail) | Anthropic |
| Token/cost/latency monitoring: p50, p95 tracking | Industry |

### [19 — Evaluation & Metrics](docs/19-evaluation-metrics.md)
**Câu hỏi trung tâm**: Đo lường harness quality?

| Key Insight | Source |
|---|---|
| Readiness scores: multi-dimensional scoring | LLM Readiness Harness |
| Pareto frontiers: cost vs quality tradeoff | Research |
| Regression detection: so sánh versions | Industry |
| Benchmark harnesses: TerminalBench, SWE-bench | LangChain, Cursor |

### [20 — CI/CD Integration](docs/20-cicd-integration.md)
**Câu hỏi trung tâm**: Tích hợp harness vào CI/CD pipeline?

| Key Insight | Source |
|---|---|
| Quality gates: automated checks trước deploy | LLM Readiness |
| Prompt version tracking: Git-based | Industry |
| Drift detection: model behavior thay đổi theo thời gian | Research |
| Garbage collection agents: dọn inconsistencies định kỳ | OpenAI |

---

## Phase 7: Advanced Patterns — "Harness cho long-running agents"

### [21 — Long-Running Sessions](docs/21-long-running-sessions.md)
**Câu hỏi trung tâm**: Agent chạy multi-hour tự động?

| Key Insight | Source |
|---|---|
| Sprint-based decomposition: chia work thành sprints nhỏ | Anthropic |
| Context resets giữa sprints: fresh context mỗi sprint | Anthropic |
| Checkpoint & resume: save progress, recover from failure | Cursor (Anyrun) |
| Session management: khi nào reset, khi nào compact | Industry |

### [22 — Self-Improvement](docs/22-self-improvement.md)
**Câu hỏi trung tâm**: Agent tự cải thiện harness?

| Key Insight | Source |
|---|---|
| Meta-harness: AI tự tìm harness tối ưu qua outer loop (+7.7 pts) | Meta-Harness (Stanford) |
| AutoHarness: LLM tự sinh code harness | AutoHarness (Google) |
| Procedural memory loop: observe → evaluate → encode → recall → refine | Synergy |
| Experience-based learning: dialogue-derived reward, value scoring | Synergy |

### [23 — Harness-as-Code](docs/23-harness-as-code.md)
**Câu hỏi trung tâm**: Treat harness như software?

| Key Insight | Source |
|---|---|
| Harness debt: harness phình to, tự có bugs | Anthropic |
| Iterative simplification: evidence-based removal, complexity budget | Anthropic |
| Harness testing: 3 lớp (unit, behavioral, regression) | Industry |
| VeRO auto-commit: version control cho harness changes | VeRO |

---

## Phase 8: Meta — "Hiểu bức tranh lớn"

### [24 — Harness vs Scaffold vs Framework](docs/24-harness-vs-scaffold-vs-framework.md)
**Câu hỏi trung tâm**: Phân biệt các khái niệm?

| Key Insight | Source |
|---|---|
| 4 tầng: Framework (LangChain) → SDK (Agent SDK) → Harness → Agent | Industry |
| LangChain: chỉ đổi harness → Top 30 → Top 5 (không đổi model) | LangChain |
| HaaS: managed harness products | NLAHs, Industry |

### [25 — Harness Engineering as Discipline](docs/25-harness-engineering-as-discipline.md)
**Câu hỏi trung tâm**: Harness engineering là gì như một ngành?

| Key Insight | Source |
|---|---|
| Timeline: Prompt Eng (2022) → Context Eng (2024) → Harness Eng (2026) | Hashimoto, Karpathy |
| 4 competency domains: SWE, AI, Harness-specific, Meta | Industry analysis |
| 10 design patterns catalog (Progressive Disclosure, Sprint Contract...) | Research synthesis |
| 8 anti-patterns catalog (Tool Explosion, Instruction Stuffing...) | Research synthesis |

### [26 — Future Directions](docs/26-future-directions.md)
**Câu hỏi trung tâm**: Tương lai harness engineering đi về đâu?

| Key Insight | Source |
|---|---|
| NLAHs: harness bằng NL, +55% OSWorld | NLAHs (Tsinghua) |
| Harness Marketplaces: ClawHub, Skills.sh, supply chain security | Industry |
| Model-Harness Co-Training: Composer 2, 73.7 SWE-bench | Cursor |
| Harness Portability: 4 levels, HDL concept | Research synthesis |
| Convergence: Describe → Share → Optimize → Deploy Anywhere | Unified vision |

---

## 5 Themes xuyên suốt

| # | Theme | Key Evidence |
|---|---|---|
| 1 | **Harness ≠ Prompt** | Harness = context + tools + control flow + safety + observability |
| 2 | **Small model + good harness > large model** | Flash+Harness > Pro/GPT-5.2; Meta-Harness +7.7; LangChain Top 30→Top 5 |
| 3 | **Code > Text cho harness** | Meta-Harness, AutoHarness, Safety Harness đều dùng code-based |
| 4 | **Observability & versioning** | Traces, CI gates, Git versioning, readiness scores |
| 5 | **Safety qua structure** | Type system, action verification > model alignment |

---

## Quick Reference — Khi nào đọc doc nào?

| Bạn muốn... | Đọc doc |
|---|---|
| Viết system prompt tốt | [01](docs/01-system-prompt.md) |
| Quản lý context window | [02](docs/02-context-window-management.md), [03](docs/03-progressive-disclosure.md) |
| Thiết kế memory system | [04](docs/04-memory.md) |
| Implement RAG pipeline | [05](docs/05-retrieval-rag.md) |
| Quản lý state & progress | [06](docs/06-state-management.md) |
| Thiết kế tool system | [07](docs/07-tool-system.md), [08](docs/08-mcp.md), [09](docs/09-tool-budget.md) |
| Xây agent loop | [10](docs/10-agent-loop.md) |
| Thêm hooks & validation | [11](docs/11-hooks.md), [15](docs/15-action-verification.md) |
| Tạo skill system | [12](docs/12-skills.md) |
| Multi-agent orchestration | [13](docs/13-multi-agent.md) |
| Security & permissions | [14](docs/14-permissions-sandboxing.md), [16](docs/16-structural-safety.md) |
| Generator-Evaluator pattern | [17](docs/17-generator-evaluator-pattern.md) |
| Setup logging & tracing | [18](docs/18-logging-tracing.md) |
| Đo lường harness quality | [19](docs/19-evaluation-metrics.md) |
| CI/CD integration | [20](docs/20-cicd-integration.md) |
| Long-running agent sessions | [21](docs/21-long-running-sessions.md) |
| Agent tự cải thiện | [22](docs/22-self-improvement.md) |
| Treat harness as code | [23](docs/23-harness-as-code.md) |
| Hiểu terminology | [24](docs/24-harness-vs-scaffold-vs-framework.md) |
| Career path & patterns | [25](docs/25-harness-engineering-as-discipline.md) |
| Research frontiers | [26](docs/26-future-directions.md) |

---

## Core Papers Reference

| # | Paper | arxiv | Key Finding |
|---|---|---|---|
| 1 | Meta-Harness (Stanford) | [2603.28052](https://arxiv.org/abs/2603.28052) | AI tự tìm harness tối ưu, +7.7 points |
| 2 | NLAHs (Tsinghua) | [2603.25723](https://arxiv.org/abs/2603.25723) | Harness bằng NL, +55% OSWorld |
| 3 | LLM Readiness | [2603.27355](https://arxiv.org/abs/2603.27355) | CI/CD quality gates, readiness scores |
| 4 | AutoHarness (Google) | [2603.03329](https://arxiv.org/abs/2603.03329) | LLM tự sinh harness code, Flash > Pro |
| 5 | llvm-autofix | [2603.20075](https://arxiv.org/abs/2603.20075) | Domain-specific harness, +22% fix rate |
| 6 | Safety Harness (EPFL) | [2603.00991](https://arxiv.org/abs/2603.00991) | Type-system safety, capability tracking |
| 7 | VeRO | [2602.22480](https://arxiv.org/abs/2602.22480) | Evaluation harness, agent optimize agent |
| 8 | NeuroSkill | [2603.03212](https://arxiv.org/abs/2603.03212) | BCI-integrated harness, brain signals |

**Extended papers**: GEMS, Synergy, Composer 2, DIG, MemoryOS, và 20+ papers khác — xem [`harness-papers.md`](harness-papers.md)

---

## Project Files

```
harness/
├── harness.md                           ← Tài liệu gốc: định nghĩa, components, best practices
├── ai-engineering-paradigms.md          ← So sánh 3 paradigms
├── harness-components-roadmap.md        ← Roadmap 8 phases, ~100 topics (✅ ALL COMPLETE)
├── harness-papers.md                    ← Danh sách 41 papers
├── harness-papers-summary.md            ← Tóm tắt chi tiết 8 core papers
├── harness-knowledge-base-index.md      ← ★ FILE NÀY — index toàn bộ KB
├── papers/                              ← PDF gốc 8 core papers
│   ├── 01-meta-harness.pdf
│   ├── 02-natural-language-agent-harnesses.pdf
│   ├── 03-llm-readiness-harness.pdf
│   ├── 04-autoharness.pdf
│   ├── 05-agentic-harness-compilers.pdf
│   ├── 06-safety-harness-tracking-capabilities.pdf
│   ├── 07-vero-evaluation-harness.pdf
│   └── 08-neuroskill-neuroloop-harness.pdf
└── docs/                                ← 26 tài liệu chi tiết
    ├── 01-system-prompt.md
    ├── 02-context-window-management.md
    ├── 03-progressive-disclosure.md
    ├── 04-memory.md
    ├── 05-retrieval-rag.md
    ├── 06-state-management.md
    ├── 07-tool-system.md
    ├── 08-mcp.md
    ├── 09-tool-budget.md
    ├── 10-agent-loop.md
    ├── 11-hooks.md
    ├── 12-skills.md
    ├── 13-multi-agent.md
    ├── 14-permissions-sandboxing.md
    ├── 15-action-verification.md
    ├── 16-structural-safety.md
    ├── 17-generator-evaluator-pattern.md
    ├── 18-logging-tracing.md
    ├── 19-evaluation-metrics.md
    ├── 20-cicd-integration.md
    ├── 21-long-running-sessions.md
    ├── 22-self-improvement.md
    ├── 23-harness-as-code.md
    ├── 24-harness-vs-scaffold-vs-framework.md
    ├── 25-harness-engineering-as-discipline.md
    └── 26-future-directions.md
```

---

*Knowledge Base compiled April 2026. Tổng cộng 26 docs, 8 phases, ~100 topics, 30+ papers, 10+ industry sources.*
*"The model isn't the bottleneck. The harness is." — Solo Swift Crafter*
