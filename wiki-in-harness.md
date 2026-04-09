# LLM Wiki trong Harness Engineering — Ánh xạ chi tiết

> **Mục đích:** Mapping cụ thể từng nơi LLM Wiki pattern có thể tích hợp vào kiến trúc Harness 5 layers.
>
> **Tham chiếu:** [harness.md](harness.md), [LLM_WIKI_GUIDE.md](LLM_WIKI_GUIDE.md), [docs/](docs/)

---

## Tổng quan

LLM Wiki không phải 1 component riêng lẻ của harness — nó là **cross-cutting pattern** xuyên qua nhiều layers. Dưới đây là mapping chi tiết vào từng phase trong [harness-components-roadmap.md](harness-components-roadmap.md).

```
┌─────────────────────────────────────────────────────────────────────┐
│                         HARNESS                                     │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ CONTEXT ENGINEERING                                           │  │
│  │                                                               │  │
│  │  System Prompt ←── wiki cung cấp project context              │  │
│  │  Context Window ←── wiki giúp quản lý context budget          │  │
│  │  Progressive Disclosure ←── wiki/index.md = map, pages = zoom │  │
│  │  Memory ←── wiki = semantic memory layer                      │  │
│  │  RAG ←── wiki thay thế RAG ở quy mô nhỏ                     │  │
│  │  State Management ←── wiki/log.md = decision trail            │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ CONTROL FLOW                                                  │  │
│  │                                                               │  │
│  │  Agent Loop ←── wiki nạp context đầu mỗi loop iteration      │  │
│  │  Hooks ←── post-action hook writeback vào wiki                │  │
│  │  Skills ←── wiki cung cấp domain knowledge cho skills         │  │
│  │  Multi-Agent ←── wiki = shared knowledge giữa agents          │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ SAFETY & VALIDATION                                           │  │
│  │                                                               │  │
│  │  Action Verification ←── wiki chứa business rules để verify   │  │
│  │  Lint ←── wiki lint = health check cho knowledge base         │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ OBSERVABILITY                                                 │  │
│  │                                                               │  │
│  │  Logging ←── wiki/log.md = structured decision log            │  │
│  │  CI/CD ←── wiki lint scripts = quality gates                  │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────────────────────────────────────────────────────┐  │
│  │ ADVANCED PATTERNS                                             │  │
│  │                                                               │  │
│  │  Long-Running Sessions ←── wiki persist context qua sessions  │  │
│  │  Self-Improvement ←── wiki = target của procedural memory     │  │
│  └───────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Layer 1: Context Engineering

### 1.1 System Prompt (Phase 1.1) → Wiki cung cấp project context

> Ref: [docs/01-system-prompt.md](docs/01-system-prompt.md)

**Vấn đề:** System prompt cần chứa project context (conventions, tech stack, decisions) nhưng instruction budget có giới hạn — nhồi quá nhiều → agent kém.

**Wiki giải quyết:** Thay vì nhồi tất cả vào system prompt, chỉ cần 1 dòng:

```markdown
# System Prompt (AGENTS.md)

## Project Knowledge
- Đọc wiki/index.md để biết toàn bộ project knowledge
- Đọc wiki page liên quan TRƯỚC KHI code
- Mọi quyết định mới PHẢI writeback vào wiki
```

**Trước (không có wiki):**
```markdown
# AGENTS.md — 500 dòng
- Tech stack: PostgreSQL, FastAPI, React...
- API conventions: camelCase, versioned...
- Auth: JWT, 15 phút access token, 7 ngày refresh...
- Payment rules: VND + USD only, refund > 500K cần approval...
- Database naming: snake_case, prefix tbl_...
- Error handling: RFC 7807 format...
(... 400 dòng nữa ...)
```

**Sau (có wiki):**
```markdown
# AGENTS.md — 30 dòng
- Đọc wiki/index.md cho project knowledge
- Conventions: xem wiki/conventions/
- Mọi quyết định → writeback vào wiki page tương ứng
- Chi tiết API/DB → xem refs/
```

**Kết quả:** System prompt gọn, instruction budget dành cho task-specific instructions. Knowledge nằm trong wiki, load on-demand.

---

### 1.2 Context Window Management (Phase 1.2) → Wiki giúp quản lý context budget

> Ref: [docs/02-context-window-management.md](docs/02-context-window-management.md)

**Vấn đề:**
- **Context rot**: Context càng dài → quality giảm
- **Context anxiety**: Gần limit → model vội kết thúc
- **Lost in the middle**: Thông tin giữa context bị bỏ qua

**Wiki giải quyết:** Wiki hoạt động như **external storage** — agent chỉ load page cần thiết vào context, không load toàn bộ knowledge.

```
KHÔNG CÓ wiki:
  Context window = system prompt + TOÀN BỘ project knowledge + conversation
  → Nhanh đầy, context rot

CÓ wiki:
  Context window = system prompt + index.md (gọn) + 1-2 wiki pages (on-demand) + conversation
  → Gọn, focused, quality cao
```

**Cụ thể:**

| Kỹ thuật từ Phase 1.2 | Wiki hỗ trợ thế nào |
|----------------------|---------------------|
| **Compaction** | Thay vì compaction toàn bộ history → wiki đã là "pre-compacted" knowledge |
| **Context resets** | Session mới → đọc wiki → restore context nhanh, không cần replay history |
| **Selective loading** | Đọc `index.md` (nhẹ) → chỉ load pages liên quan (targeted) |

---

### 1.3 Progressive Disclosure (Phase 1.3) → Wiki = bản đồ nhiều tầng

> Ref: [docs/03-progressive-disclosure.md](docs/03-progressive-disclosure.md)

**Đây là nơi wiki fit tự nhiên nhất.** Progressive disclosure = "chỉ load khi cần". Wiki đã built-in pattern này:

```
Tầng 1 (Zoom xa): wiki/index.md
  → Agent biết CÓ GÌ trong knowledge base
  → ~50-100 dòng, tốn ít tokens
  → Ví dụ: "payments | Payment flow, refund policy, gateway contracts"

Tầng 2 (Zoom vừa): wiki/{topic}/page.md
  → Agent đọc overview + business logic khi cần
  → ~200-500 dòng per page
  → Ví dụ: wiki/payments/payment-flow.md → biết rules, decisions, flow

Tầng 3 (Zoom gần): refs/{domain}/spec.yaml
  → Agent đọc exact detail khi cần chính xác
  → Full API specs, DB schemas, configs
  → Ví dụ: refs/api-specs/payments.yaml → biết từng field, type, status code
```

**So sánh với Progressive Disclosure trong doc gốc:**

| Progressive Disclosure Pattern | Wiki Implementation |
|-------------------------------|---------------------|
| Short map upfront | `wiki/index.md` — catalog gọn |
| Deeper sources on demand | `wiki/{topic}/page.md` — load khi cần |
| Layered AGENTS.md (root → subdir) | `wiki/` = layered knowledge (index → topic → page) |
| Skills = reusable instruction modules | Wiki pages = reusable knowledge modules |

---

### 1.4 Memory (Phase 2.1) → Wiki = Semantic Memory Layer

> Ref: [docs/04-memory.md](docs/04-memory.md)

**Wiki map trực tiếp vào taxonomy memory của harness:**

```
Agent Memory Taxonomy          Wiki Component
──────────────────────         ──────────────────────────────
Working Memory (context)   →   Không liên quan (context window)
Episodic Memory (events)   →   wiki/log.md — lịch sử decisions
Semantic Memory (facts)    →   ★ wiki/{topic}/page.md — compiled knowledge
Procedural Memory (skills) →   AGENTS.md conventions (writeback rules)
```

**Semantic Memory chi tiết:**

Wiki là implementation đơn giản nhất của semantic memory — không cần vector DB, không cần embeddings:

| Semantic Memory (từ doc) | Wiki equivalent |
|-------------------------|-----------------|
| Knowledge base | `wiki/` directory |
| Fact storage | Wiki pages chứa compiled facts |
| Retrieval mechanism | `index.md` → follow links → read page |
| Update mechanism | Writeback operation |
| Persistence | Files trên disk (Git versioned) |

**Episodic Memory:**

`wiki/log.md` hoạt động như **lightweight episodic memory**:

```markdown
## [2026-04-07] ingest | payment-gateway-contract.md
Added 3rd party payment gateway contract.
Compiled into wiki/payments/payment-flow.md (updated retry logic).
Cascade: wiki/payments/refund-policy.md (updated timeout).

## [2026-04-05] decision | database-choice
Team quyết định dùng PostgreSQL thay MongoDB.
Lý do: ACID compliance, team familiar, JSON support đủ dùng.
Compiled into wiki/architecture/tech-stack-decisions.md.
```

Agent session mới → đọc log.md → biết **chuyện gì đã xảy ra** gần đây.

**So sánh với GEMS paper (Experiential Summaries):**

> GEMS [arxiv:2603.28088]: "Nén raw reasoning traces thành compressed Experiences → +2.5 điểm"

Wiki làm điều tương tự: raw sources (meeting notes, articles) → compiled thành wiki pages (compressed knowledge). **More information ≠ better** — wiki giữ essence, bỏ noise.

---

### 1.5 RAG (Phase 2.2) → Wiki thay thế hoặc bổ sung RAG

> Ref: [docs/05-retrieval-rag.md](docs/05-retrieval-rag.md)

**Quy tắc từ LLM Wiki Guide:**

> "Dưới ~100 documents, LLM đọc trực tiếp markdown files **tốt hơn** vector search."

**So sánh chi tiết:**

```
RAG Pipeline (Phase 2.2):
  Query → Embedding → Vector Search → Rerank → Inject → Generate
  
  Ưu: Scale tốt (10,000+ docs)
  Nhược: Cần infra (vector DB), chunk có thể mất context, hallucination từ bad retrieval

Wiki Pipeline:
  Query → Read index.md → Follow links → Read page → Generate
  
  Ưu: Chính xác, không mất context, 0 infra, dễ debug
  Nhược: Không scale quá 100-500 pages (context window overflow)
```

**Khi nào dùng cái nào trong harness:**

| Scale | Approach | Lý do |
|-------|----------|-------|
| < 50 pages | Wiki thuần | Index.md fit trong context, đủ nhanh |
| 50-100 pages | Wiki + tag filtering | Summary 1 dòng/page trong index, LLM skip irrelevant |
| 100-500 pages | Wiki + topic sub-indexes | Chia nhỏ index theo topic |
| 500+ pages | **RAG layer trên wiki** | Vector search + wiki pages = best of both |

**Pattern kết hợp (500+ pages):**

```
User query
    ↓
RAG retrieves relevant wiki pages (vector search)
    ↓
LLM reads retrieved wiki pages (compiled, structured)
    ↓
Answer grounded trong wiki content

→ RAG chỉ là retrieval layer — wiki vẫn là knowledge artifact
→ Chunks có context (vì wiki pages đã compiled, không phải raw text)
→ Ít hallucination hơn RAG trên raw documents
```

---

### 1.6 State Management (Phase 2.3) → Wiki log = decision trail

> Ref: [docs/06-state-management.md](docs/06-state-management.md)

**Phân biệt:**

```
State Management (Phase 2.3) = agent biết ĐANG Ở ĐÂU
  → Task progress, checklist, current step
  → Thay đổi mỗi phút

Wiki = agent biết project BIẾT GÌ
  → Compiled knowledge, decisions, rules
  → Thay đổi mỗi ngày/tuần
```

**Wiki hỗ trợ state management qua:**

1. **Sprint contracts** (từ Anthropic) cần context → wiki cung cấp
   ```
   Sprint contract: "Implement payment refund endpoint"
   Agent cần biết:
     - Refund rules? → wiki/payments/refund-policy.md
     - API conventions? → wiki/conventions/api-naming.md
     - Existing endpoints? → refs/api-specs/openapi.yaml
   ```

2. **Checkpoint & Resume** — session mới resume từ checkpoint → đọc wiki để restore knowledge context (không phải task state — task state nằm trong state management riêng)

---

## Layer 2: Control Flow

### 2.1 Agent Loop (Phase 4.1) → Wiki nạp context đầu session

> Ref: [docs/10-agent-loop.md](docs/10-agent-loop.md)

**Trong ReAct loop:**

```
┌─────────────────────────────────────────────────────┐
│  START SESSION                                       │
│      ↓                                               │
│  ★ Orientation: đọc wiki/index.md + recent log.md   │
│      ↓                                               │
│  ┌──────────────────────────────────────────────┐    │
│  │  LOOP:                                        │    │
│  │    Reason (dùng wiki knowledge làm grounding) │    │
│  │    ↓                                          │    │
│  │    Act (tool call)                            │    │
│  │    ↓                                          │    │
│  │    Observe (kết quả)                          │    │
│  │    ↓                                          │    │
│  │    ★ Nếu phát hiện knowledge mới → writeback  │    │
│  │    ↓                                          │    │
│  │    Đánh giá: done? → exit / tiếp tục loop    │    │
│  └──────────────────────────────────────────────┘    │
│      ↓                                               │
│  ★ END SESSION: update wiki/log.md                   │
└─────────────────────────────────────────────────────┘
```

**3 điểm wiki tham gia vào agent loop:**

| Thời điểm | Hành động wiki |
|-----------|----------------|
| **Session start** | Đọc `index.md` + relevant pages → nạp semantic context |
| **Mid-loop** | Khi cần knowledge → đọc wiki page. Khi có insight mới → writeback |
| **Session end** | Append `log.md` với decisions/changes trong session |

---

### 2.2 Hooks (Phase 4.2) → Post-action hook writeback vào wiki

> Ref: [docs/11-hooks.md](docs/11-hooks.md)

**Wiki writeback có thể implement bằng hooks:**

```javascript
// Hook: post-tool-call — auto-detect knowledge worth saving
{
  event: "post_tool_call",
  tool: "*",
  action: async (context) => {
    // Nếu agent vừa đưa ra quyết định quan trọng
    // → Hook tự tạo wiki entry hoặc nhắc agent writeback
    if (context.output.includes("decided to") || 
        context.output.includes("chosen")) {
      return {
        inject: "⚠️ Bạn vừa đưa ra quyết định. Hãy writeback vào wiki page tương ứng."
      }
    }
  }
}
```

```javascript
// Hook: session-end — auto-append log
{
  event: "session_end",
  action: async (context) => {
    // Tự append session summary vào wiki/log.md
    const summary = context.getSessionSummary();
    await appendFile("wiki/log.md", formatLogEntry(summary));
  }
}
```

**Hooks cho wiki lint:**

```javascript
// Hook: pre-commit — lint wiki trước khi commit
{
  event: "pre_commit",
  action: async () => {
    const result = await exec("python3 scripts/wiki_check.py");
    if (result.exitCode !== 0) {
      return { block: true, message: "Wiki lint failed: " + result.stderr };
    }
  }
}
```

---

### 2.3 Skills (Phase 4.3) → Wiki cung cấp domain knowledge cho skills

> Ref: [docs/12-skills.md](docs/12-skills.md)

**Skill nói "cách làm", wiki nói "biết gì".** Kết hợp:

```markdown
# SKILL.md — Payment Feature Development

## Description
Dùng khi implement hoặc sửa features liên quan đến payment.

## Prerequisites
Đọc các wiki pages sau TRƯỚC KHI code:
- wiki/payments/payment-flow.md — business rules, flow overview
- wiki/payments/refund-policy.md — refund thresholds, approval rules
- wiki/conventions/api-naming.md — endpoint naming convention
- wiki/conventions/error-handling.md — error response format

## Reference Data
Khi cần exact specs:
- refs/api-specs/payments.yaml — existing endpoints, request/response
- refs/database/payments-tables.sql — table structure
- refs/contracts/payment-gateway-contract.md — 3rd party API limits

## Workflow
1. Đọc wiki pages liên quan (prerequisites ở trên)
2. Đọc refs/ cho exact specs
3. Implement theo conventions trong wiki
4. Test endpoint
5. ★ Writeback: cập nhật wiki page nếu có business rule mới
6. ★ Writeback: cập nhật refs/api-specs/ nếu thêm endpoint mới
```

**Skill + Wiki = agent vừa biết cách làm, vừa biết domain context.**

---

### 2.4 Multi-Agent Orchestration (Phase 4.4) → Wiki = shared knowledge base

> Ref: [docs/13-multi-agent.md](docs/13-multi-agent.md)

**Vấn đề multi-agent:** Mỗi agent có context riêng → làm sao share knowledge?

**Wiki giải quyết:**

```
┌──────────────────────────────────────────────────────────┐
│                    SHARED WIKI                            │
│                                                          │
│  wiki/index.md                                           │
│  wiki/architecture/tech-stack.md                         │
│  wiki/payments/payment-flow.md                           │
│  wiki/conventions/api-naming.md                          │
│  refs/api-specs/openapi.yaml                             │
│  refs/database/schema.sql                                │
│                                                          │
│                 ▲         ▲         ▲                    │
│                 │         │         │                    │
│    ┌────────────┤   ┌─────┤   ┌─────┤                    │
│    │            │   │     │   │     │                    │
│  Planner      Generator  Evaluator                       │
│  Agent        Agent      Agent                           │
│    │            │         │                              │
│  Đọc wiki →   Đọc wiki → Đọc wiki →                     │
│  tạo plan     code theo  verify theo                     │
│  chính xác    conventions business rules                 │
└──────────────────────────────────────────────────────────┘
```

**Anthropic's 3-agent architecture + Wiki:**

| Agent Role | Đọc wiki gì | Writeback gì |
|-----------|-------------|-------------|
| **Planner** | `index.md`, architecture pages, constraints | Plan decisions → `log.md` |
| **Generator** | Conventions, refs/ cho specs | Không writeback (code, không knowledge) |
| **Evaluator** | Business rules, test criteria | Evaluation findings → relevant wiki page |

**Wiki giải quyết "context isolation" của sub-agents:** Mỗi sub-agent chỉ cần đọc wiki pages relevant → có đủ context mà không cần share toàn bộ parent context.

---

## Layer 3: Safety & Validation

### 3.1 Action Verification (Phase 5.2) → Wiki chứa business rules để verify

> Ref: [docs/15-action-verification.md](docs/15-action-verification.md)

**Wiki pages chứa business rules = verification criteria:**

```
Agent tạo endpoint: POST /refunds với body { amount: 1000000, currency: "VND" }

Verification flow:
  1. Đọc wiki/payments/refund-policy.md
  2. Tìm rule: "Refund > 500K VND cần manager approval"
  3. Check: endpoint có require approval_token cho amount > 500K?
  4. Nếu không → REJECT action, explain rule, yêu cầu sửa
```

**Wiki-based verification vs hard-coded rules:**

| Approach | Ưu | Nhược |
|----------|---|-------|
| Hard-coded rules trong code | Fast, guaranteed | Rigid, cần redeploy khi rule thay đổi |
| Rules trong wiki | Flexible, LLM-readable, version-tracked | Slower (LLM phải đọc + interpret) |
| **Kết hợp** | Wiki = source of truth → generate hard-coded checks | Best of both |

**Pattern: Wiki → Generated Validation**

```
wiki/payments/refund-policy.md (source of truth)
  ↓ LLM reads rules
  ↓ Generates validation code
refs/validation/refund-rules.py (generated, deterministic)
  ↓ Hook chạy validation code
  ↓ Pass/Fail
```

---

### 3.2 Wiki Lint = Health Check cho Knowledge Base

> Ref: [LLM_WIKI_GUIDE.md Section 5.3](LLM_WIKI_GUIDE.md)

Wiki lint hoạt động như **quality gate trong harness validation layer:**

| Lint Check | Tương đương trong Harness |
|-----------|--------------------------|
| Index consistency | Schema validation — mọi page đều được track |
| Internal links | Reference integrity — không có dangling pointers |
| Stale detection | Drift detection — knowledge còn up-to-date? |
| Factual contradictions | Conflict detection — wiki pages không mâu thuẫn |

---

## Layer 4: Observability & CI/CD

### 4.1 Logging (Phase 6.1) → wiki/log.md = structured decision log

> Ref: [docs/18-logging-tracing.md](docs/18-logging-tracing.md)

**Harness cần 2 loại logs:**

```
1. Execution traces (từ Phase 6.1):
   → Raw traces: mỗi LLM call, tool call, token usage
   → Technical, high-frequency, machine-readable
   → Phục vụ debugging, performance tuning

2. Decision log (wiki/log.md):
   → Compiled decisions: mỗi quyết định quan trọng
   → Human-readable, low-frequency, meaningful
   → Phục vụ knowledge trail, audit, context cho future sessions
```

**Wiki log.md bổ sung cho execution traces:**

| Tiêu chí | Execution Traces | wiki/log.md |
|----------|-----------------|-------------|
| Granularity | Mỗi API call | Mỗi quyết định/sự kiện quan trọng |
| Format | JSON, OpenTelemetry spans | Markdown, human-readable |
| Volume | Hàng nghìn entries/session | 1-5 entries/session |
| Audience | DevOps, debugging | Team, future agents |
| Retention | Days-weeks | Permanent (Git versioned) |
| Mục đích | "Bước nào fail?" | "Tại sao quyết định X?" |

---

### 4.2 CI/CD (Phase 6.3) → Wiki lint scripts = quality gates

> Ref: [docs/20-cicd-integration.md](docs/20-cicd-integration.md)

**Wiki lint tích hợp vào CI pipeline:**

```yaml
# .github/workflows/wiki-quality.yml
name: Wiki Quality Gate

on:
  push:
    paths:
      - 'wiki/**'
      - 'refs/**'
      - 'raw/**'

jobs:
  wiki-lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      # Deterministic checks (0 LLM tokens)
      - name: Index consistency
        run: python3 scripts/wiki_check.py
      
      - name: Raw manifest check
        run: python3 scripts/raw_manifest_check.py
      
      - name: Provenance check
        run: python3 scripts/provenance_check.py
      
      - name: Stale detection
        run: python3 scripts/stale_report.py
      
      # Gate: block merge nếu wiki broken
      - name: Fail if issues
        run: |
          if [ -f wiki_issues.txt ]; then
            echo "❌ Wiki quality check failed"
            cat wiki_issues.txt
            exit 1
          fi
```

**Wiki quality metrics tích hợp vào LLM Readiness Harness:**

| Readiness Dimension (từ paper) | Wiki Metric |
|-------------------------------|-------------|
| **Accuracy** | Provenance valid — mỗi claim có source backing |
| **Freshness** | Stale pages = 0 — không có outdated knowledge |
| **Completeness** | Orphan pages = 0 — mọi page linked |
| **Consistency** | Contradiction count = 0 — không có mâu thuẫn |

---

## Layer 5: Advanced Patterns

### 5.1 Long-Running Sessions (Phase 7.1) → Wiki persist context qua sessions

> Ref: [docs/21-long-running-sessions.md](docs/21-long-running-sessions.md)

**Đây là nơi wiki giải quyết bài toán cốt lõi nhất của long-running agents: context không liên tục qua sessions.**

```
KHÔNG CÓ wiki:
  Session 1: Agent biết A, B, C → kết thúc
  Session 2: Agent quên A, B, C → compaction summary (lossy) → biết A', B' (mất C)
  Session 3: Agent chỉ biết A', B' → drift xa dần khỏi ground truth

CÓ wiki:
  Session 1: Agent biết A, B, C → writeback vào wiki → kết thúc
  Session 2: Agent đọc wiki → biết A, B, C (lossless) → tiếp tục
  Session 3: Agent đọc wiki → vẫn biết A, B, C + D, E từ session 2
```

**Sprint-based decomposition + Wiki:**

```
Long task: "Build e-commerce payment system"

Sprint 1: Design → wiki/payments/payment-flow.md (decisions)
  ↓ context reset
Sprint 2: Implement API → đọc wiki → biết design decisions
  ↓ context reset  
Sprint 3: Implement webhook → đọc wiki → biết API đã tạo
  ↓ context reset
Sprint 4: Testing → đọc wiki → biết toàn bộ flow, rules, specs

Mỗi sprint KHÔNG cần replay history — wiki là checkpoint knowledge.
```

**Wiki vs Compaction vs Context Resets:**

| Kỹ thuật | Giữ được gì | Mất gì |
|---------|-------------|--------|
| **Compaction** | Summary của history (lossy) | Detail, nuance, specific decisions |
| **Context Reset** | Không giữ gì (bắt đầu lại) | Mọi thứ từ session trước |
| **Wiki + Context Reset** | Compiled knowledge (lossless) | Chỉ mất raw conversation |

---

### 5.2 Self-Improvement (Phase 7.2) → Wiki = target của procedural memory loop

> Ref: [docs/22-self-improvement.md](docs/22-self-improvement.md)

**Self-improvement loop + Wiki:**

```
Agent thực hiện task
    ↓
Thành công hoặc thất bại
    ↓
Rút ra bài học (pattern/anti-pattern)
    ↓
★ Writeback vào wiki:
    - Pattern mới → wiki/conventions/ hoặc SKILL.md
    - Anti-pattern → wiki/anti-patterns/
    - Decision rationale → wiki/{topic}/page.md
    ↓
Session sau: agent đọc wiki → tránh lặp lỗi, áp dụng pattern
```

**Wiki vs AGENTS.md cho self-improvement:**

| Target | Khi nào |
|--------|---------|
| **AGENTS.md** | Rules ngắn, universal (áp dụng mọi task) |
| **SKILL.md** | Workflow cụ thể (áp dụng cho 1 loại task) |
| **Wiki page** | Domain knowledge, decisions, rationale (context cho nhiều tasks) |

**Ví dụ self-improvement writeback:**

```
Agent deploy sai vì quên set env variable DATABASE_URL.

Writeback options:
  1. AGENTS.md: "Luôn check env variables trước khi deploy" → quá generic
  2. SKILL.md (deploy): "Step 3: Verify env vars: DATABASE_URL, REDIS_URL, API_KEY" → ✅ procedural
  3. Wiki (wiki/ops/env-variables.md): "Lý do cần DATABASE_URL, default values, history" → ✅ knowledge
  
Best: 2 + 3 — skill có step cụ thể, wiki có context tại sao
```

---

## Tổng kết: Khi nào dùng wiki ở đâu trong harness

| Harness Phase | Wiki Component | Bắt buộc? | Impact |
|--------------|---------------|:---------:|:------:|
| 1.1 System Prompt | Wiki thay thế knowledge section | Khuyến khích | ⭐⭐⭐⭐ |
| 1.2 Context Window | Wiki = external storage, giảm context load | Khuyến khích | ⭐⭐⭐⭐ |
| 1.3 Progressive Disclosure | `index.md` → pages → refs = 3-layer disclosure | ★ Rất phù hợp | ⭐⭐⭐⭐⭐ |
| 2.1 Memory | Wiki = semantic memory layer | ★ Core use case | ⭐⭐⭐⭐⭐ |
| 2.2 RAG | Wiki thay RAG (< 100 docs) hoặc bổ sung RAG | Tùy scale | ⭐⭐⭐⭐ |
| 2.3 State Management | `log.md` = decision trail | Hữu ích | ⭐⭐⭐ |
| 4.1 Agent Loop | Đọc wiki đầu session, writeback cuối session | Khuyến khích | ⭐⭐⭐⭐ |
| 4.2 Hooks | Auto-writeback hook, lint hook | Optional | ⭐⭐⭐ |
| 4.3 Skills | Wiki cung cấp domain knowledge cho skills | ★ Rất phù hợp | ⭐⭐⭐⭐⭐ |
| 4.4 Multi-Agent | Wiki = shared knowledge base | ★ Core use case | ⭐⭐⭐⭐⭐ |
| 5.2 Action Verification | Wiki business rules → verification criteria | Hữu ích | ⭐⭐⭐ |
| 6.1 Logging | `log.md` bổ sung execution traces | Hữu ích | ⭐⭐⭐ |
| 6.3 CI/CD | Wiki lint = quality gates | Optional | ⭐⭐⭐ |
| 7.1 Long-Running Sessions | Wiki persist context qua sessions | ★ Core use case | ⭐⭐⭐⭐⭐ |
| 7.2 Self-Improvement | Wiki = target của procedural memory loop | Khuyến khích | ⭐⭐⭐⭐ |

**4 Core Use Cases (★):** Progressive Disclosure, Semantic Memory, Multi-Agent Shared Knowledge, Long-Running Session Persistence.

---

## Tài liệu tham khảo

| Nguồn | Nội dung |
|-------|----------|
| [LLM_WIKI_GUIDE.md](LLM_WIKI_GUIDE.md) | Hướng dẫn chi tiết LLM Wiki pattern |
| [harness.md](harness.md) | Tổng quan Harness Engineering |
| [docs/01-system-prompt.md](docs/01-system-prompt.md) — [docs/26-future-directions.md](docs/26-future-directions.md) | 26 docs chi tiết từng harness component |
| [Karpathy's LLM Wiki Gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) | Idea gốc |
| [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Context resets, sprint contracts |

---

*Tài liệu này tổng hợp ngày 7/4/2026. Wiki pattern mapping dựa trên 26 harness component docs và LLM Wiki Guide.*
