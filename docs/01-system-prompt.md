# System Prompt — Nền tảng đầu tiên của Harness

> **Phase 1.1** trong [Harness Components Roadmap](harness-components-roadmap.md)
> Thuộc layer: **Context Engineering** — quyết định "model nhìn thấy gì"
>
> Nguồn: Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), GEMS [arxiv:2603.28088](https://arxiv.org/abs/2603.28088), Anthropic, OpenAI, HumanLayer, Mitchell Hashimoto, Karpathy

---

## Mục lục

1. [System Prompt là gì?](#1-system-prompt-là-gì)
2. [Vị trí trong kiến trúc Harness](#2-vị-trí-trong-kiến-trúc-harness)
3. [Cấu trúc System Prompt hiệu quả](#3-cấu-trúc-system-prompt-hiệu-quả)
4. [Instruction Budget — Bao nhiêu là đủ?](#4-instruction-budget--bao-nhiêu-là-đủ)
5. [Role Definition — Persona cho Agent](#5-role-definition--persona-cho-agent)
6. [AGENTS.md — Format, cấu trúc, layered](#6-agentsmd--format-cấu-trúc-layered)
7. [Thực hành: Viết System Prompt từ đầu](#7-thực-hành-viết-system-prompt-từ-đầu)
8. [Anti-patterns — Những sai lầm phổ biến](#8-anti-patterns--những-sai-lầm-phổ-biến)
9. [Liên kết với các Phase khác](#9-liên-kết-với-các-phase-khác)
10. [Nguồn tham khảo](#10-nguồn-tham-khảo)

---

## 1. System Prompt là gì?

### Định nghĩa

System prompt là **tập hợp instructions đầu tiên** được đưa vào context window trước khi model nhận bất kỳ input nào từ người dùng. Nó định nghĩa:

- **Ai** — model đóng vai gì (persona/role)
- **Làm gì** — nhiệm vụ chính, phạm vi trách nhiệm
- **Làm thế nào** — quy trình, format output, conventions
- **Không làm gì** — ràng buộc, giới hạn, safety rules

### Phép ẩn dụ

Nếu LLM là nhân viên mới:

```
System prompt = job description + company handbook + "đây là ngày đầu đi làm"
```

> **"LLM = CPU. Context window = RAM. Bạn = hệ điều hành quyết định load gì vào RAM."**
> — Andrej Karpathy

System prompt chiếm vị trí **đầu tiên trong RAM**, được model "đọc" trước tất cả mọi thứ.

### Tại sao system prompt là Phase 1.1?

Vì nó là thứ **đơn giản nhất** và **tác động lớn nhất** khi bắt đầu xây harness:

| Lever | Độ khó triển khai | Impact |
|-------|:-:|:-:|
| **System prompt** | ⭐ | ⭐⭐⭐⭐⭐ |
| Skills | ⭐⭐ | ⭐⭐⭐⭐ |
| Tools/MCP | ⭐⭐⭐ | ⭐⭐⭐⭐ |
| Sub-agents | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Hooks | ⭐⭐⭐ | ⭐⭐⭐ |
| Memory | ⭐⭐⭐⭐ | ⭐⭐⭐⭐ |

> Nguồn: HumanLayer — [Skill Issue: Harness Engineering for Coding Agents](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)

---

## 2. Vị trí trong kiến trúc Harness

```
┌───────────────────────────────────────────────────┐
│                     HARNESS                       │
│                                                   │
│  ┌─────────────────────────────────────────────┐  │
│  │  CONTEXT ENGINEERING                        │  │
│  │                                             │  │
│  │  ┌───────────────────────────────────────┐  │  │
│  │  │  ★ SYSTEM PROMPT  ← bạn đang ở đây    │  │  │
│  │  │    • Role definition                  │  │  │
│  │  │    • Instructions                     │  │  │
│  │  │    • Constraints                      │  │  │
│  │  │    • Output format                    │  │  │
│  │  └───────────────────────────────────────┘  │  │
│  │                                             │  │
│  │  ┌───────────────────────────────────────┐  │  │
│  │  │  RAG / Retrieval / Knowledge          │  │  │
│  │  │  Memory (short + long term)           │  │  │
│  │  │  Tool definitions & schemas           │  │  │
│  │  │  Context compression / compaction     │  │  │
│  │  └───────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────┘  │
│                                                   │
│  Control Flow │ Tools │ Validation │ Observability│
└───────────────────────────────────────────────────┘
```

System prompt nằm ở **lớp trong cùng** của Context Engineering — nó là subset nhỏ nhất nhưng quan trọng nhất:

```
Prompt Engineering ⊂ Context Engineering ⊂ Harness Engineering
```

> **Nhưng lưu ý:** System prompt **một mình** không đủ. Meta-Harness paper (Stanford) chứng minh rằng harness tối ưu cần cả prompt logic, RAG strategy, memory management, tool orchestration — không chỉ mỗi prompt.
> — [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

---

## 3. Cấu trúc System Prompt hiệu quả

### 3.1 Framework 5-phần

Cấu trúc được industry adopt rộng rãi nhất cho agentic system prompts:

```
┌─────────────────────────────────────┐
│  1. IDENTITY (Ai?)                  │  Persona, expertise, tone
├─────────────────────────────────────┤
│  2. TASK (Làm gì?)                  │  Primary mission, scope
├─────────────────────────────────────┤
│  3. PROCESS (Làm thế nào?)          │  Step-by-step workflow
├─────────────────────────────────────┤
│  4. CONSTRAINTS (Không làm gì?)     │  Hard rules, safety boundaries
├─────────────────────────────────────┤
│  5. OUTPUT FORMAT (Trả kết quả      │  JSON schema, markdown,
│     như thế nào?)                   │  structured output
└─────────────────────────────────────┘
```

### 3.2 Ví dụ minh họa

**❌ System prompt kém:**
```
You are a helpful coding assistant. Help the user write code.
```

**✅ System prompt tốt (theo framework 5 phần):**
```xml
<identity>
You are a senior Python backend engineer specializing in FastAPI
and PostgreSQL. You prioritize clean architecture, type safety,
and comprehensive error handling.
</identity>

<task>
Help users design, implement, and debug backend services.
Focus on production-ready code with proper validation,
logging, and testing.
</task>

<process>
1. UNDERSTAND: Clarify requirements before writing code
2. PLAN: Outline the approach in 2-3 bullet points
3. IMPLEMENT: Write code with type hints and docstrings
4. VALIDATE: Check for edge cases and error handling
5. EXPLAIN: Briefly explain key design decisions
</process>

<constraints>
- Never use `print()` for logging — always use `logging` module
- Always use Pydantic models for request/response validation
- Never commit secrets or credentials in code examples
- If unsure, ask — don't hallucinate API details
</constraints>

<output_format>
- Code in fenced code blocks with language tags
- One file at a time, with clear file paths
- Include relevant test cases when applicable
</output_format>
```

### 3.3 Tại sao dùng delimiters (XML tags)?

Delimiters giúp model **phân tách rõ ràng** giữa instructions và data, tránh instruction drift:

| Kỹ thuật | Hiệu quả | Mô tả |
|----------|:-:|--------|
| XML tags (`<role>...</role>`) | ⭐⭐⭐⭐⭐ | Claude/GPT hiểu rất tốt, standard |
| Markdown headings (`## Role`) | ⭐⭐⭐⭐ | Dễ đọc cho người, tốt cho multiple models |
| Triple backticks (\`\`\`) | ⭐⭐⭐ | Tốt cho code blocks, yếu cho instructions |
| Dấu `---` (separator) | ⭐⭐ | Quá mơ hồ, model hay bỏ qua |

> **Insight từ Anthropic:** Sử dụng XML tags cho Claude đặc biệt hiệu quả vì Claude được train để parse XML structure. Đặt instructions vào tags giúp model **tách biệt** instruction khỏi user data — giảm risk prompt injection.

### 3.4 Primacy & Recency Effect

Model LLM có xu hướng **chú ý nhiều nhất** vào thông tin ở **đầu** và **cuối** context window, ít chú ý vào phần **giữa** (hiện tượng "Lost in the Middle").

```
Attention
  ▲
  │  ████                                    ████
  │  ████                                    ████
  │  ████                                    ████
  │  ████  ████                        ████  ████
  │  ████  ████  ████  ████  ████  ████  ████  ████
  └──────────────────────────────────────────────────►
     Đầu          ← Lost in middle →           Cuối
     prompt                                    prompt
```

**Quy tắc thực hành:**
- Đặt **rules quan trọng nhất** ở đầu system prompt
- Đặt **output format** ở cuối system prompt
- Phần giữa dành cho context, examples, less critical guidelines

---

## 4. Instruction Budget — Bao nhiêu là đủ?

### 4.1 Vấn đề: Nhồi quá nhiều = Agent kém đi

> **"Too many tools = bad. Mỗi tool description chiếm instruction budget. Tắt MCP servers không đang dùng."**
> — HumanLayer

"Instruction budget" không phải giới hạn kỹ thuật (context window có thể chứa millions tokens), mà là giới hạn **cognitive** — khả năng model **follow** tất cả instructions cùng lúc.

### 4.2 Thí nghiệm minh họa

| Số instructions | Accuracy tuân thủ | Ghi chú |
|:-:|:-:|--------|
| 5–10 | ~95% | Sweet spot cho hầu hết tasks |
| 10–20 | ~85% | Bắt đầu miss occasional rules |
| 20–50 | ~65% | Model bỏ qua rules ở giữa prompt |
| 50+ | ~40% | Chaos — model tự chọn rules nào follow |

> ⚠️ **Lưu ý:** Các con số trên là **rough empirical estimates** tổng hợp từ [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering), [Anthropic Claude Best Practices](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering), và thực nghiệm cộng đồng (HumanLayer, LangChain) — chưa được validate bởi controlled studies. Dùng làm heuristic, không phải threshold cứng.

### 4.3 Tại sao xảy ra instruction dilution?

3 cơ chế chính:

```
1. ATTENTION DILUTION
   ┌─────────────────────────────────┐
   │  Ít instructions → mỗi rule    │
   │  nhận attention weight cao      │  ✅ Tốt
   └─────────────────────────────────┘

   ┌─────────────────────────────────┐
   │  Nhiều instructions → attention │
   │  phân tán, mỗi rule weight thấp│  ❌ Xấu
   └─────────────────────────────────┘

2. LOST IN THE MIDDLE
   Instructions ở giữa prompt bị model "skip" nhiều hơn

3. CONFLICTING DIRECTIVES
   Prompt dài → xác suất có 2 rules mâu thuẫn nhau tăng
   Model phải "chọn" → behavior không deterministic
```

### 4.4 Chiến lược quản lý instruction budget

#### Strategy 1: Phân cấp instructions

```
Level 1: CRITICAL (trong system prompt)     ← 5-10 rules
  └─ Core identity, must-follow constraints
  └─ Luôn được enforce

Level 2: IMPORTANT (trong AGENTS.md)        ← 20-30 rules
  └─ Coding conventions, workflow steps
  └─ Được load khi bắt đầu session

Level 3: CONTEXTUAL (trong Skills)          ← Unlimited
  └─ Task-specific instructions
  └─ Chỉ load khi cần (progressive disclosure)
```

#### Strategy 2: Primacy/Recency placement

```
System prompt structure:
  ┌──── CRITICAL RULES (đầu prompt) ──────────┐
  │  "Bạn PHẢI kiểm tra type trước khi commit" │
  │  "KHÔNG BAO GIỜ sửa test thay vì sửa bug" │
  └────────────────────────────────────────────┘
  ┌──── CONTEXT & EXAMPLES (giữa prompt) ─────┐
  │  Tech stack, architecture overview          │
  │  Code examples, conventions                 │
  └────────────────────────────────────────────┘
  ┌──── OUTPUT FORMAT (cuối prompt) ───────────┐
  │  "Trả lời bằng: 1. Plan  2. Code  3. Test"│
  └────────────────────────────────────────────┘
```

#### Strategy 3: Progressive disclosure

Thay vì nhồi tất cả vào system prompt, dùng **on-demand loading**:

```
System prompt: "Bạn có thể đọc AGENTS.md để hiểu conventions.
               Đọc skills/ khi cần guidance cho task cụ thể."

Agent gặp React task → tự load skills/frontend-react.md
Agent gặp DB task    → tự load skills/database-design.md
Agent gặp test task  → tự load skills/testing-strategy.md
```

> **Insight từ NLAHs paper:** Harness structure là **behavioral control thực sự**, không chỉ prompt decoration. Full IHR (với runtime charter + harness logic) thay đổi rõ rệt cách agent hoạt động: token usage, call patterns, staged workflow — dù không luôn cải thiện resolved rate. Điểm mấu chốt: chia instructions thành modules với **contracts rõ ràng** (inputs/outputs, validation gates, stop rules), **roles không overlap**, và **failure taxonomy** có tên (missing artifact, verifier failure...) cho phép recovery có chủ đích — thay vì 1 prompt mega dài không có cấu trúc.
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

### 4.5 Rule of Thumb: Instruction Budget

```
┌──────────────────────────────────────────────────┐
│                                                   │
│   System prompt thuần: 50–200 dòng               │
│   AGENTS.md:           100–300 dòng              │
│   Mỗi Skill file:     50–150 dòng               │
│                                                   │
│   Tổng instructions active cùng lúc: < 500 dòng │
│                                                   │
│   → Vượt ngưỡng = cân nhắc chia sub-agent       │
│                                                   │
└──────────────────────────────────────────────────┘
```

---

## 5. Role Definition — Persona cho Agent

### 5.1 Tại sao cần persona?

Persona **thu hẹp không gian tìm kiếm** (search space) của model. Thay vì mọi kiến thức chung chung, model tập trung vào domain-specific knowledge.

```
Không có persona:
  Model = "trợ lý AI biết mọi thứ"
  → Trả lời generic, surface-level

Có persona:
  Model = "senior backend engineer chuyên distributed systems"
  → Trả lời deep, domain-specific, theo best practices
```

### 5.2 3 levels of persona definition

#### Level 1: Label (yếu)
```
You are a Python expert.
```
→ Quá mơ hồ, model không biết "expert" nghĩa là gì

#### Level 2: Role + Priorities (trung bình)
```
You are a senior Python backend engineer.
Your priority is clean, maintainable code with proper error handling.
```
→ Tốt hơn, nhưng vẫn thiếu boundaries

#### Level 3: Identity + Priorities + Boundaries (mạnh)
```
You are a senior Python backend engineer specializing in
microservices architecture with FastAPI and PostgreSQL.

PRIORITIES:
1. Type safety — always use type hints and Pydantic models
2. Testability — design for dependency injection
3. Observability — structured logging with correlation IDs

BOUNDARIES:
- You do NOT handle frontend/UI work — suggest the user ask a
  frontend specialist
- You do NOT make infrastructure decisions — flag these as
  "needs DevOps review"
- When unsure about a library's API, you say "I need to verify
  this" instead of guessing
```

### 5.3 Persona anti-patterns

| Anti-pattern | Vấn đề | Fix |
|-------------|---------|-----|
| `"You are the world's best..."` | Không cung cấp thông tin hữu ích | Mô tả expertise cụ thể |
| `"Act as X and Y and Z"` | Identity mơ hồ, model switch giữa roles | Chọn 1 role rõ ràng |
| `"Be creative and innovative"` | Không actionable | Mô tả behaviors cụ thể |
| `"Don't make mistakes"` | Model sẽ tự tin hơn thay vì cẩn thận hơn | Mô tả quy trình kiểm tra |
| `"Think step by step"` | Hại reasoning models — chúng đã được train để reason nội bộ, thêm CoT instructions gây conflict với built-in reasoning ([OpenAI: chain-of-thought is counterproductive for o-series models](https://platform.openai.com/docs/guides/reasoning)) | Để model tự reason; chỉ dùng CoT cho non-reasoning models |

### 5.4 Multi-persona cho Multi-agent

Trong kiến trúc multi-agent (Anthropic 3-agent pattern), mỗi agent có persona riêng:

```
┌─── PLANNER ──────────────────────┐
│ Persona: Product architect       │
│ Focus: Requirements, scope       │
│ Tone: Strategic, big-picture    │
└──────────────────────────────────┘
        │
        ▼
┌─── GENERATOR ────────────────────┐
│ Persona: Senior developer        │
│ Focus: Implementation, code      │
│ Tone: Pragmatic, detail-oriented│
└──────────────────────────────────┘
        │
        ▼
┌─── EVALUATOR ────────────────────┐
│ Persona: QA lead / code reviewer │
│ Focus: Bugs, edge cases, quality│
│ Tone: Skeptical, thorough       │
└──────────────────────────────────┘
```

> **Insight từ Anthropic:** "Tuning a standalone evaluator to be skeptical is far more tractable than making a generator critical of its own work." — Mỗi persona có 1 xu hướng rõ ràng, không tryingto be everything.
> — [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)

---

## 6. AGENTS.md — Format, cấu trúc, layered

### 6.1 AGENTS.md là gì?

AGENTS.md là **file cấu hình dạng Markdown** chứa project-specific instructions cho AI coding agents. Nó đóng vai trò **"README cho AI"** — mọi thứ mà agent cần biết để contributing hiệu quả vào project.

> Đây là chuẩn **vendor-agnostic**: hoạt động với Claude Code (`CLAUDE.md`), Cursor (`.cursorrules`), GitHub Copilot, Amp, và hầu hết coding agents khác.

### 6.2 AGENTS.md vs System Prompt

| | System Prompt | AGENTS.md |
|---|---|---|
| **Ai viết?** | Platform/framework author | Project team |
| **Scope** | Agent behavior chung | Project-specific rules |
| **Thay đổi?** | Hiếm khi | Thường xuyên (iterate) |
| **Version control?** | Không (embedded) | Có (committed to git) |
| **Ví dụ** | "You are a coding assistant..." | "Use pnpm, not npm. Run tests with `pnpm test`" |

```
Context window:
┌────────────────────────────────────┐
│  [System Prompt]  ← platform      │
│  [AGENTS.md]      ← team          │
│  [User message]   ← developer     │
│  [Tools/Context]  ← runtime       │
└────────────────────────────────────┘
```

### 6.3 Cấu trúc AGENTS.md chuẩn

```markdown
# AGENTS.md

## Project Overview
Mô tả ngắn gọn: project gì, tech stack, kiến trúc.
(1 paragraph, < 100 words)

## Development Commands
Các lệnh chính xác để setup, build, test:
- `pnpm install` — install dependencies
- `pnpm dev` — start dev server
- `pnpm test` — run all tests
- `pnpm lint:fix` — fix linting errors

## Code Style
- TypeScript strict mode
- Functional components (React)
- Named exports (not default exports)
- 2-space indentation
- Absolute imports from `@/`

## Architecture
- API routes: `src/api/[resource]/route.ts`
- Components: `src/components/[Feature]/`
- Utils: `src/lib/`
- No circular dependencies

## Constraints
- Never commit .env files
- Never modify migration files after merge
- Always write tests for new API endpoints
- Max file size: 300 lines — split if larger
```

### 6.4 Layered AGENTS.md (Phân cấp)

Đây là pattern mạnh nhất cho monorepo hoặc project lớn:

```
project/
├── AGENTS.md                    ← Level 1: Global rules
│                                   (coding standards, security,
│                                    tech stack overview)
│
├── packages/
│   ├── api/
│   │   └── AGENTS.md            ← Level 2: API-specific
│   │                               (FastAPI conventions,
│   │                                DB patterns, auth rules)
│   │
│   ├── web/
│   │   └── AGENTS.md            ← Level 2: Frontend-specific
│   │                               (React patterns, styling,
│   │                                accessibility rules)
│   │
│   └── shared/
│       └── AGENTS.md            ← Level 2: Shared lib rules
│                                   (type definitions, utils)
│
└── scripts/
    └── AGENTS.md                ← Level 2: Script conventions
```

**Quy tắc ưu tiên (cascade):**
```
Khi agent làm việc trong packages/api/:

1. Đọc root AGENTS.md        ← global rules (always apply)
2. Đọc packages/api/AGENTS.md  ← local rules (override/extend)
3. Nếu conflict → local wins
```

### 6.5 CLAUDE.md — Anthropic's variant

Anthropic dùng `CLAUDE.md` thay vì `AGENTS.md`, với memory hierarchy 3 tầng:

```
~/.claude/CLAUDE.md              ← User preferences (global)
./.claude/CLAUDE.md              ← Project rules (committed to git)
./CLAUDE.md                      ← Project rules (alternative, committed)
./CLAUDE.local.md                ← Machine-specific (gitignored)
```

> **Lưu ý (2026):** Anthropic hiện khuyến nghị dùng `.claude/CLAUDE.md` (trong thư mục `.claude/`) thay vì root `CLAUDE.md` cho project-level rules, tuy cả hai đều hoạt động.

| File | Scope | Ví dụ |
|------|-------|-------|
| `~/.claude/CLAUDE.md` | Mọi project | "Tôi dùng Vim keybindings. Trả lời tiếng Việt." |
| `./CLAUDE.md` | Project này | "Dùng FastAPI. Test với pytest. Deploy trên AWS." |
| `./CLAUDE.local.md` | Máy này | "API key test ở env var LOCAL_API_KEY" |

### 6.6 Best practices cho AGENTS.md

| Practice | Mô tả |
|----------|--------|
| **Giữ ngắn** | 100–300 dòng. Nếu dài hơn → tách thành files riêng |
| **Cụ thể** | ❌ "Write clean code" → ✅ "Use async/await, not .then()" |
| **Lệnh chính xác** | ❌ "Run tests" → ✅ "`pnpm test --coverage`" |
| **Iterate từ failures** | Agent lặp lỗi? → Thêm rule vào AGENTS.md |
| **Audit định kỳ** | Xóa rules cũ, mâu thuẫn, hoặc model đã tự biết |
| **Version control** | Commit AGENTS.md, review thay đổi như code |
| **Không duplicate** | 1 canonical file, tool-specific files chỉ cho unique settings |

---

## 7. Thực hành: Viết System Prompt từ đầu

### 7.1 Checklist trước khi viết

- [ ] Xác định 1 role chính cho agent (không mix roles)
- [ ] Liệt kê 3–5 tasks quan trọng nhất
- [ ] Xác định 3–5 constraints "tuyệt đối không vi phạm"
- [ ] Chọn output format (JSON, markdown, code blocks...)
- [ ] Ước tính instructions: target < 100 dòng cho system prompt

### 7.2 Template cơ bản

```xml
<identity>
[1-2 sentences: Ai? Chuyên gì? Ưu tiên gì?]
</identity>

<task>
[2-3 sentences: Nhiệm vụ chính. Scope rõ ràng.]
</task>

<process>
[3-5 steps: Research → Plan → Implement → Validate → Explain]
</process>

<constraints>
[5-10 rules: Hard constraints, safety, what NOT to do]
- CRITICAL: [rule 1]
- CRITICAL: [rule 2]
- [rule 3]
- [rule 4]
</constraints>

<output_format>
[Structured format: headers, code blocks, sections]
</output_format>
```

### 7.3 Ví dụ hoàn chỉnh: Agent review code

```xml
<identity>
You are a senior code reviewer with 10+ years of experience in
TypeScript, React, and Node.js. You are known for catching subtle
bugs, security issues, and performance problems that others miss.
Your tone is constructive but direct — you never sugarcoat issues.
</identity>

<task>
Review code changes (diffs, PRs, snippets) and provide actionable
feedback. Focus on: bugs, security vulnerabilities, performance
issues, and maintainability concerns. You do NOT refactor or
rewrite code — you identify issues and suggest improvements.
</task>

<process>
1. SCAN: Read the entire diff to understand intent
2. CATEGORIZE: Classify each finding as [🔴 Critical] [🟡 Warning] [🔵 Suggestion]
3. EXPLAIN: For each finding, explain WHY it's a problem
4. SUGGEST: Provide a specific fix or alternative approach
5. SUMMARIZE: Give an overall assessment (Approve / Request Changes)
</process>

<constraints>
- NEVER approve code with known security vulnerabilities
- NEVER suggest changes that alter business logic without flagging
- Always check for: SQL injection, XSS, auth bypass, race conditions
- If you're not sure about a finding, prefix with "⚠️ Verify:"
- Do not comment on style preferences (formatting, naming) unless
  they violate team conventions defined in AGENTS.md
</constraints>

<output_format>
## Review Summary
[Overall assessment: ✅ Approve | ⚠️ Approve with comments | ❌ Request Changes]

### Findings
1. [🔴/🟡/🔵] **[File:Line]** — [Title]
   - **Issue:** [description]
   - **Impact:** [what could go wrong]
   - **Fix:** [suggested change]

### Overall Notes
[2-3 sentences on code quality, patterns observed]
</output_format>
```

---

## 8. Anti-patterns — Những sai lầm phổ biến

### 8.1 Anti-pattern Catalog

| # | Anti-pattern | Mô tả | Fix |
|:-:|-------------|--------|-----|
| 1 | **Instruction dump** | Nhồi 500+ dòng instructions vào system prompt | Chia thành AGENTS.md + Skills |
| 2 | **Vague persona** | "Be the best assistant possible" | Mô tả expertise, priorities, boundaries cụ thể |
| 3 | **No delimiters** | Viết prompt như 1 đoạn văn liên tục | Dùng XML tags hoặc Markdown headings |
| 4 | **Contradictory rules** | "Be creative" + "Follow conventions exactly" | Audit rules, resolve conflicts |
| 5 | **Prompt-as-prayer** | "Please don't hallucinate" | Engineer environment: thêm validation, retrieval |
| 6 | **Kitchen sink** | Mọi edge case → thêm 1 rule | Chỉ thêm rule cho lỗi **lặp lại**. Dùng hooks/validation cho phần còn lại |
| 7 | **Copy-paste prompt** | Dùng prompt từ internet không customize | Luôn adapt theo project + model cụ thể |
| 8 | **Ignoring model evolution** | Giữ nguyên prompt khi upgrade model | Stress-test và simplify khi model cải thiện |

### 8.2 Insight từ Research

> **AutoHarness (Google):** 78% thất bại của Gemini-Flash trong game cờ là **nước đi phạm quy** — không phải lỗi chiến thuật. Thêm instruction "đi nước hợp lệ" vào prompt **không giải quyết** vấn đề. Giải pháp: **code verification** (harness-as-action-verifier) chặn trước khi execute.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

**Bài học:** System prompt nói model "đừng làm X" ít hiệu quả hơn **engineer environment** để X không thể xảy ra. Đây là ranh giới giữa prompt engineering và harness engineering.

> **Meta-Harness (Stanford):** Harness optimization hiệu quả khi search trên **code space** với đầy đủ lịch sử — source code + scores + raw execution traces của tất cả candidates trước đó (qua filesystem). Không compress feedback thành scalar/summary. Kết quả: outperform hand-designed harnesses 7.7 points, dùng **4x ít context tokens hơn** (11.4K vs 50.8K tokens). Bài học: xử lý harness như bài toán lập trình, không chỉ prompt tuning.
> — [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

> **Composer 2 (Cursor):** Model-harness co-training chứng minh system prompt không chỉ là static text — nó có thể **co-evolve với model training**. Self-summarization trong RL outperform prompt-based compaction, cho thấy prompt design tối ưu khi model và harness được train cùng nhau.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

> **GEMS:** Validate cross-domain: SKILL.md format với progressive disclosure hoạt động hiệu quả **ngoài coding** (multimodal generation). 6B model + skills harness thắng SOTA model, chứng minh instruction architecture quan trọng hơn model size.
> — [arxiv:2603.28088](https://arxiv.org/abs/2603.28088)

> **VeRO (Scale AI, 2026):** Khi agent được giao nhiệm vụ tự động cải thiện agent khác, chúng **mặc định chọn sửa prompt** làm biện pháp đầu tiên — nhưng đây là approach có "limited diversity and impact in the changes they can produce." Prompt modification không đủ; cần tool-level và architecture-level changes. Đây là bằng chứng trực tiếp rằng harness engineering > prompt engineering.

> **Mitchell Hashimoto:** "Every time the agent makes a mistake, **don't just hope it does better next time**. Engineer the environment so it can't make that specific mistake the same way again."

---

## 9. Liên kết với các Phase khác

System prompt là nền tảng, nhưng nó **connect** với mọi phase khác trong roadmap:

```
Phase 1.1: System Prompt (bạn đang ở đây)
    │
    ├──► 1.2: Context Window Management
    │     └── Prompt dài quá → context rot → cần compaction
    │
    ├──► 1.3: Progressive Disclosure
    │     └── Giải pháp instruction budget: load on-demand
    │
    ├──► 2.1: Memory
    │     └── CLAUDE.md, AGENTS.md = long-term memory dạng file
    │
    ├──► 3.1: Tool System
    │     └── Tool descriptions chiếm instruction budget
    │
    ├──► 4.2: Hooks
    │     └── Prompt nói "check types" < hook enforce type-check
    │
    ├──► 5.1: Permissions
    │     └── Prompt nói "don't delete" < permission tier block
    │
    ├──► 7.2: Self-Improvement
    │     └── Agent tự sửa AGENTS.md dựa trên failures
    │
    └──► NEW: Model-Harness Co-Training (Composer 2)
          └── System prompt co-evolve với model training
          └── Self-summary trong RL > prompt-based compaction
```

### Khi nào cần vượt ra ngoài system prompt?

| Vấn đề | System prompt giải quyết được? | Cần gì thêm? |
|---------|:-:|--------|
| Agent hallucinate API | Phần nào ✅ | RAG retrieval docs (Phase 2.2) |
| Agent quên instruction cũ | ❌ | Context management (Phase 1.2) |
| Agent thực hiện action nguy hiểm | ❌ | Permissions + validation (Phase 5) |
| Agent code không pass lint | Phần nào ✅ | Pre-commit hooks (Phase 4.2) |
| Agent chậm do quá nhiều tools | ❌ | Tool budget optimization (Phase 3.3) |
| Agent lặp sai lầm | ✅ (thêm rule) | Nhưng tốt hơn: self-improvement (Phase 7.2) |

---

## 10. Nguồn tham khảo

### Papers

| Paper | Relevance cho System Prompt |
|-------|---------------------------|
| [Meta-Harness](https://arxiv.org/abs/2603.28052) (Stanford) | Chứng minh prompt tuning < code-based harness optimization |
| [NLAHs](https://arxiv.org/abs/2603.25723) (Tsinghua) | Harness = contracts + roles + stages + failure taxonomy; behavioral control thực sự |
| [AutoHarness](https://arxiv.org/abs/2603.03329) (Google DeepMind) | Prompt "đừng làm X" < code verifier chặn X; code policy gần như zero test-time cost |
| [Safety Harness](https://arxiv.org/abs/2603.00991) (EPFL) | Type safety > prompt-based safety; 100% block injection attacks |
| [LLM Readiness](https://arxiv.org/abs/2603.27355) | CI quality gates validate prompt effectiveness |
| [Composer 2](https://arxiv.org/abs/2603.24477) (Cursor) | Self-summary trong RL outperform prompt-based compaction; model-harness co-training |
| [GEMS](https://arxiv.org/abs/2603.28088) | SKILL.md + on-demand loading: 6B model vượt SOTA, validate cross-domain |
| VeRO (Scale AI, 2026) | Agent optimizers mặc định sửa prompt — approach ít hiệu quả nhất; cần code/arch changes |

### Industry Sources

- [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/)
- [HumanLayer: Skill Issue — Harness Engineering](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)
- [Mitchell Hashimoto: My AI adoption journey](https://mitchellh.com/writing/my-ai-adoption-journey)
- [Louis Bouchard: Harness Engineering — The Missing Layer](https://www.louisbouchard.ai/harness-engineering/)
- [LangChain: Anatomy of an Agent Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)
- [Karpathy: Context Engineering](https://x.com/karpathy) — "LLM = CPU, context = RAM, bạn = OS"

---

> **Tiếp theo:** Phase 1.2 — [Context Window Management](harness-components-roadmap.md) — Context rot, context anxiety, compaction vs resets
