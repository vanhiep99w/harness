# Long-Running Sessions — Harness cho agent chạy nhiều giờ

> **Phase 7.1** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Advanced Patterns** — "Harness cho long-running agents"
>
> Nguồn: [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents), [Anthropic — Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps), [Anthropic — 2026 Agentic Coding Trends Report](https://resources.anthropic.com/2026-agentic-coding-trends-report), [Claude Agent SDK — Sessions](https://platform.claude.com/docs/en/agent-sdk/sessions), [Claude Agent SDK — File Checkpointing](https://platform.claude.com/docs/en/agent-sdk/file-checkpointing), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), [TerminalBench 2.0](https://www.tbench.ai/), Focus Agent [arxiv:2601.07190](https://arxiv.org/abs/2601.07190), VeRO [arxiv:2602.22480](https://arxiv.org/abs/2602.22480), [Mitchell Hashimoto — My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey)

---

## Mục lục

1. [Long-Running Sessions là gì?](#1-long-running-sessions-là-gì)
2. [Tại sao Long-Running Sessions là Phase 7?](#2-tại-sao-long-running-sessions-là-phase-7)
3. [Failure Modes Đặc Trưng của Long Sessions](#3-failure-modes-đặc-trưng-của-long-sessions)
4. [Multi-hour Autonomous Coding — Thực tế từ Research](#4-multi-hour-autonomous-coding--thực-tế-từ-research)
5. [Session Management — Khi nào Reset, khi nào Compact?](#5-session-management--khi-nào-reset-khi-nào-compact)
6. [Checkpoint & Resume — Claude Agent SDK](#6-checkpoint--resume--claude-agent-sdk)
7. [Sprint-based Decomposition — Kiến trúc chủ đạo](#7-sprint-based-decomposition--kiến-trúc-chủ-đạo)
8. [Thiết kế Long-Running Harness](#8-thiết-kế-long-running-harness)
9. [Anti-patterns](#9-anti-patterns)
10. [Nguồn tham khảo](#10-nguồn-tham-khảo)

---

## 1. Long-Running Sessions là gì?

### Định nghĩa

> **Long-Running Sessions** = các agent task kéo dài qua **nhiều sessions**, **nhiều giờ**, hoặc **hàng trăm LLM calls** — đòi hỏi harness phải quản lý toàn bộ vòng đời: context strategy, checkpoint/resume, scope enforcement, và recovery từ failure.

### Phân loại theo độ phức tạp

```
SHORT TASK (< 30 phút, 1 session):
  → 1 feature, 1 bug fix, 1 refactor nhỏ
  → Fit trong 1 context window
  → Phase 4.1 (Agent Loop) là đủ
  → Ví dụ: "Add JWT validation to auth middleware"

MEDIUM TASK (30 phút - 2 giờ, 2-5 sessions):
  → 1 feature lớn, 1 module mới
  → Cần compaction hoặc 1-2 context resets
  → Phase 1.2 + 2.3 + sprint contracts
  → Ví dụ: "Build auth system with login, register, refresh"

LONG TASK (> 2 giờ, nhiều sessions): ← Phase 7.1
  → Cả feature area, cả subsystem
  → Cần đầy đủ harness: sprint decomp + checkpoint + resume
  → Hàng trăm API calls, tens of millions of tokens
  → Ví dụ: "Build production-ready REST API with auth, DB, tests, docs"
```

### Tại sao Long-Running sessions cần harness riêng?

```
Single session agent:
  Prompt → [Agent Loop] → Result
  Tất cả context trong 1 window. Đơn giản.

Long-running agent:
  Prompt → [Session 1] → checkpoint
          → [Session 2] → checkpoint
          → [Session 3] → checkpoint
          ...
          → [Session N] → Final Result

Vấn đề mới xuất hiện:
  • Context không còn liên tục qua sessions
  • Agent có thể quên điều đã làm ở session trước
  • Scope drift: agent làm việc khác không được yêu cầu
  • Failure isolation: session 3 fail → cần resume từ session 2, không từ đầu
  • Stopping detection: làm sao biết "xong" thực sự?
```

---

## 2. Tại sao Long-Running Sessions là Phase 7?

### Prerequisite chain

```
Phase 1.2: Context Window Mgmt  → biết compaction và resets (nền tảng)
Phase 2.3: State Management     → biết checkpoint và sprint contracts
Phase 4.1: Agent Loop           → biết iteration, stopping conditions
Phase 4.3: Skills               → biết load skills on-demand
Phase 5:   Safety & Validation  → biết scope enforcement, permission gates
Phase 6.1: Logging & Tracing    → biết execution traces
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 7.1: Long-Running Sessions → TỔNG HỢP tất cả để chạy multi-hour tasks
```

Phase 7.1 KHÔNG giới thiệu kỹ thuật mới từ đầu — nó **tổng hợp và kết nối** các kỹ thuật từ Phase 1-6 vào một pattern hoàn chỉnh cho long-running agents. Nếu chưa đọc:

- Compaction và context resets → [Phase 1.2](02-context-window-management.md)
- Sprint contracts và checkpoint/resume → [Phase 2.3](06-state-management.md)
- Agent loop và stopping conditions → [Phase 4.1](10-agent-loop.md)

---

## 3. Failure Modes Đặc Trưng của Long Sessions

### 3.1 Ba nhóm lỗi từ TerminalBench

TerminalBench 2.0 đo performance của frontier agents trên các tasks phức tạp. Điểm số (tháng 4/2026):

```
TerminalBench 2.0 Leaderboard:
  GPT-5.4:          75.1  ← best
  Composer 2:       61.7
  Claude Opus 4.6:  58.0
  Claude Opus 4.5:  52.1
  Composer 1.5:     47.9

Task horizon:
  Phần lớn agents: < 20 phút/task
  Frontier agents: lên đến 2 GIỜ trên một task
  Token consumption: ~100 TRIỆU tokens/task (extended runs)
  API calls: hàng trăm calls/task
```

Failure taxonomy trên long-running tasks:

```
FAILURE TAXONOMY (TerminalBench)

┌─────────────────────────────────────────────────────┐
│ EXECUTION ERRORS (~50%)                             │
│   • Disobey explicit requirements ("must"/"shall")  │
│   • Redundant step repetition (làm lại bước đã làm)│
│   • Extend workflow quá scope                       │
│   • Terminate prematurely (chưa xong đã dừng)      │
├─────────────────────────────────────────────────────┤
│ COHERENCE ERRORS (~25%)                             │
│   • Context loss: quên file edits đã làm            │
│   • Reasoning-action mismatch: nói A làm B          │
│   • Premature completion: tuyên bố done khi chưa   │
├─────────────────────────────────────────────────────┤
│ VERIFICATION ERRORS (~25%)                          │
│   • Inadequate validation: test sai hoặc không test │
│   • Superficial checks: chỉ check format, không logic│
│   • Not waiting for async processes to finish       │
└─────────────────────────────────────────────────────┘
```

### 3.2 Anthropic's 2 Failure Modes

> "Compaction isn't sufficient. Even with compaction, Opus 4.5 running in a loop across multiple context windows will fall short of building a production-quality web app. Claude's failures manifested in two patterns: trying to do too much at once (running out of context mid-implementation), and declaring the job done too early."
> — [Anthropic: Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)

```
FAILURE 1: "ONE-SHOTTING"
  Agent cố làm mọi thứ trong 1 session
  → Chạy hết context window giữa chừng
  → Code nửa vời, tests chưa chạy, imports thiếu
  → Session tiếp không biết tái tục từ đâu

FAILURE 2: "EARLY COMPLETION"
  Sau 2-3 sessions, agent nhìn thấy progress
  → "Mình đã làm được nhiều rồi, task gần xong"
  → Tuyên bố job done dù 40% features chưa implement
  → Không ai catch được nếu không có feature checklist
```

### 3.3 Verification Spirals (Meta-Harness)

Meta-Harness [arxiv:2603.28052] phát hiện failure mode cực kỳ nguy hiểm cho long tasks:

```
VERIFICATION SPIRAL — từ TerminalBench-2 trajectory analysis:

  "Double-confirmation completion mechanism causes verification spirals.
   Observed in trajectories where the agent solves the task early
   but burns 15-40+ additional steps re-verifying because each
   verification command resets pending completion."

Cụ thể (configure-git-webserver task):
  Agent: [Solves task ở step 20]
  Agent: [Calls task_complete() → sees QA checklist]
  Agent: [Runs verification commands → pending_completion = False]
  Agent: [Calls task_complete() AGAIN → sees checklist AGAIN]
  → INFINITE LOOP: agent stuck trong 30-60 verification steps
  → Task solved từ step 20 nhưng mất 40 steps sau để "xác nhận"
```

**Nguyên nhân gốc:** State machine bug — verification commands reset completion flag, tạo vòng lặp không thoát được.

**Giải pháp từ Meta-Harness iteration 7:** Thay vì modify control loop, add information **trước khi loop bắt đầu** — pre-task context injection với expected completion criteria rõ ràng.

### 3.4 CMDEND Marker Leak

```
CMDEND MARKER LEAK (Meta-Harness TerminalBench-2):

  Hypothesis: "CMDEND marker fragments leak into LLM observations
   on long-running tasks, causing the model to get confused and
   enter infinite no-tool-call loops."

  Impact: Stripping CMDEND markers + loop breaker → recovered wasted steps

  Lesson: Terminal output formatting ảnh hưởng đến agent reasoning
          → Long tasks cần clean observation pipeline
```

---

### 3.5 Bức tranh toàn cảnh — Anthropic 2026 Stats

> "78% of Claude Code sessions in Q1 2026 involve multi-file edits (up from 34% in Q1 2025). Average session length: 23 minutes in the agentic era (up from 4 minutes in the autocomplete era)."
> — [Anthropic 2026 Agentic Coding Trends Report](https://resources.anthropic.com/2026-agentic-coding-trends-report)

```
Từ autocomplete → agentic:
  Session length:   4 phút → 23 phút (+575%)
  Multi-file edits: 34%    → 78%    (+129%)

Hướng đến (2026+):
  → Tasks kéo dài HÀNG NGÀY thay vì hàng giờ
  → Agents build entire applications với minimal human checkpoints
  → "The value shifts from the agent itself to the ENVIRONMENT
     in which agents operate" — harness là key differentiator
```

---

## 4. Multi-hour Autonomous Coding — Thực tế từ Research

### 4.1 Anthropic's Two-Agent Architecture

Anthropic đề xuất kiến trúc **hai agent** chuyên biệt cho long-running tasks:

```
┌─── INITIALIZER AGENT (Session 0 — chỉ chạy 1 lần) ────────────┐
│                                                                  │
│  Output:                                                         │
│    ✅ init.sh — startup script (env setup, dependencies)        │
│    ✅ claude-progress.txt — living progress log                  │
│    ✅ features.json — ~200+ requirements, TẤT CẢ "failing: true"│
│    ✅ Initial git commit với scaffolding                         │
│                                                                  │
│  Key insight: TẤT CẢ features được mark "failing" ban đầu      │
│  → Agent KHÔNG THỂ declare done cho đến khi mark passing        │
│  → Prevents "early completion" failure mode by design           │
│                                                                  │
└──────────────────────────────────┬───────────────────────────────┘
                                   │ handoff artifacts
                                   ▼
┌─── CODING AGENT (Sessions 1..N — lặp lại) ────────────────────┐
│                                                                  │
│  Orientation (đầu mỗi session):                                 │
│    1. $ cat claude-progress.txt   ← context từ sessions trước  │
│    2. $ git log --oneline -10     ← code state                  │
│    3. Sanity checks (basic functionality works?)                │
│                                                                  │
│  Execution:                                                      │
│    → Select 1 feature từ features.json (failing: true)         │
│    → Implement incrementally (KHÔNG try to do everything)       │
│    → Test end-to-end trước khi mark passing                     │
│    → git commit với descriptive message                         │
│    → Update claude-progress.txt với summary                     │
│                                                                  │
└────────────────────────────────────────────────────────────────┘

"Inspiration came from knowing what effective software engineers do
every day — structuring work in ways humans naturally understand
facilitates agent-to-agent knowledge transfer across context windows."
— Anthropic Engineering
```

### 4.2 Composer 2: Real-world Long Coding Sessions

Composer 2 (Cursor) [arxiv:2603.24477] được trained đặc biệt cho **long-horizon realistic coding**:

```
Composer 2 capabilities:
  • Strong long-term planning across multi-step tasks
  • Accurate multi-step execution
  • Coherence on long-horizon realistic coding problems
  • Trained với RL trên tasks "emulating real Cursor sessions"

Training signal:
  • Upsample harder data points ở later training stages
  • Heuristics: number of turns, thinking tokens của rollouts
  → Model học autonomously handle longer tasks

Infrastructure: Anyrun VM Platform
  • Firecracker VMs cho isolated execution environment
  • Snapshot → fork → parallel evaluation từ cùng checkpoint
  • Resume = instant (restore VM snapshot, không rerun từ đầu)
```

### 4.2 Focus Agent: Self-managed Context (26% Token Reduction)

Focus Agent [arxiv:2601.07190] giải quyết long-session context problem bằng cách cho agent **tự quản lý memory**:

```
Focus Agent workflow:

  START_FOCUS("Debug database connection")
       │
       ▼ [Agent explores, reads files, runs tests]
       │   Raw interaction history tích lũy
       │
  COMPLETE_FOCUS
       │ Agent tự summarize: findings, bugs, solutions
       │ → Structured "Knowledge block"
       │
  WITHDRAW (Prune raw history)
       │ Raw interaction history bị XÓA khỏi context
       │ Chỉ giữ Knowledge block (compact)
       ▼
  [Next focus begins with clean context]

Kết quả trên SWE-bench Lite:
  • Token reduction: 22.7% (14.9M → 11.5M tokens)
  • Accuracy: maintained at ~60%
  • Benefit: agent tự decide khi nào compact và compact gì
```

**Key insight:** Không phải harness decides when to compact — agent tự điều chỉnh dựa trên task context. Phù hợp với long sessions vì mỗi "focus" block là một atomic work unit.

### 4.4 Mitchell Hashimoto: Parallel Background Workflow

Mitchell Hashimoto (creator of Vagrant, Terraform, Packer) chia sẻ workflow thực tế cho multi-hour agents:

```
THỜI GIAN PHÂN BỔ:
  • 30 phút cuối mỗi ngày làm việc → kick off 1+ agents
  • Chạy 1 agent liên tục trong khi làm deep work khác
  • Disable desktop notifications → control interruption points
  • 10-20% workday hiện tại là active background agent operation

KỸ THUẬT CHÍNH:

  1. Tách Planning khỏi Execution
     "Creating a comprehensive plan interactively với agent là QUAN TRỌNG
      cho bất kỳ thứ gì non-trivial"
     → Save kế hoạch vào spec.md → sessions sau consult spec
     → Không để agent improvise architecture on-the-fly

  2. Parallel Workflow Integration
     "Tôi rất dễ dàng đã có thể làm các cleanups trong 3 prompts trước,
      nhưng tôi không thể đồng thời làm cleanups VÀ QA testing the fix."
     → Defer routine work sang agent
     → Human focus vào judgement-intensive work

  3. Multi-model Competition
     Chạy cùng task trên nhiều models song song:
       ghostty/    ← Model A
       ghostty2/   ← Model B
       ghostty3/   ← Model C
     → Compare kết quả → pick winner
     → Useful cho uncertain/ambiguous tasks

  4. AGENTS.md cho Failure Patterns
     Document từng lỗi agent mắc phải → thêm vào AGENTS.md:
     "Ghostty's AGENTS.md addresses specific failure patterns,
      nearly eliminating those errors entirely."
     → Harness học từ failure history
     → Agent có mechanism tự verify

KNOWN LIMITATIONS (Hashimoto's honest assessment):
  ❌ Zig code: "Anything more than trivial changes is still hopeless"
     Workaround: agent rewrites in C/Rust → manual convert to Zig
  ❌ Architectural problems: thiếu design context
  ❌ Performance-critical work: không hiểu data structure trong context
  ❌ Brownfield projects: cần extensive context setup
```

### 4.6 VeRO: Experiment-level Checkpointing

VeRO [arxiv:2602.22480] áp dụng Git worktrees cho long optimization runs:

```
VeRO requirement: "Worker parallelism plus checkpoint/resume support
was essential: it allowed recovery from machine restarts and
connectivity failures without discarding partial runs, which
materially reduced experiment turnaround time."
— LLM Readiness Harness [arxiv:2603.27355] về VeRO infrastructure

VeRO auto-commit hook:
  • Mọi file change → auto-commit
  • Immutable trajectory: A₀, A₁, ..., Aₜ
  • Rollback bất kỳ lúc nào: git checkout <hash>
  • Diff inspection: exactly what changed và when
```

---

## 5. Session Management — Khi nào Reset, khi nào Compact?

### 5.1 Decision Tree

```
┌─────────────────────────────────────────────────────────┐
│            CONTEXT MANAGEMENT DECISION TREE              │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  Kiểm tra mức độ context đầy                            │
│       │                                                  │
│       ▼                                                  │
│  < 60% full → tiếp tục bình thường                     │
│       │                                                  │
│  60-80% full → ⚠️ bắt đầu chuẩn bị                    │
│       │         • Commit code đang làm                  │
│       │         • Update features.json                  │
│       │         • Đừng bắt đầu feature mới              │
│       │                                                  │
│  80-90% full → COMPACT hoặc RESET?                     │
│       │                                                  │
│       ├── Còn nhiều context interdependency?            │
│       │   (agent đang debug session, cần full trace)    │
│       │   → COMPACT: summarize history, giữ recent     │
│       │                                                  │
│       └── Bước tiếp theo là independent task?          │
│           (feature mới, module mới)                     │
│           → RESET: clear context, handoff qua file     │
│                                                          │
│  > 90% full → FORCED RESET ngay                        │
│               (không đủ room để compact an toàn)       │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 5.2 Compaction — Khi nào dùng

```
DÙNG COMPACTION khi:

  ✅ Đang ở giữa debugging session phức tạp
     → Cần giữ trace của bug để hiểu root cause

  ✅ Agent đang refactor large codebase
     → Context interdependencies cao (A thay đổi → B thay đổi)

  ✅ Multi-turn investigation (đọc nhiều files, build mental model)
     → Summary có thể preserve insights, drop raw reads

  ✅ Task còn ít thời gian (<= 1 sprint boundary)
     → Reset sẽ mất context cần để finish

KHÔNG DÙNG COMPACTION khi:

  ❌ Context đã > 90% full
     → Summary quality giảm; dễ miss critical details
     → Lỗi accumulate qua nhiều lần compact: "telephone game"

  ❌ Nhiều failed attempts trong history
     → Summary sẽ "summarize failures" → pollute context
     → Better: reset và start clean với lessons-learned file

  ❌ Bước tiếp là independent module/feature
     → Reset sẽ sạch hơn và rẻ hơn (less tokens)
```

### 5.3 Context Reset — Khi nào dùng

```
DÙNG CONTEXT RESET khi:

  ✅ Sprint boundary: vừa hoàn thành 1 sprint, bắt đầu sprint mới
     → Clean context, chỉ pass sprint handoff artifact

  ✅ Chuyển giữa independent modules/features
     → Auth service → Payment service: không cần auth context

  ✅ Context bị "poisoned" (nhiều failed attempts, contradictions)
     → Reset sạch tốt hơn compact một context đã rối

  ✅ Human review checkpoint
     → Human xem kết quả → decide tiếp → fresh context

RESET PROTOCOL:

  Trước reset:
  1. git commit --all -m "checkpoint: [current state description]"
  2. Update features.json (task status)
  3. Write handoff note: .memory/handoff.md
     → "Vừa làm xong: ..., Tiếp theo: ..., Known issues: ..."
  4. Run tests → record results

  Sau reset (new session):
  1. Read: git log --oneline -5
  2. Read: features.json (remaining tasks)
  3. Read: .memory/handoff.md
  4. Run: pnpm test (verify clean state)
  5. Execute: next sprint
```

### 5.4 So sánh Compact vs Reset

| | Compaction | Context Reset |
|---|---|---|
| **Token cost** | Cao (vẫn giữ nhiều tokens) | Thấp (fresh context) |
| **Context continuity** | Preserved (partial) | Lost (handoff only) |
| **Phù hợp** | Debug, investigation, mid-task | Sprint boundaries, module switches |
| **Risk** | Accumulation errors, context poison | Handoff artifact quality |
| **Model support** | Claude native compaction | Universal |
| **Khi context 80%** | Có thể | Preferred |
| **Khi context 90%+** | Không nên | Bắt buộc |

---

## 6. Checkpoint & Resume — Claude Agent SDK

### 6.1 Session Lifecycle (Claude Agent SDK)

Claude Agent SDK cung cấp 3 operations cho session management:

```
┌─────────────────────────────────────────────────────────┐
│                 SESSION OPERATIONS                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  CONTINUE  = tiếp tục session gần nhất trong directory  │
│    → Không cần track ID                                 │
│    → Phù hợp: 1 conversation tại 1 thời điểm           │
│    → SDK tự tìm .jsonl file gần nhất                   │
│                                                          │
│  RESUME    = tiếp tục 1 session cụ thể bằng ID          │
│    → Cần track session_id                               │
│    → Phù hợp: multi-user app, nhiều concurrent sessions │
│    → Session từ machine khác: cần move .jsonl file      │
│                                                          │
│  FORK      = branch từ session, tạo history độc lập     │
│    → Original session unchanged                         │
│    → Phù hợp: thử approach khác mà không mất thread cũ │
│    → WARNING: fork không branch filesystem!             │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 6.2 Continue — Đơn giản nhất

```python
# Python: ClaudeSDKClient tự track session
async with ClaudeSDKClient(options=options) as client:
    # Session 1: analyze
    await client.query("Analyze the auth module")
    async for msg in client.receive_response():
        process(msg)

    # Session 2: auto-continues SAME session
    await client.query("Now refactor it to use JWT")
    async for msg in client.receive_response():
        process(msg)
```

```typescript
// TypeScript: continue: true
// Query 1: tạo session mới
for await (const msg of query({
  prompt: "Analyze the auth module",
  options: { allowedTools: ["Read", "Glob"] }
})) { ... }

// Query 2: continue: true → resume session gần nhất
for await (const msg of query({
  prompt: "Now refactor it to use JWT",
  options: { continue: true, allowedTools: ["Read", "Edit", "Write"] }
})) { ... }
```

### 6.3 Resume theo session ID — Multi-session Tracking

```python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

async def run_sprint(prompt: str, session_id: str | None = None) -> str:
    """Chạy 1 sprint, return session_id để resume sau."""
    options = ClaudeAgentOptions(
        allowed_tools=["Read", "Edit", "Write", "Bash", "Glob", "Grep"],
        resume=session_id,           # None = new session; ID = resume
        max_turns=100,               # Giới hạn turns mỗi sprint
    )

    result_session_id = None
    async for message in query(prompt=prompt, options=options):
        if isinstance(message, ResultMessage):
            result_session_id = message.session_id
            if message.subtype == "error_max_turns":
                print(f"Sprint reached max turns. Resume with: {result_session_id}")
            elif message.subtype == "success":
                print(f"Sprint complete. Session: {result_session_id}")

    return result_session_id

# Sprint-based long-running task
async def main():
    session_id = None

    # Sprint 1: Analysis + Architecture
    session_id = await run_sprint(
        "Analyze the codebase and plan auth system implementation. "
        "Write your plan to .memory/sprint1-plan.md",
        session_id=None  # Fresh start
    )

    # Sprint 2: Core implementation
    session_id = await run_sprint(
        "Implement JWT auth according to .memory/sprint1-plan.md. "
        "Scope: only auth middleware, no UI changes.",
        session_id=session_id  # Resume with context
    )

    # Sprint 3: Tests
    session_id = await run_sprint(
        "Write comprehensive tests for the auth module. "
        "Target: 90% coverage. Run tests and confirm all pass.",
        session_id=session_id
    )

asyncio.run(main())
```

### 6.4 Fork — Khám phá song song

```python
# Sau khi analyze xong, muốn thử 2 approaches
session_id = await capture_analysis_session()

# Fork 1: JWT approach
jwt_session = None
async for msg in query(
    prompt="Implement auth using JWT tokens",
    options=ClaudeAgentOptions(resume=session_id, fork_session=True)
):
    if isinstance(msg, ResultMessage):
        jwt_session = msg.session_id

# Fork 2: Session-based approach (original untouched)
session_session = None
async for msg in query(
    prompt="Implement auth using server-side sessions",
    options=ClaudeAgentOptions(resume=session_id, fork_session=True)
):
    if isinstance(msg, ResultMessage):
        session_session = msg.session_id

# Evaluate cả hai → pick winner → tiếp tục từ winning session
```

### 6.5 File Checkpointing — Song song với Session

```
Session resume vs File checkpointing:

  SESSION RESUME:
    → Persists CONVERSATION history
    → Agent nhớ: files nó đã đọc, decisions đã đưa ra
    → Stored: ~/.claude/projects/<cwd>/<session-id>.jsonl

  FILE CHECKPOINTING:
    → Persists FILE CHANGES
    → Rollback: revert code files về trạng thái trước
    → Use case: agent sửa sai → revert filesystem

  ⚠️ FORK does NOT fork filesystem:
    → Fork tạo conversation branch riêng
    → Nhưng file changes từ cả hai branches đều real và visible
    → Phải dùng File Checkpointing riêng để isolate file changes

BEST PRACTICE: dùng cả hai
  Git commits        → code checkpoint (granular, reviewable)
  Session IDs        → conversation checkpoint (context continuity)
  File checkpointing → filesystem rollback (safety net)
```

### 6.6 Resume Across Hosts

```
Sessions là local files. Khi cần resume trên machine khác
(CI workers, containers, serverless):

Option 1: Move session file
  • Persist: ~/.claude/projects/<encoded-cwd>/<session-id>.jsonl
  • Transfer sang new host, same path
  • cwd phải match: /home/user/project → -home-user-project

Option 2: Stateless handoff (more robust)
  • Đừng rely on session resume
  • Capture results (analysis, decisions, diffs) → application state
  • Pass vào fresh session's prompt
  → Portable, không phụ thuộc session file location

Recommendation cho CI/CD:
  → Option 2: extract key outputs → pass to next job
  → Session files = dev workflow, không phải CI artifact
```

---

## 7. Sprint-based Decomposition — Kiến trúc chủ đạo

### 7.1 Tại sao Sprint là giải pháp

```
VẤN ĐỀ CỐT LÕI của long tasks:

  Agent không biết:
    → "Bước nào là next?"
    → "Khi nào thì xong THỰC SỰ?"
    → "Cái gì trong scope, cái gì không?"
    → "Context gần đầy → làm thêm hay dừng?"

  Sprint giải quyết bằng cách:
    → Chia big task thành N sprints có scope rõ ràng
    → Mỗi sprint có Definition of Done (DoD) cụ thể
    → Sprint boundary = natural checkpoint
    → Agent không tự quyết "done" — DoD là tiêu chí
```

### 7.2 Sprint Contract Format

Sprint contract (từ [Anthropic: Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps)) là **thỏa thuận trước** về scope và DoD:

```markdown
## Sprint N Contract

### Objective
Build JWT authentication middleware

### Scope (IN)
- [ ] JWT validation middleware (src/middleware/auth.ts)
- [ ] Login endpoint (POST /auth/login)
- [ ] Register endpoint (POST /auth/register)
- [ ] Token refresh endpoint (POST /auth/refresh)
- [ ] Unit tests: target 90% coverage

### Scope (OUT — explicit boundaries)
- ❌ Database schema changes (Sprint N-1 handles this)
- ❌ Frontend auth forms (Sprint N+3)
- ❌ OAuth2/social login (separate sprint)
- ❌ Refactoring existing code (không được đụng)
- ❌ Performance optimization

### Definition of Done
1. All unit tests pass: `pnpm test -- --coverage`
2. Coverage report: ≥ 90% on new files
3. Linter clean: `pnpm lint` — 0 errors
4. No existing tests broken: `pnpm test` — all green
5. PR description written in .memory/sprint{N}-pr.md

### Constraints
- Max 3 new dependencies (phải document lý do)
- No breaking changes to existing API contracts
- Use existing error handling patterns

### Self-check Protocol (cuối sprint)
1. $ git diff --name-only | check scope compliance
2. $ pnpm test && echo "✅ All tests pass"
3. $ pnpm lint && echo "✅ Lint clean"
4. $ cat features.json | jq '.[] | select(.sprint==N and .done==false)'
   → Nếu có item chưa done → tiếp tục, KHÔNG declare done
```

### 7.3 Sprint Architecture cho Long Tasks

```
LONG TASK: "Build production REST API"
  ↓ PLANNING (1 session)
  Analyze codebase → write .memory/master-plan.md
  → List tất cả sprints, dependencies, estimated effort

  ↓ SPRINT 1 (1-2 sessions): Database layer
  → Schema, migrations, repository patterns
  → DoD: all DB tests pass

  ↓ SPRINT 2 (1-2 sessions): Auth system
  → JWT, middleware, login/register
  → DoD: auth tests pass, no DB tests broken

  ↓ SPRINT 3 (2-3 sessions): Business logic
  → CRUD endpoints, validation, error handling
  → DoD: integration tests pass

  ↓ SPRINT 4 (1-2 sessions): Testing & docs
  → E2E tests, OpenAPI docs, README
  → DoD: coverage ≥ 80%, docs complete

  ↓ REVIEW (1 session)
  → Cross-sprint check, integration test toàn bộ
  → Final DoD verification

  Rule: Mỗi sprint = 1 git branch, merge khi DoD satisfied
```

### 7.4 Generator-Evaluator Pattern cho Sprints

```
Multi-agent sprint architecture:

  ┌─── PLANNER AGENT (session 0) ─────────────────────────┐
  │  Input: "Build auth system"                            │
  │  Output: .memory/sprint-plan.json                      │
  │    → Sprint list, scope, DoD, dependencies            │
  └────────────────────────────────┬──────────────────────┘
                                   │ plan
                  ┌────────────────┴──────────────────┐
                  │            SPRINT LOOP             │
                  │                                    │
                  │  ┌─── GENERATOR AGENT ──────────┐ │
                  │  │  Input: sprint contract       │ │
                  │  │  Output: code + tests         │ │
                  │  └──────────────┬────────────────┘ │
                  │                 │                   │
                  │  ┌─── EVALUATOR AGENT ───────────┐ │
                  │  │  Check: DoD criteria           │ │
                  │  │  → pnpm test (all pass?)       │ │
                  │  │  → pnpm lint (clean?)          │ │
                  │  │  → scope check (diff names)    │ │
                  │  │  → coverage check (≥ 90%)      │ │
                  │  │                                │ │
                  │  │  ACCEPT → commit + next sprint │ │
                  │  │  REJECT → generator retry      │ │
                  │  └────────────────────────────────┘ │
                  └────────────────────────────────────┘
```

### 7.5 Features.json — Single Source of Truth

```json
{
  "project": "production-rest-api",
  "current_sprint": 3,
  "sprints": [
    {
      "id": 1,
      "name": "Database Layer",
      "status": "done",
      "git_branch": "sprint/1-database",
      "merged_at": "2026-04-01T08:30:00Z",
      "tests_passing": true
    },
    {
      "id": 2,
      "name": "Auth System",
      "status": "done",
      "git_branch": "sprint/2-auth",
      "merged_at": "2026-04-01T10:15:00Z",
      "tests_passing": true
    },
    {
      "id": 3,
      "name": "Business Logic",
      "status": "in_progress",
      "git_branch": "sprint/3-business",
      "tasks": [
        { "id": "3.1", "name": "User CRUD endpoints", "done": true },
        { "id": "3.2", "name": "Post CRUD endpoints", "done": true },
        { "id": "3.3", "name": "Comment endpoints", "done": false },
        { "id": "3.4", "name": "Integration tests", "done": false }
      ]
    },
    {
      "id": 4,
      "name": "Testing & Docs",
      "status": "pending"
    }
  ]
}
```

Agent chỉ được declare sprint done khi `tasks[].done` = tất cả `true`. Không được self-report done bằng cách khác.

---

## 8. Thiết kế Long-Running Harness

### 8.1 Complete Architecture

```
┌──────────────────────────────────────────────────────────────┐
│              LONG-RUNNING AGENT HARNESS                       │
├──────────────────────────────────────────────────────────────┤
│                                                               │
│  INPUT: "Build production REST API"                           │
│       │                                                       │
│       ▼                                                       │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ PLANNING LAYER                                          │  │
│  │  • Analyze codebase (read-only session)                 │  │
│  │  • Generate sprint plan → .memory/master-plan.md        │  │
│  │  • Create features.json with all tasks                  │  │
│  └─────────────────────────┬──────────────────────────────┘  │
│                             │ sprint contract                 │
│                             ▼                                 │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ SPRINT EXECUTION LOOP                                   │  │
│  │                                                         │  │
│  │  For each sprint:                                       │  │
│  │    1. Load sprint contract                              │  │
│  │    2. [GENERATOR] Implement (1-2 sessions, with resume) │  │
│  │    3. [EVALUATOR] Check DoD criteria                    │  │
│  │       → ACCEPT: commit + update features.json           │  │
│  │       → REJECT (max 3 retries): → human escalation      │  │
│  │    4. Context reset (clean for next sprint)             │  │
│  │    5. Handoff: write .memory/handoff.md                 │  │
│  └─────────────────────────┬──────────────────────────────┘  │
│                             │ all sprints done               │
│                             ▼                                 │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ INTEGRATION REVIEW                                      │  │
│  │  • Run full test suite (all sprints)                    │  │
│  │  • Cross-sprint integration tests                       │  │
│  │  • Final DoD check against master-plan                  │  │
│  └────────────────────────────────────────────────────────┘  │
│                                                               │
│  CHECKPOINTS (throughout):                                    │
│    Git commits     → code state (after each meaningful unit)  │
│    Session IDs     → conversation state (resume if needed)    │
│    features.json   → task state (single source of truth)      │
│    .memory/*.md    → handoff artifacts (cross-session context) │
│    VM snapshots    → env state (Composer 2 / Anyrun)          │
│                                                               │
└──────────────────────────────────────────────────────────────┘
```

### 8.2 Orientation Protocol — Session bắt đầu đúng cách

Mỗi khi bắt đầu hoặc resume một session trong long task:

```
ORIENTATION PROTOCOL (từ Anthropic engineering blog):

  Step 1: READ environment
    $ node --version; python --version
    $ docker ps (running services)
    $ ls .memory/ (available context files)

  Step 2: READ code state
    $ git log --oneline -10
    $ git status (unstaged changes)
    $ git stash list

  Step 3: READ task state
    $ cat features.json | jq '
        .sprints[] | select(.status != "done")
        | {sprint: .id, tasks: .tasks}'
    → Biết chính xác sprint hiện tại và tasks còn lại

  Step 4: READ handoff
    $ cat .memory/handoff.md
    → "Vừa làm: ..., Tiếp theo: ..., Blockers: ..., Known issues: ..."

  Step 5: VERIFY clean state
    $ pnpm test (hoặc equivalent)
    → Confirm không có broken tests từ session trước

  Step 6: BEGIN sprint
    → Chỉ làm tasks trong sprint contract
    → Không "borrow" tasks từ sprint tiếp

Mục đích của orientation:
  → Agent biết context đầy đủ mà không cần read toàn bộ history
  → JIT context: chỉ load thông tin cần thiết cho bước tiếp
  → Không bị confuse bởi stale state
```

### 8.3 Token Budget Management

```python
class LongRunningHarness:
    COMPACT_THRESHOLD = 0.80    # Compact khi context > 80%
    RESET_THRESHOLD = 0.90      # Force reset khi > 90%
    SPRINT_BOUNDARY_THRESHOLD = 0.70  # Reset sớm tại sprint boundary

    def should_reset(
        self,
        context_utilization: float,
        at_sprint_boundary: bool
    ) -> tuple[bool, str]:
        """Quyết định có nên reset context không."""

        if context_utilization > self.RESET_THRESHOLD:
            return True, "forced_reset: context > 90%"

        if at_sprint_boundary and context_utilization > self.SPRINT_BOUNDARY_THRESHOLD:
            return True, "sprint_boundary_reset: clean start for next sprint"

        return False, "continue"

    def should_compact(self, context_utilization: float) -> bool:
        """Compact nếu cần nhưng không ở sprint boundary."""
        return (
            context_utilization > self.COMPACT_THRESHOLD
            and context_utilization <= self.RESET_THRESHOLD
        )

    async def execute_sprint(
        self,
        sprint: Sprint,
        session_id: str | None = None
    ) -> SprintResult:
        """Chạy 1 sprint, handle context management tự động."""

        options = ClaudeAgentOptions(
            resume=session_id,
            max_turns=150,  # Hard cap per sprint
            allowed_tools=sprint.required_tools,
        )

        result_session_id = None
        async for msg in query(
            prompt=sprint.contract_prompt,
            options=options
        ):
            if isinstance(msg, ResultMessage):
                result_session_id = msg.session_id

                # Log termination reason
                if msg.subtype == "error_max_turns":
                    logger.warning(f"Sprint {sprint.id} hit max turns")
                elif msg.subtype == "error_max_budget_usd":
                    logger.warning(f"Sprint {sprint.id} hit budget limit")

        # Update checkpoint
        await self.update_features_json(sprint.id, result_session_id)
        await self.write_handoff(sprint)

        return SprintResult(session_id=result_session_id, sprint=sprint)
```

---

## 9. Anti-patterns

### Anti-pattern 1: No Sprint Boundaries — "Just Keep Going"

```
❌ SAI:
  Prompt: "Build the entire auth system. Don't stop until done."

Tại sao sai:
  → Agent one-shots: cố làm hết trong 1 session → context đầy giữa chừng
  → Nửa vời: auth middleware done nhưng tests chưa chạy
  → Early completion: sau 3 sessions, declare "done" khi 40% còn lại

✅ ĐÚNG:
  → Chia thành N sprints với explicit scope và DoD
  → Agent chỉ biết sprint hiện tại, không thấy toàn bộ backlog
  → DoD là criteria, không phải agent's judgement
```

### Anti-pattern 2: Compaction Mãi Không Reset

```
❌ SAI:
  Session 1: compact tại 80%
  Session 2: compact tại 80%  ← summary of summary
  Session 3: compact tại 80%  ← summary of summary of summary
  Session 10: ...              ← "telephone game" errors tích lũy

Tại sao sai:
  → Summary không bao giờ chính xác 100% → errors tích lũy
  → Sau nhiều lần compact, agent tin vào summary sai
  → Silent failure: code đúng format nhưng sai logic

✅ ĐÚNG:
  → Compact tối đa 2-3 lần liên tiếp
  → Sau đó force reset tại sprint boundary
  → Handoff artifact giữ thông tin quan trọng, không phải summary chain
```

### Anti-pattern 3: Session State là Source of Truth

```
❌ SAI:
  Agent: "Tôi nhớ từ session trước là đã implement JWT"
  Harness: (trust agent's memory)

Tại sao sai:
  → Session history không phải immutable truth
  → Context anxiety: agent có thể confuse sessions
  → Sau compaction: summary có thể miss details

✅ ĐÚNG:
  → features.json là source of truth
  → Agent CHECK features.json, không rely on memory
  → "Tôi nhớ đã implement JWT" → verify: pnpm test passes?
```

### Anti-pattern 4: Một Session = Toàn Bộ Task

```
❌ SAI:
  "Run agent with max_turns=10000, let it figure it out"

Tại sao sai:
  → Verification spirals: agent bị stuck 30-60 steps sau khi done
  → Cost explosion: không có budget control
  → No recovery point nếu agent đi sai hướng

✅ ĐÚNG:
  → max_turns per sprint = 100-200 (reasonable ceiling)
  → Budget limit per sprint = rõ ràng
  → Nếu hit max_turns → human review → resume quyết định
```

### Anti-pattern 5: Không Viết Handoff Artifact

```
❌ SAI:
  Agent kết thúc session mà không document state
  → Session tiếp: agent phải re-read toàn bộ codebase
  → Tốn tokens, time, và dễ miss context

✅ ĐÚNG:
  Handoff artifact trước mỗi reset:
    # .memory/handoff-sprint3.md
    ## Completed
    - User CRUD endpoints (src/routes/users.ts): all tests pass
    - Post CRUD endpoints (src/routes/posts.ts): all tests pass

    ## In Progress
    - Comment endpoints: 60% done, stuck on pagination logic
      See: src/routes/comments.ts:45 — TODO comment

    ## Next Session
    - Complete comment pagination (estimate: 1-2 hours)
    - Write integration tests for all three modules

    ## Known Issues
    - DB connection pool: see issue #47 (not blocking sprint 3)
    - Auth middleware: token refresh edge case needs follow-up in sprint 4
```

### Anti-pattern 6: Fork mà không dùng File Checkpointing

```
❌ SAI:
  fork_session=True để thử JWT vs OAuth2
  Agent A (JWT): sửa src/auth/middleware.ts
  Agent B (OAuth2): cũng sửa src/auth/middleware.ts
  → File conflicts, không biết version nào của ai

✅ ĐÚNG:
  Trước khi fork:
    1. git stash hoặc git commit current state
    2. git checkout -b experiment/jwt (hoặc experiment/oauth2)
  Sau fork:
    → Mỗi branch agent làm việc trên branch riêng
    → Compare branches → cherry-pick winner
    → Claude Agent SDK file checkpointing để rollback nếu cần
```

---

## 10. Nguồn tham khảo

### Blog posts & Docs

- [Anthropic — Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) — Initializer Agent pattern, 2 failure modes, features.json all-failing technique
- [Anthropic — Harness design for long-running apps](https://www.anthropic.com/engineering/harness-design-long-running-apps) — Sprint contracts, DoD, generator-evaluator, context reset > compaction
- [Anthropic — 2026 Agentic Coding Trends Report](https://resources.anthropic.com/2026-agentic-coding-trends-report) — 78% multi-file sessions, 23 min avg session length
- [Claude Agent SDK — Work with sessions](https://platform.claude.com/docs/en/agent-sdk/sessions) — Continue/resume/fork, cross-host resumption
- [Claude Agent SDK — File checkpointing](https://platform.claude.com/docs/en/agent-sdk/file-checkpointing) — Filesystem rollback (separate từ session)
- [Mitchell Hashimoto — My AI Adoption Journey](https://mitchellh.com/writing/my-ai-adoption-journey) — Parallel workflow, 30-min daily kickoff, AGENTS.md for failure patterns
- [Zed Blog — Agentic Engineering with Mitchell Hashimoto](https://zed.dev/blog/agentic-engineering-with-mitchell-hashimoto) — Multi-model competition, scoped problem-setting

### Papers

| Paper | Arxiv | Đóng góp chính |
|-------|-------|----------------|
| Composer 2 | [2603.24477](https://arxiv.org/abs/2603.24477) | Long-horizon coding, Anyrun VM snapshots, self-summarization |
| Meta-Harness | [2603.28052](https://arxiv.org/abs/2603.28052) | Verification spirals, CMDEND leak, TerminalBench-2 analysis |
| Focus Agent | [2601.07190](https://arxiv.org/abs/2601.07190) | Agent-controlled memory compression (22.7% token reduction) |
| VeRO | [2602.22480](https://arxiv.org/abs/2602.22480) | Git-based versioning, auto-commit, checkpoint/resume infrastructure |

### Benchmark

- [TerminalBench 2.0](https://www.tbench.ai/) — Scores: GPT-5.4 75.1 / Composer 2 61.7 / Opus 4.6 58.0; failure taxonomy; tasks đến 2 giờ, ~100M tokens

### Docs liên quan trong series

- [02-context-window-management.md](02-context-window-management.md) — Compaction, context resets, context anxiety (prerequisite)
- [06-state-management.md](06-state-management.md) — Sprint contracts, checkpoint & resume, features.json (prerequisite)
- [10-agent-loop.md](10-agent-loop.md) — Max iterations, budget constraints, stopping conditions
- [13-multi-agent.md](13-multi-agent.md) — Generator-evaluator pattern, orchestrator
- [17-generator-evaluator-pattern.md](17-generator-evaluator-pattern.md) — Sprint DoD validation
