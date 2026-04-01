# Agent Loop — Vòng lặp thực thi của Agent

> **Phase 4.1** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Control Flow** — quyết định "model đi theo trình tự nào"
>
> Nguồn: Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), NeuroSkill [arxiv:2603.03212](https://arxiv.org/abs/2603.03212), DIG to Heal [arxiv:2603.00309](https://arxiv.org/abs/2603.00309), Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212), Anthropic, OpenAI

---

## Mục lục

1. [Agent Loop là gì?](#1-agent-loop-là-gì)
2. [Tại sao Agent Loop là Phase 4.1?](#2-tại-sao-agent-loop-là-phase-41)
3. [ReAct Pattern — Nền tảng của mọi agent loop](#3-react-pattern--nền-tảng-của-mọi-agent-loop)
4. [Agent Lifecycle — Các trạng thái](#4-agent-lifecycle--các-trạng-thái)
5. [Stopping Conditions — Khi nào agent nên dừng](#5-stopping-conditions--khi-nào-agent-nên-dừng)
6. [Max Iterations & Budget Constraints](#6-max-iterations--budget-constraints)
7. [Agentic Loop Variants — Từ simple đến advanced](#7-agentic-loop-variants--từ-simple-đến-advanced)
8. [Iterative Refinement Loop — GEMS & Evaluator Pattern](#8-iterative-refinement-loop--gems--evaluator-pattern)
9. [Outer Loop — Meta-Harness & Harness Search](#9-outer-loop--meta-harness--harness-search)
10. [Rejection Sampling Loop — AutoHarness](#10-rejection-sampling-loop--autoharness)
11. [Thiết kế Agent Loop cho Harness](#11-thiết-kế-agent-loop-cho-harness)
12. [Anti-patterns](#12-anti-patterns)
13. [Nguồn tham khảo](#13-nguồn-tham-khảo)

---

## 1. Agent Loop là gì?

### Định nghĩa

> **Agent Loop** = vòng lặp thực thi cốt lõi mà agent lặp đi lặp lại cho đến khi hoàn thành task: **suy nghĩ → hành động → quan sát → lặp lại**.

Tool System (Phase 3) cho agent khả năng hành động. Agent Loop quyết định **khi nào hành động, bao nhiêu lần, và theo thứ tự nào**.

### Phép ẩn dụ

```
Agent KHÔNG CÓ loop = bác sĩ chỉ kê đơn 1 lần
  → Kê thuốc mà không theo dõi → không biết thuốc có tác dụng không
  → Nếu sai → bệnh nhân chịu hậu quả

Agent CÓ loop = bác sĩ khám → kê đơn → tái khám → điều chỉnh
  → Kê thuốc → theo dõi kết quả → điều chỉnh liều lượng
  → Lặp lại cho đến khi bệnh nhân khỏe
  → Mỗi vòng lặp DỰA TRÊN KẾT QUẢ THỰC TẾ
```

### Mô hình cơ bản

```
Simple agent:    [Reason] → [Act] → Done
Real agent:      [Loop: Reason → Act → Observe] × N
                 + Hooks (inject at lifecycle events)
                 + Skills (reusable capability modules)
                 + Multi-agent (parallel execution)
```

---

## 2. Tại sao Agent Loop là Phase 4.1?

### Mối liên hệ

```
Phase 1-2: Nền tảng + Knowledge → Model nhìn thấy gì, biết gì
Phase 3:   Actions               → Model LÀM ĐƯỢC gì (tools)
Phase 4.1: Agent Loop            → Model đi theo TRÌNH TỰ nào ← BẠN ĐANG Ở ĐÂY
```

Agent Loop dựa trên:
- Phase 1.2 (Context Window): loop chạy trong giới hạn context window
- Phase 2.3 (State Management): loop cần track state qua các iterations
- Phase 3.1 (Tool System): mỗi "Act" step = tool call

Agent Loop là foundation cho:
- Phase 4.2 (Hooks): hooks inject vào lifecycle events của loop
- Phase 4.3 (Skills): skills load on-demand trong loop
- Phase 4.4 (Multi-Agent): mỗi agent chạy loop riêng
- Phase 5 (Safety): validation xảy ra trong loop
- Phase 7 (Long-running): loop chạy qua nhiều sessions

---

## 3. ReAct Pattern — Nền tảng của mọi agent loop

### Cơ chế

**ReAct** (Reason + Act) = pattern cơ bản nhất: model xen kẽ giữa reasoning (thought) và acting (tool call), lặp lại cho đến khi hoàn thành.

```
Thought: "I need to read the file first to understand the codebase"
Action:  read_file("src/main.py")
Observation: "def main(): ..."

Thought: "The bug is in line 42, I need to fix it"
Action:  edit_file("src/main.py", old="bug", new="fix")
Observation: "File updated successfully"

Thought: "Let me run the tests to verify"
Action:  bash("pytest tests/")
Observation: "All tests pass"

Thought: "Task complete"
Action:  [DONE]
```

### Tại sao ReAct hoạt động?

Model điều chỉnh reasoning dựa trên **kết quả thực tế** của từng action, thay vì lập kế hoạch toàn bộ upfront. Đây là **grounded reasoning** — mỗi bước được validate bởi môi trường thực.

```
Plan-then-execute (fragile):
  Plan: [step1, step2, step3, step4] → Execute all → Fail at step3 → Start over

ReAct (robust):
  Reason → Act → Observe (step1 OK)
  Reason → Act → Observe (step2 OK)
  Reason → Act → Observe (step3 FAILED → adjust)
  Reason → Act → Observe (step3-fix OK)
  → Each step adapts based on reality
```

### Agentic loop protocol (Anthropic)

```
1. Send:    messages + tools + system prompt
2. Receive: stop_reason="tool_use", content=[tool_use block(s)]
3. Execute: the function(s) in your application
4. Send:    tool_result block(s) appended to messages
5. Receive: next response (may be another tool_use or stop_reason="end_turn")
6. Repeat:  until end_turn
```

> NLAHs (Tsinghua, 2026) định nghĩa agent loop như "the control stack that structures **multi-step reasoning**, tool use, memory, delegation, and stopping beyond any single model call."
> — [arxiv:2603.25723](https://arxiv.org/abs/2603.25723)

---

## 4. Agent Lifecycle — Các trạng thái

### State machine

```
                    ┌─────────────────┐
                    │      INIT       │
                    │  Load context,  │
                    │  tools, skills  │
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
               ┌───►│     REASON      │◄───┐
               │    │ Think, plan,    │    │
               │    │ decide next act │    │
               │    └────────┬────────┘    │
               │             │             │
               │    ┌────────▼────────┐    │
               │    │      ACT        │    │
               │    │  Call tool,     │    │
               │    │  execute action │    │
               │    └────────┬────────┘    │
               │             │             │
               │    ┌────────▼────────┐    │
               │    │    VALIDATE     │    │
               │    │ Check result,   │    │
               │    │ handle errors   │    │
               │    └────────┬────────┘    │
               │             │             │
               │    ┌────────▼────────┐    │
               └────┤    OBSERVE      │────┘
                    │ Update context, │  (if not complete)
                    │ check stopping  │
                    └────────┬────────┘
                    (if complete)
                    ┌────────▼────────┐
                    │    COMPLETE     │
                    │ Finalize output │
                    └─────────────────┘
```

### Các trạng thái chi tiết

| State | Responsibility | Transition |
|---|---|---|
| **INIT** | Load system prompt, tools, skills, context | → REASON |
| **REASON** | Think, plan, decide next action | → ACT (nếu cần tool) hoặc → COMPLETE |
| **ACT** | Execute tool call(s) | → VALIDATE |
| **VALIDATE** | Check tool result, handle errors | → OBSERVE (nếu OK) hoặc → REASON (nếu error, retry) |
| **OBSERVE** | Update context với results, check stopping conditions | → REASON (nếu chưa xong) hoặc → COMPLETE |
| **COMPLETE** | Finalize output, cleanup | Terminal state |

### NeuroLoop — Loop thực tế

> NeuroLoop (MIT Media Lab, 2026) mô tả harness loop: "executes the loop, where the state and asks are iteratively refined to ensure the objective placed by the Human is met." Loop không chỉ chạy đến khi xong — nó **real-time parse** xem có cần fetch thêm data không, có cần request user input không.
> — [arxiv:2603.03212](https://arxiv.org/abs/2603.03212)

---

## 5. Stopping Conditions — Khi nào agent nên dừng

### Vấn đề

Không đủ stopping conditions → agent chạy mãi, tốn tiền, gây hại.
Quá nhiều → agent dừng sớm, task chưa xong.

### Hai loại stopping conditions

**Điều kiện dừng tự nhiên** (model tự nhận ra):
- Task objective đã đạt
- Model output "DONE" / gọi `submit()` tool
- Tất cả test pass, tất cả constraints satisfied

**Điều kiện dừng bắt buộc** (harness enforce):

```python
class AgentLoop:
    def __init__(self, max_iterations=50, max_tokens=100_000, timeout=3600):
        self.max_iterations = max_iterations
        self.max_tokens = max_tokens
        self.timeout = timeout

    def should_stop(self, state: AgentState) -> tuple[bool, str]:
        if state.iterations >= self.max_iterations:
            return True, "max_iterations_reached"
        if state.total_tokens >= self.max_tokens:
            return True, "token_budget_exhausted"
        if time.time() - state.start_time > self.timeout:
            return True, "timeout"
        if state.consecutive_errors >= 3:
            return True, "repeated_failures"
        return False, ""
```

### DIG Stopping Failures

> DIG to Heal (CMU, 2026) phân loại 2 failure patterns liên quan đến stopping:
> - **ET (Early Termination)** — SUBMIT generated khi work chưa xong
> - **MC (Missing Termination)** — Tất cả work consumed nhưng không ai SUBMIT
>
> Cả hai đều là lỗi của stopping conditions — quá aggressive hoặc quá lax.
> — [arxiv:2603.00309](https://arxiv.org/abs/2603.00309)

### Context Anxiety

Khi agent thấy context gần đầy, nó có xu hướng **rush to completion** thay vì làm đúng (xem `02-context-window-management.md`). Harness cần manage context **proactively** trước khi đạt limit — ví dụ: compaction hoặc handoff sang agent mới.

---

## 6. Max Iterations & Budget Constraints

### Typical values

| Constraint | Typical values | Trade-off |
|---|---|---|
| Max iterations | 20-100 | Thấp = dừng sớm; Cao = tốn tiền |
| Token budget | 50K-200K | Ảnh hưởng context quality |
| Wall-clock timeout | 10min-1hr | Phụ thuộc task type |
| Error threshold | 3-5 consecutive | Ngăn infinite retry loops |

### Dynamic budget thay vì static limit

> Composer 2 training dùng **nonlinear length penalty** — phạt nặng agent nếu dùng quá nhiều tool calls cho task đơn giản, nhưng cho phép nhiều steps hơn với task khó. Không phải ngưỡng cứng mà là **dynamic budget** theo task complexity.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

```
Simple task (rename variable): 2-3 iterations tối đa
  → Penalty nếu dùng > 5 tool calls

Complex task (refactor module): 20-50 iterations cho phép
  → Penalty nhẹ hơn, budget lớn hơn

→ Training signal: "dùng ít steps nhất có thể cho mỗi task"
```

### Parallel calls giảm iterations

> Composer 2 cũng khuyến khích **parallel tool calls** — gọi nhiều tools cùng lúc thay vì sequential. Mỗi parallel batch = 1 iteration thay vì N iterations.
> — [arxiv:2603.24477](https://arxiv.org/abs/2603.24477)

```
Sequential: read(a) → read(b) → read(c) = 3 iterations
Parallel:   [read(a), read(b), read(c)]  = 1 iteration
→ Cùng lượng work, ít iterations hơn, tiết kiệm budget
```

---

## 7. Agentic Loop Variants — Từ simple đến advanced

### 7.1 Simple ReAct Loop

```
[Reason → Act → Observe] × N → Complete
```
- Một model, một loop
- Không retry, không validation
- Phù hợp: tasks đơn giản, prototyping

### 7.2 ReAct + Validation Loop

```
[Reason → Act → Validate → Observe] × N → Complete
```
- Thêm validation step sau mỗi action
- Hooks inject tại lifecycle events (xem Phase 4.2)
- Phù hợp: production agents, coding tasks

### 7.3 Iterative Refinement Loop (GEMS)

```
[Generate → Evaluate → Refine] × N → Best result
```
- Multi-agent: generator + evaluator
- Memory across iterations (xem Section 8)
- Phù hợp: creative tasks, multimodal generation

### 7.4 Rejection Sampling Loop (AutoHarness)

```
[Propose → Check legality → Accept/Reject] × N → Legal action
```
- Code-based validation (not LLM)
- Learned rejection criteria
- Phù hợp: rule-based domains (games, compilers)

### 7.5 Outer Search Loop (Meta-Harness)

```
[Propose harness → Evaluate → Log → Inspect prior results] × N → Best harness
```
- Meta-level: optimize harness itself
- Full history via filesystem
- Phù hợp: harness engineering automation

### 7.6 Sprint Loop (Long-running)

```
[Plan sprint → Execute sprint → Evaluate → Reset context] × N → Project complete
```
- Context resets giữa sprints
- State persisted qua files
- Phù hợp: multi-hour autonomous coding

### So sánh

| Variant | Iterations | Agent(s) | Memory | Domain |
|---|---|---|---|---|
| Simple ReAct | 5-20 | 1 | None | Simple tasks |
| ReAct + Validation | 10-50 | 1 + hooks | Within session | Production coding |
| Iterative Refinement | 3-10 | 2+ (gen/eval) | Hierarchical | Creative, generation |
| Rejection Sampling | 1-100 | 1 + code | Code state | Rule-based domains |
| Outer Search | 20-60 | 1 proposer | Full filesystem | Harness optimization |
| Sprint Loop | 3-10 sprints | 1-3 | File-based | Long-running projects |

---

## 8. Iterative Refinement Loop — GEMS & Evaluator Pattern

### GEMS Agent Loop

> GEMS (Shanghai AI Lab, 2026) giới thiệu **Agent Loop** — "a structured multi-agent framework that iteratively improves generation quality through closed-loop optimization."
> — [arxiv:2603.03212](https://arxiv.org/abs/2603.03212)

### 3 thành phần

```
┌────────────────────────────────────────────────────────────┐
│                    GEMS Agent Loop                         │
│                                                            │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐             │
│  │ Generate │───►│ Evaluate │───►│  Refine  │──┐          │
│  │ (create  │    │ (score + │    │ (improve │  │          │
│  │  output) │    │ feedback)│    │  based   │  │          │
│  └──────────┘    └──────────┘    │ on eval) │  │          │
│       ▲                          └──────────┘  │          │
│       └────────────────────────────────────────┘          │
│                    (loop until quality threshold)          │
└────────────────────────────────────────────────────────────┘
```

### Agent Memory trong loop

Điểm khác biệt của GEMS so với naive iterative loop: **hierarchical memory** across iterations.

```
Naive loop: Mỗi iteration bắt đầu fresh
  → Mất context từ iterations trước
  → Lặp lại mistakes

GEMS loop: Agent Memory lưu trajectory
  → Factual artifacts (hình ảnh, text đã tạo) → giữ nguyên
  → Experiential summaries (gì đã thử, gì failed) → compressed
  → Global view of optimization process
  → Không redundancy, không information loss
```

> "Unlike simple context accumulation or successive single-step updates, [Agent Memory] maintains a global record of the optimization trajectory while utilizing hierarchical compression."
> — GEMS

### Kết quả

```
GEMS + Z-Image-Turbo (6B model):
  Mainstream benchmarks: +14.22 average
  Downstream tasks: +14.03 average
  GenEval2: vượt Nano Banana 2 (SOTA)

→ 6B model + agentic loop > SOTA closed-source models
→ "Small model + good harness > large model" confirmed again
```

---

## 9. Outer Loop — Meta-Harness & Harness Search

### Concept: Loop of loops

> Meta-Harness (Stanford, 2026) đưa agent loop lên **meta-level**: loop chạy trên chính **harness code**, tìm harness tối ưu qua search.
> — [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

```
Inner loop (normal agent):
  [Reason → Act → Observe] × N → Task result

Outer loop (Meta-Harness):
  [Propose harness → Run inner loop → Score → Log] × M → Best harness
       ↑                                               │
       └───────────────────────────────────────────────┘
       Proposer inspects ALL prior harness code + traces + scores
```

### Cơ chế search

```python
# Algorithm 1: Meta-Harness outer loop
def meta_harness(tasks, llm, proposer, iterations):
    population = initial_harnesses()
    filesystem = {}  # stores code, scores, traces

    # Evaluate initial harnesses
    for h in population:
        filesystem[h] = evaluate(h, llm, tasks)

    # Search loop
    for t in range(iterations):
        # Proposer queries filesystem (grep, cat — NOT prompt packing)
        # Proposer proposes k new harnesses
        new_harnesses = proposer.propose(filesystem, k=3)

        for h in new_harnesses:
            if passes_interface_validation(h):
                filesystem[h] = evaluate(h, llm, tasks)

    return pareto_frontier(filesystem)
```

### Key design choices

1. **Filesystem as feedback** — full history accessible via `grep`/`cat`, không nén vào prompt
2. **Coding agent as proposer** — agent quyết định inspect gì, sửa gì
3. **Code-space search** — small changes to retrieval/memory/prompt logic can affect behavior many steps later

### Kết quả

| Domain | Improvement |
|---|---|
| Online text classification | +7.7 points, **4× ít context tokens** |
| Math reasoning (200 IMO problems) | +4.7 points across 5 held-out models |
| TerminalBench-2 | **#1** among all Haiku 4.5 agents |

> "Richer access to prior experience can enable automated harness engineering."

---

## 10. Rejection Sampling Loop — AutoHarness

### Concept

Thay vì loop "reason → act → observe", AutoHarness loop là "propose → check → accept/reject":

```
                    ┌──────────────────────────────────┐
                    │      Rejection Sampling Loop      │
                    │                                    │
LLM proposes ──────►  is_legal_action()?                │
action               │     │                            │
                    │  ┌──▼──┐    ┌────────┐           │
                    │  │Legal │───►│Execute │──► Result  │
                    │  └─────┘    └────────┘           │
                    │  ┌───────┐                        │
                    │  │Illegal│──► Feedback ──► LLM    │
                    │  └───────┘    "Move X invalid     │
                    │               because Y"          │
                    └──────────────────────────────────┘
```

> AutoHarness (Google, 2026): "The resulting harness prevents all illegal moves in 145 different TextArena games, enabling the smaller Gemini-2.5-Flash to outperform larger models."
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

### Đặc biệt: Learned rejection criteria

Khác với traditional validation (hard-coded rules), AutoHarness **dùng LLM sinh code** cho `is_legal_action()` — criteria được **learned** từ environment feedback qua tree search.

```
Iteration 1: is_legal_action() → catches 60% illegal moves
             Feedback: "These moves were illegal: ..."
Iteration 2: Refined is_legal_action() → catches 85%
             Feedback: "These remaining moves were illegal: ..."
...
Iteration N: is_legal_action() → catches 100%
```

### 3 modes

| Mode | Description | LLM at runtime? |
|---|---|---|
| Harness-as-action-filter | Code generates legal moves list, LLM ranks | Yes (ranking) |
| Harness-as-rejection-sampler | LLM proposes, code validates | Yes (proposing) |
| Code-as-policy | Code generates action directly | **No** (zero LLM calls) |

---

## 11. Thiết kế Agent Loop cho Harness

### Decision tree

```
Task type?
├── Simple (1-shot answer) → No loop needed, direct response
├── Standard coding/writing → ReAct + Validation Loop
│   ├── Max iterations: 20-50
│   ├── Token budget: 100K
│   └── Hooks: lint, test, format
├── Creative/generation → Iterative Refinement Loop (GEMS-style)
│   ├── Generator + Evaluator agents
│   ├── Memory: hierarchical compression
│   └── Threshold: score > target
├── Rule-based domain → Rejection Sampling Loop
│   ├── Learned is_legal_action()
│   └── Feedback on rejection
├── Long-running project → Sprint Loop
│   ├── Context resets giữa sprints
│   └── State in files
└── Optimizing harness itself → Outer Search Loop
    ├── Filesystem-based history
    └── Coding agent as proposer
```

### Template: Production agent loop

```python
class ProductionAgentLoop:
    def __init__(self, config: LoopConfig):
        self.max_iterations = config.max_iterations  # 50
        self.max_tokens = config.max_tokens           # 100_000
        self.timeout = config.timeout                 # 3600s
        self.error_threshold = config.error_threshold # 3

    def run(self, task: str) -> Result:
        state = AgentState(task=task)

        # INIT
        state.load_context()
        state.load_tools()
        state.load_relevant_skills()

        while True:
            # CHECK STOPPING CONDITIONS
            should_stop, reason = self.should_stop(state)
            if should_stop:
                return state.finalize(reason)

            # REASON
            response = self.model.generate(state.context)

            # CHECK NATURAL COMPLETION
            if response.is_done():
                return state.finalize("task_complete")

            # ACT
            for tool_call in response.tool_calls:
                # Pre-tool hooks
                hook_result = self.run_hooks("pre_tool", tool_call)
                if hook_result.blocked:
                    state.add_error(hook_result.message)
                    continue

                # Execute
                result = self.execute_tool(tool_call)

                # Post-tool hooks
                self.run_hooks("post_tool", result)

                # OBSERVE
                state.add_observation(result)
                state.iterations += 1

        # Pre-commit hooks
        self.run_hooks("pre_commit", state)
        return state.finalize("complete")
```

### Checklist thiết kế

```
□ ReAct pattern implemented? (reason → act → observe)
□ Stopping conditions đầy đủ?
  □ Max iterations set?
  □ Token budget set?
  □ Timeout set?
  □ Error threshold set?
□ Natural completion detected? (model says DONE)
□ Context anxiety handled? (proactive compaction before limit)
□ Parallel calls encouraged? (reduce iterations)
□ Hooks integration points defined?
□ Error feedback loop? (model sees error → adjusts)
□ Metrics logged? (iterations, tokens, time, errors)
```

---

## 12. Anti-patterns

### 12.1 No Stopping Conditions

```
❌ Agent loop chạy không giới hạn
   → Tốn tokens vô hạn
   → Agent stuck trong infinite retry

✅ Set cả 4 constraints: max_iterations + token_budget + timeout + error_threshold
```

### 12.2 Plan-All-Then-Execute

```
❌ Lập kế hoạch 20 steps upfront → execute tất cả
   → Step 3 fail → 17 steps sau vô nghĩa
   → Không adapt theo reality

✅ ReAct: Reason → Act → Observe → Reason (dựa trên result thực)
   → Mỗi step grounded trong reality
   → Fail sớm → adjust sớm
```

### 12.3 No Error Feedback

```
❌ Tool call fail → retry cùng params
   → Infinite loop với cùng error

✅ Tool call fail → structured error message → model adjusts
   → "bash('rm -rf /') → BLOCKED: Dangerous command"
   → Model: "I'll use a safer approach..."
```

### 12.4 Static Budget cho mọi task

```
❌ max_iterations = 100 cho mọi task
   → Simple task dùng 100 iterations = lãng phí
   → Complex task bị limit sớm = chưa xong

✅ Dynamic budget theo task complexity
   → Composer 2: nonlinear length penalty
   → Simple: strict budget, complex: relaxed budget
```

### 12.5 Ignoring Context Anxiety

```
❌ Context gần đầy → agent rush → output kém
   → Không có cơ chế phát hiện context nearing limit

✅ Monitor context usage → proactive management
   → 70% full → compact/summarize history
   → 85% full → handoff sang agent mới
   → Xem: 02-context-window-management.md
```

### 12.6 No Memory Across Iterations

```
❌ Iterative refinement loop nhưng mỗi iteration bắt đầu fresh
   → Lặp lại mistakes
   → Không learn từ attempts trước

✅ GEMS-style hierarchical memory
   → Factual artifacts: giữ nguyên
   → Experiential summaries: compressed
   → Global optimization trajectory maintained
```

---

## 13. Nguồn tham khảo

### Research Papers

| Paper | Key Finding |
|---|---|
| Composer 2 [arxiv:2603.24477](https://arxiv.org/abs/2603.24477) | Nonlinear length penalty, parallel calls, 6 tools → 61.3 CursorBench |
| AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Rejection sampling loop, learned is_legal_action(), Flash > Pro |
| Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Outer loop over harness code, filesystem-based history, +7.7 points |
| NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness = control stack cho multi-step reasoning |
| GEMS [arxiv:2603.03212](https://arxiv.org/abs/2603.03212) | Iterative refinement + hierarchical memory, 6B > Nano Banana 2 |
| NeuroSkill [arxiv:2603.03212](https://arxiv.org/abs/2603.03212) | NeuroLoop: real-time parse, skill loading, BCI integration |
| DIG to Heal [arxiv:2603.00309](https://arxiv.org/abs/2603.00309) | Stopping failures (ET, MC), 7 failure patterns, DIG healing |

### Thực hành

| Source | Nội dung |
|---|---|
| [Anthropic — Effective Harnesses](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Context resets, sprint contracts, generator-evaluator |
| [Anthropic — Harness Design](https://www.anthropic.com/engineering/harness-design-long-running-apps) | 3-agent architecture (Planner → Generator ↔ Evaluator) |
| [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/) | 1M LOC, garbage collection agents |

---

## Tiếp theo

- **Phase 4.2: Hooks** → deterministic code inject tại lifecycle events
- **Phase 4.3: Skills** → reusable instruction modules, SKILL.md
- **Phase 4.4: Multi-Agent** → orchestration, DIG, communication patterns

---

*Research compiled April 2026 từ: Composer 2 (Cursor) · AutoHarness (Google DeepMind) · Meta-Harness (Stanford) · NLAHs (Tsinghua) · GEMS (Shanghai AI Lab) · NeuroSkill (MIT Media Lab) · DIG to Heal (CMU) · Anthropic · OpenAI*
