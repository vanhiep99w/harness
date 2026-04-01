# Progressive Disclosure — Chỉ load những gì cần thiết

> **Phase 1.3** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Context Engineering** — quyết định "model nhìn thấy gì"
>
> Nguồn: Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), EffiSkill [arxiv:2603.27850](https://arxiv.org/abs/2603.27850), GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), Anthropic, HumanLayer, LangChain, Vercel, Karpathy

---

## Mục lục

1. [Progressive Disclosure là gì?](#1-progressive-disclosure-là-gì)
2. [Instruction Budget Problem — Nhồi quá nhiều = Agent kém đi](#2-instruction-budget-problem--nhồi-quá-nhiều--agent-kém-đi)
3. [Short Map Upfront + Deeper Sources On Demand](#3-short-map-upfront--deeper-sources-on-demand)
4. [Layered AGENTS.md — Root → Subdirectory → File-level](#4-layered-agentsmd--root--subdirectory--file-level)
5. [Skills Architecture — Reusable instruction modules](#5-skills-architecture--reusable-instruction-modules)
6. [Tool Search — Progressive disclosure cho tools](#6-tool-search--progressive-disclosure-cho-tools)
7. [Bằng chứng từ Industry & Research](#7-bằng-chứng-từ-industry--research)
8. [Thực hành: Thiết kế Progressive Disclosure cho project](#8-thực-hành-thiết-kế-progressive-disclosure-cho-project)
9. [Anti-patterns](#9-anti-patterns)
10. [Nguồn tham khảo](#10-nguồn-tham-khảo)

---

## 1. Progressive Disclosure là gì?

### Định nghĩa

> **Progressive disclosure** = nguyên tắc thiết kế chỉ cung cấp thông tin khi agent **thực sự cần**, thay vì nhồi mọi thứ lên trước.

Thuật ngữ này mượn từ **UX Design** — ẩn tính năng phức tạp cho đến khi người dùng cần. Trong harness engineering, nó áp dụng cho **instructions, tools, và context** đưa vào LLM.

### Phép ẩn dụ: Bản đồ tầng

```
Progressive Disclosure = bản đồ nhiều tầng chi tiết

Tầng 1 (Zoom xa): Bản đồ thế giới
  → Agent biết CÓ GÌ (tên, mô tả ngắn)
  → Token cost: rất thấp

Tầng 2 (Zoom vừa): Bản đồ thành phố
  → Agent đọc instructions chi tiết khi cần
  → Token cost: trung bình

Tầng 3 (Zoom gần): Bản đồ đường phố
  → Agent tra cứu reference, examples, API docs
  → Token cost: chỉ khi thật sự cần
```

### Tại sao Phase 1.3 nằm ngay sau System Prompt và Context Window?

```
Phase 1.1: System Prompt     → Biết "nói gì" với agent
Phase 1.2: Context Window    → Biết "giới hạn bao nhiêu"
Phase 1.3: Progressive Disc. → Biết "nói lúc nào" ← giải pháp cho 1.1 + 1.2
```

Progressive disclosure là **giải pháp** cho 2 vấn đề từ Phase 1.1 và 1.2:
- **Instruction budget** (1.1): Quá nhiều instructions → agent kém
- **Context rot** (1.2): Context quá dài → quality giảm

---

## 2. Instruction Budget Problem — Nhồi quá nhiều = Agent kém đi

### Recap từ Phase 1.1

Instruction budget không phải giới hạn kỹ thuật (context window chứa millions tokens) mà là giới hạn **cognitive** — khả năng model tuân thủ tất cả instructions cùng lúc.

### Tại sao "thêm = xấu"?

```
                Agent Performance
                      ▲
                      │
                 100% │ ████
                      │ ████████
                      │ ████████████
                      │ ████████████████
                  50% │ ████████████████████
                      │ ████████████████████████
                      │ ████████████████████████████
                   0% │────────────────────────────────►
                      0    10    20    50    100
                          Số instructions đồng thời

                 "Sweet spot" ≈ 10-20 core instructions
```

### Ba cơ chế gây suy giảm

| # | Cơ chế | Mô tả |
|:-:|--------|--------|
| 1 | **Attention dilution** | Mỗi instruction nhận phần attention nhỏ hơn → model "quên" rules |
| 2 | **Lost in the middle** | Rules ở giữa prompt bị skip (U-shaped curve — xem Phase 1.2) |
| 3 | **Conflicting directives** | Prompt dài → xác suất 2 rules mâu thuẫn tăng → behavior không deterministic |

### Bao gồm cả tools, không chỉ instructions

> **"Too many tools = bad. Mỗi tool description chiếm instruction budget. Tắt MCP servers không đang dùng."**
> — HumanLayer

Mỗi tool definition chiếm **150–500 tokens** (tên + description + parameters schema). 20 tools = 3,000–10,000 tokens instruction budget **trước khi agent bắt đầu làm việc**.

```
Context window budget breakdown (ví dụ với 128K tokens):

  System prompt:              500 tokens
  AGENTS.md:                 1,000 tokens
  20 tool definitions:       6,000 tokens  ← "prompt tax"
  Conversation history:     50,000 tokens
  Retrieved docs (RAG):    20,000 tokens
  ─────────────────────────────────────
  Đã dùng:                 77,500 tokens
  Còn lại cho response:    50,500 tokens

  → 6,000 tokens cho tool definitions = 4.7% budget
  → Với 100 tools: ~30,000 tokens = 23% budget! ← vấn đề nghiêm trọng
```

### Case studies thực tế

| Source | Phát hiện |
|--------|-----------|
| **Vercel** | Bỏ 80% tools → accuracy từ 80% lên **100%** |
| **LangChain** | Chỉ đổi harness (không đổi model): từ ngoài Top 30 → **Top 5** trên TerminalBench 2.0 |
| **Meta-Harness** (Stanford) | Harness tối ưu dùng ít hơn **4x tokens** nhưng tăng +7.7 điểm |

---

## 3. Short Map Upfront + Deeper Sources On Demand

### Nguyên tắc cốt lõi

> **"Describe, Don't Instruct"** — Cung cấp Table of Contents, không cung cấp Encyclopedia.

Thay vì nhồi 50 trang hướng dẫn vào system prompt, cho agent **bản đồ nhẹ** (biết có gì) + **cơ chế đọc sâu** (đọc khi cần).

### Three-Layer Architecture

```
┌─────────────────────────────────────────────────────────┐
│  LAYER 1: DISCOVERY (Metadata)                          │
│  ────────────────────────────────                       │
│  Luôn có trong context. Token cost: cực thấp.          │
│                                                         │
│  • Tên skill/tool + mô tả 1 dòng                      │
│  • "Bạn CÓ THỂ đọc docs/api-guide.md nếu cần"        │
│  • "Skills available: frontend, backend, testing"      │
│                                                         │
│  = Agent biết CÓ GÌ, nhưng chưa biết CHI TIẾT        │
├─────────────────────────────────────────────────────────┤
│  LAYER 2: ACTIVATION (Core Instructions)                │
│  ──────────────────────────────────────                  │
│  Load khi agent xác định cần. Token cost: trung bình.  │
│                                                         │
│  • SKILL.md (50-150 dòng)                              │
│  • Module-specific AGENTS.md                            │
│  • API conventions cho domain hiện tại                  │
│                                                         │
│  = Agent đọc instructions đầy đủ cho task cụ thể      │
├─────────────────────────────────────────────────────────┤
│  LAYER 3: REFERENCE (Deep Details)                      │
│  ──────────────────────────────────                      │
│  Load khi cần tra cứu cụ thể. Token cost: on-demand.  │
│                                                         │
│  • API docs, examples, code templates                   │
│  • Detailed architecture diagrams                       │
│  • Test fixtures, sample data                           │
│                                                         │
│  = Agent chỉ đọc khi thực sự cần reference            │
└─────────────────────────────────────────────────────────┘
```

### Ví dụ cụ thể

**❌ Mega-prompt (nhồi tất cả):**
```
You are a full-stack developer. Here are ALL the rules:

## Frontend Rules (500 words)
[...React conventions, styling guide, component patterns...]

## Backend Rules (500 words)  
[...API design, DB schema, error handling...]

## Testing Rules (300 words)
[...unit tests, integration tests, e2e tests...]

## DevOps Rules (200 words)
[...Docker, CI/CD, deployment...]

## Security Rules (300 words)
[...auth, CORS, input validation...]

Total: ~2,000 words = ~2,600 tokens trước khi bắt đầu làm việc
```

**✅ Progressive disclosure (short map + on-demand):**
```
You are a full-stack developer working on [ProjectName].

Key references (read when needed):
- docs/frontend-guide.md — React patterns, styling
- docs/backend-guide.md — API design, DB patterns
- docs/testing-guide.md — Test conventions
- docs/security-guide.md — Auth, validation rules

Core rules (always follow):
1. TypeScript strict mode
2. All new endpoints need tests
3. Never commit secrets

For detailed conventions, read the relevant guide before starting work.

Total: ~100 words = ~130 tokens ← 20x ít hơn!
```

### Event-driven injection

Pattern nâng cao: **tự động inject context** dựa trên action của agent, không cần agent tự quyết:

```
Agent gọi tool "edit_file" trên file .tsx
  → Hook tự động inject: docs/frontend-guide.md

Agent gọi tool "run_command" với "pytest"
  → Hook tự động inject: docs/testing-guide.md

Agent gọi tool "edit_file" trên file .sql
  → Hook tự động inject: docs/database-guide.md
```

> **Ưu điểm:** Agent không cần "biết" phải đọc gì — harness tự cung cấp đúng context đúng lúc. Kết hợp Hooks (Phase 4.2) với Progressive Disclosure.

---

## 4. Layered AGENTS.md — Root → Subdirectory → File-level

### Kiến trúc phân cấp

```
project/
├── AGENTS.md                    ← Global: áp dụng mọi nơi
│   "TypeScript strict, no any"
│   "pnpm, not npm"
│   "Commit messages: conventional commits"
│
├── packages/
│   ├── api/
│   │   ├── AGENTS.md            ← API-specific: override/extend
│   │   │   "FastAPI + Pydantic"
│   │   │   "Alembic for migrations"
│   │   │   "pytest -xvs for tests"
│   │   │
│   │   ├── routes/
│   │   │   └── AGENTS.md        ← Route-specific
│   │   │       "RESTful naming"
│   │   │       "Rate limit mọi public endpoint"
│   │   │
│   │   └── models/
│   │       └── AGENTS.md        ← Model-specific
│   │           "Soft delete, không hard delete"
│   │           "UUID primary keys"
│   │
│   └── web/
│       ├── AGENTS.md            ← Frontend-specific
│       │   "React 18 + TypeScript"
│       │   "Tailwind v4 for styling"
│       │   "React Query for data fetching"
│       │
│       └── components/
│           └── AGENTS.md        ← Component-specific
│               "Functional components only"
│               "Props interface exported"
│               "Storybook story for each component"
│
└── scripts/
    └── AGENTS.md                ← Script conventions
        "Bash strict mode: set -euo pipefail"
```

### Quy tắc cascade (ưu tiên)

```
Khi agent làm việc trong packages/api/routes/:

  1. Đọc root /AGENTS.md                    ← Layer 1 (global)
  2. Đọc /packages/api/AGENTS.md            ← Layer 2 (module)
  3. Đọc /packages/api/routes/AGENTS.md     ← Layer 3 (specific)

  Priority: Layer 3 > Layer 2 > Layer 1
  Nếu conflict → file gần nhất wins

  Agent chỉ load AGENTS.md trong path hiện tại
  → KHÔNG load packages/web/AGENTS.md khi đang ở api/
  → Progressive disclosure tự nhiên!
```

### Sizing guidelines

| Level | Max lines | Nội dung |
|-------|:-:|--------|
| **Root AGENTS.md** | 100–200 | Language, package manager, commit style, security rules |
| **Module AGENTS.md** | 50–100 | Framework, testing, architecture patterns |
| **Specific AGENTS.md** | 20–50 | Domain rules, naming conventions |

> **Tổng instructions agent thấy cùng lúc ~200–350 dòng** (root + module + specific), thay vì 1 file monolithic 500+ dòng.

### CLAUDE.md variant (Anthropic)

```
Memory hierarchy:

~/.claude/CLAUDE.md          ← User level (mọi project)
  "Trả lời tiếng Việt"
  "Prefer functional over OOP"

./CLAUDE.md                  ← Project level (committed to git)
  "Next.js 14 + tRPC"
  "pnpm run test:watch"

./CLAUDE.local.md            ← Machine level (gitignored)
  "Local API at localhost:3001"
  "Test DB: test_myapp"
```

---

## 5. Skills Architecture — Reusable instruction modules

### Skills là gì?

> **Skill** = module instructions tái sử dụng, được load **chỉ khi cần** thay vì nhồi vào system prompt.

```
skills/
├── frontend-react/
│   ├── SKILL.md              ← Trigger conditions + core instructions
│   ├── examples/             ← Code examples (load on-demand)
│   └── resources/            ← Templates, configs
│
├── api-design/
│   ├── SKILL.md
│   └── examples/
│
├── database-migration/
│   ├── SKILL.md
│   └── scripts/              ← Helper scripts
│
└── code-review/
    ├── SKILL.md
    └── resources/
```

### SKILL.md format

```yaml
---
name: Frontend React Development
description: Patterns and conventions for React components
triggers:
  - Creating or editing .tsx/.jsx files
  - Working in packages/web/
  - User mentions "component", "React", "frontend"
---

## When to use this skill
Activate when creating or modifying React components.

## Core patterns
1. Functional components with TypeScript interfaces
2. Custom hooks for shared logic
3. React Query for server state
4. Zustand for client state

## File structure
- Component: `ComponentName/index.tsx`
- Styles: `ComponentName/styles.module.css`
- Tests: `ComponentName/ComponentName.test.tsx`
- Story: `ComponentName/ComponentName.stories.tsx`

## For detailed examples
Read: examples/component-template.tsx
Read: examples/custom-hook-template.tsx
```

### Progressive disclosure trong Skills

```
Agent nhận task: "Create a user profile page"

Bước 1: Agent đọc skill metadata (Layer 1)
  → "frontend-react: Patterns for React components"
  → Matches task → quyết định load

Bước 2: Agent đọc SKILL.md (Layer 2)
  → Core patterns, file structure, conventions
  → Đủ để bắt đầu code

Bước 3 (nếu cần): Agent đọc examples/ (Layer 3)
  → Component template chi tiết
  → Chỉ khi cần reference cụ thể
```

### Cross-domain validation: GEMS (Multimodal Generation)

> **GEMS** [arxiv:2603.28088](https://arxiv.org/abs/2603.28088) implement **đúng progressive disclosure cho skills** ngoài coding — trong multimodal image generation:

```
GEMS Agent Skill architecture:
  ┌── Layer 1: Skill Registry (luôn có) ──────────────┐
  │  skill_1: "Detailed Character Illustration"        │
  │  skill_2: "Product Photography"                    │
  │  skill_3: "Photorealistic Portrait"                │
  │  → Chỉ tên + description ngắn                     │
  │  → Token cost: cực thấp                            │
  └────────────────────────────────────────────────────┘
  ┌── Layer 2: SKILL.md (load on trigger) ────────────┐
  │  Khi task match "character illustration":          │
  │  → Fetch full instructions: style guide, prompt    │
  │    patterns, negative prompts, resolution specs    │
  │  → Token cost: trung bình, chỉ khi cần            │
  └────────────────────────────────────────────────────┘

Kết quả:
  • Skill contribution: +2.1 điểm (ablation study)
  • 6B model + skills > SOTA model không có skills
  • Confirm: progressive disclosure hoạt động NGOÀI coding
```

> **Ý nghĩa:** GEMS là bằng chứng **cross-domain mạnh nhất** cho skills progressive disclosure — cùng pattern (metadata → on-demand instructions), cùng format (`SKILL.md`), nhưng áp dụng cho hoàn toàn domain khác.

### Self-modifying skills

Pattern nâng cao — agent **tự cải thiện** skill dựa trên experience:

```
Agent thực hiện task → gặp pattern mới
  → Agent cập nhật SKILL.md:
    "Khi dùng React Query v5, always set staleTime > 0
     to prevent unnecessary refetches."

Lần sau agent gặp task tương tự:
  → Đọc SKILL.md đã cập nhật
  → Không lặp lại sai lầm
```

### Lifelong Skill Evolution (Synergy)

> **Synergy** [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) mở rộng self-modifying skills thành **lifelong evolution**:

```
Synergy Agent Evolution Flow:
  1. Agent thực hiện task → thu thập trajectory
  2. Trajectory được đánh giá (reward signal)
  3. Rewarded trajectories → lưu vào persistent memory
  4. Tại inference time: proactive recall of rewarded skills
     → Agent tự cải thiện qua experience, không cần retrain

Key difference vs simple self-modifying:
  • Self-modifying: sửa SKILL.md file (text)
  • Synergy evolution: học từ trajectories (behavioral)
  → Skills KHÔNG chỉ là text, mà là learned behaviors
```

> **Lưu ý:** Skills architecture ở đây là **preview** — chi tiết đầy đủ sẽ ở Phase 4.3 (Skills & Sub-agents). Phase 1.3 tập trung vào nguyên tắc progressive disclosure, Phase 4.3 sẽ đi sâu vào implementation.

> **Lưu ý bảo mật:** Self-modifying skills cần code review. Skills registries bên ngoài (ClawHub, skills.sh) có **security risks** — arbitrary code execution. Chỉ dùng skills tự viết hoặc từ trusted sources.

---

## 6. Tool Search — Progressive disclosure cho tools

### Vấn đề: Tool sprawl

```
Agent kết nối 10 MCP servers, mỗi server có 5-15 tools
  → 50-150 tool definitions trong context
  → 15,000-75,000 tokens "prompt tax"
  → Agent confused chọn tool nào
  → Accuracy giảm mạnh
```

### Giải pháp: Tool search (lazy loading)

Thay vì load tất cả tool definitions, chỉ cung cấp **1 meta-tool**: `search_tools`

```
TRƯỚC (naive — load tất cả):
┌─────────────────────────────────────────┐
│  System prompt                           │
│  Tool 1: read_file(path) — Read a file  │
│  Tool 2: write_file(path, content)      │
│  Tool 3: run_command(cmd)               │
│  Tool 4: search_codebase(query)         │
│  ... (50 tools × 300 tokens = 15,000)   │
│  Tool 50: slack_send(channel, message)  │
│                                          │
│  User message                            │
│  [15,000 tokens WASTED trên tools]      │
└─────────────────────────────────────────┘

SAU (tool search — lazy loading):
┌─────────────────────────────────────────┐
│  System prompt                           │
│  Available: search_tools(query)          │
│  Tool categories: file_ops, code,       │
│    git, testing, communication          │
│                                          │
│  User: "Send a Slack message"           │
│                                          │
│  Agent: search_tools("send message")    │
│  → Returns: slack_send(channel, msg)    │
│  → Agent calls: slack_send(...)         │
│                                          │
│  [300 tokens cho tools thay vì 15,000]  │
└─────────────────────────────────────────┘
```

### Semantic Tool Registry

```
Tool Registry (vector database hoặc index):

┌────────────────────────────────────────────────┐
│  Category: file_operations                      │
│    read_file: "Read content from a file path"  │
│    write_file: "Write content to a file"       │
│    list_dir: "List directory contents"         │
│                                                 │
│  Category: code_search                          │
│    grep: "Search text patterns in files"       │
│    semantic_search: "Find code by meaning"     │
│    find_references: "Find all usages"          │
│                                                 │
│  Category: communication                        │
│    slack_send: "Send Slack message"            │
│    email_send: "Send email"                    │
│    create_issue: "Create GitHub issue"         │
│                                                 │
│  Category: database                             │
│    query_db: "Execute SQL query"               │
│    migrate: "Run DB migration"                 │
└────────────────────────────────────────────────┘

Agent query: "I need to notify the team"
  → Semantic match → slack_send, email_send
  → Load chỉ 2 tools thay vì 50
```

### Anthropic's approach

> Claude Code tự động monitor context usage và implement tool search:
> - Ban đầu: chỉ load lightweight search index
> - Khi agent cần tool cụ thể: fetch full schema on-demand
> - Giảm đáng kể token usage + cải thiện accuracy

---

## 7. Bằng chứng từ Industry & Research

### Industry Evidence

| Source | Action | Kết quả |
|--------|--------|---------|
| **Vercel** | Bỏ 80% tools, giữ 1 bash tool | Accuracy: 80% → **100%** |
| **LangChain** | Chỉ đổi harness (không đổi model) | TerminalBench: #30 → **#5** |
| **Meta-Harness** (Stanford) | Harness tối ưu context usage | +7.7 điểm, **4x ít tokens** |
| **Anthropic** | Progressive disclosure + skills | Multi-hour autonomous coding |
| **OpenAI** | Knowledge base + garbage collection | 1M LOC, **0 manual code** |

### Research Evidence

| Paper | Insight liên quan |
|-------|-------------------|
| **Meta-Harness** [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Harness efficiency = dùng ít context nhưng hiệu quả hơn. Raw traces > summarized info |
| **NLAHs** [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Cấu trúc roles + contracts > mega prompt. Mỗi role chỉ nhận instructions liên quan |
| **AutoHarness** [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Harness-as-policy: LLM tổng hợp logic → Python thuần. Cost inference → ~0 |
| **EffiSkill** [arxiv:2603.27850](https://arxiv.org/abs/2603.27850) | Skill-based agent: modular expertise, load per task |
| **Focus Agent** [arxiv:2601.07190](https://arxiv.org/abs/2601.07190) | Agent tự prune context: giảm 22.7% tokens, giữ accuracy |
| **GEMS** [arxiv:2603.28088](https://arxiv.org/abs/2603.28088) | Cross-domain validation: SKILL.md progressive disclosure hoạt động cho multimodal (6B > SOTA) |
| **Synergy** [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) | Lifelong skill evolution qua experience-centered learning; agent learns from trajectories |
| **DIG to Heal** [arxiv:2603.00309](https://arxiv.org/abs/2603.00309) | Multi-agent progressive disclosure: mỗi agent chỉ nhận info relevant qua DIG graph |

### Nguyên lý tổng quát

> **"Information Discipline"** — Bottleneck 2026 không phải raw context capacity, mà là **kỷ luật lọc, sắp xếp, và nén thông tin** thay vì nhồi nhét.

```
2024: "Context window càng lớn càng tốt"
      → 1M tokens, nhồi mọi thứ vào

2025: "Bigger ≠ better"
      → Context rot, lost in middle, attention dilution

2026: "Information discipline"
      → Progressive disclosure, JIT context, tool search
      → Ít nhưng chất lượng > nhiều nhưng noise
```

---

## 8. Thực hành: Thiết kế Progressive Disclosure cho project

### 8.1 Step 1 — Audit current prompt

```markdown
Checklist:
- [ ] System prompt bao nhiêu dòng? Target: < 50 dòng
- [ ] AGENTS.md bao nhiêu dòng? Target: < 200 dòng
- [ ] Bao nhiêu tools active cùng lúc? Target: < 15
- [ ] Có rules nào chỉ apply cho specific modules? → Tách ra
- [ ] Có instructions nào agent hiếm khi cần? → Chuyển vào skill
```

### 8.2 Step 2 — Phân loại instructions

```
Lấy tất cả instructions hiện có, phân vào 3 nhóm:

┌── ALWAYS (trong system prompt / root AGENTS.md) ──┐
│  • Core identity và role                           │
│  • Security constraints (NEVER do X)               │
│  • Output format                                   │
│  • Build/test commands                             │
│                                                     │
│  Target: 10-20 rules, < 200 dòng                  │
└────────────────────────────────────────────────────┘

┌── SOMETIMES (trong module AGENTS.md / auto-inject)┐
│  • Framework conventions (React, FastAPI...)        │
│  • Module-specific patterns                         │
│  • Testing strategies per module                    │
│                                                     │
│  Trigger: khi agent làm việc trong module đó       │
│  Target: 20-50 rules per module, < 100 dòng mỗi   │
└────────────────────────────────────────────────────┘

┌── RARELY (trong skills / reference docs) ─────────┐
│  • Detailed API docs                               │
│  • Migration guides                                │
│  • Performance optimization techniques              │
│  • Debugging playbooks                              │
│                                                     │
│  Trigger: agent tự quyết hoặc event-driven          │
│  Target: unlimited, load on-demand                 │
└────────────────────────────────────────────────────┘
```

### 8.3 Step 3 — Thiết kế file structure

```
project/
├── AGENTS.md                    ← ALWAYS (global rules)
│
├── docs/
│   ├── architecture.md          ← SOMETIMES (read when needed)
│   ├── api-guide.md
│   ├── frontend-guide.md
│   └── testing-guide.md
│
├── skills/                      ← RARELY (skill modules)
│   ├── react-component/
│   │   └── SKILL.md
│   ├── api-endpoint/
│   │   └── SKILL.md
│   └── database-migration/
│       └── SKILL.md
│
├── packages/
│   ├── api/
│   │   └── AGENTS.md            ← SOMETIMES (module rules)
│   └── web/
│       └── AGENTS.md            ← SOMETIMES (module rules)
│
└── .cursorrules / CLAUDE.md     ← Tool-specific overrides
```

### 8.4 Step 4 — Viết root AGENTS.md (short map)

```markdown
# AGENTS.md

## Project: MyApp (Next.js 14 + FastAPI + PostgreSQL)

## Quick commands
- `pnpm install` — install deps
- `pnpm dev` — start frontend (localhost:3000)
- `cd packages/api && uvicorn main:app --reload` — start API
- `pnpm test` — run all tests

## Core rules
1. TypeScript strict mode, no `any`
2. All new API endpoints require tests
3. Never commit secrets or .env files
4. Conventional commits: feat/fix/chore/docs

## Reference docs (read when working on relevant area)
- `docs/architecture.md` — system overview
- `docs/api-guide.md` — API conventions
- `docs/frontend-guide.md` — React patterns
- `docs/testing-guide.md` — test strategies

## Skills (read SKILL.md when relevant task arises)
- `skills/react-component/` — creating React components
- `skills/api-endpoint/` — creating new API routes
- `skills/database-migration/` — DB schema changes

## Module-specific rules
See AGENTS.md in each package directory.
```

> **Total: ~30 dòng.** Agent biết mọi thứ tồn tại, nhưng chỉ load chi tiết khi cần.

---

## 9. Anti-patterns

| # | Anti-pattern | Mô tả | Fix |
|:-:|-------------|--------|-----|
| 1 | **Mega-prompt** | 500+ dòng instructions trong 1 file | Chia thành AGENTS.md + skills + docs |
| 2 | **All tools always** | 50 MCP tools active cùng lúc | Tool search / lazy loading |
| 3 | **No map** | Agent không biết có docs/skills nào available | Root AGENTS.md liệt kê tất cả references |
| 4 | **Deep nesting** | 5+ layers AGENTS.md → agent confused | Max 3 layers (root → module → specific) |
| 5 | **Duplicate rules** | Cùng rule xuất hiện ở root và module | Root = general, module = specific override |
| 6 | **Static loading** | Load tất cả docs ở đầu session | Event-driven hoặc on-demand loading |
| 7 | **Untested skills** | Skills viết nhưng không test agent hiểu không | Chạy test scenario → verify skill được load đúng |
| 8 | **External skills** | Dùng skills từ registry không trusted | Chỉ dùng self-written hoặc audited skills |

---

## 10. Nguồn tham khảo

### Papers

| Paper | Relevance |
|-------|-----------|
| [Meta-Harness](https://arxiv.org/abs/2603.28052) (Stanford) | 4x ít tokens = tốt hơn; harness tối ưu = information discipline |
| [NLAHs](https://arxiv.org/abs/2603.25723) (Tsinghua) | 5 components (contracts, roles, stages, adapters, state) = structured progressive disclosure |
| [AutoHarness](https://arxiv.org/abs/2603.03329) (Google) | Harness-as-policy giảm inference cost → ~0 tokens |
| [EffiSkill](https://arxiv.org/abs/2603.27850) | Skill-based architecture cho code optimization agents |
| [Focus Agent](https://arxiv.org/abs/2601.07190) | Agent tự quản lý context = autonomous progressive disclosure |
| [GEMS](https://arxiv.org/abs/2603.28088) | SKILL.md progressive disclosure cross-domain (multimodal); 6B+skills > SOTA |
| [Synergy](https://arxiv.org/abs/2603.28428) | Lifelong skill evolution; agent learns from rewarded trajectories |
| [DIG to Heal](https://arxiv.org/abs/2603.00309) | Multi-agent observability; each agent receives only relevant context |

### Industry Sources

- [HumanLayer: Skill Issue — Harness Engineering](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents) — 6 levers, instruction budget
- [LangChain: Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/) — Harness changes: #30 → #5
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — JIT context, orientation protocol
- [Anthropic: Claude Code Skills](https://claude.com/docs/skills) — SKILL.md format, progressive loading
- [Karpathy](https://x.com/karpathy) — "LLM = CPU, context = RAM"
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — Knowledge base liên tục cập nhật

### Liên kết nội bộ

- [Phase 1.1: System Prompt](01-system-prompt.md) — Instruction budget, AGENTS.md cơ bản
- [Phase 1.2: Context Window Management](02-context-window-management.md) — Context rot, compaction, resets

---

> **Tiếp theo:** Phase 2.1 — Memory — Short-term, long-term, episodic memory, memory across sessions
