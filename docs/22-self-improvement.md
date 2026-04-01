# Self-Improvement — Agent Tự Học và Tự Tối Ưu Harness

> **Phase 7.2** trong [Harness Components Roadmap](../harness-components-roadmap.md)
> Thuộc layer: **Advanced Patterns** — "Harness cho long-running agents"
>
> Nguồn: Meta-Harness [arxiv:2603.28052](https://arxiv.org/abs/2603.28052), AutoHarness [arxiv:2603.03329](https://arxiv.org/abs/2603.03329), Synergy [arxiv:2603.28428](https://arxiv.org/abs/2603.28428), NeuroSkill [arxiv:2603.03212](https://arxiv.org/abs/2603.03212), NLAHs [arxiv:2603.25723](https://arxiv.org/abs/2603.25723), [HumanLayer — Skill Issue](https://www.humanlayer.dev/blog/skill-issue-harness-engineering-for-coding-agents)

---

## Mục lục

1. [Self-Improvement là gì?](#1-self-improvement-là-gì)
2. [Tại sao Self-Improvement là Phase 7?](#2-tại-sao-self-improvement-là-phase-7)
3. [Agent tự sửa AGENTS.md/Skills — Procedural Memory Loop](#3-agent-tự-sửa-agentsmdskills--procedural-memory-loop)
4. [Experience-based Learning — Synergy's Approach](#4-experience-based-learning--synergys-approach)
5. [Meta-Harness — AI Tự Tìm Kiếm Harness Tối Ưu](#5-meta-harness--ai-tự-tìm-kiếm-harness-tối-ưu)
6. [AutoHarness — LLM Tự Sinh Code Harness](#6-autoharness--llm-tự-sinh-code-harness)
7. [Thiết kế Self-Improvement System](#7-thiết-kế-self-improvement-system)
8. [Anti-patterns](#8-anti-patterns)
9. [Nguồn tham khảo](#9-nguồn-tham-khảo)

---

## 1. Self-Improvement là gì?

### Định nghĩa

> **Self-Improvement** trong harness engineering = agent (hoặc meta-agent) **tự cập nhật chính harness** — AGENTS.md, SKILL.md, validation code — dựa trên failures, successes, và execution traces. Không phải model retraining; là **harness evolution at runtime**.

### Hai chiều cải thiện

```
1. INCREMENTAL SELF-IMPROVEMENT (từng task):
   Agent hoàn thành task → rút ra bài học → ghi vào SKILL.md / AGENTS.md
   → Lần sau gặp tình huống tương tự → harness đã tốt hơn

2. SYSTEMATIC HARNESS SEARCH (meta-level):
   Meta-agent chạy nhiều harness variants → đánh giá → propose harness mới
   → Search qua không gian harness, không phải task space
```

### Ba câu hỏi self-improvement trả lời

```
"Agent làm sai điều gì lặp đi lặp lại?"
  → Ghi vào anti-patterns trong AGENTS.md

"Pattern nào giúp agent thành công?"
  → Encode vào SKILL.md

"Harness nào tối ưu cho task family này?"
  → Meta-Harness outer loop tìm câu trả lời
```

### Vị trí trong harness engineering

```
Phase 4.3 (Skills):    Skills tĩnh, người viết thủ công
                            ↓
Phase 7.2 (Self-Imp):  Skills tự cập nhật + harness tự tối ưu
                       = "Procedural memory becomes active, not passive"
```

---

## 2. Tại sao Self-Improvement là Phase 7?

### Prerequisite chain

```
Phase 2.1: Memory        → biết procedural memory, SKILL.md, AGENTS.md
Phase 2.3: State Mgmt    → biết checkpoint, git as state, audit trail
Phase 4.1: Agent Loop    → biết outer loop, rejection sampling loop
Phase 4.2: Hooks         → biết validation hooks, exit code 2 feedback
Phase 4.3: Skills        → biết self-modifying skills, skill registries
Phase 5.2: Verification  → biết output validation, assertion bypass detection
Phase 6.1: Logging       → biết execution traces, structured episodes
Phase 7.1: Long-running  → biết multi-session context
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Phase 7.2: Self-Improvement → dùng tất cả để AGENT TỰ CẢI THIỆN HARNESS
```

### Tại sao không làm từ sớm?

Self-Improvement là Phase 7 vì nó **không thể hoạt động** nếu thiếu:

1. **Execution traces** (Phase 6.1) — cần dữ liệu để học từ
2. **State management** (Phase 2.3) — cần git history để track harness evolution
3. **Skills system** (Phase 4.3) — cần target files để ghi vào
4. **Validation** (Phase 5.2) — cần detect khi nào agent fail để học từ failures
5. **Long-running context** (Phase 7.1) — cần nhiều sessions để accumulate experience

> Self-Improvement là **meta-layer** — nó modify các components của Phase 1-6.
> Nếu chưa có các components đó, không có gì để improve.

---

## 3. Agent tự sửa AGENTS.md/Skills — Procedural Memory Loop

### Cơ chế cơ bản

Đây là dạng self-improvement phổ biến nhất — agent **modify chính instruction files** sau mỗi task:

```
┌─────────────────────────────────────────────────────────────┐
│              PROCEDURAL MEMORY IMPROVEMENT LOOP              │
│                                                             │
│  1. OBSERVE   Agent thực hiện task                          │
│      ↓        → Gặp pattern mới / failure / success        │
│                                                             │
│  2. EVALUATE  Outcome tốt hay xấu?                          │
│      ↓        → So sánh expected vs actual                  │
│                                                             │
│  3. ENCODE    Tốt  → thêm vào SKILL.md                     │
│      ↓        Xấu  → thêm vào anti-patterns                │
│               Mới  → tạo section mới                        │
│                                                             │
│  4. RECALL    Lần sau gặp tình huống tương tự               │
│      ↓        → Load skill đã được improve                  │
│                                                             │
│  5. REFINE    Điều chỉnh dựa trên context mới               │
│      └────────────────────────────────────────────┐        │
│                                                    │        │
│  AGENTS.md / SKILL.md ──────────────── (updated) ◄┘        │
└─────────────────────────────────────────────────────────────┘
```

> NeuroSkill (MIT Media Lab, 2026): **"the harness system is free to modify itself to perform better"**
> — [arxiv:2603.03212](https://arxiv.org/abs/2603.03212)

### Implementation pattern

```python
# Sau mỗi task completion
async def post_task_reflection(task_result: TaskResult, skill_path: str):
    if not task_result.learned_something:
        return

    skill = load_skill(skill_path)
    reflection = await agent.reflect(f"""
    Task: {task_result.task_description}
    Outcome: {task_result.outcome}
    What happened: {task_result.execution_trace_summary}

    What pattern did I encounter that I should remember?
    Format as: ## Learned Pattern\n<insight>
    Only include if genuinely new and generalizable.
    """)

    if reflection and is_meaningful_insight(reflection):
        skill.append_section(reflection)
        skill.save()
        # Git commit để track evolution
        subprocess.run(["git", "add", skill_path])
        subprocess.run(["git", "commit", "-m",
            f"skill: learned from task '{task_result.task_description[:50]}'"])
```

### Ví dụ thực tế: SKILL.md evolution

```
Trước khi learn (SKILL.md ban đầu):
  ## Deploy Checklist
  - Run tests
  - Push to staging
  - Deploy to prod

Agent deploy → prod down vì thiếu .env variable

Sau khi learn (SKILL.md updated):
  ## Deploy Checklist
  - Run tests
  - **Verify .env.example matches .env structure**
  - **Check all env vars have defaults or are documented**
  - Push to staging
  - Deploy to prod

  ## Anti-patterns (Learned)
  - ❌ Never deploy without checking .env alignment
    (burned: 2026-03-15 prod outage, missing API_KEY_STRIPE)
```

### AGENTS.md self-modification

AGENTS.md có thể được modify theo cùng pattern, nhưng cần **thận trọng hơn** vì nó ảnh hưởng toàn bộ agent behavior:

```markdown
# Trong AGENTS.md — section tự sinh

## Learned Constraints (auto-generated, do not edit manually)
<!-- Updated by agent post-task reflection -->

### From failures:
- ALWAYS check for circular imports before adding new module
  (repeated failure: 3 times in March 2026)
- NEVER modify test assertions to make tests pass
  (caught by assertion bypass detection hook)

### From successes:
- When refactoring: create checkpoint commit BEFORE starting
  (saved work twice when mid-refactor context reset needed)
```

### Giới hạn của Incremental Self-Improvement

```
✅ Tốt cho:
   → Encoding bài học cụ thể từ failures
   → Thêm edge cases vào checklists
   → Anti-patterns từ experience

❌ Không tốt cho:
   → Thay đổi kiến trúc harness căn bản
   → Tối ưu hóa toàn bộ pipeline
   → Tìm harness tốt hơn cho task family hoàn toàn mới
   → Những cải thiện đòi hỏi systematic search
```

---

## 4. Experience-based Learning — Synergy's Approach

### Vấn đề với Procedural Memory Loop đơn giản

Procedural memory loop (Section 3) học từ **từng task riêng lẻ**. Nhưng:

```
Vấn đề 1: Giá trị của kinh nghiệm thay đổi theo thời gian
  → Kinh nghiệm "hữu ích lúc retrieve" ≠ "kết quả tốt lúc tạo ra"
  → Cần đánh giá lại value của experience sau khi reuse

Vấn đề 2: Recall không thông minh
  → Semantic search đơn giản → nhiều kinh nghiệm irrelevant
  → Cần hybrid: semantic similarity + learned value + recency

Vấn đề 3: Không transfer được giữa agent instances
  → Agent A accumulate experience → Agent B bắt đầu từ đầu
  → Lãng phí học tập
```

### Synergy Experience-centered Learning

> Synergy (Shanghai Innovation Institute, 2026) giải quyết bằng **Dialogue-Derived Reward** — học giá trị của experience từ việc nó có được reuse thành công hay không.
> — [arxiv:2603.28428](https://arxiv.org/abs/2603.28428)

### Cơ chế

```
┌─────────────────────────────────────────────────────────────────┐
│           SYNERGY EXPERIENCE LEARNING SYSTEM                     │
│                                                                  │
│  Task execution                                                  │
│       ↓                                                         │
│  Experience encoded into episodic memory                        │
│       ↓                                                         │
│  Reward agent infers reward signal from dialogue/outcomes       │
│  (confidence score c_t ∈ [0,1] weights uncertain feedback)     │
│       ↓                                                         │
│  Value update:                                                   │
│    v(e) ← v(e) + α × c_t × [reward − v(e)]                    │
│  "Useful when retrieved" → higher value                         │
│  "Led to failure when retrieved" → lower value                  │
│       ↓                                                         │
│  Adaptive recall at inference time:                             │
│    1. Semantic shortlist (intent space)                         │
│    2. Rerank by: similarity + learned_value + recency           │
└─────────────────────────────────────────────────────────────────┘
```

> Key insight: **"An experience is rewarded or penalized according to how useful it proved when reused"** — không chỉ đánh giá kết quả lúc tạo ra mà còn khi **reused**.

### Kết quả đo lường

| Domain | Không có experience | Có experience | Improvement |
|--------|---------------------|---------------|-------------|
| Healthcare | 27.72% | 60.37% | **+32.7pp** |
| Economics & Finance | 14.49% | 44.84% | **+30.4pp** |
| Natural Science | 19.00% | 46.66% | **+27.7pp** |
| Industry | 22.86% | 49.09% | **+26.2pp** |
| Law | 17.98% | 40.10% | **+22.1pp** |

```
Negative-score ratio (task làm tệ hơn không làm gì):
  Không có experience: 21.28% (1/5 task agent làm tệ hơn nothing)
  Có experience:        3.78% (failure mode virtually disappears)
```

> "The shift is not merely quantitative; it represents a qualitative change in operational reliability."
> — Synergy

### Experience Transfer

Synergy còn giải quyết **cross-instance transfer** — kinh nghiệm của agent A có thể transfer sang agent B mới:

```
Scenario: Agent A đã chạy 100 tasks, accumulate experience
          → New Agent B cần làm cùng domain

Traditional: Agent B bắt đầu từ đầu, rediscovers same patterns

Synergy:     Agent B receives transferred experience from Agent A
             → Starts from "fundamentally stronger operational position"
             → Does not need to rediscover effective strategies on its own

Transfer results (within benchmark):
  Fresh instance + no experience: baseline
  Fresh instance + transferred experience: comparable to trained instance
```

> "The encoded patterns generalize across the full breadth of the benchmark rather than overfitting to a narrow subset. The experience system is not memorizing answers; it is **distilling reusable strategies**."

### Contrast với Claude Code memory system

```
Claude Code (file-based memory):
  → Human decides what to write to memory
  → Static files, read at conversation start
  → No value scoring, no adaptive recall

Synergy experience system:
  → Agent decides what to encode from dialogue
  → Dynamic value scoring based on reuse outcomes
  → Adaptive recall: semantic + learned_value + recency
  → Transfer across agent instances

→ Synergy = "automated version" of Claude Code memory,
  với học reinforcement signal để biết experience nào thực sự hữu ích
```

---

## 5. Meta-Harness — AI Tự Tìm Kiếm Harness Tối Ưu

### Vấn đề: Human engineers làm harness thủ công

```
Quy trình truyền thống:
  Human engineer đọc execution traces
  → Nhận ra bottleneck / pattern failure
  → Viết lại harness (prompt, context rules, tool logic)
  → Evaluate
  → Lặp lại

Vấn đề:
  → Mỗi evaluation có thể tạo 10,000,000 tokens diagnostic info
  → Human không đọc được hết
  → Search space quá lớn cho manual iteration
  → "This workflow only became practical recently, following major
     improvements in coding-agent capabilities around early 2026"
     — Meta-Harness footnote
```

### Meta-Harness: Outer Loop qua Code Space

> Meta-Harness (Stanford, 2026): AI agent đọc **toàn bộ history** của các harness đã thử — source code, execution traces, scores — rồi propose harness mới. Lặp lại.
> — [arxiv:2603.28052](https://arxiv.org/abs/2603.28052)

```
┌─────────────────────────────────────────────────────────────────┐
│                META-HARNESS SEARCH LOOP                          │
│                                                                  │
│  ┌──────────────────────────────────────────┐                   │
│  │           FILESYSTEM                      │                   │
│  │  harness_v1/ ← code + traces + score     │                   │
│  │  harness_v2/ ← code + traces + score     │                   │
│  │  harness_v3/ ← code + traces + score     │                   │
│  │  ...                                      │                   │
│  └──────────────────┬───────────────────────┘                   │
│                     │ grep / cat (NOT prompt packing)            │
│                     ▼                                            │
│  ┌──────────────────────────────────────────┐                   │
│  │         PROPOSER (coding agent)           │                   │
│  │  "I see v2 failed because of X..."       │                   │
│  │  "v3 tried Y but missed Z..."            │                   │
│  │  → Proposes harness_v4                   │                   │
│  └──────────────────┬───────────────────────┘                   │
│                     │                                            │
│                     ▼                                            │
│  ┌──────────────────────────────────────────┐                   │
│  │         EVALUATE on tasks                 │                   │
│  └──────────────────┬───────────────────────┘                   │
│                     │ store code + traces + score               │
│                     └────────────────────────────────────────┐  │
│                                               (loop N times)  │  │
└───────────────────────────────────────────────────────────────┘  │
                                                                    │
                        Return: Pareto frontier (accuracy vs cost)  │
```

### Algorithm chi tiết

```python
def meta_harness(tasks, llm, proposer, iterations=60):
    """
    Algorithm 1 từ Meta-Harness paper.
    """
    population = initial_harnesses()   # seed set (human-written)
    filesystem = {}                    # toàn bộ history

    # Evaluate seed harnesses
    for h in population:
        filesystem[h.id] = evaluate(h, llm, tasks)
        # filesystem lưu: source code + execution traces + score

    # Outer search loop
    for t in range(iterations):
        # CRITICAL: proposer tự quyết định grep/cat gì từ filesystem
        # KHÔNG PACK vào prompt — agent đọc selectively
        new_harnesses = proposer.propose(
            filesystem,           # access via file operations
            k=3                   # propose 3 candidates
        )

        for h in new_harnesses:
            if passes_interface_validation(h):
                filesystem[h.id] = evaluate(h, llm, tasks)

    # Multi-objective: accuracy + context cost
    return pareto_frontier(filesystem)
```

### Key design choices — tại sao không giống các optimizer khác?

| Approach | Feedback to proposer | Limitation |
|---|---|---|
| **TTT-Discover** | Text summaries | Lossy — mất detail từ traces |
| **OpenEvolve** | LLM mutation with fixed context | Không thể query selectively |
| **Meta-Harness** | **Full filesystem** (grep/cat) | Proposer tự chọn cần đọc gì |

```
Vì sao filesystem access tốt hơn prompt packing?

Prompt packing:
  Human/system chọn trước cái gì vào prompt
  → Có thể miss thông tin quan trọng
  → 10M tokens traces → không fit vào prompt

Filesystem access:
  Proposer tự quyết định inspect gì dựa trên context
  → "I need to understand why v3 failed at step 47..."
  → grep traces → cat specific harness section → propose fix
  → Scale với lượng history bất kỳ
```

### Kết quả

| Benchmark | Metric | Improvement |
|---|---|---|
| Online text classification | Accuracy | **+7.7 points** |
| Online text classification | Context tokens | **4× ít hơn** (same accuracy) |
| Math reasoning (200 IMO) | Accuracy | **+4.7 points** across 5 held-out models |
| TerminalBench-2 | Ranking | **#1** among all Claude Haiku 4.5 harnesses |

```
So sánh số iterations để đạt performance:
  Meta-Harness: 4 evaluations để match best prior method's FINAL accuracy
  Competitors:  full search budget

→ Meta-Harness converges faster vì tận dụng full history, không tóm tắt lossy
```

### Khi nào dùng Meta-Harness

```
✅ Phù hợp khi:
   → Có nhiều evaluation data từ prior harness iterations
   → Task family rõ ràng (không phải one-off)
   → Cost của harness engineering >> cost of meta-search
   → Performance gap giữa current harness và potential rõ ràng

❌ Không phù hợp khi:
   → Task quá đặc thù (một lần duy nhất)
   → Không có execution traces từ trước
   → Human harness đã gần optimal
   → Budget meta-search quá nhỏ (< 10 evaluations)
```

---

## 6. AutoHarness — LLM Tự Sinh Code Harness

### Vấn đề: Illegal actions làm agent fail

```
Kaggle GameArena (2025):
  78% thua của Gemini 2.5 Flash
  → KHÔNG phải vì chiến lược sai
  → Vì những nước đi phạm quy (illegal moves)

Root cause:
  LLM không có built-in knowledge về game rules
  Hard-coding rules cho 145 games là không thực tế
  → Cần harness tự học validation logic
```

### AutoHarness: Code-as-Harness Learning

> AutoHarness (Google DeepMind, 2026): LLM dùng tree search để **synthesize Python code** cho `is_legal_action()` — validation harness tự sinh, không hard-coded.
> — [arxiv:2603.03329](https://arxiv.org/abs/2603.03329)

```
Quá trình học:

Iteration 1:
  LLM synthesizes is_legal_action() v1
  → Chạy thử → một số illegal moves bị chặn, một số không
  → Feedback: "These moves were illegal but not caught: ..."
  → Heuristic: H = fraction of legal moves produced

Iteration 2:
  LLM đọc feedback → synthesizes is_legal_action() v2 (refined)
  → Fraction of legal moves tăng

...

Iteration N (convergence):
  is_legal_action() → catches 100% illegal moves
  → Harness hoàn chỉnh, không cần LLM calls tại runtime
```

### Three Modes: Từ validation → policy

```
┌─────────────────────────────────────────────────────────────────┐
│  Mode 1: Harness-as-Action-Filter                                │
│    Code generates set of legal moves                            │
│    LLM ranks/selects from legal set                             │
│    LLM ở runtime: YES (ranking)                                 │
│    Use case: creative domains cần LLM judgment                  │
│                                                                  │
│  Mode 2: Harness-as-Rejection-Sampler (rejection sampling loop) │
│    LLM proposes action                                          │
│    Code validates: is_legal_action()?                           │
│    Legal → execute; Illegal → feedback → LLM tries again       │
│    LLM ở runtime: YES (proposing)                               │
│    Use case: semi-structured domains                            │
│                                                                  │
│  Mode 3: Code-as-Policy (Harness-as-Policy)                     │
│    Code generates action directly, NO LLM at runtime           │
│    LLM chỉ dùng trong training để synthesize policy             │
│    LLM ở runtime: NO                                            │
│    Use case: well-defined rule-based domains                    │
└─────────────────────────────────────────────────────────────────┘
```

### Harness-as-Policy: Kết quả ấn tượng

Mode 3 cho kết quả đáng kinh ngạc:

```
Average reward across 16 TextArena 1P games:

  AutoHarness (Code-as-Policy):  0.870
  GPT-5.2-High:                  0.844
  Gemini-2.5-Pro:                0.707
  GPT-5.2:                       0.635

Cost comparison:
  AutoHarness: ~$0 at test time (pure Python, no LLM calls)
  GPT-5.2-High experiments: ~$640

→ "Test time cost is nearly zero"
→ Smaller model (Gemini-2.5-Flash) + learned harness > GPT-5.2-High
```

### Tại sao synthesis-based học tốt hơn training-based?

```
Fine-tuning approach:
  Train model trên game rules → model internalize rules
  Tốn: massive compute + data
  Fragile: fail khi gặp variant của game

AutoHarness approach:
  LLM synthesize Python code → encode rules explicitly
  Python code: zero-cost inference, deterministic, auditable
  Generalizable: code đúng game rules = perfect enforcement
  Transferable: code là artifact, có thể inspect, fix, version

Key insight: "The code synthesis method reduces the problem of
  learning game rules to the problem of writing correct Python,
  which LLMs are exceptionally good at."
```

### Training process chi tiết

```python
# Pseudocode: AutoHarness learning via tree search

def autoharness_learn(game, llm, max_iterations=256):
    """
    Average: 89.4 iterations đến convergence
    Heuristic: H = 0 nếu action bị illegal,
               H = 0.5 + 0.5r nếu legal (r = sparse reward)
    """
    harness_code = initial_harness(game)

    for iteration in range(max_iterations):
        # Evaluate current harness
        trajectories = run_episodes(harness_code, llm, game)
        h = compute_heuristic(trajectories)

        if h >= CONVERGENCE_THRESHOLD:
            break

        # LLM synthesizes improved harness
        illegal_examples = extract_illegal_moves(trajectories)
        harness_code = llm.synthesize(f"""
        Current harness: {harness_code}
        These moves were incorrectly allowed: {illegal_examples}
        Improve is_legal_action() to catch these cases.
        """)

    return harness_code  # Pure Python, zero runtime cost
```

### Generalization: 145 games

```
AutoHarness được test trên 145 TextArena games:
  Chess, Checkers, Blackjack, Sudoku (classic)
  + 141 novel game variants

Kết quả: 100% legal moves trên hầu hết games
  → Chứng minh approach generalizes, không overfit specific games

Thời gian training per game:
  Average: 89.4 iterations
  → Mỗi iteration: 1 LLM synthesis call + game simulation
  → Practical: vài phút per game trên standard hardware
```

---

## 7. Thiết kế Self-Improvement System

### Chọn approach phù hợp

```
Bạn cần improve harness ở level nào?

TASK LEVEL (agent đang làm gì sai?):
  → Dùng Incremental Self-Improvement (Section 3)
  → Modify SKILL.md / AGENTS.md sau mỗi task
  → Phù hợp: coding agents, general-purpose assistants

SESSION LEVEL (experience tích lũy qua sessions?):
  → Dùng Experience-based Learning (Section 4)
  → Score experience by reuse value, adaptive recall
  → Phù hợp: long-running agents, multi-session workflows

HARNESS ARCHITECTURE LEVEL (harness design tối ưu chưa?):
  → Dùng Meta-Harness (Section 5)
  → Systematic search over harness variants
  → Phù hợp: task families với nhiều evaluation data

VALIDATION LOGIC LEVEL (agent làm invalid actions?):
  → Dùng AutoHarness (Section 6)
  → LLM synthesize validation code
  → Phù hợp: rule-based domains, game-like environments
```

### Architecture tổng hợp

```
┌────────────────────────────────────────────────────────────────────┐
│               SELF-IMPROVING HARNESS SYSTEM                         │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  META LEVEL (Meta-Harness outer loop)                        │   │
│  │  → Search over harness architecture variants                 │   │
│  │  → Runs infrequently (hours/days), outputs new harness      │   │
│  └─────────────────────────┬───────────────────────────────────┘   │
│                             │ deploys                               │
│  ┌─────────────────────────▼───────────────────────────────────┐   │
│  │  TASK LEVEL (Procedural Memory Loop)                         │   │
│  │  → Agent updates SKILL.md / AGENTS.md after each task       │   │
│  │  → Runs continuously, small incremental changes             │   │
│  └─────────────────────────┬───────────────────────────────────┘   │
│                             │ feeds                                 │
│  ┌─────────────────────────▼───────────────────────────────────┐   │
│  │  EXPERIENCE STORE (Synergy pattern)                          │   │
│  │  → Score experience by reuse value                          │   │
│  │  → Adaptive recall + transfer across instances              │   │
│  └─────────────────────────────────────────────────────────────┘   │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐   │
│  │  VALIDATION HARNESS (AutoHarness pattern)                    │   │
│  │  → Synthesized Python code, learned from failures           │   │
│  │  → Zero LLM calls at runtime (Mode 3)                       │   │
│  └─────────────────────────────────────────────────────────────┘   │
└────────────────────────────────────────────────────────────────────┘
```

### Checklist triển khai

```
□ Incremental self-improvement setup:
  □ Agent được phép write SKILL.md / AGENTS.md?
  □ Post-task reflection prompt viết cẩn thận?
  □ is_meaningful_insight() filter để tránh noise?
  □ Git commit sau mỗi skill update?

□ Experience store:
  □ Execution traces được lưu đủ chi tiết?
  □ Reward signal rõ ràng (success/failure/partial)?
  □ Experience value scoring mechanism?
  □ Transfer protocol giữa agent instances?

□ Meta-Harness (nếu cần):
  □ Đủ initial harness variants làm seed set?
  □ Evaluation function deterministic và stable?
  □ Interface validation cho proposed harnesses?
  □ Pareto frontier tracking (accuracy + cost)?

□ Validation harness (nếu cần):
  □ Domain có well-defined legality rules?
  □ Feedback loop cho illegal action detection?
  □ Convergence criterion cho learning?
```

### Git strategy cho harness evolution

```
Harness evolution cần version control chặt chẽ:

# Commit structure
feat(harness): auto-learn deploy checklist from prod failure
  Source: post-task reflection 2026-03-15
  Task: "Deploy auth service to prod"
  Learned: .env.example must match .env before deploy

# Branch strategy
main              → stable harness (manual approval required)
harness/auto-*    → auto-proposed by meta-harness
harness/learn-*   → incremental updates from task reflection
experiments/*     → meta-harness search candidates

# Review policy
Auto-merge:   SKILL.md additions (low risk)
Human review: AGENTS.md changes (high impact)
              Validation harness changes (safety-critical)
              Meta-harness proposals (architecture changes)
```

---

## 8. Anti-patterns

### ❌ Unrestricted AGENTS.md modification

```
Sai:
  Agent được phép tự do modify bất kỳ phần nào của AGENTS.md
  sau mỗi task, không có review

Hệ quả:
  → AGENTS.md drift dần khỏi design intent
  → Một task edge case → agent thêm constraint áp dụng mọi task
  → Cascading changes: change X → unlock Y → break Z
  → Khó debug: "Tại sao agent làm điều này?"

✅ Đúng:
  → Giới hạn scope: chỉ được append vào specific sections
  → Human review cho structural changes
  → Git log để track mọi change
```

### ❌ Learning từ noise thay vì signal

```
Sai:
  Agent learn bài học từ EVERY failed task
  → Nhiều failures là do external factors (flaky tests,
     network issues, bad input) không phải agent behavior

Hệ quả:
  → SKILL.md đầy những "lessons" không có giá trị
  → "Always check network before API calls" (not generalizable)
  → Instruction budget tăng vô ích

✅ Đúng:
  → is_meaningful_insight() filter
  → Minimum frequency: pattern phải xuất hiện ≥ 3 lần
  → Human spot-check monthly
```

### ❌ Meta-Harness với evaluation instability

```
Sai:
  Chạy Meta-Harness với evaluation function không ổn định
  (flaky tests, random seeds, non-deterministic scoring)

Hệ quả:
  → Proposer nhận mixed signals từ cùng harness code
  → Search không converge
  → Tốn compute không hiệu quả

✅ Đúng:
  → Stabilize evaluation function trước khi chạy meta-search
  → Fixed random seeds
  → Multiple runs → average score
```

### ❌ AutoHarness cho free-form domains

```
Sai:
  Dùng AutoHarness synthesize validation cho domain
  không có well-defined legality rules

Ví dụ sai:
  "Synthesize is_good_response() for creative writing tasks"
  → Không có ground truth legality
  → Code synthesis không có feedback signal

✅ Đúng:
  AutoHarness phù hợp khi:
  → Có discrete action space
  → Rules có thể được encode thành Python (chess, compilers, APIs)
  → Feedback signal rõ ràng (legal/illegal, pass/fail)
```

### ❌ Self-improvement không có giới hạn scope

```
Sai:
  Agent được phép propose changes đến bất kỳ file nào trong harness

Hệ quả:
  → Agent có thể modify validation hooks (tắt safety checks)
  → Modify permission settings
  → Tạo circular dependencies trong skill system

✅ Đúng:
  Whitelist files agent có thể modify:
  → skills/*.md              ✅ (low risk)
  → AGENTS.md sections       ✅ với restrictions
  → Validation harness       🔒 human review required
  → Hooks configuration      🔒 human review required
  → Permission settings      ❌ never auto-modified
```

---

## 9. Nguồn tham khảo

| Paper | Contribution đến Phase 7.2 |
|---|---|
| **Meta-Harness** (Stanford, 2026) [arxiv:2603.28052](https://arxiv.org/abs/2603.28052) | Outer-loop harness search, filesystem as feedback, +7.7 points |
| **AutoHarness** (Google DeepMind, 2026) [arxiv:2603.03329](https://arxiv.org/abs/2603.03329) | Code-as-harness learning, is_legal_action() synthesis, 3 modes |
| **Synergy** (Shanghai Innovation Institute, 2026) [arxiv:2603.28428](https://arxiv.org/abs/2603.28428) | Experience-centered learning, dialogue-derived reward, +32.7pp |
| **NeuroSkill** (MIT Media Lab, 2026) [arxiv:2603.03212](https://arxiv.org/abs/2603.03212) | "Harness free to modify itself", procedural memory loop |
| **NLAHs** (Tsinghua, 2026) [arxiv:2603.25723](https://arxiv.org/abs/2603.25723) | Harness skills as portable artifacts, composable ablation |

### Liên kết với docs khác

- **Phase 2.1 Memory** → [04-memory.md](04-memory.md) — Procedural memory, self-improving loop
- **Phase 4.1 Agent Loop** → [10-agent-loop.md](10-agent-loop.md) — Outer Loop (Meta-Harness), Rejection Sampling (AutoHarness)
- **Phase 4.3 Skills** → [12-skills.md](12-skills.md) — Self-modifying skills, Synergy evolving skills
- **Phase 7.1 Long-Running** → [21-long-running-sessions.md](21-long-running-sessions.md) — Multi-session context, sprint architecture

---

## Tiếp theo

- **Phase 7.3: Harness-as-Code** → harness là code, cần version control, harness debt, iterative simplification
- **Phase 8: Meta** → phân biệt harness/scaffold/framework, discipline, future directions

---

*Research compiled April 2026 từ: Meta-Harness (Stanford) · AutoHarness (Google DeepMind) · Synergy (Shanghai Innovation Institute) · NeuroSkill (MIT Media Lab) · NLAHs (Tsinghua)*
