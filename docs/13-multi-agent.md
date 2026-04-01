# Multi-Agent Orchestration — Phối hợp nhiều Agents

> **Phase 4.4** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Control Flow** — scale qua nhiều agents phối hợp
>
> Nguồn: DIG to Heal [arxiv:2603.00309](https://arxiv.org/abs/2603.00309), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212), Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps), OpenAI

---

## Mục lục

1. [Multi-Agent Orchestration là gì?](#1-multi-agent-orchestration-là-gì)
2. [Tại sao Multi-Agent là Phase 4.4?](#2-tại-sao-multi-agent-là-phase-44)
3. [Sub-agents — Context Encapsulation](#3-sub-agents--context-encapsulation)
4. [Agent Roles — Phân vai](#4-agent-roles--phân-vai)
5. [Communication Patterns — 3 cách giao tiếp](#5-communication-patterns--3-cách-giao-tiếp)
6. [Parallel vs Sequential Agents](#6-parallel-vs-sequential-agents)
7. [Agent Handoff — Chuyển giao state](#7-agent-handoff--chuyển-giao-state)
8. [Orchestrator Pattern](#8-orchestrator-pattern)
9. [DIG — Dynamic Interaction Graph](#9-dig--dynamic-interaction-graph)
10. [Synergy Cortex — Session-native Orchestration](#10-synergy-cortex--session-native-orchestration)
11. [NLAHs — Multi-agent qua Natural Language Contracts](#11-nlahs--multi-agent-qua-natural-language-contracts)
12. [Thiết kế Multi-Agent cho Harness](#12-thiết-kế-multi-agent-cho-harness)
13. [Anti-patterns](#13-anti-patterns)
14. [Nguồn tham khảo](#14-nguồn-tham-khảo)

---

## 1. Multi-Agent Orchestration là gì?

### Định nghĩa

> **Multi-Agent Orchestration** = cơ chế phối hợp nhiều agents chạy đồng thời hoặc tuần tự, mỗi agent có context riêng, để hoàn thành task phức tạp mà single agent không thể xử lý hiệu quả.

### Tại sao single agent không đủ?

```
Single agent giới hạn ở 3 chiều:

1. CONTEXT WINDOW
   → Một agent không thể giữ toàn bộ codebase lớn trong context
   → 200K tokens max, nhưng codebase có thể là 1M+ lines

2. SPECIALIZATION
   → Task phức tạp cần nhiều loại expertise khác nhau
   → 1 agent vừa research, vừa code, vừa review → mediocre ở tất cả

3. PARALLELISM
   → Nhiều sub-tasks KHÔNG phụ thuộc nhau → có thể chạy đồng thời
   → Single agent chạy sequential → chậm
```

### Phép ẩn dụ

```
Single agent = 1 đầu bếp nấu bữa tiệc 50 người
  → Vừa cắt rau, vừa nấu canh, vừa nướng thịt
  → Quên gia vị vì đang tập trung nướng
  → Chậm, dễ sai, burn out

Multi-agent = team bếp chuyên nghiệp
  → Chef: lập menu, phân công (Orchestrator)
  → Bếp trưởng: nấu món chính (Generator)
  → Phụ bếp: chuẩn bị nguyên liệu (Research Agent)
  → Tester: nếm thử, kiểm tra (Evaluator)
  → Mỗi người focus 1 việc, phối hợp qua "order tickets"
```

---

## 2. Tại sao Multi-Agent là Phase 4.4?

### Mối liên hệ

```
Phase 4.1: Agent Loop   → MỖI agent chạy loop riêng
Phase 4.2: Hooks         → MỖI agent có hooks riêng
Phase 4.3: Skills        → MỖI agent load skills riêng
Phase 4.4: Multi-Agent   → NHIỀU agents phối hợp ← BẠN ĐANG Ở ĐÂY
```

Multi-Agent dựa trên tất cả phases trước:
- Mỗi sub-agent chạy Agent Loop (4.1) riêng
- Mỗi sub-agent có hooks (4.2) riêng
- Mỗi sub-agent load skills (4.3) phù hợp với role
- Context encapsulation giải quyết context window limits (1.2)
- State management (2.3) cho shared state giữa agents

Multi-Agent ảnh hưởng đến:
- Phase 5 (Safety): multi-agent mở thêm failure modes
- Phase 6 (Observability): cần DIG traces để debug multi-agent interactions
- Phase 7 (Long-running): multi-agent + sprint pattern cho multi-hour tasks

---

## 3. Sub-agents — Context Encapsulation

### Cơ chế

Parent agent spawn sub-agents, mỗi sub-agent có **context riêng**. Parent **chỉ thấy result**, không thấy internal reasoning.

```
Orchestrator:  "Research competitors, write report, review it"
                     │               │              │
               [Research Agent] [Writer Agent] [Review Agent]
               (full context)   (full context) (full context)
                     │               │              │
               "Found X, Y, Z"  "Draft: ..."   "Issues: ..."
                     └───────────────┴──────────────┘
                                    │
                     Orchestrator sees ONLY results
```

### Lợi ích

```
Context encapsulation giải quyết 3 vấn đề:

1. CONTEXT WINDOW: Mỗi agent có full 200K cho sub-task riêng
   → 5 agents = 1M tokens total capacity

2. NOISE REDUCTION: Parent không bị pollute bởi sub-agent's internal reasoning
   → "Agent B spent 20 tool calls debugging" → parent chỉ thấy final result

3. FAILURE ISOLATION: Sub-agent fail → parent retry hoặc route lại
   → Không ảnh hưởng các sub-agents khác
```

---

## 4. Agent Roles — Phân vai

### Standard roles

| Role | Responsibility | Ví dụ |
|---|---|---|
| **Orchestrator** | Decompose task, route, aggregate results | "Plan how to fix this bug" |
| **Planner** | High-level planning, task breakdown | Break epic → stories → tasks |
| **Generator** | Execute specific tasks, produce outputs | Write code, create content |
| **Evaluator** | Review outputs, check quality | Test code, review PR |
| **Debugger** | Diagnose failures, suggest fixes | "Why did this test fail?" |

### Anthropic 3-Agent Architecture

> Anthropic (2026) mô tả production pattern: **Planner → Generator ↔ Evaluator**
> — [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps)

```
┌──────────┐      ┌──────────┐      ┌──────────┐
│ Planner  │─────►│Generator │◄────►│Evaluator │
│          │      │          │      │          │
│ Decompose│      │ Execute  │      │ Review   │
│ task     │      │ subtask  │      │ output   │
└──────────┘      └────┬─────┘      └────┬─────┘
                       │                  │
                       └──────────────────┘
                       Loop until Evaluator approves
```

### Synergy's Cortex Roles

> Synergy (2026) defines 3 child roles:
> - **Master**: bash, orchestration — handles system-level ops
> - **Scribe**: write, prose, polish — text-focused tasks
> - **Agora**: search, read — information gathering

---

## 5. Communication Patterns — 3 cách giao tiếp

### 5.1 File-based Communication

Đơn giản, dễ debug, dễ audit:

```bash
# Agent A writes output
echo '{"status": "done", "result": "..."}' > /tmp/agent_a_output.json

# Agent B reads input
RESULT=$(cat /tmp/agent_a_output.json | jq '.result')
```

| Ưu | Nhược |
|---|---|
| Đơn giản nhất | Không real-time |
| Dễ debug (đọc files) | Cần convention cho file paths |
| Persistent (survive restarts) | Không có notification mechanism |

### 5.2 Message Passing

Structured, asynchronous, bounded:

```python
# Synergy's mailbox model
mailbox.send(
    to="scribe-agent",
    payload={"task": "write_report", "data": research_results},
    session_id="child-session-2"
)

# Scribe agent receives
message = mailbox.receive()
```

> Synergy: "mediated by mailbox rather than by implicit shared context alone... this gives the system a stable place to attach decisions, intermediate state, and outputs."

| Ưu | Nhược |
|---|---|
| Structured, typed | Cần mailbox infrastructure |
| Async, non-blocking | Complexity tăng |
| Bounded (controlled delivery) | Potential message loss |

### 5.3 Shared State

Agents đọc/ghi vào shared storage:

```python
# Shared task state (như features.json từ Phase 2.3)
shared_state = SharedState("task-state.json")
shared_state.update("agent-a", {"status": "done", "output": "..."})

# Other agents read
other_output = shared_state.get("agent-a")
```

| Ưu | Nhược |
|---|---|
| Global visibility | Race conditions |
| Simple coordination | Concurrent write conflicts |
| Observable | Harder to isolate failures |

### So sánh

| Pattern | Coupling | Latency | Debugging | Use case |
|---|---|---|---|---|
| File-based | Low | High | Easy | Simple pipelines |
| Message passing | Medium | Low | Medium | Complex orchestration |
| Shared state | High | Low | Hard | Tightly coordinated tasks |

---

## 6. Parallel vs Sequential Agents

### Sequential — Pipeline

Output của agent này là input của agent kia:

```python
research_result = research_agent.run(task)
draft = writer_agent.run(research_result)
final = review_agent.run(draft)
```

**Khi nào:** Mỗi step phụ thuộc vào step trước.

### Parallel — Fan-out/Fan-in

Nhiều agents chạy cùng lúc, merge results:

```python
with concurrent.futures.ThreadPoolExecutor() as executor:
    futures = {
        executor.submit(agent.run, subtask): subtask
        for agent, subtask in zip(agents, subtasks)
    }
    results = [f.result() for f in concurrent.futures.as_completed(futures)]

final_result = orchestrator.merge(results)
```

**Khi nào:** Sub-tasks KHÔNG phụ thuộc lẫn nhau.

### DAG — Dependency Graph (Synergy)

> Synergy sử dụng **session-local DAG** để track dependencies:
> - Nodes = tasks
> - Edges = dependencies
> - Auto-promotion of newly unblocked nodes
> - Support cả sequential VÀ parallel theo dependency graph

```
        ┌──────┐
        │Plan  │
        └──┬───┘
     ┌─────┴─────┐
     ▼           ▼
┌────────┐  ┌────────┐
│Research│  │ Setup  │   ← Parallel (no dependency)
└────┬───┘  └────┬───┘
     └─────┬─────┘
           ▼
      ┌────────┐
      │ Write  │         ← Sequential (depends on both)
      └────┬───┘
           ▼
      ┌────────┐
      │Review  │         ← Sequential (depends on Write)
      └────────┘
```

---

## 7. Agent Handoff — Chuyển giao state

### Khi nào cần handoff?

- Context window sắp đầy
- Agent timeout
- Agent không đủ expertise cho sub-task
- Phase/sprint kết thúc

### Handoff Protocol

```python
handoff_package = {
    "task_original": original_task,
    "progress_so_far": current_agent.summarize_progress(),
    "files_modified": current_agent.get_modified_files(),
    "next_steps": current_agent.suggest_next_steps(),
    "context_snapshot": current_agent.export_key_facts()
}

new_agent.initialize(handoff_package)
new_agent.run()
```

### Handoff Challenges

```
Challenge 1: INFORMATION LOSS
  → Agent A's 200K context compressed to 5K summary
  → Critical details may be lost
  → Mitigation: export key facts + file paths, not full history

Challenge 2: CONTEXT MISMATCH
  → Agent B doesn't have Agent A's "intuition"
  → May re-explore paths Agent A already tried
  → Mitigation: include "what I already tried" in handoff

Challenge 3: STATE DRIFT
  → Files changed between handoff and resume
  → Agent B works on stale assumptions
  → Mitigation: git checkpoint before handoff (VeRO pattern)
```

---

## 8. Orchestrator Pattern

### Template

```python
class Orchestrator:
    def run(self, task: str) -> Result:
        # 1. Decompose task
        subtasks = self.planner.decompose(task)

        # 2. Assign to specialized agents
        assignments = self.router.assign(subtasks)

        # 3. Execute (parallel where possible)
        results = self.execute_dag(assignments)

        # 4. Validate results
        for result in results:
            if not self.evaluator.passes(result):
                result = self.retry(result.subtask)

        # 5. Aggregate
        return self.synthesizer.merge(results)
```

### Orchestrator responsibilities

| Step | Action | Failure mode if missing |
|---|---|---|
| Decompose | Break task into sub-tasks | Monolithic task → single agent overwhelmed |
| Route | Assign sub-tasks to right agents | Wrong agent → wrong expertise |
| Execute | Run agents (parallel/sequential) | No execution → nothing happens |
| Validate | Check results quality | Bad results shipped |
| Aggregate | Merge results into final output | Fragmented output |

---

## 9. DIG — Dynamic Interaction Graph

### Framework

> DIG to Heal (CMU, 2026) giới thiệu framework quan trọng nhất để **hiểu và debug** multi-agent interactions — đặc biệt cho hệ thống KHÔNG có predefined roles.
> — [arxiv:2603.00309](https://arxiv.org/abs/2603.00309)

### Cấu trúc DIG

**DIG** = bipartite directed graph theo thời gian:

```
Agent A        Event 1       Agent B       Event 2       Agent C
  ┌───┐     ┌─────────┐     ┌───┐     ┌─────────┐     ┌───┐
  │ A │────►│"I found │────►│ B │────►│"Merged  │────►│ C │
  │   │     │ X, Y, Z"│     │   │     │results" │     │   │
  └───┘     └─────────┘     └───┘     └─────────┘     └───┘
  (generates)             (consumes,               (consumes)
                           generates)
```

- **Activation nodes** (circles) = agent activations
- **Event nodes** (squares) = interaction events
- **Edges**: Generation (activation → event) + Delivery (event → activation)

### 5 Interaction Primitives

| Primitive | Symbol | Behavior |
|---|---|---|
| **Respond** | R | Consume all buffered events, generate outputs |
| **Wait** | W | Preserve buffer, wait for more events |
| **Reroute** | RR | Forward events to different recipient |
| **Discard** | D | Drop events from buffer |
| **Submit** | S | Generate terminal event (task complete) |

### 7 Failure Patterns

| Category | Code | Failure | Mô tả |
|---|---|---|---|
| Reachability | **ET** | Early Termination | SUBMIT khi work chưa xong |
| Reachability | **MC** | Missing Termination | Work xong nhưng không ai SUBMIT |
| Reachability | **OE** | Orphaned Event | Event không có agent nào consume |
| Reachability | **DL** | Deadlock | Tất cả agents waiting lẫn nhau |
| Progress | **ER** | Excessive Rerouting | Event bounce qua lại không ai xử lý |
| Progress | **CLA** | Cross-lineage Aggregation | Agent nhận events từ conflicting lineages |
| Progress | **RSP** | Repeated Subproblem | Nhiều agents duplicate work |

### DIG Healing

Khi detect failure pattern, system can:

```
1. INJECT:   Thêm context vào event trước khi deliver
             → Agent thiếu info → inject bổ sung

2. REROUTE:  Chuyển event đến agent khác
             → Agent A stuck → reroute cho Agent B

3. CREATE:   Tạo event mới, broadcast
             → Deadlock → create "kick" event để restart activity
```

> "MAS+DIG generally reduces RMSE and improves valid output rate... particularly for hard tasks with many agents."

### Tại sao DIG quan trọng?

```
Predefined workflows (AutoGen, LangGraph):
  → Fixed roles, fixed routing → predictable nhưng rigid
  → Không insight vào emergent cooperation

DIG approach:
  → No predefined roles → coordination emerges from interactions
  → DIG OBSERVES and EXPLAINS what happened
  → Can HEAL failures in real-time
  → Framework-agnostic: works with any multi-agent system
```

---

## 10. Synergy Cortex — Session-native Orchestration

### Architecture

> Synergy (2026) introduces **Cortex** = Child Session Lifecycle Manager — runtime harness for persistent, collaborative agents.
> — [arxiv:2603.28428](https://arxiv.org/abs/2603.28428)

```
┌────────────────────────────────────────────┐
│              Primary Session                │
│                                             │
│  ┌──────────┐                               │
│  │ Cortex   │ ← Child Session Lifecycle     │
│  │ Manager  │   Manager                     │
│  └────┬─────┘                               │
│       │                                     │
│  ┌────┴─────────────────────────┐           │
│  │     Child Sessions           │           │
│  │  ┌────────┐ ┌────────┐ ┌────┴───┐       │
│  │  │Master  │ │Scribe  │ │ Agora  │       │
│  │  │(bash,  │ │(write, │ │(search,│       │
│  │  │ orch.) │ │ prose) │ │ read)  │       │
│  │  └────────┘ └────────┘ └────────┘       │
│  └──────────────────────────────────┘       │
└─────────────────────────────────────────────┘
```

### Key features

- **Session-local DAG**: track task dependencies, auto-promote unblocked
- **Mailbox**: bounded, typed message passing giữa agents
- **Repository-backed workspaces**: shared via git, not via context
- **Social relationships**: agents có persistent identity, biết nhau qua sessions

---

## 11. NLAHs — Multi-agent qua Natural Language Contracts

### IHR Multi-agent Interface

> NLAHs (Tsinghua, 2026) provides "a backend that provides terminal tools and a **first-class multi-agent interface** (e.g., spawning and supervising child agents, ingesting returned artifacts)."
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

### Contract-based Agent Calls

```
Single LLM call → Agent call bounded by execution contract:
  → Required outputs
  → Budgets (token, time)
  → Permission scope
  → Completion conditions
  → Designated output paths
```

### Composable Orchestration

```
NLAHs harness skill defines:
  → Roles: solver, verifier, researcher, orchestrator
  → Stage structure: plan → execute → verify → repair
  → Each stage = 1 agent call with explicit contract
  → Stages composable: swap/ablate independently
```

---

## 12. Thiết kế Multi-Agent cho Harness

### Decision tree

```
Task complexity?
├── Simple (1 file edit) → Single agent, no orchestration
├── Medium (multi-file feature) → Single agent + sub-agent for testing
├── Complex (architecture change) → Full orchestration
│   ├── Planner → Generator ↔ Evaluator
│   └── Parallel generators for independent modules
└── Project-scale (multi-day) → Sprint-based + multi-agent
    ├── Per-sprint: Planner + Generator + Evaluator
    └── Cross-sprint: Orchestrator tracks overall progress
```

### Control Flow Architecture — 4 Layers

```
┌─────────────────────────────────────────────────────────┐
│                  CONTROL FLOW LAYERS                     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  LAYER 4: Multi-Agent                                  │
│  ┌──────┐ ┌──────┐ ┌──────┐ ← Parallel/DAG            │
│  │Agt A │ │Agt B │ │Agt C │   DIG tracks interactions  │
│  └──┬───┘ └──┬───┘ └──┬───┘                            │
│     └────────┴────────┘                                 │
│  ───────────────────────────────────                    │
│  LAYER 3: Skills                                       │
│  [review.md] [deploy.md] ← Load on demand              │
│  ───────────────────────────────────                    │
│  LAYER 2: Hooks                                        │
│  [Pre-tool] → [Tool] → [Post-tool]                    │
│  ───────────────────────────────────                    │
│  LAYER 1: Agent Loop                                   │
│  [Init] → [Reason → Act → Observe] × N → [Complete]   │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### Checklist

```
□ Task requires multi-agent? (multi-file, multi-skill, parallelizable)
□ Roles defined? (orchestrator, generator, evaluator, etc.)
□ Communication pattern chosen? (file/message/shared state)
□ Context encapsulation enforced? (sub-agents don't leak context)
□ Handoff protocol defined? (what state transfers between agents)
□ DAG for parallel/sequential dependencies?
□ Failure handling? (what if sub-agent fails, timeouts, deadlocks)
□ Observability? (DIG traces or equivalent for debugging)
□ Budget per agent? (token limits, iteration limits)
□ Results aggregation strategy?
```

---

## 13. Anti-patterns

### 13.1 Excessive Rerouting (DIG: ER)

```
❌ Event bounces Agent A → B → A → B → A...
   → No one processes, tokens wasted

✅ Max reroute count (e.g., 3)
   → After 3 reroutes → escalate to orchestrator
```

### 13.2 Repeated Subproblem (DIG: RSP)

```
❌ Agent A và Agent B cùng implement auth module
   → Duplicate work, conflicting changes

✅ Orchestrator tracks assigned subtasks
   → Dedup before assignment
   → Shared state shows who's working on what
```

### 13.3 Orphaned Work (DIG: OE)

```
❌ Sub-agent completes but orchestrator doesn't collect result
   → Work done but never used

✅ Orchestrator waits for ALL subtask results
   → Timeout mechanism for unresponsive agents
```

### 13.4 Deadlock (DIG: DL)

```
❌ Agent A waits for B, B waits for C, C waits for A
   → Everyone frozen

✅ Timeout-based deadlock detection
   → If no agent responds in X seconds → create "kick" event
   → Or: designate 1 agent as non-blocking
```

### 13.5 Over-orchestration

```
❌ 10 agents for a simple bug fix
   → Communication overhead > actual work
   → Orchestration cost > task cost

✅ Scale agents to task complexity:
   → Simple: 1 agent
   → Medium: 1 agent + 1 sub-agent (test)
   → Complex: 3-5 agents
   → Only go beyond 5 with DIG observability
```

### 13.6 No Context Encapsulation

```
❌ Sub-agent reasoning leaked to parent
   → Parent context polluted
   → 50 tool calls from sub-agent = 50 entries in parent context

✅ Sub-agent returns ONLY final result
   → Parent sees: "Research complete. Found: X, Y, Z"
   → NOT: all 20 web searches + reasoning steps
```

---

## 14. Nguồn tham khảo

### Research Papers

| Paper | Key Finding |
|---|---|
| DIG to Heal [arxiv:2603.00309](https://arxiv.org/abs/2603.00309) | 7 failure patterns, 5 interaction primitives, DIG healing mechanism |
| Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) | Cortex lifecycle manager, session-local DAG, mailbox, social agents |
| NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Contract-based agent calls, composable stages, multi-agent interface |
| GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212) | Multi-agent iterative refinement loop |
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Parallel tool calls, nonlinear penalties |

### Thực hành

| Source | Nội dung |
|---|---|
| [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 3-agent architecture: Planner → Generator ↔ Evaluator |
| [Anthropic — Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Context resets, sprint contracts for long-running |
| [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/) | 1M LOC, garbage collection agents |

---

## Tiếp theo

- **Phase 5: Safety & Validation** → permissions, verification, generator-evaluator pattern
- **Phase 6: Observability** → DIG traces, logging, metrics cho multi-agent
- **Phase 7: Long-running** → multi-agent + sprint pattern cho multi-hour tasks

---

*Research compiled April 2026 từ: DIG to Heal (CMU) · Synergy (Shanghai Innovation Institute) · NLAHs (Tsinghua) · GEMS (Shanghai AI Lab) · Composer 2 (Cursor) · Anthropic · OpenAI*
