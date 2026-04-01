# Memory — Bộ nhớ dài hạn cho Agent

> **Phase 2.1** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Context Engineering** — quyết định "model biết gì"
>
> Nguồn: GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), Focus Agent [arxiv:2601.07190](https://arxiv.org/abs/2601.07190), MemoryOS [arxiv:2506.06326](https://arxiv.org/abs/2506.06326), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), MemGPT/Letta, Mem0, Anthropic, Karpathy

---

## Mục lục

1. [Memory là gì trong bối cảnh Agent?](#1-memory-là-gì-trong-bối-cảnh-agent)
2. [Tại sao Memory là Phase 2.1?](#2-tại-sao-memory-là-phase-21)
3. [Phân loại Memory — Taxonomy](#3-phân-loại-memory--taxonomy)
4. [Working Memory — Bộ nhớ làm việc (trong context)](#4-working-memory--bộ-nhớ-làm-việc-trong-context)
5. [Episodic Memory — Bộ nhớ trải nghiệm](#5-episodic-memory--bộ-nhớ-trải-nghiệm)
6. [Semantic Memory — Bộ nhớ tri thức](#6-semantic-memory--bộ-nhớ-tri-thức)
7. [Procedural Memory — Bộ nhớ kỹ năng](#7-procedural-memory--bộ-nhớ-kỹ-năng)
8. [Hierarchical Memory Architecture — Pattern tổng hợp](#8-hierarchical-memory-architecture--pattern-tổng-hợp)
9. [Memory across Sessions — Handoff & Persistence](#9-memory-across-sessions--handoff--persistence)
10. [Memory Management — Ghi, quên, nén, trích xuất](#10-memory-management--ghi-quên-nén-trích-xuất)
11. [Industry Implementations — Thực tế đang làm gì](#11-industry-implementations--thực-tế-đang-làm-gì)
12. [Thực hành: Thiết kế Memory cho Agent](#12-thực-hành-thiết-kế-memory-cho-agent)
13. [Anti-patterns](#13-anti-patterns)
14. [Nguồn tham khảo](#14-nguồn-tham-khảo)

---

## 1. Memory là gì trong bối cảnh Agent?

### Định nghĩa

> **Memory** = khả năng agent **lưu trữ, tổ chức, và truy xuất** thông tin vượt ra ngoài context window hiện tại — bao gồm kinh nghiệm quá khứ, tri thức đã học, và trạng thái persistent.

LLM thuần túy **không có memory**. Mỗi request là một slate trắng — model chỉ "biết" những gì nằm trong context window hiện tại. Memory trong harness engineering là **infrastructure bao quanh model** giúp nó "nhớ".

### Phép ẩn dụ: Bộ não con người

```
Bộ nhớ con người                    Agent Memory
─────────────────────               ──────────────────────
Working memory (7±2 items)     →    Context window (active tokens)
  "Đang nghĩ gì ngay bây giờ"        "Model đang xử lý gì"

Episodic memory                →    Execution traces, past sessions
  "Hôm qua tôi đã làm gì"           "Session trước agent đã code gì"

Semantic memory                →    Knowledge base, docs, RAG
  "Thủ đô Pháp là Paris"             "API endpoint nhận POST request"

Procedural memory              →    Skills, learned patterns
  "Cách đi xe đạp"                   "Cách deploy service lên AWS"
```

### Karpathy's analogy mở rộng

> **"LLM = CPU. Context window = RAM. Bạn = hệ điều hành."**
> — Andrej Karpathy

Mở rộng cho memory:

```
LLM = CPU              → Xử lý thông tin
Context window = RAM   → Bộ nhớ tạm, nhanh, giới hạn
Memory system = SSD    → Bộ nhớ lâu dài, lớn hơn, chậm hơn
Harness = OS           → Quản lý swap giữa RAM ↔ SSD

Như OS swap memory giữa RAM và disk,
harness swap thông tin giữa context window và external storage.
```

---

## 2. Tại sao Memory là Phase 2.1?

### Mối liên hệ với Phase 1

```
Phase 1.1: System Prompt     → Agent biết "mình là ai" (static)
Phase 1.2: Context Window    → Agent biết "giới hạn nhớ bao nhiêu"
Phase 1.3: Progressive Disc. → Agent biết "load gì khi nào"
Phase 2.1: Memory            → Agent biết "mình đã trải qua gì" ← BẠN ĐANG Ở ĐÂY
```

Memory giải quyết 3 vấn đề mà Phase 1 đặt ra nhưng chưa trả lời:

| Vấn đề từ Phase 1 | Memory giải quyết |
|-------------------|-------------------|
| **Context rot** (1.2) — Context dài → quality giảm | Memory nén + lưu trữ bên ngoài, context luôn gọn |
| **Context resets** (1.2) — Session mới, agent "quên hết" | Memory persist qua sessions, agent "nhớ" |
| **Self-modifying skills** (1.3) — Agent cải thiện skills | Memory lưu experiences → feed back vào skills |

### Tại sao không phải RAG trước?

RAG (Phase 2.2) phụ thuộc vào memory: agent cần biết **khi nào retrieve** và **nhớ gì đã retrieve trước đó**. Memory là prerequisite cho RAG hiệu quả.

```
Memory (2.1) → cung cấp context cho → RAG (2.2) → cung cấp knowledge cho → State Management (2.3)
```

---

## 3. Phân loại Memory — Taxonomy

### 3.1 Theo cognitive science (Endel Tulving, 1972 — adapted for AI)

```
                        Agent Memory
                            │
            ┌───────────────┼───────────────┐
            ▼               ▼               ▼
      DECLARATIVE      PROCEDURAL      META-COGNITIVE
      (biết cái gì)    (biết làm gì)   (biết về chính mình)
            │                │               │
      ┌─────┴─────┐         │               │
      ▼           ▼         ▼               ▼
  Semantic    Episodic    Skills         Self-reflection
  (facts)     (events)   (patterns)     (what I'm good/bad at)
```

### 3.2 Theo engineering (thực tế triển khai)

| Loại | Nội dung | Storage | Lifetime | Ví dụ |
|------|----------|---------|----------|-------|
| **Working** | Đang xử lý ngay | Context window | 1 turn/session | Current task, recent messages |
| **Short-term** | Recent history | Context + summary | 1 session | Conversation history, compacted |
| **Episodic** | Past experiences | Files, DB | Cross-session | Execution traces, past trajectories |
| **Semantic** | Facts & knowledge | Vector DB, docs | Persistent | API docs, codebase structure |
| **Procedural** | How-to patterns | Skills, AGENTS.md | Persistent | Coding patterns, deployment steps |

### 3.3 Theo GEMS paper (research taxonomy, 2026)

> GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088) phân biệt 2 dạng memory:

```
┌─── Factual States (giữ raw) ──────────────────────┐
│  • Generated artifacts (images, code, configs)     │
│  • User prompts gốc                                │
│  • Verification feedback (test results, errors)    │
│  → Cần giữ nguyên để reference, so sánh, rollback │
└────────────────────────────────────────────────────┘

┌─── Experiential Summaries (nén) ───────────────────┐
│  • Raw reasoning traces → compressed "Experiences" │
│  • Chỉ giữ: quyết định + kết quả + patterns       │
│  → Nén = +2.5 điểm so với giữ full traces          │
│  → More information ≠ better                        │
└────────────────────────────────────────────────────┘
```

**Key insight:** Không phải mọi thứ đều cần lưu giống nhau. Artifacts raw cần giữ nguyên, nhưng reasoning traces nên **nén thành structured experiences**.

---

## 4. Working Memory — Bộ nhớ làm việc (trong context)

### Định nghĩa

> **Working memory** = phần context window mà agent đang **tích cực sử dụng** để xử lý task hiện tại. Tương đương RAM đang active.

### Cấu trúc working memory điển hình

```
Context Window (ví dụ: 200K tokens)
┌──────────────────────────────────────────────────┐
│  [System prompt]           ~500 tokens (fixed)   │
│  [AGENTS.md]               ~1,000 tokens (fixed) │
│  [Active skill]            ~500 tokens (if any)  │
│  [Tool definitions]        ~3,000 tokens (fixed) │
│  ───────────────── Working Memory ────────────── │
│  [Compacted summary]       ~1,500 tokens         │
│  [Recent 3-5 turns]        ~5,000 tokens         │
│  [Current task context]    ~2,000 tokens         │
│  [Tool results]            ~3,000 tokens         │
│  [User's current message]  ~500 tokens           │
│  ─────────────────────────────────────────────── │
│  [Space for response]      ~remaining tokens     │
└──────────────────────────────────────────────────┘

Working memory = everything between the fixed headers and response
```

### Quản lý working memory — 3 strategies

| Strategy | Mô tả | Phù hợp khi |
|----------|--------|-------------|
| **FIFO (Queue)** | Xóa turns cũ nhất khi context đầy | Simple tasks, short sessions |
| **Importance-based** | Score mỗi turn, giữ high-importance | Complex tasks, nhiều context |
| **Agent-controlled** | Agent tự quyết prune (Focus Agent) | Long-running, autonomous agents |

> **Focus Agent** [arxiv:2601.07190](https://arxiv.org/abs/2601.07190): Agent tự manage working memory qua START_FOCUS → EXPLORE → COMPLETE_FOCUS → WITHDRAW. Giảm 22.7% tokens mà giữ accuracy. Xem chi tiết tại [Phase 1.2: Context Window Management](02-context-window-management.md).

### Working memory ≠ toàn bộ memory

```
Sai lầm phổ biến: coi context window = toàn bộ memory của agent
  → Khi context reset, agent "mất trí nhớ"

Đúng: context window = working memory (RAM)
  → Memory hệ thống bao gồm cả external storage (SSD)
  → Context reset chỉ xóa RAM, SSD vẫn còn
  → Agent đọc lại từ SSD khi bắt đầu session mới
```

---

## 5. Episodic Memory — Bộ nhớ trải nghiệm

### Định nghĩa

> **Episodic memory** = bộ nhớ về **các sự kiện cụ thể** agent đã trải qua — khi nào, làm gì, kết quả ra sao. Tương đương "nhật ký" của agent.

### Tại sao episodic memory quan trọng?

```
Agent KHÔNG CÓ episodic memory:
  Session 1: Debug DB connection bug → tìm ra fix sau 20 phút
  Session 2: Gặp bug tương tự → lại mất 20 phút debug từ đầu
  Session 3: Gặp bug tương tự → LẠI mất 20 phút...

Agent CÓ episodic memory:
  Session 1: Debug DB connection bug → lưu experience
  Session 2: Gặp bug tương tự → recall experience → fix trong 30 giây
  Session 3: Gặp bug tương tự → instant recall → 10 giây
```

### Cấu trúc 1 episodic memory entry

```yaml
# Mỗi episode = 1 structured record
- timestamp: "2026-03-31T14:30:00Z"
  task: "Fix database connection pool exhaustion"
  context:
    files_modified: ["src/db/pool.ts", "src/config.ts"]
    error_messages: ["ECONNREFUSED", "Pool exhausted"]
  actions_taken:
    - "Checked connection pool config → max_connections: 5"
    - "Identified: async queries not releasing connections"
    - "Fix: Added connection.release() in finally block"
  outcome: "success"
  duration: "12 minutes"
  key_insight: "Always release DB connections in finally/cleanup blocks"
  tags: ["database", "connection-pool", "resource-leak"]
```

### 3 levels of episodic memory

```
Level 1: RAW TRACES (tất cả interactions)
  • Mọi tool call, mọi response, mọi error
  • Kích thước: lớn (hàng chục ngàn tokens/session)
  • Dùng cho: debugging, audit, replay

Level 2: STRUCTURED EPISODES (tóm tắt có cấu trúc)
  • Task, actions, outcome, insights
  • Kích thước: nhỏ (vài trăm tokens/episode)
  • Dùng cho: recall, learning, pattern matching

Level 3: COMPRESSED EXPERIENCES (nén thành patterns)
  • "DB connection bugs thường do: missing release, wrong pool size"
  • Kích thước: rất nhỏ (vài dòng)
  • Dùng cho: quick reference, skill update
```

### GEMS: Hierarchical episodic compression (evidence)

> GEMS paper [arxiv:2603.28088](https://arxiv.org/abs/2603.28088) chứng minh Level 3 > Level 1:

```
Ablation study trên multimodal generation:
  • Full raw traces (Level 1):    Base score
  • Structured episodes (Level 2): +7.5 điểm
  • Compressed experiences (L3):   +9.0 điểm (+2.5 vs Level 2)

→ Nén TĂNG performance vì:
  • Giảm noise (failed attempts, debug logs)
  • Tập trung vào patterns + outcomes
  • Ít tokens → ít attention dilution
```

### Synergy: Episodic memory cho lifelong evolution

> Synergy paper [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) mở rộng episodic memory thành **experience-centered learning**:

```
Traditional episodic:
  Lưu episodes → retrieve khi relevant → inject vào context

Synergy evolution:
  1. Thu thập trajectory (episode đầy đủ)
  2. Đánh giá trajectory (reward signal)
  3. Rewarded trajectories → persistent experience store
  4. Inference time: PROACTIVE recall — không cần explicit query
     → Agent tự "nhớ lại" kinh nghiệm thành công
     → Behavior cải thiện liên tục qua experience, không cần retrain

Key difference: PROACTIVE recall vs REACTIVE retrieval
  • Reactive: user hỏi → agent search → find
  • Proactive: agent tự detect tình huống tương tự → tự recall
```

---

## 6. Semantic Memory — Bộ nhớ tri thức

### Định nghĩa

> **Semantic memory** = bộ nhớ về **facts và knowledge** tổng quát — không gắn với sự kiện cụ thể. Tương đương "sách giáo khoa" của agent.

### Ví dụ

```
Episodic: "Hôm qua tôi fix bug ở file pool.ts bằng cách thêm finally block"
Semantic: "PostgreSQL connection pools nên set max_connections = 20 cho production"

Episodic: "Lần trước deploy lên AWS mất 2 giờ vì IAM permissions"
Semantic: "AWS ECS tasks cần task execution role với ecr:GetDownloadUrlForLayer"
```

### Semantic memory sources

| Source | Ví dụ | Update frequency |
|--------|-------|-----------------|
| **AGENTS.md / CLAUDE.md** | "Dùng pnpm, không npm" | Manual, by team |
| **Documentation** | API docs, architecture docs | Periodic |
| **Codebase structure** | Folder layout, module dependencies | Real-time (git) |
| **Knowledge base** | Company wiki, onboarding docs | Periodic |
| **Extracted facts** | Facts distilled từ episodic memory | Continuous |

### Semantic memory ↔ Episodic memory: Knowledge extraction

```
Quy trình trích xuất knowledge từ experience:

  Episodic (nhiều episodes):
    Episode 1: "Deploy failed → forgot to set env vars"
    Episode 2: "Deploy failed → env vars missing in staging"
    Episode 3: "Deploy failed → .env.example not updated"

       │ Pattern detection
       ▼

  Semantic (1 fact):
    "Trước khi deploy, LUÔN verify .env.example matches actual env vars"

       │ Encode into memory
       ▼

  Procedural (1 skill update):
    SKILL.md += "Pre-deploy checklist: verify .env.example"
```

> **Insight:** Episodic → Semantic → Procedural là **pipeline tự nhiên** của memory consolidation. Agent quan sát patterns trong experiences → trích xuất facts → encode thành skills.

---

## 7. Procedural Memory — Bộ nhớ kỹ năng

### Định nghĩa

> **Procedural memory** = bộ nhớ về **cách làm** — workflows, patterns, best practices. Tương đương "muscle memory" — agent biết làm mà không cần suy nghĩ lại từ đầu.

### Procedural memory trong harness engineering

```
┌───────────────────────────────────────────────────────┐
│  PROCEDURAL MEMORY = SKILLS + AGENTS.md + PATTERNS    │
│                                                        │
│  Explicit:                                             │
│    • SKILL.md files (Phase 1.3)                       │
│    • AGENTS.md conventions                             │
│    • Workflows/playbooks                               │
│                                                        │
│  Implicit (learned from experience):                   │
│    • "Khi test fail → đọc error message trước,        │
│       không đọc toàn bộ test file"                    │
│    • "FastAPI endpoint → luôn tạo Pydantic model      │
│       trước khi viết route"                            │
│    • "Bug report → reproduce → isolate → fix → test"  │
└───────────────────────────────────────────────────────┘
```

### Self-improving procedural memory

Đã giới thiệu ở Phase 1.3 (Progressive Disclosure) — ở đây mở rộng chi tiết:

```
Loop cải thiện procedural memory:

  1. OBSERVE: Agent thực hiện task, gặp pattern mới
  2. EVALUATE: Outcome tốt hay xấu?
  3. ENCODE: Nếu tốt → thêm vào SKILL.md / AGENTS.md
            Nếu xấu → thêm vào anti-patterns
  4. RECALL: Lần sau gặp tình huống tương tự → load skill
  5. REFINE: Điều chỉnh dựa trên context mới

  ┌──────────────────────────────────────┐
  │          ┌─► OBSERVE                  │
  │          │       │                    │
  │      REFINE     ▼                    │
  │          │   EVALUATE                │
  │          │       │                    │
  │          └── RECALL ◄── ENCODE       │
  └──────────────────────────────────────┘
```

### Procedural memory vs Instructions

| | Instructions (Phase 1.1) | Procedural Memory (Phase 2.1) |
|---|---|---|
| **Nguồn** | Người viết (static) | Agent tự học + người viết |
| **Update** | Manual | Continuous (self-improving) |
| **Scope** | Broad rules | Specific patterns |
| **Ví dụ** | "Use TypeScript strict" | "Khi dùng zod v3.24, phải import z from 'zod'" |

---

## 8. Hierarchical Memory Architecture — Pattern tổng hợp

### 8.1 The 3-Layer Architecture (Production Pattern 2026)

Đã giới thiệu sơ lược ở Phase 1.2 — ở đây là pattern đầy đủ:

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 1: WORKING MEMORY (context window)               │
│  ────────────────────────────────────                   │
│  Format: Raw tokens trong context window                │
│  Content:                                                │
│    • System prompt + AGENTS.md                          │
│    • Recent 3-5 turns (raw)                             │
│    • Current task state                                  │
│    • Active tool results                                 │
│  Lifetime: current turn/session                          │
│  Access: instant (đã trong context)                     │
│  Cost: tokens consumed = $                               │
│                                                          │
│  Capacity: giới hạn bởi context window                  │
│  Management: compaction, pruning (Phase 1.2)            │
├─────────────────────────────────────────────────────────┤
│  LAYER 2: RECALL MEMORY (external, fast access)         │
│  ──────────────────────────────────────                  │
│  Format: Structured files, JSON, summaries              │
│  Content:                                                │
│    • Living summary of past sessions                    │
│    • Compressed episodes (structured experiences)       │
│    • Key decisions and outcomes                           │
│    • Progress logs (claude-progress.txt pattern)        │
│  Lifetime: cross-session (persistent files)              │
│  Access: agent reads on-demand (1 tool call)            │
│  Cost: 1 tool call + tokens to inject                    │
│                                                          │
│  Capacity: limited by file size + injection budget       │
│  Management: periodic consolidation + pruning            │
├─────────────────────────────────────────────────────────┤
│  LAYER 3: ARCHIVAL MEMORY (external, deep storage)      │
│  ──────────────────────────────────────                  │
│  Format: Vector DB, knowledge graphs, large files       │
│  Content:                                                │
│    • Full execution traces (for audit)                  │
│    • Project documentation (RAG-ready)                  │
│    • Historical patterns and solutions                   │
│    • Codebase embeddings                                 │
│  Lifetime: persistent (database/storage)                │
│  Access: search/retrieval (multiple tool calls)         │
│  Cost: retrieval latency + embedding cost                │
│                                                          │
│  Capacity: practically unlimited                         │
│  Management: indexing, garbage collection, TTL           │
└─────────────────────────────────────────────────────────┘
```

### 8.2 Data flow giữa các layers

```
  INPUT                                        OUTPUT
    │                                             ▲
    ▼                                             │
┌──────────────────────────────────────────────────────┐
│              LAYER 1: WORKING MEMORY                  │
│  ┌─────┐  ┌──────────┐  ┌───────────┐  ┌─────────┐ │
│  │Prompt│  │ History  │  │Tool results│  │Response │ │
│  └──┬──┘  └────┬─────┘  └─────┬─────┘  └────┬────┘ │
│     │          │              │               │      │
│     │    ┌─────▼──────────────▼───────┐       │      │
│     │    │  COMPACTION (summary)     │       │      │
│     │    └─────────┬─────────────────┘       │      │
│     │              │ save                     │      │
└─────┼──────────────┼─────────────────────────┼──────┘
      │    ┌─────────▼─────────────────┐       │
      │    │  LAYER 2: RECALL MEMORY   │       │
      │    │  progress.txt, episodes   │───────┘
      │    └─────────┬─────────────────┘  recall
      │              │ archive
      │    ┌─────────▼─────────────────┐
      │    │  LAYER 3: ARCHIVAL        │
      │    │  Vector DB, full traces   │
      │    └───────────────────────────┘
```

### 8.3 MemoryOS: OS-inspired architecture (research)

> **MemoryOS** [arxiv:2506.06326](https://arxiv.org/abs/2506.06326) triển khai memory management theory kiểu OS:

```
MemoryOS Architecture:
  ┌─── STM (Short-Term Memory) ───────────────┐
  │ Conversational cache                        │
  │ FIFO-based dialogue chain                   │
  │ = Working memory trong harness              │
  └──────────┬──────────────────────────────────┘
             │ heat-based promotion
  ┌──────────▼──────────────────────────────────┐
  │ MTM (Mid-Term Memory)                        │
  │ Segmented pages, grouped by topic/session    │
  │ Heat score = recency × frequency × duration  │
  │ = Recall memory trong harness                │
  └──────────┬──────────────────────────────────┘
             │ threshold promotion
  ┌──────────▼──────────────────────────────────┐
  │ LPM (Long-Term Personal Memory)              │
  │ Persistent personas, traits, preferences     │
  │ = Archival + procedural memory               │
  └─────────────────────────────────────────────┘

Key insight: HEAT SCORE quyết định promotion
  • High heat = frequently accessed, recent, long-duration
    → Keep in MTM (fast access)
  • Low heat = old, rarely accessed
    → Demote or garbage collect
```

---

## 9. Memory across Sessions — Handoff & Persistence

### 9.1 Vấn đề: Amnesiac sessions

```
Session 1: Agent code 300 dòng, fix 5 bugs, setup CI
           → Session kết thúc
                │
                ▼ (context reset)
Session 2: Agent bắt đầu với context TRẮNG
           → "Tôi là ai? Project gì? Đã làm gì?"
           → Phải đọc lại tất cả từ đầu

Cost:
  • Re-orientation: 5-10 phút mỗi session
  • Risk: Agent re-do work đã làm
  • Frustration: User phải re-explain context
```

### 9.2 Giải pháp: File-based memory persistence

Đã giới thiệu ở Phase 1.2 (handoff artifacts) — ở đây mở rộng thành memory system đầy đủ:

```
project/
├── .memory/                        ← Memory directory
│   ├── progress.md                 ← Living progress log (Layer 2)
│   ├── episodes/                   ← Structured episodes
│   │   ├── 2026-03-30-auth.yaml   ← Episode: implemented auth
│   │   ├── 2026-03-31-db.yaml    ← Episode: fixed DB pool
│   │   └── ...
│   ├── decisions.md                ← Key architectural decisions
│   ├── patterns.md                 ← Learned patterns (extracted)
│   └── failures.md                 ← Anti-patterns từ experience
│
├── AGENTS.md                       ← Procedural memory (global)
├── CLAUDE.md                       ← Procedural memory (Claude-specific)
│
└── docs/
    └── architecture.md             ← Semantic memory (knowledge)
```

### 9.3 Orientation Protocol (Enhanced)

Mở rộng từ Anthropic's pattern (Phase 1.2), tích hợp memory:

```
Mỗi session mới, agent thực hiện:

  1. IDENTITY RECALL
     $ cat AGENTS.md                    ← "Tôi là ai, làm gì"

  2. PROGRESS RECALL
     $ cat .memory/progress.md          ← "Đã làm gì trước đó"
     $ git log --oneline -20            ← "Commits gần đây"

  3. EPISODE RECALL (if relevant)
     $ ls .memory/episodes/             ← "Có episodes nào liên quan?"
     $ cat .memory/episodes/relevant.yaml

  4. DECISION RECALL
     $ cat .memory/decisions.md         ← "Quyết định kiến trúc đã chọn"

  5. PATTERN RECALL
     $ cat .memory/patterns.md          ← "Patterns đã học"

  6. ENVIRONMENT VERIFY
     $ bash init.sh                     ← "Verify everything works"
     $ pnpm test                        ← "Smoke test"

  7. TASK SELECTION
     $ cat features.json | jq '.[] | select(.passes==false)'
     → Chọn task tiếp theo

→ Total orientation: ~2,000-5,000 tokens
→ Agent starts session với ~80% context of previous session
```

### 9.4 CLAUDE.md as Persistent Memory

Anthropic's memory hierarchy (cập nhật 2026):

```
┌─── Level 1: User Memory ────────────────────────────┐
│  ~/.claude/CLAUDE.md                                  │
│  "Trả lời tiếng Việt"                                │
│  "Prefer functional over OOP"                        │
│  "Dùng Neovim keybindings"                           │
│                                                       │
│  → Persist across ALL projects, all sessions         │
│  → User's permanent preferences                      │
└───────────────────────────────────────────────────────┘

┌─── Level 2: Project Memory ─────────────────────────┐
│  ./.claude/CLAUDE.md                                  │
│  "Next.js 14 + tRPC + Tailwind v4"                   │
│  "pnpm run test:watch cho unit tests"                │
│  "API routes dùng Zod validation"                    │
│                                                       │
│  → Persist across all sessions within project        │
│  → Committed to git, shared with team                │
└───────────────────────────────────────────────────────┘

┌─── Level 3: Machine Memory ─────────────────────────┐
│  ./CLAUDE.local.md                                    │
│  "Local Postgres: localhost:5432/myapp_dev"           │
│  "API key test: LOCAL_TEST_KEY"                       │
│                                                       │
│  → Persist across sessions on THIS machine           │
│  → Gitignored, machine-specific                      │
└───────────────────────────────────────────────────────┘

┌─── Level 4: Auto Memory (Dynamic) ─────────────────┐
│  Claude tự học từ interactions:                       │
│  "User hay dùng async/await thay Promise.then()"     │
│  "Khi fix bug, user muốn thấy test trước"            │
│                                                       │
│  → Automatically captured + updated                  │
│  → Managed via /memory command                       │
│  → Auto-dream: periodically optimized + deduped      │
└───────────────────────────────────────────────────────┘
```

---

## 10. Memory Management — Ghi, quên, nén, trích xuất

### 10.1 Write Policy — Ghi gì vào memory?

Không phải mọi interaction đều đáng nhớ. Memory policies:

```
ALWAYS WRITE:
  ✅ Architectural decisions (và lý do)
  ✅ Bugs found + root cause + fix
  ✅ User preferences discovered during work
  ✅ Environment-specific configs
  ✅ Successful patterns (reusable approaches)
  ✅ Failed approaches (để không lặp lại)

NEVER WRITE:
  ❌ Raw debug logs (quá noisy)
  ❌ Intermediate failed attempts (unless pattern)
  ❌ Obvious facts model đã biết
  ❌ Sensitive data (passwords, keys, PII)
  ❌ Temporary workarounds (sẽ bị remove)

CONDITIONALLY WRITE:
  ⚠️ Code snippets → chỉ khi novel hoặc non-obvious
  ⚠️ Test results → chỉ khi reveals pattern
  ⚠️ Error messages → chỉ khi lặp lại
```

### 10.2 Forgetting — Tại sao cần quên?

> **"Forgetting is a feature, not a bug."** — A memory that never forgets becomes useless noise.

```
Tại sao cần quên:

  1. NOISE REDUCTION
     Memory tích lũy → signal-to-noise ratio giảm
     → Agent recall irrelevant info → performance drop

  2. CONTEXT BUDGET
     Càng nhiều memory inject → càng ít space cho reasoning
     → Diminishing returns khi memory quá lớn

  3. STALE INFORMATION
     "API endpoint: POST /v1/users"  ← 6 tháng trước
     "API endpoint: POST /v2/users"  ← hiện tại
     → Nếu không quên, agent dùng endpoint cũ

  4. PRIVACY & COMPLIANCE
     GDPR: "right to be forgotten"
     → Cần mechanism xóa user data từ memory
```

### 10.3 Decay & Consolidation

```
Memory Lifecycle:

  CREATE            ACTIVE            DECAY            FORGET
    │                  │                │                 │
    ▼                  ▼                ▼                 ▼
  Episode          In recall          Low heat         Garbage
  recorded         memory             score            collected
    │                  │                │                 │
    │            Used frequently?       │                 │
    │              Yes → refresh        │                 │
    │              No  → decay ─────────┘                 │
    │                                                     │
    └──── Consolidate: extract patterns ──────────────────┘
         → Specific episodes forgotten
         → General patterns preserved as semantic/procedural memory
```

### 10.4 Compression — Nén memory hiệu quả

3 chiến lược đã validated từ research:

| Strategy | Cách hoạt động | Evidence |
|----------|----------------|----------|
| **Hierarchical (GEMS)** | Giữ artifacts raw, nén traces thành Experiences | +2.5 điểm vs full traces |
| **Self-summarization (Cursor)** | Model tự summary context window → co-optimize summary quality cùng với task | Self-summary > prompt-based compaction |
| **Progressive (Focus Agent)** | Agent tự prune: START_FOCUS → COMPLETE_FOCUS → WITHDRAW | -22.7% tokens, accuracy giữ nguyên |

---

## 11. Industry Implementations — Thực tế đang làm gì

### 11.1 Bảng so sánh frameworks

| Framework | Memory Type | Architecture | Use Case |
|-----------|------------|-------------|----------|
| **Claude Code (Anthropic)** | CLAUDE.md + Auto-memory | File-based + dynamic learning | Coding agents |
| **MemGPT / Letta** | OS-like virtual memory | Context ↔ external swap | Conversational agents |
| **Mem0** | Persistent personalized | Graph-based, per-user | Multi-session chatbots |
| **Cognee** | Knowledge graph | Dynamic graph from unstructured | RAG + knowledge management |
| **MemoryOS** | 3-tier (STM/MTM/LPM) | Heat-based promotion | Research, benchmarks |

### 11.2 Claude Code Memory (chi tiết)

```
Claude Code Memory System:

  MANUAL (CLAUDE.md):
    ┌─ ~/.claude/CLAUDE.md ──── User prefs (global) ────┐
    │  ./.claude/CLAUDE.md ──── Project rules (git)     │
    │  ./CLAUDE.local.md ────── Machine config (local)  │
    └───────────────────────────────────────────────────┘

  AUTOMATIC (Auto-memory):
    ┌─ Claude observes your patterns ──────────────────┐
    │  → Captures preferences, corrections, habits     │
    │  → Updates memory dynamically                    │
    │  → /memory command: list, toggle, edit           │
    │  → Auto-dream: periodic optimization             │
    └──────────────────────────────────────────────────┘

Best practices:
  1. Start with solid CLAUDE.md (foundation)
  2. Let auto-memory capture ongoing patterns
  3. Periodically review via /memory
  4. Use CHANGELOG.md cho long-running tasks
```

### 11.3 MemGPT / Letta: Virtual context management

```
Letta Architecture:

  ┌─── CONTEXT WINDOW ──────────────────────┐
  │  System prompt (fixed)                   │
  │  Core memory (editable by agent)         │  ← Agent tự edit!
  │    • "User likes Python, hates Java"     │
  │    • "Project: e-commerce backend"       │
  │  Recall buffer (recent messages)         │
  │  Working context                         │
  └──────────────────────────────────────────┘
         ▲ load     │ save
         │          ▼
  ┌─── EXTERNAL STORAGE ────────────────────┐
  │  Archival memory (vector DB)             │
  │  Conversation history (searchable)       │
  │  → Agent calls memory_search()          │
  │  → Agent calls memory_insert()          │
  └──────────────────────────────────────────┘

Key insight: Agent có tools để QUẢN LÝ memory của chính mình
  → memory_search(query) — tìm trong archival
  → memory_insert(text) — lưu vào archival
  → core_memory_replace(old, new) — sửa core memory
```

---

## 12. Thực hành: Thiết kế Memory cho Agent

### 12.1 Decision Framework — Chọn memory strategy

```
                    Bạn cần gì?
                        │
            ┌───────────┴───────────┐
            ▼                       ▼
    Single session             Multi-session
    (task ngắn)                (project dài)
            │                       │
            ▼                       │
    Working memory              ┌───┴───┐
    (compaction đủ)             ▼       ▼
                          File-based   DB-based
                          (simple)     (complex)
                               │           │
                               ▼           ▼
                          CLAUDE.md    MemGPT/Mem0
                          + .memory/   + Vector DB
                          + git log
```

### 12.2 Step-by-step: Implement file-based memory

```markdown
## Memory Implementation Checklist

### Step 1: Tạo memory directory
- [ ] Tạo `.memory/` trong project root
- [ ] Add `.memory/` vào.gitignore (trừ patterns.md và decisions.md)

### Step 2: Setup progress log
- [ ] Tạo `.memory/progress.md`
- [ ] Format: timestamp + task + outcome + next steps
- [ ] Agent update sau mỗi significant action

### Step 3: Setup episode recording
- [ ] Tạo `.memory/episodes/` directory
- [ ] Format: YAML files, 1 per significant episode
- [ ] Fields: timestamp, task, actions, outcome, insight, tags

### Step 4: Setup pattern extraction
- [ ] Tạo `.memory/patterns.md`
- [ ] Agent review episodes periodically
- [ ] Extract recurring patterns → add to patterns.md
- [ ] Link patterns to SKILL.md updates

### Step 5: Setup orientation protocol
- [ ] Add orientation steps vào system prompt
- [ ] "Khi bắt đầu session: đọc progress.md, git log, relevant episodes"
- [ ] Test: reset context, verify agent orients correctly

### Step 6: Setup decay/cleanup
- [ ] Episodes > 30 ngày → consolidate patterns → archive
- [ ] Progress.md > 100 dòng → compact old entries
- [ ] Git-based cleanup: squash stale memory commits
```

### 12.3 Template: progress.md

```markdown
# Progress Log

## Current State
- **Working on:** [current task]
- **Last session:** [timestamp]
- **Blockers:** [if any]

## Session History

### 2026-03-31T14:00 — Database Connection Pool
- **Task:** Fix connection exhaustion under load
- **Actions:** Analyzed pool config, found missing release()
- **Outcome:** ✅ Fixed. Added finally block in all DB queries.
- **Files changed:** src/db/pool.ts, src/db/queries.ts
- **Insight:** Always release connections in finally/cleanup

### 2026-03-30T10:00 — Auth Module Setup
- **Task:** Implement JWT auth with refresh tokens
- **Actions:** Created auth middleware, JWT utils, token rotation
- **Outcome:** ✅ Working. Tests passing.
- **Files changed:** src/auth/*, src/middleware/auth.ts
- **Insight:** Refresh token rotation prevents replay attacks

## Patterns Learned
- DB bugs → check resource lifecycle (open/close/release)
- Auth → always test token expiry edge cases
- Deployment → verify env vars match .env.example
```

---

## 13. Anti-patterns

| # | Anti-pattern | Mô tả | Fix |
|:-:|-------------|--------|-----|
| 1 | **Total recall** | Lưu MỌI THỨ vào memory, không filter | Write policy: chỉ lưu significant events |
| 2 | **Never forget** | Không có decay mechanism → memory bloat | Implement heat scores, TTL, periodic cleanup |
| 3 | **Raw dump** | Lưu raw traces thay vì structured episodes | Compress traces → episodes → patterns |
| 4 | **No orientation** | Session mới, agent không đọc memory | Orientation protocol bắt buộc |
| 5 | **Memory in context only** | Coi context window = toàn bộ memory | External storage cho cross-session persistence |
| 6 | **Stale memory** | Facts cũ không được update → agent dùng info lỗi thời | Version + timestamp mọi memory entry |
| 7 | **Sensitive data in memory** | Lưu API keys, passwords vào memory files | Exclude sensitive data, use env vars references |
| 8 | **Manual-only memory** | Memory chỉ update manual bởi team | Combine manual (CLAUDE.md) + auto (agent self-update) |
| 9 | **Monolithic memory** | 1 file lớn chứa mọi thứ | Tách: progress, episodes, decisions, patterns |
| 10 | **Ignoring consolidation** | Episodes grow forever, không extract patterns | Periodic: episodes → patterns → skill updates |

---

## 14. Nguồn tham khảo

### Papers

| Paper | Relevance cho Memory |
|-------|---------------------|
| [GEMS](https://arxiv.org/abs/2603.28088) | Hierarchical compression: factual (raw) vs experiential (compressed); +2.5 điểm với nén |
| [Synergy](https://arxiv.org/abs/2603.28428) | Experience-centered learning; proactive recall of rewarded trajectories; lifelong evolution |
| [Composer 2](https://arxiv.org/abs/2603.24477) (Cursor) | RL training cho coding agents; cites [self-summarization blog](https://cursor.com/blog/self-summarization) như external technique |
| [Focus Agent](https://arxiv.org/abs/2601.07190) | Agent tự manage memory; START_FOCUS → WITHDRAW pattern; -22.7% tokens |
| [MemoryOS](https://arxiv.org/abs/2506.06326) | 3-tier OS-inspired architecture: STM/MTM/LPM; heat-based promotion; +49% F1 |
| [Meta-Harness](https://arxiv.org/abs/2603.28052) (Stanford) | Raw traces > LLM summaries; harness tối ưu memory usage |
| [NLAHs](https://arxiv.org/abs/2603.25723) (Tsinghua) | State semantics — durable state xuyên suốt harness steps |
| [VeRO](https://arxiv.org/abs/2602.22480) | Git worktree as memory: experiment DB lưu traces + scores |
| [DIG to Heal](https://arxiv.org/abs/2603.00309) | Observable multi-agent memory: time-evolving interaction graph |

### Frameworks & Tools

| Tool | Mô tả | Link |
|------|--------|------|
| **MemGPT / Letta** | OS-like virtual memory management for LLMs | [letta.com](https://www.letta.com/) |
| **Mem0** | Persistent, personalized memory across sessions | [mem0.ai](https://mem0.ai/) |
| **Cognee** | Dynamic knowledge graphs from unstructured data | [cognee.ai](https://www.cognee.ai/) |
| **MemoryOS-MCP** | MCP server for hierarchical memory | [GitHub](https://github.com/BAI-LAB/MemoryOS) |

### Industry Sources

- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Handoff artifacts, progress files, orientation protocol
- [Anthropic: Claude Code Memory](https://claude.com/docs/memory) — CLAUDE.md + auto-memory + /memory command
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — Knowledge base cập nhật liên tục
- [Karpathy](https://x.com/karpathy) — "LLM = CPU, context = RAM, bạn = OS"

### Liên kết nội bộ

- [Phase 1.2: Context Window Management](02-context-window-management.md) — Compaction, resets, Focus Agent
- [Phase 1.3: Progressive Disclosure](03-progressive-disclosure.md) — Skills architecture, on-demand loading
- [Phase 1.1: System Prompt](01-system-prompt.md) — AGENTS.md, instruction budget

---

> **Tiếp theo:** Phase 2.2 — Retrieval (RAG) — RAG cơ bản, vector search, knowledge graphs, codebase indexing
