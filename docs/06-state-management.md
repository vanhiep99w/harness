# State Management — Theo dõi tiến trình và trạng thái Agent

> **Phase 2.3** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Context Engineering** — quyết định "model biết gì"
>
> Nguồn: VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), LLM Readiness [arxiv:2603.27355](https://arxiv.org/abs/2603.27355), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), DIG to Heal [arxiv:2603.00309](https://arxiv.org/abs/2603.00309), Anthropic, OpenAI, Mitchell Hashimoto

---

## Mục lục

1. [State Management là gì?](#1-state-management-là-gì)
2. [Tại sao State Management là Phase 2.3?](#2-tại-sao-state-management-là-phase-23)
3. [Task State — Theo dõi tiến trình công việc](#3-task-state--theo-dõi-tiến-trình-công-việc)
4. [Artifacts — Structured outputs agent tạo ra](#4-artifacts--structured-outputs-agent-tạo-ra)
5. [Git as State — Version control như state layer](#5-git-as-state--version-control-như-state-layer)
6. [Sprint Contracts — Đồng thuận trước khi code](#6-sprint-contracts--đồng-thuận-trước-khi-code)
7. [Checkpoint & Resume — Lưu và phục hồi tiến trình](#7-checkpoint--resume--lưu-và-phục-hồi-tiến-trình)
8. [State Machine Pattern — Agent lifecycle](#8-state-machine-pattern--agent-lifecycle)
9. [Multi-agent State — Shared vs isolated state](#9-multi-agent-state--shared-vs-isolated-state)
10. [Thực hành: Thiết kế State System](#10-thực-hành-thiết-kế-state-system)
11. [Anti-patterns](#11-anti-patterns)
12. [Nguồn tham khảo](#12-nguồn-tham-khảo)

---

## 1. State Management là gì?

### Định nghĩa

> **State Management** = hệ thống **theo dõi, lưu trữ, và khôi phục** toàn bộ trạng thái hoạt động của agent — bao gồm task gì đang làm, đã làm xong gì, file nào đã tạo, và tiến trình tổng thể.

### Khác biệt với Memory (Phase 2.1)

```
Memory (2.1) = Agent nhớ GÌ (kinh nghiệm, tri thức, patterns)
State (2.3)  = Agent biết ĐANG Ở ĐÂU trong workflow hiện tại

Ví dụ:
  Memory: "Lần trước fix DB bug bằng cách thêm finally block"     ← kinh nghiệm
  State:  "Đang implement task 3/8: Auth middleware. Tests: 4/7 pass" ← tiến trình

Memory = long-term, cross-project
State  = task-specific, current workflow
```

### Phép ẩn dụ

```
Agent KHÔNG CÓ state management = thợ xây không có bản vẽ
  → Xây xong bức tường, quên phải xây bức nào tiếp
  → Quay lại thấy công trình dang dở, không biết đang ở bước nào
  → Xây lại cái đã xây → lãng phí

Agent CÓ state management = thợ xây có bản vẽ + checklist
  → Biết chính xác bước tiếp theo
  → Nghỉ giữa chừng → quay lại → đọc checklist → tiếp tục
  → Không bao giờ xây 2 lần cùng 1 bước
```

---

## 2. Tại sao State Management là Phase 2.3?

### Mối liên hệ

```
Phase 2.1: Memory      → Agent nhớ kinh nghiệm quá khứ
Phase 2.2: RAG         → Agent tra cứu kiến thức bên ngoài
Phase 2.3: State Mgmt  → Agent theo dõi tiến trình hiện tại ← BẠN ĐANG Ở ĐÂY
```

State Management cần Memory (2.1) tạo foundation:
- Memory lưu progress log (persistence layer)
- Memory cung cấp orientation protocol (resume from checkpoint)

State Management cần RAG (2.2) hỗ trợ:
- RAG cung cấp context cho task hiện tại
- State tracker biết khi nào cần retrieve thêm info

State Management là prerequisite cho:
- Phase 4.1 (Agent Loop): Loop cần biết state → quyết định action
- Phase 7.1 (Long-running): Multi-hour tasks bắt buộc state persistence

---

## 3. Task State — Theo dõi tiến trình công việc

### 3.1 Tại sao cần task state?

```
KHÔNG CÓ task state:
  Session 1: Agent implement auth (1h)
  Session 2: Agent BẮT ĐẦU LẠI auth (context reset → quên)
  Session 3: Agent RE-IMPLEMENT auth lần thứ 3

  → 3 sessions, 1 feature, 0 progress

CÓ task state:
  Session 1: Agent implement auth → ghi state: "auth 80% done, còn tests"
  Session 2: Agent đọc state → tiếp tục: "viết tests cho auth"
  Session 3: Agent đọc state → "auth done ✅, bắt đầu DB module"

  → 3 sessions, 3 features, 100% progress
```

### 3.2 Task state structure

```yaml
# tasks.yaml — Source of truth cho agent
project:
  name: "E-commerce Backend"
  started: "2026-03-28"
  current_sprint: 2

tasks:
  - id: "auth-001"
    title: "JWT Authentication Module"
    status: "done"              # ← done, in_progress, todo, blocked
    completed: "2026-03-29"
    files:
      - src/auth/jwt.ts
      - src/middleware/auth.ts
      - tests/auth.test.ts
    tests: "12/12 pass"
    notes: "Using refresh token rotation"

  - id: "db-002"
    title: "Database Connection Pool"
    status: "in_progress"       # ← Agent đang làm task này
    started: "2026-03-30"
    progress: "70%"
    files:
      - src/db/pool.ts
      - src/db/queries.ts
    tests: "4/7 pass"
    blockers: []
    next_steps:
      - "Fix connection release in getUserById()"
      - "Add integration tests"

  - id: "api-003"
    title: "REST API Endpoints"
    status: "todo"
    depends_on: ["auth-001", "db-002"]
    estimated_effort: "medium"

  - id: "deploy-004"
    title: "CI/CD Pipeline"
    status: "blocked"
    blocked_by: "Waiting for API endpoints"
```

### 3.3 Formats cho task tracking

| Format | Best for | Ưu/Nhược |
|--------|---------|----------|
| **Markdown (TASKS.md)** | Đơn giản, human-readable | ✅ Dễ đọc, git-friendly | ❌ Khó parse |
| **YAML** | Structured, machine-readable | ✅ Dễ parse, flexible | ❌ Indent-sensitive |
| **JSON (features.json)** | Machine-first, agent-native | ✅ Agent parse dễ nhất | ❌ Human khó đọc |
| **Todoist-style (.todo)** | Minimal, quick entry | ✅ Nhanh | ❌ Không đủ metadata |

### 3.4 Anthropic's features.json pattern

> Từ [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents):

```json
{
  "features": [
    {
      "id": "auth",
      "title": "JWT Authentication",
      "tests": ["tests/auth.test.ts"],
      "passes": true,
      "notes": "Refresh token rotation implemented"
    },
    {
      "id": "db_pool",
      "title": "Database Connection Pool",
      "tests": ["tests/db.test.ts"],
      "passes": false,
      "notes": "3/7 tests failing — connection release bug"
    }
  ]
}
```

```
Agent workflow mỗi session:
  1. Đọc features.json
  2. Tìm feature có passes: false
  3. Implement/fix → chạy tests
  4. Update passes: true/false
  5. Commit + push

→ Verifiable progress: agent không nói "done" — TESTS nói "done"
```

---

## 4. Artifacts — Structured outputs agent tạo ra

### 4.1 Định nghĩa

> **Artifacts** = các outputs có cấu trúc mà agent **tạo ra trong quá trình làm việc**, được lưu trữ persistent để track work, handoff giữa sessions, và audit.

### 4.2 Artifact types

```
┌─── CODE ARTIFACTS ──────────────────────────────┐
│  • Source code files (*.ts, *.py, *.go)         │
│  • Test files (*.test.ts, *.spec.py)            │
│  • Config files (package.json, .env.example)    │
│  → Tracked by: Git                              │
└─────────────────────────────────────────────────┘

┌─── STATE ARTIFACTS ─────────────────────────────┐
│  • features.json — task tracking                │
│  • progress.md — living progress log            │
│  • decisions.md — architectural decisions       │
│  → Tracked by: Git + agent updates              │
└─────────────────────────────────────────────────┘

┌─── ANALYSIS ARTIFACTS ──────────────────────────┐
│  • Architecture diagrams (mermaid)              │
│  • Performance reports                          │
│  • Dependency analysis                          │
│  → Tracked by: Git, one-time creation           │
└─────────────────────────────────────────────────┘

┌─── COMMUNICATION ARTIFACTS ─────────────────────┐
│  • Summaries for human review                   │
│  • PR descriptions                              │
│  • Changelogs                                   │
│  → Tracked by: Git + PR systems                 │
└─────────────────────────────────────────────────┘
```

### 4.3 Artifact lifecycle

```
CREATE → UPDATE → VALIDATE → PERSIST → HANDOFF

  1. CREATE
     Agent tạo artifact khi bắt đầu task
     Ví dụ: tạo src/auth/jwt.ts

  2. UPDATE
     Agent cập nhật artifact trong quá trình work
     Ví dụ: thêm functions, fix bugs

  3. VALIDATE
     Agent chạy tests/linters để verify artifact
     Ví dụ: pnpm test → 12/12 pass ✅

  4. PERSIST
     Agent commit artifact vào git
     Ví dụ: git commit -m "feat: JWT auth with refresh tokens"

  5. HANDOFF
     Agent update state artifacts cho session tiếp
     Ví dụ: update features.json (passes: true)
```

### 4.4 Artifact ≠ Chat output

```
Sai: Agent trả lời code trong chat → user copy-paste → mất khi đóng chat
Đúng: Agent VIẾT code vào file → persist → available across sessions

Sai: Agent nói "tôi đã fix 5 bugs" → không ai tìm lại được
Đúng: Agent update progress.md: "Fixed 5 bugs: [details]" → traceable
```

---

## 5. Git as State — Version control như state layer

### 5.1 Tại sao Git?

> Git là **state management system tốt nhất cho coding agents** vì:

```
Git cho bạn:
  ✅ HISTORY    — toàn bộ changes over time
  ✅ ROLLBACK   — undo bất kỳ thay đổi nào
  ✅ BRANCHING  — thử nghiệm an toàn
  ✅ DIFF       — thấy chính xác agent thay đổi gì
  ✅ BLAME      — ai (agent/human) thay đổi dòng nào, khi nào
  ✅ MERGE      — kết hợp work từ nhiều agents/sessions
  ✅ PERSISTENT — state không bao giờ mất
  ✅ STANDARD   — mọi developer đã biết Git

Không team nào cần build custom state DB
khi Git đã là state layer tối ưu cho code.
```

### 5.2 Git patterns cho agents

```
Pattern 1: CHECKPOINT COMMITS
  Agent commit sau mỗi meaningful unit of work:

  $ git commit -m "feat(auth): implement JWT validation"
  $ git commit -m "test(auth): add 12 unit tests"
  $ git commit -m "fix(auth): handle expired token edge case"

  → Mỗi commit = 1 atomic state
  → Rollback bất kỳ lúc nào: git revert <sha>


Pattern 2: BRANCH PER TASK
  Agent tạo branch cho mỗi task:

  main─────────────┬─────────────────
                   │
  feat/auth────────┼──●──●──●──
                   │
  feat/db-pool─────┼──────●──●──

  → Task isolation: bugs trong 1 task không ảnh hưởng task khác
  → Clean merge: PR review per feature


Pattern 3: GIT TRAILERS (metadata)
  Embed agent metadata trong commit message:

  feat: Implement user registration endpoint

  - Added POST /api/users route
  - Validation with Zod schema
  - Password hashing with bcrypt

  Agent-Session: session-2026-03-31-14h
  Agent-Task: api-003
  Agent-Tests: 8/8 pass

  → Traceability: link commit ↔ agent session ↔ task


Pattern 4: GIT WORKTREE (VeRO pattern)
  > VeRO [arxiv:2602.22480]: Git worktree cho context isolation

  Mỗi agent instance = 1 git worktree riêng:
  /.worktrees/
    agent-1/  ← Agent 1 works on auth
    agent-2/  ← Agent 2 works on DB
    agent-3/  ← Agent 3 works on API

  → Parallel work, không conflict
  → Merge khi task complete
```

### 5.3 Git as audit trail

```
Câu hỏi thường gặp:
  "Agent đã thay đổi gì trong session vừa rồi?"
  → git log --oneline -20

  "Agent sửa file nào?"
  → git diff HEAD~5

  "Ai sửa dòng này? Agent hay human?"
  → git blame src/auth/jwt.ts

  "Agent optimize performance hay break tests?"
  → git stash && pnpm test (test trên version cũ)

  "Rollback agent's last session"
  → git revert --no-commit HEAD~3..HEAD
```

---

## 6. Sprint Contracts — Đồng thuận trước khi code

### 6.1 Vấn đề: Agent "drift"

```
KHÔNG CÓ sprint contract:
  User: "Build an auth system"
  Agent: (implements auth)
  Agent: (also refactors database)
  Agent: (also adds logging framework)
  Agent: (also changes UI components)
  Agent: (breaks 3 existing tests)
  
  3 giờ sau → user thấy: "Tôi chỉ muốn auth, tại sao agent sửa UI?"
  → Agent drift: làm nhiều hơn requested, phá vỡ boundaries
```

### 6.2 Sprint contract: Cấu trúc

> Từ [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps):

```markdown
## Sprint Contract

### Scope
- [ ] Implement JWT auth middleware
- [ ] Add login/register endpoints
- [ ] Write unit tests (target: 90% coverage)

### Out of Scope
- ❌ Database changes (separate sprint)
- ❌ UI changes
- ❌ Refactoring existing code

### Definition of Done
1. All unit tests pass
2. Linter: 0 errors
3. No existing tests broken
4. PR description written

### Constraints
- Max 3 new dependencies
- No breaking changes to existing API
- Use existing Zod schemas

### Verification
- Agent runs: pnpm test
- Agent runs: pnpm lint
- Agent checks: git diff --stat (scope check)
```

### 6.3 Generator-Evaluator pattern (preview Phase 5.4)

```
Sprint contract trong multi-agent architecture:

  ┌─── PLANNER AGENT ──────────────────────────┐
  │  Input: "Build auth system"                 │
  │  Output: Sprint contract (scope, DoD)       │
  └────────────────┬───────────────────────────┘
                   │ contract
                   ▼
  ┌─── GENERATOR AGENT ────────────────────────┐
  │  Input: Sprint contract                     │
  │  Output: Code + tests                       │
  │  → Implements within contract boundaries    │
  └────────────────┬───────────────────────────┘
                   │ code
                   ▼
  ┌─── EVALUATOR AGENT ────────────────────────┐
  │  Input: Code + contract                     │
  │  Check:                                      │
  │    ✅ Tests pass?                            │
  │    ✅ Within scope?                          │
  │    ✅ No broken tests?                       │
  │    ✅ Code quality?                          │
  │  Output: ACCEPT or REJECT + feedback        │
  └────────────────┬───────────────────────────┘
                   │
           ┌───────┴───────┐
           ▼               ▼
        ACCEPT          REJECT
        → Commit        → Generator retry với feedback
```

### 6.4 Self-imposed scope checking

Agent tự kiểm tra drift:

```
Cuối mỗi code session, agent chạy:

  1. SCOPE CHECK
     $ git diff --name-only
     → Verify: chỉ sửa files liên quan tới sprint scope

  2. TEST CHECK
     $ pnpm test
     → Verify: tất cả tests pass (cả cũ lẫn mới)

  3. IMPACT CHECK
     $ git diff --stat
     →  Verify: số changes hợp lý (< threshold)

  4. DEPENDENCY CHECK
     $ diff package.json <(git show HEAD:package.json)
     → Verify: không thêm dependencies ngoài plan

  Nếu bất kỳ check fail → agent tự UNDO hoặc FIX
  → Self-imposed guardrails, không cần human intervention
```

---

## 7. Checkpoint & Resume — Lưu và phục hồi tiến trình

### 7.1 Tại sao cần checkpoint?

```
Trường hợp cần resume:
  1. Context window đầy → phải reset
  2. Agent crash / timeout
  3. User tạm dừng (end of day)
  4. Model API outage
  5. Multi-session task (quá lớn cho 1 session)

Không có checkpoint:
  → Bắt đầu lại từ đầu → waste time/tokens

Có checkpoint:
  → Resume từ điểm dừng → minimal re-work
```

### 7.2 Checkpoint architecture

```
┌─── CHECKPOINT SYSTEM ─────────────────────────────────┐
│                                                        │
│  Layer 1: CODE CHECKPOINT (Git)                       │
│    git commit → code state được save                  │
│    git stash → WIP code preserved                     │
│                                                        │
│  Layer 2: TASK CHECKPOINT (File)                      │
│    features.json → task progress updated              │
│    progress.md → living log updated                   │
│                                                        │
│  Layer 3: CONTEXT CHECKPOINT (Summary)                │
│    Compact current context → save as summary          │
│    "Đang làm gì, stuck ở đâu, next step"            │
│                                                        │
│  Layer 4: ENVIRONMENT CHECKPOINT (Config)             │
│    .env state, installed deps, running services       │
│    Docker snapshot / VM fork (Composer 2's Anyrun)    │
│                                                        │
└────────────────────────────────────────────────────────┘
```

### 7.3 Resume protocol

```
Khi agent resume từ checkpoint:

  1. READ environment
     $ check: node/python/go version, ports, services

  2. READ code state
     $ git status
     $ git log --oneline -10
     $ git stash list

  3. READ task state
     $ cat features.json | jq '.[] | select(.passes==false)'
     → Identify next task

  4. READ context summary
     $ cat .memory/progress.md
     → Last session summary, insights, blockers

  5. VERIFY environment
     $ pnpm install    ← deps có thể đã thay đổi
     $ pnpm test       ← verify clean state

  6. PLAN next action
     → Dựa trên all above → quyết định bước tiếp
```

### 7.4 Composer 2: Anyrun — Environment checkpointing

> **Composer 2** [arxiv:2603.24477](https://arxiv.org/abs/2603.24477): Anyrun platform cho phép **fork/snapshot** toàn bộ execution environment:

```
Anyrun Architecture:
  ┌─── Firecracker VM ─────────────────┐
  │  Agent's execution environment     │
  │  Code + deps + system state        │
  │                                     │
  │  SNAPSHOT ───────────────────┐     │
  │    ├── Memory state          │     │
  │    ├── Filesystem state      │     │
  │    ├── Process state         │     │
  │    └── Network state         │     │
  │                              │     │
  │  FORK ──────────────┐       │     │
  │    └── Parallel runs │       │     │
  │       from same      │       │     │
  │       checkpoint     │       │     │
  └─────────────────────┘───────┘─────┘

→ Không chỉ save code state → save ENTIRE environment
→ Resume = instant (restore VM snapshot)
→ Fork = parallel exploration từ cùng checkpoint
```

---

## 8. State Machine Pattern — Agent lifecycle

### 8.1 Agent as State Machine

```
Thay vì coi agent là "chat loop", coi agent là STATE MACHINE:

  ┌────────┐     ┌───────────┐     ┌──────────┐
  │  IDLE  │────►│ PLANNING  │────►│ EXECUTING│
  └────────┘     └─────┬─────┘     └─────┬────┘
       ▲               │                  │
       │               ▼                  ▼
       │         ┌───────────┐     ┌──────────┐
       │         │  BLOCKED  │     │VALIDATING│
       │         └─────┬─────┘     └─────┬────┘
       │               │                  │
       │               ▼                  ▼
       │         ┌───────────┐     ┌──────────┐
       └─────────│ COMPLETED │◄────│ REVIEWING│
                 └───────────┘     └──────────┘

States:
  IDLE       → Chờ task mới
  PLANNING   → Phân tích task, tạo plan
  EXECUTING  → Viết code, chạy tools
  VALIDATING → Chạy tests, linter
  REVIEWING  → Self-review output
  BLOCKED    → Chờ human input hoặc external dependency
  COMPLETED  → Task done, update state
```

### 8.2 State transitions

```yaml
transitions:
  IDLE → PLANNING:
    trigger: "New task assigned"
    action: "Read task spec, create plan"

  PLANNING → EXECUTING:
    trigger: "Plan approved (self or human)"
    action: "Start implementation"

  EXECUTING → VALIDATING:
    trigger: "Code changes complete"
    action: "Run tests + linter"

  VALIDATING → EXECUTING:
    trigger: "Tests fail"
    action: "Fix bugs, re-implement"

  VALIDATING → REVIEWING:
    trigger: "Tests pass"
    action: "Self-review code quality"

  REVIEWING → COMPLETED:
    trigger: "Review pass"
    action: "Commit, update state, handoff"

  REVIEWING → EXECUTING:
    trigger: "Review finds issues"
    action: "Fix issues"

  ANY → BLOCKED:
    trigger: "Need human input / external dependency"
    action: "Save state, notify human, wait"

  BLOCKED → PLANNING:
    trigger: "Blocker resolved"
    action: "Re-plan based on new info"
```

### 8.3 Persistent state object

```typescript
// agent-state.ts — Agent's current state
interface AgentState {
  // Current lifecycle
  phase: "idle" | "planning" | "executing" | "validating" | "reviewing" | "blocked" | "completed";
  
  // Current task
  currentTask: {
    id: string;
    title: string;
    plan: string[];          // Steps planned
    currentStep: number;     // Current step index
    startedAt: string;
  } | null;
  
  // Progress
  tasks: {
    completed: string[];     // Task IDs done
    inProgress: string[];    // Currently working
    todo: string[];          // Backlog
    blocked: string[];       // Waiting
  };
  
  // Environment
  environment: {
    branch: string;          // Current git branch
    lastCommit: string;      // Last commit SHA
    testsPassing: boolean;   // Last test run
    lintClean: boolean;      // Last lint run
  };
  
  // Session meta
  session: {
    id: string;
    startedAt: string;
    tokensUsed: number;
    actionsCount: number;
  };
}
```

---

## 9. Multi-agent State — Shared vs isolated state

### 9.1 Vấn đề: Nhiều agent, 1 codebase

```
KHÔNG CÓ state coordination:
  Agent 1: Edit file auth.ts (line 42)
  Agent 2: Edit file auth.ts (line 50) — cùng lúc
  → CONFLICT: cả hai agents merge fail

CÓ state coordination:
  Agent 1: Lock auth.ts → edit → commit → release
  Agent 2: Wait → read updated auth.ts → edit → commit
  → NO CONFLICT: sequential access
```

### 9.2 Patterns cho multi-agent state

| Pattern | Mô tả | Phù hợp khi |
|---------|--------|-------------|
| **File locking** | Agent lock file trước khi edit | Simple, sequential tasks |
| **Git worktrees** | Mỗi agent = 1 worktree riêng | Parallel, independent tasks |
| **Task partitioning** | Mỗi agent owns riêng 1 set files | Non-overlapping responsibilities |
| **Shared state file** | Tất cả agents đọc/ghi cùng state file | Need global view |
| **Message passing** | Agents giao tiếp qua messages, không shared state | Loosely coupled |

### 9.3 DIG pattern cho multi-agent observability

> **DIG to Heal** [arxiv:2603.00309](https://arxiv.org/abs/2603.00309): Dynamic Interaction Graph cho observable multi-agent state:

```
Thay vì mỗi agent track state riêng lẻ:
  Agent 1: my_state.json
  Agent 2: my_state.json
  Agent 3: my_state.json
  → Không ai biết agent khác đang làm gì

DIG approach:
  ┌─── Dynamic Interaction Graph ──────────┐
  │                                         │
  │   Agent 1 ──activates──► Agent 2       │
  │      │                     │            │
  │      │                     ▼            │
  │      └──shares_state──► Agent 3        │
  │                            │            │
  │                     ┌──────▼──────┐    │
  │                     │ GLOBAL VIEW │    │
  │                     │ of all      │    │
  │                     │ interactions│    │
  │                     └─────────────┘    │
  └─────────────────────────────────────────┘

→ Observable: ai làm gì, khi nào, ảnh hưởng ai
→ Healable: detect redundant work → intervene
→ Scalable: thêm agent → graph tự extend
```

---

## 10. Thực hành: Thiết kế State System

### 10.1 Decision framework

```
                    Project complexity?
                          │
              ┌───────────┴───────────┐
              ▼                       ▼
        Single task              Multi-task
        (< 1 hour)              (hours/days)
              │                       │
              ▼                       │
        Git commits          ┌────────┴────────┐
        + simple log         ▼                  ▼
        (đủ rồi)        Single agent         Multi-agent
                              │                 │
                              ▼                 ▼
                        features.json      Git worktrees
                        + progress.md      + shared state
                        + git checkpoints  + DIG observability
```

### 10.2 Minimal viable state system

```markdown
## Minimal State System (bắt đầu từ đây)

### Files required:
project/
├── TASKS.md               ← Simple task list
├── .memory/
│   └── progress.md        ← Living progress log
└── (git history)           ← Implicit state via commits

### TASKS.md format:
## Current Sprint

- [x] Auth: JWT middleware
- [x] Auth: Login/register endpoints  
- [ ] DB: Connection pool optimization    ← IN PROGRESS
- [ ] API: User CRUD endpoints
- [ ] Deploy: CI/CD pipeline

## Done
- Auth module (Sprint 1)

### Agent workflow:
1. Read TASKS.md → find unchecked items
2. Work on first unchecked item
3. Run tests
4. If pass: check item [x], commit, update progress.md
5. If fail: debug, retry from step 2
```

### 10.3 Production state system

```markdown
## Production State System (scale lên khi cần)

### Files required:
project/
├── features.json           ← Machine-readable task state
├── .memory/
│   ├── progress.md         ← Living progress log
│   ├── decisions.md        ← Architecture decisions record
│   ├── episodes/           ← Structured experience logs
│   └── sprint-contract.md  ← Current sprint scope
├── AGENTS.md               ← Procedural memory
└── (git history)           ← Code state + audit trail

### Agent workflow:
1. ORIENT: Read features.json + progress.md + git log
2. PLAN: Select next task, verify it's in sprint scope
3. EXECUTE: Implement within scope boundaries
4. VALIDATE: Run tests + lint + scope check
5. PERSIST: Commit code + update features.json + progress.md
6. EVALUATE: Self-review quality
7. HANDOFF: If session ending → comprehensive summary in progress.md
```

### 10.4 Implementation template: features.json

```json
{
  "_meta": {
    "project": "E-commerce Backend",
    "sprint": 2,
    "started": "2026-03-30",
    "agent_version": "claude-4.6"
  },
  "features": [
    {
      "id": "auth",
      "title": "JWT Authentication",
      "status": "done",
      "tests": ["tests/auth/*.test.ts"],
      "passes": true,
      "files": [
        "src/auth/jwt.ts",
        "src/auth/middleware.ts",
        "src/auth/routes.ts"
      ],
      "completed_at": "2026-03-29T15:30:00Z",
      "commits": ["a1b2c3d", "e4f5g6h"]
    },
    {
      "id": "db_pool",
      "title": "Database Connection Pool",
      "status": "in_progress",
      "tests": ["tests/db/*.test.ts"],
      "passes": false,
      "files": [
        "src/db/pool.ts",
        "src/db/queries.ts"
      ],
      "progress_pct": 70,
      "blockers": [],
      "next_steps": [
        "Fix connection release in getUserById()",
        "Add 3 integration tests"
      ]
    }
  ]
}
```

---

## 11. Anti-patterns

| # | Anti-pattern | Mô tả | Fix |
|:-:|-------------|--------|-----|
| 1 | **Stateless agent** | Agent không track progress → restart mỗi session | features.json + progress.md tối thiểu |
| 2 | **Chat-only state** | State chỉ tồn tại trong chat history → mất khi reset | Persist state vào files, commit vào git |
| 3 | **No checkpoints** | Agent chạy 2 giờ không commit → crash → mất hết | Commit sau mỗi meaningful change |
| 4 | **No scope** | Agent không có boundaries → drift sang tasks khác | Sprint contracts với clear scope + DoD |
| 5 | **Verbal progress** | Agent nói "done" nhưng không verify | Test-based verification: passes: true/false |
| 6 | **No rollback** | Agent phá code nhưng không thể undo | Git checkpoints, branch per task |
| 7 | **State bloat** | State file quá lớn, agent mất thời gian parse | Periodic cleanup, archive completed tasks |
| 8 | **Optimistic state** | Agent mark "done" mà test vẫn fail | Only mark done when verification passes |
| 9 | **Single point of failure** | 1 state file cho nhiều agents → race condition | Git worktrees hoặc task partitioning |
| 10 | **No audit trail** | Không biết agent đã làm gì, khi nào | Git trailers, session IDs in commits |

---

## 12. Nguồn tham khảo

### Papers

| Paper | Relevance cho State Management |
|-------|-------------------------------|
| [VeRO](https://arxiv.org/abs/2602.22480) | Git worktree for state isolation; experiment DB lưu traces + scores |
| [NLAHs](https://arxiv.org/abs/2603.25723) (Tsinghua) | Durable State — state persist xuyên suốt harness steps |
| [LLM Readiness](https://arxiv.org/abs/2603.27355) | Quality gates validate state transitions; readiness scoring |
| [Composer 2](https://arxiv.org/abs/2603.24477) (Cursor) | Anyrun: environment checkpointing via VM fork/snapshot |
| [DIG to Heal](https://arxiv.org/abs/2603.00309) | Observable multi-agent state via Dynamic Interaction Graph |
| [Meta-Harness](https://arxiv.org/abs/2603.28052) (Stanford) | Harness as code search problem → state = search trajectory |

### Industry Sources

- [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) — Planner → Generator ↔ Evaluator; sprint contracts
- [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — features.json, context resets, handoff artifacts
- [OpenAI: Harness engineering](https://openai.com/index/harness-engineering/) — Garbage collection agents; state consistency
- [Mitchell Hashimoto](https://mitchellh.com/writing/my-ai-adoption-journey) — "Engineer environment to prevent mistakes"

### Liên kết nội bộ

- [Phase 1.2: Context Window](02-context-window-management.md) — Context resets, handoff to files
- [Phase 2.1: Memory](04-memory.md) — Orientation protocol, progress.md, episodic memory
- [Phase 2.2: RAG](05-retrieval-rag.md) — Retrieve context cho current task

---

> **Tiếp theo:** Phase 3.1 — Tool System — Function calling, tool definitions, tool routing
